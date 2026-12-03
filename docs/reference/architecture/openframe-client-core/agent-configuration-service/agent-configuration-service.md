# Agent Configuration Service

The Agent Configuration Service is the client-side persistence boundary for an OpenFrame agent's identity and authentication material. It stores registration data and OAuth-style tokens in the secured application directory, provides controlled access to those values, and repairs an unreadable configuration when enough persisted machine information is available.

The module is implemented by the `openframe_agent_lib` artifact in OpenFrame OSS Library and is consumed at runtime by the OpenFrame client shipped by OpenFrame OSS Tenant. The pinned tenant dependency is `openframe_agent_lib` version `v0.0.5`.

## Responsibilities

The Agent Configuration Service has four primary responsibilities:

- Create and retain the path to the secured agent configuration file.
- Persist registration identity fields without overwriting tokens written by another operation.
- Persist access and refresh tokens without overwriting registration identity fields.
- Detect corrupt JSON, quarantine the unreadable file, and rebuild a usable configuration when possible.

The service deliberately owns persistence rather than registration or authentication workflows. Registration and authentication clients supply values to this service, while callers retrieve the values required to contact backend services.

## Source And Ownership

The implementation is defined in the OpenFrame OSS Library source file [`agent_configuration_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_configuration_service.rs). In this tenant repository, it runs as part of the OpenFrame client.

## Architecture Overview

The service sits between higher-level client services and the local secured filesystem. Its direct collaborators are the directory manager, the agent configuration model, persisted machine information used during repair, and filesystem helpers for JSON reads, quarantine copies, and atomic writes.

```mermaid
flowchart LR
    AuthService["Agent Authentication Service"] --> ConfigService["Agent Configuration Service"]
    RegistrationService["Agent Registration Service"] --> ConfigService
    ConfigService --> AgentModel["Agent Configuration"]
    ConfigService --> DirectoryManager["Directory Manager"]
    ConfigService --> FsHelpers["JSON and Atomic Write Helpers"]
    ConfigService --> ConfigFile["secured_dir/agent_config.json"]
    MachineRecord["Persisted Machine Information"] --> ConfigService
```

The authentication and registration services are represented as consumers of this module because the provided module tree identifies them as neighboring client services. Their internal implementation is outside the supplied component source, so this document describes only the configuration boundary they use.

## Configuration Storage

When constructed, the service asks the `DirectoryManager` to ensure the required directories exist, then resolves the configuration path as:

```text
secured_dir/agent_config.json
```

The exact absolute location is platform- and installation-dependent because it is supplied by `DirectoryManager`. The service does not hard-code an operating-system-specific path.

The persisted `AgentConfiguration` model contains the fields manipulated by this module:

| Field | Written by | Read by | Role |
| --- | --- | --- | --- |
| `machine_id` | `save_registration_data`, repair from machine information | `get_machine_id`, `get_registration_credentials` | Stable device identity used during registration |
| `client_id` | `save_registration_data`, repair from machine information | `get_client_credentials` | Client identity presented to authentication flows |
| `client_secret` | `save_registration_data`, repair from machine information | `get_registration_credentials`, `get_client_credentials` | Registration or client credential secret |
| `access_token` | `update_tokens` | `get_access_token` | Short-lived authenticated access credential |
| `refresh_token` | `update_tokens` | `get_refresh_token` | Credential used to obtain a new access token |

Missing fields are supplied by `AgentConfiguration::default()` when the JSON file does not yet exist. The service does not expose a separate initialization method for an empty file; its read path treats an absent JSON document as a default configuration.

## Lifecycle

### Construction

`AgentConfigurationService::new` accepts a `DirectoryManager`, derives the secured configuration path, and calls `ensure_directories`. If directory creation or validation fails, construction returns an error and no service is produced.

The service stores an `Arc<Mutex<()>>` write lock. Cloning the service clones the lock handle, so all clones coordinate read-modify-write operations.

### Registration Data

`save_registration_data` serializes access to the following sequence:

1. Acquire the write lock.
2. Read the current configuration.
3. Replace `machine_id`, `client_id`, and `client_secret`.
4. Preserve the existing token fields.
5. Serialize and atomically write the complete configuration.

This prevents registration updates from accidentally clearing tokens that are already present.

### Token Updates

`update_tokens` follows the same locked read-modify-write pattern, but replaces only `access_token` and `refresh_token`. Registration identity fields remain unchanged.

### Reads

The getter methods read the full JSON document and return selected values:

- `get_machine_id` returns the machine identifier.
- `get_registration_credentials` returns `(machine_id, client_secret)`.
- `get_client_credentials` returns `(client_id, client_secret)`.
- `get_access_token` returns the access token.
- `get_refresh_token` returns the refresh token.

The getters do not acquire the write lock because they do not modify the file. The underlying read helper is responsible for parsing the JSON and reporting filesystem or deserialization errors.

## Corruption Recovery

`replace_corrupt` is the recovery entry point for a configuration that cannot be parsed. It first acquires the write lock and calls the normal read path:

- If the file is readable, recovery is unnecessary and the method returns successfully.
- If the read fails with `CorruptJson`, recovery continues.
- Other errors are returned without replacing the file.

Before rebuilding, the service attempts to copy the original file to the quarantine path represented by `agent_config.json.corrupt`. Failure to make that copy is logged as a warning, but does not prevent recovery.

```mermaid
flowchart TD
    Start["Start Recovery"] --> Read["Read agent_config.json"]
    Read --> Valid{{"Configuration valid?"}}
    Valid -->|"Yes"| Done["Return successfully"]
    Valid -->|"No, non-JSON error"| Error["Return error"]
    Valid -->|"No, corrupt JSON"| Quarantine["Copy to agent_config.json.corrupt"]
    Quarantine --> Saved{{"Persisted machine record available?"}}
    Saved -->|"Yes"| Rebuild["Rebuild identity and clear tokens"]
    Saved -->|"No"| Empty["Write default configuration"]
    Rebuild --> DoneRepair["Log repair and return"]
    Empty --> Register["Log that registration is required"]
    Register --> DoneRepair
```

### Recovery With Persisted Machine Information

When a `PersistedMachineInfo` record is supplied, the service rebuilds a configuration with:

- The saved `machine_id`.
- A derived client ID in the form `agent_<machine_id>`.
- The saved `client_secret`.
- Default values for the remaining fields, which clears access and refresh tokens.

This preserves the device identity and registration secret while requiring authentication to establish fresh tokens.

### Recovery Without Persisted Machine Information

When no machine record is available, the service writes a default `AgentConfiguration`. The device must register again. The implementation logs an error that directs an operator to run the client authentication command with the installation command's arguments.

## Data Flow

The normal registration and token-refresh paths use independent update methods but share the same persistence strategy.

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Config as Agent Configuration Service
    participant Disk as Secured Filesystem
    Caller->>Config: save_registration_data or update_tokens
    Config->>Config: Acquire shared write lock
    Config->>Disk: Read current JSON
    Disk-->>Config: Existing configuration or defaults
    Config->>Config: Replace only operation-owned fields
    Config->>Disk: Atomic write complete JSON
    Disk-->>Config: Write result
    Config-->>Caller: Success or error
```

Atomic replacement means readers should observe either the previous complete document or the newly written complete document, rather than a partially serialized JSON file. The service adds locking for concurrent writers within the process; atomic writing protects the file replacement boundary itself.

## API Surface

### `new`

Creates a service for a directory manager. It ensures the secured directory exists and records the path to `agent_config.json`.

### `save_registration_data`

Asynchronously updates the machine ID, client ID, and client secret while preserving tokens already stored in the file.

### `update_tokens`

Asynchronously updates the access and refresh tokens while preserving registration data.

### `get_machine_id`

Returns the stored machine ID.

### `get_registration_credentials`

Returns the machine ID and client secret as a tuple. This is the credential pair used by registration-oriented callers.

### `get_client_credentials`

Returns the client ID and client secret as a tuple.

### `get_access_token`

Returns the stored access token.

### `get_refresh_token`

Returns the stored refresh token.

### `replace_corrupt`

Repairs a corrupt configuration, optionally using persisted machine information. It preserves the corrupt input as a quarantine copy on a best-effort basis and clears tokens during reconstruction.

## Concurrency And Consistency

The service uses a process-local asynchronous mutex around every modifying operation and recovery operation. The lock is shared through `Arc`, which is important because `AgentConfigurationService` is cloneable and multiple client tasks can hold a service clone.

The lock covers the entire read-modify-write sequence. Locking only the final write would allow two callers to read the same old document and cause the later writer to lose fields changed by the first writer. By holding the lock across the read and write, registration updates and token updates compose safely.

Getter operations are not locked. They perform a single file read and do not perform a read-modify-write cycle. Callers should treat a read error as a configuration availability problem rather than assuming that an empty string represents a valid credential.

## Error Handling And Observability

Errors are propagated with context at the boundaries most useful to operators:

- Directory setup errors identify failure to ensure the secured directory.
- Serialization errors identify failure to serialize the agent configuration.
- Write errors include the configuration path.
- Corrupt JSON is distinguished from other read failures so only parse corruption triggers replacement.

Recovery emits warnings when the corrupt file cannot be copied or when a corrupt file is rebuilt from persisted machine information. If no machine record exists, it emits an error because registration is required again.

## Security Considerations

The configuration file contains client secrets and authentication tokens, so it is deliberately placed under the directory manager's secured directory. This module establishes the location and persistence behavior, while directory permission enforcement remains the responsibility of the platform directory and permission components.

Recovery intentionally does not retain access or refresh tokens. Reconstructed configurations use default token values, reducing the risk of carrying forward credentials from a file that could not be trusted or parsed.

The service returns credential strings directly to callers. Callers should avoid logging returned values and should rely on the client's existing secure logging practices.

## Operational Scenarios

| Scenario | Expected behavior |
| --- | --- |
| First construction on a new installation | Secured directories are created and the service points to the default configuration path. |
| Registration completes | Registration fields are saved, while any existing tokens are preserved. |
| Token refresh completes | Both tokens are replaced, while registration fields are preserved. |
| Configuration file is absent | Reads use a default model until a write creates the file. |
| Configuration contains invalid JSON and machine data exists | The original is quarantined when possible, identity is rebuilt, and tokens are cleared. |
| Configuration contains invalid JSON and machine data is absent | A default configuration is written and the device must register again. |
| Directory creation or file writing fails | An error is returned with contextual information. |

## Design Summary

The Agent Configuration Service is intentionally small but central to client continuity. It provides a single persistence boundary for identity and tokens, coordinates concurrent writers, writes complete documents atomically, and offers a recovery path that prefers preserving a known machine identity over forcing a new registration. The surrounding client services remain responsible for obtaining credentials, authenticating, registering the agent, and deciding when recovery should be invoked.
