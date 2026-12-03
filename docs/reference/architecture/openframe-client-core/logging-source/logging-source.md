# Logging Source

## Overview

The Logging Source module provides the file-backed input layer for the OpenFrame client logging pipeline. It reads one or more log files incrementally, converts complete lines into `LogEntry` values, tracks progress with durable byte offsets, and exposes commit or rollback semantics for reliable batch handling.

The module is implemented by the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source of truth is [`clients/openframe-client/src/logging/log_source.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_source.rs) in OpenFrame OSS Library.

Logging Source is deliberately concerned with acquisition and delivery position rather than log interpretation or transport. Parsing is delegated to the logging parser, while later stages can deduplicate, rotate, batch, and ship the resulting entries.

## Responsibilities

Logging Source has five primary responsibilities:

- Represent supported file formats through `LogSourceKind`.
- Read regular files from a saved byte offset.
- Select the appropriate parser for each source kind.
- Preserve a pending position until a batch is committed.
- Coordinate multiple sources fairly through `LogSourceRegistry`.

It also protects the reader from unbounded memory use by limiting the amount of a single line that can be buffered. Lines longer than the configured 64 KiB limit are skipped rather than retained in memory.

## Architectural Position

The module sits between filesystem log files and the rest of the logging pipeline. A `FileLogSource` owns the state for one file, while `LogSourceRegistry` coordinates all configured sources. The parser turns accepted lines into `LogEntry` values; the registry returns those entries to its caller for subsequent processing.

```mermaid
flowchart LR
    Files["Log Files"] --> Sources["FileLogSource"]
    Sources --> Parser["Log Parser"]
    Parser --> Entries["LogEntry Values"]
    Entries --> Registry["LogSourceRegistry"]
    Registry --> Pipeline["Logging Pipeline"]
    Sources --> Offsets["Offset Files"]
    Offsets --> Sources
    Pipeline --> Decision{{"Commit or Rollback?"}}
    Decision -->|"commit_all"| Sources
    Decision -->|"rollback_all"| Sources
```

The module is part of the Rust client implementation supplied by OpenFrame OSS Library. In the consuming client, it works alongside the logging parser, logging rotation, logging metrics, core logging, NATS streaming, and log shipping modules. Those neighboring modules are separate concerns: Logging Source supplies parsed entries and position control, but does not itself publish or transmit logs.

## Core Types

### LogSourceKind

`LogSourceKind` identifies the supported source format and provides the source name used in diagnostics and registration logs.

| Variant | Display Name | Parser |
| --- | --- | --- |
| `Openframe` | `openframe` | `parse_log_line` |
| `Meshcentral` | `meshcentral-agent` | `parse_log_line` |
| `OpenframeChat` | `openframe-chat` | `parse_chat_format` |

The kind is selected when a `FileLogSource` is created. The selection is made once, so each source consistently applies the parser appropriate to its file format.

### LogSource

`LogSource` is the object-safe abstraction used by the registry. Implementations must provide:

- `name`, for diagnostics and source identification.
- `read`, which returns up to a requested number of parsed entries.
- `commit`, which makes the pending read position durable.
- `rollback`, which restores the pending position to the last committed position.

The trait is bounded by `Send + Sync`, allowing source objects to be stored behind trait objects and used in the client’s concurrent logging environment.

### FileLogSource

`FileLogSource` is the concrete file implementation. It stores:

- A human-readable source name.
- A parser function pointer.
- The log file path.
- The offset file path.
- `committed_offset`, the last durable position.
- `pending_offset`, the position reached by reads since the last commit.

The two offsets are intentionally separate. Reading advances only the pending position. This prevents a failed or unacknowledged batch from permanently discarding log data.

### LogSourceRegistry

`LogSourceRegistry` owns a collection of boxed `LogSource` implementations and a rotating starting index for secondary sources. It provides the batch-level operations:

- `new`, to create an empty registry.
- `register`, to add a source and record its name.
- `read_all`, to gather a bounded batch from all registered sources.
- `commit_all`, to commit every source.
- `rollback_all`, to roll back every source.

The first registered source is always read first. Other sources rotate their starting position between calls, which reduces starvation when the batch budget is smaller than the total available logs.

## Source Construction

### Creating A Source

`FileLogSource::new` loads the offset file. If the file is missing, malformed, or contains a value that cannot be parsed as an unsigned integer, the source starts at byte offset zero. The constructor then selects the parser based on `LogSourceKind`.

This behavior makes a normal source suitable for replaying an existing backlog from the beginning when no checkpoint is available.

### Starting At The Current End

`FileLogSource::new_at_end` is intended for sources where historical content should not be sent. When the offset file does not exist, it reads the current file length, sets both offsets to that end position, and persists the initial value. Future data appended after initialization can then be read without skipping newly written content during a restart.

If an offset file already exists, `new_at_end` preserves the saved checkpoint and behaves like `new`.

```mermaid
flowchart TD
    Start["Construct FileLogSource"] --> Offset["Load Offset File"]
    Offset --> Exists{{"Offset File Exists?"}}
    Exists -->|"yes"| Resume["Resume At Saved Offset"]
    Exists -->|"no, new"| Beginning["Start At Byte Zero"]
    Exists -->|"no, new_at_end"| End["Read Current File Length"]
    End --> Save["Persist End Offset"]
    Resume --> Parser["Select Parser By Source Kind"]
    Beginning --> Parser
    Save --> Parser
    Parser --> Ready["Source Ready"]
```

## Incremental Reading

A source read performs the following sequence:

1. Open the path through the regular-file helper.
2. Read file metadata.
3. Reset the starting position to zero if the file is shorter than the saved position. This handles truncation or replacement without seeking beyond the current file.
4. Seek to `pending_offset`.
5. Read newline-delimited data through a buffered reader.
6. Trim carriage-return and newline terminators.
7. Pass the line to the selected parser.
8. Append successfully parsed entries and advance the pending position.
9. Stop when the requested entry count is reached or input is exhausted.

Malformed UTF-8 lines are ignored. Lines that do not produce a parser result are also ignored, but their bytes are consumed so the reader can continue through the file.

### Long And Incomplete Lines

The reader applies `MAX_LINE_BYTES`, currently 64 KiB, to each line read. The behavior is designed for two cases:

- A complete line within the limit is parsed normally.
- A line exceeding the limit is skipped through its newline, preventing an unusually long line from consuming unbounded memory.
- A final line without a newline is treated as incomplete when it has not reached the limit. Its position is not advanced past the incomplete content, allowing a later read to retry after the writer appends the newline.

This is important for actively written log files, where a writer may temporarily leave the final record unterminated.

## Offset And Transaction Semantics

Logging Source uses a lightweight two-phase position model.

```mermaid
stateDiagram-v2
    [*] --> Committed
    Committed --> Pending: read
    Pending --> Pending: read more
    Pending --> Committed: commit
    Pending --> Committed: rollback
    Committed --> Committed: no new data
```

### Read

`read` advances `pending_offset` to the byte position reached by the scan. It does not write the offset file. A caller can therefore process or publish the returned entries before deciding whether to acknowledge them.

### Commit

`commit` copies `pending_offset` to `committed_offset` and writes the value as plain text to the offset file. The write is best effort: failures are reported through the logging system, but the in-memory committed position is still updated.

Because the offset is a byte position rather than a line number, the checkpoint remains compact and allows the next read to seek directly to the relevant part of the file.

### Rollback

`rollback` discards progress made since the last commit by setting `pending_offset` back to `committed_offset`. The next read retries the uncommitted range.

At registry level, `commit_all` and `rollback_all` apply the same decision consistently to every registered source.

## Multi-Source Scheduling

`LogSourceRegistry::read_all` accepts a maximum total entry count. It builds a read order in which the first source is always first and the remaining sources rotate their starting position on each call.

During each scheduling pass:

1. The registry identifies sources that are still active for the current batch.
2. It divides the remaining budget across active sources.
3. It enforces a minimum quota of one entry per active source while budget remains.
4. It reads each source in the calculated order.
5. A source becomes inactive when it returns no entries, returns fewer entries than requested, or reports an error.
6. The registry repeats while budget and active sources remain.
7. The combined entries are deduplicated before being returned.

The first-source priority gives the primary client log predictable service. Rotating the order of later sources prevents a continuously populated source from permanently dominating a smaller or later-registered source.

```mermaid
flowchart TD
    Begin["read_all(max_total)"] --> Order["Build Fair Read Order"]
    Order --> Quota["Divide Remaining Budget"]
    Quota --> Read["Read Each Active Source"]
    Read --> Result{{"Entries Returned?"}}
    Result -->|"no"| Disable["Deactivate Source"]
    Result -->|"yes"| Collect["Collect Entries And Advance Pending Offset"]
    Read --> Error{{"Read Error?"}}
    Error -->|"yes"| Disable
    Error -->|"no"| More{{"Budget And Active Sources Remain?"}}
    Disable --> More
    Collect --> More
    More -->|"yes"| Quota
    More -->|"no"| Deduplicate["Deduplicate Combined Entries"]
    Deduplicate --> Done["Return Batch"]
```

## Failure Handling

The module handles several filesystem and input conditions locally:

- Failure to open a log file is returned from the source read operation with context indicating that opening the log file failed.
- Metadata, seek, and buffered-read failures are returned to the registry.
- The registry logs a source read failure and excludes that source from the current batch rather than failing the entire aggregate read.
- Invalid UTF-8 and unparsable lines are skipped.
- Offset-file load failures fall back to zero.
- Offset-file save failures are logged.
- File truncation causes the reader to restart from byte zero instead of seeking beyond the file.

The registry’s error policy favors continued collection from healthy sources. Callers that require retry behavior should use the pending-versus-committed contract: an unsuccessful batch can be rolled back and retried, subject to the caller’s broader delivery policy.

## Interaction With Neighboring Logging Components

Logging Source is one layer in the client logging subsystem:

- The logging parser supplies `LogEntry`, `parse_log_line`, `parse_chat_format`, and deduplication behavior.
- Logging Rotation can manage file rotation and related offsets; source reads also protect against a file becoming shorter than its saved position.
- Logging Core initializes the client logging system and exposes logging-related setup.
- Logging Metrics can record collection and delivery measurements around source reads.
- Logging Shipping can package and send collected entries after the registry returns them.
- Logging NATS Streaming can provide a streaming transport for log batches.

These relationships describe the separation of responsibilities. Logging Source does not own transport, network retries, application logging initialization, or metric storage.

## Operational Considerations

### Offset Files

Each source needs an offset path that is writable by the client process. The file contains a decimal byte offset. Operators should preserve the offset file with its corresponding log source when moving or restoring client state; deleting it causes either a replay from the beginning or, for `new_at_end`, initialization at the current file end.

### Log Rotation And Replacement

When a file is truncated or replaced with a shorter file, the next read resets its effective position to zero. This allows collection to resume from the new file rather than remaining permanently beyond end-of-file. Rotation policies should still coordinate source paths and offset files so that a checkpoint is not accidentally applied to an unrelated file.

### Batch Size

`read_all` limits the returned batch by total parsed entries, not by bytes. Very long lines are bounded independently by the 64 KiB per-line limit. A caller should choose a batch size that balances shipping latency, memory use, and the time between reads and commits.

### Ordering And Deduplication

Entries are collected in registry scheduling order, with the primary source first and secondary sources rotated. The final result is passed through `LogDeduplicator`, so consumers should not assume that raw file order across different sources is preserved as a single global timeline.

## Testing And Extension Guidance

The source file declares a dedicated `log_source_tests.rs` test module. Tests for this module should focus on observable guarantees:

- Reading begins at a saved offset.
- A missing offset uses the expected initial position.
- `new_at_end` does not replay an existing backlog.
- Commit persists progress.
- Rollback re-reads uncommitted entries.
- Truncation resets the effective position.
- Incomplete final lines are retried.
- Oversized lines are skipped safely.
- Multiple sources receive fair scheduling and final deduplication.

New source implementations should implement `LogSource` rather than coupling the registry to filesystem details. A custom implementation must preserve the same pending and committed semantics so that `commit_all` and `rollback_all` remain meaningful across all registered sources.

## Summary

Logging Source is the checkpointed ingestion boundary for OpenFrame client logs. `FileLogSource` performs bounded, parser-aware file reads; `LogSourceRegistry` combines multiple sources with fair scheduling; and commit or rollback operations provide batch-level recovery semantics. Together, these components let the client collect logs incrementally without replaying committed data unnecessarily, losing uncommitted data after a failed delivery, or allowing malformed and oversized input to destabilize the reader.
