# Config Core

## Introduction

Config Core is the configuration module used by the OpenFrame client runtime. It centralizes two kinds of configuration concerns:

- **Service-stop timing policy:** platform-independent constants that bound process shutdown, Windows Service Control Manager operations, executable replacement, and guarded tool restarts.
- **Legacy logging configuration:** serializable Rust structures that provide a default logging profile for compatibility with older configuration consumers.

The implementation is supplied by the OpenFrame OSS Library `openframe_agent_lib` and is run by this repository's OpenFrame client. The source of truth is [`clients/openframe-client/src/config/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/config/mod.rs).

## Module Position

Config Core belongs to the Rust `openframe-client-core` module. It is a low-level policy module rather than a standalone service: client services and platform adapters use its values to make shutdown, restart, and replacement behavior finite and predictable.

```mermaid
flowchart TD
    ClientRuntime["OpenFrame Client Runtime"] --> ConfigCore["Config Core"]
    ConfigCore --> StopPolicy["Service Stop Policy"]
    ConfigCore --> LoggingModel["Legacy Logging Model"]
    StopPolicy --> ProcessOperations["Process Operations"]
    StopPolicy --> WindowsServices["Windows Service Operations"]
    StopPolicy --> BinaryReplacement["Binary Replacement"]
    StopPolicy --> ToolRestarts["Guarded Tool Restarts"]
    LoggingModel --> LoggingConsumers["Legacy Logging Consumers"]
```

## Source Structure

The module contains three documented core components and one declared child module:

| Component | Kind | Responsibility |
| --- | --- | --- |
| `Configuration` | Struct | Top-level serializable configuration container with a logging section. |
| `LoggingConfig` | Struct | Serializable logging settings: level, JSON output, rotation size, and retained file count. |
| `service_stop` | Module | Public timing, retry, concurrency, and timeout constants for stopping and restarting services and tools. |
| `update_config` | Child module | Declared by the module as a public submodule. Its implementation is outside the supplied core component excerpt. |

The module derives `Debug`, `Clone`, `Serialize`, and `Deserialize` for both configuration structs. This allows the legacy configuration model to be inspected, copied, and serialized or loaded through the surrounding client configuration mechanisms.

## Service Stop Policy

The `service_stop` module is a public namespace of constants. Its values are intentionally explicit so callers can share the same operational budgets instead of embedding different timeout and retry values in platform-specific code.

### Process Shutdown

| Constant | Value | Meaning |
| --- | ---: | --- |
| `PROCESS_CHECK_INTERVAL_MS` | `500` ms | Poll interval while checking process or service state. |
| `GRACEFUL_SHUTDOWN_TIMEOUT_SECS` | `5` s | Grace period before escalation to a force kill. |
| `FORCE_KILL_TIMEOUT_SECS` | `3` s | Maximum wait for a force-killed process to exit. |
| `MAX_KILL_RETRIES` | `3` | Maximum force-kill attempts per process. |

Together these values define a bounded escalation sequence: poll for state, allow graceful shutdown, force-kill if necessary, then retry the exit check a limited number of times.

### Windows Service Operations

| Constant | Value | Meaning |
| --- | ---: | --- |
| `SERVICE_STOP_MAX_ATTEMPTS` | `20` | Maximum polling attempts while waiting for a Windows service state change. |
| `SERVICE_FORCE_KILL_MAX_ATTEMPTS` | `6` | Maximum force-kill rounds for a stuck service. The margin accounts for automatic service restarts. |
| `SERVICE_STOP_CALL_TIMEOUT_SECS` | `10` s | Maximum time for a blocking service `stop()` call before escalation. |
| `SERVICE_START_RETRY_DELAYS_SECS` | `[1, 2, 4, 8, 15]` s | Backoff delays between service-start attempts. There are five delays and therefore up to six start attempts when the caller uses the sequence convention described by the source. |
| `SCM_QUERY_TIMEOUT_SECS` | `10` s | Maximum time for a blocking Service Control Manager status, configuration, or deletion query. |
| `SERVICE_START_CALL_TIMEOUT_SECS` | `30` s | Maximum time for a blocking `start()` call. |
| `SCM_QUERY_MAX_CONSECUTIVE_FAILURES` | `2` | Consecutive Service Control Manager query failures before polling stops and escalation begins. |
| `SCM_MAX_IN_FLIGHT` | `4` | Maximum number of in-flight blocking Service Control Manager calls. |

These limits protect asynchronous client tasks from a wedged Service Control Manager. They also prevent a service operation from waiting indefinitely when the operating system cannot complete a state transition.

### Executable Replacement

| Constant | Value | Meaning |
| --- | ---: | --- |
| `BINARY_SYNC_TIMEOUT_SECS` | `30` s | Maximum time allowed for syncing a written binary. A slower disk produces a warning rather than an unbounded wait. |
| `EXEC_UNLOCK_WAIT_SECS` | `30` s | Maximum time to wait for a newly written executable to become exclusively openable. |
| `EXEC_UNLOCK_POLL_INTERVAL_MS` | `250` ms | Probe interval while waiting for the executable to be released by a writer or antivirus scanner. |

These values are used around update and replacement workflows where the client must distinguish a temporarily locked executable from a permanently failed replacement.

### Guarded Tool Restart

| Constant | Value | Meaning |
| --- | ---: | --- |
| `TOOL_RESTART_TIMEOUT_SECS` | `600` s | Overall cap for a guarded tool restart, including cleanup of the updating flag and tool lock. |

