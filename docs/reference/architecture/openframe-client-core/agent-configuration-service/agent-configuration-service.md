# Agent Configuration Service

The Agent Configuration Service is the client-side persistence boundary for an OpenFrame agent's identity and authentication state. It stores registration credentials and OAuth-style tokens in the secured application directory, exposes narrowly scoped accessors for consumers, and serializes updates so concurrent tasks do not overwrite fields written by another task.

The implementation is supplied by the `openframe_agent_lib` artifact in OpenFrame OSS Library and runs as part of the OpenFrame client consumed by OpenFrame OSS Tenant. The source file is [Agent Configuration Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_configuration_service.rs).

## Responsibilities

The service has five related responsibilities:

- Establish the secured configuration location and ensure its parent directories exist.
- Read the persisted `AgentConfiguration` model, defaulting to an empty configuration when the file is absent.
- Persist registration data without disturbing existing token fields.
- Persist access and refresh tokens without disturbing registration fields.
- Detect malformed JSON, quarantine the unreadable file, and rebuild either from saved machine information or from an empty configuration.

It is deliberately a persistence service rather than an authentication or registration workflow. Authentication clients and registration services obtain values through this service, while this service does not contact the gateway, issue credentials, or perform token refresh itself.

## Module Context

The service belongs to the OpenFrame client portion of the OpenFrame OSS Library. In the tenant deployment, that client is one of the runtime components packaged and delivered by OpenFrame OSS Tenant. The service therefore sits below client workflows such as initial authentication, agent registration, token refresh, and machine identity management.

The service depends directly on three local abstractions:

- `AgentConfiguration`, the serialized data model containing machine identity, client credentials, and tokens.
- `DirectoryManager`, which supplies the secured directory and creates required directories.
- File utilities, including `read_json`, `atomic_write`, `quarantine_path`, and `CorruptJson`.

It also accepts `PersistedMachineInfo` during corruption recovery. That record provides a previously saved machine identifier and client secret when the primary JSON file can no longer be parsed.

```mermaid
flowchart LR
    ClientWorkflows["Client Workflows"] -->|"read and update identity"| Service["Agent Configuration Service"]
    Service -->|"serializes"| Model["AgentConfiguration"]
    Service -->|"locates secured directory"| Directories["DirectoryManager"]
    Service -->|"reads, quarantines, and atomically writes"| Files["File Utilities"]
    Service -->|"rebuild input when corrupt"| MachineInfo["PersistedMachineInfo"]
    Files --> ConfigFile["agent_config.json"]
```

## Storage Model

### Configuration Path

`AgentConfigurationService::new` derives the configuration path by appending `agent_config.json` to `DirectoryManager::secured_dir()`. Before returning the service, it calls `ensure_directories`, so construction fails if the secured directory cannot be prepared.

The service stores only the path and a shared asynchronous write lock. It does not cache configuration values in memory. Every read loads the current file, which keeps accessors consistent with the latest successful write and avoids a second in-memory source of truth.

### Persisted Fields

The service updates fields in two groups:

| Operation | Fields changed | Fields preserved |
| --- | --- | --- |
| `save_registration_data` | `machine_id`, `client_id`, `client_secret` | Access and refresh tokens, plus any other model fields |
| `update_tokens` | `access_token`, `refresh_token` | Machine identity, client credentials, plus any other model fields |

The implementation performs a read-modify-write for both operations. This is important because registration and token updates may happen at different times and must not erase each other's data.

## Public API

### Construction

`new(directory_manager)` returns a configured service or an error. It creates the secured directory as part of initialization and computes the path to the JSON file.

### Registration Persistence

`save_registration_data(machine_id, client_id, client_secret)` loads the existing configuration, replaces the three registration fields, and writes the complete model atomically. The method takes the write lock before reading, preventing a concurrent token update from being based on an older snapshot.

### Token Persistence

`update_tokens(access_token, refresh_token)` follows the same locked read-modify-write pattern. It replaces both token values while retaining registration credentials and unrelated configuration fields.

