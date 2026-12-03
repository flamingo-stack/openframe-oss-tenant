# Services Initial Configuration

## Overview

The Services Initial Configuration module provides the OpenFrame client with a small, file-backed service for storing and retrieving the configuration required during installation and the first authenticated run. It is implemented by `InitialConfigurationService` in the OpenFrame OSS Library and runs as part of the client artifact consumed by OpenFrame OSS Tenant.

The service owns the secured configuration file, converts the persisted JSON document into typed configuration values, and exposes focused accessors for authentication, server connectivity, organization identity, local TLS, device tags, logging, and remote-access setup. It also provides narrowly scoped mutations for values that change during the client lifecycle, such as the log key, initial key, and pending remote-access mode.

The implementation source is in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_configuration_service.rs). In this repository, it is supplied through the pinned `openframe_agent_lib` dependency at version `v0.0.5` and is used by the `openframe-client` service.

## Responsibilities

The module has four primary responsibilities:

1. **Locate configuration**: derive `initial_config.json` from the secured directory supplied by `DirectoryManager`.
2. **Read typed state**: deserialize the JSON file into `InitialConfiguration` and expose individual values through accessors.
3. **Persist lifecycle updates**: update selected fields and write the complete document atomically.
4. **Gate client readiness**: determine whether a parseable configuration contains a non-empty server host and can therefore release the awaiting-authentication gate.

It is deliberately not an authentication client, registration client, or configuration validator. Those responsibilities belong to the surrounding client services. This module supplies their durable initial configuration state.

## Architecture Overview

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> InitialService["InitialConfigurationService"]
    InitialService --> DirectoryManager["DirectoryManager"]
    InitialService --> ConfigModel["InitialConfiguration"]
    InitialService --> JsonReader["read_json"]
    InitialService --> AtomicWriter["atomic_write"]
    DirectoryManager --> SecuredDirectory["Secured Directory"]
    JsonReader --> ConfigFile["initial_config.json"]
    AtomicWriter --> ConfigFile
