# Update State Service

The Update State Service is the client-side persistence boundary for OpenFrame Client update progress. It stores the current `UpdateState` as JSON in the client’s secured directory, reloads it during startup or recovery, atomically replaces it when progress changes, and removes it when no update remains to be recovered.

The implementation is supplied by the `openframe_agent_lib` client library in OpenFrame OSS Library. This repository consumes that library as the `openframe_client` component; the implementation source is [update_state_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_state_service.rs).

## Purpose and Responsibilities

The Update State Service has a deliberately small responsibility set:

- Resolve the state-file location beneath the secured client directory.
- Ensure required client directories exist when the service is constructed.
- Read an absent, valid, or corrupt state file without confusing those cases internally.
- Deserialize valid state into `UpdateState`.
- Serialize state as readable JSON and persist it with an atomic replacement.
- Remove the state file after update completion or cleanup.
- Provide a recovery predicate indicating whether any state remains.
- Expose the resolved path for diagnostics and operational logging.

The service does not download binaries, launch an updater, validate a target version, or decide whether an update should proceed. Those concerns belong to the surrounding update services and platform-specific updater components.

## Position in the Client

Update State Service is part of the Rust OpenFrame Client core supplied by OpenFrame OSS Library. The tenant’s client application runs this library code rather than reimplementing the persistence logic.

The primary collaborators visible from the module tree are:

- `UpdateState`, which defines the persisted target version, phase, boot-attempt count, start time, and optional failure reason.
- `DirectoryManager`, which supplies the secured directory and creates the client directory layout.
- The filesystem helpers `atomic_write` and `parse_json_or_quarantine`, which provide durable replacement and corrupt-file handling.
- `OpenFrameClientUpdateService`, which coordinates update requests and owns the update-in-progress guard.
- `UpdateHandlerService`, which coordinates post-update handling, failure handling, cleanup, boot attempts, and publication of the running version.
- `LastKnownGoodService`, which is adjacent to recovery and rollback behavior but is not used directly by this persistence service.

```mermaid
flowchart LR
    ClientApp["OpenFrame Client"] --> UpdateCoordinator["OpenFrame Client Update Service"]
    UpdateCoordinator --> StateService["Update State Service"]
    UpdateHandler["Update Handler Service"] --> StateService
    StateService --> StateModel["Update State Model"]
    StateService --> DirectoryManager["Directory Manager"]
    StateService --> FsHelpers["Filesystem Helpers"]
    StateService --> StateFile["secured_dir/update_state.json"]
    UpdateCoordinator --> Updater["Platform Updater Launcher"]
    UpdateHandler --> Cleanup["Update Cleanup Service"]
    UpdateHandler --> LastGood["Last Known Good Service"]
```

## Data Model

`UpdateState` is the durable record interpreted by the service. Its fields are:

| Field | Meaning |
| --- | --- |
| `target_version` | Version the update process is attempting to install. |
| `phase` | Current `UpdatePhase` in the update lifecycle. |
| `boot_attempts` | Number of recorded boot attempts, defaulting to zero when absent in older JSON. |
| `started_at` | Optional serialized start timestamp. |
| `last_error` | Optional failure reason written by the updater script. |

The `UpdatePhase` model includes `Validating`, `Downloading`, `Extracting`, `PreparingUpdater`, `UpdaterLaunched`, `Completed`, `Verifying`, `RolledBack`, and `Failed`. The model notes that newer clients no longer save phases before `UpdaterLaunched`, while older state files may still contain those phases. This allows the service to read state produced by older clients without making the persistence layer responsible for migration policy.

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
    Downloading --> Failed
    Extracting --> Failed
    UpdaterLaunched --> Failed
    Failed --> [*]
    Completed --> [*]
    RolledBack --> [*]
```

The state file is an implementation detail, not a public network contract. Its durable purpose is to let a later process determine that an update was in progress and decide whether recovery or cleanup is required.

## Construction and File Location

`UpdateStateService::new` accepts a `DirectoryManager` and derives the state path by appending `update_state.json` to `DirectoryManager::secured_dir()`. Construction also calls `ensure_directories`, so the secured directory is prepared before later reads or writes.

The constructor returns an error when the directory layout cannot be ensured. It does not silently create an in-memory-only service, because losing the persistence location would undermine update recovery.

```mermaid
flowchart TD
    Construct["Construct Update State Service"] --> GetSecured["Resolve secured directory"]
    GetSecured --> JoinPath["Append update_state.json"]
    JoinPath --> EnsureDirs["Ensure client directories"]
    EnsureDirs -->|"Success"| Ready["Service ready"]
    EnsureDirs -->|"Failure"| ConstructError["Return construction error"]
