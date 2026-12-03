# Metrics

The Metrics module provides operational telemetry for the client-side `DEVICE_ONLINE` dispatch queue. It is implemented by `DeviceOnlineDispatchMetrics`, a Spring-managed component in the OpenFrame Client runtime. The component exposes Micrometer gauges for the number of new dispatch sentinels waiting to be processed and for the configured dispatch batch size.

The implementation belongs to the OpenFrame OSS Library and is consumed by this repository's OpenFrame Client service. The source is [DeviceOnlineDispatchMetrics.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/metrics/DeviceOnlineDispatchMetrics.java).

## Purpose and Scope

Metrics has one focused responsibility: make the current `DEVICE_ONLINE` dispatch backlog and its configured drain capacity visible to the application's Micrometer monitoring pipeline.

It does this by:

- Registering a gauge named `openframe.rmm.device_online.pending`.
- Registering a gauge named `openframe.rmm.device_online.batch_size`.
- Refreshing the pending count on a fixed-delay schedule.
- Reading the pending count from `DeviceOnlineDispatchRepository` for records whose status is `NEW`.
- Keeping the last successfully collected pending value when a repository query fails, while logging a warning.

The module does not dispatch devices, mutate dispatch records, expose an HTTP endpoint, or define an exporter. It supplies measurements to the configured `MeterRegistry`; an application-level monitoring or metrics backend is responsible for scraping or exporting those measurements.

## Runtime Architecture

`DeviceOnlineDispatchMetrics` is created by Spring because it is annotated as a component. Its constructor receives three runtime dependencies:

- `DeviceOnlineDispatchRepository`, used to count pending dispatch records.
- `MeterRegistry`, used to register Micrometer gauges.
- `openframe.rmm.device-online.dispatch.batch-size`, injected as a `long` configuration value.

The refresh method is scheduled using `openframe.rmm.device-online.dispatch.interval`. Both scheduling and configuration resolution are provided by the surrounding Spring application.

```mermaid
flowchart LR
    Config["Spring configuration"] -->|"batch-size and interval"| Metrics["DeviceOnlineDispatchMetrics"]
    Repository["DeviceOnlineDispatchRepository"] -->|"countByStatus(NEW)"| Metrics
    Metrics -->|"register gauges"| Registry["Micrometer MeterRegistry"]
    Registry --> Exporter["Configured metrics exporter"]
    Exporter --> Monitor["Monitoring system"]
```

The repository and registry are injected at construction time. Gauge registration also occurs during construction, so the metric names become available as part of application startup rather than only after the first scheduled refresh.

## Component Design

### DeviceOnlineDispatchMetrics

`DeviceOnlineDispatchMetrics` is the only component in this module. It is a Spring `@Component` and uses Lombok logging through `@Slf4j`.

Its state consists of:

| Field | Role |
| --- | --- |
| `dispatchRepository` | Reads the number of `NEW` dispatch records. |
| `pending` | Thread-safe holder for the latest successfully collected pending count. |
| `batchSize` | Immutable configured batch size exposed by the second gauge. |

The pending value is stored in an `AtomicLong`. This allows the scheduled refresh to update the value while Micrometer reads it through the gauge without requiring a separate synchronization mechanism.

## Exposed Gauges

| Metric | Type | Value source | Description |
| --- | --- | --- | --- |
| `openframe.rmm.device_online.pending` | Gauge | `pending.get()` | Number of `DEVICE_ONLINE` dispatch sentinels awaiting processing with status `NEW`. |
| `openframe.rmm.device_online.batch_size` | Gauge | Configured `batchSize` | Configured `DEVICE_ONLINE` drain batch size and a reference threshold for the pending backlog. |

The metric names are stable string constants in the implementation. No tags are added by this module, so consumers should treat each name as a single application-level measurement unless the surrounding registry applies common tags.

### Pending Gauge Semantics

The pending gauge is not incremented or decremented locally. Each refresh replaces its value with the result of:

```java
countByStatus(DeviceOnlineDispatchStatus.NEW)
```

Consequently, it represents a repository snapshot at the time of the most recent successful refresh. It measures records still marked `NEW`, not necessarily all records that are in flight or that have ever been scheduled.

### Batch Size Gauge Semantics

The batch-size gauge exposes the value injected when the component is constructed. It is a configuration measurement rather than a repository measurement. It does not change during the component's lifetime, and it does not indicate how many records were processed by a particular dispatch cycle.

## Refresh Process

The `refreshPending` method is package-private and scheduled with a fixed delay. The delay is resolved from `openframe.rmm.device-online.dispatch.interval`.

```mermaid
sequenceDiagram
    participant Scheduler as Spring scheduler
    participant Metrics as DeviceOnlineDispatchMetrics
    participant Repository as Dispatch repository
    participant Gauge as Pending gauge
    participant Log as Application log
    Scheduler->>Metrics: Invoke refreshPending after fixed delay
    Metrics->>Repository: Count records with status NEW
    alt Repository query succeeds
        Repository-->>Metrics: Pending count
        Metrics->>Gauge: Replace AtomicLong value
    else Repository query fails
        Repository-->>Metrics: Exception
        Metrics->>Log: Warn that pending gauge refresh failed
        Note over Gauge: Retain the last successful value
    end
```

