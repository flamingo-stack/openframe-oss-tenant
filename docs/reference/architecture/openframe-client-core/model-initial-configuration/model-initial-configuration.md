# Model Initial Configuration

The Model Initial Configuration module defines the persisted bootstrap configuration used by the OpenFrame client. It is implemented by the `InitialConfiguration` Rust struct in the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client binaries through the `openframe_agent_lib` artifact.

The model captures the information required to connect a newly installed client to its server, associate it with an organization and user, configure local certificate trust, apply device tags, and complete remote-access setup. It also represents the transition from installation-time credentials to steady-state log streaming credentials.

## Module Identity

| Property | Value |
|---|---|
| Display name | Model Initial Configuration |
| Rust type | `InitialConfiguration` |
| Source module | `openframe-oss-lib.clients.openframe-client.src.models.initial_configuration` |
| Source file | `clients/openframe-client/src/models/initial_configuration.rs` |
| Runtime artifact | `openframe_agent_lib` |
| Artifact version in this repository | `v0.0.5` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/initial_configuration.rs) |

## Purpose and Responsibilities

`InitialConfiguration` is a data-transfer and persistence model rather than an orchestration service. Its responsibilities are to:

- hold the server endpoint used during client bootstrap;
- hold the initial installation key and the later log-stream key;
- record whether the client runs in local mode;
- associate the installation with an organization and user when those identifiers are available;
- identify a local CA certificate used to establish trusted connections;
- preserve device tags supplied during installation; and
- optionally retain the remote-access mode until the backend acknowledges it.

The model has no network, filesystem, validation, or retry behavior in the supplied implementation. Those behaviors belong to the client services that create, read, update, or consume this model.

## Architecture Context

The model sits at the boundary between installation, client configuration, authentication, registration, and ongoing client operation. The surrounding client tree identifies an installation configuration service, an initial configuration service, authentication and registration services, a local TLS configuration provider, and a remote-access mode service. These services provide the operational lifecycle around the model; `InitialConfiguration` supplies the shared state passed between them.

```mermaid
flowchart LR
    Install["Installation inputs"] --> Model["InitialConfiguration"]
    Model --> Auth["Initial authentication"]
    Model --> Register["Agent registration"]
    Model --> TLS["Local TLS configuration"]
    Model --> Remote["Remote-access setup"]
    Model --> Runtime["Client runtime"]
    Auth --> Model
    Register --> Model
    Remote --> Model
```

The implementation itself is supplied by the OpenFrame OSS Library, while the OpenFrame client in this repository runs that library code. Consequently, changes to the struct's serialized shape must be coordinated with the library artifact and with every client service that reads or writes the configuration.

## Data Model

### Field Reference

| Field | Rust type | Serialization behavior | Meaning |
|---|---|---|---|
| `server_host` | `String` | Required field | Server host or endpoint used by the client. |
| `initial_key` | `String` | Required field | Installation-time key used to bootstrap the client. |
| `log_key` | `String` | Defaults to an empty string when absent | Log-stream key obtained from the install command or fetched later. The source comment states that the initial key is dropped once this key is held. |
| `local_mode` | `bool` | Required field | Indicates that the client is operating in local mode. |
| `org_id` | `String` | Defaults to an empty string when absent | Organization identifier associated with the installation. |
| `user_id` | `String` | Defaults to an empty string when absent | User identifier associated with the installation. |
| `local_ca_cert_path` | `String` | Defaults to an empty string when absent | Path to a local CA certificate used for trusted client connections. |
| `tags` | `Vec<DeviceTag>` | Defaults to an empty vector when absent | Device tags attached to the client. `DeviceTag` is defined in the same client model family. |
| `remote_access_mode` | `Option<String>` | Defaults to `None`; omitted when absent | Installation-time remote-access mode awaiting backend acknowledgement. |

### Rust Declaration

