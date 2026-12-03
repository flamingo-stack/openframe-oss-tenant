# Logging Log Rotation

The Logging Log Rotation module manages bounded growth of the OpenFrame client log file. It tracks how much of the active log has been consumed, waits until that content has been streamed, and then compresses the complete file into a gzip archive before truncating the active file.

The module is implemented in the `openframe_agent_lib` client library and runs as part of the `openframe-client` process. Its implementation is provided by [`log_rotation.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_rotation.rs).

## Purpose and Scope

Logging Log Rotation has three responsibilities:

1. Persist and restore the current read offset for the active log file.
2. Decide whether rotation is safe and necessary.
3. Replace the active log contents with a gzip archive and reset the stream offset.

The module is deliberately focused on file lifecycle management. Log parsing, source tracking, metrics, and log shipping are separate concerns represented elsewhere in the client module tree, including Logging Log Parser, Logging Log Source, Logging Metrics, Logging Core, Logging Nats Streaming, and Logging Shipping.

## Position in the Client Logging Architecture

Logging Log Rotation sits between the active log file and the components that consume or ship its contents. The consumer supplies the current offset, while the rotation manager owns the offset sidecar and archive operation.

```mermaid
flowchart LR
    LoggingCore["Logging Core"] --> ActiveLog["Active Log File"]
    ActiveLog --> LogSource["Logging Log Source"]
    LogSource --> LogParser["Logging Log Parser"]
    LogParser --> LogShipping["Logging Shipping"]
    LogStreaming["Logging Nats Streaming"] --> Offset["Current Stream Offset"]
    Offset --> Rotation["Logging Log Rotation"]
    ActiveLog --> Rotation
    Rotation --> Archive["openframe.log.gz"]
    Rotation --> ActiveLog
    Rotation --> Offset
```

The diagram describes the observable responsibilities of the surrounding modules, not an inferred call graph. The provided implementation exposes the rotation manager and its methods; it does not itself construct the parser, source registry, streaming connection, or shipper.

## Core Components

### `LogRotationManager`

`LogRotationManager` stores two paths:

- `log_file_path`: the active log file to inspect, read, and truncate.
- `offset_file_path`: a sidecar file containing the last persisted byte offset as decimal text.

The structure does not contain the current offset. The caller owns the mutable offset during processing and passes it to `rotate_if_ready`.

### `new`

`new(log_file_path, offset_file_path)` constructs a manager from the two paths. Construction does not create either file, validate the parent directory, or load the persisted offset.

### `load_offset`

`load_offset()` reads the offset sidecar and returns its parsed unsigned integer value. It returns `0` when:

- the sidecar cannot be read,
- the contents contain surrounding whitespace but no valid number after trimming,
- parsing the trimmed contents as `u64` fails, or
- the file is absent.

This forgiving behavior lets a client start from the beginning when offset state is unavailable or malformed.

### `save_offset`

`save_offset(offset)` writes the decimal representation of the offset to the sidecar path. Write failures are logged through the tracing error channel and are not returned to the caller.

The write is direct rather than explicitly atomic. The implementation does not create parent directories or retain a backup of the previous value.

### `rotate_if_ready`

`rotate_if_ready(current_offset)` is the public decision and execution entry point. It first obtains the active log file size from filesystem metadata. If metadata cannot be read, it returns without changing the offset or creating an archive.

Rotation occurs only when both conditions are true:

- `current_offset >= file_size`, meaning the caller has consumed at least the current end of the file.
- `file_size >= 10 MiB`, the module's fixed maximum-size threshold.

When the conditions are met, the manager compresses the active file, truncates it, sets the caller's offset to `0`, and persists `0` to the sidecar. If rotation fails, the caller's offset is left unchanged and the failure is logged.

### Private `rotate`

The private rotation operation performs the file transformation:

1. Resolve the archive path in the active log file's parent directory.
2. Delete an existing archive named `openframe.log.gz`, ignoring a deletion error.
3. Read the entire active log into memory.
4. Create the archive file.
5. Write the contents through a default-compression `GzEncoder`.
6. Finish the gzip stream.
7. Re-create the active log file, truncating it to zero bytes.

The archive name is fixed and only one archive is retained by this implementation.

## Rotation Decision Flow

```mermaid
flowchart TD
    Start["rotate_if_ready called"] --> Stat["Read active log metadata"]
    Stat -->|"Metadata unavailable"| Return["Return without changes"]
    Stat -->|"Metadata available"| SizeCheck{{"File is at least 10 MiB?"}}
    SizeCheck -->|"No"| Wait["Keep writing and streaming"]
    SizeCheck -->|"Yes"| OffsetCheck{{"Current offset reaches file size?"}}
    OffsetCheck -->|"No"| Wait
    OffsetCheck -->|"Yes"| Compress["Compress active contents"]
    Compress -->|"Failure"| LogFailure["Log error and preserve offset"]
    Compress -->|"Success"| Truncate["Truncate active log"]
    Truncate --> Reset["Set offset to zero"]
    Reset --> Persist["Save zero to sidecar"]
    Persist --> Complete["Rotation complete"]
```

The threshold check happens before the offset check in the implementation, but both checks must pass before rotation starts.

## End-to-End Data Flow

The normal lifecycle uses a sidecar offset to coordinate streaming progress with file maintenance:

```mermaid
sequenceDiagram
    participant Client as Client Logging Runtime
    participant Manager as Log Rotation Manager
    participant Log as Active Log File
    participant State as Offset Sidecar
    participant Archive as Gzip Archive

    Client->>Manager: load_offset()
    Manager->>State: Read decimal offset
    State-->>Manager: Offset or zero fallback
    Manager-->>Client: Starting offset
    Client->>Log: Read and stream new bytes
    Client->>Manager: rotate_if_ready(current_offset)
    Manager->>Log: Inspect file size
    alt Log is small or has unstreamed bytes
        Manager-->>Client: Keep active file and offset
    else Log is full and fully streamed
        Manager->>Archive: Replace openframe.log.gz
        Manager->>Log: Read, compress, and truncate
        Manager->>State: Save zero offset
        Manager-->>Client: Reset in-memory offset to zero
    end
```

The sequence shows the intended coordination. The manager itself does not stream log records or advance the offset; those operations belong to the caller and the surrounding logging pipeline.

## State and Invariants

### Offset State

The offset is a byte-oriented `u64` value. The implementation treats it as an opaque position supplied by the caller and does not verify that it points to a valid log-line boundary.

After a successful rotation:

- the active log is recreated at zero length,
- the in-memory offset passed to `rotate_if_ready` is `0`, and
- the sidecar is requested to contain `0`.

If saving the reset offset fails, the in-memory offset still remains `0`, but a subsequent process start may recover an older or missing value from disk.

### Safety Condition

The `current_offset >= file_size` condition prevents rotation while the caller still has unstreamed bytes according to its offset. An offset greater than the current file size also satisfies the condition, which is useful when the active file has been truncated or otherwise changed outside this manager.

### Archive Retention

The archive path is always `<active-log-parent>/openframe.log.gz`. An existing archive is removed before the new archive is written, so the module retains only the latest completed archive. There is no date suffix, sequence number, or multi-generation retention policy.

## Error Handling

The module uses tracing rather than returning operational errors from its public methods.

| Operation | Failure behavior |
| --- | --- |
| Read active log metadata | Return without changing state |
| Read offset sidecar | Treat the offset as `0` |
| Write offset sidecar | Log an error and continue |
| Remove existing archive | Ignore the removal error and continue with archive creation |
| Read active log during rotation | Abort rotation, log the error through `rotate_if_ready`, and preserve the caller offset |
| Create or write archive | Abort rotation, log the error, and preserve the caller offset |
| Truncate active log after archive creation | Propagate the filesystem error to `rotate_if_ready` and preserve the caller offset |

Because archive creation and active-file truncation are separate filesystem operations, an interrupted rotation can leave a partially written archive or a completed archive with an active file that was not yet truncated. Recovery behavior for such intermediate states is not implemented in this module.

## Configuration and Constants

The implementation uses compile-time constants rather than runtime configuration:

| Constant | Value | Meaning |
| --- | --- | --- |
| `MAX_LOG_FILE_SIZE` | `10 * 1024 * 1024` bytes | Minimum active-log size required for rotation |
| `ARCHIVED_LOG_NAME` | `openframe.log.gz` | Archive filename in the active log directory |

The compression mode is `flate2::Compression::default()`. No compression level, archive directory, maximum archive count, or threshold override is exposed by the current API.

## Operational Considerations

### Memory Use

Rotation reads the complete active log into a `Vec<u8>` through `fs::read` before compression. At the minimum threshold, this means a rotation requires memory for the complete log contents in addition to gzip encoder buffers. The actual memory requirement can be larger than 10 MiB if the file grows between metadata inspection and the read.

### Concurrent Writers

The implementation does not show a file lock or coordinated writer pause. The surrounding logging runtime must ensure that writes do not invalidate the read-and-truncate sequence. If another process or thread writes concurrently, the archive boundary and reset offset can diverge from the streamer's view.

### Offset Persistence

Offset persistence is best-effort. Callers should treat a missing or invalid sidecar as a restart-from-zero signal and should ensure that the sidecar directory is writable before relying on durable progress.

### Archive Replacement

Since the existing archive is removed before the new archive is created, a failure after removal can leave no archive. This is a known consequence of the simple replacement strategy and should be considered when diagnosing missing rotated logs.

## API Summary

| Component | Role | Side effects |
| --- | --- | --- |
| `LogRotationManager::new` | Construct a manager | Stores paths only |
| `LogRotationManager::load_offset` | Restore stream position | Reads the sidecar |
| `LogRotationManager::save_offset` | Persist stream position | Writes the sidecar and logs failures |
| `LogRotationManager::rotate_if_ready` | Decide and perform rotation | May create an archive, truncate the active log, reset the caller offset, and persist zero |
| `LogRotationManager::rotate` | Execute the file transformation | Reads, replaces, compresses, and truncates files; private to the manager |

## Integration Boundaries

Logging Log Rotation depends on filesystem paths and tracing diagnostics. Its direct implementation dependencies are:

- Rust filesystem APIs for metadata, reads, writes, removal, and file creation.
- `flate2` for gzip encoding.
- `tracing` for informational and error events.

Its logical neighbors in the OpenFrame client are:

- **Logging Core**, which initializes logging and exposes the active log path.
- **Logging Log Source**, which models file-based log consumption and commit or rollback behavior.
- **Logging Log Parser**, which converts log lines into structured entries.
- **Logging Nats Streaming** and **Logging Shipping**, which can consume or transmit log data and therefore determine when an offset represents streamed content.
- **Logging Metrics**, which can provide observability for the wider logging pipeline, although no metric recording is performed directly by this implementation.

These boundaries should remain explicit: rotation determines when the file can be replaced, while the caller determines whether all relevant bytes have been consumed.

## Testing and Verification Guidance

Tests for this module should verify at least the following cases:

1. A missing active log returns without creating an archive.
2. A file smaller than 10 MiB is not rotated even when the offset reaches its size.
3. A large file with an offset below its size is not rotated.
4. A large file with an offset equal to or greater than its size is archived and truncated.
5. The archive is a readable gzip stream containing the original bytes.
6. A pre-existing `openframe.log.gz` is replaced on successful rotation.
7. A missing or malformed offset sidecar loads as zero.
8. A failed offset write does not make a successful file rotation fail.
9. An archive creation or read failure leaves the caller's offset unchanged.
10. The offset is reset in memory and on disk after successful rotation when persistence succeeds.

Tests should use temporary directories and isolated filenames so that archive replacement and sidecar behavior are deterministic.

## Source Reference

The implementation documented here is supplied by OpenFrame OSS Library at the pinned source revision shown below:

- [`clients/openframe-client/src/logging/log_rotation.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/log_rotation.rs)
