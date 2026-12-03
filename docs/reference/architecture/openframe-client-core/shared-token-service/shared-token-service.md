# Shared Token Service

The Shared Token Service is a small persistence boundary in the OpenFrame client runtime. It accepts a shared authentication token, encrypts it with the shared-token facility, and writes the encrypted result into the client’s secured directory. The service is implemented in the upstream `openframe_agent_lib` artifact consumed by this repository’s client application.

Source implementation: [Shared Token Service implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/shared_token_service.rs)

## Purpose and Scope

The Shared Token Service has one responsibility: safely replace the on-disk shared-token value used by the client. It does not authenticate a token, refresh a token, read a token back, or communicate with a server. Those activities belong to the client authentication and configuration services that compose this service.

Its operation is deliberately narrow:

1. Resolve the client secured directory through `DirectoryManager`.
2. Append the shared-token facility’s `FILE_NAME` to that directory.
3. Encrypt the supplied token with `shared_token::KEY`.
4. Persist the encrypted bytes using `atomic_write`.
5. Return success or propagate the first failure.

## Position in the Client Runtime

The service belongs to the `openframe-client-core` module under the client services layer. It is compiled from the Rust client library supplied by OpenFrame OSS Library and runs inside the OpenFrame client process rather than as an independent network service.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> AuthFlow["Authentication or Token Update Flow"]
    AuthFlow --> SharedService["Shared Token Service"]
    SharedService --> DirectoryManager["Directory Manager"]
    SharedService --> SharedTokenCrypto["Shared Token Encryption"]
    SharedService --> AtomicWriter["Atomic File Writer"]
    AtomicWriter --> SecuredFile["Encrypted Shared Token File"]
```

The module tree places the service alongside the client’s authentication, configuration, registration, and token-refresh services. The available component definition confirms the service’s construction and update API; callers and scheduling policy are outside the supplied component code.

## Architecture

The service is a stateless adapter around two existing facilities:

- `DirectoryManager` provides the secured-directory location.
- `openframe_common::auth::shared_token` provides the token file name, encryption key, and encryption operation.
- `atomic_write` provides the file replacement mechanism.

The service stores only the directory manager. It does not retain the token in the service object after `update` returns.

```mermaid
flowchart TD
    Service["Shared Token Service"] --> State["Directory Manager Handle"]
    Service --> Path["Secured Directory plus FILE_NAME"]
    Service --> Encrypt["shared_token::encrypt"]
    Encrypt --> Key["shared_token::KEY"]
    Encrypt --> Plaintext["Caller Supplied Token"]
    Path --> Write["atomic_write"]
    Encrypt --> Write
    Write --> Result["Encrypted Token File"]
```

## Core Components

### `SharedTokenService`

`SharedTokenService` is a cloneable service object containing a `DirectoryManager`.

```rust
#[derive(Clone)]
pub struct SharedTokenService {
    dir_manager: DirectoryManager,
}
```

The `Clone` implementation allows the service handle to be passed to components that need to update the shared token without duplicating token state. The object itself contains no cached token, file contents, or authentication session.

### `new`

```rust
pub fn new(dir_manager: DirectoryManager) -> Self
```

Constructs a service with the directory manager that will be used for subsequent updates. Directory validation and directory creation are not performed by this constructor in the supplied implementation; those responsibilities remain with directory-management or startup code.

### `update`

```rust
pub fn update(&self, token: String) -> anyhow::Result<()>
```

Encrypts and persists a new token.

The method derives the destination as follows:

```text
secured directory / shared_token::FILE_NAME
```

It then calls `shared_token::encrypt(shared_token::KEY.as_bytes(), &token)` and writes the returned encrypted value with `atomic_write`. A successful call returns `Ok(())`. Encryption errors and write errors are returned through `anyhow::Result`.

## Update Flow

```mermaid
sequenceDiagram
    participant Caller as Client Token Flow
    participant Service as Shared Token Service
    participant Dirs as Directory Manager
    participant Crypto as Shared Token Crypto
    participant FS as Atomic File Writer

    Caller->>Service: update(token)
    Service->>Dirs: secured_dir()
    Dirs-->>Service: secured directory path
    Service->>Crypto: encrypt(KEY, token)
    Crypto-->>Service: encrypted token bytes
    Service->>FS: atomic_write(path, encrypted bytes)
    FS-->>Service: write result
    Service-->>Caller: Ok or error
