# Config Core

Config Core is the configuration module used by the OpenFrame client runtime. It centralizes two kinds of configuration:

- **Service-stop timing constants** used while stopping, replacing, force-killing, and restarting tools and operating-system services.
- **Legacy serializable configuration structs** that model logging settings and provide a default configuration.

The implementation is supplied at runtime by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned by this repository to version `0.0.5` for the Rust client dependency. The documented source is [Config Core in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/config/mod.rs).

## Purpose and Scope

Config Core is deliberately small and mostly declarative. It does not open files, read environment variables, contact services, or persist configuration. Instead, it gives the client a shared vocabulary for:

1. Bounding process and service lifecycle operations.
2. Controlling retries and polling cadence.
3. Limiting blocking operating-system service-manager calls.
4. Representing the client’s legacy logging configuration.

The `service_stop` module is the operationally important portion of the current implementation. `Configuration` and `LoggingConfig` remain available for compatibility and serialization, but the source marks them as legacy and currently unused.

## Architecture Overview

```mermaid
flowchart TD
    ClientRuntime["OpenFrame Client Runtime"] --> ConfigCore["Config Core"]
    ConfigCore --> StopPolicy["service_stop Timing Policy"]
    ConfigCore --> LegacyConfig["Legacy Configuration Models"]
    StopPolicy --> ProcessLifecycle["Process and Tool Lifecycle"]
    StopPolicy --> WindowsServices["Windows Service Operations"]
    StopPolicy --> BinaryReplacement["Binary Replacement and Restart"]
    LegacyConfig --> LoggingSettings["Logging Settings"]
```

Config Core is a dependency of client subsystems rather than an orchestration layer. Lifecycle implementations consume the exported constants when they need bounded waits or retry behavior. The legacy models provide a typed shape for logging configuration but do not themselves initialize logging.

## Module Components

### `service_stop` Module

The `service_stop` module exports timing and retry budgets as public constants. The source allows dead code because some constants are referenced only by Windows-specific code paths. This keeps the policy available to platform implementations without requiring every target platform to reference every value.

The policy covers five related concerns:

- **Polling:** how often to check process, executable, or service state.
- **Graceful shutdown:** how long to allow a normal stop before escalation.
- **Force termination:** how long to wait after force-killing and how many times to retry.
- **Service-manager protection:** timeouts and concurrency limits around blocking Windows Service Control Manager calls.
- **Restart protection:** an overall cap that prevents a guarded tool restart from holding locks or update state indefinitely.

### `Configuration` Struct

`Configuration` is a public, cloneable, serializable configuration model with one field:

| Field | Type | Meaning |
|---|---|---|
| `logging` | `LoggingConfig` | Logging behavior and rotation settings. |

The struct derives `Debug`, `Clone`, `Serialize`, and `Deserialize`. It has a `Default` implementation that creates a default `LoggingConfig`.

### `LoggingConfig` Struct

`LoggingConfig` is a public, cloneable, serializable model for logging settings:

| Field | Type | Default | Meaning |
|---|---:|---:|---|
| `level` | `String` | `info` | The configured logging level name. |
| `json` | `bool` | `true` | Whether structured JSON logging is enabled. |
| `rotation_size_mb` | `u64` | `10` | The configured log rotation size in megabytes. |
| `max_files` | `u32` | `5` | The maximum number of retained log files. |

The source labels these structs as legacy and currently unused. Consumers should therefore treat them as compatibility models, not as proof that the active logging subsystem reads these values.

## Service-Stop Policy Reference

All values below are exported from `service_stop`.

### Process and Tool Shutdown

| Constant | Type | Value | Role |
|---|---:|---:|---|
| `PROCESS_CHECK_INTERVAL_MS` | `u64` | `500` | Poll interval for process or service state. |
| `GRACEFUL_SHUTDOWN_TIMEOUT_SECS` | `u64` | `5` | Grace period before escalating a process to force-kill. |
| `FORCE_KILL_TIMEOUT_SECS` | `u64` | `3` | Maximum wait for a force-killed process to exit. |
| `MAX_KILL_RETRIES` | `u32` | `3` | Number of force-kill attempts per process. |
| `TOOL_RESTART_TIMEOUT_SECS` | `u64` | `600` | Overall cap for a guarded tool restart. It protects update flags and tool locks from being held indefinitely. |

