# Execution Service

The Execution Service is the client-side execution boundary for running remote-management scripts on an enrolled machine. It accepts an `ExecutionRequest`, selects the platform executor and effective privilege, runs the script asynchronously, and returns an `RmmResult` containing output, status, timing, and correlation metadata.

The module is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The repository consumes that artifact at version `v0.0.5`. The implementation source is [execution_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/execution_service.rs).

## Purpose And Scope

Execution Service provides a small, concurrency-safe orchestration layer rather than a shell implementation of its own. Its responsibilities are to:

- Track how many scripts are currently running.
- Convert request timeout and privilege information into executor parameters.
- Delegate process creation to the Unix or Windows executor.
- Measure elapsed execution time.
- Normalize executor results into the client’s `RmmResult` contract.
- Report unsupported platforms as a structured execution failure.

The service does not define the transport protocol, subscribe to NATS directly, persist results, or interpret script business logic. Those concerns belong to the execution listener, message publisher, result store, and execution model layers surrounding it.

## Position In The Client

Execution Service sits between message-driven execution handling and operating-system process execution. An execution listener receives and decodes an execution message, then invokes the service. The service delegates to a platform-specific executor and returns a result that can be persisted and published by the surrounding client pipeline.

```mermaid
flowchart LR
    Listener["Execution Listener"] -->|"ExecutionRequest"| Service["Execution Service"]
    Service -->|"ScriptParams"| Unix["Unix Executor"]
    Service -->|"ScriptParams"| Windows["Windows Executor"]
    Unix -->|"ExecResult"| Service
    Windows -->|"ExecResult"| Service
    Service -->|"RmmResult"| Store["Result Store"]
    Store --> Publisher["NATS Result Publisher"]
```

The listener is configured with `ExecutionService`, `NatsConnectionManager`, `NatsMessagePublisher`, `AgentConfigurationService`, and `ResultStore`. Its `start` method runs a reconnecting asynchronous listener loop, while the service remains focused on one execution at a time.

## Main Components

### ExecutionService

`ExecutionService` is clonable and contains an `Arc<AtomicUsize>` counter named `running`. Cloning the service shares the counter, so multiple listener tasks or service handles observe the same number of active executions.

Its public operations are:

| Operation | Purpose |
| --- | --- |
| `new` | Creates a service with an empty running-execution counter. |
| `running_scripts` | Returns a read-only `RunningScripts` view over the shared counter. |
| `execute` | Runs one request and returns an `RmmResult`. |

### RunningScripts

`RunningScripts::any` performs an acquire load of the shared counter and returns `true` when at least one script is active. This supports lifecycle and shutdown decisions without exposing the counter itself.

The counter is incremented before execution begins and decremented through the `Drop` implementation of an internal `Running` guard. Because the guard is held for the full duration of `execute`, normal returns and early error paths both release the count.

### ExecutionRequest

`ExecutionRequest` is the input contract. It contains:

| Field | Role |
| --- | --- |
| `execution_id` | Correlates the request with its result. |
| `code` | Script source to execute. |
| `shell` | Requested script shell or interpreter. |
| `privilege` | Requested user-level or administrative execution level. |
| `args` | Arguments passed to the script. |
| `timeout_secs` | Maximum execution duration, with service-level normalization. |
| `env_vars` | Environment variables passed to the child process. |
| `script_id` | Optional persistent script identifier. |
| `schedule_id` | Optional schedule identifier. |
| `privilege_policy` | Windows policy that can preserve the request or force interactive elevation. |

### RmmResult

`RmmResult` is the output contract. It includes the execution and machine identifiers, standard output and error, process exit code, elapsed time in milliseconds, timeout state, and an optional error string. Optional `script_id` and `schedule_id` values are copied from the request so scheduled and ad hoc executions remain distinguishable after delivery.

## Execution Flow

The following sequence describes the normal request path.

```mermaid
sequenceDiagram
    participant L as Execution Listener
    participant S as Execution Service
    participant E as Platform Executor
    participant R as Result Store
    participant P as NATS Publisher
    L->>S: Receive ExecutionRequest
    S->>S: Increment running counter
    S->>S: Normalize timeout and privilege
    S->>E: Execute ScriptParams
    E-->>S: Return ExecResult
    S->>S: Measure elapsed time
    S-->>L: Return RmmResult
    L->>R: Enqueue execution result
    R->>P: Publish when delivery is available
```

### Request Admission

`execute` first acquires a `Running` guard and starts an `Instant`. The guard increments the shared counter on creation. This makes an execution visible to `running_scripts().any()` before any operating-system work begins.

### Timeout Normalization

A request timeout of `0` is interpreted as the default maximum of 900 seconds. Nonzero values are capped at `u32::MAX` before being passed to the executor, matching the executor timeout representation while preventing an overflowing conversion from `u64`.

### Privilege Resolution

The requested privilege is translated into the executor’s privilege model:

- `PrivilegeLevel::User` maps to executor `User`.
- `PrivilegeLevel::Admin` maps to executor `Agent` on supported platforms.
- On Windows, `PrivilegePolicy::InteractiveElevated` overrides the requested level and selects executor `ElevatedUser`.
- On Unix, the privilege policy does not add an interactive-elevation branch; the requested level is mapped directly.

