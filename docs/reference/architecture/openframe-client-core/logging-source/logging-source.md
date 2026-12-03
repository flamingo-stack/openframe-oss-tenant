# Logging Source

## Overview

The Logging Source module is the file-ingestion boundary for the OpenFrame client logging pipeline. It turns one or more local log files into parsed `LogEntry` values, tracks read positions across restarts, and coordinates fair reads across heterogeneous sources.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs inside this repository's OpenFrame client. Its source is [`log_source.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_source.rs).

The module deliberately separates three concerns:

- **Source-specific parsing:** `FileLogSource` selects the parser appropriate for OpenFrame, MeshCentral, or OpenFrame Chat logs.
- **Durable cursor management:** each file source maintains a committed offset and a pending offset.
- **Multi-source scheduling:** `LogSourceRegistry` reads sources in bounded, rotating batches and deduplicates the combined result.

## Role in the Logging Pipeline

Logging Source sits between on-disk log files and the downstream parsing, shipping, and streaming layers. The source module owns file cursors and batch selection; it does not send logs over the network or define the detailed log-entry schema.

The adjacent logging components represented in the module tree have these responsibilities:

- **Logging Parser:** provides `parse_log_line`, `parse_chat_format`, `LogEntry`, and `LogDeduplicator`.
- **Logging Rotation:** manages file rotation and persisted rotation offsets for the broader logging subsystem.
- **Logging Shipping:** packages parsed entries into batches and sends them to the server.
- **Logging NATS Streaming:** publishes log data through NATS when streaming is enabled.
- **Logging Core:** initializes logging layers and exposes the configured log-file and metrics integrations.

```mermaid
flowchart LR
    Files["Log Files"] --> Sources["File Log Sources"]
    Sources --> Registry["Log Source Registry"]
    Registry --> Parser["Logging Parser"]
    Parser --> Entries["Parsed Log Entries"]
    Entries --> Shipping["Logging Shipping"]
    Entries --> Streaming["Logging NATS Streaming"]
    Registry --> Offsets["Persisted Offsets"]
    Rotation["Logging Rotation"] -.-> Files
```

## Source Types

`LogSourceKind` identifies the supported input formats and supplies the externally visible source name:

| Kind | Source name | Parser selected |
| --- | --- | --- |
| `Openframe` | `openframe` | `parse_log_line` |
| `Meshcentral` | `meshcentral-agent` | `parse_log_line` |
| `OpenframeChat` | `openframe-chat` | `parse_chat_format` |

The two standard line-oriented formats share the same parser. OpenFrame Chat uses a separate parser because its line structure differs from the ordinary client and MeshCentral logs.

## Core Abstractions

### `LogSource`

`LogSource` is the object-safe interface used by the registry. A source must provide:

- `name`: a diagnostic name used in registration and error messages.
- `read`: reads at most the requested number of parsed entries and advances a pending cursor.
- `commit`: makes the pending cursor durable.
- `rollback`: discards uncommitted cursor movement.

The trait is bounded by `Send + Sync`, allowing source objects to be stored behind `Box<dyn LogSource>` and used by a broader concurrent client architecture.

### `FileLogSource`

`FileLogSource` is the concrete implementation for regular files. It stores:

- The source name.
- A function pointer to the selected line parser.
- The log-file path.
- The offset-file path.
- `committed_offset`, the last accepted file position.
- `pending_offset`, the position reached by reads since the last commit.

The constructor `new` loads the saved offset, defaulting to byte position `0` when the offset file is absent, unreadable, or contains a value that cannot be parsed as an unsigned integer.

The constructor `new_at_end` is intended for first-time monitoring where historical backlog should not be shipped. When no offset file exists, it initializes both cursors to the current file length and persists that position immediately. Subsequent data appended to the file can then be read normally.

### `LogSourceRegistry`

`LogSourceRegistry` owns registered sources and a rotating start index for all sources after the first. The first registered source is treated as the primary client log and is always placed first in each read order. Other sources rotate their starting position between calls so a large or frequently active source cannot permanently starve sources registered later.

## Cursor and Transaction Semantics

A read is intentionally two-phase:

