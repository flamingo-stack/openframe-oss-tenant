# Logging Log Source

The Logging Log Source module provides the file-backed ingestion boundary for the OpenFrame client logging pipeline. It tracks multiple log files, converts complete lines into `LogEntry` values, limits memory use for unusually long lines, persists read offsets, and coordinates commit or rollback after a batch has been processed.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library. Its source is [`clients/openframe-client/src/logging/log_source.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_source.rs).

## Purpose and Scope

Logging Log Source sits between log files on the client machine and the remainder of the logging pipeline. It does not itself parse every log format, ship records, rotate files, or publish messages. Instead, it provides these responsibilities:

- Represent a supported log source kind and its display name.
- Read new, complete lines from a regular file.
- Select the appropriate parser for OpenFrame, MeshCentral, or OpenFrame Chat logs.
- Resume from a persisted byte offset after restart.
- Support transactional progress with pending and committed offsets.
- Combine several sources under a bounded, rotating read budget.
- Deduplicate the combined batch before returning it.

The neighboring logging components consume the resulting `LogEntry` values. The parser determines whether a line becomes an entry, while the source module determines where reading starts and how progress is retained.

## Position in the Logging Pipeline

```mermaid
flowchart LR
    Files["Client Log Files"] --> Sources["FileLogSource"]
    Sources --> Registry["LogSourceRegistry"]
    Registry --> Parser["Log Parser Functions"]
    Parser --> Entries["LogEntry Batch"]
    Entries --> Rotation["Log Rotation and Shipping"]
    Rotation --> Remote["Remote Logging Pipeline"]
    Registry --> Offset["Persisted Offset Files"]
    Offset --> Sources
```

The source selects one parser function at construction time. `Openframe` and `Meshcentral` use `parse_log_line`; `OpenframeChat` uses `parse_chat_format`. The parser is passed into the file-reading routine as a function pointer, so the reading algorithm remains independent of the log format.

## Core Types

### LogSourceKind

`LogSourceKind` identifies the supported file formats and supplies their stable names through `Display`:

| Variant | Display name | Parser |
| --- | --- | --- |
| `Openframe` | `openframe` | `parse_log_line` |
| `Meshcentral` | `meshcentral-agent` | `parse_log_line` |
| `OpenframeChat` | `openframe-chat` | `parse_chat_format` |

The display name is also used by `FileLogSource` as the source name shown in registration and read-error messages.

### LogSource

`LogSource` is the object-safe, thread-safe abstraction used by the registry. Implementations must provide:

- `name()`: returns the source name for diagnostics.
- `read(max_count)`: returns up to the requested number of parsed entries and advances an in-memory pending position.
- `commit()`: makes pending progress durable.
- `rollback()`: discards pending progress and returns to the last committed position.

The trait is bounded by `Send + Sync`, allowing source objects to be stored behind `Box<dyn LogSource>` while remaining suitable for concurrent application architecture.

### FileLogSource

`FileLogSource` is the provided file implementation. It stores:

- The source name.
- A parser function.
- The log file path.
- The offset file path.
- `committed_offset`, the last durable byte position.
- `pending_offset`, the position used by the next read.

The two offsets are intentionally separate. Reading advances only the pending offset; the offset file is changed only by `commit`.

### LogSourceRegistry

`LogSourceRegistry` owns an ordered collection of boxed log sources and a rotating index for sources after the first one. It is responsible for registration, fair bounded reads, batch deduplication, and applying commit or rollback to every registered source.

## File Source Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Constructed
    Constructed --> Ready: load offset
    Ready --> Pending: read complete lines
    Pending --> Committed: commit
    Pending --> Ready: rollback
    Committed --> Pending: read more lines
    Committed --> Ready: rollback after later read
    Ready --> [*]
    Committed --> [*]
```

### Construction with a Saved Offset

`FileLogSource::new` loads the offset file as text, trims it, and parses it as an unsigned byte position. Missing, unreadable, or invalid offset files resolve to zero. Both committed and pending offsets start at that value.

The constructor chooses the parser from `LogSourceKind`; it does not inspect the file contents to infer a format.

### Construction at the Current End

`FileLogSource::new_at_end` delegates to `new`, then checks whether the offset file exists. If it does not, the source uses the current file length as both offsets and immediately saves that value. This prevents an existing historical backlog from being shipped on first startup while ensuring that later writes are eligible for subsequent reads.

If the log file cannot be inspected, its effective length is zero and the zero offset is persisted. The source can therefore still be constructed when the file is not yet present, subject to the later file-open result during reading.

## Reading Algorithm

`FileLogSource::read` calls the internal file reader with the pending offset, requested maximum entry count, and selected parser. The reader opens the path through `open_regular_file`, obtains metadata, and seeks to the requested byte position.

If the file is shorter than the stored position, the reader treats the file as truncated or replaced and resets the read position to zero. This allows a newly rotated or recreated file to be consumed rather than permanently appearing exhausted.

### Complete-Line Semantics

The reader processes data with a buffered reader and advances the byte position only for lines that end in a newline. This gives the following behavior:

1. Read at most `64 KiB` for a line.
2. Stop when the requested number of parsed entries is reached or input ends.
3. If a short line has no newline, treat it as an incomplete append and leave the position before that line so it can be retried later.
4. If a line reaches the maximum read size without a newline, skip the remainder through the next newline and do not emit it.
5. For a complete line, advance the position by its byte length before parsing.
6. Trim carriage-return and newline characters before invoking the parser.
7. Discard invalid UTF-8 lines after their bytes have been consumed.
8. Discard valid lines for which the selected parser returns no entry.

The maximum line size protects the client from allocating unbounded memory for a line that never terminates. A partial final line is preserved for a later read, which is important when a writer is still appending to the file.

### Position and Output Relationship

The returned count is the number of successfully parsed entries, not the number of physical lines consumed. Consequently, a call may advance the pending offset beyond lines that were invalid UTF-8, unrecognized, or too long. This prevents the same unusable input from being retried forever.

```mermaid
flowchart TD
    Start["Start at pending offset"] --> Open["Open regular file"]
    Open --> Truncated{{"File shorter than offset?"}}
    Truncated -->|"Yes"| Reset["Reset position to zero"]
    Truncated -->|"No"| Seek["Seek to stored position"]
    Reset --> Seek
    Seek --> Read["Read up to 64 KiB"]
    Read --> Empty{{"End of input?"}}
    Empty -->|"Yes"| Return["Return entries and position"]
    Empty -->|"No"| Newline{{"Line ends with newline?"}}
    Newline -->|"No and short"| Wait["Keep position for later retry"]
    Newline -->|"No and too long"| Skip["Skip through next newline"]
    Newline -->|"Yes"| Decode["Decode UTF-8 and trim newline"]
    Decode --> Parse["Invoke selected parser"]
    Parse --> Add{{"Parser returned entry?"}}
    Add -->|"Yes"| Append["Append entry"]
    Add -->|"No"| Read
    Append --> Limit{{"Reached max count?"}}
    Limit -->|"Yes"| Return
    Limit -->|"No"| Read
    Skip --> Read
    Wait --> Return
```

## Commit and Rollback

The source uses a two-phase offset model:

- `read` changes `pending_offset` only.
- `commit` copies `pending_offset` to `committed_offset` and writes it as decimal text to the offset file.
- `rollback` copies `committed_offset` back to `pending_offset` without changing the offset file.

Offset persistence failures are logged as errors by `save_offset`; they do not change the in-memory values and are not returned as a `Result`. Callers should therefore treat successful commit as advancement of in-memory state while using operational logs to detect persistence failures.

```mermaid
sequenceDiagram
    participant Registry as Log Source Registry
    participant Source as File Log Source
    participant File as Log File
    participant Offset as Offset File
    Registry->>Source: read(max_count)
    Source->>File: seek to pending offset
    File-->>Source: complete lines
    Source-->>Registry: entries and new pending offset
    Registry->>Registry: process or ship batch
    alt Batch accepted
        Registry->>Source: commit()
        Source->>Offset: write committed byte offset
    else Batch rejected or retried
        Registry->>Source: rollback()
        Source-->>Registry: restore committed position in memory
    end
```

## Registry Scheduling

`LogSourceRegistry::read_all(max_total)` reads all registered sources under one aggregate entry budget. It has two scheduling guarantees:

1. The first registered source is always considered first. This is intended for the primary client log.
2. The remaining sources rotate their starting position on each call, so a source registered later is not consistently disadvantaged when the budget is smaller than the total available logs.

The registry computes a quota from the remaining budget and number of active sources. Each active source receives at least one requested entry when work remains. A source becomes inactive for the current call when it returns no entries, returns fewer entries than requested, or returns an error. Errors are logged with the source name and do not abort reads from other sources.

After the scheduling loop, all collected entries are passed through `LogDeduplicator::deduplicate`. The registry returns the deduplicated batch rather than exposing duplicates produced across sources or within the collected batch.

```mermaid
flowchart TD
    Begin["read_all(max_total)"] --> Order["Build primary-first rotating order"]
    Order --> Active["Mark all sources active"]
    Active --> Quota["Divide remaining budget among active sources"]
    Quota --> ReadSource["Read one source quota"]
    ReadSource --> Result{{"Entries returned?"}}
    Result -->|"No"| Deactivate["Deactivate source for this call"]
    Result -->|"Error"| LogError["Log error and deactivate source"]
    Result -->|"Yes"| Collect["Collect entries and reduce budget"]
    Collect --> Partial{{"Returned fewer than requested?"}}
    Partial -->|"Yes"| Deactivate
    Partial -->|"No"| More{{"Budget and active sources remain?"}}
    Deactivate --> More
    LogError --> More
    More -->|"Yes"| Quota
    More -->|"No"| Deduplicate["Deduplicate collected entries"]
    Deduplicate --> Done["Return batch"]
```

The implementation guards the scheduling arithmetic with saturating subtraction and handles an empty registry safely. A zero `max_total` produces an empty batch without attempting to read a source.

## Public Operations

| Component | Operation | Role |
| --- | --- | --- |
| `FileLogSource` | `new` | Resume from a saved offset or zero and select a parser. |
| `FileLogSource` | `new_at_end` | Start at the current file end when no offset file exists. |
| `LogSource` | `name` | Expose the diagnostic source name. |
| `LogSource` | `read` | Read and parse new complete lines. |
| `LogSource` | `commit` | Persist pending progress. |
| `LogSource` | `rollback` | Restore the last committed position. |
| `LogSourceRegistry` | `new` | Create an empty registry. |
| `LogSourceRegistry` | `register` | Add a source and log its name. |
| `LogSourceRegistry` | `read_all` | Read a bounded, fairly scheduled batch and deduplicate it. |
| `LogSourceRegistry` | `commit_all` | Commit every registered source. |
| `LogSourceRegistry` | `rollback_all` | Roll back every registered source. |

## Failure and Recovery Behavior

- **Missing or malformed offset:** reading starts at byte zero, unless `new_at_end` is used without an offset file.
- **File truncation:** the current read resets to byte zero when the file is shorter than the pending position.
- **Incomplete final line:** the position remains before the line, allowing the next invocation to retry it.
- **Oversized line:** the line is skipped through its newline and is never emitted.
- **Invalid UTF-8:** the line is consumed and discarded.
- **Parser rejection:** the line is consumed and discarded because no `LogEntry` is produced.
- **File-open or read failure:** the source logs an error through the registry and is skipped for the current batch.
- **Offset write failure:** the failure is logged, while in-memory commit state remains advanced.

These choices favor forward progress and bounded resource use. In particular, malformed or unsupported lines do not block later valid records, while incomplete writes are not lost.

## Integration Considerations

Logging Log Source is normally used as a lower-level component of the OpenFrame client logging subsystem:

- A logging coordinator registers one `FileLogSource` per configured file.
- The registry reads a bounded batch.
- Downstream parsing, rotation, or shipping logic processes the `LogEntry` values.
- The coordinator commits only after the batch is accepted, or rolls back when the batch must be retried.

The module itself does not define file paths, credentials, network subjects, or retention policy. Those concerns belong to the client configuration and the surrounding logging services. The source only persists byte offsets and delegates semantic interpretation of each line to the parser functions supplied by the logging parser module.

## Operational Guidance

1. Use stable, source-specific offset paths so independent files do not share progress.
2. Use `new_at_end` when first-run behavior should ignore historical data.
3. Call `commit_all` only after downstream processing has reached its required durability boundary.
4. Call `rollback_all` when a batch must be retried from the last committed position.
5. Monitor error logs for failed file reads and failed offset writes.
6. Keep the configured aggregate batch size bounded; the registry uses it as the upper limit for parsed entries, while the reader independently caps individual line memory.

## Source Reference

- [Logging Log Source implementation in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_source.rs)
