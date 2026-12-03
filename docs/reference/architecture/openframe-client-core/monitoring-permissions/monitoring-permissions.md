# Monitoring Permissions

The Monitoring Permissions module provides a periodic, self-healing permission check for the OpenFrame client. It coordinates a directory manager with an in-memory metrics store, records the outcome of each check, and attempts to repair directory permissions when a health check fails.

The module is implemented by the `PermissionMonitor` type in the OpenFrame OSS Library and is executed by the `openframe-client` runtime. The source implementation is available in the [OpenFrame OSS Library permissions monitor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/monitoring/permissions.rs).

## Purpose and Responsibilities

Monitoring Permissions has four primary responsibilities:

- Construct a monitor around a shared `DirectoryManager`.
- Schedule permission checks at a configurable interval.
- Record check, failure, and repair metrics in a shared `MetricsStore`.
- Attempt to repair permissions after a failed health check.

The monitor is deliberately focused on directory health. It delegates platform-specific permission inspection and repair to `DirectoryManager`, while it owns scheduling, error handling, and metric recording.

## Module Position

Monitoring Permissions is a child module of `openframe-client-core`. It belongs to the client’s operational monitoring layer and runs alongside the platform directory and logging facilities.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> PermissionMonitor["Permission Monitor"]
    PermissionMonitor --> DirectoryManager["Directory Manager"]
    PermissionMonitor --> MetricsStore["Metrics Store"]
    DirectoryManager --> HealthCheck["Directory Health Check"]
    DirectoryManager --> FixPermissions["Permission Repair"]
```

The implementation comes from the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. The tenant repository runs that library through its client application rather than reimplementing permission logic locally.

## Architecture

`PermissionMonitor` contains three pieces of state:

| Field | Type | Role |
| --- | --- | --- |
| Directory manager | `Arc<DirectoryManager>` | Performs health checks and repairs permissions. The shared reference allows the monitor to coexist with other client services. |
| Check interval | `Duration` | Controls how often checks are scheduled. It defaults to one hour. |
| Metrics store | `Arc<RwLock<MetricsStore>>` | Holds counters and gauges associated with permission monitoring. The lock supports concurrent metric access. |

The monitor uses Tokio’s asynchronous timer to schedule work and `tracing` for operational messages. Permission checks themselves are delegated to the directory manager and are invoked from the asynchronous monitoring loop.

```mermaid
flowchart TD
    Construct["PermissionMonitor::new"] --> Configure["Optional interval configuration"]
    Configure --> Run["start_monitoring"]
    Run --> Timer["Tokio interval timer"]
    Timer --> Check["perform_check"]
    Check --> Metrics["Record check timestamp"]
    Check --> Health["DirectoryManager health check"]
    Health --> Success["Log successful check"]
    Health --> Failure["Record permission error"]
    Failure --> Repair["Attempt permission repair"]
    Repair --> Repaired["Record successful repair"]
    Repair --> Unrepaired["Log repair failure"]
```

## Core Components

### Permission Monitor

`PermissionMonitor` is the long-lived coordinator for periodic permission validation. It is created with a shared directory manager and owns the interval and metrics state used by the monitoring process.

The public methods are:

- `new(directory_manager)`: Creates a monitor with a one-hour check interval and a new metrics store.
- `with_interval(interval)`: Replaces the default interval and returns the monitor, enabling builder-style configuration.
- `start_monitoring()`: Starts the asynchronous monitoring loop. This method consumes the monitor and continues indefinitely.
- `get_metrics()`: Returns the names and default values of the permission-related metrics exposed by the module.

### Permission Check

`perform_check` is the internal operation executed after each timer tick. It performs the following actions in order:

1. Logs that a permission check has started.
2. Attempts to acquire a write lock on the metrics store without waiting.
3. Records the current Unix timestamp in `openframe_last_permission_check_timestamp`.
4. Calls `DirectoryManager::perform_health_check`.
5. Logs success if the health check succeeds.
6. On failure, increments `openframe_permission_errors_total`.
7. Calls `DirectoryManager::fix_permissions`.
8. Logs the repair result and increments `openframe_permission_fixes_total` when repair succeeds.

A failure to acquire the metrics write lock does not stop the health check or repair path. Metric updates are best effort, while directory permission validation remains the primary operation.

## Monitoring Lifecycle

The standard lifecycle begins when a client service constructs and configures the monitor, then moves it into the monitoring task. The timer is created inside `start_monitoring`, and the loop waits for each tick before performing a check.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Monitor as Permission Monitor
    participant Timer as Tokio Timer
    participant Directories as Directory Manager
    participant Metrics as Metrics Store

    Runtime->>Monitor: Create with shared directory manager
    Runtime->>Monitor: Configure optional interval
    Runtime->>Monitor: Start monitoring
    Monitor->>Timer: Create interval
    Timer-->>Monitor: Tick
    Monitor->>Metrics: Record last check timestamp
    Monitor->>Directories: Perform health check
    alt Health check succeeds
        Directories-->>Monitor: Success
        Monitor-->>Runtime: Log successful check
    else Health check fails
        Directories-->>Monitor: Error
        Monitor->>Metrics: Increment permission error counter
        Monitor->>Directories: Fix permissions
        alt Repair succeeds
            Directories-->>Monitor: Success
            Monitor->>Metrics: Increment permission fix counter
        else Repair fails
            Directories-->>Monitor: Error
            Monitor-->>Runtime: Log repair failure
        end
    end
```

