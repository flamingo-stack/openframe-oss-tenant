# Monitoring Permissions

The Monitoring Permissions module is the OpenFrame client’s periodic permission-health monitor. It coordinates a platform-aware `DirectoryManager` with the client metrics subsystem to detect directory permission problems, attempt automated repair, and record operational counters and timestamps.

The module is implemented by the OpenFrame OSS Library and runs inside the `openframe-client` service consumed by OpenFrame OSS Tenant. Its source is available in [`permissions.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/monitoring/permissions.rs).

## Purpose And Scope

Monitoring Permissions provides a long-running background loop with three responsibilities:

1. Schedule permission checks at a configurable interval.
2. Delegate health validation and repair to `DirectoryManager`.
3. Record permission-check, failure, and repair activity in an in-memory `MetricsStore`.

The module does not define platform-specific permission rules itself. Instead, it relies on `DirectoryManager` to know which client directories must be healthy and how to repair them. This keeps scheduling and observability separate from filesystem and operating-system behavior.

## Architecture Overview

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> PermissionMonitor["PermissionMonitor"]
    PermissionMonitor --> Scheduler["Tokio Interval Scheduler"]
    PermissionMonitor --> DirectoryManager["DirectoryManager"]
    DirectoryManager --> HealthCheck["perform_health_check()"]
    DirectoryManager --> Repair["fix_permissions()"]
    PermissionMonitor --> MetricsLock["Async Metrics Lock"]
    MetricsLock --> MetricsStore["MetricsStore"]
```

`PermissionMonitor` owns the scheduling policy and shared metrics handle. `DirectoryManager` owns directory state and platform-specific permission operations. `MetricsStore` stores the latest value for each metric name, including its metric type, labels, and timestamp.

## Core Components

### PermissionMonitor

`PermissionMonitor` is the central stateful monitor. It contains:

| Field | Type | Responsibility |
| --- | --- | --- |
| `directory_manager` | `Arc<DirectoryManager>` | Shared access to directory health and repair operations. |
| `check_interval` | `Duration` | Delay between scheduled checks. |
| `metrics` | `Arc<RwLock<MetricsStore>>` | Concurrent in-memory storage for monitoring metrics. |

The `Arc` wrappers allow the monitor to share the directory manager and metrics store with asynchronous client code without transferring ownership of the underlying resources.

### DirectoryManager Dependency

The monitor calls two `DirectoryManager` operations:

- `perform_health_check()` validates the required client directory state.
- `fix_permissions()` attempts to correct a failed permission check.

The supplied implementation identifies `DirectoryManager` as holding paths for the logs directory, application-support directory, secured directory, and optional per-user logs directory. The exact validation and repair behavior remains in the platform directories component.

### MetricsStore Dependency

The monitor records metrics through `MetricsStore::record_gauge` and `MetricsStore::record_counter`. Each write replaces the existing metric entry with the same name, so the counters and timestamp represent the current stored metric values according to the metrics subsystem’s storage semantics.

Metric writes use `try_write()` rather than awaiting the write lock. If another task holds the metrics lock, that particular observation is skipped instead of delaying the permission-check path.

## Construction And Configuration

### `new`

`PermissionMonitor::new(directory_manager)` creates a monitor with:

- The supplied shared `DirectoryManager`.
- A default check interval of one hour, or 3,600 seconds.
- A new, empty `MetricsStore` protected by an asynchronous read-write lock.

```rust
let monitor = PermissionMonitor::new(directory_manager);
```

### `with_interval`

`with_interval(interval)` replaces the default interval and returns the monitor, allowing fluent configuration before the monitor is started.

```rust
let monitor = PermissionMonitor::new(directory_manager)
    .with_interval(Duration::from_secs(300));
```

The method does not validate or normalize the supplied duration. Callers should provide a sensible nonzero interval appropriate for the host and deployment environment.

## Monitoring Lifecycle

### `start_monitoring`

`start_monitoring(self)` consumes the monitor and runs indefinitely. It logs the configured interval, creates a Tokio interval timer, and repeatedly waits for a tick before performing a permission check.

Because the method owns the monitor for the lifetime of the loop, it is intended to run as a background task or service-owned asynchronous task. It has no normal return path and provides no built-in shutdown signal.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Monitor as PermissionMonitor
    participant Timer as Tokio Interval
    participant Directories as DirectoryManager
    participant Metrics as MetricsStore

    Runtime->>Monitor: start_monitoring()
    Monitor->>Timer: Create interval
    Timer-->>Monitor: Tick
    Monitor->>Metrics: Record last-check gauge
    Monitor->>Directories: perform_health_check()
    alt Health check succeeds
        Directories-->>Monitor: Ok
        Monitor->>Runtime: Log successful check
    else Health check fails
        Directories-->>Monitor: Err
        Monitor->>Metrics: Increment permission error counter
        Monitor->>Directories: fix_permissions()
        alt Repair succeeds
            Directories-->>Monitor: Ok
            Monitor->>Metrics: Increment permission fix counter
        else Repair fails
            Directories-->>Monitor: Err
            Monitor->>Runtime: Log repair failure
        end
    end
    Monitor->>Timer: Wait for next tick
```

## Permission-Check Flow

Each check follows this order:

1. Log that a permission check is starting.
2. Attempt to write `openframe_last_permission_check_timestamp` with the current Unix timestamp in seconds.
3. Call `DirectoryManager::perform_health_check()`.
4. If validation succeeds, log successful completion and stop processing the current cycle.
5. If validation fails, log the error and increment `openframe_permission_errors_total`.
6. Call `DirectoryManager::fix_permissions()`.
7. If repair succeeds, log the repair and increment `openframe_permission_fixes_total`.
8. If repair fails, log the repair error and leave the error counter incremented without incrementing the fix counter.

```mermaid
flowchart TD
    Start["Permission check starts"] --> Timestamp["Record last-check timestamp"]
    Timestamp --> Health["Run directory health check"]
    Health --> Decision{{"Health check succeeds?"}}
    Decision -->|"Yes"| Success["Log successful completion"]
    Decision -->|"No"| ErrorMetric["Increment permission error counter"]
    ErrorMetric --> Repair["Attempt permission repair"]
    Repair --> RepairDecision{{"Repair succeeds?"}}
    RepairDecision -->|"Yes"| FixMetric["Increment permission fix counter"]
    RepairDecision -->|"No"| RepairError["Log repair failure"]
    Success --> Wait["Wait for next interval"]
    FixMetric --> Wait
    RepairError --> Wait
```

## Metrics

The `get_metrics()` method exposes the module’s metric names with default numeric values:

| Metric | Type recorded during checks | Meaning |
| --- | --- | --- |
| `openframe_permission_errors_total` | Counter | Number of failed directory permission checks recorded by the monitor. |
| `openframe_permission_fixes_total` | Counter | Number of successful automatic permission repairs recorded by the monitor. |
| `openframe_last_permission_check_timestamp` | Gauge | Unix timestamp in seconds associated with the latest check attempt. |

The implementation records values in the private `MetricsStore` during monitoring. The current `get_metrics()` implementation returns the three known metric names paired with `0.0`; it does not read the stored values from the lock. Consumers should therefore treat this method as a metric-name inventory or compatibility accessor rather than a snapshot of the live counters.

There are two additional observability details:

- The timestamp is written before directory validation, so it represents an attempted check even when validation fails.
- A failed `try_write()` does not produce an error log and does not block the check. Temporary lock contention can therefore cause an individual metric update to be absent.

## Error Handling And Recovery

Permission validation errors are handled locally within the monitoring loop. A failed health check does not terminate `start_monitoring`; the monitor records the failure and attempts repair before waiting for the next scheduled cycle.

Repair errors are also contained within the current cycle. The monitor logs the error but does not retry immediately and does not propagate the error from `start_monitoring`. Recovery is therefore interval-based: the next scheduled check can detect whether the directory state has become healthy.

The module does not distinguish between permission error categories. That classification, including platform-specific diagnostics and repair behavior, belongs to `DirectoryManager`.

## Concurrency And Ownership

The implementation uses Tokio-compatible asynchronous primitives:

- `Arc<DirectoryManager>` permits shared ownership of directory operations.
- `Arc<RwLock<MetricsStore>>` permits concurrent metric readers and writers.
- `try_write()` avoids awaiting the metrics lock from the check path.
- `start_monitoring` is asynchronous and yields while waiting on the interval timer.

The check itself calls directory operations synchronously from the asynchronous method. Their runtime cost and whether they perform blocking filesystem work are determined by `DirectoryManager`; deployments should account for that behavior when choosing where to spawn the monitor.

## Integration With The OpenFrame Client

Monitoring Permissions belongs to the `openframe-client-core` runtime and complements the client’s platform and logging subsystems:

- The platform directories layer supplies directory discovery, health validation, and repair.
- The logging metrics layer stores the monitor’s counters and gauge.
- The client runtime is responsible for constructing the monitor, selecting an interval when needed, and spawning its long-running task.

The module is operational rather than request-driven. It does not expose an HTTP endpoint, publish a message, or mutate application configuration. Its observable outputs are log records, metric records, and changes made by the delegated permission-repair operation.

## Operational Guidance

- Use the one-hour default when permission drift is uncommon and repair can be delayed.
- Use a shorter interval when the client runs in an environment where directory ownership or permissions are frequently changed by installers, service managers, or administrators.
- Monitor both error and fix counters. Repeated increases in both indicate recurring permission drift rather than a one-time initialization issue.
- Treat a successful fix as evidence that repair completed, not as proof that all future permission checks will succeed.
- Ensure the monitor is spawned under the client’s normal supervised runtime because `start_monitoring` has no built-in shutdown or cancellation parameter.

## Component Reference

| Component | Role |
| --- | --- |
| `PermissionMonitor::new` | Creates a monitor with default interval and metrics state. |
| `PermissionMonitor::with_interval` | Configures the check interval using a builder-style API. |
| `PermissionMonitor::start_monitoring` | Runs the indefinite asynchronous scheduling loop. |
| `PermissionMonitor::get_metrics` | Returns the module’s known metric names and placeholder values. |
| Internal `perform_check` | Records the timestamp, validates permissions, and attempts repair. |
| `DirectoryManager::perform_health_check` | Validates directory permissions through the platform directories layer. |
| `DirectoryManager::fix_permissions` | Attempts to repair invalid directory permissions. |
| `MetricsStore::record_gauge` | Stores the latest timestamp gauge. |
| `MetricsStore::record_counter` | Stores permission error and repair counters. |

## Source And Version Context

The documented implementation comes from the OpenFrame OSS Library source revision referenced by the source link at the top of this page. OpenFrame OSS Tenant consumes the client library as the `openframe_agent_lib` Cargo artifact, version `v0.0.5`, while the broader OpenFrame OSS Library dependencies are pinned to version `7.0.11` in the tenant ecosystem. The exact runtime wiring of this monitor is owned by the client runtime and should be verified there when changing startup, cancellation, or metrics exposure behavior.
