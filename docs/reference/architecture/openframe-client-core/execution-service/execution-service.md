# Execution Service

The Execution Service is the client-side execution boundary for remote scripts. It accepts an `ExecutionRequest`, translates its execution policy into platform-specific process parameters, delegates process creation to the Unix or Windows executor, and returns an `RmmResult` containing output, status, timing, and scheduling metadata.

The service runs in the OpenFrame client supplied by the `openframe_agent_lib` artifact. Its implementation is maintained in the [OpenFrame OSS Library execution service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/execution_service.rs).

## Purpose And Scope

The Execution Service provides five responsibilities:

- Track how many scripts are currently running.
- Normalize request settings into executor parameters.
- Apply platform-specific privilege behavior.
- Execute scripts asynchronously with a bounded timeout.
- Convert executor output into the wire-level `RmmResult`.

It does not own message transport, result delivery, durable result storage, or the user-facing command channel. Those concerns surround the service. The execution listener receives execution work and coordinates transport and result persistence, while the executor modules perform operating-system process work.

## Position In The Client

The service is part of the `openframe-client-core` library consumed by this repository's client application. At runtime, an execution message is decoded into an `ExecutionRequest`, passed to the Execution Service, and converted into a result that can be persisted or published by the surrounding listener and delivery services.

```mermaid
flowchart LR
    ControlPlane["Control Plane"] -->|"Execution message"| Listener["Execution Listener"]
    Listener -->|"ExecutionRequest"| Service["Execution Service"]
    Service -->|"ScriptParams"| Executor["Platform Executor"]
    Executor -->|"ExecResult"| Service
    Service -->|"RmmResult"| Listener
    Listener -->|"Persist or publish"| Results["Result Store and Publisher"]
```

The service is deliberately small and stateless with respect to script content. Its only retained state is an atomically updated running-script count shared through `Arc`, which allows other client components to query whether execution is active without inspecting individual processes.

## Main Components

### Execution Service

`ExecutionService` owns an `Arc<AtomicUsize>` counter. It is `Clone` and has a default constructor, so a service handle can be passed to asynchronous components without copying execution state.

Its public operations are:

- `new()` creates an empty service with no running scripts.
- `running_scripts()` returns a `RunningScripts` observer.
- `execute(request, machine_id)` runs one request and returns an `RmmResult`.

### Running Scripts Observer

`RunningScripts` is a lightweight clone of the same counter. Its `any()` method performs an acquire load and returns `true` when at least one execution is active. This is useful for shutdown, lifecycle, or coordination logic that must avoid stopping the client while work is in progress.

The counter is guarded by an RAII helper named `Running`. `execute()` increments the counter before doing any work, and dropping the helper decrements it. This ensures that normal completion, executor errors, unsupported-platform returns, and future early-return paths all release their running state.

### Execution Request

`ExecutionRequest` supplies the execution identity and process inputs:

| Field | Role |
| --- | --- |
| `execution_id` | Correlates the request with its result. |
| `code` | Script source to execute. |
| `shell` | Requested interpreter, such as PowerShell, CMD, Bash, Python, Nushell, or Shell. |
| `privilege` | Requested user-level or administrative execution. |
| `args` | Positional arguments passed to the script. |
| `timeout_secs` | Maximum execution duration; zero selects the service default. |
| `env_vars` | Environment variables forwarded to the child process. |
| `script_id` | Optional script identity retained in the result. |
| `schedule_id` | Optional schedule identity retained in the result. |
| `privilege_policy` | Windows-specific policy controlling whether interactive elevation is used. |

### Executor Parameters And Result

The service maps the request to `ScriptParams`. This narrows the request to the executor contract: script text, shell name, arguments, a `u32` timeout, resolved privilege, and environment variables.

The platform executor returns `ExecResult` with standard output, standard error, an integer return code, and a timeout flag. The service adds request and machine identity, elapsed time, optional error information, and optional script or schedule identifiers to produce `RmmResult`.

