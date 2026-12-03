# Utils Fs

The Utils Fs module provides defensive, cross-platform filesystem helpers for the OpenFrame client. It focuses on two reliability-sensitive operations: writing files without exposing partially written content, and reading JSON state safely when files may be missing, truncated, or corrupted.

The module is implemented in the `openframe_agent_lib` client library and is consumed at runtime by the OpenFrame client distributed by OpenFrame OSS Tenant. Its source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/utils/fs.rs).

## Responsibilities

Utils Fs has four primary responsibilities:

- Create parent directories and persist file contents atomically.
- Preserve readable file permissions after creating a temporary file.
- Deserialize JSON while distinguishing missing files from malformed files.
- Quarantine malformed JSON and emit diagnostics without exposing file contents in error messages.

The module also contains internal filesystem-hardening helpers. These helpers open only regular files and reject symlink-based or, on Unix, multiply linked paths before a caller reads them.

## Architecture Overview

Utils Fs is a low-level utility layer. Higher-level client services use it for durable state, configuration, update, result, and diagnostic files, while the module itself does not know the schema of those files.

```mermaid
flowchart TD
    ClientService["OpenFrame client service"] --> FsApi["Utils Fs API"]
    FsApi --> AtomicWrite["atomic_write"]
    FsApi --> JsonRead["read_json"]
    FsApi --> QuarantineRead["read_json_or_quarantine"]
    AtomicWrite --> TempFile["Same-directory temporary file"]
    TempFile --> Rename["Atomic rename or replacement"]
    JsonRead --> Deserialize["Serde JSON deserialization"]
    QuarantineRead --> Deserialize
    Deserialize --> Parsed["Parsed value"]
    Deserialize --> Corrupt["CorruptJson diagnostics"]
    Corrupt --> Quarantine["Rename to .corrupt"]
```

## Public Components

### `atomic_write`

`atomic_write(path, contents)` writes bytes to `path` using a temporary file created in the destination directory. It creates missing parent directories, writes all bytes, synchronizes the temporary file, and then persists it over the target path.

The same-directory temporary file is important: it keeps the final rename on the same filesystem and prevents readers from observing a partially written target. On Unix, the temporary file's default restrictive mode is changed to `0o644`, matching the readability expected from a normal filesystem write. On Windows, a held target can be retried through the platform-specific replacement path.

The operation returns an error when the path has no parent, directory creation fails, writing fails, synchronization fails, or replacement cannot complete.

### `JsonFile<T>`

`JsonFile<T>` represents the outcome of a quarantine-aware JSON read:

- `Missing` means the path did not exist.
- `Parsed(T)` contains the deserialized value.
- `Corrupt` means the file could not be parsed. The module attempts to move it to a sibling path ending in `.corrupt`.

The `parsed(self)` method converts only `Parsed(T)` into `Some(T)`. Both `Missing` and `Corrupt` become `None`, which is useful for callers that can initialize fresh state in either case while still allowing callers to inspect the full enum when they need to distinguish the outcomes.

### `CorruptJson`

`CorruptJson` is the structured error returned by strict JSON parsing. Its formatted message includes:

- The affected path.
- The serde JSON error classification.
- The line and column of the parse failure.
- The byte size of the file.
- Whether the file is non-empty and consists entirely of zero bytes.

The error intentionally does not include file content. This limits accidental disclosure of configuration, tokens, or other persisted client state in logs and diagnostics.

### `read_json`

`read_json<T>(path)` reads and deserializes a JSON file. A missing file returns `Ok(None)`, while a present file must parse successfully. Malformed JSON remains in place and is returned as a `CorruptJson` error.

Use this behavior when preserving the original malformed file is important or when corruption should stop the current operation instead of silently starting with fresh state.

### `read_json_or_quarantine`

`read_json_or_quarantine<T>(path)` reads JSON and returns a `JsonFile<T>`. Missing files produce `JsonFile::Missing`; valid files produce `JsonFile::Parsed`; malformed files produce `JsonFile::Corrupt` after the module attempts to rename the original file to its quarantine path.

Quarantine is best suited to recoverable client state. It lets a later write create a fresh valid file while retaining the damaged file for investigation when the rename succeeds.