1. `read` consumes complete records and advances `pending_offset`.
2. The caller either calls `commit_all` after successful downstream handling or calls `rollback_all` when the batch must be retried.

```mermaid
stateDiagram-v2
    [*] --> Committed
    Committed --> Pending: read
    Pending --> Committed: commit
    Pending --> Committed: rollback
    Committed --> Committed: no new records
```

`commit` copies the pending position into the committed position and writes the decimal byte offset to the offset file. `rollback` only resets the in-memory pending position; it does not rewrite the offset file because the committed offset is already the durable checkpoint.

This design lets downstream shipping or streaming code decide when a successfully read batch is safe to acknowledge. If processing fails before commit, the same records can be read again.

## File Reading Algorithm

`FileLogSource::read` delegates to the internal `read_log_file` function. The algorithm behaves as follows:

1. Open the path through `open_regular_file`, which keeps the source restricted to a regular file abstraction.
2. Read file metadata and compare the saved position with the current file length.
3. If the file became shorter than the saved position, treat that as truncation or rotation and restart at byte position `0`.
4. Seek to the pending position.
5. Read newline-delimited records through a buffered reader.
6. Trim carriage-return and newline characters before invoking the selected parser.
7. Append only successfully parsed lines to the returned entries.
8. Return the entries and the byte position reached, including unparseable complete lines.

The read is bounded by `max_count` parsed entries rather than raw lines. Consequently, malformed or non-UTF-8 lines still advance the cursor but do not consume a result slot.

### Long and Partial Lines

`MAX_LINE_BYTES` is 64 KiB. This protects the client from allocating unbounded memory for a line that never terminates.

- A complete line at or below the limit is parsed normally.
- A line shorter than the limit that does not end in a newline is treated as an incomplete writer record. The cursor remains before that partial record so it can be retried after more bytes arrive.
- A line that reaches the limit without a newline is skipped through its terminating newline. It is not parsed and cannot fill memory indefinitely.
- A complete line containing invalid UTF-8 is skipped after its bytes have been consumed.

The partial-line behavior is important for concurrently written log files: a source does not emit a record while the producer is still writing it.

```mermaid
flowchart TD
    Start["Read From Pending Offset"] --> Length["Inspect File Length"]
    Length --> Truncated{"File Shorter Than Offset?"}
    Truncated -->|"Yes"| Reset["Reset Position To Zero"]
    Truncated -->|"No"| Seek["Seek To Pending Position"]
    Reset --> Seek
    Seek --> Line["Read Up To 64 KiB Or Newline"]
    Line --> EOF{"No Bytes?"}
    EOF -->|"Yes"| Return["Return Entries And Position"]
    EOF -->|"No"| Complete{"Ends With Newline?"}
    Complete -->|"No And Under Limit"| Wait["Keep Position Before Partial Line"]
    Complete -->|"No And At Limit"| Skip["Skip Oversized Line"]
    Complete -->|"Yes"| Decode["Decode UTF-8 And Parse"]
    Decode --> Add{"Parsed Entry?"}
    Add -->|"Yes"| Append["Append Entry"]
    Add -->|"No"| Continue["Continue"]
    Append --> Limit{"Reached Batch Limit?"}
    Continue --> Limit
    Skip --> Limit
    Limit -->|"No"| Line
    Limit -->|"Yes"| Return
    Wait --> Return
```

## Registry Scheduling

`LogSourceRegistry::read_all` accepts a total result budget. It creates an active flag for every source and repeatedly allocates a quota across active sources.

The scheduling rules are:

- The total number of returned entries is no greater than `max_total`.
- The primary source, index `0`, is read first.
- Remaining sources are ordered from a rotating `next_start` index.
- Each active source receives at least one requested record whenever the remaining budget permits.
- A source becomes inactive for the current call when it returns no records, returns fewer records than requested, or returns an error.
- A source error is logged and does not prevent other sources from being read.
- The combined output is passed through `LogDeduplicator::deduplicate` before returning.

The registry uses a per-call rotation rather than a global priority queue. This keeps scheduling predictable while ensuring that the set of non-primary sources gets a chance to lead in successive calls.

