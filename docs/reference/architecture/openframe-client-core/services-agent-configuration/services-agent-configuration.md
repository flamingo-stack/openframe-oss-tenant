# Services Agent Configuration

The Services Agent Configuration module provides the durable local configuration boundary for the OpenFrame client agent. It stores registration identity, client credentials, and authentication tokens in the secured application directory, then exposes focused read and update operations to the rest of the client.

The module is implemented by `AgentConfigurationService` in the `openframe_agent_lib` client artifact. In this repository, that client artifact is consumed from OpenFrame OSS Library version `v0.0.5`. The implementation source is [agent_configuration_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_configuration_service.rs).

## Purpose And Responsibilities

Services Agent Configuration has four primary responsibilities:

- Establish the secured directory and configuration-file location.
- Persist registration data without discarding fields written by another operation.
- Persist access and refresh tokens while retaining registration data.
- Recover from malformed JSON by quarantining the damaged file and rebuilding a usable configuration when possible.

The service deliberately owns configuration persistence rather than registration or authentication workflows. The neighboring authentication and registration services can use its getters and update methods without knowing the on-disk format or file-management details.

## Position In The Client

The module is part of the Rust OpenFrame client core, alongside the agent authentication, agent registration, machine identity, initial configuration, and token-refresh services. Those services represent different lifecycle concerns; Services Agent Configuration is the shared persistence point between them.

At runtime, the service depends on three local abstractions:

- `DirectoryManager` supplies the secured directory and ensures required directories exist.
- `AgentConfiguration` is the serialized configuration model.
- The filesystem utilities provide JSON reading, corruption classification, quarantine-path generation, and atomic writes.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> AuthService["Agent Authentication Service"]
    ClientRuntime --> RegistrationService["Agent Registration Service"]
    AuthService --> ConfigurationService["Services Agent Configuration"]
    RegistrationService --> ConfigurationService
    TokenRefresh["Token Refresh Workflow"] --> ConfigurationService
    ConfigurationService --> DirectoryManager["Directory Manager"]
    ConfigurationService --> FileUtilities["Filesystem Utilities"]
    ConfigurationService --> AgentConfig["Agent Configuration Model"]
    ConfigurationService --> ConfigFile["Secured agent_config.json"]
```

## Architecture Overview

`AgentConfigurationService` is a cloneable handle containing:

- `config_file_path`, a `PathBuf` pointing to `secured_dir()/agent_config.json`.
- `write_lock`, an `Arc<tokio::sync::Mutex<()>>` shared by cloned service handles.

The shared lock is important: it protects the complete read-modify-write sequence, not just the final write. A registration update and a token update can therefore not read the same old configuration and overwrite each other's fields.

```mermaid
flowchart TD
    Service["AgentConfigurationService"] --> Path["Configuration path"]
    Service --> Lock["Shared asynchronous write lock"]
    Service --> Read["Read JSON or use defaults"]
    Service --> Write["Serialize and atomically write"]
    Path --> File["secured_dir/agent_config.json"]
    Lock --> RegistrationWrite["Registration data update"]
    Lock --> TokenWrite["Token update"]
    Read --> Model["AgentConfiguration"]
    Model --> Write
```

## Configuration Lifecycle

### Initialization

`new` receives a `DirectoryManager`, derives the configuration path from its secured directory, and calls `ensure_directories`. Failure to create or validate the secured directory is returned with context. A successful construction does not itself create `agent_config.json`; the file is created when data is saved.

### Reading

The private `get` method calls `read_json` for the configured path. If no file is present, the result is replaced with `AgentConfiguration::default()`. This allows getters to operate against a not-yet-registered installation, while malformed JSON remains an error so that corruption handling can distinguish it from an absent file.

### Writing

The private `save` method serializes the complete `AgentConfiguration` with pretty-printed JSON and passes the result to `atomic_write`. A serialization or filesystem failure is returned with context that identifies the operation and path.

The public mutating methods first load the complete configuration, change only their owned fields, and save the complete model:

- `save_registration_data` updates `machine_id`, `client_id`, and `client_secret`.
- `update_tokens` updates `access_token` and `refresh_token`.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Service as Configuration Service
    participant Lock as Write Lock
    participant Disk as Configuration File
    Caller->>Service: save registration data or update tokens
    Service->>Lock: acquire shared lock
    Service->>Disk: read existing JSON
    Disk-->>Service: configuration or default
    Service->>Service: replace owned fields
    Service->>Disk: atomic write complete JSON
    Disk-->>Service: write result
    Service-->>Caller: success or contextual error
    Service->>Lock: release lock
```