### `parse_json_or_quarantine`

`parse_json_or_quarantine<T>(path, bytes)` is the byte-oriented form of quarantine-aware parsing. It parses the supplied bytes, and on failure logs metadata about the parse failure before attempting to rename `path` to `<filename>.corrupt`.

This function assumes the bytes came from the named path. The quarantine rename is performed against that path, so callers should not pass unrelated bytes and paths.

### `parsed`

`JsonFile::parsed(self)` is a convenience conversion from a read outcome to an optional value. It deliberately collapses missing and corrupt states. Callers that need recovery reporting, metrics, or different behavior for missing versus corrupt data should match on `JsonFile` before calling this method.

## Write Flow

The write path is designed to provide a complete-file observation boundary.

```mermaid
sequenceDiagram
    participant Caller
    participant Fs as Utils Fs
    participant Temp as Temporary file
    participant Disk as Target path
    Caller->>Fs: atomic_write(path, contents)
    Fs->>Fs: Create parent directories
    Fs->>Temp: Create same-directory temp file
    Fs->>Temp: Write all bytes
    Fs->>Temp: Set readable permissions on Unix
    Fs->>Temp: sync_all()
    Fs->>Disk: Persist by atomic replacement
    Disk-->>Caller: Success or contextual error
```

### Atomicity Guarantees

The target is not written incrementally. Existing readers continue to see the old file until replacement succeeds, then see the new file. This avoids torn JSON and partially written state during concurrent access or process interruption.

The temporary file is synchronized before replacement. This reduces the risk that a rename becomes visible while file data has not been durably flushed, including the documented power-loss scenario.

### Parent Directory Handling

`atomic_write` obtains the target's parent directory and creates it recursively before creating the temporary file. A path without a parent directory is rejected with a contextual error rather than being interpreted ambiguously.

### Windows Replacement Handling

Windows processes such as antivirus scanners and backup agents may briefly hold the destination. If the initial persistence operation fails with sharing-related access errors, the Windows-only fallback:

1. Keeps the temporary path after closing its handle.
2. Attempts a rename replacement.
3. Retries with delays of 100, 200, 400, 800, and 1,600 milliseconds.
4. Logs the locking processes when replacement still fails.
5. Attempts to remove the remaining temporary file.

This path is bounded at approximately three seconds and returns the final filesystem error if the target remains unavailable.

## JSON Read And Recovery Flow

```mermaid
flowchart LR
    Start["Read requested path"] --> Exists{{"File exists?"}}
    Exists -->|"No"| Missing["JsonFile::Missing or Ok(None)"]
    Exists -->|"Yes"| Parse["Deserialize JSON"]
    Parse --> Valid{{"Parse succeeds?"}}
    Valid -->|"Yes"| Value["JsonFile::Parsed(value) or Ok(Some(value))"]
    Valid -->|"No"| Error["Build CorruptJson metadata"]
    Error --> Strict{{"Strict read?"}}
    Strict -->|"Yes"| ReturnError["Return CorruptJson"]
    Strict -->|"No"| Move["Rename to filename.corrupt"]
    Move --> Corrupt["Return JsonFile::Corrupt"]
```

`read_json` and `read_json_or_quarantine` share the same missing-file and deserialization behavior. They differ only in their malformed-file policy:

| API | Missing file | Malformed file | Intended use |
| --- | --- | --- | --- |
| `read_json` | `Ok(None)` | Returns `CorruptJson`, leaves file in place | Strict reads and preservation of the original file |
| `read_json_or_quarantine` | `JsonFile::Missing` | Returns `JsonFile::Corrupt`, attempts quarantine | Recoverable persisted state |
| `parse_json_or_quarantine` | Not applicable | Returns `JsonFile::Corrupt`, attempts quarantine | Callers that already have file bytes |

## Quarantine Naming And Logging

The quarantine path preserves the original filename and appends `.corrupt`. For example, a file named `state.json` is moved to `state.json.corrupt` in the same directory.

