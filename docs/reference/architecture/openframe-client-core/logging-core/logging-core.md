# Logging Core

## Overview

The Logging Core module initializes and coordinates the OpenFrame client logging subsystem. It provides the process-wide tracing subscriber, selects the log destination and format, exposes the active metrics store, and supplies a direct file-writing fallback for situations where tracing cannot be used.

The module is implemented in the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [logging/mod.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/mod.rs).

Logging Core is an infrastructure boundary rather than a domain service. Client services emit tracing events, while this module determines how those events are filtered, formatted, persisted, echoed to process output, counted, and optionally shipped.

## Responsibilities

- Initialize logging once during application startup.
- Select system or development log directories through `DirectoryManager`.
- Perform a directory health check before opening the log file.
- Use `openframe.log` as the log file name.
- Support compact text logging by default and structured JSON logging when requested.
- Keep file logging alive with a non-blocking writer guard in text mode.
- Capture span fields and attach them to JSON events as structured context.
- Count emitted events by log level through `MetricsLayer` and `MetricsStore`.
- Write a direct, single-line fallback entry through `manual_log`.
- Expose the initialized metrics store to other client components.
- Optionally construct the log shipping component when both an endpoint and agent identifier are available.
- Leave log rotation coordination to `LogStreamingRunManager`, so streaming can complete before rotation.

## Position In the Client

The client logging subsystem is divided into focused responsibilities. Logging Core is the initialization and composition point; parsing, source tracking, rotation, metrics, streaming, and shipping are separate concerns assembled around it.

```mermaid
flowchart LR
    ClientServices["OpenFrame Client Services"] --> Tracing["Tracing Events"]
    Tracing --> LoggingCore["Logging Core"]
    LoggingCore --> TextOutput["Compact Text Output"]
    LoggingCore --> JsonOutput["Structured JSON Output"]
    LoggingCore --> Metrics["Metrics Store"]
    LoggingCore --> ManualFallback["Manual File Fallback"]
    LoggingCore --> Shipping["Optional Log Shipping"]
    LogSources["Logging Sources"] --> Parser["Log Parser"]
    Parser --> Rotation["Log Rotation"]
    Rotation --> Shipping
    Metrics --> Observability["Client Observability"]
```

The neighboring logging components named in the module tree provide the surrounding pipeline:

- **Logging Parser** represents log lines and batches and parses chat or regular log formats.
- **Logging Source** tracks files, read offsets, registration, commits, and rollbacks.
- **Logging Rotation** persists offsets and rotates files when the streaming workflow permits it.
- **Logging Metrics** owns metric values and recording operations used by `JsonLayer` and the initialization path.
- **Logging NATS Streaming** manages NATS connections and publishing for streamed log data.
- **Logging Shipping** packages and sends log batches to a configured endpoint.

This page documents only the Logging Core implementation. The sibling responsibilities above are described here to show the integration boundary without duplicating their implementation details.

## Architecture

```mermaid
flowchart TD
    InitCall["init or init_file_only"] --> OnceGate["Process-wide Once Gate"]
    OnceGate --> DirectoryMode{{"Development mode?"}}
    DirectoryMode -->|"yes"| UserDirs["Development User Log Directory"]
    DirectoryMode -->|"no"| SystemDirs["System Log Directory"]
    UserDirs --> HealthCheck["Directory Health Check"]
    SystemDirs --> HealthCheck
    HealthCheck --> LogPath["openframe.log"]
    LogPath --> FileHandle["Fallback File Handle"]
    LogPath --> MetricsLayer["Metrics Layer"]
    MetricsLayer --> FormatChoice{{"OPENFRAME_LOG_FORMAT is JSON?"}}
    FormatChoice -->|"yes"| JsonLayer["JsonLayer"]
    FormatChoice -->|"no"| TextLayers["Text and File Layers"]
    JsonLayer --> Subscriber["Global Tracing Subscriber"]
    TextLayers --> Subscriber
    MetricsLayer --> Subscriber
    Subscriber --> StartupEvent["Initialization Event"]
    StartupEvent --> OptionalShipping["Optional Log Shipper"]
```

### Initialization Lifecycle

`init` and `init_file_only` both delegate to the internal initialization path. The `file_only` flag changes output behavior in text mode: `init` configures compact output for stdout and the log file, while `init_file_only` omits the stdout layer and retains file logging.

