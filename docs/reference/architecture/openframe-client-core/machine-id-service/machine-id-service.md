# Machine Id Service

The Machine Id Service provides the OpenFrame client with a locally generated, persistent machine identity. It stores the identity in the shared application-support directory, caches it for the lifetime of the process, and mirrors it into persisted machine information so integrated tool agents can recover the same identity.

The implementation is supplied by the `openframe_agent_lib` artifact in OpenFrame OSS Library and runs as part of the OpenFrame client in OpenFrame OSS Tenant. Its source is [machine_id_service.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/machine_id_service.rs).

## Purpose And Scope

Machine Id Service manages a **local** machine identity. This identity is distinct from the server-assigned machine identity held in the agent configuration. The local identity is intended to be stable across normal client restarts and available to integrated agents such as MeshCentral and Fleet.

The service is responsible for:

- Reading a valid persisted UUID from the machine identity file.
- Generating a UUID when no usable identity exists.
- Restoring an identity from persisted machine information after the primary file is lost or unreadable.
- Caching the identity for fast, process-local access.
- Saving the active identity alongside machine information.
- Replacing an identity when a restored installation is recognized as a new machine.

It does not authenticate the client, register the agent, or determine the server-assigned machine identity. Those concerns belong to the surrounding client services.

## Architectural Context

Machine Id Service sits between platform persistence and higher-level client services. `DirectoryManager` supplies the application-support location, `machine_info_persistence` provides a recovery copy, and the filesystem utility performs atomic writes.

```mermaid
flowchart LR
    ClientServices["OpenFrame Client Services"] --> MachineId["Machine Id Service"]
    MachineId --> Cache["Process Cache"]
    MachineId --> IdentityFile["Application Support machine_id"]
    MachineId --> MachineInfo["Persisted Machine Information"]
    DirectoryManager["Directory Manager"] --> MachineId
    AtomicWrite["Atomic File Write"] --> IdentityFile
    MachineInfo --> Recovery["Restore Candidate"]
    Recovery --> MachineId
```

The implementation comes from `openframe_agent_lib`, while the tenant application supplies the runtime in which the client service is constructed and used. The service has no network dependency and does not publish an event when the identity changes.

## Identity Storage Model

The service maintains three representations of the same active identity:

| Representation | Location | Role |
| --- | --- | --- |
| Primary file | The application-support directory, in a file named `machine_id` | Durable source used during normal startup and future process launches |
| Recovery copy | `PersistedMachineInfo.local_machine_id` | Recovery source when the primary file is missing, unreadable, or invalid |
| In-memory cache | A read-write lock containing an optional string | Fast process-local source after initialization |

The primary file contains the UUID text, trimmed before validation. The service writes it through `atomic_write`, which prevents callers from observing a partially written identity.

The recovery copy is best effort. A failure to read or update persisted machine information is logged, but it does not prevent the primary identity from being returned when that identity is available.

## Core Components

### Machine Id Service

`MachineIdService` is a cloneable service object containing:

- `file_path`, derived from `DirectoryManager.app_support_dir()` and the `machine_id` filename.
- `cached_id`, an `Arc` around an `RwLock<Option<String>>`.
- `saved`, an `Arc` containing the recovery-store abstraction.

The cloneable, reference-counted design allows multiple client components to share the same cache and persistence behavior without duplicating the identity.

### Saved Machine Id Abstraction

The private `SavedMachineId` trait separates identity management from the recovery store. Its two operations are:

- `read`, which returns an optional saved identity.
- `save`, which records the active identity.

The production implementation, `PersistedMachineInfoStore`, delegates to platform machine-information persistence. This abstraction also allows unit tests to inject an isolated store through `with_saved`.

### Machine Identity Header

The module defines `MACHINE_ID_HEADER` with the value `x-machine-id`. The constant provides the canonical header name for consumers that need to associate requests or messages with the local identity. The service itself only manages the identity value and does not perform HTTP header construction.

## Public Operations

