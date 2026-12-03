# Initial Configuration Service

The Initial Configuration Service is the OpenFrame client’s durable store for installation-time and early-runtime configuration. It loads and updates a JSON document in the client’s secured application directory, exposes typed accessors for connection and identity settings, and provides lifecycle operations for one-time credentials and deferred remote-access configuration.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is run by this repository’s `openframe-client` application. The pinned library dependency is version `7.0.11`; the documented source is [`initial_configuration_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_configuration_service.rs).

## Purpose And Scope

The service has four responsibilities:

- Establish the secured directory and derive the configuration file path.
- Read the persisted `InitialConfiguration` document and expose individual values.
- Serialize read-modify-write updates so concurrent updates do not overwrite each other.
- Persist replacements atomically and determine whether the client has enough configuration to proceed.

It is intentionally a storage and access service. It does not authenticate the client, register the agent, contact the gateway, or validate the remote-access mode with a backend. Those workflows consume the values exposed here.

## Position In The Client

The service belongs to the Rust `openframe-client-core` library, under the client services layer. It sits between installation and authentication workflows and the platform filesystem abstraction.

```mermaid
flowchart LR
    Install["Installation And Authentication Workflows"] --> Initial["Initial Configuration Service"]
    Runtime["Client Runtime Services"] --> Initial
    Initial --> Model["Initial Configuration Model"]
    Initial --> Directories["Directory Manager"]
    Initial --> Filesystem["JSON Read And Atomic Write"]
    Directories --> Secured["Secured Application Directory"]
    Filesystem --> ConfigFile["initial_config.json"]
```

The service is assembled at runtime from upstream library code. In this repository, the service is part of the client image rather than a separately published tenant service.

## Storage Model

### Configuration Location

`InitialConfigurationService::new` asks the supplied `DirectoryManager` to ensure the application directories exist, then selects the secured directory and appends `initial_config.json`:

```text
secured directory / initial_config.json
```

The concrete absolute path is platform-dependent because `DirectoryManager` owns platform directory selection. Callers should use the service rather than constructing the path themselves.

### Persisted Fields

The underlying `InitialConfiguration` model contains the following values:

| Field | Type | Role |
| --- | --- | --- |
| `server_host` | `String` | Server URL or host used by the client. A non-empty trimmed value is the readiness signal. |
| `initial_key` | `String` | Installation-time key used during initial setup. It can be cleared after the client has moved beyond initial authentication. |
| `log_key` | `String` | Key used for log streaming. It defaults to an empty string when absent in older files. |
| `local_mode` | `bool` | Indicates that the configuration was created for local operation. |
| `org_id` | `String` | Organization identity associated with the installation. |
| `user_id` | `String` | User identity associated with the installation. |
| `local_ca_cert_path` | `String` | Path to a local CA certificate when local TLS configuration is used. |
| `tags` | `Vec<DeviceTag>` | Device tags supplied during installation. |
| `remote_access_mode` | `Option<String>` | Install-time remote-access mode awaiting backend acknowledgement. |

Optional or newly introduced fields use serde defaults, allowing the service to read older configuration files without requiring every newer field to be present. The remote-access field is omitted during serialization when it is unset.

## Architecture And Invariants

The service owns two pieces of state:

- `config_file_path`, a `PathBuf` derived from the secured directory.
- `write_lock`, an `Arc<Mutex<()>>` shared by cloned service instances.

The shared lock is important: cloning the service does not create an independent write domain. All clones coordinate read-modify-write operations through the same mutex.

```mermaid
flowchart TD
    Constructor["new(directory_manager)"] --> Ensure["Ensure Secured Directories"]
    Ensure --> Path["Derive initial_config.json Path"]
    Path --> State["Store Path And Shared Write Lock"]
    State --> Readers["Read Accessors"]
    State --> Writers["Locked Mutators"]
    Readers --> JsonRead["read_json"]
    Writers --> JsonRead
    Writers --> Serialize["Serialize Pretty JSON"]
    Serialize --> Atomic["atomic_write"]
```

### Read Consistency

Every accessor reads the current file rather than returning a cached snapshot. This keeps values observable across service clones and after updates, at the cost of performing a filesystem read for each accessor.

### Write Consistency

Mutating methods acquire the lock, read the complete configuration, modify one field, and save the complete document. This prevents two overlapping field updates from losing one another. If a mutex is poisoned, the implementation recovers the inner guard and continues with the recovered state.

### File Integrity

`save` serializes the model as pretty JSON and delegates to `atomic_write`. The filesystem helper writes a temporary file in the target directory, flushes it, and atomically replaces the destination. This avoids exposing a partially written JSON document to readers during replacement.

## Public API

### Construction

#### `new`

Creates an `InitialConfigurationService` from a `DirectoryManager`.

- Ensures the required directories exist.
- Uses the secured directory as the configuration root.
- Returns an error if directory preparation fails.

Construction does not require that `initial_config.json` already exist. The file is required only when a read operation is performed.

### Read Operations

The following methods load the document and return one field:

- `get_initial_key` returns the installation key.
- `get_log_key` returns the log-stream key.
- `get_server_url` returns `server_host`.
- `get_org_id` returns the organization identifier.
- `get_user_id` returns the user identifier.
- `get_local_ca_cert_path` returns the local CA certificate path.
- `get_tags` returns the configured device tags.
- `get_remote_access_mode` returns the optional pending remote-access mode.

If the file does not exist, `get` returns an error stating that the initial configuration file does not exist. Malformed JSON or an underlying filesystem error is also propagated through the `Result` return type.

### Mode And Readiness Checks

#### `is_local_mode`

Returns true only when both conditions hold:

1. The binary was compiled with the `local-mode` feature.
2. The persisted configuration has `local_mode` set to true.

A persisted local-mode flag alone cannot enable local mode in a binary that was not built with the feature.

#### `is_configured`

Returns a boolean rather than a `Result`. It is true only when the file can be read and parsed and `server_host.trim()` is non-empty. Missing files, invalid files, and empty or whitespace-only server hosts all return false.

This makes the method suitable as a release condition for an awaiting-authentication gate: a partially written or incomplete file cannot mark the client as configured.

### Write Operations

#### `save`

Serializes a supplied `InitialConfiguration` and atomically replaces the JSON file. The method itself does not acquire `write_lock`; callers that update an individual field should use the service’s locked mutators or otherwise coordinate complete-document writes.

#### `save_log_key`

Reads the current configuration under the write lock, replaces `log_key`, and saves the full document. Serialization and write failures are given context identifying the log-key update.

#### `clear_initial_key`

Reads the current configuration under the write lock and clears `initial_key`. If the key is already empty, it returns successfully without writing. This supports one-time handling of the installation credential while avoiding unnecessary file replacement.

#### `clear_remote_access_mode`

Reads the current configuration under the write lock, sets `remote_access_mode` to `None`, and saves the full document. Clearing the value represents completion of the pending install-time remote-access handoff from the client’s perspective; backend acknowledgement is outside this service.

## Read And Write Flows

### Initial Read Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Config as Initial Configuration Service
    participant FS as JSON Filesystem
    participant Model as Initial Configuration Model
    Caller->>Config: Request configuration value
    Config->>FS: Read initial_config.json
    FS-->>Config: JSON bytes or missing file
    Config->>Model: Deserialize JSON
    Model-->>Config: Typed configuration
    Config-->>Caller: Requested field or error
```

### Field Update Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Config as Initial Configuration Service
    participant Lock as Shared Write Lock
    participant FS as JSON Filesystem
    Caller->>Config: Update one field
    Config->>Lock: Acquire mutex
    Config->>FS: Read complete JSON document
    FS-->>Config: Typed configuration
    Config->>Config: Replace requested field
    Config->>FS: Serialize and atomically write full document
    FS-->>Config: Write result
    Config->>Lock: Release mutex
    Config-->>Caller: Success or contextual error
```

### Configuration Readiness Flow

```mermaid
flowchart TD
    Start["Check Configuration"] --> Read["Read And Parse JSON"]
    Read -->|"Failure"| NotReady["Return False"]
    Read -->|"Success"| Host["Trim server_host"]
    Host -->|"Empty"| NotReady
    Host -->|"Non-empty"| Ready["Return True"]
```

## Error Handling

The service uses `anyhow::Result` and adds context at operation boundaries. Important failure cases include:

- Directory creation failure during construction.
- Missing configuration file during field access or a read-modify-write operation.
- Invalid JSON or incompatible persisted data.
- Serialization failure when saving the model.
- Temporary-file creation, flush, replacement, or permission failures during atomic persistence.

`is_configured` deliberately converts all read and parse failures into `false`, while field accessors preserve the underlying error for callers that need diagnostics.

## Security And Durability Considerations

- The configuration is placed under the platform-defined secured directory rather than a general log or cache directory.
- The initial key can be explicitly removed once it is no longer needed.
- Atomic replacement prevents readers from observing a half-written JSON file.
- The shared mutex prevents lost updates among service clones within the process.
- The persisted file contains credentials and identity-related values. Operational code should avoid logging the complete document or individual secrets.
- `save` writes the complete model. A caller should not use it for a partial update unless it has first loaded and preserved all fields that must remain unchanged.

## Operational Lifecycle

A typical client lifecycle uses the service as follows:

1. Construct the service during client initialization.
2. Installation code writes the initial configuration with the server host, initial key, identity fields, tags, and optional local settings.
3. Authentication and registration services read the server URL and initial key.
4. A log-key workflow stores `log_key` when it becomes available.
5. Runtime services use organization, user, tag, local TLS, and remote-access values as needed.
6. Initial authentication clears the initial key when the one-time credential is no longer required.
7. Remote-access processing clears the pending mode after the relevant handoff is complete.
8. Readiness checks use `is_configured` to distinguish a usable persisted configuration from a missing or incomplete one.

```mermaid
stateDiagram-v2
    [*] --> Unconfigured
    Unconfigured --> Configured: Parseable file with server host
    Configured --> InitialKeyPresent: Initial key available
    InitialKeyPresent --> InitialKeyCleared: clear_initial_key
    InitialKeyCleared --> Configured
    Configured --> RemoteModePending: remote access mode present
    RemoteModePending --> Configured: clear_remote_access_mode
```

## Integration Boundaries

The service is closely related to these client concerns, but each remains a separate responsibility:

- The client configuration and authentication services consume the server URL and credentials.
- Registration workflows use identity and tag data but own communication with the backend.
- Platform directory code selects and prepares the secured directory.
- Filesystem utilities own JSON decoding and atomic replacement mechanics.
- Local TLS configuration uses the persisted CA certificate path when local mode is active.

Because those modules are not documented in this run, this page describes the integration contracts without linking to unverified local documentation files.

## Maintenance Guidance

When extending `InitialConfiguration`:

1. Prefer serde defaults for fields that must remain compatible with existing installations.
2. Preserve the read-modify-write pattern for single-field updates.
3. Add a dedicated locked mutator when a new field needs lifecycle updates.
4. Keep readiness semantics conservative: only a parseable configuration with a usable server host should release the authentication gate.
5. Preserve atomic persistence and avoid replacing it with direct writes.
6. Add tests for missing files, malformed JSON, concurrent field updates, legacy files, and one-time credential clearing.

The authoritative implementation and its colocated tests are in the OpenFrame OSS Library source linked above; this repository consumes that implementation through the client artifact.
