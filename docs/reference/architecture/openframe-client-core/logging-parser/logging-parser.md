# Logging Parser

The Logging Parser module converts raw OpenFrame client and chat log lines into structured log entries that can be serialized, batched, and shipped by the surrounding logging pipeline. It is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client and is located in `src/logging/log_parser.rs`.

The module has two responsibilities:

- Parse supported client, tool, and chat log formats into `LogEntry` values.
- Deduplicate tool messages while preserving client messages and the order of first appearance.

Source implementation: [Logging Parser source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_parser.rs).

## Scope and Runtime Role

Logging Parser is a format-and-normalization layer. It does not read files, rotate files, connect to NATS, or send batches over the network. Those responsibilities belong to the surrounding logging source, rotation, streaming, and shipping components in the OpenFrame client library.

At runtime, callers provide individual lines to `parse_log_line` or `parse_chat_format`. Parsed entries can then be collected into a `Vec<LogEntry>`, deduplicated through `LogDeduplicator::deduplicate`, and embedded in a `LogBatchMessage` for downstream delivery.

```mermaid
flowchart LR
    Source["Raw log line"] --> Parser["Logging Parser"]
    Parser --> Entry["LogEntry"]
    Entry --> Collection["Entry collection"]
    Collection --> Dedup["Tool deduplication"]
    Dedup --> Batch["LogBatchMessage"]
    Batch --> Shipping["Logging shipping or streaming"]
```

## Data Model

### LogEntry

`LogEntry` is the normalized representation of one logical log message.

| Field | Type | Meaning |
| --- | --- | --- |
| `level` | `String` | Uppercase severity or source level. |
| `ts` | `String` | Timestamp retained or normalized as an RFC 3339 string. |
| `msg` | `String` | Message text, optionally prefixed with its source. |
| `count` | `Option<u32>` | Number of occurrences represented by the entry. It is omitted during serialization when absent. |

A parsed entry starts with `count = None`. Deduplication assigns a count only when a tool message is repeated.

### LogBatchMessage

`LogBatchMessage` is the serializable envelope used to carry parsed entries beyond the parser.

| Field | Type | Serialization behavior |
| --- | --- | --- |
| `machine_id` | `Option<String>` | Omitted when absent. |
| `hostname` | `String` | Required host identity. |
| `tenant_domain` | `String` | Required tenant identity. |
| `organization_id` | `Option<String>` | Omitted when absent. |
| `logs` | `Vec<LogEntry>` | Parsed and optionally deduplicated log entries. |

The envelope uses camelCase field names during serialization, so `machine_id` and `organization_id` are emitted as `machineId` and `organizationId`.

## Supported Formats

### OpenFrame Tracing Compact Format

`parse_log_line` first attempts the compact tracing format. A line must contain an RFC 3339 timestamp ending at the first `Z`, followed by whitespace, a level, and the message.

Conceptually, the accepted shape is:

```text
2025-01-15T12:34:56.123Z INFO client started
```

The parser validates the timestamp with `chrono`, uppercases the level, and retains the remaining text as the message. The timestamp is not reformatted.

```mermaid
flowchart TD
    Line["Input line"] --> Timestamp["Find first Z"]
    Timestamp --> Validate["Validate prefix as RFC 3339"]
    Validate --> Level["Read level after timestamp"]
    Level --> Message["Read remaining message"]
    Message --> Entry["Create LogEntry"]
```

This format is attempted before the tool-oriented structured format. A line that successfully matches it is returned immediately and is not examined by the later parser.

### Structured Tool Format

If the tracing format does not match, `parse_log_line` removes an optional `stdout:` prefix and leading whitespace. It then accepts lines beginning with `time="` and extracts:

- The value of `time` as the timestamp.
- The whitespace-terminated value following `level=` as the level.
- The text following `msg="` as the message, with trailing double quotes removed.

Structured tool entries are normalized as follows:

- The level is uppercased.
- The message receives the `[tool] ` prefix.
- The initial `stdout:` marker is not included in the result.
- The timestamp is retained as supplied rather than converted.

```text
stdout: time="2025-01-15T12:34:56Z" level=info msg="agent connected"
```

The resulting logical values are equivalent to:

```text
level = INFO
ts = 2025-01-15T12:34:56Z
msg = [tool] agent connected
```

The structured parser is intentionally lightweight. It locates fields by text rather than decoding a complete JSON or logfmt grammar. Missing delimiters or fields cause parsing to return `None`.

### OpenFrame Chat Format

Chat files use the format emitted by the Tauri log plugin:

```text
[2025-01-15][12:34:56][INFO][chat-window] message text
```

`parse_chat_format` is the dedicated parser for these files. It:

1. Parses the date and time as a local `NaiveDateTime`.
2. Extracts the level between the first two bracket pairs.
3. Extracts the target and message from the remaining text.
4. Resolves the local timestamp using the earliest applicable local timezone interpretation.
5. Converts the result to UTC.
6. Emits an RFC 3339 timestamp with microsecond precision and a trailing `Z`.
7. Uppercases the level and prefixes the message with `[chat] ` followed by the target.

For example, the normalized message text is shaped like:

```text
[chat] chat-window: message text
```

Chat parsing is separate from `parse_log_line` because chat lines are user-writable and must not be classified as client or tool lines by the normal client-log parser.

## Parsing Decision Flow

The two public parsing functions have distinct entry points. `parse_log_line` is for client and tool output, while `parse_chat_format` is for chat files.

