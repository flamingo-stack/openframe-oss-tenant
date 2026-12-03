# Monitoring Permissions

Monitoring Permissions is the OpenFrame client component responsible for periodically validating the client-managed filesystem permissions and attempting corrective action when validation fails. It runs as a long-lived asynchronous task, delegates platform-specific checks to `DirectoryManager`, and records operational counters and timestamps in a shared `MetricsStore`.

The implementation is provided by the `openframe_agent_lib` artifact used by the OpenFrame client. The source of truth is [`permissions.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/monitoring/permissions.rs).

## Purpose And Scope

The Monitoring Permissions module provides three responsibilities:

- Schedule recurring permission checks.
- Detect directory health-check failures through `DirectoryManager`.
- Attempt to repair failed permissions and expose monitoring metrics.

The module does not define the filesystem permission policy itself. That policy and the actual validation and repair operations belong to `DirectoryManager`. Monitoring Permissions is therefore an orchestration layer between the client runtime, the directory-management subsystem, and the client metrics subsystem.

## Architecture Overview

```mermaid
flowchart LR
    Runtime["OpenFrame Client Runtime"] --> Monitor["PermissionMonitor"]
    Monitor --> Timer["Tokio Interval"]
    Timer --> Check["Periodic Permission Check"]
    Check --> Directory["DirectoryManager"]
    Directory --> Health["perform_health_check()"]
    Health --> Decision{{"Check Successful?"}}
    Decision -->|"Yes"| Success["Log Success"]
    Decision -->|"No"| Error["Record Permission Error"]
    Error --> Repair["fix_permissions()"]
    Repair --> Fixed["Record Permission Fix"]
    Monitor --> Metrics["MetricsStore"]
```

### Component Responsibilities

| Component | Responsibility | Relationship To Monitoring Permissions |
| --- | --- | --- |
| `PermissionMonitor` | Owns the schedule, directory manager reference, interval, and metrics store | Central coordinator for the module |
| `DirectoryManager` | Performs directory health checks and applies permission repairs | Supplies the platform-facing check and repair operations |
| `MetricsStore` | Stores counters and gauges | Receives timestamps, error counts, and successful-fix counts |
| Tokio runtime | Executes the asynchronous monitoring loop | Drives interval ticks and asynchronous checks |
| `tracing` | Emits informational and error diagnostics | Reports lifecycle, check, failure, and repair events |

## Core Data Structure

`PermissionMonitor` contains three fields:

- `directory_manager`: An `Arc<DirectoryManager>` so the monitor can share the directory-management service with other client components.
- `check_interval`: A `Duration` controlling how often checks are scheduled. It defaults to one hour.
- `metrics`: An `Arc<RwLock<MetricsStore>>` protecting metric updates while allowing the store to be shared safely across asynchronous contexts.

The monitor owns its configuration when `start_monitoring` is called. The method consumes `self`, which makes the monitor a single long-lived task rather than a reusable start/stop controller.

## Construction And Configuration

### `new`

`PermissionMonitor::new(directory_manager)` creates a monitor with:

- The supplied `Arc<DirectoryManager>`.
- A one-hour default interval.
- A newly initialized `MetricsStore`.

The constructor does not perform an immediate permission check and does not modify directory permissions.

### `with_interval`

`with_interval(interval)` replaces the default interval and returns the monitor, enabling builder-style configuration. The implementation does not validate the supplied duration, so callers should provide a positive interval suitable for the deployment environment.

Example configuration flow:

```rust
let monitor = PermissionMonitor::new(directory_manager)
    .with_interval(Duration::from_secs(3600));
monitor.start_monitoring().await;
```

The snippet illustrates the API shape; the surrounding client runtime is responsible for constructing the directory manager and spawning or awaiting the task.

## Monitoring Lifecycle

`start_monitoring` logs the configured interval, creates a Tokio time interval, and enters an unbounded loop. Each iteration waits for the next tick and then invokes the internal permission-check routine.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Monitor as PermissionMonitor
    participant Timer as Tokio Timer
    participant Directory as DirectoryManager
    participant Metrics as MetricsStore

    Runtime->>Monitor: start_monitoring()
    Monitor->>Timer: Create interval
    Timer-->>Monitor: Tick
    Monitor->>Metrics: Record last check timestamp
    Monitor->>Directory: perform_health_check()
    alt Health check succeeds
        Directory-->>Monitor: Ok(())
        Monitor-->>Runtime: Log successful check
    else Health check fails
        Directory-->>Monitor: Error
        Monitor->>Metrics: Increment permission errors
        Monitor->>Directory: fix_permissions()
        alt Repair succeeds
            Directory-->>Monitor: Ok(())
            Monitor->>Metrics: Increment permission fixes
        else Repair fails
            Directory-->>Monitor: Error
            Monitor-->>Runtime: Log repair failure
        end
    end
    Monitor->>Timer: Wait for next tick
```

Tokio intervals normally yield an initial tick immediately before subsequent ticks follow the configured period. As a result, the first permission check is normally performed when the monitoring task starts, followed by recurring checks.

There is no built-in completion condition, cancellation token, or shutdown branch in this module. The task remains active until its runtime task is cancelled or the process exits.

## Permission Check Process

Each check follows this order:

1. Log that a permission check is beginning.
2. Attempt to acquire a non-blocking write lock on the metrics store.
3. If the lock is available, record `openframe_last_permission_check_timestamp` using the current Unix timestamp in seconds.
4. Call `DirectoryManager::perform_health_check()`.
5. If the check succeeds, log completion and finish the iteration.
6. If the check fails, log the error and increment `openframe_permission_errors_total` when the metrics lock is available.
7. Call `DirectoryManager::fix_permissions()`.
8. If repair succeeds, log the repair and increment `openframe_permission_fixes_total` when the metrics lock is available.
9. If repair fails, log the repair error and finish the iteration without retrying within the same cycle.

```mermaid
flowchart TD
    Start["Interval Tick"] --> Timestamp["Record Last Check Timestamp"]
    Timestamp --> Health["Run Directory Health Check"]
    Health --> Decision{{"Health Check Passed?"}}
    Decision -->|"Yes"| Complete["Log Successful Check"]
    Decision -->|"No"| CountError["Increment Error Counter"]
    CountError --> Fix["Attempt Permission Repair"]
    Fix --> Fixed{{"Repair Passed?"}}
    Fixed -->|"Yes"| CountFix["Increment Fix Counter"]
    Fixed -->|"No"| LogFailure["Log Repair Failure"]
    Complete --> Wait["Wait For Next Interval"]
    CountFix --> Wait
    LogFailure --> Wait
```

## Metrics

The module uses the following metric names:

| Metric | Type | Meaning | Update Condition |
| --- | --- | --- | --- |
| `openframe_last_permission_check_timestamp` | Gauge | Unix timestamp in seconds of the latest attempted check | Updated before each health check when the metrics write lock is immediately available |
| `openframe_permission_errors_total` | Counter | Number of failed directory health checks observed by the monitor | Incremented after a failed health check when the metrics write lock is immediately available |
| `openframe_permission_fixes_total` | Counter | Number of permission repairs that completed successfully | Incremented after a successful repair when the metrics write lock is immediately available |

`get_metrics()` returns the three metric names paired with `0.0`. It is a metric-definition or metric-schema view, not a read of the current values held by the internal `MetricsStore`. Consumers that need live values must use the client’s broader metrics integration rather than treating this method’s return values as the accumulated counters.

Metric updates use `try_write()` rather than awaiting a write lock. If another task holds the metrics lock, the update is skipped for that event. This prevents monitoring from waiting on metrics collection, but means the counters and timestamp are best-effort observations rather than guaranteed records of every check.

## Failure And Recovery Behavior

The health-check and repair operations are deliberately separate:

- A failed health check produces an error log and an error-counter update attempt.
- The monitor then makes one repair attempt during that cycle.
- A successful repair produces a success log and a fix-counter update attempt.
- A failed repair produces an error log only; the module does not retry immediately and does not expose a separate repair-failure metric.
- The next scheduled interval starts a new independent health-check attempt.

This behavior makes the module self-healing for recoverable directory-permission problems while leaving persistent failures visible through logs and repeated health-check errors.

## Dependency Relationships

Monitoring Permissions depends on two internal client subsystems supplied by the upstream OpenFrame client library:

```mermaid
flowchart TD
    PermissionMonitor["PermissionMonitor"] --> DirectoryManager["platform::directories::DirectoryManager"]
    PermissionMonitor --> MetricsStore["logging::metrics::MetricsStore"]
    PermissionMonitor --> Tokio["Tokio Async Runtime"]
    PermissionMonitor --> Tracing["Tracing Diagnostics"]
    DirectoryManager --> Filesystem["Client Managed Directories"]
    MetricsStore --> Observability["Client Metrics Pipeline"]
```

`DirectoryManager` is the authority for directory health and repair operations. Monitoring Permissions should not duplicate its platform-specific logic. Likewise, `MetricsStore` owns metric storage and aggregation; the monitor only records the events relevant to permission health.

## Operational Considerations

### Interval Selection

The one-hour default limits filesystem inspection overhead while providing periodic recovery. A shorter interval can reduce the time that a permission regression remains unresolved, but increases health-check and logging activity. A longer interval reduces activity but delays detection and repair.

### Lock Contention

Because metric writes are non-blocking, a busy metrics store can cause individual metric updates to be lost. Permission checks and repairs continue regardless of this contention. Logs remain the primary diagnostic signal for the check result.

### Repair Safety

The monitor delegates repairs to `DirectoryManager::fix_permissions()`. Any permissions changed by a repair, including the affected paths and platform-specific behavior, are defined outside this module and should be reviewed in the directory-management implementation.

### Shutdown

`start_monitoring` has no explicit shutdown API. The hosting service should retain the task handle and cancel it as part of client shutdown if graceful task termination is required.

## API Summary

| API | Signature Shape | Behavior |
| --- | --- | --- |
| `new` | `new(Arc<DirectoryManager>) -> PermissionMonitor` | Creates a monitor with a one-hour interval and an empty metrics store |
| `with_interval` | `with_interval(Duration) -> PermissionMonitor` | Replaces the polling interval and returns the monitor |
| `start_monitoring` | `async fn start_monitoring(self)` | Runs the recurring monitoring loop until the task is cancelled |
| `get_metrics` | `get_metrics() -> Vec<(&str, f64)>` | Returns the supported metric names with placeholder zero values |

## Source Reference

The implementation documented here is in the upstream OpenFrame OSS Library at [`clients/openframe-client/src/monitoring/permissions.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/monitoring/permissions.rs). In this repository, the module runs as part of the OpenFrame client and is supplied by the pinned `openframe_agent_lib` client artifact.
