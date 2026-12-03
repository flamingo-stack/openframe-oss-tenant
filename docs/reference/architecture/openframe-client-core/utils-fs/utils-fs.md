# Utils Fs

The Utils Fs module provides defensive filesystem primitives for the OpenFrame client. It combines atomic file replacement with tolerant JSON persistence, corruption quarantine, structured diagnostics, and platform-aware file safety checks.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is used by this repository's client applications. The documented source is [Utils Fs in the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/fs.rs).

## Purpose And Scope

Utils Fs addresses two recurring requirements in a long-running endpoint client:

- Persist small state files without exposing readers to partially written content.
- Recover from malformed or damaged JSON without silently treating every read failure as an empty state.

The public API separates strict reads from recovery-oriented reads:

- `read_json` returns an error when an existing file contains invalid JSON.
- `read_json_or_quarantine` converts an invalid file into a `JsonFile::Corrupt` result and attempts to move the original to a `.corrupt` path.

The module also contains internal helpers for regular-file validation and deterministic quarantine-path construction.

## Module Context

Utils Fs is a Rust utility module under the OpenFrame client portion of the OpenFrame OSS Library. In this repository, the client is consumed as the `openframe_agent_lib` Cargo artifact. The repository's ecosystem metadata pins the corresponding OpenFrame OSS Library dependencies at version `7.0.11`; the source link above identifies the exact implementation snapshot represented by the supplied component code.

```mermaid
flowchart LR
    ClientApp["OpenFrame Client Application"] --> FsModule["Utils Fs"]
    FsModule --> Atomic["Atomic File Replacement"]
    FsModule --> JsonRead["JSON Read And Parse"]
    FsModule --> Quarantine["Corruption Quarantine"]
    FsModule --> FileSafety["Regular File Validation"]
    Atomic --> Disk["Client State Files"]
    JsonRead --> Disk
    Quarantine --> Disk
```

## Architecture Overview

The module is intentionally small and layered:

1. `atomic_write` owns safe replacement of a target file.
2. `read_bytes` handles filesystem reads and distinguishes missing files from other I/O failures.
3. `parse_json` converts deserialization failures into `CorruptJson` diagnostics.
4. `read_json` exposes strict parsing.
5. `parse_json_or_quarantine` adds recovery behavior by renaming malformed files.
6. `JsonFile` gives callers an explicit three-state result: missing, corrupt, or parsed.
7. `open_regular_file` and `quarantine_path` provide lower-level safety and naming support.

```mermaid
flowchart TD
    WriteRequest["Write Request"] --> AtomicWrite["atomic_write"]
    AtomicWrite --> TempFile["Same Directory Temporary File"]
    TempFile --> Flush["Write And Sync"]
    Flush --> Replace["Atomic Persist Or Rename"]
    Replace --> TargetFile["Target File"]

    ReadRequest["Read Request"] --> StrictRead["read_json"]
    ReadRequest --> RecoveringRead["read_json_or_quarantine"]
    StrictRead --> ReadBytes["read_bytes"]
    RecoveringRead --> ReadBytes
    ReadBytes --> Parse["parse_json"]
    Parse --> Valid["Parsed Value"]
    Parse --> Invalid["CorruptJson"]
    Invalid --> StrictError["Return Error"]
    Invalid --> QuarantineFile["Rename To .corrupt"]
    QuarantineFile --> FreshStart["Return JsonFile::Corrupt"]
```

## Core Data Types

### `JsonFile<T>`

`JsonFile<T>` represents the outcome of a recovery-oriented JSON read:

| Variant | Meaning | Typical caller action |
| --- | --- | --- |
| `Missing` | The path did not exist. | Initialize default state or defer creation. |
| `Corrupt` | The file existed but could not be parsed, and the module attempted to quarantine it. | Start with fresh state and retain the quarantined file for diagnosis. |
| `Parsed(T)` | The file was read and deserialized successfully. | Use the returned value. |

The `parsed(self)` method intentionally collapses `Missing` and `Corrupt` to `None`, while preserving successful values as `Some(T)`. Callers that need to distinguish recovery from absence should match on the enum before calling `parsed`.

### `CorruptJson`