## Execution Flow

```mermaid
flowchart TD
    Start["Receive ExecutionRequest"] --> Track["Increment running counter"]
    Track --> Clock["Start elapsed-time timer"]
    Clock --> Timeout["Resolve timeout"]
    Timeout --> Privilege["Resolve platform privilege"]
    Privilege --> Params["Build ScriptParams"]
    Params --> Run["Run platform executor"]
    Run --> Result["Receive ExecResult"]
    Result --> StartFailure{{"Return code is 85?"}}
    StartFailure -->|"Yes"| Error["Record executor stderr as error"]
    StartFailure -->|"No"| NoError["Leave error unset"]
    Error --> Build["Build RmmResult"]
    NoError --> Build
    Build --> Release["Drop running guard"]
    Release --> Done["Return result"]
```

### Timeout Resolution

The service applies the following policy before calling the executor:

- A request timeout of `0` becomes `900` seconds, or fifteen minutes.
- A nonzero timeout is capped at the maximum representable `u32` value because the executor contract uses `u32`.
- The resolved value is passed to the platform executor, which enforces the process timeout.

The service measures elapsed time independently with `Instant`. The resulting duration is recorded as `execution_time_ms`, regardless of whether the process succeeds, times out, fails to start, or is unsupported on the current platform.

### Privilege Resolution

The request's `PrivilegeLevel` has two values: `User` and `Admin`. On Unix, the service maps these to the executor's `User` and `Agent` privileges respectively.

On Windows, the base mapping is the same, but `PrivilegePolicy::InteractiveElevated` overrides the requested level with `ElevatedUser`. `PrivilegePolicy::AsRequested` preserves the base mapping. This separates the requested authorization level from the Windows mechanism used to launch an interactive elevated process.

```mermaid
flowchart TD
    Request["ExecutionRequest"] --> Platform{{"Target platform?"}}
    Platform -->|"Unix"| UnixLevel["User maps to User, Admin maps to Agent"]
    Platform -->|"Windows"| Policy{{"Interactive elevation requested?"}}
    Policy -->|"Yes"| Elevated["Use ElevatedUser"]
    Policy -->|"No"| WindowsLevel["Use base User or Agent mapping"]
    UnixLevel --> Executor["Platform Executor"]
    Elevated --> Executor
    WindowsLevel --> Executor
```

## Platform Execution

### Unix Execution

The Unix executor resolves the operating-system identity associated with the selected privilege, normalizes line endings, writes the script to a temporary file, and arranges cleanup through a temporary-file guard. It then builds the shell command, applies environment variables, configures process startup, and executes with the resolved timeout.

This means the Execution Service does not directly invoke a shell or manipulate Unix process credentials. It supplies the normalized `ScriptParams` and relies on the executor to implement those platform details.

### Windows Execution

The Windows executor resolves a supported interpreter from the shell parameter. It supports the Windows interpreter choices represented by the executor, notably PowerShell and CMD. Unsupported shell names produce an executor startup error rather than launching an arbitrary process.

The executor writes the script to a temporary file, waits for it to become readable, and selects one of three launch modes:

- Normal execution for the agent privilege.
- Execution as the logged-on user for user privilege.
- Elevated interactive execution for elevated privilege.

The temporary file is cleaned up through an RAII guard after the executor returns.

### Unsupported Platforms

On platforms other than Unix and Windows, the service does not attempt process execution. It returns an `RmmResult` with:

- Empty standard output.
- Standard error set to `execution is not supported on this platform`.
- Exit code `85`.
- `timed_out` set to `false`.
- Error set to `unsupported platform`.

The request and machine identifiers, timing, script identifier, and schedule identifier are still preserved in the result.

## Result Semantics

`RmmResult` is the service's complete execution record:

