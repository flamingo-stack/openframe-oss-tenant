# Update State Service

The Update State Service is the OpenFrame Client Core component responsible for persisting and recovering the client updater's progress. It stores one JSON state record in the client secured directory, writes changes atomically, quarantines unreadable state files, and exposes a recovery-oriented check for incomplete updates.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside the OpenFrame client distributed by OpenFrame OSS Tenant.

## Purpose And Scope

The Update State Service provides a small durable-state boundary between the running client and the platform-specific updater. Its responsibilities are to:

- Determine the state-file location from a `DirectoryManager`.
- Create the required client directories during construction.
- Load a parsed `UpdateState` when the state file exists and is valid.
- Distinguish a missing file from a corrupt file when callers need recovery details.
- Save state as formatted JSON through an atomic filesystem replacement.
- Remove state after an update lifecycle has been finalized.
- Report whether any parsed state remains and therefore whether recovery should be attempted.

It does not download binaries, launch an updater, verify a new executable, or decide whether an update is safe. Those concerns belong to the surrounding update services and platform updater components.

## Module Location And Ownership

| Item | Value |
| --- | --- |
| Runtime module | `openframe-client-core` |
| Rust implementation | `services/update_state_service.rs` |
| Defining artifact | `openframe_agent_lib` |
| Upstream source | [OpenFrame OSS Library update state service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_state_service.rs) |
| State filename | `update_state.json` |
| Storage root | `DirectoryManager::secured_dir()` |

The source file also declares a colocated test module at `update_state_service_tests.rs`; the supplied component list does not expose those test definitions, so test-specific behavior is not inferred here.

## Architecture Overview

The service is intentionally thin. `DirectoryManager` supplies the durable location, `UpdateState` supplies the serialized domain model, and filesystem helpers provide safe persistence and corruption handling.

```mermaid
flowchart LR
    ClientUpdateService["OpenFrame Client Update Service"] --> StateService["Update State Service"]
    UpdateHandler["Update Handler Service"] --> StateService
    StateService --> DirectoryManager["Directory Manager"]
    StateService --> UpdateState["Update State"]
    StateService --> JsonHelpers["JSON Filesystem Helpers"]
    DirectoryManager --> SecuredDirectory["Secured Directory"]
    JsonHelpers --> StateFile["update_state.json"]
```

The Update State Service is shared by update orchestration and post-update handling. The service itself has no network dependency and does not publish messages. Its observable integration surface is the state file and the result of its asynchronous methods.

## State Model

`UpdateState` is the persisted record. A newly created record is initialized with a target version, the `Validating` phase, zero boot attempts, a UTC RFC 3339 start timestamp, and no error.

| Field | Meaning | Initialization |
| --- | --- | --- |
| `target_version` | Version the update is intended to install | Required constructor input |
| `phase` | Current update lifecycle phase | `Validating` |
| `boot_attempts` | Number of boot attempts associated with the update | `0` |
| `started_at` | Update start time | Current UTC timestamp |
| `last_error` | Failure reason written by updater logic | None |

The phase enum includes `Validating`, `Downloading`, `Extracting`, `PreparingUpdater`, `UpdaterLaunched`, `Completed`, `Verifying`, `RolledBack`, and `Failed`. Older state files may contain phases that newer clients no longer save before `UpdaterLaunched`, so deserialization remains important for compatibility.

```mermaid
stateDiagram-v2
    [*] --> Validating
    Validating --> Downloading
    Downloading --> Extracting
    Extracting --> PreparingUpdater
    PreparingUpdater --> UpdaterLaunched
    UpdaterLaunched --> Verifying
    Verifying --> Completed
    Verifying --> RolledBack
    Validating --> Failed
    Downloading --> Failed
    Extracting --> Failed
    PreparingUpdater --> Failed
    UpdaterLaunched --> Failed
    Failed --> [*]
    Completed --> [*]
    RolledBack --> [*]
```

The diagram describes the model's conceptual lifecycle. The Update State Service does not enforce these transitions; `set_phase` merely replaces the current phase on the model before a caller saves it.

## Construction And File Location

`UpdateStateService::new` accepts a `DirectoryManager` and computes:

```text
<secured directory>/update_state.json
```

Before returning, it calls `ensure_directories`. If directory preparation fails, construction returns an error with the context `Failed to ensure secured directory exists`. Once constructed, the service retains the resulting `PathBuf`, so later operations use a stable path even if a caller's directory configuration changes elsewhere.

`get_state_file_path` exposes the resolved path as a lossy UTF-8 `String`. This is intended for diagnostics and logging rather than path manipulation.

## Public Operations

| Operation | Result | Behavior |
| --- | --- | --- |
| `new(directory_manager)` | `Result<UpdateStateService>` | Resolves the secured state path and ensures directories exist |
| `load()` | `Result<Option<UpdateState>>` | Returns a parsed state, or `None` for missing or corrupt JSON |
| `read_state()` | `Result<JsonFile<UpdateState>>` | Preserves `Missing`, `Corrupt`, and `Parsed` outcomes |
| `save(state)` | `Result<()>` | Pretty-serializes and atomically writes the state |
| `clear()` | `Result<()>` | Removes the state file when present; otherwise succeeds |
| `has_incomplete_update()` | `Result<bool>` | Returns true whenever `load` finds any parsed state |
| `get_state_file_path()` | `String` | Returns the configured state-file path |

All filesystem-facing operations are declared asynchronous, but the supplied implementation performs ordinary filesystem reads, writes, and removal inside those methods. Callers should therefore treat them as part of the client's service API while accounting for their synchronous filesystem work.

## Read Flow