```

## Read Semantics

The service exposes two read forms:

### `load`

`load` calls `read_state` and returns the parsed value only. Its result is:

- `Some(UpdateState)` for a valid state file.
- `None` when the file is missing.
- `None` when the file is corrupt, because the filesystem helper quarantines the invalid file and returns a non-parsed `JsonFile` variant.
- An error when the file cannot be read from the filesystem.

This is convenient for callers that need the usable state and can treat missing or discarded state as no current update.

### `read_state`

`read_state` preserves the distinction between `JsonFile::Missing`, `JsonFile::Corrupt`, and `JsonFile::Parsed(UpdateState)`:

1. Log the path being checked.
2. Return `Missing` when the path does not exist.
3. Read the complete file contents.
4. Parse the JSON with `parse_json_or_quarantine`.
5. Return `Parsed` for valid JSON and log the target version and phase.
6. Move malformed JSON aside when possible and return `Corrupt`.

The distinction is important to updater recovery. A missing state file can represent an uninstalled or never-started update, whereas a corrupt file indicates that a state record existed but could not be trusted. The updater-facing reader can therefore choose its own recovery policy without making `load` expose parser details to every caller.

```mermaid
flowchart TD
    Read["Read state"] --> Exists{{"File exists?"}}
    Exists -->|"No"| Missing["Return Missing"]
    Exists -->|"Yes"| Bytes["Read file bytes"]
    Bytes --> ReadError{{"Read succeeds?"}}
    ReadError -->|"No"| Error["Return filesystem error"]
    ReadError -->|"Yes"| Parse["Parse JSON"]
    Parse --> Valid{{"Valid JSON?"}}
    Valid -->|"Yes"| Parsed["Return Parsed state"]
    Valid -->|"No"| Quarantine["Move file to quarantine when possible"]
    Quarantine --> Corrupt["Return Corrupt"]
```

## Write Semantics

`save` serializes `UpdateState` with pretty-printed JSON and delegates persistence to `atomic_write`. The helper writes a temporary file in the destination directory, flushes it, and atomically replaces the destination. This reduces the chance that a process interruption leaves a partially written state record.

The service logs the target version and phase after a successful save. Serialization failures and filesystem failures are returned with context identifying the operation and path.

The service does not merge fields or enforce phase transitions. Callers provide the complete state snapshot they want persisted. Consequently, update orchestration remains responsible for selecting valid state values and deciding when to save them.

```mermaid
sequenceDiagram
    participant Coordinator as Update Coordinator
    participant Service as Update State Service
    participant Json as JSON Serializer
    participant Fs as Atomic Write
    participant Disk as State File
    Coordinator->>Service: save(state)
    Service->>Json: Serialize complete state
    Json-->>Service: Pretty JSON or error
    Service->>Fs: Replace state file atomically
    Fs->>Disk: Write, flush, and rename
    Disk-->>Fs: Persisted
    Fs-->>Service: Success or filesystem error
    Service-->>Coordinator: Result
```

## Clearing and Recovery Detection

`clear` removes `update_state.json` when it exists. Calling `clear` when the file is already absent succeeds without performing a removal. Removal errors are returned with the state-file path in the error context.

`has_incomplete_update` calls `load` and returns `true` whenever a usable state value exists. It returns `false` for a missing or corrupt file because `load` produces `None` in both cases. Therefore, this method means “a parseable update record remains,” not “the service has proven that no update was ever interrupted.” Callers that need to distinguish corruption must use `read_state` instead.

```mermaid
flowchart LR
    Startup["Client startup or recovery"] --> Check["has_incomplete_update"]
    Check --> Load["load state"]
    Load --> Present{{"Parsed state present?"}}
    Present -->|"Yes"| Recover["Treat update recovery as needed"]
    Present -->|"No"| Continue["Continue without persisted update"]
    Recover --> ReadDetails["Use read_state when corruption detail matters"]
