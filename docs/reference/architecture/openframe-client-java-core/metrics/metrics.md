# Metrics

The Metrics module provides runtime observability for the OpenFrame client’s DEVICE_ONLINE dispatch queue. It exposes Micrometer gauges for the number of pending dispatch sentinels and the configured drain batch size, then refreshes the pending count on a fixed schedule by querying the dispatch repository.

The module contains one Spring component: `DeviceOnlineDispatchMetrics`. It runs inside the `openframe-client` service and is supplied by the `com.openframe.oss:openframe-client-core` library.

## Purpose

The Metrics module answers two operational questions:

- How many DEVICE_ONLINE dispatch records are currently waiting to be processed?
- What batch size is configured for the DEVICE_ONLINE dispatch drain?

The pending value is read from persistent state and periodically copied into an in-memory `AtomicLong`. The batch size is captured from configuration at startup. Both values are registered as Micrometer gauges and can therefore be exported by the application’s configured metrics backend.

## Component Overview

| Component | Responsibility |
| --- | --- |
| `DeviceOnlineDispatchMetrics` | Registers the gauges and refreshes the pending-dispatch value. |
| `DeviceOnlineDispatchRepository` | Counts dispatch records by `DeviceOnlineDispatchStatus`. |
| `MeterRegistry` | Owns the Micrometer gauge registrations. |
| Spring scheduler | Invokes the refresh operation at the configured interval. |
| `openframe.rmm.device-online.dispatch.batch-size` | Supplies the configured drain batch size. |
| `openframe.rmm.device-online.dispatch.interval` | Controls the refresh cadence. |

The implementation is defined in the upstream OpenFrame OSS Library source: [DeviceOnlineDispatchMetrics.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/metrics/DeviceOnlineDispatchMetrics.java).

## Architecture Overview

```mermaid
flowchart LR
    Config["Application configuration"] -->|"batch-size and interval"| Metrics["DeviceOnlineDispatchMetrics"]
    Scheduler["Spring scheduler"] -->|"fixed-delay refresh"| Metrics
    Metrics -->|"countByStatus(NEW)"| Repository["DeviceOnlineDispatchRepository"]
    Repository -->|"pending count"| Pending["AtomicLong pending"]
    Metrics -->|"register gauges"| Registry["Micrometer MeterRegistry"]
    Pending -->|"openframe.rmm.device_online.pending"| Registry
    Metrics -->|"openframe.rmm.device_online.batch_size"| Registry
```

At construction time, the component receives its repository, metrics registry, and configured batch size. It registers both gauges immediately. After startup, the scheduler periodically invokes the refresh operation, which updates only the pending gauge’s backing value.

## Gauge Definitions

### Pending Dispatch Gauge

- **Name:** `openframe.rmm.device_online.pending`
- **Type:** Gauge
- **Value:** The number of dispatch records whose status is `NEW`.
- **Description:** `DEVICE_ONLINE dispatch sentinels awaiting processing (status=NEW)`
- **Backing value:** An `AtomicLong` initialized to `0`.

The value represents the backlog observed during the most recent successful repository query. It is not incremented or decremented by the Metrics module itself.

### Batch Size Gauge

- **Name:** `openframe.rmm.device_online.batch_size`
- **Type:** Gauge
- **Value:** The configured DEVICE_ONLINE drain batch size.
- **Description:** `Configured DEVICE_ONLINE drain batch-size (alert threshold for the pending backlog)`
- **Backing value:** The immutable `batchSize` value captured during construction.

This gauge provides context for interpreting the pending backlog. For example, an operator can compare the pending count with the batch size when defining alerts or investigating dispatch latency.

## Data Flow

```mermaid
sequenceDiagram
    participant Scheduler as Spring scheduler
    participant Metrics as Metrics component
    participant Repository as Dispatch repository
    participant State as Pending state
    participant Registry as Meter registry

    Scheduler->>Metrics: Invoke refreshPending at fixed delay
    Metrics->>Repository: Count records with status NEW
    Repository-->>Metrics: Return pending count
    Metrics->>State: Store count in AtomicLong
    Registry-->>State: Read value when gauge is observed
```

The batch-size gauge follows a separate startup path:

```mermaid
flowchart TD
    Start["Component construction"] --> ReadConfig["Read configured batch size"]
    ReadConfig --> RegisterPending["Register pending gauge"]
    RegisterPending --> RegisterBatch["Register batch-size gauge"]
    RegisterBatch --> Ready["Metrics available to the registry"]
```

## Lifecycle And Scheduling

### Startup

`DeviceOnlineDispatchMetrics` is annotated as a Spring component. Its constructor receives:

1. A `DeviceOnlineDispatchRepository` for querying dispatch state.
2. A `MeterRegistry` for registering Micrometer gauges.
3. The configured batch size through `@Value`.

