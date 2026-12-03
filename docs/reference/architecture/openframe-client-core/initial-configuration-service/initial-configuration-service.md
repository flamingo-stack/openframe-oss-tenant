# Initial Configuration Service

The Initial Configuration Service is the OpenFrame client component responsible for persisting and reading the installation-time configuration that allows a client to identify its server, authenticate during initial setup, and apply tenant- and device-specific settings. It is implemented in the `openframe_agent_lib` client library and runs as part of this repository's OpenFrame client service.

The service stores one JSON document in the secured application directory. It provides read accessors for configuration consumers and serialized updates for mutable values such as the log-stream key, initial key, and remote-access mode.

## Purpose and Scope

The Initial Configuration Service provides a small, durable configuration boundary for the client bootstrap lifecycle. Its responsibilities are to:

- Derive the configuration path from a `DirectoryManager`.
- Ensure the secured directory exists before the service is used.
- Read and deserialize `initial_config.json`.
- Serialize an `InitialConfiguration` value as formatted JSON.
- Write updates atomically so readers do not observe a partially written file.
- Serialize read-modify-write operations so concurrent updates do not overwrite one another.
- Determine whether the client has enough configuration to release the awaiting-authentication gate.
- Expose installation metadata, identity fields, local-mode settings, tags, and remote-access state to the rest of the client.

The service does not authenticate with the server, register the agent, or publish messages itself. Those workflows consume the values exposed here.

## Module Location and Ownership

The implementation is supplied by the OpenFrame OSS Library at version `v0.0.5` of the Cargo artifact `openframe_agent_lib`. This repository consumes that library and runs the service within its OpenFrame client deployment.

Implementation source: [Initial Configuration Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_configuration_service.rs)

The primary implementation type is `InitialConfigurationService`. Its persisted value is `InitialConfiguration`, and its filesystem primitives are supplied by the client library's `DirectoryManager`, `read_json`, and `atomic_write` components.

## Architecture Overview

```mermaid
flowchart LR
    Bootstrap["Client bootstrap"] --> Service["InitialConfigurationService"]
    Service --> Directory["DirectoryManager"]
    Directory --> Secured["Secured application directory"]
    Service --> Json["initial_config.json"]
    Service --> Model["InitialConfiguration"]
    Model --> Consumers["Authentication, registration, logging, and runtime services"]
    Service --> Gate["Configured-state gate"]
```

The service sits between client startup and the persisted configuration document. Consumers use its accessors rather than managing the file directly. This centralizes path selection, parsing, serialization, and update concurrency in one component.

## Persisted Configuration Model

`InitialConfiguration` contains the following fields:

| Field | Type | Role |
| --- | --- | --- |
| `server_host` | `String` | Server URL or host used by client network workflows. |
| `initial_key` | `String` | Installation-time key used during initial authentication. |
| `log_key` | `String` | Log-stream key supplied at installation or obtained later. |
| `local_mode` | `bool` | Indicates whether the persisted configuration requests local-mode behavior. |
| `org_id` | `String` | Organization identifier associated with the installation. |
| `user_id` | `String` | User identifier associated with the installation. |
| `local_ca_cert_path` | `String` | Path to a local CA certificate used by local deployments. |
| `tags` | `Vec<DeviceTag>` | Device tags assigned during installation or configuration. |
| `remote_access_mode` | `Option<String>` | Install-time remote-access mode awaiting backend acknowledgement. |

Several fields use serde defaults, allowing older configuration files that do not contain newer optional values to remain readable. The optional remote-access field is omitted when it is `None`.

## File Placement and Initialization

`new` receives a `DirectoryManager` and derives the file path as:

```text
<secured-directory>/initial_config.json
```

Before returning, it calls `ensure_directories` on the directory manager. A failure to create or validate the secured directory is returned with the context `Failed to ensure secured directory exists`.

The service stores the resulting path and an `Arc<Mutex<()>>` write lock. Cloning the service preserves both the configuration path and the shared lock, so clones coordinate their updates rather than creating independent synchronization domains.

```mermaid
sequenceDiagram
    participant Startup as Client startup
    participant Dirs as DirectoryManager
    participant Service as InitialConfigurationService
    participant Disk as Secured directory
    Startup->>Service: new(directory_manager)
    Service->>Dirs: secured_dir()
    Service->>Dirs: ensure_directories()
    Dirs->>Disk: Create or validate directory
    Disk-->>Service: Directory ready
    Service-->>Startup: Service with config path and shared lock
```

## Read Operations

The private `get` method is the common read path for all accessors. It calls `read_json` for the derived file path and then requires a value to be present. A missing file therefore produces the error `Initial configuration file does not exist`; malformed JSON is returned as a parsing error from the filesystem utility.