```rust
#[derive(Clone, Debug, Serialize, Deserialize, Default)]
pub struct InitialConfiguration {
    pub server_host: String,
    pub initial_key: String,
    #[serde(default)]
    pub log_key: String,
    pub local_mode: bool,
    #[serde(default)]
    pub org_id: String,
    #[serde(default)]
    pub user_id: String,
    #[serde(default)]
    pub local_ca_cert_path: String,
    #[serde(default)]
    pub tags: Vec<DeviceTag>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub remote_access_mode: Option<String>,
}
```

The type derives `Clone`, `Debug`, `Serialize`, `Deserialize`, and `Default`. These derives make the model suitable for copying within client workflows, diagnostic output, structured persistence, and construction with an empty baseline.

## Serialization and Compatibility

The model uses Serde serialization and deserialization. Its compatibility rules are significant for persisted configuration and upgrades:

- `log_key`, `org_id`, `user_id`, `local_ca_cert_path`, and `tags` are backward-compatible with serialized data that predates those fields because they use `serde(default)`.
- A missing defaulted string becomes an empty string.
- A missing `tags` field becomes an empty vector.
- A missing `remote_access_mode` becomes `None`.
- `remote_access_mode` is omitted during serialization when it is `None`, reducing the persisted representation for installations that do not use a pending remote-access mode.
- `server_host`, `initial_key`, and `local_mode` do not declare Serde defaults, so serialized data is expected to provide them.

```mermaid
flowchart TD
    Serialized["Serialized configuration"] --> Deserialize["Serde deserialization"]
    Deserialize --> Required["Required fields present"]
    Deserialize --> Defaults["Apply defaults to optional fields"]
    Required --> State["InitialConfiguration state"]
    Defaults --> State
    State --> Serialize["Serde serialization"]
    Serialize --> Omit["Omit remote_access_mode when None"]
```

The use of empty strings for absent identifiers and keys means callers must distinguish an absent value from a populated value explicitly. The struct does not enforce non-empty values, URL syntax, certificate-path validity, tag constraints, or allowed remote-access mode names.

## Configuration Lifecycle

The model supports an installation-to-runtime lifecycle. The exact persistence mechanism is outside the supplied file, but the field comments and surrounding client module names establish the intended state transitions.

```mermaid
stateDiagram-v2
    [*] --> InstallationInput
    InstallationInput --> Bootstrapped: server_host and initial_key available
    Bootstrapped --> Registered: organization and user data available
    Registered --> LogStreamingReady: log_key available
    Registered --> PendingRemoteAccess: remote_access_mode set
    PendingRemoteAccess --> LogStreamingReady: backend acknowledgement
    LogStreamingReady --> Runtime: initial_key no longer needed
    Runtime --> [*]
```

### Installation State

At installation time, `server_host`, `initial_key`, `local_mode`, and any supplied `tags` form the core bootstrap state. `org_id`, `user_id`, `log_key`, and `remote_access_mode` may not yet be known, so their defaults allow older or partially populated configuration records to be read.

### Authentication and Registration State

The initial key supports first-contact authentication. Registration can add organization and user identifiers. The model does not perform authentication or registration; it only carries the values required by the services responsible for those operations.

### Log Streaming State

`log_key` represents the credential used for log streaming after installation or after a later fetch. The source documentation explicitly records that the initial key is dropped once the log key is held. Consumers should therefore avoid assuming that `initial_key` remains available throughout the client's lifetime.

### Remote-Access State

`remote_access_mode` is optional because it represents a pending installation-time request. When present, it remains part of the configuration until the backend acknowledges the mode. When absent, serialization omits the field.

## Component Interactions

The following interaction model describes the responsibilities implied by the client module tree without assigning behavior to `InitialConfiguration` that is not present in its source file.

```mermaid
sequenceDiagram
    participant Installer
    participant ConfigService
    participant InitialConfig
    participant AuthService
    participant RegistrationService
    participant Runtime
    Installer->>ConfigService: Provide installation parameters
    ConfigService->>InitialConfig: Construct configuration state
    InitialConfig-->>AuthService: Supply server and initial key
    AuthService-->>ConfigService: Return authentication data
    ConfigService->>InitialConfig: Update available identifiers and tokens
    InitialConfig-->>RegistrationService: Supply registration context
    RegistrationService-->>ConfigService: Return registration result
    ConfigService->>InitialConfig: Store log key or pending mode
    InitialConfig-->>Runtime: Provide steady-state configuration
```