| Operation | Behavior | Error behavior |
| --- | --- | --- |
| `new(directory_manager)` | Creates a service using the production machine-information store and a path under the application-support directory. | Construction itself does not access the filesystem. |
| `get_or_create()` | Returns the cached ID, reads and validates the primary file, restores a valid recovery ID, or generates a new UUID. It then saves and caches the result. | Returns an error when the identity cannot be written or when recovery or generation fails. |
| `get()` | Returns the cached ID only. | Never performs I/O and returns an empty string before initialization. |
| `renew_if_restored(restored)` | Compares a supplied restored ID with the active ID and generates a replacement only when they match. | Returns an error if initialization or replacement writing fails. |
| `keep_with_machine_info()` | Reads the primary file and copies the ID to persisted machine information. | Suppresses persistence errors because this is a best-effort synchronization operation. |

The crate-visible `with_saved` constructor is an injection point for tests and controlled internal use. The private `read`, `write`, and `restore_or_generate` methods implement the storage workflow rather than serving as external API operations.

## Initialization And Retrieval Flow

`get_or_create` is the normal entry point. It avoids filesystem work after the cache has been populated.

```mermaid
flowchart TD
    Start["get_or_create"] --> Cached{{"Cached ID available?"}}
    Cached -->|"Yes"| ReturnCached["Return cached UUID"]
    Cached -->|"No"| ReadFile["Read machine_id file"]
    ReadFile --> Valid{{"File contains valid UUID?"}}
    Valid -->|"Yes"| UseFile["Use file UUID"]
    Valid -->|"No"| Recovery["Read persisted machine information"]
    Recovery --> RecoveryValid{{"Saved UUID is valid?"}}
    RecoveryValid -->|"Yes"| Restore["Write and use saved UUID"]
    RecoveryValid -->|"No"| Generate["Generate UUID v4"]
    Generate --> Write["Atomically write primary file"]
    Restore --> Save["Save recovery copy"]
    UseFile --> Save
    Write --> Save
    Save --> Cache["Populate process cache"]
    Cache --> Return["Return active UUID"]
```

The file path may exist while still being unusable. For example, malformed contents or a read failure causes the service to attempt recovery or generation. If the file exists and reading fails, the service emits a warning before continuing with restoration or generation.

## Restoration And Renewal

### Restoration

When the primary file cannot provide a valid UUID, `restore_or_generate` asks the recovery store for a candidate. The candidate is accepted only when `Uuid::parse_str` validates it. A valid candidate is written back to the primary file, repairing the normal persistence path.

If no valid recovery candidate exists, the service creates a new UUID v4 and writes it to the primary file. This prevents an invalid or missing identity from remaining in service.

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Service as Machine Id Service
    participant File as Identity File
    participant Info as Persisted Machine Information
    Caller->>Service: get_or_create()
    Service->>File: Read and validate
    File-->>Service: Missing or invalid
    Service->>Info: Read recovery copy
    Info-->>Service: Valid UUID or no usable value
    Service->>File: Atomic write restored or generated UUID
    Service->>Info: Save active UUID
    Service-->>Caller: Active UUID