```

`DirectoryManager` supplies the storage location. `InitialConfigurationService` adds the fixed filename and owns the read-modify-write workflow. `InitialConfiguration` defines the serialized schema. The filesystem helpers provide tolerant reads and crash-resistant replacement writes.

## Configuration Model

The persisted document is represented by `InitialConfiguration`. Its fields are:

| Field | Type | Purpose |
| --- | --- | --- |
| `server_host` | `String` | Server URL or host used by the client. It is the required readiness field. |
| `initial_key` | `String` | Installation-time key used during initial authentication. |
| `log_key` | `String` | Logs-stream key supplied during installation or fetched later. It has a default for older files. |
| `local_mode` | `bool` | Requests local-mode behavior when the client is built with the local-mode feature. |
| `org_id` | `String` | Organization identity associated with the installation. |
| `user_id` | `String` | User identity associated with the installation. |
| `local_ca_cert_path` | `String` | Path to the local CA certificate used for local deployments. |
| `tags` | `Vec<DeviceTag>` | Device tags associated with the client. |
| `remote_access_mode` | `Option<String>` | Install-time remote-access mode awaiting backend acknowledgement. |

The optional or defaulted fields support compatibility with configuration files written by earlier client versions. `remote_access_mode` is omitted when it is absent because the model uses `skip_serializing_if` for that field.

## Storage Lifecycle

### Initialization

`InitialConfigurationService::new` receives a `DirectoryManager`, obtains its secured directory, and appends `initial_config.json`. Before returning, it calls `ensure_directories` so the storage hierarchy exists before later reads or writes occur.

The service stores the resulting path and creates an `Arc<Mutex<()>>` write lock. Cloning the service preserves access to the same lock, so cloned service handles coordinate their helper mutations.

### Reading

The private `get` method calls `read_json` for the configuration path. A missing file becomes an error with the context `Initial configuration file does not exist`; malformed JSON or filesystem failures are propagated as errors from the filesystem layer.

All accessors read the complete document and then return one field. This keeps the schema interpretation centralized and prevents callers from handling raw JSON directly.

### Writing

`save` serializes the supplied `InitialConfiguration` as pretty-printed JSON and delegates to `atomic_write`. The atomic writer creates a temporary file in the target directory, writes and flushes its contents, and then replaces the target path atomically. This avoids exposing a partially written configuration file during replacement or process interruption.

The service does not perform field-level validation in `save`. In particular, it can persist an empty server host, empty identifiers, or an empty initial key. Readiness is evaluated separately by `is_configured`.

### Concurrent Updates

`save_log_key`, `clear_remote_access_mode`, and `clear_initial_key` acquire the shared write lock before reading the document, changing one field, and saving the complete document. This prevents two helper updates from losing each other's changes in a read-modify-write race.

The public `save` method does not acquire the service lock itself. Callers that use `save` directly must coordinate concurrent writes externally; the lock protects the service's built-in field-specific mutation methods.

## Public API

### Construction and Persistence

| Component | Behavior |
| --- | --- |
| `new` | Builds a service for the secured directory and ensures required directories exist. |
| `save` | Serializes and atomically persists a complete `InitialConfiguration`. |
| `is_configured` | Returns `true` only when the file can be read and parsed and `server_host` is non-empty after trimming. It intentionally returns `false` for missing, malformed, or unusable configuration. |

`is_configured` is the only readiness method that does not return `Result`. It treats all read and parse failures as not configured, which is appropriate for an authentication-startup gate that must not proceed on uncertain state.

### Read Accessors

| Component | Returned value |
| --- | --- |
| `get_initial_key` | Installation-time initial key. |
| `get_log_key` | Logs-stream key. |
| `get_server_url` | Stored server host. |
| `is_local_mode` | `true` only when the binary has the `local-mode` feature enabled and the stored `local_mode` flag is true. |
| `get_org_id` | Organization identifier. |
| `get_user_id` | User identifier. |
| `get_local_ca_cert_path` | Local CA certificate path. |
| `get_tags` | Device tags. |
| `get_remote_access_mode` | Optional pending remote-access mode. |

Each accessor propagates errors from the underlying configuration read, except `is_configured`, which converts failures into `false`.

### Lifecycle Mutators

| Component | Behavior |
| --- | --- |
| `save_log_key` | Replaces `log_key` while preserving all other fields. |
| `clear_initial_key` | Replaces a non-empty `initial_key` with an empty string. It is idempotent when the key is already empty. |
| `clear_remote_access_mode` | Sets `remote_access_mode` to `None` while preserving all other fields. |

These methods update the complete configuration document rather than writing separate field files. They preserve unrelated fields by reading the current document first.

## Data Flow

```mermaid
flowchart TD
    Start["Client Requests Configuration"] --> Read["read_json Reads File"]
    Read --> Parse["Deserialize InitialConfiguration"]
    Parse --> Accessor["Return Requested Field"]
    Accessor --> Consumer["Authentication, Logging, or Client Service"]
    Mutator["Lifecycle Mutation"] --> Lock["Acquire Shared Write Lock"]
    Lock --> ReadCurrent["Read Current Configuration"]
    ReadCurrent --> Change["Change One Field"]
    Change --> Serialize["Serialize Complete Document"]
    Serialize --> Atomic["atomic_write"]
    Atomic --> Replace["Atomically Replace File"]
```

A mutation always follows a read-modify-write sequence. The lock covers that sequence for the built-in mutators, while `atomic_write` protects the file replacement itself from partial-write exposure.

## Readiness And Authentication Semantics

The initial key is an installation credential and is exposed by `get_initial_key`. Once the client no longer needs it, `clear_initial_key` removes it from the persisted configuration while leaving the rest of the document intact. The method avoids an unnecessary write when the key is already empty.

`is_configured` does not require an initial key, organization ID, user ID, or remote-access mode. Its release condition is intentionally narrower: the file must parse and the trimmed `server_host` must not be empty. This allows the client to distinguish a usable base configuration from a partially written, missing, or malformed file without making assumptions about the later authentication state.

The local-mode accessor adds a compile-time guard: a stored `local_mode` value is effective only when the binary was built with the `local-mode` feature. A configuration file alone cannot enable local mode in a binary that does not support that feature.

## Process Flow: Initial Installation

```mermaid
flowchart TD
    Construct["Construct Service"] --> Ensure["Ensure Secured Directory"]
    Ensure --> SaveConfig["Save Complete InitialConfiguration"]
    SaveConfig --> Ready["is_configured Returns True When Server Host Is Usable"]
    Ready --> InitialAuth["Initial Authentication Uses Initial Key"]
    InitialAuth --> SaveLog["Save Log Key If Obtained"]
    SaveLog --> ClearKey["Clear Initial Key When No Longer Needed"]
    ClearKey --> Running["Client Continues With Persisted Runtime Configuration"]
