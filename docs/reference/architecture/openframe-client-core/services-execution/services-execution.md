# Services Execution

The Services Execution module is the client-side execution boundary for remote scripts. It accepts an `ExecutionRequest`, selects the platform-specific executor and privilege level, runs the script, measures execution time, and returns an `RmmResult` suitable for delivery to the OpenFrame platform.

The module is implemented in the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library and runs as part of this repository's OpenFrame client. Its source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/execution_service.rs).

## Purpose And Scope

Services Execution provides a small, concurrency-safe service around script execution. Its responsibilities are:

- Track how many scripts are currently running.
- Expose a read-only running-state handle for lifecycle and shutdown coordination.
- Translate request timeout and privilege settings into executor parameters.
- Dispatch execution to the Unix or Windows executor.
- Convert executor output into an `RmmResult` containing identity, output, timing, timeout, and error information.
- Return a deterministic unsupported-platform result when neither Unix nor Windows execution is compiled.

The module does not define the execution request schema or the low-level process implementation. Those concerns are supplied by the client model and executor layers respectively.

## Architectural Position

Services Execution sits between message or command handling and the platform-specific execution implementation. A caller supplies a borrowed `ExecutionRequest` and the machine identifier. The service delegates process creation to the executor, then enriches the result with request metadata and elapsed time.

```mermaid
flowchart LR
    RequestSource["Client command or execution listener"] --> ExecutionService["ExecutionService"]
    ExecutionService --> RequestModel["ExecutionRequest"]
    ExecutionService --> PrivilegeResolution["Privilege resolution"]
    PrivilegeResolution --> PlatformExecutor["Unix or Windows executor"]
    PlatformExecutor --> ExecutionResult["Executor result"]
    ExecutionResult --> RmmResult["RmmResult"]
    RmmResult --> ResultDelivery["Result delivery pipeline"]
    ExecutionService --> RunningState["RunningScripts"]
    RunningState --> Lifecycle["Lifecycle coordination"]
```

The implementation is part of the `openframe-client-core` module tree. The published tenant consumes the corresponding client library artifact, `openframe_agent_lib`, from OpenFrame OSS Library at the pinned Cargo version `v0.0.5`.

## Core Components

### `ExecutionService`

`ExecutionService` is a clonable service handle containing an `Arc<AtomicUsize>`. Cloning the service shares the same running-script counter, so all clones observe the same execution activity.

Its public operations are:

- `new` creates an empty service with no running scripts.
- `running_scripts` returns a `RunningScripts` observation handle.
- `execute` runs one request and produces an `RmmResult`.

### `RunningScripts`

`RunningScripts` is a clonable view over the service's counter. Its `any` method returns `true` when at least one script is active and `false` otherwise. The counter is read with acquire ordering, making the observation suitable for coordination across threads without exposing mutable execution state.

### Internal `Running` Guard

Each call to `execute` obtains a private `Running` guard through `track`. The guard increments the counter on entry and decrements it in its `Drop` implementation. This ensures that the running count is released when execution completes, including when an asynchronous execution path exits through an error or cancellation path.

## Execution Flow

The normal Unix and Windows path follows these stages:

1. `execute` acquires a running guard and records an `Instant`.
2. The request timeout is normalized. A timeout of `0` becomes 900 seconds. Any other value is capped at the maximum `u32` value.
3. The request privilege is resolved for the target operating system.
4. The service constructs `ScriptParams` with code, shell, arguments, timeout, privilege, and environment variables.
5. The platform executor runs the script asynchronously.
6. The service treats return code `85` as a start failure and copies the executor's standard error into `RmmResult.error`.
7. The service copies output, exit status, timeout state, request identifiers, machine identity, and elapsed time into `RmmResult`.
8. The running guard is dropped, decrementing the active-script count.

```mermaid
flowchart TD
    Start["execute called"] --> Track["Increment running count"]
    Track --> Clock["Capture start time"]
    Clock --> Timeout["Normalize timeout"]
    Timeout --> Privilege["Resolve privilege"]
    Privilege --> Params["Build ScriptParams"]
    Params --> Execute["Run platform executor"]
    Execute --> StartFailure{{"Return code 85?"}}
    StartFailure -->|"Yes"| Error["Record start error from stderr"]
    StartFailure -->|"No"| Result["Build successful or failed result"]
    Error --> Result
    Result --> Metadata["Attach IDs, timing, output, and timeout state"]
    Metadata --> Release["Drop running guard"]
    Release --> Done["Return RmmResult"]
```

## Request And Result Contract

### Input: `ExecutionRequest`

The service reads the following request concerns:

- `execution_id` identifies the execution instance.
- `code` contains the script body.
- `shell` supplies the requested shell and is converted with `as_param`.
- `args` supplies positional script arguments.
- `timeout_secs` controls execution duration, subject to normalization.
- `privilege` requests either administrator or user-level execution.
- `env_vars` supplies script environment variables.
- `script_id`, when present, identifies the script definition.
- `schedule_id`, when present, identifies the schedule that initiated execution.
- On Windows, `privilege_policy` determines whether the request is run as an elevated interactive user or according to the requested base privilege.

The request is borrowed for the duration of the asynchronous call, so the service does not take ownership of the request model.

### Output: `RmmResult`

The returned result preserves execution context and executor output:

- `execution_id` is copied from the request.
- `machine_id` is copied from the caller argument.
- `stdout` and `stderr` contain process output.
- `exit_code` contains the executor return code.
- `execution_time_ms` is measured from immediately before dispatch through executor completion.
- `timed_out` indicates whether the executor reported a timeout.
- `error` is populated for the special start-failure return code or unsupported platforms.
- `script_id` and `schedule_id` preserve optional scheduling metadata.

