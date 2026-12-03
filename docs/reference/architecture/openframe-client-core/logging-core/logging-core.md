# Logging Core

The Logging Core module provides the OpenFrame client’s process-wide logging bootstrap and observability boundary. It configures `tracing`, selects a platform-appropriate log location, writes either compact text or structured JSON, records log-level metrics, exposes the active log file and metrics store, and provides a direct-write fallback for situations in which the tracing pipeline is unavailable.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library. The source for this module is [`clients/openframe-client/src/logging/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/mod.rs).

## Purpose and Scope

Logging Core is the root of the client logging subsystem. It is responsible for:

- Initializing logging once during application startup.
- Selecting system or development-mode log directories through `DirectoryManager`.
- Verifying that the selected directory is usable before opening the log file.
- Choosing compact text output by default or structured JSON when `OPENFRAME_LOG_FORMAT=json` is set.
- Filtering events through `EnvFilter`, with `info,async_nats=warn` as the fallback filter.
- Sending log records to the configured file and, when enabled, to standard output or standard error.
- Attaching a metrics layer that counts events by log level.
- Preserving a direct file handle for `manual_log` fallback writes.
- Optionally starting log shipping when both a shipping endpoint and agent identifier are available.

Log parsing, source tracking, rotation, metrics storage, NATS streaming, and shipping are implemented by sibling components in the same logging subsystem. Logging Core assembles those capabilities but does not itself parse lines or perform rotation. In particular, the source code states that rotation is coordinated by `LogStreamingRunManager` so streaming can complete before a file is rotated.

## Position in the Client Architecture

The client initializes Logging Core early so subsequent services, listeners, authentication flows, command execution, and update operations can emit diagnostics through the process-wide tracing subscriber. The module is part of the Rust `openframe-client-core` library supplied by the OpenFrame OSS Library and consumed by this repository’s client runtime.

```mermaid
flowchart LR
    Runtime["OpenFrame Client Runtime"] --> Init["Logging Core init"]
    Init --> Directories["Directory Manager"]
    Init --> Filter["Environment Filter"]
    Init --> Output["Text or JSON Output"]
    Init --> Metrics["Metrics Layer"]
    Output --> LogFile["openframe.log"]
    Output --> ProcessOutput["Stdout or Stderr"]
    Metrics --> MetricsStore["Metrics Store"]
    Init --> Shipping["Optional Log Shipping"]
    Shipping --> Endpoint["Configured Log Endpoint"]
```

## Module Components

| Component | Responsibility |
| --- | --- |
| `init` | Initializes normal logging with file and process output. |
| `init_file_only` | Initializes logging with file output while suppressing the normal stdout layer. |
| `init_inner` | Performs one-time directory checks, file setup, subscriber construction, initial logging, and optional shipping setup. |
| `JsonLayer` | Implements a `tracing_subscriber::Layer` that serializes events, span context, source metadata, and errors as JSON. |
| `manual_log` | Writes a timestamped fallback line directly to the active file and stdout. |
| `get_log_file_path` | Resolves `openframe.log` under the system or development user log directory. |
| `get_metrics_store` | Returns the process-wide metrics store after initialization. |
| `LOG_FILE` | Stores the file used by direct fallback logging. |
| `LOG_GUARD` | Keeps the non-blocking text file writer alive for the process lifetime. |
| `METRICS_STORE` | Stores the shared metrics store created during initialization. |

## Initialization Lifecycle

`init` and `init_file_only` both delegate to the private `init_inner` function. The difference is whether normal text-mode initialization includes a stdout formatting layer.

```mermaid
flowchart TD
    Start["Startup calls init or init_file_only"] --> Once["Enter one-time initialization gate"]
    Once --> Mode{"Development mode?"}
    Mode -->|"Yes"| UserDirs["Use development user log directory"]
    Mode -->|"No"| SystemDirs["Use system log directory"]
    UserDirs --> Health["Run directory health check"]
    SystemDirs --> Health
    Health -->|"Failure"| InitError["Report initialization error"]
    Health -->|"Success"| Path["Resolve openframe.log"]
    Path --> Fallback["Open direct fallback file"]
    Fallback --> Metrics["Create metrics layer and global store"]
    Metrics --> Filter["Build EnvFilter"]
    Filter --> Format{"JSON format?"}
    Format -->|"Yes"| Json["Install JsonLayer and metrics layer"]
    Format -->|"No"| Text["Install text layers and metrics layer"]
    Json --> Subscriber["Set global tracing subscriber"]
    Text --> Subscriber
    Subscriber --> Initial["Emit initialization records"]
    Initial --> Ship{"Endpoint and agent ID present?"}
    Ship -->|"Yes"| StartShip["Construct LogShipper"]
    Ship -->|"No"| Ready["Logging ready"]
    StartShip --> Ready
```

### Initialization Preconditions

Before a subscriber is installed, the module:

1. Chooses `DirectoryManager::for_development()` when `OPENFRAME_DEV_MODE` is present. Otherwise it uses `DirectoryManager::new()`.
2. Calls `perform_health_check()` on the selected directory manager.
3. Resolves the log path with `get_log_file_path`.
4. Opens the log file in create-and-append mode and stores a second handle in `LOG_FILE` for direct fallback writes.
5. Creates the metrics layer and publishes its metrics store through `METRICS_STORE`.

A directory health-check failure or failure to open the fallback file is returned as an `std::io::Error`, and an explanatory message is sent to standard error.

### One-Time Initialization

A process-wide `Once` prevents multiple attempts from installing competing global subscribers. The subscriber is installed with `tracing::subscriber::set_global_default`, so all later tracing events use the configuration selected by the first successful initialization path.

Callers should initialize Logging Core once, early in process startup, before services and background tasks begin emitting events. The module does not provide a reset or shutdown API. The non-blocking writer guard is intentionally retained in `LOG_GUARD` for the process lifetime.

## Log Destination Resolution

`get_log_file_path` always names the file `openframe.log`. Its parent directory depends on the development-mode environment flag:

| Condition | Directory source | Result |
| --- | --- | --- |
| `OPENFRAME_DEV_MODE` is present | `DirectoryManager::user_logs_dir()` | User-scoped `openframe.log` |
| `OPENFRAME_DEV_MODE` is absent | `DirectoryManager::logs_dir()` | System-scoped `openframe.log` |

The module does not construct operating-system-specific paths itself. Directory creation, permissions, and platform-specific locations remain the responsibility of `DirectoryManager` from the platform directories component.

## Output Modes

### Text Mode

Text mode is the default unless `OPENFRAME_LOG_FORMAT` equals `json`, ignoring case. It installs a compact, single-line formatter with target and level fields and ANSI color disabled.

- The file layer writes through `tracing_appender::non_blocking`.
- The `WorkerGuard` is retained in `LOG_GUARD` so queued records continue to flush.
- Normal initialization adds a matching stdout layer.
- File-only initialization omits the stdout layer while retaining file output.
- The environment filter applies to both text destinations.

Text mode is intended to be easy to read in local logs while remaining suitable for service supervisors and log collection agents.

### JSON Mode

JSON mode is selected with `OPENFRAME_LOG_FORMAT=json`. The `JsonLayer` opens the log file directly and writes one serialized `LogEntry` per event.

Each JSON entry can contain:

| Field | Description |
| --- | --- |
| `timestamp` | UTC timestamp with microsecond precision. |
| `level` | Event level such as `INFO`, `WARN`, or `ERROR`. |
| `target` | The tracing event target. |
| `module_path` | Rust module path when supplied by event metadata. |
| `file` | Source file when supplied by event metadata. |
| `line` | Source line when supplied by event metadata. |
| `thread` | Debug representation of the current thread identifier. |
| `message` | Dedicated message text captured from the event. |
| `error` | Optional error field. |
| Additional context | Event fields merged with fields captured from enclosing spans. |

JSON records are written to the file and also routed to process output. Records at `INFO` or lower severity go to stdout; warnings and errors go to stderr.

## Structured Context and `JsonLayer`

`JsonLayer` implements the `Layer` trait for any compatible `tracing` subscriber. It handles two event types:

1. `on_new_span` records span attributes and stores them in the span extensions as `SpanFields`.
2. `on_event` records event fields, retrieves active span fields, updates metrics, serializes a `LogEntry`, and writes the result.

Span context is merged from the root span toward the leaf span. Event fields are applied afterward, so an event’s own field takes precedence when it uses the same key as a span field. This allows records to retain identifiers such as `tool_id` without requiring every event to repeat them.

```mermaid
sequenceDiagram
    participant Caller as "Client Code"
    participant Tracing as "Tracing Subscriber"
    participant Layer as "JsonLayer"
    participant Span as "Active Span Context"
    participant Store as "Metrics Store"
    participant File as "Log File"
    participant Process as "Stdout or Stderr"
    Caller->>Tracing: Emit span or event
    Tracing->>Layer: on_new_span or on_event
    Layer->>Span: Read enclosing fields
    Layer->>Store: Record log_count by level
    Layer->>File: Append serialized JSON
    Layer->>Process: Write JSON by severity
```

The visitor treats the `message` field specially so it appears in the dedicated `message` property rather than being duplicated in the context map. A string field named `error` is stored in the optional `error` property. Other string and debug-formatted values are retained as context fields.

## Metrics Integration

Initialization creates `metrics::MetricsLayer` and stores its shared `MetricsStore` in `METRICS_STORE`. The JSON layer also maintains a metrics handle and increments `log_count` for every JSON event, labeling the counter with the event level.

`get_metrics_store` returns `Some` after the global store has been initialized and `None` before initialization. Consumers can use this accessor to inspect or extend client logging metrics without constructing a second store.

The metrics implementation itself is maintained by the logging metrics component. Logging Core owns the global exposure point and connects the metrics layer to the tracing subscriber.

## Manual Fallback Logging

`manual_log` is intended for paths where the tracing subscriber may not be available or reliable. It:

1. Creates a UTC RFC 3339 timestamp with microsecond precision.
2. Formats a single line as `timestamp level [manual] message`.
3. Locks the global fallback file handle and appends the line when a file is available.
4. Flushes the file immediately.
5. Prints the same line to stdout so service supervisors such as LaunchDaemon can capture it.

The fallback file handle is initialized during normal setup before the tracing subscriber is installed. File-locking or write failures are deliberately ignored so fallback logging does not cause the calling operation to fail.

After subscriber installation, initialization emits a tracing info event. Normal initialization also calls `manual_log` with an initialization message. JSON event handling does not call `manual_log`, avoiding duplicate JSON and manual records.

## Filtering and Environment Controls

| Environment setting | Effect |
| --- | --- |
| `OPENFRAME_DEV_MODE` | Selects the user-scoped development log directory. Any present value enables the mode. |
| `OPENFRAME_LOG_FORMAT=json` | Selects structured JSON output. Other values use compact text output. |
| `RUST_LOG` and other `EnvFilter` inputs | Configure tracing verbosity when accepted by `EnvFilter`. |

When the environment filter cannot be constructed from the default environment, the module uses `info,async_nats=warn`. This keeps normal application information visible while reducing noisy NATS internals.

## Optional Log Shipping

`init` accepts an optional `log_endpoint` and `agent_id`. Log shipping is enabled only when both values are present:

```mermaid
flowchart TD
    InitArgs["Initialization arguments"] --> EndpointCheck{"Endpoint present?"}
    EndpointCheck -->|"No"| NoShip["Do not create shipper"]
    EndpointCheck -->|"Yes"| AgentCheck{"Agent ID present?"}
    AgentCheck -->|"No"| NoShip
    AgentCheck -->|"Yes"| Create["Construct LogShipper"]
    Create --> Background["Start shipper background task"]
    Background --> ShippingReady["Log shipping initialized"]
```

The `LogShipper` constructor comes from the logging shipping component. Logging Core supplies the endpoint and agent identity, then records an initialization event. Transport details, batching, retry behavior, and remote delivery are outside this module.

## Failure Handling

| Failure or condition | Behavior |
| --- | --- |
| Log directory health check fails | Return an I/O error and report the failure to stderr. |
| Fallback log file cannot be opened | Return the opening error and stop subscriber setup. |
| JSON layer cannot open the log file | Return the layer creation error. |
| Global subscriber cannot be installed | Return an I/O error describing the subscriber failure. |
| Manual fallback lock or write fails | Ignore the failure and continue. |
| No shipping endpoint or agent ID | Continue with local logging only. |
| Logging called before initialization | `manual_log` can still print, but has no file destination until the fallback handle is initialized; `get_metrics_store` returns `None`. |
| Text writer queue encounters a write condition | The non-blocking writer is configured with `lossy(false)` and remains alive through `LOG_GUARD`. |

The module favors preserving application execution over failing because of a best-effort fallback log write. Initialization errors are different: they are returned because the client cannot safely assume that its primary diagnostic path is available.

## Concurrency and Shared State

Logging Core uses process-wide one-time state:

- `LOG_FILE` is a `OnceLock` containing an `Arc<Mutex<Option<File>>>` for synchronized manual writes.
- `LOG_GUARD` is a `OnceLock<WorkerGuard>` that retains the asynchronous text writer guard.
- `METRICS_STORE` is a `OnceLock<Arc<RwLock<MetricsStore>>>` for shared metric access.
- `JsonLayer` protects its direct file writer with a standard mutex and its metrics store with an async `RwLock`.
- JSON event metrics use `try_write`, so an event does not wait indefinitely for metric access.

These choices allow multiple client tasks and threads to emit records concurrently while keeping file writes serialized. The global subscriber itself is installed only once.

## Operational Guidance

- Initialize Logging Core before starting NATS connections, command listeners, update managers, or other background services.
- Keep the `OPENFRAME_DEV_MODE` setting consistent with the intended deployment permissions.
- Use text mode for human-readable service logs and JSON mode when downstream collection expects structured records.
- Supply both the shipping endpoint and agent identifier when remote log delivery is required.
- Retain access to the metrics store only after initialization has completed.
- Treat the selected `openframe.log` path as the authoritative local destination; rotation is coordinated elsewhere by the logging streaming workflow.
- Do not install another global tracing subscriber in the same process.

## Related Logging Responsibilities

Logging Core assembles, but does not replace, the other logging capabilities represented in the module tree:

- The log parser converts incoming lines and chat-formatted messages into log entries and batches.
- The log source registry tracks readable file sources and commit or rollback offsets.
- The log rotation manager persists offsets and decides when rotation is ready.
- The metrics component stores counters, gauges, and histograms.
- NATS streaming publishes log batches over NATS.
- The shipping component sends batches to a configured remote endpoint.

Those components should remain independently testable. Changes to output initialization should preserve the contracts expected by these neighboring responsibilities, especially the stable `openframe.log` path, append semantics, and event context fields.

## Public API Summary

| API | Signature shape | Notes |
| --- | --- | --- |
| `init` | `init(log_endpoint: Option<String>, agent_id: Option<String>) -> std::io::Result<()>` | Normal initialization with process output enabled in text mode. |
| `init_file_only` | `init_file_only(log_endpoint: Option<String>, agent_id: Option<String>) -> std::io::Result<()>` | Initialization without the normal text stdout layer. |
| `manual_log` | `manual_log(level: &str, message: &str)` | Direct best-effort file and stdout write. |
| `get_log_file_path` | `get_log_file_path(dir_manager: &DirectoryManager) -> PathBuf` | Resolves the local log path. |
| `get_metrics_store` | `get_metrics_store() -> Option<Arc<RwLock<MetricsStore>>>` | Retrieves the shared metrics store when initialized. |
| `JsonLayer` | `JsonLayer` | Structured tracing layer used by JSON mode. |

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library at [`openframe-client/src/logging/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/mod.rs). In this repository, the consuming artifact is pinned to the OpenFrame OSS Library release line `7.0.11`.