# Metrics

The Metrics module provides Micrometer gauges for the device-online dispatch pipeline in the OpenFrame client service. It is implemented by the `DeviceOnlineDispatchMetrics` Spring component from the OpenFrame OSS Library and runs as part of the `openframe-client` service in OpenFrame OSS Tenant.

The module exposes two gauges:

- The number of device-online dispatch records that are waiting to be processed.
- The configured maximum number of records drained by one dispatch batch.

The first gauge is refreshed on a fixed-delay schedule by querying the dispatch repository. The second gauge reports the configured batch size and is registered once when the component is created.

## Ownership And Runtime Context

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library at version `7.0.11`, which this repository consumes from the OpenFrame OSS Library. The tenant service assembles that library into the `openframe-client` runtime.

Implementation source: [DeviceOnlineDispatchMetrics.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/metrics/DeviceOnlineDispatchMetrics.java).

The module has no HTTP endpoint of its own. Its output is made available through the application's Micrometer and metrics-export configuration.

## Architecture Overview

`DeviceOnlineDispatchMetrics` is a small adapter between the RMM dispatch persistence layer and the application's `MeterRegistry`:

```mermaid
flowchart LR
    Config["Application Configuration"] --> Metrics["Device Online Dispatch Metrics"]
    Repository["Device Online Dispatch Repository"] --> Metrics
    Metrics --> Registry["Micrometer Meter Registry"]
    Registry --> Exporter["Configured Metrics Exporter"]
    Scheduler["Spring Scheduled Task"] --> Metrics
```

The component is managed by Spring because it is annotated as a component. Spring injects the repository, the Micrometer registry, and the configured dispatch batch size. During construction, the component registers both gauges. During scheduled execution, it refreshes the pending-record gauge.

## Core Component

### Device Online Dispatch Metrics

The `DeviceOnlineDispatchMetrics` component has four important responsibilities:

1. Define stable metric names for device-online dispatch monitoring.
2. Register gauges with the application's `MeterRegistry`.
3. Periodically count dispatch records whose status is `NEW`.
4. Publish the configured dispatch batch size as a gauge for backlog alerting and operational comparison.

The component stores the pending count in an `AtomicLong`. The gauge observes that value, allowing scheduled refreshes to update the value without replacing the registered meter.

## Metric Definitions

| Metric | Type | Value source | Description |
| --- | --- | --- | --- |
| `openframe.rmm.device_online.pending` | Gauge | `DeviceOnlineDispatchRepository.countByStatus(NEW)` | Number of device-online dispatch sentinels awaiting processing. |
| `openframe.rmm.device_online.batch_size` | Gauge | `openframe.rmm.device-online.dispatch.batch-size` | Configured number of records intended for one device-online dispatch drain batch. |

The pending gauge uses the `NEW` value of `DeviceOnlineDispatchStatus`, so it represents records that are waiting for processing rather than records in every lifecycle state. The batch-size gauge is not a runtime count; it exposes configuration as an observable value so operators can compare queue depth with the normal drain capacity.

## Data Flow

```mermaid
flowchart TD
    Start["Scheduled Refresh"] --> Query["Count NEW Dispatch Records"]
    Query --> Repository["Device Online Dispatch Repository"]
    Repository --> Count["Pending Record Count"]
    Count --> AtomicValue["Atomic Pending Value"]
    AtomicValue --> PendingGauge["openframe.rmm.device_online.pending"]
    PendingGauge --> Registry["Micrometer Meter Registry"]
    Registry --> Monitoring["Monitoring Backend"]
```

The refresh operation calls `countByStatus` with `DeviceOnlineDispatchStatus.NEW`. The returned count replaces the current `AtomicLong` value. Because the registered gauge reads from that atomic value, subsequent metric scrapes observe the refreshed count.

## Initialization Flow

```mermaid
sequenceDiagram
    participant Spring as Spring Container
    participant Metrics as Device Online Dispatch Metrics
    participant Registry as Meter Registry
    participant Config as Application Configuration

    Spring->>Config: Resolve batch size and refresh interval
    Spring->>Metrics: Construct component with dependencies
    Metrics->>Registry: Register pending gauge
    Metrics->>Registry: Register batch size gauge
    Spring-->>Metrics: Schedule fixed-delay refreshes
```

The implementation reads these configuration properties:

- `openframe.rmm.device-online.dispatch.batch-size`: injected as the batch-size gauge value.
- `openframe.rmm.device-online.dispatch.interval`: used as the fixed delay between refresh attempts.

The code shown for this module does not define default values for either property. Their effective values therefore come from the service's active configuration and deployment environment.