```

### Renewal After Restore

`renew_if_restored` handles a different case: a previously restored identity may belong to the original machine image rather than the current machine. The caller supplies the identity that was restored. The service compares it with the current identity returned by `get_or_create`.

- If the supplied value is absent or differs from the current identity, no change is made.
- If it matches the current identity, a new UUID v4 is generated and atomically written.
- The cache is updated immediately with the replacement identity.
- The recovery copy is not explicitly updated by `renew_if_restored`; callers can invoke `keep_with_machine_info` when synchronization is required.

This operation intentionally avoids renewing an unrelated or stale value supplied by a caller.

## State And Concurrency

The cache uses `RwLock` inside `Arc`, so cloned service instances observe the same cached value. Reads take a read lock and cache updates take a write lock.

The cache starts as `None`:

```text
Uninitialized -> Active(UUID)
Active(UUID) -> Active(UUID)
Active(Restored UUID) -> Active(New UUID)
```

`get` is deliberately a cache-only operation. It returns an empty string until `get_or_create` has run, so callers that require a real identity must use `get_or_create` first. The service does not use a separate initialization flag, and it does not coordinate concurrent first-time creation beyond the cache lock. Callers should treat `get_or_create` as the initialization boundary.

## Persistence And Error Handling

The persistence policy is intentionally layered:

1. Validate the primary file as a UUID.
2. Fall back to persisted machine information.
3. Generate a UUID v4 if recovery is unavailable.
4. Atomically write the selected identity.
5. Best-effort save the identity with machine information.

Errors from primary reads are wrapped with the target path. Invalid contents produce an error explaining that the file does not contain a valid machine ID. Write failures are wrapped with the target path and returned to the caller because the service cannot guarantee durable identity creation without a successful write.

Recovery-store read failures are logged at debug level and treated as no recovery value. Recovery-store write failures are logged at warning level and do not invalidate an identity that has already been selected. This distinction keeps transient metadata persistence problems from preventing client startup while still making them diagnosable.

## Integration Relationships

Machine Id Service is most closely related to the following runtime concerns:

- **Directory management:** The application-support directory determines where the primary identity is stored.
- **Machine information persistence:** The persisted local identity provides cross-file recovery and allows integrated agents to share the identity.
- **Agent configuration:** The local identity is intentionally different from the server-assigned identity in agent configuration.
- **Client registration and heartbeat workflows:** These workflows can use the stable local identity when identifying the running machine, but identity registration and heartbeat transport are outside this module.
- **Integrated tool agents:** MeshCentral and Fleet can read the shared application-support identity, allowing the client and tool agents to correlate the same machine.

These relationships describe runtime collaboration without duplicating the implementation of the surrounding services.

## Operational Scenarios

### Normal Restart

A client starts with an existing valid `machine_id` file. `get_or_create` reads the UUID, saves it to the recovery copy if needed, caches it, and returns it. The identity remains stable across restarts.

### Missing Primary File

The file is absent, but persisted machine information contains a valid local identity. The service restores that identity into the primary file and returns it.

### Corrupt Primary File

The file exists but contains invalid text. The service logs a warning, ignores the invalid value, and attempts recovery. If recovery is also invalid or absent, it creates a new UUID.

### New Machine From A Restored Image

A restored image carries an identity that must not be shared with the new machine. The caller passes the restored identity to `renew_if_restored`. When it matches the active identity, the service replaces it with a new UUID and updates the in-memory cache.

### Metadata Persistence Failure

The primary file is valid, but machine-information persistence cannot be read or written. The service still returns the valid primary identity and logs the metadata problem. The primary file remains the authoritative durable source for the current run.

## Security And Identity Considerations

The identity is a locally generated UUID, not a secret and not an authentication credential. It should be treated as a stable machine identifier that may appear in client coordination data or protocol headers. The service does not encrypt the identity file, rotate it on a schedule, or validate ownership beyond UUID syntax.

Operational code should avoid logging the identity unnecessarily. The current implementation logs identity values during restoration, generation, and renewal at informational level, so deployments that treat machine identifiers as sensitive metadata should configure log access accordingly.

## Testing Strategy

The source file declares a dedicated test module in `machine_id_service_tests.rs`. The `SavedMachineId` abstraction and `with_saved` constructor support deterministic tests without relying on the production machine-information store.

Tests for this module should cover:

- Returning a cached value without rereading the file.
- Reading a valid UUID from the primary file.
- Rejecting malformed or empty file contents.
- Restoring a valid UUID from persisted machine information.
- Generating and persisting a UUID when no recovery value exists.
- Saving the active ID with machine information after initialization.
- Renewing only when the supplied restored identity matches the active identity.
- Leaving the cache unchanged when renewal is not applicable.
- Propagating primary-file write failures.
- Treating recovery-store failures as best-effort persistence failures where specified.

## Summary

Machine Id Service is a small persistence boundary with a clear recovery policy. It creates one local UUID, stores it atomically in application support, mirrors it into persisted machine information, and shares it through a process-wide cache. Its restoration and renewal operations distinguish normal restarts from cloned or restored machines, while its injected recovery store keeps the behavior testable and independent from platform storage details.
