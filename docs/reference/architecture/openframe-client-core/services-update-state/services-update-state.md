# Services Update State

The Services Update State module provides the client-side persistence boundary for OpenFrame client self-updates. It stores the current update target, lifecycle phase, boot-attempt count, start time, and the most recent failure reason in a secured JSON file.

The module is implemented by the `UpdateStateService` in the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its implementation is maintained in the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_state_service.rs).

## Purpose And Scope

The Services Update State module has four responsibilities:

- Establish the state-file location beneath the client secured directory.
- Load and deserialize update state while distinguishing missing, corrupt, and valid files when recovery needs that distinction.
- Persist state atomically so an interrupted write does not normally replace the previous complete state with a partial document.
- Remove state after the update workflow has completed or recovery no longer needs it.

The module does not perform downloads, binary replacement, updater launching, rollback, or version verification. Those operations are represented by the state model and coordinated by adjacent update services and platform-specific updater components.

## Position In The Client Architecture

The service belongs to the Rust client service layer. It combines the update-state model with platform directory resolution and shared filesystem utilities.

```mermaid
flowchart LR
    UpdateHandler["Update Handler Service"] --> UpdateStateService["Update State Service"]
    ClientUpdate["OpenFrame Client Update Service"] --> UpdateStateService
    UpdateStateService --> UpdateState["Update State Model"]
    UpdateStateService --> DirectoryManager["Directory Manager"]
    UpdateStateService --> FileUtilities["Filesystem Utilities"]
    UpdateStateService --> StateFile["secured_dir/update_state.json"]
    FileUtilities --> StateFile
```

The module is part of the `openframe-client-core` area of the `OpenFrame OSS Library`. In this tenant repository, that library is consumed as the `openframe_agent_lib` Cargo artifact at version `v0.0.5`, while the client package itself is published as `openframe_client` version `0.1.0`.

## Component Model

### Update State Service

`UpdateStateService` is a cloneable service containing one field: the resolved `PathBuf` for the update state file. Its constructor receives a `DirectoryManager`, ensures the secured directory exists, and retains the path for subsequent operations.

The public operations are:

| Operation | Purpose | Result |
| --- | --- | --- |
| `new` | Resolve the secured state-file path and prepare its parent directory. | `Result<UpdateStateService>` |
| `load` | Read valid state and return only the parsed model. | `Result<Option<UpdateState>>` |
| `read_state` | Read state while preserving missing, corrupt, or parsed status. | `Result<JsonFile<UpdateState>>` |
| `save` | Serialize and atomically persist a state value. | `Result<()>` |
| `clear` | Remove the state file if it exists. | `Result<()>` |
| `has_incomplete_update` | Determine whether a parsed state document exists. | `Result<bool>` |
| `get_state_file_path` | Expose the resolved path as a string for diagnostics or integration code. | `String` |

All file-facing operations are asynchronous at the service API boundary. The underlying implementation uses standard filesystem operations, so callers should treat failures as operational errors and preserve the returned context in logs.

### Update State Model

`UpdateState` is the durable record consumed by the service. It contains:

| Field | Type | Meaning |
| --- | --- | --- |
| `target_version` | `String` | Version the client is attempting to install. |
| `phase` | `UpdatePhase` | Current point in the update lifecycle. |
| `boot_attempts` | `u32` | Number of startup attempts associated with the update. Defaults to zero when absent in older JSON. |
| `started_at` | `Option<String>` | RFC 3339 timestamp created when a new state is initialized. |
| `last_error` | `Option<String>` | Failure reason written by the updater or recovery path. |

`UpdateState::new` initializes a state in the `Validating` phase, sets `boot_attempts` to zero, records the current UTC time as an RFC 3339 string, and leaves `last_error` empty. `set_phase` changes only the phase field.

## Update Lifecycle

The phase enum supports both the current workflow and compatibility with state files written by older clients. The model defines `Validating`, `Downloading`, `Extracting`, `PreparingUpdater`, `UpdaterLaunched`, `Completed`, `Verifying`, `RolledBack`, and `Failed`. The model notes that newer clients no longer save phases before `UpdaterLaunched`, but those legacy values remain readable.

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

The Services Update State module does not enforce these transitions. It persists whatever `UpdateState` value its caller supplies. Transition policy belongs to the update handler, updater launcher, and platform update implementation.

## State-File Location And Initialization

The constructor derives the path as follows:

```text
DirectoryManager.secured_dir() / update_state.json
```

Before returning, `new` calls `DirectoryManager::ensure_directories`. If the secured directory cannot be created or validated, construction fails with the context `Failed to ensure secured directory exists`. This makes the service usable immediately after construction without requiring callers to create the parent directory separately.

The exact absolute path is platform-dependent because it is supplied by `DirectoryManager`. Use `get_state_file_path` when diagnostics need to display the effective location rather than assuming a platform-specific directory.

## Reading State

### Normal Load

`load` delegates to `read_state` and then returns the parsed value from the `JsonFile<UpdateState>` result:

1. Log the path being checked.
2. Return `JsonFile::Missing` when the file does not exist.
3. Read the complete file contents.
4. Parse the bytes as JSON into `UpdateState`.
5. Return the parsed state when deserialization succeeds.
6. Quarantine malformed JSON and return no parsed state.