```mermaid
sequenceDiagram
    participant Caller
    participant Registry
    participant Primary
    participant Other
    participant Deduplicator
    Caller->>Registry: read_all(max_total)
    Registry->>Primary: read(primary quota)
    Primary-->>Registry: entries and pending offset
    Registry->>Other: read(rotating quota)
    Other-->>Registry: entries or error
    Registry->>Registry: Reallocate remaining budget
    Registry->>Deduplicator: deduplicate(combined entries)
    Deduplicator-->>Registry: unique entries
    Registry-->>Caller: return batch
```

## Public Operations

| Operation | Purpose | State effect |
| --- | --- | --- |
| `LogSourceKind::to_string` | Converts a source kind to its stable diagnostic name. | None |
| `FileLogSource::new` | Creates a source from a saved or zero offset. | Loads both cursors from disk. |
| `FileLogSource::new_at_end` | Creates a source that ignores existing backlog on first use. | Initializes and saves the current file length when needed. |
| `LogSource::read` | Reads a bounded batch from one source. | Advances the pending cursor. |
| `LogSource::commit` | Accepts the pending read position. | Updates and persists the committed cursor. |
| `LogSource::rollback` | Rejects the pending read position. | Restores pending state to committed state. |
| `LogSourceRegistry::new` | Creates an empty registry. | Initializes source list and rotation index. |
| `LogSourceRegistry::register` | Adds a source to the registry. | Appends a boxed source and logs its name. |
| `LogSourceRegistry::read_all` | Reads a fair, bounded combined batch. | Advances pending cursors for sources that return records. |
| `LogSourceRegistry::commit_all` | Commits every registered source. | Persists all pending cursors. |
| `LogSourceRegistry::rollback_all` | Rolls back every registered source. | Restores all pending cursors. |

## Failure and Recovery Behavior

The module favors continued ingestion over failing the entire batch:

- **Missing or invalid offset:** starts at zero, except for `new_at_end`, which starts at the current file end when no offset file exists.
- **Log truncation:** resets the read position to zero, allowing a newly rotated or recreated file to be consumed.
- **Open or read failure:** returns an error from an individual source; the registry logs the failure and continues with other sources.
- **Offset persistence failure:** logs an error but does not return the write failure from `commit`. The in-memory source remains committed, while a later process restart may replay records from the older offset.
- **Partial final line:** leaves the position before the incomplete line and waits for a future read.
- **Oversized line:** skips the line through its newline without allowing it to fill memory.
- **Duplicate entries:** removes duplicates from the registry's combined output through `LogDeduplicator`.

## Integration Guidance

Consumers should follow a read, process, and checkpoint sequence:

1. Register the primary OpenFrame source first if it should receive priority.
2. Register MeshCentral and OpenFrame Chat sources after it.
3. Call `read_all` with a batch size appropriate for the shipping or streaming layer.
4. Deliver and validate the returned entries.
5. Call `commit_all` only after successful downstream handling.
6. Call `rollback_all` when delivery fails and the batch should be retried.

The offset files should be stored alongside the client-managed logging state and should not be treated as the log data itself. They contain only decimal byte positions. File rotation policy belongs to the Logging Rotation module; this module handles the observable consequence of a file becoming shorter than its saved position.

## Operational Considerations

- Registering a source with a missing log file does not fail registration; the failure appears when that source is read.
- A source's name is derived from `LogSourceKind`, so those names are useful for diagnostics and should remain stable.
- A commit is per source, not per individual entry. A batch should therefore be considered the unit of delivery and retry.
- Since the cursor is byte-based, offsets are meaningful for the exact file contents and are reset when truncation is detected.
- A successful parse is not required for cursor progress. This prevents malformed lines from being retried forever.
- The registry's returned batch is deduplicated after collection, so callers should not infer a one-to-one relationship between source reads and returned entries.

## Source Reference

The complete implementation, including the `LogSource` trait, `FileLogSource`, `LogSourceRegistry`, bounded line reader, offset persistence, and tests declaration, is maintained in the OpenFrame OSS Library at [`clients/openframe-client/src/logging/log_source.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_source.rs).