```mermaid
flowchart TD
    Input["Raw line"] --> ClientParser["parse_log_line"]
    Input --> ChatParser["parse_chat_format"]
    ClientParser --> Tracing{"Tracing format?"}
    Tracing -->|"yes"| TracingEntry["Normalized client entry"]
    Tracing -->|"no"| Prefix["Remove stdout prefix"]
    Prefix --> Structured{"Structured tool format?"}
    Structured -->|"yes"| ToolEntry["Normalized tool entry"]
    Structured -->|"no"| NoClient["None"]
    ChatParser --> ChatShape{"Chat format valid?"}
    ChatShape -->|"yes"| ChatEntry["UTC chat entry"]
    ChatShape -->|"no"| NoChat["None"]
```

A caller should not assume that every line produces an entry. Unsupported lines, malformed timestamps, missing fields, and incomplete delimiters all result in `None`.

## Client and Tool Classification

After parsing, the private `is_client_log` classifier determines whether an entry is treated as a client log or a tool log during deduplication.

An entry is treated as a tool log when its level is exactly `TOOL`. All other entries are treated as client logs if their message starts with `openframe` or `async_nats`. The classifier returns false for `TOOL` entries even if their message happens to use one of those client prefixes.

This distinction matters because only non-client entries are eligible for message-based deduplication. The parser does not infer source from the `[tool]` or `[chat]` prefix alone; classification uses the normalized level and message prefix rules.

## Deduplication

`LogDeduplicator` is implemented for `Vec<LogEntry>` and consumes the vector. It returns a new vector containing:

- Every client log in its original position.
- The first occurrence of each repeated tool message.
- A count on the retained tool entry when the same message appears again.

Deduplication uses an insertion-ordered `IndexMap` keyed by the complete message string. Therefore, equality is exact and case-sensitive. Timestamps and levels do not participate in the tool deduplication key: two tool entries with the same message are grouped even if their timestamps or levels differ.

```mermaid
flowchart TD
    Start["Next LogEntry"] --> Client{"Client log?"}
    Client -->|"yes"| Keep["Append unchanged"]
    Client -->|"no"| Seen{"Message already seen?"}
    Seen -->|"no"| First["Remember index and append"]
    Seen -->|"yes"| Increment["Increment retained count"]
    Keep --> More{"More entries?"}
    First --> More
    Increment --> More
    More -->|"yes"| Start
    More -->|"no"| Result["Return deduplicated vector"]
```

### Count Semantics

The first occurrence of a tool message has `count = None`. On the second occurrence, the retained entry receives `count = Some(2)`. Each later matching entry increments that value. Consequently, a serialized count appears only for messages observed at least twice, and it represents the total number of occurrences represented by the retained entry.

Client logs are never merged, even when their messages are identical. Tool entries with different message strings are also retained separately.

## Component Interaction

The parser is designed to sit between log acquisition and delivery:

```mermaid
sequenceDiagram
    participant Source as Log source
    participant Parser as Logging Parser
    participant Dedup as Deduplicator
    participant Batch as Batch builder
    participant Sink as Log shipping
    Source->>Parser: Provide a raw client or tool line
    Parser-->>Source: Return LogEntry or None
    Source->>Parser: Provide a raw chat line through chat parser
    Parser-->>Source: Return chat LogEntry or None
    Source->>Dedup: Submit collected entries
    Dedup-->>Source: Return ordered entries with tool counts
    Source->>Batch: Build LogBatchMessage
    Batch->>Sink: Deliver serialized batch
```

The parser itself has no external side effects. It performs string parsing, timestamp conversion for chat records, and in-memory aggregation only.

## Failure and Edge-Case Behavior

- An empty or unsupported line returns `None`.
- A tracing line with an invalid RFC 3339 timestamp is rejected by the tracing parser.
- A line with a timestamp but no whitespace-separated level is rejected.
- A structured tool line missing `time`, `level`, or `msg` delimiters is rejected.
- A structured tool message is parsed by trimming trailing double quotes, so callers should provide the expected quoted shape.
- Chat parsing rejects malformed bracket structure, malformed date/time values, missing target separators, and local timestamps that cannot be resolved.
- Chat timestamps are converted from local time to UTC, while tracing and tool timestamps remain in their supplied representation.
- Deduplication preserves the position of the first tool occurrence and does not reorder entries after later duplicates are found.
- The deduplication count is a `u32`; extremely large repetition counts are therefore bounded by that type's arithmetic behavior.

## Serialization Boundary

Both `LogEntry` and `LogBatchMessage` derive `serde::Serialize`. The parser does not serialize values itself; it prepares the structures used by the next logging layer.

Serialization details are important to consumers:

- `LogEntry.count` is omitted when it is `None`.
- `LogBatchMessage.machine_id` and `organization_id` are omitted when absent.
- Batch envelope field names use camelCase.
- The normalized source prefixes `[tool] ` and `[chat] ` remain part of the message string.

## Maintenance Notes

When extending the parser, preserve the current ordering of format checks unless there is a deliberate compatibility change. The tracing parser has priority over the structured tool parser, and changing that order can alter how ambiguous lines are represented.

New formats should define their timestamp policy explicitly: retain the source representation when interoperability requires it, or normalize to UTC when the source is local time. Changes to classification or deduplication should also consider downstream assumptions about `count`, message prefixes, and first-occurrence ordering.

The module includes a colocated test module at `log_parser_tests.rs` in the source library. Parser changes should cover valid and invalid inputs, timezone conversion, source prefixes, classification boundaries, and repeated tool messages.
