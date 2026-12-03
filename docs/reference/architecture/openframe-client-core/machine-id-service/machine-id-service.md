# Machine Id Service

## Overview

The Machine Id Service provides a stable, locally generated identity for an OpenFrame client installation. It stores the identity in the client application-support directory, caches it in memory after first use, and mirrors it into the persisted machine-information record so integrated tool agents can discover the same value.

The service is implemented in the OpenFrame OSS Library Rust client and is consumed at runtime by the OpenFrame client included in OpenFrame OSS Tenant. Its identity is deliberately distinct from the server-assigned machine identifier held in agent configuration.

Source implementation: [Machine Id Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_id_service.rs)

## Responsibilities

The Machine Id Service is responsible for:

- Creating a UUIDv4 when no usable local identity exists.
- Reading and validating the identity stored in the `machine_id` file.
- Restoring an identity from persisted machine information after the local file is missing or invalid.
- Writing the identity atomically to the client application-support directory.
- Caching the identity for fast, process-local access.
- Keeping the persisted machine-information record synchronized with the file-backed identity.
- Replacing a restored identity when the client is determined to represent a new machine.

The service does not contact a server, assign the server-side machine identifier, or expose an HTTP endpoint. It is a local persistence and identity-coordination service.

## Position in the Client

The module belongs to the `openframe-client` service layer of the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library. The OpenFrame OSS Tenant packages and runs that client as part of its client-facing deployment.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Service["Machine Id Service"]
    Service --> Cache["In-Memory UUID Cache"]
    Service --> File["Application-Support machine_id File"]
    Service --> MachineInfo["Persisted Machine Information"]
    MachineInfo --> Tools["Integrated Tool Agents"]
```

The service depends on three local facilities from the client library:

| Facility | Role |
| --- | --- |
| `DirectoryManager` | Supplies the application-support directory used to construct the `machine_id` path. |
| `machine_info_persistence` | Reads and writes the shared persisted machine-information record, including its optional local machine ID. |
| `atomic_write` | Writes the file in a replacement-safe manner rather than writing directly into the destination. |

## Identity Model

The service maintains three related representations of one local identity:

1. **File-backed identity** — the canonical local file is named `machine_id` under the application-support directory.
2. **Cached identity** — an optional string held behind an `RwLock`, initially absent and populated by `get_or_create`.
3. **Machine-information copy** — an optional `local_machine_id` value in the persisted machine-information record, used as a recovery source and shared with integrated tool agents.

The value is normalized by parsing it as a UUID and returning its canonical string form. A valid identity is therefore expected to be a UUID, normally generated with `Uuid::new_v4`.

The public header constant is:

```rust
pub const MACHINE_ID_HEADER: &str = "x-machine-id";
```

This constant names the protocol header associated with the identity. The service itself only manages the local value; callers are responsible for using the value in outbound communication where appropriate.

## Data Flow

```mermaid
flowchart TD
    Request["Request Machine ID"] --> Cached{{"Cached ID Available?"}}
    Cached -->|"Yes"| ReturnCached["Return Cached ID"]
    Cached -->|"No"| ReadFile["Read machine_id File"]
    ReadFile --> Valid{{"Valid UUID?"}}
    Valid -->|"Yes"| SaveCopy["Save ID With Machine Information"]
    Valid -->|"No"| ReadSaved["Read Persisted Machine Information"]
    ReadSaved --> SavedValid{{"Valid Saved UUID?"}}
    SavedValid -->|"Yes"| Restore["Restore Saved UUID to File"]
    SavedValid -->|"No"| Generate["Generate UUIDv4"]
    Generate --> Write["Atomically Write File"]
    Restore --> Write
    Write --> SaveCopy
    SaveCopy --> Cache["Update In-Memory Cache"]
    Cache --> Return["Return ID"]
    ReturnCached --> Return