The constructor registers both gauges. The pending gauge observes `AtomicLong::get`, while the batch-size gauge reads the component’s configured `batchSize` field.

### Periodic Refresh

The package-private `refreshPending` method is annotated with `@Scheduled` and uses the value of `openframe.rmm.device-online.dispatch.interval` as its fixed delay. Each successful execution performs the following steps:

1. Calls `countByStatus(DeviceOnlineDispatchStatus.NEW)`.
2. Stores the returned count in the pending `AtomicLong`.
3. Leaves the value available for subsequent metric collection.

Because the schedule is fixed-delay, the next delay is measured after the current invocation completes according to Spring’s scheduling semantics.

### Refresh Failure Handling

Repository failures are caught locally. The component logs a warning containing the exception message and does not replace the current pending value. Consequently, a failed refresh leaves the last successfully observed count in place; the initial value remains `0` until the first successful refresh.

This behavior keeps a temporary repository error from terminating the scheduled task, but it also means consumers should consider metric freshness when interpreting a stable value during an outage.

## Dependencies And Boundaries

The Metrics module has a deliberately narrow boundary:

- It reads dispatch state through `DeviceOnlineDispatchRepository`.
- It depends on `DeviceOnlineDispatchStatus.NEW` to define the pending population.
- It publishes values through Micrometer rather than implementing a metrics transport.
- It does not dispatch devices, mutate dispatch records, or change dispatch status.
- It does not define an HTTP endpoint or a particular monitoring backend.

The surrounding client service and its metrics exporter determine how the registered meters become externally accessible. The module itself only registers meters with the provided `MeterRegistry`.

## Configuration Contract

The implementation expects these configuration properties:

| Property | Use | Read timing |
| --- | --- | --- |
| `openframe.rmm.device-online.dispatch.batch-size` | Sets the batch-size gauge value. | Component construction. |
| `openframe.rmm.device-online.dispatch.interval` | Sets the fixed delay between pending-count refreshes. | Scheduler initialization. |

The implementation does not provide defaults in the component. Values must therefore be supplied by the application’s effective configuration or by another configuration layer supported by the service.

## Operational Interpretation

A useful operational comparison is the pending count against the configured batch size:

- **Pending below batch size:** The current backlog fits within one configured drain batch, although this does not prove that processing is healthy.
- **Pending above batch size:** More than one drain batch may be required, so the queue may take multiple processing cycles to clear.
- **Pending continuously increasing:** New DEVICE_ONLINE work may be arriving faster than the dispatch worker can process it, or processing may be stalled.
- **Pending unchanged during a repository incident:** The value may be stale because failed refreshes preserve the last successful count.

The batch-size gauge is an observability aid, not a control mechanism. Changing it requires changing application configuration and restarting or otherwise reloading configuration according to the service’s deployment behavior.

## Concurrency And Consistency

The pending value is stored in an `AtomicLong`, allowing the scheduled refresh thread to update it safely while a metrics collector reads it. The gauge observes the atomic value rather than retaining a single sampled number inside the registry.

The two gauges are independent:

- The pending gauge changes only after a successful repository count.
- The batch-size gauge remains tied to the configured component value.

A scrape can therefore observe a pending count from the latest completed refresh alongside the configured batch size used by the running instance.

## Failure Modes

| Condition | Module behavior | Monitoring implication |
| --- | --- | --- |
| Repository count succeeds | Replaces the pending value with the returned count. | Pending gauge reflects the latest successful observation. |
| Repository count throws an exception | Logs a warning and retains the previous value. | The gauge may be stale until a later refresh succeeds. |
| No refresh has succeeded yet | Pending value remains `0`. | `0` does not necessarily mean the queue is empty during startup or an initial repository failure. |
| Invalid or missing batch-size configuration | Component construction or configuration binding may fail before gauges are registered. | The service’s configuration validation and startup logs must be inspected. |
| Invalid or missing interval configuration | Scheduler initialization may fail or the task may not be scheduled. | The pending gauge may remain at its initial value. |

## Maintenance Notes

When changing this module, preserve the following contracts unless the metric schema is intentionally versioned:

- Keep metric names stable for dashboards and alerts.
- Keep the `NEW` status filter aligned with the definition of an awaiting DEVICE_ONLINE dispatch.
- Retain safe concurrent access to the pending value.
- Keep repository failures from cancelling future scheduled refreshes.
- Update metric descriptions and operational documentation when the meaning of either gauge changes.

## Summary

Metrics is a small, read-only observability component for DEVICE_ONLINE dispatch processing. It registers one gauge for the pending `NEW` backlog and one gauge for the configured drain batch size. A fixed-delay scheduled task refreshes the backlog from the repository, while failures are logged and leave the last known value unchanged. This design gives operators a lightweight view of dispatch pressure without coupling metric collection to dispatch execution or to a specific monitoring backend.