```

## Operational Logging and Error Boundaries

The service uses structured application logging at the following points:

- `info` when checking the state-file path.
- `info` when the file is missing.
- `info` with the read content and, for parsed state, the target version and phase.
- `info` after clearing the state.
- `debug` after saving state.
- Warning behavior for malformed JSON is implemented by `parse_json_or_quarantine`.

Errors are propagated rather than converted into a false recovery result when the file cannot be read, serialized, written, or removed. This distinction prevents permission failures and I/O outages from being mistaken for a clean update state.

Because the state contents are logged by the current implementation, operators should treat client logs as potentially containing update metadata and an optional failure message. The state model does not include credentials or access tokens.

## Interaction With Update Lifecycle

The service supports, but does not own, the broader update lifecycle:

1. An update coordinator receives or creates an update request.
2. The coordinator or updater records a target version and phase.
3. `save` persists the snapshot before a process boundary where recovery may be needed.
4. A platform updater may continue the update outside the main client process.
5. On the next client start, update handling can inspect the state.
6. The handler can publish the running version, process failure or pending-update behavior, and invoke cleanup or last-known-good logic.
7. After the update is finalized, the state can be cleared.

```mermaid
flowchart TD
    Request["Update request"] --> Snapshot["Create UpdateState snapshot"]
    Snapshot --> Persist["Save state"]
    Persist --> Launch["Launch platform updater"]
    Launch --> Boundary["Process or reboot boundary"]
    Boundary --> Inspect["Read persisted state"]
    Inspect --> Outcome{{"Update outcome"}}
    Outcome -->|"Completed"| Verify["Verify running version"]
    Outcome -->|"Failed"| HandleFailure["Handle failure and recovery"]
    Outcome -->|"Rolled back"| Recover["Use recovery or last-known-good behavior"]
    Verify --> Clear["Clear state"]
    HandleFailure --> Clear
    Recover --> Clear
```

## Failure and Compatibility Considerations

### Missing State File

A missing file is a normal condition for a newly installed client, an already-clean update, or a client whose update state has been cleared. `read_state` reports this explicitly as `JsonFile::Missing`.

### Corrupt State File

Malformed JSON is quarantined by the shared filesystem helper when the rename succeeds. The service then behaves as though no parsed state is available through `load`. The original file is not silently overwritten during the read operation, which preserves evidence for diagnostics when quarantine is possible.

### Interrupted Writes

`save` uses atomic replacement rather than writing directly to the final path. The helper also flushes the temporary file before replacement. These properties are intended to make the state record resilient to interruption during serialization or process shutdown.

### Older State Files

The update-state model retains compatibility with older phases and defaults newer optional fields during deserialization. The service itself does not migrate or normalize the state; it stores and retrieves the model supplied by the caller.

### Permissions and Directory Failures

The constructor can fail if the secured directory cannot be created or prepared. Reads, writes, and deletes can also fail because of permissions, locks, or other filesystem conditions. Callers should surface these errors as update-health or recovery diagnostics rather than treating them as a successful update.

## API Summary

| Method | Visibility | Behavior |
| --- | --- | --- |
| `new(directory_manager)` | Public | Resolves the secured state path and ensures directories. |
| `load()` | Public async | Returns parsed state or `None` for missing or corrupt JSON. |
| `read_state()` | Public async | Returns `Missing`, `Corrupt`, or `Parsed` state. |
| `save(state)` | Public async | Serializes and atomically persists a complete state snapshot. |
| `clear()` | Public async | Removes the state file if present. |
| `has_incomplete_update()` | Public async | Returns whether `load` found a parseable state record. |
| `get_state_file_path()` | Public | Returns the resolved path as a string. |

## Source and Ownership

The module is implemented in the OpenFrame OSS Library rather than in this tenant repository. The source file is pinned here for the documented implementation snapshot:

- [Update State Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_state_service.rs)

The consuming client artifact is `openframe_agent_lib` version `v0.0.5` according to the repository ecosystem metadata, while the Maven dependencies in this repository consume OpenFrame OSS Library components at version `7.0.11`. The exact Rust source link above is the authoritative reference for the implementation documented here.