`load` delegates to `read_state` and then calls `JsonFile::parsed`. This gives ordinary callers a simple optional result. Callers that need to distinguish a fresh installation from damaged state should call `read_state` directly.

```mermaid
flowchart TD
    Start["Load requested"] --> Exists{"State file exists?"}
    Exists -->|"No"| Missing["Return JsonFile::Missing"]
    Exists -->|"Yes"| Read["Read file bytes"]
    Read --> Parse{"JSON parses as UpdateState?"}
    Parse -->|"Yes"| Parsed["Return JsonFile::Parsed"]
    Parse -->|"No"| Quarantine["Move file to quarantine path"]
    Quarantine --> Corrupt["Return JsonFile::Corrupt"]
    Missing --> Optional["load maps to None"]
    Corrupt --> Optional
    Parsed --> Value["load maps to Some(UpdateState)"]
```

The service logs the path before checking it, logs when no file is found, logs the raw content after a successful read, and logs the target version and phase for parsed state. The raw-content log is an operational consideration because state may contain a failure message in `last_error`.

## Corrupt-State Handling

`parse_json_or_quarantine` attempts to deserialize the file. If parsing fails, it tries to rename the original file to the helper-defined quarantine path and returns `JsonFile::Corrupt`. A rename failure is logged, but it does not turn the corrupt-file result into a hard service error.

This creates an important semantic distinction:

- `read_state` preserves corruption and lets an updater decide how to treat it.
- `load` treats both missing and corrupt state as `None`.
- `has_incomplete_update` returns `false` for both missing and corrupt state because it is implemented in terms of `load`.

The documented reason for `read_state` is that an updater may interpret a corrupt file as an uninstalled client, while still needing to distinguish that case from a file that was never present.

## Save And Atomicity

`save` serializes the complete `UpdateState` with pretty JSON and passes the result to `atomic_write`. The helper creates a temporary file in the destination directory, writes the bytes, flushes them to disk, and atomically replaces the destination path. On Windows it also has a replacement path for a held target file.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Update State Service
    participant Helper as Atomic Write Helper
    participant Disk
    Caller->>Service: save(state)
    Service->>Service: Serialize UpdateState
    Service->>Helper: atomic_write(path, JSON)
    Helper->>Disk: Create temporary file
    Helper->>Disk: Write and sync contents
    Helper->>Disk: Atomically replace update_state.json
    Disk-->>Helper: Result
    Helper-->>Service: Result
    Service-->>Caller: Success or contextual error
```

Serialization failures are returned with `Failed to serialize update state to JSON`. Write failures include the target path in the error context. Because replacement occurs only after the temporary file is written and synchronized, a failed save should not partially overwrite the previous state file.

## Clearing State

`clear` checks whether the state path exists. If it does, it removes the file and logs `Cleared update state`. If the file is already absent, it returns success without attempting removal. Removal failures include the path in the returned error context.

Clearing is deliberately separate from saving a terminal phase. A caller can retain a `Completed`, `RolledBack`, or `Failed` record for inspection, or remove the record when the surrounding update workflow has finished its recovery and reporting responsibilities.

## Incomplete-Update Detection

`has_incomplete_update` returns true for any successfully parsed state, regardless of its phase. The implementation treats the presence of a readable state record as evidence that recovery is needed; it does not inspect whether the phase is `Completed` or `RolledBack`.

This behavior means that callers must not interpret the boolean as a precise phase classifier. It is a conservative recovery signal:

```mermaid
flowchart TD
    Check["has_incomplete_update"] --> Load["load state"]
    Load --> ParsedState{"Parsed state exists?"}
    ParsedState -->|"Yes"| Recover["Return true"]
    ParsedState -->|"No, missing or corrupt"| Fresh["Return false"]
```

## Error And Recovery Semantics

The service uses `anyhow::Result` and adds operation-specific context to errors. The main failure classes are:

- Directory creation failure during construction.
- State-file read failure after the file is found.
- JSON serialization failure during save.
- Atomic-write failure during save.
- File-removal failure during clear.

Invalid JSON is handled differently from I/O failure: it is converted into a `Corrupt` result and quarantined when possible. This allows recovery logic to continue without treating malformed persisted state as an unavailable filesystem.

## Integration Guidance

Update orchestration should generally follow this pattern:

1. Construct the service with the client `DirectoryManager`.
2. Load or inspect the existing state before starting a new update.
3. Create an `UpdateState` for the target version.
4. Change its phase with `set_phase` as work advances.
5. Persist after meaningful lifecycle changes with `save`.
6. On restart, use `read_state` when missing versus corrupt state matters.
7. Clear the file only after the surrounding update and recovery workflow no longer needs it.

The service is suitable for restart recovery because the state is durable and writes are atomic. It is not a locking service, so callers coordinating multiple update actors must provide their own process or task-level exclusion.

## Operational Considerations

- The state file is located under the configured secured directory, not the general logs directory.
- `save` uses formatted JSON, which improves inspection and diagnostics.
- `read_state` logs file contents at info level; deployments should account for the sensitivity of `last_error` and any future state fields.
- Corrupt files are moved aside when possible, preventing repeated parsing of the same bad content.
- `get_state_file_path` uses lossy conversion for non-UTF-8 paths, so the returned string is diagnostic rather than a lossless path representation.
- The service does not validate phase transitions, target-version format, timestamps, or boot-attempt limits.

## Summary

The Update State Service is the durable state adapter for OpenFrame Client Core updates. Its narrow design separates lifecycle data from update execution, uses atomic replacement to protect recovery metadata, and provides both a convenient optional loader and a detailed loader that preserves missing-versus-corrupt information. The implementation comes from OpenFrame OSS Library and is consumed at runtime by the OpenFrame client in OpenFrame OSS Tenant.