| Result field | Meaning |
| --- | --- |
| `execution_id` | Original request execution identity. |
| `machine_id` | Client machine identity supplied to `execute()`. |
| `stdout` | Captured standard output from the process. |
| `stderr` | Captured standard error from the process. |
| `exit_code` | Process return code or the service's failure code. |
| `execution_time_ms` | Wall-clock duration measured by the service. |
| `timed_out` | Whether the executor terminated the process because of timeout. |
| `error` | Optional startup or service-level error detail. |
| `script_id` | Optional originating script identity. |
| `schedule_id` | Optional originating schedule identity. |

A return code of `85` is treated specially on supported platforms: the service copies the executor's standard error into `error` and logs that the script did not start. A normal nonzero exit code is not automatically placed in `error`; it remains represented through `exit_code`, `stdout`, and `stderr`.

## Concurrency And Lifecycle

The running counter is an activity indicator, not a scheduler or concurrency limiter. Multiple calls to `execute()` may increment it concurrently. Atomic acquire and release ordering provides safe observation across threads and asynchronous tasks.

The counter lifecycle is:

1. `execute()` calls the private tracking method.
2. The tracking method increments the shared counter.
3. The returned guard remains alive for the complete execution path.
4. The guard's `Drop` implementation decrements the counter.
5. `RunningScripts::any()` observes whether the count is greater than zero.

The implementation intentionally tracks service calls rather than process identifiers. The executor owns process creation and timeout behavior, while the service exposes only aggregate activity.

## Integration Boundaries

The Execution Service works with the following surrounding client areas:

- **Execution listener:** receives execution messages and owns the transport-facing orchestration around the service.
- **Execution models:** define `ExecutionRequest`, `RmmResult`, privilege enums, shell choices, and related execution messages.
- **Unix and Windows executors:** implement temporary script creation, interpreter selection, privilege application, environment forwarding, process execution, output capture, and timeout enforcement.
- **Result store and delivery services:** can persist, retry, publish, or settle the result after `execute()` returns.
- **Client lifecycle services:** can use `RunningScripts::any()` when deciding whether active execution prevents shutdown or restart.

These boundaries keep transport and durability concerns out of the execution primitive while preserving enough metadata for downstream correlation.

## Failure Handling

The service distinguishes several failure categories:

- **Script completed:** output and exit code are returned; `error` remains unset even when the exit code is nonzero.
- **Script timed out:** executor output and timeout state are returned, with duration recorded.
- **Script failed to start:** return code `85` causes the executor's stderr to be copied into `error`.
- **Unsupported shell on Windows:** the executor returns a startup error, which is represented through the executor result and the service's result conversion.
- **Unsupported operating system:** the service constructs a deterministic unsupported-platform result without calling an executor.
- **Temporary-file, privilege, or process setup failure:** the platform executor returns an execution failure result; the service still releases its running guard.

Because the running guard is dropped as the method exits, failures do not leave the aggregate activity indicator permanently set.

## Testing Considerations

The service exposes `running_for_tests()` only under test configuration. It returns the same drop-based tracking guard used by production execution, allowing tests to simulate an active script and verify `RunningScripts::any()` without starting a child process.

Useful behavioral tests should cover:

- A newly created service reports no running scripts.
- An active guard makes `any()` return `true`.
- Dropping the guard returns the service to an idle state.
- A zero timeout resolves to fifteen minutes.
- Oversized timeouts are capped to `u32::MAX`.
- Optional script and schedule identifiers are copied into results.
- Return code `85` populates the optional error field.
- Unsupported platforms return the documented deterministic result.
- Unix and Windows privilege policies select the expected executor privilege.

## Operational Summary

The Execution Service is the narrow runtime bridge between a remote execution request and a local operating-system process. It provides consistent correlation, timing, timeout normalization, privilege translation, output capture, and activity tracking while delegating platform-specific process behavior to the executor modules. Its result contract enables the client listener and delivery pipeline to handle execution outcomes without needing to understand how a script was launched.
