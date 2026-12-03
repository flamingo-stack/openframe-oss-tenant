# Services Openframe Client Info

The Services Openframe Client Info module provides the durable local state for an OpenFrame client installation. It stores the running or installed client version, update target, update status, binary location, and update timestamps in a secured JSON file.

The module is implemented by `OpenFrameClientInfoService` in the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library version `7.0.11`. The service is used by the OpenFrame client process at runtime; it is not an HTTP endpoint or a remote persistence layer.

## Purpose and Responsibilities

The Services Openframe Client Info module has five responsibilities:

- Establish the secured storage location for client metadata.
- Read client metadata and provide a default model when the file is absent.
- Persist metadata using an atomic replacement operation.
- Track the current client version and reconcile it with the running binary.
- Track update state, target version, binary path, and update timestamps.

The module deliberately keeps the persistence boundary small. Callers work with the `OpenFrameClientInfo` model, while the service owns file naming, serialization, recovery-aware reads, and update timestamps.

## Module Position

The module belongs to the OpenFrame client’s service layer. It combines three library capabilities:

- `OpenFrameClientInfoService`, from `openframe_client_info_service.rs`, coordinates reads and writes.
- `OpenFrameClientInfo`, from the client model layer, defines the persisted fields.
- `DirectoryManager` and the file utilities provide secured-directory resolution, directory creation, JSON recovery behavior, and atomic writes.

The implementation source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_info_service.rs).

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> InfoService["OpenFrame Client Info Service"]
    InfoService --> ClientModel["OpenFrame Client Info Model"]
    InfoService --> DirectoryManager["Directory Manager"]
    InfoService --> JsonReader["Recovery-Aware JSON Reader"]
    InfoService --> AtomicWriter["Atomic File Writer"]
    DirectoryManager --> SecuredDirectory["Secured Client Directory"]
    JsonReader --> InfoFile["openframe_client_info.json"]
    AtomicWriter --> InfoFile
```

## Persisted Model

`OpenFrameClientInfo` contains the following fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `current_version` | `String` | Version currently recorded for the OpenFrame client. |
| `target_version` | `Option<String>` | Version targeted by the most recent or active update operation. |
| `status` | `ClientUpdateStatus` | Update lifecycle status represented by the client model’s status enum. |
| `binary_path` | `String` | Path to the client binary. |
| `last_update_check` | `Option<String>` | RFC 3339 timestamp of the most recent update-status change. |
| `last_updated` | `Option<String>` | RFC 3339 timestamp of the most recent version change. |

The service serializes this model as pretty-printed JSON. The implementation does not define the status enum values itself; consumers should use the `ClientUpdateStatus` definition from the model layer when interpreting `status`.

## Storage Layout

When constructed, the service derives its file path from `DirectoryManager::secured_dir()`:

```text
secured directory/openframe_client_info.json
```

The exact secured-directory location is platform-specific and belongs to `DirectoryManager`. `OpenFrameClientInfoService::new` also calls `ensure_directories`, so the secured directory is prepared before the service returns successfully.

```mermaid
flowchart TD
    Construct["Construct Service"] --> Resolve["Resolve Secured Directory"]
    Resolve --> Ensure["Ensure Directory Exists"]
    Ensure --> Join["Append openframe_client_info.json"]
    Join --> Ready["Service Ready"]