The schedule is fixed-delay rather than a loop owned by the module. The next invocation is controlled by Spring after the prior invocation completes. The method catches `Exception`, logs only the exception message at warning level, and prevents a collection failure from escaping the scheduled task.

## Startup and Registration Flow

Gauge registration occurs in the constructor. The initial pending value is `0`, so the pending gauge reports zero until the first successful scheduled refresh. The batch-size gauge is available immediately with the configured value.

```mermaid
flowchart TD
    Start["Spring creates component"] --> Inject["Inject repository, registry, and batch size"]
    Inject --> RegisterPending["Register pending gauge backed by AtomicLong"]
    RegisterPending --> RegisterBatch["Register batch-size gauge backed by configuration"]
    RegisterBatch --> Ready["Component ready"]
    Ready --> Scheduled["Spring invokes fixed-delay refresh"]
    Scheduled --> Query["Count NEW dispatch records"]
    Query --> Decision{{"Query succeeds?"}}
    Decision -->|"Yes"| Update["Store latest count"]
    Decision -->|"No"| Retain["Retain previous count and log warning"]
    Update --> Scheduled
    Retain --> Scheduled
```

## Configuration Contract

The module reads these properties from the host application's configuration:

| Property | Used by | Effect |
| --- | --- | --- |
| `openframe.rmm.device-online.dispatch.batch-size` | Constructor | Sets the batch-size gauge value. |
| `openframe.rmm.device-online.dispatch.interval` | `@Scheduled` | Sets the fixed delay between refresh attempts. |

The implementation does not provide defaults in the annotation expressions. Therefore, the host application's configuration must resolve both properties for the component to start and schedule correctly. The exact duration syntax accepted for the interval is determined by the Spring scheduling configuration used by the host application.

## Failure Behavior and Operational Interpretation

A repository failure does not reset the pending gauge and does not stop the scheduled component. Instead:

1. The repository call throws an exception.
2. The method logs a warning containing the exception message.
3. The `AtomicLong` is left unchanged.
4. A later scheduled invocation can replace the stale value if the repository becomes available again.

This behavior avoids presenting a transient data-source failure as an empty backlog. However, consumers cannot distinguish a current value from a stale value using the gauge alone. Monitoring should therefore correlate the gauge with application logs and, where available, general application health or data-source telemetry.

A pending value greater than the batch-size value indicates that more than one drain batch may be required to clear the currently observed `NEW` backlog. The batch size is described in the implementation as an alert threshold reference; it is not itself an alert rule.

## Data Flow and Dependencies

```mermaid
flowchart LR
    Dispatch["DEVICE_ONLINE dispatch records"] --> Repository["DeviceOnlineDispatchRepository"]
    Repository --> Filter["Filter status NEW"]
    Filter --> Count["Count matching records"]
    Count --> Pending["AtomicLong pending value"]
    Pending --> PendingMetric["openframe.rmm.device_online.pending"]
    Config["dispatch.batch-size"] --> BatchMetric["openframe.rmm.device_online.batch_size"]
    PendingMetric --> Registry["MeterRegistry"]
    BatchMetric --> Registry
```

The repository is the source of truth for pending dispatch records. The Metrics module only reads that state; it does not claim, process, or transition records. Dispatch execution and record lifecycle behavior remain outside this module.

## Integration Boundaries

### Repository Boundary

The module depends on the `DeviceOnlineDispatchRepository` contract, specifically its ability to count records by `DeviceOnlineDispatchStatus`. The implementation is intentionally decoupled from the persistence technology: Metrics does not access a database directly.

### Micrometer Boundary

The module uses `Gauge.builder` with two different value suppliers:

- The pending gauge reads `AtomicLong::get`.
- The batch-size gauge reads `m.batchSize` from the component instance.

The host application decides which registry implementation and exporter are active. This module only registers the measurements.

### Scheduling Boundary

Spring invokes `refreshPending` according to the configured fixed delay. The method is not a public API and should not be called by external clients as an endpoint or service operation.

## Testing and Verification Considerations

Tests for this module should verify behavior at the component boundary rather than relying on a live monitoring backend. Useful scenarios include:

- Construction registers both expected gauge names.
- The pending gauge initially reports `0`.
- A successful refresh stores the repository count for `NEW` records.
- The batch-size gauge reports the constructor-injected value.
- A repository exception is caught and does not replace the last pending value.
- A later successful refresh can recover the gauge after a failed refresh.
- The configured scheduling interval is bound to the scheduled method by the host Spring context.

When validating an environment, compare the pending gauge with the batch-size gauge and confirm that warning logs are present if the pending value appears unchanged across expected refresh intervals.

## Summary

Metrics is a small, read-only observability component for the OpenFrame Client's `DEVICE_ONLINE` dispatch workflow. It registers two Micrometer gauges, periodically counts `NEW` dispatch records, and preserves the last known value when collection fails. Its operational value comes from making backlog pressure visible without coupling monitoring code to persistence, dispatch execution, or a particular metrics exporter.