```

## Persistence and Atomicity

The destination is inside the directory returned by `DirectoryManager::secured_dir()`. The service does not construct a user-specific path itself and does not expose the resulting path through its public API.

Using `atomic_write` makes replacement a single persistence operation from the service’s perspective. This reduces the chance that a consumer observes a partially written token file during replacement. The exact temporary-file and rename behavior is defined by the shared filesystem utility rather than by this module.

The service does not explicitly delete an older token before writing the new value. Replacing the destination is delegated to `atomic_write`.

## Security Model

The service treats the input `String` as sensitive material:

- The plaintext token is passed directly to the shared-token encryption function.
- The persisted representation is the encrypted output, not the plaintext token.
- The encryption key is supplied by `shared_token::KEY` and is converted to bytes at the call site.
- The output path is constrained to the secured directory selected by `DirectoryManager`.
- The service has no logging, so it does not intentionally emit the token or encrypted payload.

The supplied implementation does not show key rotation, token expiration, decryption, permissions hardening, or secure memory wiping. Those concerns must be handled by the shared-token implementation, directory-management code, or the caller’s lifecycle policy. Documentation and operational code should avoid logging the `token` argument or the encrypted bytes.

## Error Handling

`update` uses a fail-fast sequence:

1. If encryption fails, the file-write operation is not attempted.
2. If the atomic write fails, the error is returned to the caller.
3. On success, the method returns an empty success value.

```mermaid
flowchart TD
    Start["Update Requested"] --> Resolve["Resolve Secured Token Path"]
    Resolve --> Encrypt["Encrypt Token"]
    Encrypt --> Encrypted{{"Encryption Succeeds?"}}
    Encrypted -->|"No"| CryptoError["Return Encryption Error"]
    Encrypted -->|"Yes"| Write["Atomically Write Encrypted Bytes"]
    Write --> Written{{"Write Succeeds?"}}
    Written -->|"No"| WriteError["Return Write Error"]
    Written -->|"Yes"| Success["Return Ok"]
```

Because the method returns `anyhow::Result<()>`, callers can attach context or translate the error into their own authentication, startup, or retry policy. The service itself does not retry writes or recover from corrupt state.

## Integration Boundaries

### Directory Management

`DirectoryManager` is the source of truth for the secured directory. The Shared Token Service depends on its `secured_dir()` method and therefore inherits the directory manager’s platform-specific path behavior and permission assumptions.

### Shared-Token Cryptography

The `openframe_common::auth::shared_token` module supplies three protocol elements used together:

- `FILE_NAME`, which identifies the persisted token file.
- `KEY`, which is converted to bytes for encryption.
- `encrypt`, which produces the persisted encrypted representation.

The Shared Token Service does not define or duplicate this cryptographic protocol.

### Filesystem Utility

`atomic_write` is the persistence boundary. The service supplies the resolved path and encrypted payload, while the utility controls how replacement is made durable.

## Lifecycle Considerations

A typical lifecycle is:

```mermaid
flowchart LR
    Construct["Construct with Directory Manager"] --> Await["Await Token Update"]
    Await --> Update["Encrypt and Persist Token"]
    Update --> Ready["Encrypted Token Available to Client Runtime"]
    Ready --> Await
```

The implementation does not expose a start or stop method. Construction is synchronous, and each update is an independent synchronous operation. If a higher-level token-refresh or authentication flow invokes `update`, that flow owns scheduling, retries, cancellation, and any decision about whether a failed update should stop the client.

## Operational Guidance

- Ensure the secured directory is available and writable before invoking `update`.
- Treat an update error as a persistence failure, not as proof that the token itself is invalid; encryption and filesystem failures are distinct from server authentication failures.
- Do not log the token, encryption key, or encrypted payload.
- Preserve the directory manager’s platform-specific permissions and path configuration.
- When testing, use an isolated secured directory and verify that the destination contains encrypted output rather than the supplied plaintext.
- Test replacement behavior and failure propagation through the filesystem abstraction used by the client.

## Testing Focus

The supplied component code does not include tests. A focused test suite for this module should cover:

1. Construction with a directory manager.
2. Successful update creates or replaces the expected shared-token file in the secured directory.
3. The persisted bytes are not equal to the plaintext token.
4. Encryption failures prevent a file write.
5. Write failures are returned to the caller.
6. Repeated updates replace the previous value without leaving a partially written destination.

Tests should avoid asserting undocumented details of the encryption format or temporary-file implementation. Those are contracts of the shared-token and filesystem utilities, not of this service wrapper.

## Source and Dependency Context

This module is implemented in OpenFrame OSS Library and consumed by the OpenFrame client in this repository through the `openframe_agent_lib` artifact. The source file is version-pinned in the upstream repository revision represented by the source link above. The module tree also contains separate client authentication, configuration, and token-refresh modules; they are integration neighbors, while the supplied implementation establishes only the Shared Token Service’s construction and persistence contract.