`CorruptJson` is the strict-read error for malformed JSON. Its diagnostic records:

- The affected path.
- The byte size of the input.
- Whether the input was non-empty and entirely zero bytes.
- The `serde_json` error classification and location.

The error message reports the parse category, line, and column, but does not include file contents. This makes it suitable for logs where persisted state may contain sensitive data.

## Atomic Write Behavior

`atomic_write(path, contents)` follows a same-directory temporary-file strategy:

1. Resolve the target's parent directory. A path without a parent is rejected.
2. Create the parent directory tree if necessary.
3. Create a `NamedTempFile` in the target directory.
4. Write the supplied bytes to the temporary file.
5. On Unix, change the temporary file mode from `0o600` to `0o644`, matching the documented behavior of ordinary file writes.
6. Call `sync_all` before replacement so the written bytes are flushed before the name change.
7. Persist the temporary file over the target path.
8. On Windows, retry replacement through the `held_target` path when the target is temporarily held by another process.

Keeping the temporary file in the same directory is important because replacement then uses the same filesystem boundary. A reader sees either the old complete file or the new complete file rather than an intermediate byte sequence.

```mermaid
sequenceDiagram
    participant Caller
    participant Fs as Utils Fs
    participant Temp as Temporary File
    participant Disk
    Caller->>Fs: atomic_write(path, contents)
    Fs->>Disk: create parent directory
    Fs->>Temp: create in target directory
    Fs->>Temp: write bytes
    Fs->>Temp: sync_all
    Fs->>Disk: persist temporary file over target
    alt Windows target is held
        Fs->>Disk: retry rename with bounded delays
    else Replacement succeeds
        Fs-->>Caller: success
    end
    Fs-->>Caller: result
```

### Windows Replacement Recovery

The Windows-specific helper recognizes sharing-related errors with raw error codes `5` and `32`. It converts the temporary file into a persistent temporary path and retries `std::fs::rename` with delays of 100, 200, 400, 800, and 1,600 milliseconds. If all attempts fail, it logs the target and temporary-file holders when that information can be obtained, then attempts to remove the temporary file.

This recovery is bounded. It prevents a transient antivirus or backup-agent lock from immediately breaking persistence while still returning an error when the target remains unavailable.

## JSON Read Modes

### Strict Reads With `read_json`

`read_json<T>` returns:

- `Ok(Some(value))` when the file exists and deserializes into `T`.
- `Ok(None)` when the file does not exist.
- An error when the file cannot be read for another reason or when its JSON is malformed.

This mode is appropriate when malformed state should stop the current operation and be handled by the caller.

### Recovery Reads With `read_json_or_quarantine`

`read_json_or_quarantine<T>` returns:

- `JsonFile::Missing` when the path is absent.
- `JsonFile::Parsed(value)` when deserialization succeeds.
- `JsonFile::Corrupt` when parsing fails, after attempting to rename the original file.

The original file is renamed to the target filename with `.corrupt` appended. For example, `state.json` becomes `state.json.corrupt`. If the rename fails, the module still returns `JsonFile::Corrupt` and logs that the file could not be moved aside.

```mermaid
flowchart TD
    Start["Read JSON File"] --> Exists{{"File Exists?"}}
    Exists -->|"No"| Missing["JsonFile::Missing"]
    Exists -->|"Yes"| ParseJson["Deserialize JSON"]
    ParseJson -->|"Success"| Parsed["JsonFile::Parsed"]
    ParseJson -->|"Failure"| Rename["Attempt .corrupt Rename"]
    Rename --> Corrupt["JsonFile::Corrupt"]
```

## Corruption Handling And Diagnostics

Parsing is centralized in `parse_json`, which maps `serde_json::from_slice` failures to `CorruptJson`. The module captures metadata before returning the error, including whether the file is all zero bytes. That signal helps identify interrupted or damaged persistence without logging the file payload.

`parse_json_or_quarantine` logs the corruption with:

- The path.
- The input size.
- The all-zero indicator.
- The quarantine destination when the rename succeeds.
- The parser error supplied by `serde_json`.

The log uses a warning level because the client can continue with fresh state, but the event is still operationally significant.

## File Safety Helpers

### `open_regular_file`