### Read Accessors

The accessors expose only the values needed by client workflows:

- `get_machine_id` returns the machine identifier.
- `get_registration_credentials` returns `(machine_id, client_secret)` for registration-related use.
- `get_client_credentials` returns `(client_id, client_secret)`.
- `get_access_token` returns the access token.
- `get_refresh_token` returns the refresh token.

Each accessor reads the file and returns an error if the file cannot be read or decoded. If the file does not exist, the underlying read returns the default `AgentConfiguration`, so the accessor returns an empty value rather than failing solely because the file is absent.

## Read And Write Flow

The normal persistence path is a locked read-modify-write sequence. Serialization uses pretty-printed JSON, and `atomic_write` is responsible for replacing the target file as an atomic filesystem operation rather than exposing a partially written document.

```mermaid
sequenceDiagram
    participant Workflow as Client Workflow
    participant Service as Agent Configuration Service
    participant Lock as Write Lock
    participant File as agent_config.json
    Workflow->>Service: save registration data or update tokens
    Service->>Lock: acquire mutex
    Lock-->>Service: guard acquired
    Service->>File: read current JSON
    File-->>Service: configuration or default
    Service->>Service: replace selected fields
    Service->>File: serialize and atomic write
    File-->>Service: write result
    Service->>Lock: release mutex
    Service-->>Workflow: success or error
```

The lock covers both the read and the write. Locking only the write would still permit two tasks to read the same old configuration and cause the later write to lose fields introduced by the earlier task.

## Corruption Recovery

`replace_corrupt(saved)` is an explicit recovery operation for a configuration file that exists but cannot be parsed as valid JSON.

The method first acquires the same write lock used by normal updates and calls the normal reader:

1. If the configuration parses, recovery is unnecessary and the method returns successfully.
2. If the failure is not `CorruptJson`, the original error is returned because the problem may be permissions, I/O, or another environmental failure.
3. If the failure is `CorruptJson`, the service attempts to copy the bad file to the path returned by `quarantine_path`, conventionally `agent_config.json.corrupt`.
4. If saved machine information is available, the service creates a new configuration with the saved machine ID and client secret. It derives the client ID as `agent_` followed by the machine ID and leaves token fields at their defaults.
5. If saved machine information is unavailable, the service writes a default configuration and reports that the device must register again.

Failure to copy the corrupt file is logged as a warning, but it does not prevent recovery from proceeding. This preserves availability when the original file can be read but the quarantine copy cannot be created.

```mermaid
flowchart TD
    Start["replace_corrupt called"] --> Read["Read agent_config.json"]
    Read -->|"valid"| Done["Return success"]
    Read -->|"non-corruption error"| Error["Return original error"]
    Read -->|"CorruptJson"| Quarantine["Attempt quarantine copy"]
    Quarantine --> Saved{{"Saved machine record?"}}
    Saved -->|"yes"| Rebuild["Rebuild identity and clear tokens"]
    Saved -->|"no"| Reset["Write default configuration"]
    Rebuild --> Warn["Log rebuilt configuration"]
    Reset --> Register["Log that registration is required"]
    Warn --> Done
    Register --> Done
```

Recovery intentionally does not restore access or refresh tokens. Tokens are treated as invalid or unavailable after corruption, while the durable machine record can preserve enough identity to avoid unnecessary re-registration.

## Concurrency And Failure Semantics

### Write Serialization

`write_lock` is an `Arc<tokio::sync::Mutex<()>>`, and the service is `Clone`. Clones therefore coordinate through the same lock. This supports multiple client tasks sharing the service without allowing overlapping read-modify-write operations to lose updates.

Read-only accessors do not acquire the write lock. They perform a direct file read and can run concurrently with other reads. A caller that requires a read to be coordinated with a write should use the higher-level workflow's synchronization rather than assuming an accessor returns a transactionally stable snapshot.

### Atomicity

Serialization errors are returned before any write occurs. Filesystem failures from `atomic_write` are enriched with the target path and returned to the caller. The service does not silently discard failed writes.

