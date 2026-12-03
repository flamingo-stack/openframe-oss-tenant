# Openframe Client Info Service

The Openframe Client Info Service maintains the persisted identity and update state of the OpenFrame client binary. It is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client through the `openframe_agent_lib` artifact.

The service provides a small, durable state boundary around a JSON file. It creates the secured storage location, reads and validates client information, quarantines unreadable JSON through the shared filesystem utilities, and performs atomic updates for version, update, and binary-path metadata.

## Module Scope

The Openframe Client Info Service is a persistence service rather than a network or scheduling component. Its responsibilities are:

- Locate the client information file below the platform-managed secured directory.
- Ensure the required directory structure exists during construction.
- Load an `OpenFrameClientInfo` value, returning its default representation when the file is absent.
- Save formatted JSON atomically.
- Record the currently running or installed client version.
- Reconcile persisted version metadata with the version of the running binary.
- Record update-check status and an optional target version.
- Record the path of the client binary.

The implementation is supplied by OpenFrame OSS Library version `7.0.11` through the `openframe_agent_lib` Cargo dependency, version `v0.0.5` in the repository ecosystem. The source file is [openframe_client_info_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_info_service.rs).

## Architectural Position

The service sits between higher-level client lifecycle and update workflows and the platform filesystem abstraction. It does not decide when an update should run. Instead, callers use it to publish the durable facts that other workflows need when starting, updating, or inspecting the client.

```mermaid
flowchart LR
    Lifecycle["Client Lifecycle"] --> InfoService["Openframe Client Info Service"]
    UpdateWorkflow["Client Update Workflow"] --> InfoService
    Startup["Client Startup"] --> InfoService
    InfoService --> DirectoryManager["Directory Manager"]
    InfoService --> JsonUtilities["JSON Filesystem Utilities"]
    DirectoryManager --> SecuredDirectory["Secured Directory"]
    JsonUtilities --> InfoFile["openframe_client_info.json"]
    InfoService --> ClientInfo["OpenFrameClientInfo"]
```

### Runtime Ownership

The code is defined in the `openframe-oss-lib` repository but runs as part of this repository's OpenFrame client service. This distinction matters when debugging behavior: the tenant repository supplies the consuming application and dependency version, while the service implementation and its tests are maintained in the library source repository.

## Core Components

### OpenFrameClientInfoService

`OpenFrameClientInfoService` is a cloneable service object containing one field, `info_file_path`. The path is calculated once by `new` and reused by every read and write operation. Keeping the path inside the service prevents callers from independently choosing alternate locations for the same client state.

### new

`new(directory_manager)` constructs the service from a `DirectoryManager`.

Construction performs two operations:

1. It derives the file path by appending `openframe_client_info.json` to `directory_manager.secured_dir()`.
2. It calls `directory_manager.ensure_directories()` and returns an error if the secured directory cannot be prepared.

The method returns `Result<Self>`, so an unusable storage location fails early instead of being discovered during a later update.

### get

`get()` reads the configured JSON file with `read_json_or_quarantine`.

Its behavior is:

- A missing file is logged at debug level.
- A valid file is parsed into `OpenFrameClientInfo`.
- A missing or unparsable value falls back to `OpenFrameClientInfo::default()` after the filesystem helper has handled the file condition.
- Filesystem and parsing failures are returned with context that includes the file path.

This makes first-run behavior deterministic: callers can request client information before any state has been saved.

### save

`save(info)` serializes the supplied model with pretty-printed JSON and writes it with `atomic_write`.

Atomic writing prevents a process interruption from leaving a partially written client information file. Serialization and write failures are returned with operation-specific context. The path is logged at debug level after a successful write.

### update_version

`update_version(new_version)` loads the current model, replaces `current_version`, sets `last_updated` to the current UTC timestamp in RFC 3339 format, and saves the result.

The method logs the new version at info level after persistence succeeds. Because it starts with `get`, it also works when no prior state file exists.

### reconcile_version

`reconcile_version(running_version)` compares the persisted `current_version` with the version reported by the running binary.

- If both versions match, no write occurs.
- If they differ, the persisted version is replaced and `last_updated` is refreshed.
- The reconciliation is logged at info level when a change is required.

This operation is intentionally idempotent. Repeated startup checks do not rewrite the file when the persisted version already describes the running executable.

### set_update_status

`set_update_status(status, target_version)` records the client update state and the optional version being targeted. It also sets `last_update_check` to the current UTC timestamp before saving.

The method updates the state as one model write, so status, target version, and check time remain associated with the same observation.

### set_binary_path

`set_binary_path(binary_path)` updates the persisted location of the client executable and saves the model. The service treats the path as metadata: it does not validate, copy, move, or execute the referenced binary.

## Persisted State Model

The service persists an `OpenFrameClientInfo` model from the OpenFrame client library's model layer. The service directly manages these fields:

| Field | Updated By | Meaning |
| --- | --- | --- |
| `current_version` | `update_version`, `reconcile_version` | Version associated with the installed or running client. |
| `last_updated` | `update_version`, `reconcile_version` | UTC time of the latest version metadata change. |
| `status` | `set_update_status` | Current client update status represented by `ClientUpdateStatus`. |
| `target_version` | `set_update_status` | Optional version selected by the latest update check. |
| `last_update_check` | `set_update_status` | UTC time of the latest update-status observation. |
| `binary_path` | `set_binary_path` | Filesystem path of the client binary. |