## Refresh Process

```mermaid
flowchart TD
    Trigger["Fixed Delay Elapses"] --> Refresh["refreshPending()"]
    Refresh --> Count["Count Records With Status NEW"]
    Count --> Success{{"Query Succeeds?"}}
    Success -->|"Yes"| Update["Set Atomic Pending Value"]
    Update --> Expose["Expose Updated Gauge Value"]
    Success -->|"No"| Warn["Write Warning Log"]
    Warn --> Retain["Retain Previously Published Value"]
```

`refreshPending` catches any exception thrown while querying the repository and writes a warning containing the exception message. The method does not rethrow the exception and does not reset the atomic value. Consequently, a failed refresh leaves the last successfully collected pending value in place until a later refresh succeeds. Monitoring should account for this behavior when interpreting stale values.

## Component Interactions

| Component | Interaction | Role in Metrics |
| --- | --- | --- |
| `DeviceOnlineDispatchMetrics` | Calls `countByStatus(DeviceOnlineDispatchStatus.NEW)` | Obtains the current pending backlog. |
| `DeviceOnlineDispatchRepository` | Persistence query | Supplies the count of unprocessed device-online dispatch records. |
| `DeviceOnlineDispatchStatus` | Status filter | Defines `NEW` as the status represented by the pending gauge. |
| `MeterRegistry` | Gauge registration | Owns the Micrometer meters exposed by the application. |
| Spring scheduling infrastructure | Invokes `refreshPending` | Controls periodic refresh using the configured interval. |
| Application configuration | Supplies batch size and interval | Controls the reported drain capacity and refresh cadence. |

## Operational Interpretation

The two gauges should be interpreted together:

- A pending value below the batch-size value indicates that the current backlog fits within one configured drain batch.
- A pending value at or above the batch-size value indicates that the backlog is at least one batch deep and may require continued draining or investigation.
- A pending value that remains unchanged across multiple refresh intervals can represent a stable backlog, a stalled dispatcher, or a failed refresh. The warning log should be checked to distinguish these cases.
- The batch-size gauge reflects configuration, not observed throughput or the number of records processed successfully.

The metrics contain no tenant, device, or dispatch identifiers. They are aggregate gauges intended for service-level monitoring and alerting.

## Failure Handling And Observability

Repository failures are handled locally inside `refreshPending`:

1. The repository query throws an exception.
2. The component logs a warning with the exception message.
3. The previous pending value remains registered.
4. The next scheduled execution can retry the query.

There is no separate failure counter or health indicator in this component. Consumers that need to detect refresh failures should correlate the pending gauge with application logs and with the behavior of the device-online dispatch pipeline.

## Configuration Contract

| Property | Required by implementation | Used by | Effect |
| --- | --- | --- | --- |
| `openframe.rmm.device-online.dispatch.batch-size` | Yes, as an injected `long` | Batch-size gauge | Sets `openframe.rmm.device_online.batch_size`. |
| `openframe.rmm.device-online.dispatch.interval` | Yes, as a scheduled fixed-delay expression | Scheduled refresh | Controls the delay between pending-count refreshes. |

The exact property values and environment-specific overrides belong to the service configuration rather than to this module. This module only consumes them.

## Design Characteristics

- **Low-cardinality metrics:** Both gauges are untagged, avoiding a time series for every device or dispatch record.
- **Non-invasive collection:** Collection uses a count query and does not modify dispatch records.
- **Stable meter identity:** Gauges are registered once during construction and read current values afterward.
- **Thread-safe value updates:** `AtomicLong` supports scheduled writes while the metrics system reads the value.
- **Best-effort refresh:** A repository exception is logged and retried on a later scheduled execution.
- **Configuration visibility:** The batch-size gauge makes an important dispatch tuning parameter visible to monitoring systems.

## Scope Boundaries

The Metrics module does not:

- Dispatch device-online work.
- Change dispatch status values.
- Persist metrics independently of the application's configured Micrometer backend.
- Define an HTTP metrics endpoint.
- Track processing latency, success rate, failure count, or per-device details.

Those concerns belong to the dispatch pipeline, persistence implementation, and application-level metrics export configuration.

## Summary

Metrics gives the OpenFrame client service a focused view of device-online dispatch pressure. It registers a backlog gauge backed by the repository's count of `NEW` records and a configuration gauge backed by the dispatch batch size. Spring scheduling periodically refreshes the backlog, while Micrometer makes both values available to the application's configured monitoring path. Because refresh failures preserve the last successful value, operational dashboards should use the warning log and surrounding dispatch signals when assessing freshness.
