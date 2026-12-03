# Logging Rotation

The Logging Rotation module controls bounded growth of the OpenFrame client log file. It tracks how much of the active log has been consumed, waits until the complete file has been streamed, and then replaces the active file with a gzip-compressed archive before truncating the active file for reuse.

The module is implemented in the OpenFrame OSS Library Rust client and is consumed at runtime by the OpenFrame client in this repository. Its implementation is provided by the `openframe_agent_lib` artifact, version `0.0.5`.

## Purpose And Scope

Logging Rotation has three responsibilities:

- Store the paths for the active log and its persisted stream offset.
- Persist and restore the byte offset used by the log-shipping path.
- Rotate the active log only when it has reached the 10 MiB threshold and all bytes have been streamed.

The module does not parse log records, publish log batches, establish a NATS connection, or decide which log source to read. Those concerns belong to the surrounding logging pipeline. Logging Rotation receives the current offset from that pipeline and exposes a small state-management and rotation API.

## Source And Ownership

The implementation is defined in [`log_rotation.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_rotation.rs) in the OpenFrame OSS Library. The relevant implementation type and methods are:

- `LogRotationManager`
- `LogRotationManager::new`
- `LogRotationManager::load_offset`
- `LogRotationManager::save_offset`
- `LogRotationManager::rotate_if_ready`

The source file also contains the private `rotate` operation, which performs compression and truncation.

## Architecture Overview

Logging Rotation sits between the active log file and the client’s log-streaming workflow. The manager owns file paths, while the caller owns the mutable in-memory offset and supplies it when checking whether rotation is safe.

```mermaid
flowchart LR
    ClientLogging["OpenFrame Client Logging"] --> Rotation["LogRotationManager"]
    Rotation --> ActiveLog["Active Log File"]
    Rotation --> OffsetFile["Persisted Offset File"]
    Rotation --> Archive["Compressed Archive"]
    Streamer["Log Streaming Workflow"] --> Rotation
    Streamer -->|"updates current offset"| Rotation
```

The module is part of the `openframe-client-core` logging area. The supplied module tree places it alongside the logging parser, logging source, logging shipping, NATS streaming, metrics, and core logging modules. Those neighboring modules provide the broader pipeline context, but the implementation supplied for this page only establishes the file-rotation behavior described here.

## Core Components

### `LogRotationManager`

`LogRotationManager` is the state holder for rotation paths. It contains:

- `log_file_path`: the path of the active log file.
- `offset_file_path`: the path of the file containing the last persisted byte offset.

The manager does not store the current offset internally. Instead, `rotate_if_ready` accepts a mutable `u64`, allowing the streaming workflow to keep its in-memory position synchronized with the manager’s rotation decision.

### `new`

`new(log_file_path, offset_file_path)` constructs a manager from two `PathBuf` values. Construction does not create either file and does not validate that the paths exist.

### `load_offset`

`load_offset()` reads the offset file as text and parses the trimmed contents as an unsigned 64-bit integer. It returns zero when:

- The offset file cannot be read.
- The contents are not a valid `u64`.
- The file contains only whitespace or otherwise fails parsing.

This makes a missing or malformed offset recoverable, but it also means the caller cannot distinguish a fresh offset from a corrupted or inaccessible offset using the return value alone.

### `save_offset`

`save_offset(offset)` writes the decimal representation of the offset to the configured offset path. Write failures are logged through `tracing::error!` and are not returned to the caller.

The write is direct rather than an explicit temporary-file-and-rename sequence. Callers should therefore treat persistence as best effort and rely on the next startup’s fallback behavior if the write fails.

### `rotate_if_ready`

`rotate_if_ready(current_offset)` is the public rotation gate. It performs these checks:

1. Read the active log metadata.
2. Return immediately if metadata cannot be read.
3. Require `current_offset` to be at least the current file size.
4. Require the file size to be at least 10 MiB.
5. Compress the entire active file to `openframe.log.gz`.
6. Truncate the active file.
7. Reset the caller’s offset to zero.
8. Persist zero to the offset file.

If rotation fails, the method logs the error and leaves the caller’s offset unchanged. This prevents the in-memory stream position from being reset when the archive or truncation operation did not complete successfully.

## Rotation Policy

The policy is intentionally conservative. A file is rotated only when both conditions are true:

- The active file is at least 10 MiB, where 10 MiB is `10 * 1024 * 1024` bytes.
- The current offset is greater than or equal to the file size, indicating that the streaming workflow has consumed the complete file as observed by the rotation check.

The offset comparison prevents rotation from discarding data that has not yet been streamed. The size threshold prevents frequent archive creation for small files.

```mermaid
flowchart TD
    Start["Rotation Check"] --> Metadata["Read Active Log Metadata"]
    Metadata -->|"read fails"| Return["Return Without Changes"]
    Metadata -->|"read succeeds"| Complete{{"Offset At Or Beyond File Size?"}}
    Complete -->|"no"| Wait["Keep Active File"]
    Complete -->|"yes"| Size{{"File Size At Least 10 MiB?"}}
    Size -->|"no"| Wait
    Size -->|"yes"| Compress["Compress Full Log"]
    Compress -->|"fails"| Error["Log Error, Preserve Offset"]
    Compress -->|"succeeds"| Truncate["Truncate Active Log"]
    Truncate --> Reset["Reset Offset To Zero"]
    Reset --> Persist["Persist Zero Offset"]
```

## Data Flow

The active log is read as raw bytes during rotation. The bytes are written to a gzip encoder using the default `flate2` compression level. The resulting archive is written beside the active log under the fixed name `openframe.log.gz`.

Before writing the new archive, an existing archive with that name is removed. The active log is then recreated with `File::create`, which truncates it to zero length. The implementation does not retain multiple generations of archives; each successful rotation replaces the previous archive.

```mermaid
sequenceDiagram
    participant Streamer as Log Streaming Workflow
    participant Manager as LogRotationManager
    participant Log as Active Log
    participant Offset as Offset File
    participant Archive as Gzip Archive
    Streamer->>Manager: load_offset()
    Manager->>Offset: read persisted decimal offset
    Offset-->>Manager: offset or fallback zero
    Streamer->>Manager: rotate_if_ready(current_offset)
    Manager->>Log: read metadata
    Manager->>Log: read complete file bytes
    Manager->>Archive: write openframe.log.gz
    Manager->>Log: truncate active file
    Manager->>Offset: save_offset(0)
    Manager-->>Streamer: current offset reset to zero
```

## Archive Handling

The archive name is fixed to `openframe.log.gz` and is placed in the parent directory of the active log. If the active log has no parent path, the implementation uses the current directory as the archive directory.

Archive handling has the following characteristics:

- The archive is gzip-compressed.
- The archive contains the complete active file as read during rotation.
- A previous archive with the same name is deleted before the new archive is created.
- Only one archive generation is retained.
- Archive creation and active-file truncation are part of one sequential operation, but the implementation does not provide a transactional rollback if a later filesystem step fails.

## State And Failure Behavior

| Operation | Success Behavior | Failure Behavior |
| --- | --- | --- |
| Read active log metadata | Supplies the current file size | Returns from `rotate_if_ready` without changing state |
| Read offset | Returns parsed persisted offset | Returns zero |
| Write offset | Persists decimal offset text | Logs an error and continues |
| Remove old archive | Removes the previous archive | The removal error is ignored |
| Read active log | Supplies bytes for compression | Rotation returns an error to the caller internally |
| Create and write archive | Produces `openframe.log.gz` | Rotation logs an error |
| Truncate active log | Starts a new empty active log | Rotation logs an error if truncation fails |
| Successful rotation | Resets in-memory and persisted offsets | Not applicable |

The public rotation method has no return value. Operational visibility is provided through tracing logs: informational messages describe rotation start and completion, while errors describe failed rotation or offset persistence.

## Process Invariants

The implementation relies on several practical invariants:

1. `current_offset` represents the streaming position for the active log at the time of the check.
2. Rotation is safe only when that position reaches the observed file size.
3. A successful rotation makes the active file logically begin at byte zero.
4. The persisted offset should be zero after a successful rotation.
5. A failed rotation must not reset the caller’s offset.
6. The archive path is derived from the active log directory, not from the offset-file directory.

Because the file can grow after metadata is read, the completeness check is an observation at a point in time rather than a filesystem lock or immutable snapshot. The surrounding streaming workflow should account for normal concurrent log writes.

## Integration Guidance

A typical integration sequence is:

1. Construct `LogRotationManager` with the active log path and offset path.
2. Load the persisted offset during startup.
3. Read and ship log data from the active file.
4. Update the in-memory offset as bytes are successfully handled.
5. Call `rotate_if_ready` after streaming work or at the workflow’s regular check interval.
6. Continue from offset zero after a successful rotation.

The manager should be invoked only after the streaming workflow has advanced its offset. Calling it before log shipping completes will correctly defer rotation because the offset is below the file size.

## Operational Considerations

### Disk Space

Rotation temporarily requires space for the compressed archive while the active file still exists. The exact requirement depends on compression ratio, but an operator should allow room for the active file, the archive, and filesystem overhead.

### Archive Retention

The module keeps only the newest archive. If longer retention, multiple generations, upload-before-delete behavior, or external archival is required, that policy must be implemented outside this module.

### Offset Durability

Offset persistence is best effort. A failed offset write is visible in logs but does not stop the client. On a later start, the manager falls back to zero, which can cause the surrounding streamer to reread data according to its own startup behavior.

### Permissions

The process must be able to read and truncate the active log, create or replace the gzip archive, and write the offset file. Permission and directory preparation are outside `LogRotationManager`.

## Security And Data Handling

The archive contains the same log contents as the active file, compressed but not encrypted. Access controls on the log directory therefore apply equally to the active file, offset file, and archive. Deployments should avoid placing these files in a directory accessible to untrusted users or processes.

The offset file contains only a numeric byte position. It is not a credential, checksum, or integrity marker.

## Testing Focus

Tests for this module should cover:

- Construction with independent active-log and offset paths.
- Missing offset file returning zero.
- Invalid offset text returning zero.
- Valid offset text being parsed correctly.
- Small files not rotating even when fully streamed.
- Large files not rotating while the offset is behind the file size.
- Large, fully streamed files producing a valid gzip archive.
- The active file being empty after successful rotation.
- The in-memory offset and persisted offset both being zero after success.
- Rotation failures preserving the in-memory offset.
- Existing archives being replaced rather than accumulated.
- Missing or inaccessible active logs being ignored by `rotate_if_ready`.

## Summary

Logging Rotation is a small, file-oriented safety boundary in the OpenFrame client’s logging pipeline. It combines a size threshold with a streaming-completion check, archives the complete active log as `openframe.log.gz`, truncates the active file, and resets the stream offset only after successful rotation. Its implementation is supplied by the OpenFrame OSS Library’s `openframe_agent_lib` artifact, while the client runtime supplies the paths and current streaming offset.