```

## Type And State

### `MachineIdService`

`MachineIdService` is cloneable and contains:

- `file_path: PathBuf` — the application-support path ending in `machine_id`.
- `cached_id: Arc<RwLock<Option<String>>>` — the process-local cache shared by clones.
- `saved: Arc<dyn SavedMachineId>` — the persistence adapter used to read and save the machine-information copy.

The persistence adapter is hidden behind the crate-private `SavedMachineId` trait. The production implementation, `PersistedMachineInfoStore`, delegates to `machine_info_persistence`. This separation also allows tests to supply an alternate saved-ID implementation without changing the service’s file behavior.

### Construction

`new(directory_manager)` builds the production service. It derives the file path by joining the application-support directory with `machine_id`, initializes an empty cache, and installs `PersistedMachineInfoStore` as the persistence adapter.

The crate-private `with_saved` constructor performs the same setup with an injected `SavedMachineId` implementation. It is intended for internal testing and controlled substitution rather than external callers.

## Public Operations

| Operation | Behavior | Side Effects |
| --- | --- | --- |
| `get_or_create()` | Returns the cached ID, a valid file ID, a restored saved ID, or a newly generated UUID in that order. | May read or write local state, save the ID with machine information, and populate the cache. |
| `get()` | Returns only the cached value. | None. Returns an empty string until `get_or_create()` has populated the cache. |
| `renew_if_restored(restored)` | Generates a replacement ID only when the supplied value equals the currently resolved ID. | Atomically replaces the file and updates the cache. |
| `keep_with_machine_info()` | Reads the file and saves it into persisted machine information if readable. | May update the machine-information record; ignores file-read failure. |

### `get_or_create`

This is the primary operation. Its resolution sequence is:

1. Acquire a read lock and return the cached value if present.
2. Read `machine_id` and validate its contents as a UUID.
3. If the file is unavailable or invalid, attempt recovery from persisted machine information.
4. If the saved value is absent or invalid, generate a UUIDv4.
5. Atomically write a restored or generated value to the file.
6. Save the resulting value into persisted machine information.
7. Acquire a write lock and cache the value.
8. Return the value.

A file that exists but cannot be read or does not contain a valid UUID produces a warning before recovery or generation. A valid existing file is reused and logged at debug level.

### `get`

`get` is intentionally a cache-only accessor. It does not perform I/O, recovery, generation, or initialization. Consumers that require a value must call `get_or_create` first; otherwise, an empty string is returned.

### `renew_if_restored`

This operation supports restoration scenarios. It first resolves the current identity through `get_or_create`. If the optional `restored` argument is not exactly equal to that identity, the operation does nothing. When it matches, the service generates a new UUIDv4, atomically writes it, and replaces the cached value.

The method does not explicitly call `saved.save` after replacement. The normal synchronization path can subsequently be invoked through `keep_with_machine_info` when the new identity must also be copied into persisted machine information.

### `keep_with_machine_info`

This best-effort synchronization operation reads and validates the file, then passes the value to the persistence adapter. If the file cannot be read or is invalid, the method returns without changing persisted machine information. It does not populate the in-memory cache.

## Persistence And Recovery

The file and machine-information copies provide complementary recovery paths:

```mermaid
sequenceDiagram
    participant Caller
    participant Service
    participant Cache
    participant File
    participant Info
    Caller->>Service: get_or_create()
    Service->>Cache: Read cached ID
    alt Cache is empty
        Service->>File: Read and validate machine_id
        alt File contains a valid UUID
            File-->>Service: Existing UUID
        else File is missing or invalid
            Service->>Info: Read local_machine_id
            alt Saved value is a valid UUID
                Info-->>Service: Saved UUID
                Service->>File: Atomically restore UUID
            else No valid saved value
                Service->>Service: Generate UUIDv4
                Service->>File: Atomically write UUID
            end
        end
        Service->>Info: Save resolved UUID
        Service->>Cache: Store resolved UUID
    end
    Service-->>Caller: UUID string
