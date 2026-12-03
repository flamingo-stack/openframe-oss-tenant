# Logging Metrics

The Logging Metrics module provides an in-process metrics layer for the OpenFrame client. It defines metric value types, stores the most recently recorded counter and gauge values, accumulates histogram samples, and integrates with the `tracing` subscriber pipeline so metrics can be recorded from tracing events.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is used by this repository's OpenFrame client. The source file is [`metrics.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/metrics.rs).

## Purpose And Scope

Logging Metrics is an in-memory collection layer rather than a complete metrics export system. Its responsibilities are:

- Represent counters, gauges, and histogram samples through `MetricValue`.
- Associate a metric with a name, labels, and a UTC timestamp through `Metric`.
- Store metrics by name in `MetricsStore`.
- Expose a thread-safe store through `Arc<RwLock<MetricsStore>>`.
- Translate selected `tracing` event fields into metric records through `MetricsLayer`.
- Provide explicit recording methods for code that already has metric values.

The module does not currently define a network exporter, persistence format, aggregation policy for counters or gauges, label extraction from structured fields, or retention limits for histogram samples.

## Architectural Overview

Logging Metrics has three layers: metric data types, an in-memory store, and a `tracing_subscriber` integration layer.

```mermaid
flowchart LR
    EventSource["Tracing Event Source"] --> MetricsLayer["MetricsLayer"]
    MetricsLayer --> MetricVisitor["MetricVisitor"]
    MetricVisitor --> MetricValue["MetricValue"]
    MetricsLayer --> SharedStore["Arc RwLock MetricsStore"]
    SharedStore --> MetricsStore["MetricsStore"]
    MetricsStore --> Metric["Metric Records"]
```

`MetricsLayer::new` creates both the layer and the shared store handle. The layer receives tracing events, while other client code can retain the returned store handle and inspect the same data.

## Core Data Model

### Metric Value

`MetricValue` is the supported value representation:

- `Counter(u64)` stores an unsigned integer observation.
- `Gauge(f64)` stores a floating-point observation.
- `Histogram(Vec<f64>)` stores one or more floating-point samples.

The enum is cloneable and debuggable, allowing values to be passed between the tracing visitor and store methods.

### Metric

`Metric` contains the metadata and value for one named metric:

| Field | Type | Meaning |
| --- | --- | --- |
| `name` | `String` | Metric identifier. |
| `value` | `MetricValue` | Counter, gauge, or histogram value. |
| `labels` | `HashMap<String, String>` | Metric metadata captured at record time. |
| `timestamp` | `chrono::DateTime<chrono::Utc>` | UTC time assigned when the record is created. |

The fields are private to the source module. Consumers interact with records through `MetricsStore::get_metrics`, which returns references to the stored metrics.

### Metrics Store

`MetricsStore` maintains a `HashMap<String, Metric>` keyed by metric name. It can be constructed with `MetricsStore::new` or its `Default` implementation.

The keying strategy means that counters and gauges are replacement-oriented: recording another value under the same name replaces the previous record, including its labels and timestamp. Histograms are different: the first record creates a histogram entry, and subsequent samples under the same name are appended to its vector.

## Recording Behavior

### Counters

`record_counter` creates a `MetricValue::Counter` record and inserts it under the supplied name. A later counter with the same name overwrites the earlier counter rather than adding to it.

### Gauges

`record_gauge` creates a `MetricValue::Gauge` record and inserts it under the supplied name. A later gauge with the same name overwrites the earlier gauge.

### Histograms

`record_histogram` looks up the metric by name. If no record exists, it creates an empty histogram and then appends the supplied sample. If the existing value is a histogram, it appends to the existing vector.

The method only appends when the stored value is `MetricValue::Histogram`. Because the store is keyed only by name, a histogram name previously used for a counter or gauge does not automatically change type; the method finds the existing record but does not replace a non-histogram value.

### Reading Metrics

`get_metrics` returns a vector of references to all values currently held by the store. The method does not sort the results, so callers should not depend on iteration order. It also does not remove, reset, or export records.

## Tracing Integration

`MetricsLayer` implements `tracing_subscriber::Layer<S>` for any `S` that implements `tracing::Subscriber`. Its `on_event` callback processes every tracing event delivered to the layer.

The callback creates a default `MetricVisitor`, asks the event to record its fields into that visitor, and then writes the visitor's metric into the shared store. The write uses `blocking_write` on the Tokio `RwLock`.

```mermaid
sequenceDiagram
    participant Producer as Tracing Producer
    participant Layer as MetricsLayer
    participant Visitor as MetricVisitor
    participant Lock as Shared Store Lock
    participant Store as MetricsStore
    Producer->>Layer: Emit tracing event
    Layer->>Visitor: Record event fields
    Visitor-->>Layer: Metric name, value, labels
    Layer->>Lock: Acquire write access
    Lock->>Store: Record observation
    Store-->>Layer: Store updated
```

If the visitor does not recognize a metric field, the event is ignored by this layer. If it recognizes one, the layer dispatches to the corresponding store method:

- `Counter` calls `record_counter`.
- `Gauge` calls `record_gauge`.
- `Histogram` calls `record_histogram` once for each sample in the vector.

## Metric Field Recognition

`MetricVisitor` implements `tracing::field::Visit` and recognizes metric fields by both field name and Rust value type.

| Tracing field | Accepted value type | Result |
| --- | --- | --- |
| `counter` | `u64` | A counter named `counter`. |
| `gauge` | `f64` | A gauge named `gauge`. |
| `histogram` | `f64` | A histogram named `histogram` with one sample. |

The current visitor uses the field name itself as the metric name. Consequently, tracing events emitted with the field names above all share the fixed names `counter`, `gauge`, or `histogram` unless the implementation is extended to derive names from another field.

