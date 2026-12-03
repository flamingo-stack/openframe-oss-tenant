# Openframe Client Info Service

The Openframe Client Info Service is the local persistence boundary for the OpenFrame client’s own installation and update metadata. It stores a single JSON record in the client’s secured directory and provides asynchronous operations for reading, saving, reconciling, and updating that record.

The service runs as part of the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. In this repository, that artifact is consumed as version `0.0.5`. The implementation is defined in [`openframe_client_info_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_info_service.rs).

## Purpose and Scope

The service centralizes client metadata that must survive process restarts and remain available to update and startup workflows. Its responsibilities are deliberately narrow:

- Derive the metadata file location from a `DirectoryManager`.
- Ensure the secured directory exists before the service is used.
- Read the persisted record, returning model defaults when the file is missing or cannot be parsed by the JSON helper.
- Persist the complete `OpenFrameClientInfo` model using pretty-printed JSON and an atomic write.
- Record the running or installed client version.
- Reconcile persisted version data with the version of the currently running binary.
- Record update status, an optional target version, and the time of the latest update check.
- Record the path of the client binary.

The service does not download updates, replace binaries, launch an updater, or publish metadata to a remote API. Those concerns belong to surrounding client services.

## Position in the Client Runtime

The module is a service within the OpenFrame client core. It sits between higher-level lifecycle and update flows and the client’s secured local filesystem.

```mermaid
flowchart LR
    Lifecycle["Client lifecycle"] --> InfoService["Openframe Client Info Service"]
    UpdateFlow["Client update flow"] --> InfoService
    Startup["Startup and version reconciliation"] --> InfoService
    InfoService --> DirectoryManager["Directory manager"]
    InfoService --> JsonHelpers["JSON and filesystem helpers"]
    DirectoryManager --> SecuredFile["Secured directory/openframe_client_info.json"]
    JsonHelpers --> SecuredFile
```

The implementation is supplied by the OpenFrame OSS Library, while the tenant repository runs it through the OpenFrame client application and its client runtime. The service therefore represents a local state boundary inside the client rather than a tenant-facing HTTP endpoint.

## Main Components

### `OpenFrameClientInfoService`

`OpenFrameClientInfoService` is a cloneable service object containing one private value: `info_file_path`. The path is computed once during construction and reused by all subsequent operations.

The service exposes these operations:

| Operation | Responsibility | Persistence behavior |
| --- | --- | --- |
| `new` | Build the service from a `DirectoryManager`. | Ensures the secured directory exists; does not write the JSON file. |
| `get` | Load the current `OpenFrameClientInfo`. | Reads the JSON file; a missing file becomes the model’s default value. |
| `save` | Persist a complete information record. | Serializes with pretty JSON and writes atomically. |
| `update_version` | Set the current client version. | Updates `current_version` and `last_updated`, then saves. |
| `reconcile_version` | Align persisted state with the running binary. | Saves only when the stored version differs from `running_version`. |
| `set_update_status` | Record update state and the requested target version. | Updates `status`, `target_version`, and `last_update_check`, then saves. |
| `set_binary_path` | Record the client executable path. | Updates `binary_path`, then saves. |

### `OpenFrameClientInfo`

`OpenFrameClientInfo` is the persisted model used by the service. The implementation directly reads or writes the following fields:

- `current_version`: the version represented by the persisted client record.
- `last_updated`: an RFC 3339 timestamp written when the current version changes.
- `status`: the `ClientUpdateStatus` value describing update state.
- `target_version`: an optional version associated with an update check or update operation.
- `last_update_check`: an RFC 3339 timestamp written when update status is changed.
- `binary_path`: the path of the client binary.

The model also supplies its default value. This allows a missing or quarantined file to be represented without requiring callers to special-case file creation.

### `DirectoryManager`

`DirectoryManager` supplies the secured directory through `secured_dir()` and prepares required directories through `ensure_directories()`. The service does not construct platform-specific paths itself, so path conventions remain owned by the platform directory layer.

### JSON and Filesystem Helpers

The service relies on two filesystem abstractions:

- `read_json_or_quarantine` reads the JSON file and represents a missing file with `JsonFile::Missing`. Invalid content is handled by the helper’s quarantine behavior rather than by custom parsing in this service.
- `atomic_write` writes the serialized record as an atomic filesystem update, reducing the chance that a process interruption leaves a partially written metadata file.

## Initialization and Storage

Construction follows this sequence:

1. Receive a `DirectoryManager`.
2. Resolve its secured directory.
3. Append `openframe_client_info.json`.
4. Ensure the secured directory exists.
5. Return a service holding the resulting path.

```mermaid
flowchart TD
    Start["Create service"] --> Resolve["Resolve secured directory"]
    Resolve --> Append["Append openframe_client_info.json"]
    Append --> Ensure["Ensure secured directory exists"]
    Ensure --> Ready["Return service with file path"]
    Ensure -->|"error"| Failure["Return contextual error"]
```

The service does not create an empty file during initialization. The first successful `save` creates or replaces the persisted record.

## Read and Write Flow

### Reading State

`get` delegates file handling to `read_json_or_quarantine`. If the helper reports a missing file, the service logs a debug message and returns `OpenFrameClientInfo::default()`. If parsed data is available, it returns that data. Read failures are wrapped with the path so callers receive operational context.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Info Service
    participant FS as JSON helper
    participant File as Secured JSON file
    Caller->>Service: get()
    Service->>FS: read_json_or_quarantine(path)
    FS->>File: Read file
    alt File is missing
        FS-->>Service: JsonFile::Missing
        Service-->>Caller: Default OpenFrameClientInfo
    else File is valid
        FS-->>Service: Parsed JSON
        Service-->>Caller: OpenFrameClientInfo
    else Read or helper error
        FS-->>Service: Error
        Service-->>Caller: Contextual error
    end
```

### Saving State

`save` serializes the entire model with `serde_json::to_string_pretty` and then calls `atomic_write`. It does not merge fields or perform a read-modify-write internally; callers that change one field use the service’s specialized methods, which first read the current model and then save the updated model.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Info Service
    participant Serializer
    participant FS as Atomic writer
    participant File as Secured JSON file
    Caller->>Service: save(info)
    Service->>Serializer: Serialize complete model
    alt Serialization succeeds
        Serializer-->>Service: Pretty JSON
        Service->>FS: atomic_write(path, JSON)
        FS->>File: Replace file atomically
        File-->>FS: Write result
        FS-->>Service: Success
        Service-->>Caller: Ok
    else Serialization or write fails
        Serializer-->>Service: Error
        Service-->>Caller: Contextual error
    end
```

## Version Management

### Updating the Stored Version

`update_version` is used when the client needs to declare a new version. It reads the existing model, replaces `current_version`, sets `last_updated` to the current UTC time in RFC 3339 format, and persists the result.

This operation records the version transition but does not validate the version string or compare it with the installed binary. Version validation and update execution are outside this service.

### Reconciling the Running Version

`reconcile_version` compares the stored `current_version` with a caller-provided `running_version`:

- If they match, it does nothing and avoids a write.
- If they differ, it logs the mismatch, replaces `current_version`, updates `last_updated`, and saves.

This makes the persisted record converge on the binary that actually started, including after an interrupted or partially completed update.

```mermaid
flowchart TD
    Begin["Load persisted client info"] --> Compare{{"Stored version matches running version?"}}
    Compare -->|"yes"| NoWrite["Return without writing"]
    Compare -->|"no"| Replace["Replace current_version"]
    Replace --> Timestamp["Set last_updated to current UTC time"]
    Timestamp --> Save["Save atomically"]
    Save --> Done["Return success"]
```

## Update Status Tracking

`set_update_status` updates three related pieces of state in one save operation:

1. `status` receives the supplied `ClientUpdateStatus`.
2. `target_version` receives the optional target version, including `None` when the target should be cleared.
3. `last_update_check` receives the current UTC timestamp in RFC 3339 format.

The method records the result of an update-status decision. It does not perform the check itself and does not launch an update.

## Binary Path Tracking

`set_binary_path` reads the current record, replaces `binary_path`, and saves the complete model. The path is stored as a string because the persisted model is a JSON contract rather than an operating-system path object.

The service does not verify that the path exists, is executable, or points to the currently running process. Such checks belong to the platform and update layers.

## Error Handling and Recovery

The service adds context to failures at the filesystem boundary:

- Initialization reports failure to ensure the secured directory exists.
- Reads identify the client information file path.
- Serialization reports failure to convert the model to JSON.
- Writes identify the destination file path.

Missing data is treated as a normal first-run condition. Corrupt data is delegated to `read_json_or_quarantine`, allowing the shared filesystem helper to preserve the invalid file according to its quarantine policy while the model default can be used when no parsed value remains.

Atomic writes are important because this record is read during startup and update-related flows. A partially written JSON document could otherwise make the next startup unable to recover the client’s local metadata.

## State Transition Summary

```mermaid
stateDiagram-v2
    [*] --> Missing
    Missing --> DefaultLoaded: get()
    DefaultLoaded --> Persisted: save()
    Persisted --> Persisted: update_version()
    Persisted --> Persisted: reconcile_version()
    Persisted --> Persisted: set_update_status()
    Persisted --> Persisted: set_binary_path()
    Persisted --> Quarantined: Invalid JSON detected by helper
    Quarantined --> DefaultLoaded: get() returns default
    DefaultLoaded --> Persisted: Atomic write succeeds
```

## Concurrency and Consistency Considerations

The service methods are asynchronous, but the shown implementation performs local file operations through synchronous helper calls inside those methods. Callers should therefore treat the service as a serialized local-state boundary and avoid competing writers unless the surrounding client lifecycle provides coordination.

Each specialized mutator follows a read-modify-save pattern. A later writer can overwrite changes made by an earlier writer if two mutations operate concurrently on the same file. The service itself does not expose field-level locking or merge semantics.

The atomic write protects the integrity of an individual replacement, but it does not provide a multi-operation transaction across separate calls such as `set_update_status` followed by `set_binary_path`.

## Operational Scenarios

### First Client Start

1. Construct the service with the platform directory manager.
2. The secured directory is created if necessary.
3. `get` finds no JSON file and returns the default model.
4. A lifecycle or update flow stores initial metadata with `save` or a specialized mutator.

### Startup After an Update

1. Construct the service.
2. Load the persisted record.
3. Compare its `current_version` with the running binary using `reconcile_version`.
4. If the values differ, persist the running version and a new `last_updated` timestamp.

### Recording an Update Check

1. Determine update status in the surrounding update workflow.
2. Call `set_update_status` with the status and optional target version.
3. The service records the decision and check time in one atomic save.

### Corrupt or Interrupted State

1. `get` delegates reading to the shared JSON helper.
2. The helper can quarantine invalid content rather than exposing it as valid model data.
3. The service returns the model default when no parsed value is available.
4. A subsequent save writes a clean record atomically.

## Integration Boundaries

The service is closely related to, but does not replace, the following client responsibilities:

- **Version discovery:** the running binary or platform version layer supplies the value passed to `reconcile_version`.
- **Update execution:** the client update workflow downloads, stages, launches, or swaps binaries; this service only records outcomes and metadata.
- **Directory policy:** `DirectoryManager` determines platform-specific secured locations and permissions.
- **Filesystem recovery:** shared JSON helpers implement parsing and quarantine behavior.
- **Remote synchronization:** no network, NATS, HTTP, or tenant API interaction occurs in this module.

## Testing Surface

The source file includes a dedicated test module, `openframe_client_info_service_tests.rs`, enabled only for test builds. The most important behavioral areas for tests are:

- Construction creates or verifies the secured directory.
- A missing file returns the default `OpenFrameClientInfo`.
- Saved records can be read back.
- Version updates change both `current_version` and `last_updated`.
- Version reconciliation avoids unnecessary writes when versions already match.
- Update status changes include the optional target version and update-check timestamp.
- Binary path changes preserve unrelated fields.
- Serialization and filesystem errors include useful path context.

## Source and Dependency Reference

- Implementation: [`openframe_client_info_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_info_service.rs)
- Runtime library: OpenFrame OSS Library, Cargo artifact `openframe_agent_lib`, consumed by the OpenFrame client at version `0.0.5`
- Primary local collaborators: `OpenFrameClientInfo`, `ClientUpdateStatus`, `DirectoryManager`, `read_json_or_quarantine`, `JsonFile`, and `atomic_write`

## Summary

Openframe Client Info Service provides a small, durable, and recoverable metadata store for the OpenFrame client. It derives a secured JSON path, treats first-run absence as a default state, delegates corruption handling to shared filesystem utilities, and writes complete records atomically. Its version, update-status, and binary-path methods give lifecycle and update workflows a consistent way to describe the client that is actually installed and running.