Initialization proceeds as follows:

1. The `Once` gate prevents repeated installation of the global subscriber.
2. `OPENFRAME_DEV_MODE` selects `DirectoryManager::for_development()` or `DirectoryManager::new()`.
3. `perform_health_check` validates the selected directory environment.
4. `get_log_file_path` chooses the user log directory in development mode or the system log directory otherwise, and appends `openframe.log`.
5. The file is opened in create-and-append mode and registered for `manual_log`.
6. A `MetricsLayer` and shared `MetricsStore` are created and stored globally.
7. `EnvFilter` is loaded from the process environment, with `info,async_nats=warn` as the fallback filter.
8. The output format is selected from `OPENFRAME_LOG_FORMAT`.
9. A global tracing subscriber is installed.
10. An explicit initialization event is emitted. Standard mode also emits a manual fallback-style initialization line.
11. If a log endpoint and agent identifier are both present, a `LogShipper` is constructed and a shipping status event is emitted.

The global subscriber is installed only once. Calls made after successful initialization do not create additional subscribers or duplicate layers.

## Output Modes

### Text Mode

Text mode is the default when `OPENFRAME_LOG_FORMAT` is absent or is not equal to `json`, ignoring case. It uses compact, single-line tracing output with targets and levels enabled and ANSI escape sequences disabled.

- Standard initialization writes to stdout and the log file.
- File-only initialization writes only to the log file.
- The file writer is non-blocking and uses a worker thread named `of-log-writer`.
- The `WorkerGuard` is retained in process-global storage so the background writer remains alive.
- The writer is configured with `lossy(false)`, favoring delivery over silently dropping output.

The text path opens the file separately for the non-blocking tracing writer after the fallback handle has been established. Both handles append to the same path for their respective purposes.

### JSON Mode

JSON mode is selected by setting `OPENFRAME_LOG_FORMAT` to `json`, ignoring case. `JsonLayer` appends one serialized `LogEntry` per event to the configured file and also writes the serialized event to process output.

- INFO and lower-severity events are written to stdout.
- Warnings and errors are written to stderr.
- JSON events include timestamp, level, target, optional module path, optional source file and line, thread identifier, message, optional error text, and flattened contextual fields.
- Fields recorded by enclosing spans are merged from root to leaf, then event fields are applied so event-local values take precedence.
- A log-level counter is recorded for each event when the metrics lock can be acquired without waiting.

## Event Processing

```mermaid
sequenceDiagram
    participant Service as Client Service
    participant Trace as Tracing Subscriber
    participant Layer as JsonLayer or Text Layer
    participant File as Log File
    participant Output as Stdout or Stderr
    participant Store as Metrics Store

    Service->>Trace: Emit event with fields
    Trace->>Layer: Apply filter and layer
    Layer->>Store: Record log_count by level
    Layer->>File: Append formatted event
    Layer->>Output: Echo formatted event
    Layer-->>Service: Continue execution
```

### Structured Context

`JsonLayer` stores span attributes in a private `SpanFields` extension when a new span is created. When an event occurs, the layer walks the event scope from the root span to the leaf span and merges those fields into the event context. This allows operational identifiers such as a tool identifier to appear on every event emitted within a span without requiring every call site to repeat them.

The event visitor treats the `message` and `error` fields specially:

- `message` becomes the dedicated `message` property and is not duplicated in the context object.
- `error` becomes the optional `error` property when recorded as a string.
- Other string fields are stored as JSON string values.
- Debug-formatted fields are captured using their debug representation.

If JSON serialization or file locking fails for an individual event, the event path does not propagate that write error back to the caller. Initialization errors, by contrast, are returned as `std::io::Result<()>`.

## Public API

| Component | Purpose |
| --- | --- |
| `init(log_endpoint, agent_id)` | Initialize normal logging with stdout and file output in text mode. |
| `init_file_only(log_endpoint, agent_id)` | Initialize logging without the stdout layer in text mode. |
| `manual_log(level, message)` | Append a simple timestamped fallback line to the global file and print it to stdout. |
| `get_metrics_store()` | Return the process-wide shared metrics store when initialization has created it. |
| `get_log_file_path(dir_manager)` | Resolve the active `openframe.log` path from the directory manager and development-mode state. |
| `JsonLayer` | Tracing layer that serializes events, preserves span context, writes JSON, and records log counters. |

