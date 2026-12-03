# Logging Rotation

The Logging Rotation module manages bounded growth of the OpenFrame client log file. It tracks how far log streaming has progressed, waits until all current log data has been consumed, and then compresses and truncates the log file when it reaches the 10 MiB rotation threshold.

The implementation is provided by the OpenFrame OSS Library Rust client component and is consumed at runtime by the OpenFrame client. The source of truth is [`log_rotation.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_rotation.rs).

## Purpose and Scope

Logging Rotation has four responsibilities:

- Keep the current log file from growing without bound.
- Persist the byte offset used by log streaming so progress can survive a process restart.
- Rotate only after the current file has been fully streamed.
- Preserve the rotated contents as a gzip archive named `openframe.log.gz`.

The module does not parse log records, stream data, publish log batches, or choose log directories. Those concerns belong to the surrounding logging pipeline. Logging Rotation operates on paths and byte offsets supplied by its caller.

## Position in the Logging Pipeline

The surrounding client logging subsystem can be understood as a sequence of independent concerns: logging writes entries, a source reads them, a parser interprets them, a shipping or streaming layer delivers them, and this module reclaims space after delivery has caught up.

```mermaid
flowchart LR
    Writer["Client Log Writer"] --> LogFile["Active Log File"]
    LogFile --> Source["Log Source"]
    Source --> Parser["Logging Parser"]
    Parser --> Shipping["Log Shipping or NATS Streaming"]
    Shipping --> Offset["Current Stream Offset"]
    Offset --> Rotation["Logging Rotation"]
    LogFile --> Rotation
    Rotation --> Archive["openframe.log.gz"]
    Rotation --> Reset["Truncated Active Log and Offset 0"]
```

The module is therefore a post-delivery storage-control component. A successful rotation is safe only when the caller's offset indicates that every byte currently in the active file has been consumed.

## Architecture Overview

`LogRotationManager` is a small state holder with two paths:

- `log_file_path`: the active log file to inspect, read, and truncate.
- `offset_file_path`: the text file containing the persisted streaming offset.

The manager exposes construction, offset loading, offset saving, and conditional rotation. The actual rotation operation is private, which keeps the archive-and-truncate sequence behind the readiness check.

```mermaid
classDiagram
    class LogRotationManager {
        -PathBuf log_file_path
        -PathBuf offset_file_path
        +new(log_file_path, offset_file_path) LogRotationManager
        +load_offset() u64
        +save_offset(offset) void
        +rotate_if_ready(current_offset) void
        -rotate() io::Result
    }

    class ActiveLogFile {
        +metadata() file_size
        +read() bytes
        +truncate() empty_file
    }

    class OffsetFile {
        +read_text() offset
        +write_text(offset) void
    }

    class GzipArchive {
        +path openframe.log.gz
        +write_compressed(bytes) void
    }

    LogRotationManager --> ActiveLogFile : manages
    LogRotationManager --> OffsetFile : persists progress
    LogRotationManager --> GzipArchive : creates
```

## Rotation Policy

The threshold is a fixed constant of 10 MiB, represented in the implementation as 10 multiplied by 1024 squared bytes. Rotation occurs only when both conditions are true:

1. The active file is at least 10 MiB.
2. The current streaming offset is greater than or equal to the active file size.

This conjunction prevents the module from deleting data that has not yet been streamed. A large file with an active reader still behind it remains in place until the reader catches up.

The comparison uses `>=` for the offset check. An offset equal to the file size means the reader is exactly at end-of-file and the file is eligible for rotation.

```mermaid
flowchart TD
    Start["rotate_if_ready called"] --> Metadata["Read active file metadata"]
    Metadata --> Exists{{"Metadata available?"}}
    Exists -->|"No"| ReturnMissing["Return without changes"]
    Exists -->|"Yes"| SizeCheck{{"File is at least 10 MiB?"}}
    SizeCheck -->|"No"| ReturnSmall["Return without changes"]
    SizeCheck -->|"Yes"| OffsetCheck{{"Current offset reaches file size?"}}
    OffsetCheck -->|"No"| ReturnPending["Return and keep file"]
    OffsetCheck -->|"Yes"| Rotate["Compress and truncate"]
    Rotate --> Success{{"Rotation succeeded?"}}
    Success -->|"No"| LogError["Log error and preserve offset"]
    Success -->|"Yes"| ResetOffset["Set in-memory and persisted offset to 0"]
```

## Component Behavior

### `new`

`new` constructs a manager from the active log path and offset path. It does not create either file, validate the paths, create parent directories, or load the existing offset. File-system work is deferred to later operations.

### `load_offset`

`load_offset` reads the offset file as text, trims surrounding whitespace, and parses the result as an unsigned 64-bit integer. Any read or parse failure produces `0` rather than an error. This makes a missing, empty, malformed, or inaccessible offset file behave like a fresh stream.

The fallback is deliberately forgiving, but it also means callers cannot distinguish a valid zero offset from a damaged or unavailable offset file through this API alone.

### `save_offset`

`save_offset` writes the decimal representation of an offset to the configured offset path. It reports write failures through the tracing error logger and does not return a `Result`, so callers continue after a persistence failure.

During successful rotation, the manager first resets the caller's in-memory offset and then invokes `save_offset(0)`. If the offset write fails, the active log has still been rotated, while the persisted offset may remain stale. A subsequent startup will use whatever value is present in the offset file.

### `rotate_if_ready`

`rotate_if_ready` performs the readiness check using file metadata. If metadata cannot be read, it returns immediately without logging an error. If the file is below the threshold or the stream has not caught up, it also returns without changing state.

When rotation is eligible, the method:

1. Logs that rotation is beginning.
2. Calls the private rotation routine.
3. On failure, logs the error and leaves the caller's offset unchanged.
4. On success, sets `current_offset` to `0`.
5. Persists offset `0`.
6. Logs completion.

The method mutates the caller-provided offset only after the archive has been written and the active file has been truncated successfully.

### Private `rotate`

The private rotation routine performs the file transformation:

1. Selects the active log's parent directory, using the current directory when the active path has no parent.
2. Resolves the archive path as `openframe.log.gz` in that directory.
3. Removes an existing archive, ignoring removal errors.
4. Reads the complete active log into memory.
5. Creates the archive file.
6. Writes the contents through a gzip encoder using the default compression level.
7. Finishes the encoder.
8. Recreates the active log file, truncating it to zero bytes.

Any error returned by metadata access, reading, archive creation, compression writes, encoder finalization, or active-file recreation prevents the caller from resetting the offset.

## End-to-End Rotation Flow

```mermaid
sequenceDiagram
    participant Run as "Client Run Loop"
    participant Manager as "LogRotationManager"
    participant Active as "Active Log File"
    participant Offset as "Offset File"
    participant Archive as "Gzip Archive"

    Run->>Manager: load_offset()
    Manager->>Offset: read and parse text
    Offset-->>Manager: persisted offset or zero fallback
    Run->>Manager: rotate_if_ready(current_offset)
    Manager->>Active: read metadata
    Active-->>Manager: file size
    alt file is small or streaming is behind
        Manager-->>Run: no changes
    else file is large and fully streamed
        Manager->>Active: read complete contents
        Active-->>Manager: log bytes
        Manager->>Archive: write compressed bytes
        Manager->>Active: truncate active file
        Manager->>Offset: write zero offset
        Manager-->>Run: current offset reset to zero
    else rotation fails
        Manager-->>Run: log error and preserve offset
    end
```

## State and Data Model

The module stores no log records and maintains no rotation history. Its state is the pair of configured paths plus the offset value owned by the caller.

| Item | Representation | Lifecycle | Failure behavior |
| --- | --- | --- | --- |
| Active log | File at `log_file_path` | Appended during normal logging, truncated after successful rotation | Missing metadata causes a no-op; read or truncate failures abort rotation |
| Stream offset | Decimal text at `offset_file_path` | Loaded at startup and updated as streaming progresses | Missing or invalid content loads as zero; write failures are logged |
| Rotated archive | Gzip file named `openframe.log.gz` beside the active log | Replaced on each successful rotation | Existing archive removal errors are ignored; later archive errors abort rotation |
| In-memory offset | Mutable `u64` supplied to `rotate_if_ready` | Updated by the caller and reset after successful rotation | Not changed when rotation fails |

## Safety and Failure Semantics

### Data-preservation boundary

The offset is reset only after compression and truncation complete. If compression fails, the active file remains available and the caller's offset is preserved, allowing a later attempt to retry without declaring the unarchived data consumed.

### Existing archive replacement

Only one archive name is retained. If `openframe.log.gz` already exists, the implementation attempts to remove it before creating the replacement. This is simple and bounded, but it does not provide multi-generation retention such as numbered archives or timestamped history.

### Missing files and directories

A missing active log is treated as “not ready” because metadata lookup fails. The module does not create parent directories. The caller or the broader logging initialization must establish the directory structure and active log path.

### Memory usage

Rotation reads the entire active log into memory before compression. At the configured threshold, this is approximately 10 MiB or more if the file grows between the metadata check and the read. Deployments with unusually large files or tight memory budgets should account for this behavior.

### Concurrency assumptions

The implementation does not acquire a file lock and does not re-check the file size after reading. It assumes that the caller coordinates rotation with log writing and streaming. Concurrent writes can create a race between the initial metadata check, the full-file read, and truncation.

## Operational Guidance

- Call `load_offset` when initializing the log-streaming state.
- Persist updated offsets with `save_offset` as the surrounding streaming workflow advances.
- Call `rotate_if_ready` after streaming progress changes or from the client’s periodic maintenance path.
- Keep the active log and offset file in writable locations.
- Monitor error-level messages containing `Failed to rotate log file` and `Failed to save log offset`.
- Treat `openframe.log.gz` as the latest archive, not as a historical archive set.
- Ensure the streaming offset is measured in bytes against the same active file that the manager reads.

## Example Integration Pattern

The module does not expose a standalone command-line interface. A surrounding service can integrate it using the following conceptual sequence:

```rust
let manager = LogRotationManager::new(log_path, offset_path);
let mut offset = manager.load_offset();

// The surrounding logging pipeline reads and ships data, then advances offset.
manager.save_offset(offset);
manager.rotate_if_ready(&mut offset);
```

The example illustrates ownership and ordering rather than a complete client loop. The actual client is responsible for reading log data, shipping it, advancing the offset, and scheduling checks.

## Design Trade-Offs

| Decision | Benefit | Consequence |
| --- | --- | --- |
| Rotate only after the stream reaches end-of-file | Avoids deleting unshipped log data | A stalled stream can allow the file to exceed the nominal threshold |
| Store the offset as plain text | Easy to inspect and recover | Corruption is silently converted to zero |
| Replace one fixed archive | Predictable disk usage | Older rotated logs are discarded |
| Read all contents before compression | Straightforward implementation and atomic success boundary | Memory usage scales with the active file size |
| Log errors without returning them from public methods | Keeps callers simple | Callers cannot programmatically react to persistence or rotation failures |

## Related Runtime Concerns

Logging Rotation is one part of the OpenFrame client’s logging path. The logging source determines how files are read, the logging parser interprets entries, and shipping or streaming components deliver batches and advance progress. Those components are intentionally not duplicated here because this module only owns the lifecycle transition from a fully consumed active file to a compressed archive.

For implementation details, refer to the verified OpenFrame OSS Library source file linked at the start of this document.