The public accessors are:

- `get_initial_key` returns a cloned initial key.
- `get_log_key` returns the configured log key.
- `get_server_url` returns the configured server host.
- `get_org_id` returns the organization identifier.
- `get_user_id` returns the user identifier.
- `get_local_ca_cert_path` returns the local CA certificate path.
- `get_tags` returns the configured device tags.
- `get_remote_access_mode` returns the optional pending remote-access mode.
- `is_local_mode` reports local mode only when the library's `local-mode` feature is compiled in and the persisted `local_mode` flag is true.

All accessors return `Result`, so callers can distinguish a valid value from a missing, unreadable, or malformed configuration file.

## Configuration Readiness

`is_configured` is intentionally different from the value accessors. It is a non-throwing readiness check used as the release condition for the awaiting-authentication gate.

It returns `true` only when:

1. The configuration file can be read and parsed.
2. A configuration object exists.
3. `server_host`, after trimming whitespace, is not empty.

Any read or parse failure returns `false`. The check therefore treats a missing, malformed, or partially written configuration as not configured. It does not require every field to be populated, so server-host presence is the minimum readiness contract represented by this service.

```mermaid
flowchart TD
    Start["Check configuration"] --> Read["Read and parse JSON"]
    Read -->|"Failure or missing file"| NotReady["Return false"]
    Read --> Host["Trim server_host"]
    Host -->|"Empty"| NotReady
    Host -->|"Non-empty"| Ready["Return true"]
```

## Write Operations and Concurrency

`save` is the general persistence operation. It:

1. Serializes the supplied `InitialConfiguration` using pretty-printed JSON.
2. Writes the serialized bytes with `atomic_write`.
3. Adds contextual errors for serialization and persistence failures.

The atomic writer creates a temporary file in the target directory, writes and flushes it, and then replaces the target path atomically. This prevents a reader from observing a partially written JSON document during normal replacement. On Unix, the temporary file permissions are restored to `0644` before persistence; the containing secured directory remains responsible for the broader directory-level protection policy.

Methods that modify only selected fields acquire the shared mutex before reading and saving:

- `save_log_key` replaces `log_key`.
- `clear_initial_key` empties `initial_key`, returning early when it is already empty.
- `clear_remote_access_mode` sets `remote_access_mode` to `None`.

Each update follows a read-modify-write sequence while holding the lock. If a mutex is poisoned, the implementation recovers the contained guard rather than failing solely because of the poisoned state.

```mermaid
sequenceDiagram
    participant Caller as Configuration consumer
    participant Lock as Shared write lock
    participant Service as InitialConfigurationService
    participant Disk as initial_config.json
    Caller->>Service: save_log_key or clear field
    Service->>Lock: Acquire
    Service->>Disk: Read current JSON
    Disk-->>Service: InitialConfiguration
    Service->>Service: Modify selected field
    Service->>Disk: Serialize and atomic_write
    Disk-->>Service: Persisted replacement
    Service->>Lock: Release
    Service-->>Caller: Result
```

## Initial Key Lifecycle

The initial key is exposed through `get_initial_key` and can be removed through `clear_initial_key`. Clearing is idempotent: when the key is already empty, the method returns successfully without writing the file again.

The field represents installation-time authentication state. Once the client no longer needs that state, clearing it reduces the amount of bootstrap credential material retained in the configuration file. The service itself does not decide when the key is safe to clear; the authentication or registration workflow makes that lifecycle decision and calls the service operation.

## Log Key Lifecycle

The log key is read with `get_log_key` and replaced with `save_log_key`. The model documentation identifies it as a key supplied by the install command or fetched later, while the initial key is dropped once it is held.

Because `save_log_key` uses the same serialized update path as the other mutable fields, a log-key update preserves unrelated configuration fields already on disk.

## Remote-Access Mode Lifecycle

`get_remote_access_mode` returns the optional value recorded during installation. `clear_remote_access_mode` removes it after the pending mode has been acknowledged or is otherwise no longer required.

The optional representation distinguishes three cases at the API boundary:

- `Some(value)`: a remote-access mode is pending.
- `None`: no pending remote-access mode is stored.
- An error: the configuration could not be read.

The service does not apply the mode or communicate with the backend. It only persists and exposes the pending state for the remote-access workflow.

## Dependency Relationships

```mermaid
flowchart TD
    Service["InitialConfigurationService"] --> Config["InitialConfiguration"]
    Service --> Tags["DeviceTag"]
    Service --> Dirs["DirectoryManager"]
    Service --> Read["read_json"]
    Service --> Write["atomic_write"]
    Config --> Identity["Server and tenant identity"]
    Config --> Security["Initial and log keys"]
    Config --> Runtime["Local mode, CA path, tags, and remote access"]
```