```

`PersistedMachineInfoStore::read` treats machine-information read failures as unavailable recovery data and logs at debug level. Its `save` implementation:

- Reads the current machine-information record.
- Returns without writing if no record exists.
- Returns without writing if the value is already equal.
- Sets `local_machine_id` otherwise.
- Logs a warning if writing the updated record fails.

This makes recovery tolerant of missing or temporarily unreadable persisted metadata while preserving the file-backed identity whenever possible.

## File Validation And Atomicity

The private `read` method reads the entire `machine_id` file, trims surrounding whitespace, parses the result with `Uuid::parse_str`, and returns the canonical UUID string. Any read or validation error includes the file path in its context.

The private `write` method delegates to `atomic_write`. This avoids exposing a partially written identity to another process and supports the shared application-support-directory design used by integrated tool agents.

## Concurrency And Instance Sharing

The cache is stored in `Arc<RwLock<Option<String>>>`, so cloned service instances share the same in-memory value. Read access is used for fast lookups, while initialization and renewal acquire a write lock when replacing the cached value.

The service does not use a process-wide generation lock around the complete read-or-create sequence. File writes are delegated to the atomic-write utility, and callers should treat `get_or_create` as the supported initialization boundary rather than independently manipulating the `machine_id` file.

## Operational Scenarios

### First Client Start

- The cache is empty.
- The `machine_id` file is absent.
- Persisted machine information has no valid local ID.
- The service generates a UUIDv4, writes it atomically, saves it with machine information, and caches it.

### Normal Restart

- The cache starts empty for the new process.
- The existing file contains a valid UUID.
- The service reuses the file value, saves the same value if needed, and caches it.

### File Loss With Persisted Metadata

- The file is missing or unreadable.
- Persisted machine information contains a valid `local_machine_id`.
- The service restores that value to the file instead of generating a new identity.

### Corrupt File And No Recovery Value

- The file is present but fails UUID validation.
- No valid saved value is available.
- The service logs the recovery condition, generates a new UUIDv4, and replaces the file atomically.

### Restored Installation Becomes A New Machine

- A caller supplies a restored identity to `renew_if_restored`.
- If it matches the currently resolved identity, the service generates and caches a replacement identity.
- If it does not match, no change is made.

## Logging And Error Behavior

The service uses structured tracing levels to distinguish expected recovery conditions from failures:

- `debug` for cached reuse and machine-information read failures.
- `info` for successful restoration and UUID generation.
- `warn` when an existing file triggers recovery or when saving machine information fails.
- `Result` errors for file reads, UUID validation, and atomic writes performed by `get_or_create` and `renew_if_restored`.

`keep_with_machine_info` is deliberately best effort and suppresses file-read errors. Persistence-adapter failures during save are logged rather than returned, so the resolved file-backed identity remains usable even if the secondary copy cannot be updated.

## Integration Considerations

- Use `get_or_create` when a caller needs a guaranteed identity.
- Use `get` only when the caller intentionally requires a non-blocking, cache-only lookup.
- Treat the local machine ID as distinct from the server-assigned machine ID in agent configuration.
- Preserve access to the shared application-support directory for the client and integrated tool agents.
- Do not parse or construct a replacement format: the service requires UUID-compatible values.
- After a renewal, use the machine-information synchronization path when the new identity must be available to integrated tools.
- Do not assume that a successful cache read proves the file or machine-information copy has been refreshed; the cache is process-local.

## Component Reference

| Component | Purpose |
| --- | --- |
| `MachineIdService` | Public service object coordinating identity resolution, caching, persistence, and renewal. |
| `new` | Creates a production service using the directory manager and persisted machine-information store. |
| `get_or_create` | Resolves and initializes the local identity. |
| `get` | Returns the cached identity or an empty string. |
| `renew_if_restored` | Replaces a matching restored identity with a new UUIDv4. |
| `keep_with_machine_info` | Copies the file-backed identity into persisted machine information. |
| `SavedMachineId` | Internal abstraction for reading and saving the recovery copy. |
| `PersistedMachineInfoStore` | Production `SavedMachineId` implementation backed by machine-information persistence. |
| `MACHINE_ID_HEADER` | Public header-name constant, `x-machine-id`. |

## Testing Focus

The module includes a dedicated test module through `machine_id_service_tests.rs`. Tests for this service should cover:

- Cache hits and the empty initial cache behavior.
- Reuse of a valid file-backed UUID.
- Rejection of malformed or empty file contents.
- Restoration from valid persisted machine information.
- Generation when both storage locations lack a valid UUID.
- Atomic file replacement during restoration and generation.
- Synchronization through `keep_with_machine_info`.
- Renewal only when the supplied restored value matches the current identity.
- Shared cache behavior across cloned `MachineIdService` instances.
- Persistence read and write failures without losing the usable local identity.
