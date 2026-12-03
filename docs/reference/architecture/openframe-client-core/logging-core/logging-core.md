# Logging Core

## Overview

The Logging Core module is the initialization and orchestration layer for the OpenFrame client logging subsystem. It configures the global `tracing` subscriber, selects a platform-appropriate log location, writes logs to a durable file, optionally emits logs to standard output and standard error, records log metrics, and provides a direct-write fallback when the tracing pipeline is unavailable.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs inside the OpenFrame client. The source file documented here is [logging/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/mod.rs).

Logging Core is intended to be initialized early in the client lifecycle. Initialization is process-wide and idempotent: subsequent calls do not rebuild the subscriber or reopen the logging pipeline.

## Responsibilities

Logging Core coordinates the following concerns:

- Selects the system or development log directory through `DirectoryManager`.
- Verifies that the selected logging directories are usable before configuring tracing.
- Resolves the active log file as `openframe.log`.
- Installs either compact text logging or structured JSON logging.
- Preserves a direct file handle for emergency or manual logging.
- Keeps the asynchronous non-blocking file writer alive for text logging.
- Adds the metrics layer to the global subscriber.
- Exposes the shared metrics store to other client components.
- Starts log shipping when both a shipping endpoint and agent identifier are available.
- Provides a consistent initialization message for operational diagnostics.

The module also declares the adjacent logging capabilities for parsing, source tracking, rotation, metrics, NATS streaming, and shipping. Those capabilities are separate implementation areas; Logging Core wires them into the client lifecycle rather than duplicating their processing logic.

## Architecture Overview

```mermaid
flowchart TD
    Startup["OpenFrame Client Startup"] --> Init["init or init_file_only"]
    Init --> Once["Process-wide Once Guard"]
    Once --> Directories["DirectoryManager"]
    Directories --> Health["Directory Health Check"]
    Health --> Path["openframe.log Path"]
    Path --> Format{{"JSON Format?"}}
    Format -->|"Yes"| Json["JsonLayer"]
    Format -->|"No"| Text["Compact Text Layers"]
    Json --> Subscriber["Global Tracing Subscriber"]
    Text --> Subscriber
    Subscriber --> Metrics["MetricsLayer and MetricsStore"]
    Subscriber --> File["Log File"]
    Subscriber --> Console["Stdout or Stderr"]
    Init --> Shipping{{"Endpoint and Agent ID?"}}
    Shipping -->|"Yes"| Shipper["Background LogShipper"]
    Shipping -->|"No"| Ready["Logging Ready"]
    Shipper --> Ready
    File --> Consumers["Client Services and Diagnostics"]
```

## Initialization API

### `init`

`init(log_endpoint, agent_id)` configures the full logging pipeline. In text mode it writes compact, non-ANSI records to the log file and also exposes a console layer. In JSON mode it installs `JsonLayer`, which writes structured records to the file and mirrors them to standard output or standard error.

The optional `log_endpoint` and `agent_id` values enable background log shipping only when both values are present. Supplying one without the other does not start a shipper.

### `init_file_only`

`init_file_only(log_endpoint, agent_id)` uses the same initialization path with file-only behavior enabled. In text mode, the stdout layer is omitted, while the file layer and metrics layer remain active. The function still accepts shipping parameters, so file-only console output does not imply file-only transport behavior.

### Initialization Sequence

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Core as Logging Core
    participant Dirs as Directory Manager
    participant Trace as Tracing Subscriber
    participant Ship as Log Shipper

    Client->>Core: init(endpoint, agent_id)
    Core->>Core: Apply process-wide once guard
    Core->>Dirs: Select system or development directories
    Dirs-->>Core: Directory manager
    Core->>Dirs: Perform health check
    Dirs-->>Core: Success or error
    Core->>Core: Resolve openframe.log
    Core->>Trace: Install text or JSON layers
    Trace-->>Core: Subscriber installed
    Core->>Trace: Emit initialization record
    opt Endpoint and agent ID are present
        Core->>Ship: Construct LogShipper
        Ship-->>Core: Background shipping active
    end
    Core-->>Client: Return initialization result
