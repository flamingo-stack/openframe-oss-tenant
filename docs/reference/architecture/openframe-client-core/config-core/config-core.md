# Config Core

Config Core is the OpenFrame client configuration module that centralizes service-stop timing, retry, timeout, and executable-replacement budgets. It is implemented in the Rust `openframe_agent_lib` client library and consumed at runtime by the tenant's OpenFrame client service.

The module has two distinct responsibilities:

- `service_stop`: exposes platform-neutral constants used primarily by Windows process and service lifecycle code.
- Legacy configuration models: defines serializable `Configuration` and `LoggingConfig` values with a default logging policy. These models are retained for compatibility and are currently unused by the client.

The implementation is maintained in the [OpenFrame OSS Library Config Core source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/config/mod.rs).

## Module Position

Config Core belongs to the `openframe-client-core` client library. It is not an HTTP endpoint or independently deployed service. Instead, it supplies shared policy values and data structures to process management, service adapters, updater code, and logging-related configuration paths in the client.

The tenant repository consumes the OpenFrame client library artifact `openframe_agent_lib` at version `v0.0.5`. The configuration module therefore executes inside whichever OpenFrame client binary or service embeds that library.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Config["Config Core"]
    Config --> Stop["Service and Process Stop Logic"]
    Config --> Update["Binary Replacement and Restart Logic"]
    Config --> Legacy["Legacy Serializable Logging Models"]
    Stop --> Platform["Platform Service Adapters"]
    Update --> Platform
```

## Responsibilities

### Service Stop Policy

The `service_stop` submodule provides constants for bounded lifecycle operations:

- polling process and service state
- allowing graceful shutdown before force termination
- limiting force-kill retries
- retrying Windows Service Control Manager operations
- bounding blocking service-control calls
- waiting for replaced executables to become available
- limiting binary synchronization and guarded tool restarts
- limiting concurrent in-flight service-control operations

The constants are compiled in the shared module even though they are referenced only on Windows in the current implementation. The submodule explicitly allows dead code for platforms that do not use those values.

### Legacy Configuration Models

`Configuration` contains a `LoggingConfig` value. `LoggingConfig` describes four logging settings:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `level` | `String` | `info` | Logging severity threshold. |
| `json` | `bool` | `true` | Whether structured JSON logging is enabled. |
| `rotation_size_mb` | `u64` | `10` | Log-file rotation size threshold in megabytes. |
| `max_files` | `u32` | `5` | Maximum number of retained log files. |

Both models derive `Debug`, `Clone`, `Serialize`, and `Deserialize`. `Configuration::default()` constructs the logging policy shown above. The source marks these models as legacy and allows dead code, so new integrations should not assume that they are the active runtime logging configuration path.

## Public Components

### `Configuration`

`Configuration` is a serializable top-level configuration structure with one field, `logging: LoggingConfig`. It provides a typed container for the legacy logging settings.

### `LoggingConfig`

`LoggingConfig` stores the legacy logging level, JSON output choice, rotation threshold, and retention count. It is cloneable and serializable for callers that still exchange configuration values in structured form.

### `service_stop`

`service_stop` is a constants-only policy namespace. Its values do not perform work and do not own process or service state. Consumers apply the values in platform, updater, and service-management operations.

### `service_stop` Constants

| Constant | Type | Value | Operational Role |
| --- | --- | ---: | --- |
| `PROCESS_CHECK_INTERVAL_MS` | `u64` | `500` | Poll interval for process or service state. |
| `GRACEFUL_SHUTDOWN_TIMEOUT_SECS` | `u64` | `5` | Grace period before force-kill escalation. |
| `FORCE_KILL_TIMEOUT_SECS` | `u64` | `3` | Wait after force-killing for process exit. |
| `MAX_KILL_RETRIES` | `u32` | `3` | Maximum force-kill attempts per process. |
| `SERVICE_STOP_MAX_ATTEMPTS` | `u32` | `20` | Maximum service-state polling attempts. |
| `SERVICE_FORCE_KILL_MAX_ATTEMPTS` | `u32` | `6` | Maximum force-kill rounds for a stuck service. |
| `SERVICE_STOP_CALL_TIMEOUT_SECS` | `u64` | `10` | Cap for a blocking service stop call. |
| `SERVICE_START_RETRY_DELAYS_SECS` | `[u64; 5]` | `[1, 2, 4, 8, 15]` | Backoff delays between service-start attempts. |
| `BINARY_SYNC_TIMEOUT_SECS` | `u64` | `30` | Cap for synchronizing a written binary to storage. |
| `EXEC_UNLOCK_WAIT_SECS` | `u64` | `30` | Maximum wait for exclusive access to a newly written executable. |
| `EXEC_UNLOCK_POLL_INTERVAL_MS` | `u64` | `250` | Poll interval for the executable-unlock probe. |
| `SCM_QUERY_TIMEOUT_SECS` | `u64` | `10` | Cap for Service Control Manager queries. |
| `SERVICE_START_CALL_TIMEOUT_SECS` | `u64` | `30` | Cap for a blocking service-start call. |
| `SCM_QUERY_MAX_CONSECUTIVE_FAILURES` | `u32` | `2` | Consecutive query failures before escalation. |
| `TOOL_RESTART_TIMEOUT_SECS` | `u64` | `600` | Overall cap for a guarded tool restart. |
| `SCM_MAX_IN_FLIGHT` | `usize` | `4` | Maximum number of concurrent blocking Service Control Manager calls. |

## Lifecycle Policy

The constants establish a layered shutdown and restart policy rather than a single timeout. A normal shutdown receives a grace period, then force-kill attempts are bounded. Service operations have separate call, polling, retry, and concurrency limits so a stalled Service Control Manager cannot hold the client indefinitely.

```mermaid
flowchart TD
    Start["Stop or Restart Requested"] --> Grace["Allow Graceful Shutdown"]
    Grace -->|"Within 5 seconds"| Exit["Process or Service Exits"]
    Grace -->|"Still Running"| Force["Attempt Force-Kill"]
    Force --> Poll["Poll State Every 500 ms"]
    Poll -->|"Exited"| Exit
    Poll -->|"Not Exited"| Retry["Retry Up to 3 Times"]
    Retry -->|"Budget Available"| Force
    Retry -->|"Budget Exhausted"| Failure["Escalate Failure"]
