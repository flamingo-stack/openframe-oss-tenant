# Logging Log Parser

The Logging Log Parser module converts heterogeneous OpenFrame client log lines into structured, serializable log entries. It recognizes the client tracing format, tool-process output, and OpenFrame chat logs, then provides ordered deduplication for repeated tool messages before they are included in a log batch.

The module is implemented in the OpenFrame OSS Library and runs as part of this repository's OpenFrame client. Its source is [`log_parser.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_parser.rs).

## Purpose And Scope

Logging Log Parser has four responsibilities:

1. Parse supported line formats into `LogEntry` values.
2. Normalize levels to uppercase and attach source context to tool and chat messages.
3. Preserve client log events while coalescing repeated tool messages.
4. Represent the resulting entries as a `LogBatchMessage` suitable for serialization and shipment.

It is deliberately a parsing and shaping module. File reading, offset management, log rotation, metrics, NATS connectivity, and batch transmission are handled by neighboring logging components in the OpenFrame client rather than by this module.

## Module Context

The client logging pipeline separates source access, parsing, normalization, and delivery. Logging Log Parser sits between raw lines and the components that assemble or ship structured batches.

```mermaid
flowchart LR
    Source["Log Source"] --> Parser["Logging Log Parser"]
    Parser --> Entries["Structured Log Entries"]
    Entries --> Dedup["Ordered Deduplication"]
    Dedup --> Batch["Log Batch Message"]
    Batch --> Shipping["Log Shipping"]
    Rotation["Log Rotation"] --> Source
    Metrics["Logging Metrics"] -.-> Parser
    Streaming["NATS Log Streaming"] --> Batch
```

The source, rotation, metrics, streaming, and shipping names above describe the surrounding client logging responsibilities represented in the module tree. The supplied implementation directly defines only the parser, entry, batch, and deduplication behavior.

## Core Types

### Log Entry

`LogEntry` is the normalized representation of one logical log message.

| Field | Type | Meaning |
| --- | --- | --- |
| `level` | `String` | Uppercase severity or source level. |
| `ts` | `String` | Timestamp retained or normalized as an ISO-style string. |
| `msg` | `String` | Message text, optionally prefixed with `[tool]` or `[chat]`. |
| `count` | `Option<u32>` | Repetition count for a deduplicated tool message. It is omitted during serialization when absent. |

Every parser-created entry starts with no count. A count is added only when ordered deduplication encounters a repeated non-client message.

### Log Batch Message

`LogBatchMessage` is the transport-oriented envelope for parsed entries.

| Field | Type | Serialization behavior |
| --- | --- | --- |
| `machine_id` | `Option<String>` | Optional and omitted when absent. |
| `hostname` | `String` | Required host identity. |
| `tenant_domain` | `String` | Required tenant routing context. |
| `organization_id` | `Option<String>` | Optional organization identity, omitted when absent. |
| `logs` | `Vec<LogEntry>` | Ordered normalized entries. |

The structure uses camel-case field names when serialized. For example, `machine_id` is emitted as `machineId` and `tenant_domain` as `tenantDomain`.

## Parsing Pipeline

`parse_log_line` is the general-purpose parser for client and tool output. It applies parsers in a fixed order:

1. Try the compact OpenFrame tracing format.
2. Remove an optional `stdout:` prefix and leading whitespace.
3. Try the structured tool format beginning with `time="`.
4. Return no entry when neither format matches.

```mermaid
flowchart TD
    Start["Raw Log Line"] --> Trace{"Valid Tracing Format?"}
    Trace -->|"Yes"| TraceEntry["Create Client Entry"]
    Trace -->|"No"| Stdout["Remove Optional stdout Prefix"]
    Stdout --> Tool{"Structured Tool Format?"}
    Tool -->|"Yes"| ToolEntry["Create Tool Entry"]
    Tool -->|"No"| Ignore["Return None"]
    TraceEntry --> Result["Return Log Entry"]
    ToolEntry --> Result
```

### Compact OpenFrame Tracing Format