A typical process-stop policy first permits graceful shutdown, then escalates to force-kill, and finally bounds repeated attempts. Config Core supplies the budgets; the caller owns the actual stop and retry algorithm.

### Windows Service Lifecycle

| Constant | Type | Value | Role |
|---|---:|---:|---|
| `SERVICE_STOP_MAX_ATTEMPTS` | `u32` | `20` | Maximum polling attempts while waiting for a Windows service state change. The source describes this as approximately 10 seconds under normal polling, with a larger worst case when Service Control Manager queries time out non-consecutively. |
| `SERVICE_FORCE_KILL_MAX_ATTEMPTS` | `u32` | `6` | Maximum force-kill rounds for a stuck service. The margin accounts for Windows automatic restarts. |
| `SERVICE_STOP_CALL_TIMEOUT_SECS` | `u64` | `10` | Cap on a blocking service `stop()` call before escalation. |
| `SERVICE_START_RETRY_DELAYS_SECS` | `[u64; 5]` | `[1, 2, 4, 8, 15]` | Backoff delays between service-start attempts. The source describes this as five delays and approximately 30 seconds of total waiting. |
| `SERVICE_START_CALL_TIMEOUT_SECS` | `u64` | `30` | Cap on a blocking service `start()` call. |
| `SCM_QUERY_TIMEOUT_SECS` | `u64` | `10` | Cap on blocking Service Control Manager status, configuration, or delete queries. |
| `SCM_QUERY_MAX_CONSECUTIVE_FAILURES` | `u32` | `2` | Number of consecutive Service Control Manager query failures before a wait loop stops polling and escalates. |
| `SCM_MAX_IN_FLIGHT` | `usize` | `4` | Maximum number of in-flight Service Control Manager calls, bounding the number of blocked worker threads. |

These values are complementary. Per-call timeouts prevent an individual system call from hanging, query-failure limits stop repeated polling when the service manager is unhealthy, and the in-flight limit prevents an accumulation of blocked calls.

### Binary Replacement and Executable Readiness

| Constant | Type | Value | Role |
|---|---:|---:|---|
| `BINARY_SYNC_TIMEOUT_SECS` | `u64` | `30` | Cap on syncing a written binary. A slower disk should produce a warning rather than an unbounded wait. |
| `EXEC_UNLOCK_WAIT_SECS` | `u64` | `30` | Maximum wait for a newly written executable to become exclusively openable before a service start. |
| `EXEC_UNLOCK_POLL_INTERVAL_MS` | `u64` | `250` | Poll interval for the exclusive-open readiness probe. |

The executable readiness settings separate the durability wait from the exclusive-open wait. This allows an updater to confirm that the binary has been flushed and that writers or antivirus software have released it before starting the service.

## Configuration Initialization

`Configuration::default()` creates a configuration with the following values:

```rust
Configuration {
    logging: LoggingConfig {
        level: "info".to_string(),
        json: true,
        rotation_size_mb: 10,
        max_files: 5,
    },
}
```

The default implementation allocates the `level` string and constructs the nested logging model. It does not validate a level name, create log files, configure subscribers, or apply filesystem permissions.

## Process Flow

The following flow describes how a client lifecycle implementation can use the policy. The implementation details belong to the consuming lifecycle subsystem; Config Core only supplies the values shown in the flow.