### Label Collection

`record_debug` adds fields to the label map only after a metric has already been recognized. Labels use the tracing field name as the key and the debug-formatted field value as the string value.

This ordering has an important consequence: fields encountered before the metric field cannot be added to the metric because no metric exists in the visitor at that point. Also, fields named `counter`, `gauge`, or `histogram` are interpreted according to their typed visitor method and are not treated as general labels.

```mermaid
flowchart TD
    Start["Tracing Event"] --> Visit["MetricVisitor Records Fields"]
    Visit --> Counter{{"Field Is counter u64?"}}
    Counter -->|"Yes"| CounterMetric["Create Counter Metric"]
    Counter -->|"No"| Gauge{{"Field Is gauge f64?"}}
    Gauge -->|"Yes"| GaugeMetric["Create Gauge Metric"]
    Gauge -->|"No"| Histogram{{"Field Is histogram f64?"}}
    Histogram -->|"Yes"| HistogramMetric["Create Histogram Metric"]
    Histogram -->|"No"| Label["If Metric Exists, Add Debug Field As Label"]
    CounterMetric --> Label
    GaugeMetric --> Label
    HistogramMetric --> Label
    Label --> Finish["Layer Writes Metric"]
```

## Concurrency Model

The layer owns an `Arc<RwLock<MetricsStore>>`. `MetricsLayer::new` clones the `Arc` so that the layer and its caller share the same store. This supports concurrent access from client tasks while preserving exclusive mutation during recording.

The explicit store methods accept `&mut self`, so direct callers need mutable access to a store or a write guard. The layer hides that detail by acquiring a write guard internally for each recognized event.

Because `on_event` is synchronous and calls `blocking_write`, integrations should consider the execution context in which the layer is installed. The implementation is designed around the current tracing callback contract, but blocking lock acquisition can be significant if writers are contending or if the callback runs on a thread where blocking is undesirable.

## Typical Lifecycle

```mermaid
flowchart TD
    Construct["Call MetricsLayer::new"] --> Pair["Receive Layer And Shared Store"]
    Pair --> Install["Install Layer In Tracing Subscriber"]
    Install --> Emit["Client Emits Tracing Event"]
    Emit --> Capture["Visitor Captures Recognized Metric"]
    Capture --> Write["Layer Writes To Store"]
    Write --> Inspect["Caller Reads get_metrics"]
    Inspect --> Export["Caller May Export Or Report Values"]
```

The final export step is outside the module. The module makes the values available but does not prescribe how they are serialized, shipped, or visualized.

## Public API Summary

| Component | Responsibility |
| --- | --- |
| `MetricValue` | Enumerates counter, gauge, and histogram representations. |
| `Metric` | Holds a metric value and its metadata. |
| `MetricsStore` | Owns named metric records and provides explicit record/read operations. |
| `MetricsStore::new` | Creates an empty store. |
| `MetricsStore::record_counter` | Replaces the named metric with a counter record. |
| `MetricsStore::record_gauge` | Replaces the named metric with a gauge record. |
| `MetricsStore::record_histogram` | Creates or extends a histogram sample vector. |
| `MetricsStore::get_metrics` | Returns references to all stored metrics. |
| `MetricsLayer` | Bridges tracing events to the shared store. |
| `MetricsLayer::new` | Returns a layer and its shared store handle. |
| `get_metrics` | Listed as a module-level core component; the source implementation exposes the store's `get_metrics` method. |
| `record_counter` | Listed as a module-level core component; the source implementation exposes the store's `record_counter` method. |
| `record_gauge` | Listed as a module-level core component; the source implementation exposes the store's `record_gauge` method. |
| `record_histogram` | Listed as a module-level core component; the source implementation exposes the store's `record_histogram` method. |

The last four entries correspond to the documented operation names in the module inventory; in the supplied source they are implemented as `MetricsStore` methods rather than separate free functions.

## Operational Characteristics And Limitations

- **In-memory lifetime:** All values are lost when the process exits or the store is dropped.
- **Name collisions:** Counter and gauge observations replace prior values with the same name.
- **Histogram growth:** Histogram samples are retained in a vector without an explicit bound, window, or aggregation.
- **Unordered reads:** `HashMap` iteration order is unspecified.
- **Limited automatic labels:** The visitor captures debug fields only after a metric has been recognized.
- **Fixed automatic names:** The recognized field names also become the metric names.
- **No export protocol:** Prometheus, OpenTelemetry, NATS, and other transport integrations are not implemented in this module.
- **Timestamp semantics:** A timestamp is assigned when a metric record is created. Appending a histogram sample does not update the existing record timestamp.
- **Type stability is implicit:** A name should be used consistently for one metric type because the store does not provide a type migration policy.

## Extension Guidance

Changes to this module should preserve the separation between collection and delivery. Suitable future extensions include bounded histogram retention, explicit metric-name and label fields, snapshot or reset operations, deterministic output ordering, and an asynchronous or non-blocking recording path.

Any exporter should treat the returned metric references as a snapshot-like view only for the duration of the borrow. If data must be sent asynchronously, the exporter should copy the needed names, values, labels, and timestamps before releasing the store guard.

## Dependency And Ownership Context

The source is part of the OpenFrame OSS Library's Rust OpenFrame client and is consumed here through the `openframe_agent_lib` artifact. At runtime, the module depends on the Rust tracing ecosystem for event interception, Tokio for the shared read-write lock, and Chrono for UTC timestamps. The supplied implementation also relies on the standard library's `HashMap`, `Arc`, and formatting traits.

The module is therefore best understood as a client-local observability primitive: it observes tracing events and maintains an accessible in-process representation, while higher-level client services or deployment integrations remain responsible for deciding whether and where those metrics are published.