The private tracing parser recognizes lines with this shape:

```text
2025-01-02T03:04:05.123Z INFO client message
```

The implementation:

- Finds the first `Z` and treats the prefix through that character as the timestamp.
- Validates the timestamp with RFC 3339 parsing.
- Reads the next whitespace-delimited token as the level.
- Treats the remaining trimmed text as the message.
- Uppercases the level without changing the message.

Because timestamp validation is performed before the entry is created, a line that merely resembles the format is rejected when its timestamp is invalid.

### Structured Tool Format

Tool output is recognized after an optional `stdout:` prefix has been removed. The expected opening is `time="`, followed by a `level=` field and a `msg="` field.

For a matching line, the parser:

- Retains the value from the `time` field as the entry timestamp.
- Uppercases the extracted level.
- Prefixes the message with `[tool] `.
- Leaves the repetition count unset.

The parser uses targeted field searches rather than a general JSON decoder. Consequently, malformed or incomplete fields cause parsing to return no entry, and the supported syntax is the syntax implemented by the field searches.

### Chat Format

`parse_chat_format` handles OpenFrame chat files written by the Tauri logging integration. It is intentionally separate from `parse_log_line` because chat lines have different ownership and timestamp semantics.

The expected shape is:

```text
[2025-01-02][03:04:05][INFO][chat-window] Message text
```

The parser:

1. Reads the local date and time from the first two bracketed sections.
2. Reads the level and target from the following bracketed sections.
3. Converts the local time to UTC.
4. Formats the timestamp with RFC 3339 and microsecond precision.
5. Uppercases the level.
6. Prefixes the message as `[chat] target: message`.

The implementation uses the earliest valid local-time interpretation. If the date, time, delimiters, or local-time conversion cannot be resolved, it returns no entry.

```mermaid
sequenceDiagram
    participant File as Chat Log File
    participant Parser as Logging Log Parser
    participant Clock as Local Time Zone
    participant Entry as Log Entry
    File->>Parser: Chat-formatted line
    Parser->>Parser: Parse date, time, level, target, and message
    Parser->>Clock: Resolve local timestamp
    Clock-->>Parser: Earliest valid local time
    Parser->>Parser: Convert time to UTC and format RFC 3339
    Parser-->>Entry: Return normalized chat entry
```

## Client Log Classification

The internal `is_client_log` predicate determines how deduplication treats an entry:

- Entries whose level is `TOOL` are always treated as tool messages.
- Other entries are treated as client logs when their message starts with `openframe` or `async_nats`.
- All remaining entries are treated as tool messages for deduplication purposes.

This classification is based on message prefixes, not on the parser that produced the entry. A tracing-format entry can therefore be classified as a tool message if its level and message satisfy the tool-side rules.

## Ordered Deduplication

`LogDeduplicator` is a trait implemented for `Vec<LogEntry>`. Its `deduplicate` method returns a new vector while preserving first-seen order.

The algorithm maintains an insertion-ordered map from tool message text to the index of its first output entry:

1. Client entries are appended unchanged.
2. The first occurrence of a tool message is appended and indexed.
3. A later tool entry with the same message increments the first entry's count.
4. Repeated client entries are not coalesced.
5. Entries with different message text remain separate, even when their levels or timestamps match.

```mermaid
flowchart TD
    Next["Read Next Entry"] --> Client{"Client Log?"}
    Client -->|"Yes"| AppendClient["Append Unchanged"]
    Client -->|"No"| Seen{"Tool Message Seen?"}
    Seen -->|"No"| AppendTool["Append and Index Message"]
    Seen -->|"Yes"| Increment["Increment First Entry Count"]
    AppendClient --> More{"More Entries?"}
    AppendTool --> More
    Increment --> More
    More -->|"Yes"| Next
    More -->|"No"| Done["Return Ordered Entries"]
```

For example, three repeated tool messages become one entry with `count` equal to `3`, while three repeated client messages remain three entries. The count represents occurrences in the input sequence, including the first occurrence through the initial count of one used by the implementation.

## End-To-End Data Flow

