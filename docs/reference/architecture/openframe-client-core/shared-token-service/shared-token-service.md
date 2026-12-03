# Shared Token Service

The Shared Token Service is a small Rust persistence service in the OpenFrame client library. It receives a token, encrypts it with the shared-token facility, and writes the encrypted bytes to the client’s secured directory. Its narrow responsibility is to provide a safe, atomic local write boundary for a token that must be shared by client processes or subsystems.

The implementation is supplied by the OpenFrame OSS Library and consumed at runtime by the OpenFrame client. The source file is [`shared_token_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/shared_token_service.rs).

## Module Identity

| Item | Value |
|---|---|
| Module | Shared Token Service |
| Runtime component | OpenFrame client |
| Language | Rust |
| Source artifact | `openframe_agent_lib` |
| Source module | `openframe_client::services::shared_token_service` |
| Main type | `SharedTokenService` |
| Persistence location | The directory returned by `DirectoryManager::secured_dir()` |
| File name | `shared_token::FILE_NAME` |
| Write format | Encrypted bytes written atomically |

The service is part of the `openframe-client-core` module tree. It does not expose an HTTP endpoint, message subject, scheduler, or database repository. Its public API consists of construction and token update operations.

## Responsibilities And Boundaries

### Responsibilities

- Retain a `DirectoryManager` used to resolve the protected storage directory.
- Derive the token file path from the secured directory and the shared-token library’s canonical file name.
- Encrypt the supplied token using the shared-token library’s configured key.
- Persist the encrypted representation through the shared atomic-write utility.
- Return failures from encryption or file persistence to the caller.

### Non-Responsibilities

- Acquiring, refreshing, validating, or revoking tokens.
- Deciding which token should be stored.
- Creating an authentication session.
- Selecting a user-specific or tenant-specific file name.
- Reading the token back from disk.
- Managing retries, scheduling, or concurrent update policy.

These boundaries are important: the service is a write-side adapter, not an authentication workflow. Token lifecycle decisions belong to the client services that call it, while encryption and filesystem durability are delegated to shared utilities.

## Architecture Overview

The service sits between client-side token producers and two library facilities: directory resolution and shared-token encryption. The persistence operation is intentionally centralized so callers do not need to construct paths or handle encryption directly.

```mermaid
flowchart LR
    Producer["Client Token Producer"] --> Service["Shared Token Service"]
    Service --> Directory["Directory Manager"]
    Directory --> Secured["Secured Directory"]
    Service --> TokenLib["Shared Token Library"]
    TokenLib --> Encrypted["Encrypted Token Bytes"]
    Encrypted --> Atomic["Atomic Write Utility"]
    Atomic --> TokenFile["Shared Token File"]
```

### Component Roles

| Component | Role in the flow |
|---|---|
| `SharedTokenService` | Coordinates path resolution, encryption, and persistence. |
| `DirectoryManager` | Supplies the protected directory selected by the client’s directory configuration. |
| `shared_token` | Supplies the canonical file name, key material, and encryption operation. |
| `atomic_write` | Writes the encrypted payload using the repository’s atomic filesystem policy. |
| Secured token file | Durable local representation of the encrypted token. |

## Core API

### `SharedTokenService`

`SharedTokenService` is a clonable service object containing one field: a `DirectoryManager`. Cloning the service copies the directory manager handle or value; it does not duplicate the token or create another storage file.

```rust
#[derive(Clone)]
pub struct SharedTokenService {
    dir_manager: DirectoryManager,
}
```

The type deliberately keeps its storage dependency private. Callers interact with the service through its constructor and update method rather than assembling the storage details themselves.

### `new`

```rust
pub fn new(dir_manager: DirectoryManager) -> Self
```

Constructs a service with the supplied directory manager. Construction performs no filesystem access, encryption, or token write. Any directory validation or creation required by the broader client setup is therefore outside this constructor.

### `update`

```rust
pub fn update(&self, token: String) -> Result<()>
```

Encrypts and persists a new token.

The method performs the following operations in order:

1. Resolve the secured directory from the stored directory manager.
2. Append `shared_token::FILE_NAME` to that directory.
3. Encrypt the plaintext token using `shared_token::KEY.as_bytes()`.
4. Write the encrypted result to the derived path with `atomic_write`.
5. Return `Ok(())` only after the write succeeds.

The `Result<()>` return type means callers receive an error from either encryption or persistence. The implementation does not suppress, transform, or retry those errors.

## Data Flow

The token remains in plaintext only as the input value to `update` and is passed directly to the shared-token encryption function. The value handed to the filesystem writer is the encrypted result.

```mermaid
flowchart TD
    Input["Plaintext Token"] --> Resolve["Resolve Secured Directory"]
    Resolve --> Path["Build Token File Path"]
    Input --> Encrypt["Encrypt With Shared Token Key"]
    Encrypt --> Payload["Encrypted Payload"]
    Path --> Write["Atomic Write"]
    Payload --> Write
    Write --> Success["Return Success"]
    Encrypt -.-> Failure["Return Encryption Error"]
    Write -.-> Failure
```

The path and payload are independent inputs to the final write: the directory manager determines where the file is stored, while the shared-token facility determines what bytes are stored.

## Update Process

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Shared Token Service
    participant Dirs as Directory Manager
    participant Auth as Shared Token Library
    participant FS as Atomic Write Utility

    Caller->>Service: update(token)
    Service->>Dirs: secured_dir()
    Dirs-->>Service: secured directory path
    Service->>Auth: encrypt(KEY, token)
    Auth-->>Service: encrypted bytes
    Service->>FS: atomic_write(path, encrypted bytes)
    FS-->>Service: write result
    Service-->>Caller: Ok or error
```

There is no read-back step and no success response before the atomic write completes. This gives the caller a clear completion boundary: a successful return indicates that the encrypted payload was accepted by the write utility.

## Storage And Security Model

### Protected Location

The target path is always derived from `secured_dir()`, not from a caller-provided path. This keeps path selection under the directory manager and prevents the update API from accepting arbitrary output locations.

The exact platform-specific path is not defined in this service. It is determined by the configured `DirectoryManager`, which allows the broader client to apply its platform directory policy.

### Encryption

The service calls the shared-token library with the library-defined key:

```rust
let encrypted_token = shared_token::encrypt(shared_token::KEY.as_bytes(), &token)?;
```

The service does not implement cryptography itself and does not document an algorithm beyond this delegation. Changes to the encryption format, key handling, or token file compatibility belong to the shared-token library contract.

### Atomic Persistence

The service uses `atomic_write` rather than a direct file write. This is significant for token integrity: a process interruption during replacement should be handled by the shared filesystem utility’s atomic-write semantics rather than leaving the service to manage partial writes itself.

The service does not expose file permissions or locking behavior directly. Those properties should be reviewed in the implementations of `DirectoryManager` and `atomic_write` when changing deployment or filesystem policy.

### Sensitive Data Handling

- Callers should avoid logging the input token or the encrypted payload.
- Errors should be handled without including token contents in diagnostics.
- The secured directory and its permission policy should remain protected from untrusted users or processes.
- Updates should be coordinated by the caller when multiple token sources can write concurrently; this service does not provide an application-level compare-and-swap or version check.

## Error Behavior

The implementation uses the `anyhow::Result` alias and propagates failures with the `?` operator. Two operation classes can fail:

| Operation | Possible failure category | Service behavior |
|---|---|---|
| `shared_token::encrypt` | Invalid or unavailable encryption operation | Return the encryption error immediately; do not write. |
| `atomic_write` | Directory, permission, path, or filesystem failure | Return the write error. |

Because encryption occurs before the write call, an encryption failure cannot produce a new token file through this method. The service itself does not retry, quarantine, recover, or fall back to plaintext storage.

## Integration Guidance

### Supplying The Directory Manager

Create the service with the same `DirectoryManager` used by the client’s secured-storage configuration. Construction is lightweight, so it can be performed during client service assembly without causing I/O.

```rust
let shared_tokens = SharedTokenService::new(directory_manager);
```

The example shows only the service boundary. Directory initialization, permission setup, and the source of `directory_manager` are owned by the surrounding client configuration and platform layers.

### Updating A Token

Pass the new token to `update` and treat the returned result as the persistence outcome:

```rust
shared_tokens.update(token)?;
```

Callers should update the token only after their authentication or refresh workflow has determined that the value is valid for local use. The service does not validate token claims or expiry.

### Coordinating With Authentication Services

The module tree contains separate authentication and token-refresh services. Those components are responsible for authentication workflow decisions; Shared Token Service supplies the encrypted local write operation when the surrounding client wiring chooses to persist a token. Avoid duplicating path construction or encryption in those callers.

## Lifecycle And Concurrency Considerations

- **Construction:** Stores the directory manager and performs no I/O.
- **Update:** Resolves the path, encrypts the token, and atomically writes it.
- **Read lifecycle:** Not implemented by this service. A separate consumer or shared-token reader must own retrieval.
- **Replacement:** Each successful update targets the same canonical token file and replaces its previous contents according to `atomic_write` semantics.
- **Concurrency:** `&self` permits shared access to the service, but the implementation does not define ordering between simultaneous updates. Callers that can refresh or replace credentials concurrently should serialize updates or establish an explicit last-write policy.
- **Memory:** The plaintext token is supplied as an owned `String`; this service does not provide explicit zeroization guarantees.

## Testing And Verification Focus

Tests or reviews for this module should verify the observable contract rather than cryptographic internals:

1. A service constructed with a directory manager targets that manager’s secured directory.
2. The output file uses the canonical `shared_token::FILE_NAME` value.
3. The persisted content is not the plaintext input token.
4. A successful update returns only after the write operation succeeds.
5. Encryption failures prevent a write attempt.
6. Filesystem failures are returned to the caller.
7. Repeated updates replace the prior token through the atomic-write path.
8. Concurrent callers do not silently violate the application’s intended token ordering policy.

Cryptographic algorithm and key-compatibility tests belong with the shared-token library. Filesystem durability and permission tests belong with the atomic-write and directory-management utilities, while this service should be tested for correct composition of those dependencies.

## Operational Troubleshooting

### Update Returns A Filesystem Error

Check the resolved secured directory, directory existence, ownership, permissions, available disk space, and whether another process is interfering with the target path. The service does not select an alternate directory or write an unencrypted fallback.

### Authentication Succeeds But The Token Is Not Available To Another Process

Confirm that both processes use the same secured-directory configuration and shared-token file name. Also confirm that the writer completed successfully and that the reader uses the same encryption key and format contract.

### A Previously Written Token Cannot Be Used

Check compatibility between the writer and reader versions of the shared-token library. The service delegates encryption and does not perform migration, decryption, or format detection.

## Source And Ownership

The implementation documented here is part of the OpenFrame OSS Library at version `7.0.11` as consumed by OpenFrame OSS Tenant. The source file and its exact implementation are maintained in the library repository:

- [Shared Token Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/shared_token_service.rs)

This document describes the supplied component as used by the OpenFrame client; it does not redefine the contracts of the directory manager, shared-token cryptography, or atomic-write utility.