The ten-minute cap is the outer boundary for restart coordination. It ensures that a failed or stalled restart cannot leave the client permanently holding update-related state.

## Logging Configuration Model

`Configuration` is the top-level legacy configuration structure:

```rust
pub struct Configuration {
    pub logging: LoggingConfig,
}
```

`LoggingConfig` contains the following fields:

| Field | Type | Default | Purpose |
| --- | --- | --- | --- |
| `level` | `String` | `"info"` | Default logging verbosity. |
| `json` | `bool` | `true` | Enables structured JSON logging in the default profile. |
| `rotation_size_mb` | `u64` | `10` | Size threshold for log rotation, expressed in megabytes. |
| `max_files` | `u32` | `5` | Maximum number of rotated log files retained by the default profile. |

The `Default` implementation creates a `Configuration` containing this logging profile. The source explicitly labels both structs as legacy and currently unused, so new runtime behavior should not be inferred from these defaults alone. Consumers should verify the active logging initialization path before treating the fields as authoritative.

## Operational Flow

The service-stop constants participate in bounded shutdown and restart flows. Config Core does not perform the operations itself; it supplies the policy values to the process, service, binary, and tool-management components that do.

```mermaid
flowchart TD
    Operation["Stop or Restart Request"] --> Poll["Poll State"]
    Poll --> Graceful["Allow Graceful Shutdown"]
    Graceful -->|"State Reached"| Complete["Complete Operation"]
    Graceful -->|"Timeout"| ForceKill["Force Kill"]
    ForceKill --> ExitCheck["Check Process or Service Exit"]
    ExitCheck -->|"Exited"| Complete
    ExitCheck -->|"Still Running"| RetryGate{{"Retries Remaining?"}}
    RetryGate -->|"Yes"| ForceKill
    RetryGate -->|"No"| Failure["Escalate or Report Failure"]
```

For Windows services, the same general flow is extended with bounded Service Control Manager calls, state polling, retry delays for starts, consecutive-query-failure detection, and a limit on concurrent blocking calls.

## Component Interaction

The module's interaction boundary is deliberately narrow:

1. A client operation requests a stop, start, replacement, or guarded restart.
2. The platform or service layer reads the relevant `service_stop` constant.
3. The operation applies the timeout, polling interval, retry count, backoff, or concurrency limit.
4. The caller either completes successfully or returns control after the configured budget is exhausted.
5. Legacy configuration consumers can construct or deserialize `Configuration` and access its `LoggingConfig`, although the source marks this model as unused.

```mermaid
sequenceDiagram
    participant Caller as Client Operation
    participant Policy as Config Core
    participant Platform as Platform Adapter
    participant Target as Process or Service
    Caller->>Policy: Read stop or restart budget
    Policy-->>Caller: Return timeout, retry, or polling constant
    Caller->>Platform: Execute bounded operation
    Platform->>Target: Stop, start, replace, or query state
    Target-->>Platform: State or operation result
    Platform-->>Caller: Success, retryable state, or failure
```

## Platform Considerations

The constants are declared in common Rust source, but the source notes that the `SERVICE_*` values are referenced only on Windows. The module therefore permits platform-conditional dead code for those values. This design keeps policy names available from one configuration namespace while allowing Unix and macOS implementations to compile without requiring Windows service logic.

The process, executable, and generic restart values remain useful to cross-platform client operations. Platform adapters should preserve the intended distinction between:

- a polling interval, which controls how often state is observed;
- an operation timeout, which bounds one blocking call;
- a retry count, which bounds repeated attempts; and
- an overall timeout, which bounds the complete workflow.

## Reliability And Safety Properties

Config Core contributes several reliability guarantees:

- **Finite waits:** every documented blocking operation has a timeout or bounded polling budget.
- **Controlled escalation:** graceful shutdown precedes force-kill behavior.
- **Bounded retries:** process kills, service starts, and Service Control Manager queries cannot retry forever.
- **Concurrency protection:** `SCM_MAX_IN_FLIGHT` limits the number of blocked Service Control Manager calls.
- **Update cleanup:** the guarded tool restart budget is intended to guarantee release of update flags and tool locks.
- **Serializable legacy settings:** logging configuration can be represented as data and transported through serialization-compatible boundaries.

These guarantees are policy-level properties. Correct behavior still depends on callers applying the constants to every relevant blocking or retrying operation.

## Maintenance Guidance

When changing this module:

1. Treat each timeout and retry value as an operational contract. Update callers and tests that rely on the budget.
2. Preserve units in constant names and documentation. Millisecond and second values are intentionally distinguished.
3. Keep platform-specific assumptions explicit, especially for Windows Service Control Manager operations.
4. Consider the aggregate duration of retry arrays, per-call timeouts, and polling loops rather than evaluating each value in isolation.
5. Do not assume `Configuration` or `LoggingConfig` represents the active logging system without checking the current logging initialization path; the source marks both structures as legacy and unused.
6. Keep serialization compatibility in mind when modifying the public configuration structs or their field types.

## Summary

Config Core is a small but important policy boundary in the OpenFrame client. Its `service_stop` namespace standardizes bounded process, service, executable, and tool-restart behavior, while `Configuration` and `LoggingConfig` preserve a serializable legacy logging model with safe defaults. The module performs no orchestration itself; it gives the surrounding client and platform layers consistent values with which to implement reliable, finite operations.