```mermaid
flowchart TD
    Start["Start Stop or Restart"] --> Graceful["Request Graceful Stop"]
    Graceful --> WaitGrace["Wait Up to Graceful Shutdown Timeout"]
    WaitGrace --> Running{{"Still Running?"}}
    Running -->|"No"| Ready["Continue Lifecycle"]
    Running -->|"Yes"| Force["Force-Kill Process or Escalate Service"]
    Force --> WaitForce["Wait Up to Force-Kill Timeout"]
    WaitForce --> Exited{{"Exited?"}}
    Exited -->|"Yes"| Ready
    Exited -->|"No"| Retry{{"Retries Remain?"}}
    Retry -->|"Yes"| Force
    Retry -->|"No"| Fail["Report Bounded Failure"]
```

For Windows services, the consuming code additionally applies service-call timeouts, query polling limits, retry delays, and the Service Control Manager concurrency cap.

## Component Interaction

```mermaid
sequenceDiagram
    participant Lifecycle as Client Lifecycle Code
    participant Policy as Config Core
    participant Process as Process or Service Manager
    participant Binary as Binary Readiness Check
    Lifecycle->>Policy: Read shutdown and restart budgets
    Lifecycle->>Process: Request graceful stop
    Process-->>Lifecycle: State or timeout
    Lifecycle->>Policy: Read escalation and retry limits
    Lifecycle->>Process: Force-kill or stop service
    Process-->>Lifecycle: Exit or service state
    Lifecycle->>Binary: Wait for written executable readiness
    Binary-->>Lifecycle: Exclusive-open result
    Lifecycle->>Process: Start service or tool
```

This interaction is intentionally one-way from consumers into policy. Config Core has no callbacks, mutable global state, or service-manager abstraction in the provided implementation.

## Data and Serialization Model

```mermaid
flowchart LR
    Config["Configuration"] --> Logging["LoggingConfig"]
    Logging --> Level["level: String"]
    Logging --> Json["json: bool"]
    Logging --> Rotation["rotation_size_mb: u64"]
    Logging --> Files["max_files: u32"]
    Config --> Serialize["Serde Serialize and Deserialize"]
    Logging --> Serialize
```

`Configuration` and `LoggingConfig` derive Serde serialization and deserialization. The source does not specify a file format, schema version, persistence location, or migration strategy. Those concerns must be documented by the subsystem that chooses to serialize these models.

## Operational Guidance

### Choosing the Appropriate Budget

- Use the process values for ordinary tool-process shutdown and escalation.
- Use the service values for Windows Service Control Manager operations; do not substitute process values for service-manager calls.
- Keep the executable unlock wait separate from the binary sync timeout because filesystem durability and exclusive access are different conditions.
- Preserve the overall tool-restart timeout as the outer bound even when inner operations have their own retries.
- Treat `SCM_MAX_IN_FLIGHT` as a resource-protection limit, not as a retry count.

### Changing a Constant

Changing a public timing constant can affect update duration, service recovery behavior, worker-thread usage, and failure escalation. A change should therefore be evaluated against:

1. The operation being bounded.
2. The platform-specific behavior, especially Windows service recovery.
3. The interaction between nested timeouts and retry loops.
4. The effect on locks, update flags, and restart cleanup.

### Using the Legacy Models

Because the source marks `Configuration` and `LoggingConfig` as legacy and currently unused, new code should not assume that changing their defaults changes active logging behavior. First identify the active logging initialization path in the client runtime, then determine whether these models are part of that path.

## Boundaries and Non-Responsibilities

Config Core does not provide:

- Environment-variable parsing.
- Command-line parsing.
- Configuration-file loading or saving.
- Logging initialization or log rotation execution.
- Process termination or service-manager calls.
- Retry-loop implementation.
- Platform detection.
- Secret storage or credential handling.

Those responsibilities remain with the client subsystems that consume the configuration policy or models.

## Source and Ownership

The implementation is maintained in the OpenFrame OSS Library repository and assembled into the OpenFrame client used by this repository. The source file is:

[OpenFrame OSS Library `clients/openframe-client/src/config/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/config/mod.rs)

The local OpenFrame OSS Tenant repository consumes the library artifact; it does not define these Rust symbols itself. Changes to the constants or legacy models should therefore be coordinated with the library version consumed by the client.