```

If directory validation, file creation, JSON layer construction, or global subscriber installation fails, the function returns an I/O error and writes an explanatory diagnostic to standard error. Because initialization is protected by `Once`, a failed first attempt is not retried by later calls in the same process.

## Log Location Resolution

`get_log_file_path` derives the file path from a `DirectoryManager`:

- In development mode, detected by the presence of `OPENFRAME_DEV_MODE`, the file is placed in the user log directory.
- Otherwise, the file is placed in the system log directory.
- The filename is always `openframe.log`.

This choice avoids permission problems during local development while preserving system-level placement for installed client processes. The directory manager health check runs before the file is opened.

```mermaid
flowchart LR
    Env["OPENFRAME_DEV_MODE"] --> Decision{{"Environment Variable Present?"}}
    Decision -->|"Yes"| User["User Logs Directory"]
    Decision -->|"No"| System["System Logs Directory"]
    User --> File["openframe.log"]
    System --> File
```

## Output Modes

### Compact Text Mode

Text is the default when `OPENFRAME_LOG_FORMAT` is absent or has a value other than `json`. Logging Core installs:

- An environment-controlled filter, defaulting to `info,async_nats=warn`.
- A compact file layer with target and level fields and ANSI color disabled.
- A compact stdout layer unless file-only mode is selected.
- A non-blocking file writer named `of-log-writer`.
- The `WorkerGuard` needed to keep the non-blocking writer alive.

The file writer is configured as non-lossy. The writer guard is stored in process-global state so it remains alive for the lifetime of the logging system.

### Structured JSON Mode

JSON mode is selected with `OPENFRAME_LOG_FORMAT=json`, case-insensitively. Logging Core creates a `JsonLayer` around the resolved log file and combines it with the environment filter and metrics layer.

Each JSON record contains the following top-level fields when available:

| Field | Meaning |
| --- | --- |
| `timestamp` | UTC timestamp with microsecond precision. |
| `level` | Tracing level, such as `INFO` or `ERROR`. |
| `target` | Event target from tracing metadata. |
| `module_path` | Rust module path, when supplied by the event. |
| `file` | Source filename, when supplied by the event. |
| `line` | Source line number, when supplied by the event. |
| `thread` | Debug representation of the current thread identifier. |
| `message` | The event message. |
| `error` | Optional error field. |
| Additional fields | Event fields and enclosing span context, flattened into `context`. |

JSON events are written to the log file and mirrored to the console. Informational and lower-severity events use stdout; warnings and errors use stderr. This split supports service managers that capture the two streams separately.

## Structured Context Handling

`JsonLayer` implements the `tracing_subscriber::Layer` interface. When a span is created, its fields are recorded and retained in the span extensions. When an event is emitted, fields from enclosing spans are merged from the root span to the leaf span, followed by the event's own fields.

Event fields take precedence over fields with the same name inherited from spans. This allows a local event value to override broader context while preserving useful identifiers such as a tool identifier across all events in a span.

The visitor treats `message` and `error` specially:

- `message` is promoted to the record's dedicated `message` property.
- `error` is promoted to the optional `error` property when recorded as a string.
- Other string fields become structured context fields.
- Debug-formatted fields are serialized using their debug representation.

Serialization or file-lock failures are intentionally ignored at the individual write site so a logging error does not panic the client. Initialization failures, in contrast, are returned to the caller.

## Metrics Integration

Initialization creates a metrics layer and a shared `MetricsStore`, then stores the shared handle in process-global state. `get_metrics_store` returns a cloned handle when initialization has successfully created the store, or `None` before that point.

In JSON mode, `JsonLayer` also records a `log_count` counter for each event, labeled by the event's log level. The metrics layer is attached in both text and JSON modes, so metrics collection is not limited to structured output.

```mermaid
flowchart TD
    Event["Tracing Event"] --> Filter["Environment Filter"]
    Filter --> Output["Text or JSON Output Layer"]
    Filter --> MetricLayer["Metrics Layer"]
    MetricLayer --> Store["Shared MetricsStore"]
    Store --> Accessor["get_metrics_store"]