### Missing Files

A missing configuration file is represented by the default `AgentConfiguration` through `read_json(...).unwrap_or_default()`. This allows first-run workflows to query configuration before registration has created the file. It also means callers must distinguish empty credentials from a valid authenticated configuration.

### Corrupt Files

Malformed JSON is distinct from a missing file. Normal accessors return the corruption error, while `replace_corrupt` is the controlled path for quarantine and reconstruction. Other I/O errors are propagated rather than treated as recoverable corruption.

## Integration With Client Workflows

The service is a shared state boundary for nearby client services:

- The agent authentication service can read client credentials and tokens and can save refreshed tokens.
- The agent registration service can read persisted registration credentials and save newly issued registration data.
- The token refresh run manager can obtain the refresh token and persist the resulting access and refresh token pair.
- The machine ID service and persisted machine information provide identity continuity used by corruption recovery.
- The initial authentication and registration processors use the service indirectly as they transition a client from an unconfigured state to an authenticated state.

These responsibilities remain separated: workflow services decide when authentication or registration is needed, while the Agent Configuration Service only manages durable configuration state.

## Security Considerations

The configuration contains sensitive material, including the client secret and access and refresh tokens. The service places the file under the directory manager's secured directory and relies on the platform directory and permission layers to establish the protected location.

Operational guidance follows from the implementation:

- Treat `agent_config.json` and its `.corrupt` quarantine copy as secrets.
- Restrict access to the secured directory using the platform permission mechanisms.
- Avoid logging configuration contents. Recovery logs identify the machine and state of recovery but do not print token values or client secrets.
- Consider a successful rebuild to require reauthentication because recovered configurations intentionally contain default token fields.
- Preserve the quarantine copy only under an access-controlled directory, since malformed input may still contain valid credentials.

## Error Handling And Observability

The service uses `anyhow::Result` and adds context at filesystem and serialization boundaries. Relevant events are emitted through `tracing`:

- A warning is emitted when the corrupt file cannot be copied to the quarantine path.
- A warning records that a corrupt file was rebuilt from saved machine information.
- An error records that recovery had no saved machine record and that registration is required again.

The service does not retry reads or writes. Retry policy belongs to the caller or to the surrounding registration and authentication workflow, where the operation's idempotency and user-facing behavior are known.

## Lifecycle Summary

```mermaid
stateDiagram-v2
    [*] --> Unconfigured
    Unconfigured --> Registered: save registration data
    Registered --> Authenticated: update tokens
    Authenticated --> Authenticated: update tokens
    Registered --> Corrupt: unreadable JSON
    Authenticated --> Corrupt: unreadable JSON
    Corrupt --> Registered: rebuild from saved machine info
    Corrupt --> Unconfigured: rebuild without saved machine info
    Unconfigured --> Registered: register again
```

The lifecycle is represented by persisted fields rather than an explicit state enum. An empty default configuration corresponds to an unconfigured client, registration fields establish identity, and token fields indicate that authentication material has been persisted. Corruption recovery deliberately returns the client to a state that can be reauthenticated or re-registered safely.

## Implementation Notes

- The source module is Rust and uses Tokio synchronization for asynchronous writers.
- The service is cloneable because its path and shared lock are cloneable.
- Getters return owned `String` values, isolating callers from the deserialized model and file lifetime.
- `get_client_credentials`, `get_access_token`, and `get_refresh_token` are asynchronous even though their current file reads are synchronous; callers should preserve their async contracts when integrating them into async workflows.
- The test module is colocated with the implementation at `agent_configuration_service_tests.rs`, as indicated by the conditional test module declaration.

## Source And Ownership

The Agent Configuration Service is not implemented in the tenant repository itself. It is provided by the pinned OpenFrame OSS Library client artifact, `openframe_agent_lib` version `v0.0.5`, and is run by the tenant's OpenFrame client. Changes to the service should therefore be reviewed against the upstream source and the client workflows that consume its persisted fields.