The named surrounding components are part of the OpenFrame client library's module tree:

- The installation initial configuration service supplies installation-oriented construction and saving behavior.
- The initial configuration service exposes accessors and mutators for server, keys, organization, user, tags, local mode, certificate path, and remote-access mode.
- The initial authentication processor and agent authentication service use bootstrap configuration to establish client credentials.
- The agent registration service and registration processor use the configuration during agent enrollment.
- The local TLS configuration provider can use the local CA certificate path when building trusted transport configuration.
- The remote-access mode service manages the operational handling of the optional remote-access mode.

These relationships describe integration points; the supplied `InitialConfiguration` implementation itself only declares the data structure.

## Construction and Default State

Because `Default` is derived, an empty instance can be created without supplying values. Conceptually, its state is equivalent to:

```text
server_host = ""
initial_key = ""
log_key = ""
local_mode = false
org_id = ""
user_id = ""
local_ca_cert_path = ""
tags = []
remote_access_mode = None
```

A default instance is useful as an intermediate value, but it is not automatically a valid installation configuration. In particular, the implementation does not reject an empty server host or initial key. Validation must occur in the installation, authentication, or configuration service layer.

## Security Considerations

The model contains credential-like values and deployment-specific identifiers:

- Treat `initial_key` and `log_key` as secrets. Do not include their values in debug output, logs, error messages, or telemetry.
- The derived `Debug` implementation makes accidental logging of the whole struct possible. Callers should use redacted diagnostics when reporting configuration state.
- `server_host`, `org_id`, `user_id`, and `tags` can disclose deployment or tenant context and should be handled according to the client's data-protection policy.
- `local_ca_cert_path` affects trust configuration. Consumers should validate that the path points to an intended certificate and apply appropriate filesystem permissions.
- Clearing or replacing `initial_key` after `log_key` becomes available is part of the lifecycle contract described by the source comment, but the struct does not implement secure erasure itself.

## Operational Guidance

When changing this model or its serialized representation:

1. Preserve defaults for fields that must remain readable across client upgrades.
2. Coordinate changes with the OpenFrame OSS Library artifact consumed by the client.
3. Review the installation initial configuration and initial configuration services together with authentication and registration flows.
4. Test configurations with missing optional fields, pending remote-access state, and a populated log key.
5. Verify that persisted configuration can be upgraded without exposing credentials in logs.
6. Confirm that empty strings are handled intentionally rather than treated as valid credentials or endpoints.

## Failure Modes and Diagnostics

The model does not return errors or expose validation methods. Failures therefore arise in its consumers, typically when:

- required serialized fields are missing;
- an empty `server_host` reaches a network client;
- an empty or stale key reaches authentication;
- a certificate path is unavailable or unreadable;
- a remote-access mode is not recognized by the service layer; or
- a configuration update is only partially persisted.

Diagnostics should identify the affected field or lifecycle phase without printing secret values. For example, report that a log key is absent rather than reporting the key itself.

## Extension Guidelines

New fields should follow the existing compatibility pattern when they are optional for older clients:

- use `#[serde(default)]` for fields with a safe fallback;
- use `Option<T>` when absence has semantic meaning;
- use `skip_serializing_if = "Option::is_none"` when absent values should not be written; and
- document whether the field is installation-only, pending acknowledgement, or steady-state configuration.

Changes to required fields are more disruptive because old serialized records cannot be deserialized without a migration or an explicit default. Changes to the meaning of `initial_key`, `log_key`, or `remote_access_mode` should also be reviewed for security and backend compatibility.

## Summary

Model Initial Configuration is the OpenFrame client’s compact bootstrap state model. The OpenFrame OSS Library supplies the `InitialConfiguration` type, while client services use it to move from installation inputs through authentication and registration to steady-state operation. Its most important design properties are Serde-based persistence, backward-compatible defaults for later-added fields, optional pending remote-access state, and a credential lifecycle in which the initial installation key is superseded once a log-stream key is available.