```mermaid
flowchart TD
    Request["Execution Request"] --> Platform{"Platform"}
    Platform -->|"Unix"| UnixLevel["Map User or Admin to User or Agent"]
    Platform -->|"Windows"| Policy{"Interactive Elevated?"}
    Policy -->|"Yes"| Elevated["Use Elevated User"]
    Policy -->|"No"| WindowsLevel["Map User or Admin to User or Agent"]
    UnixLevel --> Params["Build Script Parameters"]
    Elevated --> Params
    WindowsLevel --> Params
```

### Platform Delegation

On Unix, the executor resolves the operating-system account, normalizes line endings, writes a temporary script, applies arguments and environment variables, configures process setup, and waits with a timeout. The temporary file is protected by a cleanup guard.

On Windows, the executor resolves the requested PowerShell or command interpreter, writes a temporary script, waits for the file to become readable, and runs it either normally or through the appropriate interactive elevation mode. Unsupported shells produce a spawn error result.

The service does not branch on individual Unix distributions or Windows versions. Platform-specific behavior is isolated behind the executor interface selected at compile time.

### Result Construction

After the executor returns, the service creates an `RmmResult` using:

- The request execution identifier.
- The supplied machine identifier.
- Executor `stdout`, `stderr`, return code, and timeout flag.
- The elapsed duration converted to milliseconds.
- Optional script and schedule identifiers.

An executor return code of `85` is treated specially. The service logs that the script did not start and copies the executor standard error into the result’s `error` field. Other return codes remain process outcomes and do not automatically populate `error`.

On platforms that are neither Unix nor Windows, the service does not attempt execution. It returns exit code `85`, `timed_out: false`, empty standard output, a standard error message explaining that execution is unsupported, and an `unsupported platform` error.

## Concurrency And Lifecycle

The service uses atomic operations rather than a mutex for its active-execution state:

- `fetch_add` with acquire-release ordering marks an execution as active.
- `load` with acquire ordering lets observers query whether work exists.
- `fetch_sub` with acquire-release ordering removes the execution when the guard is dropped.

This state is a count, not a queue or scheduler. The service does not impose a concurrency limit; any admission control must be provided by the caller or by a higher-level listener and delivery design.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: execute starts
    Running --> Running: another request starts
    Running --> Idle: final guard drops
    Running --> Running: one guard drops while others remain
```

The `Running` guard is intentionally private. Callers receive only `RunningScripts`, which prevents external code from changing the count without actually owning an execution.

## Error And Outcome Semantics

Execution outcomes fall into four broad categories:

| Situation | Result behavior |
| --- | --- |
| Script completes normally | Preserve output, error output, return code, and duration. |
| Script exceeds the timeout | Preserve executor output and set `timed_out` according to the executor result. |
| Script cannot start | For return code `85`, preserve standard error in both `stderr` and `error`. |
| Platform cannot execute scripts | Return a structured unsupported-platform result with code `85`. |

The service returns a result instead of propagating an execution failure as a Rust error. This keeps execution failures representable over the client’s result-delivery path and allows the caller to correlate failures with the original execution request.

## Integration Responsibilities

### Execution Listener

The execution listener owns message reception and retry or reconnection behavior. Its constructor receives an `ExecutionService`, and its long-running `start` method recreates the listening loop after stream termination or NATS client replacement. The service should therefore be treated as an execution dependency of the listener, not as the transport subscriber itself.

### Result Store And Publisher

The execution listener also receives a result store, a NATS message publisher, and a flush notification. These surrounding components are responsible for accepting the `RmmResult`, making it durable or retryable as configured, and publishing it when connectivity is available. Execution Service only constructs the result and does not decide delivery policy.

### Configuration And Identity

The caller supplies `machine_id` to `execute`. Execution Service does not retrieve or persist that identity, and it does not load shell configuration or credentials. The listener and client configuration services must provide the correct machine identity and request values.

## Operational Considerations

- A timeout of zero means 15 minutes, not unlimited execution.
- A timeout larger than the executor’s `u32` range is bounded before process execution.
- The active counter reflects work currently inside `execute`, including process setup and result construction.
- A script that fails to spawn can have both a nonzero exit code and an `error` value.
- Output can be returned even when the command exits unsuccessfully.
- The service supports Unix and Windows execution paths only; other targets return a deterministic unsupported result.
- Temporary script cleanup is handled by platform executor guards, including failure paths after temporary-file creation.

## Testing Surface

The implementation exposes `running_for_tests` only when compiling tests. It returns the same internal tracking guard used by `execute`, allowing tests to verify active-script visibility and automatic decrement behavior without launching a real process.

The platform-specific execution behavior is tested in separate Unix and Windows test modules selected with conditional compilation. This mirrors the production split and keeps privilege and process-launch assertions platform appropriate.

## Summary

Execution Service is the execution seam of the OpenFrame client. It combines request metadata, timeout policy, privilege mapping, platform-specific process execution, timing, and concurrency tracking into a stable `RmmResult`. Transport, persistence, retry, and publication remain outside the module, allowing the same service to be used by the reconnecting execution listener while keeping operating-system concerns isolated in the Unix and Windows executors.