```

## Public API

### `new`

`new(directory_manager: DirectoryManager) -> Result<Self>` creates a service with a path under the directory manager’s secured directory. It fails when the secured directory cannot be prepared and adds the context `Failed to ensure secured directory exists` to the error.

### `get`

`get() -> Result<OpenFrameClientInfo>` reads the JSON file through `read_json_or_quarantine`.

Behavior is intentionally tolerant of first startup:

- A missing file produces the model’s default value.
- A valid file produces its deserialized `OpenFrameClientInfo` value.
- A malformed file is handled by the recovery-aware file utility, which may quarantine the invalid file; any resulting read failure is returned with the file path in the error context.
- The method logs a debug message when the file is missing.

The service does not create the file as a side effect of `get`; persistence occurs through `save` or one of the mutating convenience methods.

### `save`

`save(info: &OpenFrameClientInfo) -> Result<()>` serializes the supplied model with pretty JSON and writes it using `atomic_write`.

The atomic writer creates a temporary file in the target directory, flushes it, and replaces the destination atomically. This reduces the chance that an interrupted write leaves a partially written client-info file. The service logs the destination at debug level after a successful write.

Serialization failures receive the context `Failed to serialize OpenFrame client info to JSON`. Write failures include the destination path in their error context.

### `update_version`

`update_version(new_version: String) -> Result<()>` loads the current model, replaces `current_version`, sets `last_updated` to the current UTC time in RFC 3339 format, and saves the result.

This method records an explicit version update and emits an informational log containing the new version.

### `reconcile_version`

`reconcile_version(running_version: &str) -> Result<()>` compares the stored `current_version` with the version reported by the running binary.

- If the values match, it does nothing.
- If they differ, it updates `current_version`, records a new `last_updated` timestamp, and persists the corrected model.

This makes startup or runtime reconciliation idempotent: repeated calls with the same running version do not rewrite the file.

### `set_update_status`

`set_update_status(status: ClientUpdateStatus, target_version: Option<String>) -> Result<()>` updates the model’s status and target version, then records the current UTC time in `last_update_check` before saving.

Passing `None` for `target_version` clears the previously recorded target. The method does not infer a target version from the status and does not modify `last_updated`.

### `set_binary_path`

`set_binary_path(binary_path: String) -> Result<()>` replaces the stored binary path and persists the model. It does not change either timestamp or update status.

## Read And Write Flow

All convenience mutators follow the same read-modify-write pattern. Consequently, an error reading the existing file prevents the mutation from being saved, while an error during serialization or atomic replacement is returned to the caller.

```mermaid
sequenceDiagram
    participant Caller as Client Runtime
    participant Service as Info Service
    participant Reader as JSON Reader
    participant Writer as Atomic Writer
    participant Disk as Client Info File
    Caller->>Service: Request read or update
    Service->>Reader: Read JSON with recovery
    Reader->>Disk: Load openframe_client_info.json
    Disk-->>Reader: Missing or parsed content
    Reader-->>Service: Model or read error
    Service->>Service: Apply requested field changes
    Service->>Writer: Serialize and atomically write
    Writer->>Disk: Replace file after flush
    Disk-->>Writer: Write result
    Writer-->>Service: Success or error
    Service-->>Caller: Result
```

## Version Reconciliation Flow

Version reconciliation is the main consistency operation exposed by the module. It compares persisted state with an authoritative running-version value rather than blindly writing on every invocation.

```mermaid
flowchart TD
    Start["Receive Running Version"] --> Read["Load Persisted Client Info"]
    Read --> Compare{"Versions Match?"}
    Compare -->|"Yes"| NoChange["Return Without Writing"]
    Compare -->|"No"| Replace["Replace Current Version"]
    Replace --> Timestamp["Set Last Updated Timestamp"]
    Timestamp --> Persist["Atomically Save Model"]
    Persist --> Done["Return Result"]
    NoChange --> Done
```

## Update-State Flow

Update status is recorded independently from version reconciliation. A caller can record a target version and status before the binary changes, then later reconcile the running version after a successful launch.

```mermaid
flowchart LR
    Check["Update Check"] --> Status["Set Status"]
    Status --> Target["Set Target Version"]
    Target --> CheckTime["Record Last Update Check"]
    CheckTime --> Persist["Persist Client Info"]
    Persist --> Launch["Client Update Lifecycle"]
    Launch --> Reconcile["Reconcile Running Version"]
    Reconcile --> Current["Record Current Version"]