## Public API

### Constructor

`AgentConfigurationService::new(directory_manager) -> Result<Self>`

Creates the service and ensures the secured directory exists. The resulting handle can be cloned; clones share the same write lock through `Arc`.

### Registration Data

`save_registration_data(machine_id, client_id, client_secret) -> Result<()>`

Persists the machine identifier and client credentials. It retains any existing access and refresh tokens because it begins with the current full configuration and changes only registration fields.

`get_machine_id() -> Result<String>`

Returns the persisted machine identifier, or the default value when the configuration file does not yet exist.

`get_registration_credentials() -> Result<(String, String)>`

Returns `(machine_id, client_secret)`. This pair is shaped for registration-related use and is distinct from the client-credential pair returned by `get_client_credentials`.

### Client Credentials And Tokens

`get_client_credentials() -> Result<(String, String)>`

Returns `(client_id, client_secret)` from the configuration.

`update_tokens(access_token, refresh_token) -> Result<()>`

Persists both authentication tokens while retaining machine and client registration fields.

`get_access_token() -> Result<String>`

Returns the access token stored in the configuration.

`get_refresh_token() -> Result<String>`

Returns the refresh token stored in the configuration.

The token getters and client-credential getter are asynchronous even though the current file read is synchronous. Callers should preserve the asynchronous API contract rather than depend on the implementation detail of the current read path.

## Corruption Recovery

`replace_corrupt(saved) -> Result<()>` is the recovery entry point for a configuration file that cannot be parsed as JSON.

The method performs these steps while holding the write lock:

1. Call `get` to verify the current state.
2. Return successfully if the file is readable. This makes recovery idempotent when another operation repaired the file first.
3. Propagate errors other than `CorruptJson`; missing or inaccessible files are not silently treated as corruption.
4. Copy the original file to the path returned by `quarantine_path`. A failure to make this copy is logged as a warning but does not prevent rebuilding the active configuration.
5. If a `PersistedMachineInfo` record is available, rebuild registration identity from it and create a default token state.
6. Otherwise, write `AgentConfiguration::default()` and log that the device must register again.

When a saved machine record exists, the rebuilt configuration contains:

- `machine_id` copied from the persisted machine record.
- `client_id` synthesized as `agent_` followed by the machine identifier.
- `client_secret` copied from the persisted machine record.
- Access and refresh tokens left at their defaults.

This recovery intentionally does not preserve potentially unsafe or unparseable token data. A subsequent authentication flow can obtain fresh tokens.

```mermaid
flowchart TD
    Start["Configuration access"] --> Parse["Parse agent_config.json"]
    Parse -->|"Readable"| Use["Use existing configuration"]
    Parse -->|"CorruptJson"| Quarantine["Copy to quarantine path"]
    Parse -->|"Other error"| Fail["Return error"]
    Quarantine --> SavedCheck{{"Saved machine record?"}}
    SavedCheck -->|"Yes"| Rebuild["Rebuild identity and clear tokens"]
    SavedCheck -->|"No"| Reset["Write default configuration"]
    Rebuild --> Ready["Continue with reauthentication or registration"]
    Reset --> Register["Register device again"]
```

The recovery log distinguishes the two paths. With saved machine information, the service reports that the file was rebuilt. Without it, the service reports that the installation must run the client authentication command with the installation arguments.

