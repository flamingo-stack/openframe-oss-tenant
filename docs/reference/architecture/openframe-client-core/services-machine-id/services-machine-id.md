# Services Machine Id

The Services Machine Id module provides the OpenFrame client with a stable, locally generated identity for the machine on which the client runs. It stores the identity in the shared application-support directory, caches it in memory, and mirrors it into persisted machine information so integrated tool agents can recover and use the same value.

The module is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned by this repository at version `v0.0.5`. The source file is [machine_id_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_id_service.rs).

## Purpose and Scope

Services Machine Id manages a client-local UUID. It is deliberately distinct from the server-assigned machine identifier held in agent configuration. Its responsibilities are to:

- Load and validate an existing machine ID.
- Restore a valid ID from persisted machine information when the primary file is unavailable or invalid.
- Generate a UUID v4 when no valid identity can be recovered.
- Persist the identity atomically in the application-support directory.
- Cache the identity for repeated reads during the client process.
- Preserve the identity in shared machine information for integrated agents.
- Replace an identity when a restored machine must be treated as a new machine.

The module does not authenticate the client, register an agent, publish heartbeat messages, or assign a server-side identity. Those responsibilities belong to the surrounding client services.

## Position in the Client

The service is part of the OpenFrame client service layer. `DirectoryManager` supplies the application-support directory, while platform machine-information persistence provides a secondary recovery location. The resulting ID can be consumed by adjacent services such as machine heartbeat publishing and agent configuration, but this module itself has no network or messaging dependency.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> MachineId["Services Machine Id"]
    MachineId --> Directory["Directory Manager"]
    Directory --> IdFile["Application-Support machine_id File"]
    MachineId --> MachineInfo["Persisted Machine Information"]
    MachineId --> Cache["In-Memory UUID Cache"]
    MachineId -.-> Heartbeat["Machine Heartbeat Services"]
    MachineId -.-> Configuration["Agent Configuration Services"]
    MachineInfo --> IntegratedAgents["Integrated Tool Agents"]
```

Dashed edges indicate a surrounding integration point inferred from the client module structure; the machine ID service exposes the identity but does not itself invoke those services.

## Architecture

`MachineIdService` is a cloneable façade around three pieces of state:

| Element | Responsibility |
| --- | --- |
| `file_path` | Points to `machine_id` under `DirectoryManager::app_support_dir()`. |
| `cached_id` | An `Arc<RwLock<Option<String>>>` containing the identity after initialization. |
| `saved` | An `Arc`-backed persistence abstraction used to read and save the ID in machine information. |

The production constructor, `new`, uses `PersistedMachineInfoStore` as the `SavedMachineId` implementation. The crate-private `with_saved` constructor allows tests to replace that persistence dependency without changing the service’s file behavior.

```mermaid
classDiagram
    class MachineIdService {
        -PathBuf file_path
        -RwLock cached_id
        -SavedMachineId saved
        +new(directory_manager) MachineIdService
        +get_or_create() Result~String~
        +get() String
        +renew_if_restored(restored) Result
        +keep_with_machine_info()
    }
    class SavedMachineId {
        <<trait>>
        +read() Option~String~
        +save(id)
    }
    class PersistedMachineInfoStore {
        +read() Option~String~
        +save(id)
    }
    class DirectoryManager {
        +app_support_dir() PathBuf
    }
    MachineIdService --> SavedMachineId
    PersistedMachineInfoStore ..|> SavedMachineId
    MachineIdService --> DirectoryManager
```

## Identity Storage Model

The service uses two persistence locations with different roles:

1. **Primary file** — `machine_id` in the application-support directory. This is the canonical local file used by `read` and `write`.
2. **Machine information** — the `local_machine_id` field read and written through `platform::machine_info_persistence`. This is a recovery copy shared with integrated tool agents.

Writes to the primary file use `atomic_write`, which prevents readers from observing a partially written UUID. Machine information is updated only when it can be read successfully, and an unchanged ID is not written again.

```mermaid
flowchart TD
    Start["Identity Requested"] --> CacheCheck{{"Cached ID Available?"}}
    CacheCheck -->|"Yes"| ReturnCache["Return Cached UUID"]
    CacheCheck -->|"No"| PrimaryRead["Read machine_id File"]
    PrimaryRead --> Valid{{"Valid UUID?"}}
    Valid -->|"Yes"| SaveCopy["Save to Machine Information"]
    Valid -->|"No"| RecoveryRead["Read Saved Machine Information"]
    RecoveryRead --> RecoveryValid{{"Valid UUID?"}}
    RecoveryValid -->|"Yes"| Restore["Atomically Restore UUID File"]
    RecoveryValid -->|"No"| Generate["Generate UUID v4"]
    Generate --> Write["Atomically Write UUID File"]
    Restore --> SaveCopy
    Write --> SaveCopy
    SaveCopy --> Cache["Update In-Memory Cache"]
    Cache --> ReturnId["Return UUID"]