```

The diagram describes the storage contract exposed by this module. The actual update orchestration is outside this module and is responsible for deciding when to invoke these operations.

## Error Handling And Recovery

The service uses `anyhow::Result` for construction, reads, serialization, and writes. Errors are enriched at the boundary where additional context is available:

- Directory preparation errors identify failure to ensure the secured directory.
- File read errors identify the client-info path.
- Serialization errors identify conversion to JSON.
- File write errors identify the client-info path.

Reads use `read_json_or_quarantine`, rather than deserializing raw bytes directly. This allows the shared filesystem utility to distinguish a missing file from a parse failure and to apply its quarantine behavior to corrupt JSON. The service then falls back to `OpenFrameClientInfo::default()` only for a missing or otherwise non-parsed result represented by the utility; it does not silently suppress an ordinary I/O error.

Writes use an atomic temporary-file replacement and therefore avoid exposing a partially serialized model to another reader. The persisted file is formatted as human-readable JSON, while the write operation remains safe against interrupted replacement.

## Logging And Observability

The module emits the following operational signals:

- Debug logging when the client-info file is missing and defaults are returned.
- Debug logging after a successful save, including the file path.
- Informational logging when `update_version` records a new version.
- Informational logging when `reconcile_version` detects and corrects a mismatch.

The service itself does not publish messages, expose metrics, or contact a remote service. Higher-level client services can use the stored state when reporting installation or update information.

## Concurrency And Consistency Considerations

The service is cloneable and its methods are asynchronous, but the shown implementation does not provide an in-memory lock around the read-modify-write sequence. Callers that may mutate the same file concurrently should coordinate those operations at a higher layer.

Atomic replacement protects each individual save from partial-file visibility. It does not merge concurrent updates: two overlapping mutations can still follow stale reads and cause the later write to overwrite fields changed by the earlier write. The safest usage pattern is to serialize mutations through the owning service or update coordinator.

## Runtime Scenarios

### First Startup

1. Construct `OpenFrameClientInfoService` with a `DirectoryManager`.
2. The service ensures the secured directory exists.
3. Call `get`.
4. If no file exists, receive the default `OpenFrameClientInfo` model.
5. Save initial metadata when the caller has authoritative values.

### Successful Client Update

1. Record the update status and optional target version with `set_update_status`.
2. Update the binary or complete the surrounding update workflow.
3. On the next startup or version check, call `reconcile_version` with the running binary version.
4. The service persists the running version only if it differs from the stored version.
5. Set the binary path independently when installation layout changes.

### Corrupt Metadata File

1. Call `get`.
2. The shared JSON utility detects invalid content and applies its quarantine behavior.
3. If the utility returns a non-parsed result that represents unavailable client info, the service returns the model default.
4. If the utility reports an I/O failure, the service returns an error with the affected path.
5. A later `save` can recreate a valid file through atomic replacement.

## Component Inventory

| Component | Role |
| --- | --- |
| `OpenFrameClientInfoService` | Owns the client-info path and coordinates persistence operations. |
| `new` | Initializes the path and ensures the secured directory. |
| `get` | Reads and parses persisted client information. |
| `save` | Serializes and atomically persists a model. |
| `update_version` | Records a new version and update timestamp. |
| `reconcile_version` | Corrects persisted version state when it differs from the running version. |
| `set_update_status` | Records status, target version, and update-check timestamp. |
| `set_binary_path` | Records the client binary location. |
| `OpenFrameClientInfo` | Persisted data contract. |
| `DirectoryManager` | Supplies the secured directory and creates required directories. |
| `read_json_or_quarantine` | Shared recovery-aware JSON reader. |
| `atomic_write` | Shared durable file replacement primitive. |

## Testing Boundary

The source file declares a colocated test module at `openframe_client_info_service_tests.rs`. The service’s test boundary is therefore expected to cover path initialization, missing-file defaults, successful serialization and reads, version mutation, reconciliation behavior, update-status timestamps, binary-path persistence, and failures from directory, serialization, or filesystem operations.

Because the implementation depends on shared directory and filesystem utilities, tests should also preserve the distinction between a missing file, quarantined invalid JSON, and an underlying I/O error.

## Source Reference

The implementation documented here comes from the OpenFrame OSS Library artifact `openframe_agent_lib`, pinned by this repository at version `v0.0.5` for the Cargo dependency. The source file used for this documentation is [openframe_client_info_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_info_service.rs).
