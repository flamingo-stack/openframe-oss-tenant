# Logging Metrics

The Logging Metrics module provides an in-process metrics layer for the OpenFrame client. It observes `tracing` events, recognizes metric fields for counters, gauges, and histograms, and stores the resulting values in a shared, asynchronously protected metrics store.

The implementation is supplied by the `openframe_agent_lib` artifact from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/metrics.rs). In this repository, it runs as part of the OpenFrame client rather than as a standalone service.

## Purpose and Scope

Logging Metrics connects structured client telemetry to an in-memory representation that other client code can query. Its responsibilities are deliberately focused:

- Define the supported metric value types.
- Attach metric metadata, labels, and timestamps to recorded values.
- Keep the latest counter or gauge for each metric name.
- Accumulate histogram samples for each metric name.
- Expose a `tracing_subscriber::Layer` that extracts metric data from events.
- Provide shared access through `Arc<RwLock<MetricsStore>>`.

The module does not persist metrics, export them to a remote monitoring system, or define a serialization format. Those concerns must be implemented by consumers of the shared store or by adjacent client telemetry components.

## Architecture Overview

The module has three primary parts: value and record models, the store, and the tracing layer.

```mermaid
flowchart LR
    Event["Tracing Event"] --> Visitor["Metric Visitor"]
    Visitor --> Layer["Metrics Layer"]
    Layer --> Lock["Shared Read Write Lock"]
    Lock --> Store["Metrics Store"]
    Store --> Records["Metric Records"]
    Records --> Query["Metrics Query"]
```

### Value and Record Models

`MetricValue` is an enum with three variants:

- `Counter(u64)` represents an unsigned integer measurement.
- `Gauge(f64)` represents a floating-point point-in-time measurement.
- `Histogram(Vec<f64>)` represents a collection of samples.

`Metric` combines a metric name, a `MetricValue`, a string-to-string label map, and a UTC timestamp. The fields are currently private and the structure is cloneable and debuggable. The source retains the metadata for future reads even though the current module does not expose field accessors.

### Metrics Store

`MetricsStore` owns a `HashMap<String, Metric>`. The map key is the metric name, so one metric name corresponds to one stored record.

This naming policy has different effects by metric type:

| Recording operation | Storage behavior |
| --- | --- |
| `record_counter` | Inserts or replaces the record for the name. |
| `record_gauge` | Inserts or replaces the record for the name. |
| `record_histogram` | Creates a histogram record if needed, then appends a sample to its vector. |

Because the key excludes labels and metric type, recording the same name with different labels replaces the existing counter or gauge metadata. Histogram labels are taken from the first record created for that name; later samples append to the existing vector without updating the labels or timestamp.

## Component Relationships

```mermaid
classDiagram
    class MetricValue {
        Counter(u64)
        Gauge(f64)
        Histogram(Vec~f64~)
    }
    class Metric {
        String name
        MetricValue value
        HashMap labels
        DateTime timestamp
    }
    class MetricsStore {
        HashMap metrics
        new()
        record_counter()
        record_gauge()
        record_histogram()
        get_metrics()
    }
    class MetricsLayer {
        Arc store
        new()
        on_event()
    }
    class MetricVisitor {
        Option metric
        record_f64()
        record_u64()
        record_debug()
    }
    MetricsStore o-- Metric
    Metric *-- MetricValue
    MetricsLayer --> MetricsStore
    MetricsLayer --> MetricVisitor
    MetricVisitor --> MetricValue
```

## Event Processing Flow

The tracing integration is implemented through `MetricsLayer`'s `Layer<S>` implementation. Every tracing event received by the layer is visited synchronously.

```mermaid
flowchart TD
    Start["Tracing event arrives"] --> Create["Create default metric visitor"]
    Create --> Record["Record event fields into visitor"]
    Record --> Found{{"Metric recognized?"}}
    Found -->|"No"| Ignore["Ignore event"]
    Found -->|"Yes"| Write["Acquire blocking write lock"]
    Write --> Type{{"Metric type"}}
    Type -->|"Counter"| Counter["Record or replace counter"]
    Type -->|"Gauge"| Gauge["Record or replace gauge"]
    Type -->|"Histogram"| Histogram["Append each sample"]
    Counter --> Release["Release lock"]
    Gauge --> Release
    Histogram --> Release
    Release --> End["Event processing complete"]
    Ignore --> End
```

### Metric Field Recognition

`MetricVisitor` recognizes metric values by tracing field name and Rust value type:

| Field name | Rust callback | Result |
| --- | --- | --- |
| `counter` | `record_u64` | `MetricValue::Counter` |
| `gauge` | `record_f64` | `MetricValue::Gauge` |
| `histogram` | `record_f64` | A one-sample `MetricValue::Histogram` |

The visitor also uses `record_debug` to add fields to the label map when a metric has already been recognized. Labels are keyed by the original tracing field name and values are formatted with the `Debug` formatter. The implementation does not independently parse strings, signed integers, or other numeric types as metrics.