```

## Initialization and Retrieval

### `new`

`new` derives the primary file path from the supplied `DirectoryManager` and installs the production machine-information store. Construction does not read the filesystem or generate an ID. The cache remains empty until `get_or_create` is called.

### `get_or_create`

`get_or_create` is the normal initialization entry point:

1. It checks the read lock-protected cache and returns immediately when an ID is already cached.
2. It calls the private `read` method to read and validate the primary file.
3. If the file is absent, unreadable, or contains a value that is not a UUID, it calls `restore_or_generate`.
4. Recovery first accepts a saved machine-information value only when `Uuid::parse_str` validates it.
5. If recovery fails, it generates a UUID v4 and writes it to the primary file.
6. It saves the selected ID to machine information, updates the cache, and returns the ID.

A failure to read the existing file is therefore recoverable when a valid secondary copy exists. If neither location contains a valid identity, the service creates a new one.

### `get`

`get` returns only the cached value. Before `get_or_create` has initialized the service, it returns an empty string. It does not perform filesystem I/O, recovery, validation, or generation.

This distinction matters for callers that need a guaranteed identity: they should use `get_or_create`, not rely on `get` as an initialization operation.

## Restoration and Renewal

### `renew_if_restored`

`renew_if_restored` supports workflows in which a machine image or installation has been restored from another machine:

1. It ensures that the current ID exists by calling `get_or_create`.
2. It compares the optional `restored` value with the current ID.
3. If the values differ, it leaves the current identity unchanged.
4. If they match, it generates and atomically writes a new UUID v4 and updates the cache.

The renewal path intentionally does not call `saved.save` after creating the replacement. The existing implementation updates the primary file and cache; callers that need the replacement mirrored into machine information can call `keep_with_machine_info` afterward.

### `keep_with_machine_info`

`keep_with_machine_info` reads the primary file and copies a valid value into machine information. Errors are ignored at the service boundary, making this method suitable for best-effort synchronization. It does not initialize a missing file and does not update the in-memory cache.

## Operational Flows

### Normal Startup

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Service as Services Machine Id
    participant File as machine_id File
    participant Info as Machine Information
    Runtime->>Service: get_or_create()
    Service->>Service: Check cached_id
    Service->>File: Read and validate UUID
    File-->>Service: Existing UUID
    Service->>Info: Save local_machine_id
    Service->>Service: Cache UUID
    Service-->>Runtime: Return UUID
```

### Recovery After File Loss or Corruption

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Service as Services Machine Id
    participant File as machine_id File
    participant Info as Machine Information
    Runtime->>Service: get_or_create()
    Service->>File: Read file
    File-->>Service: Read error or invalid UUID
    Service->>Info: Read local_machine_id
    Info-->>Service: Valid saved UUID
    Service->>File: Atomic restore
    Service->>Info: Save selected UUID
    Service-->>Runtime: Return restored UUID
```

If machine information also lacks a valid UUID, the service generates a UUID v4 instead of returning an error from the identity-selection path. Errors from the final atomic write remain errors because the service cannot safely claim an identity it could not persist.

## API Reference

| Component | Behavior |
| --- | --- |
| `MachineIdService::new` | Creates a service using the application-support directory and production persistence implementation. |
| `MachineIdService::get_or_create` | Returns the cached ID, reads and validates the primary file, restores from machine information, or generates a UUID v4. |
| `MachineIdService::get` | Returns the cached ID or an empty string without performing initialization. |
| `MachineIdService::renew_if_restored` | Generates a replacement UUID when the supplied restored ID equals the current identity. |
| `MachineIdService::keep_with_machine_info` | Best-effort copy of the primary-file ID into persisted machine information. |
| `SavedMachineId::read` | Abstracts retrieval of a saved machine ID for recovery. |
| `SavedMachineId::save` | Abstracts persistence of the selected ID in machine information. |
| `MACHINE_ID_HEADER` | Exposes the protocol header name `x-machine-id` for code that transports the identity. |

The private `read`, `write`, and `restore_or_generate` methods contain the file validation, atomic persistence, and fallback-selection mechanics. The crate-private `with_saved` constructor exists to inject a test persistence implementation.

## Concurrency and Error Handling

The cache is shared through `Arc` and protected by `RwLock`, allowing cloned service handles to observe the same initialized value. Cache reads are fast and avoid repeated filesystem access. The implementation assumes lock poisoning is not expected and unwraps the lock results.

Filesystem operations carry contextual paths through `anyhow::Context`. A malformed primary file is treated as a reason to recover or generate, while a failure to write the selected identity is returned to the caller. Reading or writing the machine-information copy is deliberately best effort: read failures are logged at debug level, and save failures are logged at warning level without preventing use of a valid primary identity.

The service logs generated, restored, and replaced identities at informational level, and logs the old file problem at warning level when a primary file exists but cannot be used. Operators should treat the UUID as an identifier rather than a secret because the implementation logs it during lifecycle events.

## Integration Considerations

- Initialize the service with `get_or_create` before code needs a guaranteed machine identity.
- Use `get` only when an empty value is an acceptable indication that initialization has not occurred.
- Keep the application-support directory stable across client restarts so the primary identity remains stable.
- Invoke `renew_if_restored` when image restoration or cloning semantics require the new machine to receive a distinct identity.
- Use `keep_with_machine_info` when a replacement or externally changed primary identity must be mirrored into the recovery copy.
- Do not confuse this local UUID with the server-assigned machine ID stored in agent configuration.
- Treat failures to atomically write the primary file as operational failures, because persistence is required for stable identity across restarts.

## Source and Ownership

The module runs as part of this repository’s OpenFrame client but is supplied by OpenFrame OSS Library through the `openframe_agent_lib` Cargo artifact. The implementation documented here corresponds to the pinned source revision linked above; changes to that upstream source can alter behavior independently of the tenant service configuration.