This is the convenient API for callers that only need a usable state. A missing or corrupt file is represented as `None`, while filesystem read failures remain errors.

### Recovery-Aware Read

`read_state` is the diagnostic and recovery-aware API. It returns one of three `JsonFile` variants:

- `Missing`: no state file exists.
- `Parsed(UpdateState)`: the file contains valid update state.
- `Corrupt`: parsing failed and the file was moved aside when possible.

The distinction matters to the updater, which treats a missing state file as an uninstalled or uninitialized condition, while a corrupt file indicates that a state document existed but could not be trusted. The service logs the target version and phase for parsed state and logs the file contents before parsing.

### Corrupt-File Handling

`parse_json_or_quarantine` attempts to rename an invalid file to a quarantine path. If the rename succeeds, the original path becomes available for a fresh state. If it fails, the service still reports `JsonFile::Corrupt` and logs the rename error. The original parse failure is not converted into a valid state.

This behavior prevents malformed JSON from repeatedly blocking startup while retaining the damaged file for investigation when the filesystem permits quarantine.

## Writing State

`save` serializes the complete `UpdateState` using pretty-printed JSON and passes the result to `atomic_write`.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Update State Service
    participant Serializer
    participant Writer as Atomic Writer
    participant File as State File
    Caller->>Service: save(state)
    Service->>Serializer: Serialize UpdateState
    Serializer-->>Service: Pretty JSON
    Service->>Writer: atomic_write(path, JSON)
    Writer->>File: Create temporary file in parent directory
    Writer->>File: Write and flush contents
    Writer->>File: Atomically replace update_state.json
    File-->>Service: Persisted state
    Service-->>Caller: Ok
```

The atomic writer creates the temporary file in the target directory, writes the JSON, flushes it with `sync_all`, and atomically persists it over the destination. On Unix, the resulting file permissions are restored to `0644` so user processes can read the state. On Windows, the utility has a replacement path for a held target file.

A serialization failure is reported as `Failed to serialize update state to JSON`. A persistence failure includes the target path in its error context. The service logs the target version and phase after a successful save.

## Clearing State

`clear` checks whether the state path exists. If it does, it removes the file and logs `Cleared update state`; if it does not, it succeeds without changing anything. This makes cleanup idempotent and safe to call after a completed update, a rollback, or a failed recovery attempt.

A file-removal failure is returned with context containing the state-file path. The service does not silently treat an existing file that cannot be removed as cleared.

## Incomplete-Update Detection

`has_incomplete_update` calls `load` and returns `true` whenever a valid state document is present, regardless of the stored phase. It returns `false` when the file is missing or corrupt, because neither condition yields a parsed `UpdateState` through `load`.

Consequently, the method is best understood as a lightweight state-presence check used to trigger recovery. It does not itself inspect whether the phase is `Completed`, `Failed`, or `RolledBack`. Callers that need phase-specific policy should call `load` and examine `UpdateState.phase` directly, or use the recovery-aware `read_state` API when corruption must be distinguished from absence.

## Failure And Recovery Semantics

The service exposes a deliberately small error surface:

- Directory preparation errors prevent construction.
- File read errors fail `read_state` and therefore fail `load`.
- JSON parse errors produce `JsonFile::Corrupt` after quarantine handling rather than a deserialization error.
- Serialization errors fail `save` before any replacement is attempted.
- Atomic-write errors fail `save` and retain the previous destination file when replacement has not completed.
- File-removal errors fail `clear`.

The service does not retry filesystem operations. Retry, backoff, rollback, and user-visible remediation belong to higher-level update orchestration.

## Operational Guidance

### Starting Or Recovery

Use `read_state` when startup or the updater needs to distinguish these cases:

- No update has been recorded.
- An update record is valid and can guide recovery.
- A record exists but is corrupt and should be investigated or replaced.

Use `load` when the caller only needs the valid state model and can treat missing and corrupt state as no usable state.

### Updating State Safely

Callers should construct or mutate an `UpdateState`, update its phase and metadata, and persist the complete value with `save`. The service does not merge partial updates, validate version strings, or enforce a transition order.

### Cleanup

Call `clear` only when the surrounding update workflow has decided that the durable record is no longer needed. Because the operation is idempotent, cleanup can safely be placed in normal completion and recovery paths.

## Component Relationships

The most relevant neighboring components in the supplied module tree are:

- `models-update-state`, which defines `UpdateState` and `UpdatePhase`.
- `services-update-handler`, which records boot attempts, publishes the running version, and handles pending or failed updates.
- `services-openframe-client-update`, which coordinates update reservation and application.
- `platform-updater-launcher-core` and the platform-specific updater launchers, which carry out the handoff to an updater process.
- `services-update-cleanup`, which removes update artifacts after an update operation.
- `utils-fs`, which provides JSON parsing, quarantine, and atomic-write behavior.
- `platform-directories`, which supplies the secured directory used by the state service.

These names describe the integration surface represented in the module tree. The Services Update State module remains focused on durable state storage rather than on the update workflow itself.

## Source And Version Context

The implementation documented here comes from the OpenFrame OSS Library source revision `7a569d782b661df3a80986fb78063b66ec1c244b`. The OpenFrame OSS Tenant consumes the related client library artifacts through the pinned dependency graph documented for this repository; the source implementation is external to this tenant repository.