The following flow shows the intended relationship between parsing and batch construction. The parser itself does not read files or publish messages; those responsibilities belong to the surrounding logging pipeline.

```mermaid
flowchart LR
    Raw["Raw Lines"] --> Select["Select Parser"]
    Select --> Client["Tracing Entry"]
    Select --> Tool["Tool Entry"]
    Chat["Chat File Lines"] --> ChatParser["Chat Parser"]
    ChatParser --> ChatEntry["Chat Entry"]
    Client --> Normalize["Normalized Entries"]
    Tool --> Normalize
    ChatEntry --> Normalize
    Normalize --> Collapse["Deduplicate Tool Messages"]
    Collapse --> Envelope["Log Batch Message"]
    Envelope --> Serialize["Serialize"]
    Serialize --> Deliver["Deliver Through Logging Pipeline"]
```

## Boundary Conditions And Failure Behavior

The module favors omission over error propagation for unsupported input. Both parser entry points return `Option<LogEntry>`:

- `Some` indicates that the complete supported structure was recognized.
- `None` indicates that the line is not in the expected format or contains an invalid required field.

Important boundaries include:

- An invalid RFC 3339 prefix prevents tracing-format parsing.
- A tracing line must contain a timestamp ending at a `Z`, a level token, and message text after the level delimiter.
- Tool parsing requires the expected `time`, `level`, and `msg` markers.
- Chat parsing requires all bracket delimiters and a resolvable local timestamp.
- Deduplication compares the complete message string, including `[tool]` or `[chat]` prefixes when present.
- Client entries are never merged by the deduplicator.

The supplied code does not expose a parser error type, recovery callback, or diagnostic reason for rejected lines. Callers that need observability for dropped lines must provide that behavior around the parser.

## Serialization Contract

Both `LogEntry` and `LogBatchMessage` derive serialization support. The contract has these notable properties:

- `LogEntry.count` is omitted when it is not set.
- Optional batch identity fields are omitted when they are not set.
- Batch field names use camel case.
- Log order is preserved in the `logs` array.
- Timestamp values remain strings, allowing source-specific precision and formatting to be retained.

A representative serialized shape is:

```json
{
  "machineId": "machine-42",
  "hostname": "host-01",
  "tenantDomain": "tenant.example",
  "organizationId": "org-7",
  "logs": [
    {
      "level": "INFO",
      "ts": "2025-01-02T03:04:05.123Z",
      "msg": "openframe client started"
    },
    {
      "level": "WARN",
      "ts": "2025-01-02T03:04:06Z",
      "msg": "[tool] retrying connection",
      "count": 3
    }
  ]
}
```

## Integration Responsibilities

Logging Log Parser should be understood alongside the other logging modules in the OpenFrame client:

- The logging log source layer supplies lines and manages source registration, reads, commits, and rollbacks.
- The logging log rotation layer tracks offsets and controls rotation readiness.
- The logging core layer initializes logging and exposes the log-file and metrics-store context.
- The logging metrics layer records counters, gauges, and histograms for operational telemetry.
- The logging NATS streaming layer manages streaming connections and publishes log data.
- The logging shipping layer assembles and sends log batches.

These relationships are derived from the provided module tree. The supplied parser source does not call those components directly, so their exact orchestration and retry behavior should be documented from their own source modules.

## Maintenance Guidance

When extending Logging Log Parser:

1. Add a dedicated parser for a new line format instead of weakening an existing format's assumptions.
2. Define whether the new entry is a client or tool message before relying on deduplication behavior.
3. Preserve timestamp semantics, especially the distinction between local chat timestamps and already-normalized client timestamps.
4. Keep source prefixes stable because deduplication compares the resulting message strings.
5. Add tests for valid input, malformed delimiters, invalid timestamps, optional prefixes, repeated tool messages, and repeated client messages.
6. Verify serialized field names and omission behavior when changing public structures.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library at [`clients/openframe-client/src/logging/log_parser.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_parser.rs). The library artifact used by the client is `openframe_agent_lib`.
