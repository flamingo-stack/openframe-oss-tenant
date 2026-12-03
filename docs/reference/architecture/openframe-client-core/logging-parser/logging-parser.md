# Logging Parser

The Logging Parser module converts heterogeneous OpenFrame client log lines into structured `LogEntry` values and provides stable batching and deduplication primitives for downstream log shipping. It is implemented in the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of the OpenFrame client used by OpenFrame OSS Tenant.

The module is intentionally focused on parsing and normalization. It does not read files, rotate logs, publish messages, or select log sources. Those responsibilities belong to the surrounding logging components in the client runtime.

## Module Location And Ownership

- **Runtime module:** `openframe-oss-lib.clients.openframe-client.src.logging.log_parser`
- **Source file:** `clients/openframe-client/src/logging/log_parser.rs`
- **Upstream artifact:** `openframe_agent_lib`
- **Pinned dependency in OpenFrame OSS Tenant:** `v0.0.5`
- **Source:** [OpenFrame OSS Library `log_parser.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_parser.rs)

## Responsibilities

The Logging Parser provides four related responsibilities:

1. Parse compact OpenFrame tracing lines.
2. Parse structured tool output lines, including output prefixed with `stdout:`.
3. Parse the local-time format emitted by the OpenFrame chat channel.
4. Deduplicate repeated tool messages while preserving client messages and first-seen ordering.

The module also defines the serializable envelope used to carry a group of entries: `LogBatchMessage`.

## Architecture Overview

The parser is a pure transformation layer between raw text and structured log data. Input-specific parsers produce `LogEntry` values, and the deduplicator can then compact repeated tool entries before a caller places them into a `LogBatchMessage`.

```mermaid
flowchart LR
    RawLine["Raw log line"] --> Parser["parse_log_line"]
    ChatLine["Chat log line"] --> ChatParser["parse_chat_format"]
    Parser --> Entry["LogEntry"]
    ChatParser --> Entry
    Entry --> Deduplicator["LogDeduplicator::deduplicate"]
    Deduplicator --> Entries["Ordered LogEntry list"]
    Entries --> Batch["LogBatchMessage"]
```

## Core Data Structures

### LogEntry

`LogEntry` is the normalized representation of one log message.

| Field | Type | Meaning |
| --- | --- | --- |
| `level` | `String` | Uppercase severity or level label. |
| `ts` | `String` | Timestamp retained or normalized as a string. |
| `msg` | `String` | Message text, optionally annotated with its source. |
| `count` | `Option<u32>` | Repetition count for deduplicated tool messages. It is omitted during serialization when absent. |

`LogEntry` derives `Serialize`, so it can be encoded as part of a transport payload. Newly parsed entries always have `count` set to `None`. Deduplication may later set the field to the number of occurrences represented by the retained entry.

### LogBatchMessage

`LogBatchMessage` is the serializable batch envelope around normalized entries.

| Field | Type | Serialization behavior |
| --- | --- | --- |
| `machine_id` | `Option<String>` | Omitted when absent. |
| `hostname` | `String` | Always included. |
| `tenant_domain` | `String` | Always included. |
| `organization_id` | `Option<String>` | Omitted when absent. |
| `logs` | `Vec<LogEntry>` | The parsed and optionally deduplicated entries. |

The structure uses camelCase field names when serialized. For example, `machine_id` becomes `machineId` and `tenant_domain` becomes `tenantDomain`.

`LogBatchMessage` is a data contract rather than a parsing coordinator: the supplied implementation does not populate the envelope or invoke the parsers itself.

## Parsing Pipeline

### Entry Point: `parse_log_line`

`parse_log_line` accepts one string slice and returns `Some(LogEntry)` only when the line matches a supported client or tool format. It tries formats in this order:

1. OpenFrame tracing compact format.
2. Structured tool format, with an optional `stdout:` prefix.
3. `None` for all other input.

Because tracing parsing is attempted first, a line that matches that format is not subsequently interpreted as a tool line.

```mermaid
flowchart TD
    Start["Input line"] --> Trace["Try compact tracing format"]
    Trace -->|"matched"| ReturnTrace["Return LogEntry"]
    Trace -->|"not matched"| Strip["Remove optional stdout prefix"]
    Strip --> ToolCheck{{"Starts with time prefix?"}}
    ToolCheck -->|"yes"| ToolFields["Extract timestamp, level, and message"]
    ToolFields -->|"all fields found"| ReturnTool["Return tool LogEntry"]
    ToolFields -->|"field missing"| NoMatch["Return None"]
    ToolCheck -->|"no"| NoMatch
```

### Compact Tracing Format

The private `parse_tracing_format` helper recognizes a compact line with these logical parts:

```text
< RFC 3339 timestamp ending in Z > < whitespace > < level > < whitespace > < message >
```

The implementation:

- Finds the first `Z` and treats the preceding text, including `Z`, as the timestamp.
- Validates that timestamp with RFC 3339 parsing.
- Requires a whitespace-delimited level after the timestamp.
- Uses the remainder of the line as the message.
- Uppercases the level.
- Leaves the message unchanged.

A missing timestamp terminator, invalid timestamp, missing level separator, or otherwise incomplete structure causes this parser to return no result.

### Structured Tool Format

After tracing parsing fails, `parse_log_line` removes an optional `stdout:` prefix and leading whitespace. It then accepts lines beginning with `time="` and extracts:

- `time`: the text between the opening `time="` and the next quote.
- `level`: the value following `level=` up to the next whitespace character.
- `msg`: the text following `msg="`, with trailing quote characters removed.

Tool entries are normalized by uppercasing the level and prefixing the message with `[tool] `.

The parser expects the fields to be represented in a compatible textual form. It does not perform general JSON decoding or support arbitrary field ordering and escaping rules. Missing fields or delimiters produce `None` rather than a partial entry.

### Chat Format: `parse_chat_format`

`parse_chat_format` is the dedicated parser for OpenFrame chat files. It recognizes lines shaped like:

```text
[YYYY-MM-DD][HH:MM:SS][LEVEL][target] message
```

The parser:

1. Parses the date and time as a `NaiveDateTime`.
2. Reads the level between the first `][` pair.
3. Splits the remainder into target and message at `] `.
4. Interprets the date and time in the local timezone.
5. Selects the earliest local-time interpretation when the local timezone is ambiguous.
6. Converts the result to UTC.
7. Formats the timestamp as RFC 3339 with microseconds and a terminating `Z`.
8. Uppercases the level.
9. Prefixes the message as `[chat] {target}: {message}`.

A malformed date, missing delimiters, or unavailable local-time interpretation returns `None`.

The implementation treats chat files as a separate input class. Chat lines are not routed through `parse_log_line`, which keeps chat parsing distinct from client and tool line classification.

## Message Classification

The private `is_client_log` helper determines how entries behave during deduplication:

- An entry is a **tool entry** when its level is `TOOL`, or when its message does not start with `openframe` and does not start with `async_nats`.
- An entry is a **client entry** when its level is not `TOOL` and its message starts with `openframe` or `async_nats`.

This classification is based only on the normalized level and message prefix. It does not inspect the original input format.

```mermaid
flowchart TD
    Entry["LogEntry"] --> Level{{"Level is TOOL?"}}
    Level -->|"yes"| Tool["Treat as tool entry"]
    Level -->|"no"| Prefix{{"Message starts with openframe or async_nats?"}}
    Prefix -->|"yes"| Client["Treat as client entry"]
    Prefix -->|"no"| Tool
```

## Deduplication Behavior

`LogDeduplicator` is a trait implemented for `Vec<LogEntry>`. Calling `deduplicate` consumes the input vector and returns a new vector.

The algorithm processes entries in input order:

1. Client entries are always appended directly to the result.
2. The first occurrence of a tool message is appended and recorded by message text.
3. A later tool entry with the same message increments the retained entry's `count`.
4. The retained tool entry remains at the position of its first occurrence.
5. Client entries are not merged, even when their messages are identical.

The first duplicate changes an absent count into `2`; subsequent duplicates increment that count. Therefore, the count represents the total number of equivalent tool entries represented by the retained entry, not merely the number of duplicates after the first.

An `IndexMap` stores tool-message positions. This preserves insertion order for the recorded keys and allows the result to retain first-seen ordering.

```mermaid
sequenceDiagram
    participant Input as Input entries
    participant Dedup as Deduplicator
    participant Result as Result list
    Input->>Dedup: Read next LogEntry
    alt Client entry
        Dedup->>Result: Append entry unchanged
    else First tool message
        Dedup->>Result: Append entry with no count
        Dedup->>Dedup: Record message position
    else Repeated tool message
        Dedup->>Result: Increment retained entry count
    end
    Dedup-->>Result: Return ordered entries
```

### Deduplication Example

Given the following normalized entries:

```text
1. level=INFO,  msg="openframe connected"
2. level=INFO,  msg="permission denied"
3. level=ERROR, msg="permission denied"
4. level=INFO,  msg="openframe connected"
```

The first and fourth entries are client entries because their message starts with `openframe`; both remain. The second and third entries are tool entries because their messages do not use a client prefix; they collapse into one retained tool entry with `count=2`.

The resulting order is:

```text
1. level=INFO,  msg="openframe connected"
2. level=INFO,  msg="permission denied", count=2
3. level=INFO,  msg="openframe connected"
```

The level of the first tool entry is retained. Deduplication compares only tool message text, so entries with the same message but different levels are combined.

## End-To-End Data Flow

The parser is one stage in a broader client logging path. The module tree identifies adjacent responsibilities for log sources, rotation, core logging, metrics, NATS streaming, and shipping. The parser itself only owns the stages shown in the highlighted boundary below.

```mermaid
flowchart LR
    Sources["Log sources"] --> Raw["Raw lines"]
    Raw --> Parse["Logging Parser"]
    Parse --> Normalize["LogEntry values"]
    Normalize --> Compact["Optional deduplication"]
    Compact --> Batch["LogBatchMessage"]
    Batch --> Ship["Downstream logging transport"]
    Rotate["Log rotation"] -.-> Sources
    Metrics["Logging metrics"] -.-> Ship
```

The surrounding source, rotation, transport, and metrics modules are separate components. Their names describe integration points, but their implementations are not part of the supplied Logging Parser source.

## Operational Characteristics

### Determinism And Ordering

- Parser selection is deterministic because `parse_log_line` uses a fixed order.
- Deduplication preserves the first occurrence of each tool message.
- Client entries preserve their original relative order.
- Tool entries with equal messages are combined regardless of their original levels or timestamps.

### Timestamp Handling

- Compact tracing timestamps are validated and retained as supplied.
- Structured tool timestamps are extracted and retained as supplied.
- Chat timestamps are interpreted in local time and emitted in UTC with microsecond precision.
- The parser does not normalize all input formats to one timestamp precision.

### Failure Handling

Parsing is non-throwing at the public function boundary: malformed or unsupported lines return `None`. The caller can therefore skip lines that do not match the expected format without receiving a partial `LogEntry`.

The implementation does not report why a line failed. If diagnostics are needed, callers must retain the original line and add context outside this module.

### Serialization

Both `LogEntry` and `LogBatchMessage` derive `Serialize`. Optional identifiers and absent repetition counts are omitted from serialized output. Batch field names use camelCase, while `LogEntry` field names retain their declared names.

## Public API Summary

| Component | Role |
| --- | --- |
| `LogEntry` | Serializable normalized log record. |
| `LogBatchMessage` | Serializable batch envelope containing tenant and machine context plus log entries. |
| `parse_log_line` | Parses compact tracing and structured tool lines. |
| `parse_chat_format` | Parses OpenFrame chat-file lines and converts local timestamps to UTC. |
| `LogDeduplicator` | Trait defining vector-level deduplication. |
| `Vec<LogEntry>::deduplicate` | Collapses repeated tool messages while preserving client entries and order. |

## Testing Considerations

The source file includes a colocated test module at `log_parser_tests.rs`. Tests for this module should cover:

- Valid and invalid compact tracing timestamps.
- Missing tracing levels or messages.
- Structured tool lines with and without the `stdout:` prefix.
- Missing tool fields and delimiter edge cases.
- Valid chat lines, malformed chat lines, and local-to-UTC conversion.
- Uppercasing of levels and source prefixes such as `[tool]` and `[chat]`.
- Client classification for `openframe` and `async_nats` message prefixes.
- Repeated tool messages with differing levels.
- Repeated client messages that must remain separate.
- First-seen ordering and correct repetition counts.

## Design Constraints

When extending the Logging Parser:

1. Keep format-specific parsing separate so one input format does not accidentally change another format's behavior.
2. Preserve `None` for malformed input rather than emitting incomplete records.
3. Document whether a new format is intended for `parse_log_line` or for a dedicated parser such as `parse_chat_format`.
4. Decide explicitly whether new entries should be treated as client or tool entries under `is_client_log`.
5. Preserve serialization compatibility for `LogEntry` and `LogBatchMessage` fields.
6. Add tests for timezone behavior whenever timestamp parsing changes.

## Summary

The Logging Parser provides the normalization boundary for OpenFrame client logs. It recognizes compact tracing, structured tool, and chat-file formats; produces serializable `LogEntry` values; converts chat timestamps to UTC; and reduces repeated tool noise without merging client records. Its output can be placed in `LogBatchMessage` for downstream transport, while source discovery, rotation, streaming, and shipping remain responsibilities of neighboring logging components.