The model's default value is important for bootstrap and recovery. The service can create a complete state record incrementally because each mutator reads the existing model, changes only its owned fields, and saves the full representation.

## Data Flow

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Service as Info Service
    participant Directory as Directory Manager
    participant Files as Filesystem Utilities
    participant Disk as Secured JSON File

    Caller->>Service: Construct with Directory Manager
    Service->>Directory: Ensure secured directories
    Directory-->>Service: Directory ready
    Caller->>Service: Update version or status
    Service->>Files: Read JSON or quarantine
    Files->>Disk: Read openframe_client_info.json
    Disk-->>Files: Missing, valid, or corrupt content
    Files-->>Service: Parsed model or default path
    Service->>Files: Serialize and atomic write
    Files->>Disk: Replace JSON file atomically
    Disk-->>Files: Write completed
    Files-->>Service: Success
    Service-->>Caller: Updated result
```

## State Transitions

The service does not expose a state machine of its own. Its persisted record changes through independent, composable mutations. The following flow describes the normal lifecycle of the file.

```mermaid
flowchart TD
    Start["Service Construction"] --> Ensure["Ensure Secured Directory"]
    Ensure --> Missing["No JSON File"]
    Ensure --> Existing["JSON File Exists"]
    Missing --> Default["Use Default Client Info"]
    Existing --> Read["Read JSON or Quarantine"]
    Read --> Valid["Parse Client Info"]
    Read --> Corrupt["Quarantine or Return Error"]
    Default --> Mutate["Apply Version, Status, or Path Change"]
    Valid --> Mutate
    Mutate --> Serialize["Serialize Pretty JSON"]
    Serialize --> Atomic["Atomic Write"]
    Atomic --> Persisted["Persisted Client Info"]
    Corrupt --> Recovery["Caller Handles Read Failure"]
```

## Error Handling And Recovery

The service preserves contextual errors across its filesystem boundary:

- Directory preparation errors identify that the secured directory could not be ensured.
- Read errors identify the configured client information path.
- Serialization errors identify conversion of client information to JSON.
- Write errors identify the destination path.

The read path uses `read_json_or_quarantine`, which is designed to isolate corrupt JSON rather than allowing a malformed file to be silently treated as healthy persisted state. The service then returns the parsed model or its default value according to the helper result. Callers should still treat a returned error as a failed persistence operation and should not assume that a failed save was durable.

## Consistency And Concurrency Characteristics

The implementation provides several useful consistency properties:

- **Single path:** all operations use the path derived during construction.
- **Read-modify-write updates:** mutators preserve fields they do not own by loading the complete model first.
- **Atomic replacement:** saves use `atomic_write`, reducing the chance of truncated JSON.
- **Idempotent reconciliation:** matching versions do not cause a write.
- **Timestamped observations:** version changes and update-status checks receive UTC RFC 3339 timestamps.

The service itself does not expose locking or compare-and-swap semantics. If multiple tasks can mutate the same file concurrently, coordination must be provided by the owning client workflow or by the surrounding filesystem and process model.

## Integration With Client Lifecycle

Typical integration follows this order:

1. Construct a `DirectoryManager` for the client installation.
2. Construct `OpenFrameClientInfoService` during client initialization.
3. Reconcile the persisted version with the running binary version.
4. Record the binary path when installation or relocation establishes it.
5. Record update-check outcomes and target versions during update evaluation.
6. Record the new version after a successful client update.

The service is therefore a shared metadata boundary for startup, installation, and self-update behavior. It does not replace the update launcher, update state service, cleanup service, or platform-specific binary writer; those components own execution and file replacement, while this service records the resulting client facts.

## Operational Considerations

### Storage Location

The exact secured-directory location is platform-dependent and belongs to `DirectoryManager`. Consumers should use the service API rather than reconstructing the path. The file name is fixed as `openframe_client_info.json`.

### Missing State

A missing file is a supported first-run condition. `get` returns the model default, allowing callers to initialize only the fields relevant to their current operation.

### Corrupt State

A corrupt file should be investigated through the quarantine behavior and service logs. Replacing the file manually may discard update history or path metadata. Recovery logic should use the model's default only when that behavior is acceptable for the client lifecycle.

### Version Truth

`reconcile_version` makes the running binary authoritative when the persisted version is stale. This is especially important after an interrupted update, rollback, manual replacement, or launch through a path that differs from the previous installation state.

## Testing And Maintenance Guidance

Tests for this service should verify:

- Construction creates or prepares the secured directory.
- A missing file yields the default model.
- Valid JSON round-trips through `save` and `get`.
- Corrupt JSON follows the quarantine and error contract of the filesystem helper.
- Version updates set both `current_version` and `last_updated`.
- Version reconciliation does not rewrite matching state and does rewrite mismatched state.
- Update status stores both the status and optional target version and refreshes `last_update_check`.
- Binary-path updates preserve unrelated model fields.
- Interrupted or failed writes do not expose partially serialized JSON to a subsequent reader.

When changing the model or persistence format, maintain backward compatibility with existing JSON where possible. Changes to field names, timestamp formats, or default semantics affect startup reconciliation and update recovery even though the service has no network API.

## Source Reference

- [OpenFrame Client Info Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_info_service.rs)