## Data Ownership And Invariants

The service maintains several useful invariants:

- The active file is always written as a complete `AgentConfiguration` JSON document.
- Registration updates do not clear tokens.
- Token updates do not clear registration data.
- Concurrent cloned service handles cannot lose fields through interleaved read-modify-write operations.
- Writes use `atomic_write`, reducing the chance that a process interruption leaves a partially written active file.
- A corrupt source is copied before replacement when the operating system permits the copy.
- Rebuilt configurations never reuse tokens from the corrupt document.

The service does not validate the semantic correctness, expiry, or authorization scope of credentials. Those concerns belong to the authentication and registration workflows that consume this persisted state.

## Error Handling And Observability

Errors are returned with `anyhow::Context` at the boundaries where additional diagnosis is useful:

- Directory creation is reported as failure to ensure the secured directory exists.
- JSON serialization is reported as failure to serialize agent configuration.
- Atomic persistence identifies the configuration-file path.

Corruption recovery uses structured logging at two levels:

- A warning is emitted when the corrupt file cannot be copied to its quarantine path.
- A warning records successful reconstruction from a saved machine record.
- An error records the registration-again path when no saved machine record is available.

A quarantine-copy failure is intentionally non-fatal because retaining a usable active configuration is more important than preserving the damaged file. Operators should still treat that warning as a filesystem-permissions or storage diagnostic.

## Security Considerations

The file is placed under the `DirectoryManager` secured directory because it contains client secrets and bearer-style tokens. Deployments should preserve the directory permissions established by the platform directory layer and avoid copying the active file into logs or support bundles.

The service returns secrets as owned `String` values to its callers. Callers are responsible for limiting logging and lifetime of those values. The service itself does not log credentials or tokens; its recovery logs contain machine identifiers but not secret values.

Atomic replacement protects file consistency, but it is not a substitute for filesystem access control or encryption at rest. The security boundary therefore includes both this service and the directory-permission implementation supplied by the client platform layer.

## Integration Flow

A typical lifecycle uses the service in the following order:

1. The client constructs `AgentConfigurationService` during startup or installation.
2. Registration obtains or creates a machine identity and calls `save_registration_data`.
3. Authentication obtains tokens and calls `update_tokens`.
4. Subsequent client operations read the machine ID, credentials, or tokens through the focused getters.
5. Token refresh replaces both tokens as one locked update.
6. If parsing fails, the client invokes `replace_corrupt`, optionally supplying persisted machine information, and then proceeds through reauthentication or registration as appropriate.

```mermaid
flowchart LR
    Construct["Construct service"] --> Register["Save registration data"]
    Register --> Authenticate["Authenticate agent"]
    Authenticate --> Tokens["Save access and refresh tokens"]
    Tokens --> Operate["Client operations read configuration"]
    Operate --> Refresh["Refresh tokens"]
    Refresh --> Tokens
    Operate --> Corruption["Parse failure"]
    Corruption --> Recover["Quarantine and rebuild"]
    Recover --> Reauth["Reauthenticate or register again"]
```

## Maintenance Guidance

Changes to `AgentConfiguration` should be reviewed together with this service because every save serializes the entire model. Adding a field may require checking default behavior, migration behavior, corruption recovery, and any callers that expect a particular getter tuple.

Changes to the configuration path or secured-directory semantics should be treated as compatibility changes. Existing installations may have credentials at the current path, and moving the file without a migration can force unnecessary re-registration.

When changing concurrent update behavior, preserve the lock around the full read-modify-write operation. Locking only the serialization or write call would reintroduce lost updates between registration and token workflows.

## Source And Artifact Context

- Implementation: [agent_configuration_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_configuration_service.rs)
- Runtime artifact: `openframe_agent_lib`, consumed by the OpenFrame client at version `v0.0.5`
- Core type: `AgentConfigurationService`
- Persisted model: `AgentConfiguration`
- Persisted file name: `agent_config.json`
