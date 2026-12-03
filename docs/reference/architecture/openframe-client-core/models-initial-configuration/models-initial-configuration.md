# Models Initial Configuration

## Overview

The Models Initial Configuration module defines the Rust data model used to represent the OpenFrame client’s installation-time and early-runtime configuration. Its core type, `InitialConfiguration`, is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed by this repository’s OpenFrame client.

The model groups the minimum connection and enrollment information with optional tenant metadata, local-mode settings, logging credentials, certificate configuration, device tags, and a pending remote-access preference. It is a serializable boundary object rather than a service: it carries configuration data between installation, persistence, authentication, registration, and client startup workflows.

The source definition is [`initial_configuration.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/initial_configuration.rs) in OpenFrame OSS Library.

## Module Context

OpenFrame OSS Tenant consumes the `openframe_agent_lib` Cargo artifact at version `v0.0.5`. The model itself is defined in the OpenFrame client portion of OpenFrame OSS Library, while the tenant repository supplies the runtime and deployment context in which the client operates.

The module tree places Models Initial Configuration beside the client’s other model types and near the following related areas:

- The installation initial-configuration service creates or updates configuration values.
- The initial authentication processor and agent-authentication service use installation-time credentials during first contact.
- The agent registration service uses persisted registration information to enroll the client.
- The local TLS configuration provider can use the configured local CA certificate path.
- The remote-access mode service handles the remote-access preference represented by the optional field.
- The device-tag model supplies the element type for the `tags` collection.

These relationships describe the surrounding component layout. The provided source code establishes the structure and serialization behavior of `InitialConfiguration`; it does not define the persistence filename, transport endpoint, or validation policy.

## Responsibilities

Models Initial Configuration is responsible for:

1. Representing the server host and initial enrollment key.
2. Carrying a separate log-stream key after one is available.
3. Identifying local-mode operation.
4. Preserving organization and user identifiers when supplied.
5. Carrying a local CA certificate path for local trust configuration.
6. Representing device tags as structured key-and-values entries.
7. Tracking an optional remote-access mode that may still require backend acknowledgement.
8. Supporting Serde serialization and deserialization for configuration storage or exchange.
9. Providing a default constructible value through Rust’s `Default` implementation.

It does not itself authenticate, register a device, write a file, connect to NATS, or enforce field-level validation.

## Architecture Overview

The model sits at the boundary between configuration producers and client subsystems. Producers such as installation or registration workflows populate it, while authentication, local TLS, remote-access, and startup workflows read selected fields.

```mermaid
flowchart LR
    Install["Installation Configuration"] --> Model["InitialConfiguration"]
    Registration["Registration Workflow"] --> Model
    Model --> Auth["Initial Authentication"]
    Model --> TLS["Local TLS Configuration"]
    Model --> Access["Remote Access Mode"]
    Model --> Runtime["Client Runtime Configuration"]
    Tags["DeviceTag Values"] --> Model
```

The arrows represent data dependencies, not direct method calls. `InitialConfiguration` contains no methods in the provided definition.

## Data Model

`InitialConfiguration` is a public Rust struct with `Clone`, `Debug`, `Serialize`, `Deserialize`, and `Default` derives.

| Field | Type | Serialization behavior | Meaning |
| --- | --- | --- | --- |
| `server_host` | `String` | Required during deserialization | Server host associated with the client configuration. |
| `initial_key` | `String` | Required during deserialization | Installation-time or initial enrollment key. |
| `log_key` | `String` | Defaults to an empty string when absent | Log-stream key obtained from the install command or fetched later. The source comment states that the initial key is dropped once the log key is held. |
| `local_mode` | `bool` | Required during deserialization | Whether the client is configured for local-mode operation. |
| `org_id` | `String` | Defaults to an empty string when absent | Organization identifier, when available. |
| `user_id` | `String` | Defaults to an empty string when absent | User identifier, when available. |
| `local_ca_cert_path` | `String` | Defaults to an empty string when absent | Path to a local CA certificate used by local trust configuration. |
| `tags` | `Vec<DeviceTag>` | Defaults to an empty vector when absent | Structured device metadata. Each `DeviceTag` has a key and a list of values. |
| `remote_access_mode` | `Option<String>` | Defaults to `None` when absent and is omitted when `None` during serialization | Install-time remote-access mode that is still waiting for backend acknowledgement. |

The model uses `String` for identifiers and modes instead of embedding the `RemoteAccessMode` enum directly. The related enum defines the known semantic modes `ApprovalRequired`, `NotifyOnly`, `SilentAccess`, and `DenyAccess`, but the model’s wire field remains an optional string.

## Serialization Semantics

The derive annotations make the struct usable with Serde-compatible formats such as JSON. The source explicitly applies `serde(default)` to fields that may be absent in older or partial configuration documents:

- `log_key` becomes an empty string.
- `org_id` becomes an empty string.
- `user_id` becomes an empty string.
- `local_ca_cert_path` becomes an empty string.
- `tags` becomes an empty vector.
- `remote_access_mode` becomes `None`.

`remote_access_mode` also uses `skip_serializing_if = "Option::is_none"`, so an unset mode is not emitted by serialization. This allows configurations created before remote-access mode support, or configurations that have not yet received a mode, to remain compact and compatible.

The other fields do not have `serde(default)` in the source. A deserializer therefore expects `server_host`, `initial_key`, and `local_mode` to be present unless the surrounding format or caller supplies them by another mechanism.

## Default State

The derived `Default` implementation initializes the struct according to Rust defaults:

- Strings are empty.
- `local_mode` is `false`.
- `tags` is empty.
- `remote_access_mode` is `None`.

A default value is therefore an empty configuration container, not a validated or ready-to-connect client configuration. Callers must populate the required operational values before attempting installation, authentication, or registration.

## Configuration Lifecycle

The model supports a staged lifecycle in which installation data can be enriched without changing the shape of the configuration object.

```mermaid
flowchart TD
    Start["Default or Deserialized Configuration"] --> Install["Apply Installation Values"]
    Install --> Credentials["Hold Server Host and Initial Key"]
    Credentials --> Register["Authenticate and Register Client"]
    Register --> Enrich["Add Organization, User, Tags, and Log Key"]
    Enrich --> Mode["Track Optional Remote Access Mode"]
    Mode --> Runtime["Use Configuration During Client Runtime"]
    Runtime --> Replace["Persist Updated Configuration"]
    Replace --> Runtime
```

The source comment on `log_key` describes an important credential transition: the log-stream key may be supplied at installation or fetched later, and the initial key is dropped once the log key is held. The model exposes both fields, but the code that performs that transition belongs to the surrounding configuration and authentication services.

## Field Usage Boundaries

### Server Host

`server_host` identifies the server associated with the client configuration. It is a required string in the model’s deserialization contract. The model does not normalize schemes, ports, paths, or trailing separators.

### Initial Key and Log Key

`initial_key` represents the initial enrollment credential. `log_key` is a separate credential for log streaming and is optional at the model level through its empty-string default. The two fields should not be treated as interchangeable: the source comment explicitly distinguishes the log-stream key from the initial key.

### Local Mode

`local_mode` is a boolean switch that allows surrounding runtime components to distinguish local operation from the normal remote configuration. The model only stores the flag; it does not determine which services start or which network paths are used.

### Organization and User Identifiers

`org_id` and `user_id` are optional in practice because absent serialized values become empty strings. They provide identity context for later registration or runtime operations without making older configuration documents invalid.

### Local CA Certificate Path

`local_ca_cert_path` stores a path value for local certificate configuration. An absent value becomes an empty string. Filesystem existence, permissions, certificate parsing, and TLS construction are responsibilities of the local TLS configuration provider and platform layers, not this data model.

### Device Tags

`tags` is a collection of `DeviceTag` values. Each tag contains a `key` and a `values` vector, allowing one metadata key to carry multiple values. Missing tags deserialize as an empty collection, which is suitable for clients that have no installation-time tags.

### Remote Access Mode

`remote_access_mode` is optional and represented as a string. The source documentation describes it as an install-time preference pending backend acknowledgement. The separate remote-access mode model defines the recognized conceptual modes, while this configuration object preserves the serialized value and its pending state.

## Component Interaction

The main interaction pattern is read-modify-write configuration management. The module tree identifies an initial configuration service with operations for reading individual values, saving configuration, clearing the initial key, clearing remote-access mode, and saving the log key.

```mermaid
sequenceDiagram
    participant Installer
    participant ConfigService
    participant Model
    participant Auth
    participant Runtime
    Installer->>ConfigService: Provide installation values
    ConfigService->>Model: Construct or update configuration
    ConfigService->>ConfigService: Save configuration
    Auth->>ConfigService: Read initial credentials
    ConfigService-->>Auth: Return selected configuration values
    Auth->>ConfigService: Save log key or registration data
    ConfigService->>Model: Update configuration fields
    ConfigService->>ConfigService: Persist updated configuration
    Runtime->>ConfigService: Read runtime settings
    ConfigService-->>Runtime: Return host, mode, tags, and credentials
```

This sequence is intentionally limited to the interfaces named in the module tree. The provided struct source does not specify storage format, locking, error types, or the exact ordering of service calls.

## Compatibility Considerations

The defaulted fields make the model tolerant of configuration documents that predate organization, user, local certificate, tags, log-key, or remote-access data. In particular, the optional remote-access field can be added without emitting a null value for configurations that do not use it.

Consumers should preserve the distinction between an absent optional mode and an empty string. Deserialization maps absence to `None`, whereas a serialized empty string, if accepted by the caller, remains a present `Some` value. Any semantic validation of mode names must therefore occur outside this struct.

Similarly, an empty string in `log_key`, `org_id`, `user_id`, or `local_ca_cert_path` indicates the model’s default representation for missing data; it is not proof that a corresponding credential, identity, or file exists.

## Operational Guidance

When integrating with Models Initial Configuration:

1. Populate `server_host`, `initial_key`, and `local_mode` deliberately rather than relying on defaults.
2. Treat `initial_key` and `log_key` as separate lifecycle values.
3. Avoid logging credential-bearing fields, especially `initial_key` and `log_key`.
4. Treat empty optional strings as absent until the relevant service confirms them.
5. Preserve `remote_access_mode = None` when no backend acknowledgement or installation preference exists.
6. Validate tag keys and values at the boundary that accepts installation input.
7. Resolve and validate `local_ca_cert_path` before constructing a TLS client.
8. Use atomic or otherwise safe persistence in the surrounding configuration service; the struct itself does not provide persistence guarantees.

## Testing Focus

Tests for consumers of this model should cover:

- Round-trip serialization and deserialization with all fields populated.
- Deserialization with each `serde(default)` field omitted.
- Serialization with `remote_access_mode` unset and set.
- Default construction and confirmation that it is not treated as a valid enrolled configuration.
- Preservation of multiple values in a single `DeviceTag`.
- Separation of initial-key and log-key lifecycle handling.
- Compatibility with configuration documents created before remote-access mode was introduced.
- Rejection or handling of missing required fields according to the selected Serde format.

## Source And Ownership

Models Initial Configuration is implemented in the upstream OpenFrame OSS Library rather than in this tenant repository. The tenant consumes the model through the OpenFrame client artifact. Changes to field names, defaults, or Serde attributes are compatibility-sensitive because they can affect persisted configuration, installation workflows, authentication, registration, and runtime services across platform implementations.
