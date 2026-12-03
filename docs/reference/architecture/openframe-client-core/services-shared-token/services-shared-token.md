# Services Shared Token

The Services Shared Token module provides the client-side persistence boundary for the shared authentication token used by the OpenFrame client. It receives a token, encrypts it through the shared-token cryptographic helper, and writes the encrypted bytes atomically into the client’s secured directory.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of the `clients/openframe-client` process. The source file is [shared_token_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/shared_token_service.rs).

## Module Role

Services Shared Token is deliberately small and focused. It does not authenticate a user, refresh a token, or communicate with a server. Instead, it coordinates three responsibilities:

1. Resolve the protected token-file location from `DirectoryManager`.
2. Encrypt the supplied token using the shared-token helper and its configured key.
3. Persist the encrypted representation with `atomic_write`.

This boundary allows authentication and configuration services to update the token without depending directly on filesystem layout or encryption details.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client Authentication Or Configuration Service"] --> Service["SharedTokenService"]
    Service --> Directories["DirectoryManager"]
    Directories --> Secured["Secured Directory"]
    Service --> Crypto["Shared Token Encryption"]
    Service --> Atomic["Atomic File Write"]
    Crypto --> Atomic
    Atomic --> TokenFile["Encrypted Shared Token File"]
```

The service owns a `DirectoryManager` value. The directory manager supplies the secured directory, while the shared-token helper supplies the file name, encryption key, and encryption operation. The service itself does not expose the resulting path or encrypted payload to callers.

## Core Components

### `SharedTokenService`

`SharedTokenService` is a cloneable service object containing one dependency:

- `dir_manager: DirectoryManager` — resolves the client’s secured storage directory.

The type is intended to be constructed once and passed to components that need to persist the current shared token.

### `new`

`new(dir_manager: DirectoryManager) -> SharedTokenService` constructs the service with the directory manager supplied by the caller. Construction performs no filesystem access, encryption, or validation.

### `update`

`update(&self, token: String) -> anyhow::Result<()>` replaces the persisted shared token.

Its operation is deterministic and ordered:

1. Calls `secured_dir()` on the directory manager.
2. Appends `shared_token::FILE_NAME` to that directory.
3. Encrypts the plaintext token with `shared_token::encrypt(shared_token::KEY.as_bytes(), &token)`.
4. Writes the encrypted result using `atomic_write`.
5. Returns `Ok(())` only after the write succeeds.

Encryption and persistence errors are propagated through `anyhow::Result`; the method does not silently ignore failures or return success before the file operation completes.

## Token Update Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Shared as SharedTokenService
    participant Dirs as DirectoryManager
    participant Crypto as Shared Token Helper
    participant FS as Atomic File Writer

    Caller->>Shared: update(token)
    Shared->>Dirs: secured_dir()
    Dirs-->>Shared: secured directory path
    Shared->>Crypto: encrypt(KEY, token)
    Crypto-->>Shared: encrypted token bytes
    Shared->>FS: atomic_write(path, encrypted bytes)
    FS-->>Shared: success or error
    Shared-->>Caller: Ok or propagated error
```

The directory lookup occurs before encryption, so the final destination is determined once for the update. The encrypted value is handed directly to the atomic writer and is not persisted as plaintext by this service.

## Storage And Security Model

The service writes to the secured directory rather than a general application-data or log directory. The final path is formed as:

```text
secured directory / shared_token::FILE_NAME
```

The file name is owned by the shared-token helper. Services Shared Token does not duplicate or reinterpret that naming contract.

The token is encrypted before the write operation. The encryption key is obtained from `shared_token::KEY` and converted to bytes for the helper call. Because the key and file-name policy are centralized in the shared-token helper, callers should not construct token paths or implement a second encryption scheme.

`atomic_write` provides the persistence boundary used by the service. This means the service requests an atomic replacement-style write instead of manually opening, truncating, and writing the destination file. The service does not itself document or alter the writer’s platform-specific replacement behavior.

## Error Handling

The method returns an `anyhow::Result<()>`, covering failures from both cryptographic processing and filesystem persistence.

| Failure area | Operation | Observable behavior |
|---|---|---|
| Directory resolution | `DirectoryManager::secured_dir()` | The update does not proceed if the secured location cannot be resolved. |
| Encryption | `shared_token::encrypt(...)` | The write is skipped and the encryption error is returned. |
| Persistence | `atomic_write(...)` | The error is returned and the caller can decide whether to retry or report failure. |

There is no retry loop, fallback directory, plaintext fallback, or partial-success status in this module. Callers that require retries or user-facing remediation must provide that policy at a higher service layer.

## Integration Boundaries

Services Shared Token sits below higher-level client lifecycle services and above shared filesystem and cryptographic utilities:

- **Upstream callers:** Authentication, registration, configuration, or token-refresh workflows can use `new` to create the service and `update` to persist a newly issued token. The provided component set does not establish which specific caller invokes `update`, so this documentation does not assign ownership to a particular workflow.
- **Directory boundary:** `DirectoryManager` determines where protected client data belongs.
- **Cryptographic boundary:** `openframe_common::auth::shared_token` owns the shared-token file-name, key, and encryption contracts.
- **Filesystem boundary:** `atomic_write` owns safe replacement of the encrypted file.

The service does not read the token back. Reading, decrypting, and token lifecycle decisions belong to the corresponding configuration or authentication components.

## State And Concurrency Considerations

`SharedTokenService` derives `Clone`, and `update` takes `&self`, so multiple owners can retain service handles without requiring mutable access to the service object. The service contains no in-memory token cache or mutable update state.

Concurrent updates are therefore governed by the behavior of `atomic_write` and the underlying filesystem. The service does not add ordering, locking, version checks, or conflict detection. A caller that needs update serialization should coordinate calls above this module.

## Operational Flow

```mermaid
flowchart TD
    Start["Token Update Requested"] --> Resolve["Resolve Secured Directory"]
    Resolve --> Build["Build Token File Path"]
    Build --> Encrypt["Encrypt Token With Shared Key"]
    Encrypt --> Write["Atomically Write Encrypted Bytes"]
    Write --> Success["Return Success"]
    Resolve --> Failure["Return Error"]
    Encrypt --> Failure
    Write --> Failure
```

The failure path is intentionally direct: any failed prerequisite prevents a success result. No plaintext token is written by the service on an encryption failure.

## Maintenance Guidance

When changing this module:

- Preserve the use of the secured directory for token storage.
- Keep file naming delegated to `shared_token::FILE_NAME`.
- Encrypt before invoking the filesystem writer.
- Preserve error propagation unless a higher-level error policy is explicitly introduced.
- Avoid logging the plaintext token, encryption key, or encrypted payload.
- Keep path, cryptography, and atomic-write responsibilities in their existing lower-level components rather than duplicating them here.

## Summary

Services Shared Token is the client’s narrow write-side abstraction for protected shared-token storage. `SharedTokenService::new` captures the directory dependency, and `SharedTokenService::update` resolves the secured path, encrypts the supplied token, and atomically persists the encrypted result. Its small surface keeps authentication workflows independent from storage and cryptographic implementation details while preserving clear error propagation and protected-at-rest handling.