The module logs the path, file size, all-zero indicator, parse error, and quarantine result. It does not log the file's bytes. If the rename fails, the module still returns `JsonFile::Corrupt` and logs that the file could not be moved aside. This means quarantine is a recovery attempt, not a prerequisite for classifying the content as corrupt.

## Filesystem Hardening Helpers

The source also defines crate-private helpers used by other code in the client library:

- `open_regular_file` opens a file for reading while preventing symlink traversal through platform-specific flags. It rejects non-regular files.
- On Unix, it also requires a hard-link count of one, reducing the chance that a user-writable path aliases a different service-visible file.
- `quarantine_path` computes the sibling `.corrupt` path used by quarantine-aware reads.

On Windows, the implementation uses the reparse-point open flag but does not check hard-link count because the standard library does not expose a stable equivalent for that check.

These helpers complement, rather than replace, directory and permission controls elsewhere in the client. They protect the file-open boundary; callers remain responsible for choosing appropriate paths and handling returned errors.

## Error And Recovery Semantics

Utils Fs separates expected state from operational failure:

- A missing file is an expected absence and is represented as `None` or `JsonFile::Missing`.
- Invalid JSON is a data-integrity problem. Strict reads return `CorruptJson`; quarantine-aware reads return `JsonFile::Corrupt` after logging and attempting recovery.
- Permission failures, I/O failures, directory failures, and replacement failures remain ordinary errors and are propagated with path context.
- A failed quarantine rename does not turn corrupt content into a successful parse. The caller still receives `JsonFile::Corrupt`.

This distinction allows higher-level services to initialize missing or quarantined state deliberately while still surfacing infrastructure failures.

## Relationship To The OpenFrame Client

Utils Fs is shared infrastructure for the Rust OpenFrame client. It is not an endpoint or message handler and does not communicate directly with the gateway, NATS, or external APIs. Instead, it supports client subsystems that persist local state, including configuration, update state, result storage, installation metadata, and diagnostic artifacts.

The module is therefore below service and platform layers in the client architecture:

```mermaid
flowchart TD
    Runtime["OpenFrame client runtime"] --> Services["Client services and update flows"]
    Services --> LocalState["Local JSON and binary state"]
    LocalState --> UtilsFs["Utils Fs"]
    UtilsFs --> Filesystem["Operating system filesystem"]
    UtilsFs -.-> Security["Filesystem safety and recovery"]
```

The exact caller and file schema are defined by the higher-level client components that supply the `DeserializeOwned` type. Utils Fs remains schema-agnostic and can be reused for any serializable JSON state.

## Operational Guidance

When adding a new persisted JSON file in the client:

1. Use `atomic_write` rather than writing directly to the final path.
2. Choose `read_json` when corruption must remain visible to the caller and the original file must be preserved.
3. Choose `read_json_or_quarantine` when the application can safely regenerate state after corruption.
4. Match on `JsonFile` when missing and corrupt states require different remediation.
5. Use `parsed()` only when collapsing missing and corrupt outcomes is intentional.
6. Treat I/O and permission errors as operational failures; do not silently convert them into missing state.
7. Avoid logging serialized contents when reporting parse failures, because persisted files may contain secrets or machine-specific data.

## Component Reference

| Component | Role |
| --- | --- |
| `atomic_write` | Durable, same-directory temporary-file write followed by replacement |
| `JsonFile<T>` | Typed result for missing, corrupt, or parsed JSON |
| `JsonFile::parsed` | Converts a parsed result to `Option<T>` |
| `CorruptJson` | Content-safe parse failure with path and location metadata |
| `read_json` | Strict JSON read that preserves malformed files |
| `read_json_or_quarantine` | JSON read that attempts to move malformed files aside |
| `parse_json_or_quarantine` | Quarantine-aware parsing for already-read bytes |
| `open_regular_file` | Crate-private hardened regular-file opening |
| `quarantine_path` | Crate-private `.corrupt` sibling-path construction |

## Source And Version Context

The documented implementation comes from `openframe-oss-lib` at commit `7a569d782b661df3a80986fb78063b66ec1c244b`, where the client library provides the `openframe_agent_lib` artifact. OpenFrame OSS Tenant consumes the client functionality as part of its OpenFrame client service.
