# Utils Fs

## Overview

The Utils Fs module provides defensive filesystem primitives for the OpenFrame client. It is implemented in the upstream OpenFrame OSS Library and consumed at runtime by the client bundled with OpenFrame OSS Tenant. Its responsibilities are deliberately narrow:

- Write bytes safely through a same-directory temporary file and an atomic replacement.
- Read JSON files while distinguishing missing, valid, and corrupt state.
- Quarantine malformed JSON without exposing file contents in diagnostic messages.
- Preserve platform-specific behavior for Unix and Windows filesystem semantics.

The module is part of the `openframe_agent_lib` client artifact. The pinned dependency recorded for OpenFrame OSS Tenant is `openframe_agent_lib` version `v0.0.5`.

Source implementation: [OpenFrame OSS Library `fs.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/fs.rs).

## Architectural Role

Utils Fs sits below client services that persist configuration, state, credentials, update metadata, and other JSON-backed records. It does not own a database or a long-running process. Instead, it establishes filesystem safety and recovery behavior used by higher-level services.

```mermaid
flowchart LR
    Services["OpenFrame Client Services"] --> JsonApi["JSON Read APIs"]
    Services --> WriteApi["Atomic Write API"]
    JsonApi --> Parser["JSON Parser"]
    Parser --> Outcome["Parsed, Missing, or Corrupt"]
    WriteApi --> Temp["Same-Directory Temporary File"]
    Temp --> Sync["Flush and Sync"]
    Sync --> Replace["Atomic Replacement"]
    Replace --> State["Persistent Client State"]
    Outcome --> Recovery["Service Recovery Decision"]
    Corrupt["Malformed JSON"] --> Quarantine["Corrupt Sidecar"]
    Parser --> Corrupt
```

The module is intentionally independent of OpenFrame API, gateway, authorization, and service-layer protocols. Those layers decide what a persisted value means; Utils Fs decides how the value is safely written and how damaged state is reported.

## Core Components

### `atomic_write`

`atomic_write(path, contents)` writes byte content to `path` without allowing readers to observe a partially written file.

The operation is implemented as follows:

1. Resolve the destination parent directory and create it when necessary.
2. Create a temporary file in the destination directory.
3. Write the complete byte sequence to the temporary file.
4. On Unix, change the temporary file mode from the temporary-file default of `0o600` to `0o644`, matching the stated readability behavior of a normal filesystem write.
5. Call `sync_all` before replacement so a successful rename does not leave a newly named file with missing or zero-filled data after a power loss.
6. Persist the temporary file over the destination path.
7. On Windows, retry replacement when the target is briefly held by another process.

A same-directory temporary file is important because replacement within one filesystem can be atomic, while a temporary file in another filesystem could require a non-atomic copy.

```mermaid
sequenceDiagram
    participant Caller
    participant Fs as Utils Fs
    participant Temp as Temporary File
    participant Target as Destination
    Caller->>Fs: atomic_write(path, bytes)
    Fs->>Fs: Create parent directory
    Fs->>Temp: Create temp file in destination directory
    Fs->>Temp: Write all bytes
    Fs->>Temp: Sync file contents
    Fs->>Target: Atomically replace destination
    Target-->>Caller: Success or contextual error
```

On Windows, a replacement can fail because antivirus software, backup software, or another process temporarily holds the destination. The platform-specific `held_target` helper recognizes sharing and access-denied errors, then retries with delays of 100, 200, 400, 800, and 1,600 milliseconds. If replacement still fails, it reports the locking processes when possible and attempts to remove the temporary file.

### `JsonFile<T>`

`JsonFile<T>` is the result type for tolerant JSON reads:

- `Missing`: the path does not exist.
- `Parsed(T)`: the file exists and deserializes successfully.
- `Corrupt`: the file exists but cannot be parsed. The module attempts to move it aside first.

The `parsed` method converts only `Parsed(T)` into `Some(T)`. Both `Missing` and `Corrupt` become `None`, which is useful for services whose recovery behavior is to recreate state from defaults or from a remote source.

This type keeps absence and corruption distinguishable until the caller explicitly chooses to collapse them.

### `CorruptJson`

`CorruptJson` is the structured error produced when JSON parsing fails through `read_json` or the internal parser. Its diagnostic representation includes:

- The path.
- The JSON error classification.
- The line and column of the parsing failure.
- The byte size.
- Whether the file consists entirely of zero bytes.

It does not include the file contents. This is important because JSON files handled by the client can contain credentials, tokens, identifiers, or other sensitive state.

### `read_json`

`read_json<T>(path)` is the strict read path:

- Returns `Ok(None)` when the file is absent.
- Returns `Ok(Some(value))` when the file parses.
- Returns `Err(CorruptJson)` when parsing fails.
- Returns a contextual filesystem error for failures other than a missing file.

The original malformed file remains in place. This behavior is appropriate when the caller needs the failure to remain visible or wants to decide independently how to recover.

### `read_json_or_quarantine`

`read_json_or_quarantine<T>(path)` is the recovery-oriented read path. It reads the file and delegates parsing to `parse_json_or_quarantine`:

- Missing files return `JsonFile::Missing`.
- Valid files return `JsonFile::Parsed(value)`.
- Invalid files return `JsonFile::Corrupt` after an attempted quarantine.

The function itself returns an `anyhow::Result` only for filesystem failures that prevent reading. A JSON syntax or deserialization failure is represented as a `JsonFile::Corrupt` outcome rather than propagated as a normal read error.

### `parse_json_or_quarantine`

`parse_json_or_quarantine(path, bytes)` parses already-read bytes and handles malformed content. When parsing fails, the source is renamed to a sidecar path formed by appending `.corrupt` to the filename. For example, a file named `state.json` is quarantined as `state.json.corrupt`.

The function logs:

- The original path.
- The file size.
- Whether all bytes were zero.
- The quarantine path when the rename succeeds.
- The parser error classification and position.

When the rename fails, the function still returns `JsonFile::Corrupt` and logs the rename failure. This means callers can start fresh even when the damaged file could not be moved aside, while operators retain a diagnostic signal.

### `parsed`

`parsed(self)` is a convenience conversion on `JsonFile<T>`. It is not a second read or recovery operation. It consumes the result and returns the contained value only for `JsonFile::Parsed`.

## Read And Recovery Flow

```mermaid
flowchart TD
    Start["Request JSON Read"] --> Read["Read File Bytes"]
    Read --> Missing{{"File Missing?"}}
    Missing -->|"Yes"| MissingResult["Return Missing"]
    Missing -->|"No"| Decode["Deserialize JSON"]
    Decode --> Valid{{"Parse Successful?"}}
    Valid -->|"Yes"| Parsed["Return Parsed Value"]
    Valid -->|"No, strict path"| Error["Return CorruptJson Error"]
    Valid -->|"No, quarantine path"| Rename["Rename to .corrupt"]
    Rename --> Corrupt["Return Corrupt"]
```

The strict and recovery-oriented APIs share the same byte-reading and parsing model. Their difference is the policy applied after a parse failure:

| API | Missing file | Valid JSON | Invalid JSON |
| --- | --- | --- | --- |
| `read_json` | `Ok(None)` | `Ok(Some(value))` | `Err(CorruptJson)` |
| `read_json_or_quarantine` | `JsonFile::Missing` | `JsonFile::Parsed(value)` | `JsonFile::Corrupt` |

## Filesystem Safety Properties

### Atomic Replacement

The writer never writes directly to the destination. A reader therefore sees either the old complete file or the new complete file, rather than an intermediate prefix. The temporary file is created beside the destination so the final replacement remains a same-filesystem operation.

### Durability Before Rename

`sync_all` is called before the temporary file is persisted. This reduces the risk that the directory entry points to a file whose content was not durably flushed before a crash or power interruption.

### Parent Directory Creation

`atomic_write` creates the destination parent directory before creating the temporary file. A missing directory is therefore part of normal setup rather than a separate prerequisite for callers.

### Permission Handling

On Unix, the temporary file starts with restrictive temporary-file permissions and is changed to `0o644` before replacement. The code does not apply this Unix-specific permission operation on Windows.

### Windows Held-File Recovery

Windows file-sharing rules can prevent a direct replacement even when the destination is otherwise valid. The retry helper gives short-lived holders time to release the file and emits holder information when the retry budget is exhausted.

### Diagnostic Privacy

Corruption diagnostics report metadata and parser location, not raw file bytes. This allows logs to support troubleshooting without copying persisted secrets into log output.

## Supporting Internal Helpers

The source file also contains internal helpers that support the public behavior:

- `read_bytes` maps a not-found filesystem error to `None` and adds path context to other read failures.
- `parse_json` converts a `serde_json` parsing failure into `CorruptJson` and records size and all-zero metadata.
- `quarantine_path` constructs the `.corrupt` sibling path.
- `open_regular_file` opens a file for reading only when it is a regular file. On Unix it rejects symlink traversal and files with more than one hard link; on Windows it opens with a reparse-point flag, though the hard-link count is not checked.

`open_regular_file` is not listed among the module's core exported components, but it documents an additional defense available within the source against user-writable paths redirecting file access elsewhere.

## Usage Guidance

Use `atomic_write` for state that may be read concurrently or must not be observed half-written. Serialize the value before calling it, and treat its returned error as a failed persistence operation.

Use `read_json` when corruption should remain an explicit error and the caller needs to decide whether to alert, retry, or stop.

Use `read_json_or_quarantine` when a malformed local file should not prevent the client from recreating state. Inspect `JsonFile::Corrupt` separately when telemetry or user-facing diagnostics need to distinguish corruption from a first run.

Use `JsonFile::parsed` only when missing and corrupt state are intentionally equivalent for the caller. Keeping the full enum until the recovery decision is made preserves useful operational information.

## Failure Modes And Recovery

| Failure | Behavior | Caller Consideration |
| --- | --- | --- |
| Destination parent is unavailable | `atomic_write` returns a contextual error | Do not treat the write as committed |
| Temporary file cannot be created | Returns an error naming the parent directory | Check permissions and filesystem availability |
| Bytes cannot be written or synced | Returns the underlying error | The previous destination remains in place when replacement has not occurred |
| Destination is briefly held on Windows | Replacement is retried | The caller blocks for the bounded retry period |
| Destination remains held on Windows | Logs holder details when available and returns an error | Preserve or retry at a higher level as appropriate |
| JSON file is absent | Returns `None` or `Missing` | Initialize defaults or request remote state |
| JSON is malformed | Returns `CorruptJson` or quarantines and returns `Corrupt` | Decide whether to recreate state and report the incident |
| Quarantine rename fails | Logs the failure and returns `Corrupt` | A later write may still replace the original path |

## Integration Boundaries

Utils Fs is a lower-level utility used by the OpenFrame client artifact supplied by the OpenFrame OSS Library. It does not define the client configuration schema, authentication protocol, NATS subjects, update workflow, or service lifecycle. Those concerns belong to the higher-level client components that call these primitives.

The module's main integration boundary is therefore a path and serialized byte representation:

```mermaid
flowchart LR
    Model["Client State Model"] --> Serialize["Serialize to JSON Bytes"]
    Serialize --> Atomic["atomic_write"]
    Atomic --> Disk["Complete JSON File"]
    Disk --> Read["read_json or read_json_or_quarantine"]
    Read --> Deserialize["Deserialize to Client State Model"]
    Read --> Recovery["Missing or Corrupt Recovery"]
```

## Source And Ownership

- **Runtime consumer:** OpenFrame client in OpenFrame OSS Tenant.
- **Library source:** OpenFrame OSS Library.
- **Artifact:** `openframe_agent_lib`.
- **Pinned version:** `v0.0.5`.
- **Implementation file:** `clients/openframe-client/src/utils/fs.rs`.
- **Primary dependencies visible in the implementation:** Rust standard filesystem and I/O APIs, `anyhow`, `serde`, `serde_json`, `tempfile`, and `tracing`.

The source link above points to the verified upstream implementation used to assemble this module; it is not duplicated in the tenant repository.