```

## Manual Logging Fallback

`manual_log(level, message)` is a direct-write fallback for situations where normal tracing output cannot be relied upon. It:

1. Creates a UTC RFC 3339 timestamp with microsecond precision.
2. Formats a single-line record with the supplied level and a `manual` target.
3. Writes to the globally retained file handle when one is available.
4. Flushes the file after the write.
5. Prints the same line to stdout for service-manager capture.

The fallback does not depend on the tracing subscriber. It is therefore useful during startup, error handling, or subscriber setup diagnostics. The normal initialization path emits an explicit initialization record through tracing and, in non-file-only mode, emits a manual initialization record as well.

## Log Shipping Integration

When both optional initialization arguments are present, Logging Core constructs `shipping::LogShipper` with the endpoint and agent identifier. The shipper owns its background activity; Logging Core does not synchronously send individual records.

This design keeps initialization focused on wiring and allows the shipping implementation to manage batching, transport, retries, and its relationship with log sources. Log rotation is likewise not performed directly by `init_inner`; the implementation explicitly delegates rotation timing to the log streaming run manager so records can be streamed before a file is rotated.

```mermaid
flowchart LR
    LogFile["openframe.log"] --> Sources["Log Sources"]
    Sources --> Parser["Log Parser"]
    Parser --> Batch["Log Batch"]
    Batch --> Shipper["LogShipper"]
    Shipper --> Endpoint["Configured Log Endpoint"]
    Rotation["Log Rotation Manager"] -.-> Sources
```

The parser, source, rotation, streaming, and shipping areas are sibling parts of the logging subsystem. Logging Core provides their initialization boundary and shared file-path and metrics access; it does not define their detailed batch or transport protocols.

## Operational Behavior

### Environment Variables

| Variable | Effect |
| --- | --- |
| `OPENFRAME_DEV_MODE` | Uses the user log directory and reports development-mode selection to standard error. |
| `OPENFRAME_LOG_FORMAT` | Selects JSON output when set to `json`; all other values use compact text output. |
| Tracing filter environment | Controls the `EnvFilter`; if unavailable or invalid, the default is `info,async_nats=warn`. |

### Process Lifetime

The global `OnceLock` values and `Once` guard make the logging system process-scoped:

- The manual file handle is initialized once.
- The non-blocking writer guard is retained once.
- The metrics store is published once.
- The global tracing subscriber is installed once.
- Repeated initialization calls return without rebuilding the pipeline.

Applications should therefore initialize Logging Core before other components begin emitting important diagnostics.

### Failure Boundaries

Logging Core fails initialization when it cannot validate logging directories, open the log file, create the JSON layer, or install the global tracing subscriber. It does not treat individual event serialization or write failures as fatal. This distinction protects startup correctness without allowing an isolated logging write failure to terminate normal client work.

## Component Reference

| Component | Role |
| --- | --- |
| `init` | Initializes the full logging pipeline with console output enabled in text mode. |
| `init_file_only` | Initializes the pipeline while suppressing the text-mode stdout layer. |
| `JsonLayer` | Converts tracing spans and events into structured JSON records. |
| `get_log_file_path` | Resolves the platform- and mode-specific `openframe.log` path. |
| `get_metrics_store` | Returns the process-wide metrics store handle, when initialized. |
| `manual_log` | Writes a simple fallback record directly to the log file and stdout. |
| `init_inner` | Performs the shared, once-only initialization workflow. |

## Design Considerations

- **Cross-platform placement:** directory selection is delegated to `DirectoryManager`, keeping operating-system paths out of the logging orchestration code.
- **Safe startup:** directory health is checked before the subscriber is installed.
- **Low contention:** text file output uses a non-blocking writer, while JSON output serializes writes through a mutex-protected file handle.
- **Context preservation:** JSON events inherit span fields, making asynchronous client activity diagnosable.
- **Service compatibility:** console mirroring and the stdout/stderr severity split support LaunchDaemon and similar service-manager capture.
- **Degraded operation:** manual logging provides a path for diagnostics even when tracing is unavailable.
- **Single ownership:** initialization owns subscriber setup, while parsing, rotation, streaming, and shipping remain separate logging concerns.

## Source And Version Context

This implementation is consumed from the OpenFrame OSS Library as the `openframe_agent_lib` Cargo artifact. The repository ecosystem records that dependency at version `v0.0.5`. The source link above points to the exact upstream revision represented by the provided component code.