The module has a deliberately narrow dependency surface:

- `InitialConfiguration` defines the serialized schema.
- `DeviceTag` supplies the element type for the persisted `tags` list.
- `DirectoryManager` determines the secured storage location and prepares directories.
- `read_json` provides typed deserialization and missing-file handling.
- `atomic_write` provides durable replacement semantics for saves.

The service does not depend directly on network clients, NATS, registration endpoints, or authentication protocols. This keeps persistence concerns separate from the workflows that consume the values.

## End-to-End Bootstrap Flow

```mermaid
flowchart LR
    Install["Installer or bootstrap input"] --> Save["Save InitialConfiguration"]
    Save --> File["Secured initial_config.json"]
    File --> Ready["is_configured"]
    Ready --> Auth["Initial authentication"]
    Auth --> Registration["Agent registration"]
    Registration --> Runtime["Client runtime services"]
    Auth --> ClearKey["clear_initial_key"]
    Runtime --> SaveLog["save_log_key when refreshed"]
    Runtime --> ClearMode["clear_remote_access_mode after acknowledgement"]
    SaveLog --> File
    ClearKey --> File
    ClearMode --> File
```

A typical lifecycle is:

1. Installation or an initial configuration workflow constructs an `InitialConfiguration` value.
2. The service writes it to the secured configuration path.
3. Client startup calls `is_configured` to determine whether the minimum server identity is available.
4. Authentication and registration workflows read the server URL, initial key, organization, user, tags, and local TLS settings as needed.
5. The initial key is cleared after the bootstrap credential is no longer needed.
6. A log key may be saved later without replacing unrelated fields.
7. A pending remote-access mode is cleared after its backend lifecycle completes.

## Error Handling and Operational Considerations

The service surfaces filesystem and serialization failures instead of silently substituting defaults for required configuration. Callers should handle these cases explicitly during startup and authentication.

Important operational behaviors include:

- A missing file is an error for field accessors but simply produces `false` from `is_configured`.
- Invalid JSON prevents configuration readiness and is reported by accessor methods.
- Empty or whitespace-only `server_host` does not release the configured-state gate.
- Concurrent field updates are serialized through the shared mutex.
- File replacement is atomic, reducing the risk of torn JSON writes.
- The configuration path is derived from the secured directory rather than being supplied independently by callers.
- The service creates the required directory during construction, but later permission or disk failures can still cause reads or writes to fail.

## API Summary

| Operation | Effect | Failure behavior |
| --- | --- | --- |
| `new` | Creates a service for the secured configuration path. | Returns an error if directory preparation fails. |
| `get_initial_key` | Reads the initial authentication key. | Errors when the file is missing, unreadable, or invalid. |
| `get_log_key` | Reads the log-stream key. | Errors when the file is missing, unreadable, or invalid. |
| `save_log_key` | Updates only the log-stream key. | Errors if read, serialization, or atomic write fails. |
| `get_server_url` | Reads the configured server host. | Errors when the file is missing, unreadable, or invalid. |
| `is_local_mode` | Evaluates compile-time local-mode support and persisted state. | Errors if the configuration cannot be read. |
| `get_org_id` | Reads the organization identifier. | Errors when the file is missing, unreadable, or invalid. |
| `get_user_id` | Reads the user identifier. | Errors when the file is missing, unreadable, or invalid. |
| `get_local_ca_cert_path` | Reads the local CA certificate path. | Errors when the file is missing, unreadable, or invalid. |
| `get_tags` | Reads device tags. | Errors when the file is missing, unreadable, or invalid. |
| `get_remote_access_mode` | Reads the pending remote-access mode. | Errors when the file is missing, unreadable, or invalid. |
| `clear_remote_access_mode` | Removes the pending remote-access mode. | Errors if read or atomic write fails. |
| `is_configured` | Checks for a parseable file with a non-empty server host. | Returns `false` for all read, parse, or readiness failures. |
| `clear_initial_key` | Removes the initial key, idempotently. | Errors if read or atomic write fails. |
| `save` | Replaces the complete configuration document. | Errors on serialization or atomic write failure. |

## Maintenance Guidance

Changes to the persisted schema should preserve serde defaults or provide an explicit migration strategy so existing installations remain readable. Changes to mutable-field operations should retain the shared read-modify-write lock; bypassing it can cause one update to discard another update made by a concurrent caller.

Changes to the readiness rule affect startup authentication behavior. In particular, relaxing `is_configured` to accept an empty server host could release the awaiting-authentication gate before the client has a usable destination. Changes to file-writing behavior should also preserve atomic replacement semantics.

For implementation details, consult the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_configuration_service.rs).