A tracing event can therefore carry a recognized metric field and additional debug fields. The metric field establishes the metric value, while subsequent debug fields can become labels. Events without a recognized metric field are ignored by the layer.

## Recording and Querying Metrics

### Constructing the Layer

`MetricsLayer::new()` creates a new `MetricsStore`, wraps it in `Arc<RwLock<...>>`, and returns both:

1. The layer to install in a tracing subscriber.
2. The same shared store handle for readers or other producers.

This allows instrumentation and inspection to use the same store without copying records.

Conceptually, initialization follows this sequence:

```mermaid
sequenceDiagram
    participant Client as "Client initialization"
    participant Layer as "Metrics Layer"
    participant Store as "Shared metrics store"
    participant Sub as "Tracing subscriber"
    Client->>Layer: new()
    Layer->>Store: Create empty MetricsStore
    Layer-->>Client: Return layer and shared store handle
    Client->>Sub: Install layer
    Sub-->>Layer: Deliver tracing events
```

### Direct Store Operations

The store exposes four operations:

- `new()` creates an empty store.
- `record_counter(name, value, labels)` stores a counter with the current UTC timestamp.
- `record_gauge(name, value, labels)` stores a gauge with the current UTC timestamp.
- `record_histogram(name, value, labels)` appends a sample, creating the histogram record when the name is first seen.
- `get_metrics()` returns a vector of references to the records currently held in the map.

`get_metrics()` borrows records from the store. Callers must hold an appropriate read guard for the lifetime of those references when accessing the store through `RwLock`.

### Histogram Semantics

The tracing visitor creates a one-sample histogram for each `histogram` field. The layer then iterates through that vector and calls `record_histogram` for each sample. Direct callers can also record samples one at a time.

The result is an append-only sample vector for a metric name during the store's lifetime. There is no built-in trimming, aggregation, percentile calculation, reset operation, or memory bound. Long-running clients should account for the potential growth of histogram vectors.

## Concurrency Model

The store is shared as `Arc<RwLock<MetricsStore>>`:

- Multiple readers can inspect the store concurrently through the read side of the lock.
- Writers obtain exclusive access while inserting, replacing, or appending records.
- `MetricsLayer::on_event` uses `blocking_write`, so event processing waits synchronously for exclusive access.

The blocking write is important operationally: tracing callbacks are synchronous, and the layer does not spawn an asynchronous task to record an event. Consumers should avoid holding a write lock for unrelated work, and should avoid performing slow operations while holding a read or write guard.

## Integration Boundaries

Logging Metrics is one stage in the broader client logging path. The supplied module tree identifies adjacent responsibilities, but no local documentation files for those modules were generated in this run. Their roles can be summarized without creating unverified internal links:

- The logging core initializes the tracing and file-logging stack and exposes the metrics store handle.
- The logging parser converts log content into structured log entries.
- The logging source tracks file positions and read or rollback state.
- The logging rotation component manages offsets and rotation decisions.
- The logging shipping component batches and sends logs.
- NATS log streaming publishes live log data through the client messaging path.

Logging Metrics should be understood as telemetry state associated with the tracing pipeline, not as the log shipping mechanism. Recording a metric does not itself publish a log batch or send data over NATS.

## Operational Considerations

### Metric Names and Collisions

The effective identity of a stored metric is only its `name`. Use stable, unique names for logically distinct measurements. Do not rely on labels to separate multiple counter or gauge series unless replacement behavior is acceptable.

### Timestamp Behavior

Counters and gauges receive a new timestamp each time they are recorded. A histogram receives a timestamp when its record is first created. Appending later histogram samples does not update that timestamp.

### Label Behavior

Labels are stored as strings. Debug formatting may add representation-specific details such as quotes or type formatting. The module does not normalize labels, validate cardinality, or prevent sensitive values from being recorded. Instrumentation should keep labels bounded and avoid including secrets or personal data.

### Memory Use

The store retains records until it is dropped. Counters and gauges retain one record per name, while histograms retain every sample in a vector. If histogram data is collected frequently, an external consumer or a future extension should define retention, aggregation, or export behavior.

### Unsupported Events

Events using a different field name or numeric type are not converted into metrics. For example, an integer field named `gauge` is not handled by `record_u64`, and a floating-point field named `counter` is not handled by `record_f64`. Instrumentation must use the expected field names and value types.

## API Summary

| Component | Responsibility |
| --- | --- |
| `MetricValue` | Represents counter, gauge, or histogram data. |
| `Metric` | Stores a name, value, labels, and UTC timestamp. |
| `MetricsStore` | Maintains named metric records and recording operations. |
| `MetricsLayer` | Connects tracing events to the shared store. |
| `MetricVisitor` | Extracts recognized metric fields and debug labels from events. |
| `new` | Creates a layer and its shared store. |
| `record_counter` | Inserts or replaces a counter record. |
| `record_gauge` | Inserts or replaces a gauge record. |
| `record_histogram` | Creates or appends to a histogram record. |
| `get_metrics` | Returns borrowed references to stored records. |

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library and consumed through the OpenFrame client artifact:

- [Logging Metrics source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/metrics.rs)