Because `start_monitoring` contains an unconditional loop, callers should run it in a dedicated asynchronous task or service lifecycle component. It does not provide a normal return path after startup.

## Permission Check Flow

The check flow distinguishes between validation failure and repair failure. A failed health check always increments the error counter. A repair counter is incremented only when the subsequent repair operation returns successfully.

```mermaid
flowchart TD
    Tick["Interval tick"] --> Timestamp["Record current timestamp"]
    Timestamp --> Validate["Perform directory health check"]
    Validate -->|"Success"| Complete["Log completion"]
    Validate -->|"Failure"| ErrorCount["Increment error counter"]
    ErrorCount --> Attempt["Attempt to fix permissions"]
    Attempt -->|"Success"| FixCount["Increment fix counter"]
    Attempt -->|"Failure"| RepairError["Log repair failure"]
    FixCount --> Complete
    RepairError --> Complete
```

## Metrics

The module exposes three metric names through `get_metrics`:

| Metric | Type | Meaning |
| --- | --- | --- |
| `openframe_permission_errors_total` | Counter | Number of directory permission health checks that failed. |
| `openframe_permission_fixes_total` | Counter | Number of failed checks followed by a successful permission repair. |
| `openframe_last_permission_check_timestamp` | Gauge | Unix timestamp, in seconds, recorded when the most recent check began. |

`get_metrics` returns metric names paired with `0.0` values as a metric description or initial snapshot. Runtime updates are written to the internal `MetricsStore` during checks. The check timestamp is recorded before the directory health check, so it represents the start of the latest attempted check rather than only the latest successful check.

Metric writes use `try_write`. If another task holds the metrics store’s write lock, the update is skipped rather than awaited. This prevents monitoring from becoming blocked on metric collection, but it also means callers should treat these metrics as best-effort operational signals.

## Configuration

### Default Interval

`new` configures a default interval of one hour, represented by `Duration::from_secs(3600)`.

### Custom Interval

`with_interval` accepts any `Duration`, including short intervals useful for tests or diagnostics. It consumes and returns the monitor, so configuration can be chained before starting the monitoring task.

```rust
let monitor = PermissionMonitor::new(directory_manager)
    .with_interval(Duration::from_secs(300));
```

The example illustrates the API shape shown by the implementation. The actual task startup and runtime ownership are determined by the surrounding client service.

## Error Handling and Recovery

Monitoring Permissions uses a recoverable two-stage error strategy:

1. **Health-check failure:** The error is logged, and `openframe_permission_errors_total` is incremented when the metrics lock is available.
2. **Repair attempt:** The monitor calls `DirectoryManager::fix_permissions`.
3. **Repair success:** A success message is logged and `openframe_permission_fixes_total` is incremented.
4. **Repair failure:** The repair error is logged. The monitor does not panic or terminate the monitoring loop.

The implementation does not return a result from `start_monitoring` or `perform_check`. Operational diagnosis therefore depends on tracing output and the metrics maintained by the monitor.

## Concurrency Model

The module uses asynchronous and shared ownership primitives as follows:

- `Arc<DirectoryManager>` allows the directory manager to be shared with the monitor without transferring exclusive ownership.
- `Arc<RwLock<MetricsStore>>` protects metric updates from concurrent access.
- Tokio’s `interval` provides asynchronous scheduling without blocking the runtime thread.
- `try_write` avoids waiting for the metrics lock and keeps permission checks responsive.

The monitoring loop itself is sequential: it waits for a timer tick, performs one check, and then waits for the next tick. A slow health check or repair therefore delays the next iteration rather than creating overlapping checks within the same monitor instance.

## Operational Behavior

A healthy client produces a periodic timestamp gauge update and an informational completion log. A client with invalid permissions produces an error counter update and attempts an automatic repair. Repeated failures can be identified by comparing the error and fix counters with the latest check timestamp and by inspecting tracing logs.

The module does not itself define:

- Which directories are checked.
- Which platform-specific permission rules apply.
- How repaired permissions are persisted.
- How metrics are exported outside the client process.
- How the monitoring task is stopped.

Those concerns belong to the supplied `DirectoryManager`, the client’s logging and metrics integration, and the service lifecycle that owns the monitor.

## Dependencies

| Dependency | Use in Monitoring Permissions |
| --- | --- |
| `DirectoryManager` | Supplies `perform_health_check` and `fix_permissions`. |
| `MetricsStore` | Stores counters and gauges for permission health. |
| Tokio | Provides asynchronous read-write locking and interval scheduling. |
| `tracing` | Emits informational and error messages. |
| Standard library time and collections | Supplies durations, timestamps, and empty metric label maps. |

The implementation is part of the OpenFrame OSS Library’s `openframe_agent_lib` artifact, consumed by this repository’s `openframe-client` application. The repository ecosystem records the Cargo dependency as `openframe_agent_lib` version `v0.0.5`.

## Maintenance Notes

When changing this module, preserve the following behavioral contracts:

- Keep the default interval explicit and predictable.
- Continue recording the check timestamp before validation so failed attempts remain observable.
- Increment the error counter for every failed health check.
- Increment the fix counter only after a successful repair.
- Avoid terminating the long-running monitoring loop because a repair fails.
- Keep metric access non-blocking unless the client’s monitoring requirements change.
- Update the metric list returned by `get_metrics` whenever metric names or types change.

For platform-specific permission behavior, inspect the `DirectoryManager` implementation in the OpenFrame OSS Library source linked above rather than duplicating that behavior in Monitoring Permissions.