```

The service itself does not orchestrate authentication. It provides the durable state consumed by the initial-authentication and registration portions of the client. Those consumers decide when to save a newly obtained log key or clear the installation key.

## Error Handling and Recovery

The module preserves contextual errors at the boundaries where failures are most useful to operators:

- Directory creation failures are reported as failures to ensure the secured directory exists.
- Missing configuration is reported as an absent initial configuration file.
- Serialization failures are reported as failures to serialize the initial configuration to JSON.
- Atomic-write failures include the target configuration path.
- Field-specific save failures identify the operation, such as saving the configuration with a log key or without a remote-access mode.

A malformed file causes normal accessors and mutators to return an error. The readiness probe instead returns `false`, preventing a malformed file from being treated as a configured client. Recovery from a malformed or incompatible file is outside this service; an installation or repair flow must replace it with a valid complete configuration.

## Security and Durability Considerations

- The file is placed under the `DirectoryManager` secured directory rather than a general logs or application directory.
- The initial key, log key, and identifiers are stored in the same JSON document, so filesystem permissions on the secured directory and file are part of the security boundary.
- `atomic_write` uses a temporary file, flushes it, and atomically replaces the target. This reduces the risk of readers observing a partial document after a crash.
- `clear_initial_key` removes the key from the next persisted document, but this module does not provide secure media erasure of previously written filesystem blocks.
- The service does not redact values itself. Callers and logging configuration must avoid emitting credentials or tokens.

## Dependency Relationships

```mermaid
flowchart LR
    InitialService["InitialConfigurationService"] --> Model["InitialConfiguration"]
    InitialService --> Tags["DeviceTag"]
    InitialService --> Directories["DirectoryManager"]
    InitialService --> ReadHelper["read_json"]
    InitialService --> WriteHelper["atomic_write"]
    ReadHelper --> Serde["JSON Deserialization"]
    WriteHelper --> Filesystem["Atomic Filesystem Replacement"]
    InitialService --> AuthConsumers["Initial Authentication and Registration Services"]
    InitialService --> RuntimeConsumers["Logging, TLS, and Remote Access Services"]
```

The model and filesystem utilities come from the OpenFrame client core in the OpenFrame OSS Library. The higher-level consumers are separate client services; they use this service as a configuration boundary rather than accessing `initial_config.json` directly.

## Operational Guidance

### Creating a Configuration

Use `InitialConfigurationService::new` with the client’s `DirectoryManager`, construct a complete `InitialConfiguration`, and call `save`. The service will create the secured directory and atomically write the JSON file.

### Updating A Single Value

Prefer the dedicated mutators for lifecycle-owned fields:

- Use `save_log_key` to change the logs-stream key.
- Use `clear_initial_key` after initial authentication has completed.
- Use `clear_remote_access_mode` after the backend has acknowledged the requested mode.

These methods preserve unrelated configuration fields and serialize their read-modify-write operations.

### Checking Startup Readiness

Use `is_configured` when deciding whether the client has enough persisted state to leave an awaiting-authentication or preconfiguration state. Use the fallible accessors when the caller needs a specific value and must distinguish a missing or invalid file from an absent optional value.

## Scope and Non-Goals

The Services Initial Configuration module does not:

- Register an agent or exchange tokens with the server.
- Validate URLs, identifiers, tags, certificate paths, or remote-access mode names.
- Manage secrets outside `initial_config.json`.
- Merge arbitrary partial JSON updates.
- Coordinate external service startup or retry policy.

Those concerns belong to the surrounding OpenFrame client services and platform modules. This module remains focused on typed persistence and controlled lifecycle updates for initial client configuration.

## Source Reference

- [Initial Configuration Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_configuration_service.rs)
