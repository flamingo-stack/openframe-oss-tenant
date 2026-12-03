# Logging Metrics

## Overview

The Logging Metrics module provides an in-process metrics layer for the OpenFrame client. It captures selected `tracing` event fields, converts them into counters, gauges, or histogram samples, and stores the latest metric state in a concurrency-safe in-memory store.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client in this repository through the `openframe_agent_lib` Cargo artifact. The available repository ecosystem data identifies that artifact at version `0.0.5`. The implementation source is [`metrics.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/metrics.rs).

Logging Metrics is intentionally small. It does not export metrics, persist them, or perform aggregation beyond the histogram sample list. Its responsibility ends at capturing and exposing the current contents of `MetricsStore` to the surrounding logging and monitoring code.

## Responsibilities

The module has four primary responsibilities:

- Define the supported metric value types through `MetricValue`.
- Store metric metadata and values in `MetricsStore`.
- Provide recording operations for counters, gauges, and histogram samples.
- Adapt `tracing` events into metric records through `MetricsLayer` and its internal visitor.

The module also establishes the synchronization boundary used by callers: the store is shared through `Arc<RwLock<MetricsStore>>`, allowing metric producers and readers to operate across asynchronous client tasks.

## Architecture Overview

```mermaid
flowchart LR
    EventSource["Tracing Event"] --> Layer["MetricsLayer"]
    Layer --> Visitor["MetricVisitor"]
    Visitor --> Value["MetricValue"]
    Value --> Store["MetricsStore"]
    Store --> Snapshot["get_metrics()"]
    Layer -.-> Shared["Arc<RwLock<MetricsStore>>"]
    Shared -.-> Store
```

`MetricsLayer` implements the `tracing_subscriber::Layer` interface. For every event received by `on_event`, it creates a `MetricVisitor`, asks the event to record its fields into that visitor, and then writes the resulting metric to the shared store.

## Core Types

### MetricValue

`MetricValue` is the tagged representation of supported metric data:

- `Counter(u64)` stores an unsigned integer measurement.
- `Gauge(f64)` stores a floating-point measurement.
- `Histogram(Vec<f64>)` stores one or more floating-point samples.

The enum is cloneable and debuggable, which allows metric values to be moved from event processing into storage without exposing implementation-specific tracing types.

### Metric

`Metric` combines a metric name, value, labels, and UTC timestamp. Its fields are currently private:

- `name` identifies the metric key.
- `value` contains a `MetricValue`.
- `labels` stores field names and formatted debug values.
- `timestamp` records when the metric record was created or initialized.

The type retains metadata for future consumers, although the current implementation does not provide field-level accessors. `get_metrics` returns references to `Metric` values, so code in the defining crate can inspect them while the store remains borrowed.

### MetricsStore

`MetricsStore` owns a `HashMap<String, Metric>`. The map key is the metric name supplied to a recording method. It provides:

- `new` to create an empty store.
- `record_counter` to insert or replace a counter.
- `record_gauge` to insert or replace a gauge.
- `record_histogram` to create a histogram record or append a sample.
- `get_metrics` to return references to all stored records.

The store derives `Default`, while `new` explicitly constructs the same empty state.

### MetricsLayer

`MetricsLayer` contains an `Arc<RwLock<MetricsStore>>`. Its `new` function returns both the layer and the same shared store handle:

```rust
let (layer, store) = MetricsLayer::new();
```

This dual return value lets the tracing subscriber own the layer while another part of the client retains a handle for inspection or reporting.

## Metric Recording Semantics

### Counters

`record_counter` inserts a `Metric` under the supplied name. An existing entry with that name is replaced, rather than incremented. The method therefore records a counter value but does not implement counter accumulation.

When generated from a tracing event, the current visitor uses the literal field name `counter` as the metric name. Unless an outer layer transforms the event or the store is called directly with a different name, counter events consequently share the same map key and the newest value replaces the earlier value.

### Gauges

`record_gauge` follows the same replacement behavior as counters. It stores the latest floating-point value for a metric key and timestamps the replacement at the time of recording.

Tracing events produce a gauge when a field named `gauge` is recorded as an `f64`. The visitor does not derive a separate name from the event target or span metadata.

### Histograms

`record_histogram` differs from the other recording methods. It creates a `Histogram` vector when the metric name is not present and appends subsequent samples to that vector.

For tracing events, the visitor creates a histogram containing the current sample. `MetricsLayer::on_event` then iterates over that vector and records each sample. This makes histogram values accumulate under their key while counters and gauges are replaced.

The implementation does not calculate buckets, count, sum, minimum, maximum, percentiles, or rolling windows. Consumers receive the raw sample vector and must perform any further aggregation.

## Tracing Event Conversion

The internal `MetricVisitor` implements `tracing::field::Visit`. It recognizes fields by both field name and Rust value type:

| Field name | Rust value | Result |
| --- | --- | --- |
| `counter` | `u64` | `MetricValue::Counter` |
| `gauge` | `f64` | `MetricValue::Gauge` |
| `histogram` | `f64` | One histogram sample |
| Any other field | Debug-formatted value | A label, when a metric has already been recognized |

The visitor starts with no metric. A recognized metric field initializes `metric` with an empty label map. Later debug fields are added as labels in `field.name()` to `format!("{:?}", value)` form.

This ordering has an important consequence: labels are collected only after a recognized metric has initialized the visitor. Events should therefore emit the metric field before any label fields if label capture is required. The visitor also stores only one metric tuple per event; a later recognized metric field can replace the earlier tuple.

```mermaid
flowchart TD
    Start["Receive tracing event"] --> Record["Record event fields into MetricVisitor"]
    Record --> Recognize{{"Recognized metric field?"}}
    Recognize -->|"No"| Ignore["Ignore event"]
    Recognize -->|"Yes"| Initialize["Initialize metric value and empty labels"]
    Initialize --> Fields["Process remaining fields"]
    Fields --> Label["Add debug fields as labels"]
    Label --> Write["Acquire write lock"]
    Write --> Type{{"Metric type"}}
    Type -->|"Counter"| ReplaceCounter["Replace counter entry"]
    Type -->|"Gauge"| ReplaceGauge["Replace gauge entry"]
    Type -->|"Histogram"| AppendSample["Append histogram sample"]
```

## Concurrency Model

`MetricsLayer::new` places the store behind `Arc<RwLock<_>>`. The shared ownership model supports multiple readers and serialized writers:

- Readers acquire a read lock before inspecting the store.
- Recording through the tracing layer acquires a write lock.
- The layer uses `blocking_write` inside `on_event` because the `Layer` callback is synchronous.

The write lock is held while the selected `MetricsStore` recording method runs. The critical section is short and contains only hash-map updates and histogram-vector appends. Nevertheless, callers should avoid performing slow work while holding a read or write guard obtained from the shared handle.

Because `blocking_write` is used, event processing should be considered a synchronous boundary. Integrations must ensure that this callback is compatible with the executor and subscriber configuration used by the client.

## End-To-End Data Flow

```mermaid
sequenceDiagram
    participant Producer as "Client Component"
    participant Subscriber as "Tracing Subscriber"
    participant Layer as "MetricsLayer"
    participant Visitor as "MetricVisitor"
    participant Store as "MetricsStore"
    participant Reader as "Metrics Reader"
    Producer->>Subscriber: Emit tracing event with metric field
    Subscriber->>Layer: Invoke on_event
    Layer->>Visitor: Record event fields
    Visitor-->>Layer: Return metric value and labels
    Layer->>Store: Acquire write lock
    Layer->>Store: Record or append metric
    Store-->>Layer: Release write lock
    Reader->>Store: Acquire read lock
    Store-->>Reader: Return metric references
```

## Lifecycle

A typical lifecycle is:

1. Construct a layer and shared store with `MetricsLayer::new`.
2. Register the layer with the client’s tracing subscriber.
3. Emit tracing events using the recognized field names and value types.
4. Let `MetricsLayer::on_event` translate events and update the store.
5. Read the current records through the shared `Arc<RwLock<MetricsStore>>` handle.
6. Replace or discard the store when the client logging lifecycle ends.

The module itself has no background task, timer, shutdown hook, persistence mechanism, network exporter, or retention policy. Those concerns belong to the surrounding logging or monitoring services.

## Integration Guidance

### Emitting Supported Events

A producer should use the exact field names expected by `MetricVisitor` and matching Rust types. Conceptually, the event shape is:

```rust
tracing::info!(counter = 1_u64, operation = "registration", "operation completed");
tracing::info!(gauge = 0.75_f64, component = "connection", "load sampled");
tracing::info!(histogram = 125.0_f64, operation = "request", "latency sampled");
```

The metric field should appear before debug fields intended to become labels. The examples show the field contract; actual event targets and logging configuration are selected by the calling client code.

### Reading Metrics

A reader uses the shared store handle returned by `MetricsLayer::new` and takes a read lock before calling `get_metrics`. The returned vector contains references valid for the duration of that read guard.

```rust
let guard = store.read().await;
let metrics = guard.get_metrics();
```

Consumers should treat the returned records as a current snapshot of the in-memory store, not as an immutable history. Counter and gauge entries may be replaced, and histogram vectors may grow as new events arrive.

## Operational Characteristics And Limitations

- **In-memory only:** all records disappear when the store is dropped or the process exits.
- **Name-keyed replacement:** counters and gauges overwrite entries with the same name.
- **Raw histogram storage:** histogram samples grow without built-in bounds or aggregation.
- **Limited label extraction:** labels are debug-formatted fields recorded after metric recognition.
- **Single metric per event:** the visitor retains one metric tuple, so multiple metric fields in one event are not independently exported.
- **Private record fields:** consumers outside the defining module need an API supplied by the surrounding crate to interpret individual fields.
- **No external delivery:** this module does not publish to NATS, HTTP, files, or a metrics backend.

These characteristics are important when using the module for high-volume or long-running telemetry. A surrounding integration should define sampling, snapshotting, export, retention, and aggregation policies explicitly.

## Relationship To Surrounding Logging Components

Logging Metrics is one stage in the client’s broader logging subsystem. The adjacent logging components provide concerns that this module does not implement, such as log initialization, log file handling, log parsing, source management, rotation, shipping, and streaming. Logging Metrics can be attached to the same `tracing` pipeline, but it remains independent of file rotation and remote log delivery.

The module should therefore be understood as a capture and storage adapter: it observes structured tracing events and makes recognized measurements available to the client runtime. It is not a general-purpose telemetry protocol or a replacement for the client’s log transport mechanisms.

## Source Reference

- [OpenFrame OSS Library `metrics.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/metrics.rs)