`open_regular_file` is an internal, read-only opening helper for paths that must resolve to an actual regular file. It uses platform-specific flags to reduce link-following risks:

- Unix uses `O_NOFOLLOW` and `O_NONBLOCK`, then requires a single hard link.
- Windows opens with `FILE_FLAG_OPEN_REPARSE_POINT`; the hard-link count is not checked because the standard library does not expose a stable API for it.
- Both platforms verify that the resulting metadata identifies a regular file.

A path that resolves to a non-file or, on Unix, to a file with more than one hard link is rejected with `InvalidInput`. This protects service reads from user-writable paths that could redirect access elsewhere.

### `quarantine_path`

`quarantine_path` preserves the original filename and appends `.corrupt` to it in the same directory. If a filename cannot be extracted, it starts with the platform's default empty filename representation before appending the suffix.

## Error And State Semantics

The module distinguishes absence, corruption, and operational failure:

| Condition | Strict API | Recovery API |
| --- | --- | --- |
| File missing | `Ok(None)` | `JsonFile::Missing` |
| Valid JSON | `Ok(Some(value))` | `JsonFile::Parsed(value)` |
| Invalid JSON | `Err(CorruptJson)` | `JsonFile::Corrupt` |
| Permission or other read failure | `Err(...)` | `Err(...)` |
| Failed quarantine rename | Not applicable | `JsonFile::Corrupt`, with warning log |
| Failed atomic replacement | `Err(...)` | Not applicable |

A failed quarantine rename does not become a successful parse or a missing-file result. The caller is told that recovery mode should start fresh, while the warning preserves visibility into the fact that the malformed file remains in place.

## Integration Flow

The intended persistence pattern is to use recovery reads during startup and atomic writes when state changes. This allows a client service to recover from malformed state while ensuring that future writes do not reproduce a partially written file.

```mermaid
flowchart LR
    Startup["Service Startup"] --> RecoverRead["read_json_or_quarantine"]
    RecoverRead --> Existing["Use Existing State"]
    RecoverRead --> Initialize["Initialize Fresh State"]
    Existing --> StateChange["State Change"]
    Initialize --> StateChange
    StateChange --> Serialize["Serialize JSON"]
    Serialize --> Atomic["atomic_write"]
    Atomic --> Durable["Complete State File"]
```

The module does not define a schema, default value, retry policy for reads, or application-specific migration. Those responsibilities remain with the service that owns the persisted data.

## Operational Considerations

- **Atomicity:** Use `atomic_write` for complete-file replacement rather than writing directly to a live state file.
- **Durability:** The temporary file is synchronized before replacement, reducing the chance of a renamed file containing incomplete data after power loss.
- **Permissions:** Unix writes are restored to mode `0o644`; callers should place sensitive data in an appropriately protected directory.
- **Corruption retention:** Quarantined files remain available for diagnosis instead of being deleted.
- **Privacy:** Corruption logs include metadata and parser location, not the file contents.
- **Cross-platform behavior:** Windows target-lock handling is bounded and reports remaining holders when possible.
- **Missing versus corrupt:** Use the full `JsonFile` value when initialization behavior or telemetry must distinguish a new installation from recovery after corruption.

## API Summary

| Component | Role |
| --- | --- |
| `atomic_write` | Persist bytes through a same-directory temporary file and atomic replacement. |
| `JsonFile<T>` | Represent missing, corrupt, or parsed JSON state. |
| `JsonFile::parsed` | Convert only the parsed variant into `Option<T>`. |
| `CorruptJson` | Describe malformed JSON without exposing its contents. |
| `read_json` | Strictly read and deserialize JSON. |
| `read_json_or_quarantine` | Read JSON and quarantine malformed files. |
| `parse_json_or_quarantine` | Apply quarantine behavior to already-read bytes. |
| `open_regular_file` | Safely open a regular file without following unsafe links. |
| `quarantine_path` | Derive the sibling `.corrupt` filename. |

## Source And Ownership

Utils Fs is implemented in the OpenFrame OSS Library rather than in this tenant repository. Runtime behavior is assembled through the client library consumed by this repository. Refer to the [verified upstream source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/fs.rs) for the exact Rust definitions and tests associated with the implementation.