Both initialization functions accept an optional shipping endpoint and optional agent identifier. Shipping is activated only when both values are present. The module does not expose a separate shutdown operation; the process owns the subscriber, file handles, and worker guard for its lifetime.

## Configuration

| Setting | Behavior |
| --- | --- |
| `OPENFRAME_DEV_MODE` | Selects the user log directory and development directory manager when present. Any value present in the environment enables this mode. |
| `OPENFRAME_LOG_FORMAT` | Selects structured JSON only when its value is `json`, case-insensitive. All other values use compact text output. |
| Standard tracing filter environment | Passed to `EnvFilter::try_from_default_env`; if unavailable, the module uses `info,async_nats=warn`. |
| `log_endpoint` argument | Enables construction of the log shipper when an agent identifier is also supplied. |
| `agent_id` argument | Supplies the identity required alongside `log_endpoint` for log shipping initialization. |

The exact platform-specific directory locations are delegated to `DirectoryManager`. Logging Core intentionally does not duplicate those platform rules.

## Error Handling And Fallbacks

Initialization validates failures that prevent reliable logging setup:

- Directory health-check failures are returned and reported to stderr.
- Failure to open the fallback log file is returned and reported to stderr.
- Failure to create a JSON layer is returned and reported to stderr.
- Failure to install the global subscriber is converted into an `std::io::Error` and returned.

After initialization, `manual_log` provides a minimal fallback path. It obtains the process-global optional file, writes a UTC RFC 3339 timestamp with microseconds, level, the fixed `manual` target, and the message, flushes the file, and prints the same line to stdout. File locking and write failures are intentionally ignored so fallback logging cannot crash the caller.

The normal JSON event path does not invoke `manual_log` for every event. This avoids duplicate entries, while retaining manual logging for explicit fallback and startup messages.

## Metrics Integration

Initialization creates a `MetricsLayer` and its shared `MetricsStore`, then stores the handle in a process-global `OnceLock`. `get_metrics_store` returns a cloned `Arc` when the store is available, allowing other client components to inspect or extend metrics without creating a second store.

`JsonLayer` records a `log_count` counter for every processed event with a `level` label. It uses a non-blocking `try_write` operation, so a temporarily unavailable metrics lock does not block event logging. The same metrics layer is attached to both JSON and text subscriber configurations.

## Logging And Shipping Flow

```mermaid
flowchart LR
    Event["Tracing Event"] --> Filter["EnvFilter"]
    Filter --> Subscriber["Global Subscriber"]
    Subscriber --> TextLayer["Compact Text Layer"]
    Subscriber --> StructuredLayer["JsonLayer"]
    Subscriber --> MetricLayer["Metrics Layer"]
    TextLayer --> LogFile["openframe.log"]
    StructuredLayer --> LogFile
    MetricLayer --> MetricStore["MetricsStore"]
    LogFile --> Source["Registered Log Source"]
    Source --> Parser["Log Parser"]
    Parser --> Stream["NATS Streaming or Shipping"]
```

The core module initializes shipping but does not itself parse or rotate log files. Log streaming and rotation are coordinated by the surrounding logging components, as indicated by the implementation comment that rotation occurs through `LogStreamingRunManager` after logs have been streamed.

## Operational Considerations

- Call initialization early, before client services begin emitting important events.
- Retain the process lifetime after initialization so the non-blocking writer guard can flush queued file output.
- Use `init_file_only` for service contexts where stdout should remain quiet while preserving file diagnostics.
- Use JSON mode when downstream tooling needs stable fields such as `target`, `thread`, `error`, or span context.
- Treat the metrics store as unavailable until initialization has completed successfully.
- Provide both shipping arguments when remote log delivery is required; supplying only one does not activate shipping.
- Keep directory permissions and health checks delegated to `DirectoryManager`, especially when switching between development and system execution contexts.

## Source And Ownership

Logging Core is supplied at runtime by the OpenFrame OSS Library's `openframe_agent_lib` artifact. In this repository's ecosystem, that Cargo artifact is consumed at version `v0.0.5`. The implementation source and its surrounding logging module declarations are maintained in the OpenFrame OSS Library repository:

[OpenFrame OSS Library Logging Core Source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/mod.rs)