```

For Windows services, the service adapter can apply an additional bounded sequence: cap each blocking Service Control Manager call, poll for state changes, retry starts with exponential-style delays, and escalate after consecutive query failures. The module does not decide the final recovery action; it supplies the budgets used by the caller.

## Executable Replacement And Restart

Updater flows use several independent limits to avoid leaving a partially replaced client or a permanently held tool lock:

1. A written binary may spend up to 30 seconds in synchronization.
2. The updater may wait up to 30 seconds for the executable to become exclusively openable, polling every 250 milliseconds.
3. A guarded tool restart has a 600-second overall cap.
4. At most four blocking Service Control Manager calls may be in flight.

```mermaid
sequenceDiagram
    participant Updater
    participant Config as Config Core
    participant FileSystem
    participant Service as Service Adapter
    Updater->>Config: Read replacement and restart budgets
    Updater->>FileSystem: Write replacement executable
    FileSystem-->>Updater: Binary written
    Updater->>FileSystem: Wait for exclusive executable access
    FileSystem-->>Updater: Executable unlocked or timeout
    Updater->>Service: Start or restart service
    Service-->>Updater: Running, retryable failure, or timeout
    Updater->>Config: Apply overall restart budget
```

## Configuration Defaults

The legacy default path is deterministic:

```mermaid
flowchart TD
    Create["Create Configuration"] --> Default["Configuration::default()"]
    Default --> Logging["Create LoggingConfig"]
    Logging --> Level["level = info"]
    Logging --> Json["json = true"]
    Logging --> Rotation["rotation_size_mb = 10"]
    Logging --> Retention["max_files = 5"]
```

These defaults describe the legacy model only. They do not prove that every active logging backend uses these values. Runtime logging initialization is a separate concern and may obtain its effective settings from other client services or deployment configuration.

## Integration Boundaries

Config Core is intentionally small and passive:

- It does not open files, create threads, contact NATS, call an API, or manage a service itself.
- It does not own process state, service state, retry counters, or restart locks.
- It centralizes constants so platform-specific callers use consistent operational budgets.
- It exposes serializable models without coupling the module to a persistence format in the supplied implementation.

The surrounding client modules provide the active behavior. In particular, service adapters and platform service code consume lifecycle budgets, while updater code uses binary synchronization and executable-unlock limits. Logging components may still encounter the legacy models, but the source explicitly identifies them as currently unused.

## Failure And Recovery Semantics

The values in Config Core define when a caller should stop waiting, not how it should recover. A consumer should distinguish at least these outcomes:

| Outcome | Meaning | Typical Caller Action |
| --- | --- | --- |
| Graceful completion | The process or service stopped within the normal window. | Continue replacement, shutdown, or restart. |
| Retryable state | A process, service query, or start operation did not complete yet, but budget remains. | Poll or retry using the relevant interval or delay. |
| Timeout | A blocking operation exceeded its cap. | Cancel, release the guarded resource, and escalate. |
| Budget exhaustion | Retries, polls, or the overall restart window are consumed. | Report failure and avoid unbounded waiting. |
| Query failure threshold | Consecutive Service Control Manager queries failed. | Stop polling and escalate rather than masking a wedged control plane. |

The module's separation of per-call, per-operation, and overall budgets is important: increasing one timeout does not automatically increase the others.

## Platform Considerations

Although the constants are defined in a common Rust module, their documented use is primarily Windows-specific. The source permits dead code because non-Windows builds may not reference Service Control Manager settings. Consumers should preserve platform guards when adding new uses so unsupported operating systems do not acquire accidental service-management dependencies.

The constants should also be treated as policy values rather than user-facing configuration. They are compile-time constants, so changing them requires rebuilding the library and the client binary that embeds it.

## Maintenance Guidance

When changing Config Core:

1. Confirm whether the value is a per-call timeout, a polling budget, a retry budget, or an overall operation cap.
2. Check the caller's failure and cleanup paths so timeout changes cannot retain locks, flags, or temporary files.
3. Preserve units in names and comments. Millisecond and second values are intentionally explicit.
4. Re-evaluate aggregate wait time when modifying polling attempts or retry delays.
5. Keep Windows-only constants behind appropriate platform usage and retain the dead-code allowance when necessary.
6. Treat the legacy configuration structs separately from active logging initialization until their consumers are verified.

## Summary

Config Core is the policy layer for bounded client lifecycle operations. Its `service_stop` constants prevent process, executable, and Windows service operations from waiting indefinitely, while `Configuration` and `LoggingConfig` preserve a typed legacy logging configuration shape with stable defaults. The module contains no active orchestration; its value is the consistent, auditable timing contract consumed by the OpenFrame client runtime.