A nonzero exit code is not automatically placed in `error`. The dedicated `error` field is used for a script that did not start, identified by return code `85`, and for unsupported platforms. Consumers should use both `exit_code` and `error` when interpreting outcomes.

## Timeout Handling

Timeout normalization prevents an unbounded or incompatible timeout from reaching the platform executor:

| Request value | Executor value |
| --- | --- |
| `0` | 900 seconds |
| Positive value within `u32` range | Same value |
| Positive value above `u32` range | `u32::MAX` seconds |

The service delegates enforcement to the platform executor. It records the executor's `timed_out` flag in the returned result rather than implementing a second timeout mechanism in the service layer.

## Privilege Resolution

Privilege mapping is compiled per platform.

### Unix

Unix execution maps the model's privilege level directly through `base_privilege`:

- `PrivilegeLevel::Admin` becomes `Privilege::Agent`.
- `PrivilegeLevel::User` becomes `Privilege::User`.

### Windows

Windows supports the additional `PrivilegePolicy` setting:

- `InteractiveElevated` becomes `Privilege::ElevatedUser`.
- `AsRequested` uses the same base mapping as Unix.

This keeps request-level privilege semantics separate from the executor's platform-specific process-launch behavior.

```mermaid
flowchart TD
    Request["ExecutionRequest"] --> Platform{{"Target platform"}}
    Platform -->|"Unix"| UnixLevel["Map privilege level"]
    Platform -->|"Windows"| WindowsPolicy["Evaluate privilege policy"]
    UnixLevel --> UnixPrivilege["Privilege::Agent or Privilege::User"]
    WindowsPolicy --> WindowsPrivilege["Privilege::ElevatedUser or base privilege"]
    UnixPrivilege --> Params["ScriptParams"]
    WindowsPrivilege --> Params
```

## Platform Behavior

### Unix And Windows

On supported platforms, `execute` calls the platform-selected `execute_script` implementation. The executor receives the complete script configuration and supplies process output, return code, and timeout state.

The service logs the execution identifier and resolved privilege at the start of execution. When the executor returns code `85`, it logs a warning containing the execution identifier, privilege, and standard error, then exposes that standard error as the result error.

### Other Platforms

When compiled for a platform outside Unix and Windows, the service does not attempt process execution. It returns an `RmmResult` with:

- Empty standard output.
- Standard error set to `execution is not supported on this platform`.
- Exit code `85`.
- `timed_out` set to `false`.
- Error set to `unsupported platform`.
- Request and machine identifiers preserved as usual.

This branch maintains the result contract while making the platform limitation explicit.

## Concurrency And Lifecycle

The active-script counter is shared through `Arc<AtomicUsize>`, allowing service handles and observation handles to be cloned safely. The counter uses acquire-release ordering:

- `fetch_add` marks a script active before executor dispatch.
- `load` allows lifecycle code to observe whether any script remains active.
- `fetch_sub` clears the activity marker when the guard is dropped.

The `Running` guard is intentionally scoped to the entire `execute` call. As a result, a script remains counted while output is being collected and while the `RmmResult` is being assembled. The public `running_scripts` method exposes only whether work exists, not the exact count.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as ExecutionService
    participant Counter
    participant Executor
    participant Observer as RunningScripts
    Caller->>Service: execute(request, machine_id)
    Service->>Counter: increment active count
    Service->>Executor: execute ScriptParams
    Observer->>Counter: any()
    Counter-->>Observer: true while execution is active
    Executor-->>Service: process result
    Service->>Counter: decrement via Running drop
    Service-->>Caller: RmmResult
```

## Error And Outcome Semantics

Services Execution distinguishes several outcome dimensions:

- **Process result:** represented by `exit_code`, `stdout`, and `stderr`.
- **Timeout:** represented by `timed_out`.
- **Startup failure:** represented by return code `85` and a populated `error` copied from executor standard error.
- **Unsupported platform:** represented by return code `85` and the fixed `unsupported platform` error.
- **Elapsed duration:** represented by `execution_time_ms` for both successful and failed executions.

The service does not retry, persist, publish, or otherwise reinterpret the result. Those concerns belong to surrounding client services and delivery components.

## Integration Boundaries

Services Execution depends directly on:

- The client execution models, especially `ExecutionRequest`, `RmmResult`, `PrivilegeLevel`, and Windows `PrivilegePolicy`.
- The executor abstraction, including `ScriptParams`, `Privilege`, and the platform-specific `execute_script` implementation.
- Rust's atomic and time primitives for activity tracking and duration measurement.
- The tracing subsystem on supported platforms for execution and startup-failure logs.

It is designed to be used by the broader OpenFrame client execution and listener pipeline. The module itself has no network, database, or message-broker responsibility; it receives an already-decoded request and returns an in-memory result.

## Testing Considerations

The implementation includes platform-specific test modules:

- Unix tests are included through `execution_service_tests.rs`.
- Windows tests are included through `execution_service_windows_tests.rs`.

The `running_for_tests` method is compiled only for tests and returns the same tracking guard used by production execution. This allows tests to assert running-state behavior without launching a real script. Tests should cover timeout normalization, privilege mapping, active-state transitions, startup-failure handling, metadata preservation, and unsupported-platform behavior where applicable.

## Operational Summary

For operators and maintainers, the important runtime properties are:

- A zero timeout means the service's default of 15 minutes, not an immediate timeout.
- Very large timeout values are bounded to the executor's `u32`-second interface.
- The service counts every in-flight execution and releases the count through RAII.
- Return code `85` indicates that execution did not start or is unsupported, rather than an ordinary script exit result.
- Standard output and standard error are returned unchanged from the executor.
- Execution duration is measured for all supported-platform outcomes.
- The service is cross-platform at the API level, but actual execution support is implemented for Unix and Windows.
