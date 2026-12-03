# Models Agent

## Overview

The Models Agent module defines the persisted configuration record for an OpenFrame client agent. It is a small Rust data model in the `openframe_agent_lib` artifact consumed by this repository's `openframe-client` runtime.

The model groups the identifiers and credentials required for an installed client to identify itself, authenticate, and continue an authenticated session. It contains no network, persistence, validation, or refresh-token behavior of its own; those responsibilities belong to the client services that read or update the record.

The implementation is provided by the OpenFrame OSS Library at [agent_configuration.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_configuration.rs).

## Role in the Client Runtime

Models Agent is part of the client model layer. It acts as a serializable boundary object between configuration storage and higher-level client services, including the agent configuration, authentication, and registration flows represented elsewhere in the OpenFrame client module tree.

```mermaid
flowchart LR
    Storage["Configuration Storage"] -->|"deserialize"| Model["AgentConfiguration"]
    Model -->|"credentials and identity"| ConfigService["Agent Configuration Service"]
    Model -->|"authentication inputs"| AuthService["Agent Authentication Service"]
    Model -->|"registration state"| RegistrationService["Agent Registration Service"]
    ConfigService -->|"serialize"| Storage
```

The model is deliberately passive. It provides a stable shape for data exchange while orchestration services decide when to load it, replace it, persist it, or use individual fields.

## Data Model

`AgentConfiguration` is a public Rust struct with the following characteristics:

- Derives `Debug`, `Clone`, `Serialize`, `Deserialize`, `PartialEq`, and `Default`.
- Uses owned `String` values for every field.
- Supports serialization and deserialization through Serde.
- Supports equality comparisons, copying by clone, and construction of an empty default value.
- Does not define custom constructors, validation methods, redaction behavior, or field-level encryption.

| Field | Type | Meaning |
| --- | --- | --- |
| `machine_id` | `String` | Identity of the machine hosting the client agent. |
| `client_id` | `String` | Client or registration identifier used by authentication workflows. |
| `client_secret` | `String` | Client credential used when a secret-based authentication flow is required. |
| `access_token` | `String` | Token used for authenticated API access. |
| `refresh_token` | `String` | Token used to obtain or renew an access token. |

The source does not impose format constraints or indicate whether any field is optional. An empty string is representable for every field, including in the derived default value.

## Serialization Boundary

Serde derives make the model suitable for configuration files, local state stores, or other serialized client configuration channels. The exact wire representation depends on the serializer and its surrounding configuration; the struct itself declares only the field names and values.

```mermaid
sequenceDiagram
    participant Service as "Client Service"
    participant Model as "AgentConfiguration"
    participant Codec as "Serde Codec"
    participant Store as "Configuration Store"
    Service->>Store: Read persisted configuration
    Store-->>Codec: Serialized fields
    Codec-->>Model: Deserialize AgentConfiguration
    Model-->>Service: Machine identity and credentials
    Service->>Model: Update in-memory values
    Service->>Codec: Serialize AgentConfiguration
    Codec->>Store: Persist serialized fields
```

Because serialization is derived rather than customized, callers should treat the field names as part of the configuration contract. Changes to names or types can affect existing persisted data and compatibility with other client components.

## Authentication Data Flow

The model carries both long-lived identity material and session material. A typical client flow can be represented as follows, without implying that the model itself performs any of these operations:

```mermaid
flowchart TD
    Start["Load Agent Configuration"] --> Identity["Read machine ID and client ID"]
    Identity --> Credentials["Read client secret"]
    Credentials --> Authenticate["Authenticate with client service"]
    Authenticate --> Tokens["Receive or refresh access and refresh tokens"]
    Tokens --> Update["Update AgentConfiguration"]
    Update --> Persist["Persist updated configuration"]
    Persist --> Ready["Use access token for client requests"]
```

The distinction between data and behavior is important:

- `AgentConfiguration` stores values.
- Authentication services decide how `client_secret`, `access_token`, and `refresh_token` are used.
- Configuration services decide where values are stored and how updates are committed.
- Registration services decide how machine and client identity are established.

## Component Interface

The module exposes one core component:

### `AgentConfiguration`

```rust
pub struct AgentConfiguration {
    pub machine_id: String,
    pub client_id: String,
    pub client_secret: String,
    pub access_token: String,
    pub refresh_token: String,
}
```

The fields are public, so callers can construct and modify the record directly. The derived `Default` implementation produces an instance whose fields are empty strings. The derived `Clone` implementation creates an independent value, while `PartialEq` supports comparisons in tests and state-management code.

## Relationship to Neighboring Client Areas

Models Agent should be understood as a shared data contract rather than a service boundary:

- Agent configuration services can use it as the in-memory representation of persisted registration and token state.
- Agent authentication services can consume its client credentials and token fields during initial authentication and reauthentication.
- Agent registration services can populate machine and client identity as part of registration.
- HTTP client construction and request execution can use an access token supplied by the surrounding service layer.
- Local configuration and file-system utilities determine persistence, permissions, and recovery behavior; none of those behaviors are implemented in this model.

These surrounding responsibilities are intentionally not duplicated here. The source file contains only the model declaration and its derive attributes.

## State Lifecycle

The model can move through several logical states in the client lifecycle. These states are conceptual uses of the data structure, not an enum implemented by this module.

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Registered: "identity populated"
    Registered --> Authenticated: "access and refresh tokens populated"
    Authenticated --> Authenticated: "access token refreshed"
    Authenticated --> Registered: "session tokens cleared"
    Registered --> Empty: "configuration reset"
    Authenticated --> Empty: "configuration replaced"
```

A reset or replacement operation should be coordinated by the owning configuration service. Since the model has no custom methods, it cannot enforce transition rules or prevent partially populated records.

## Security Considerations

`AgentConfiguration` contains sensitive authentication material, especially `client_secret`, `access_token`, and `refresh_token`.

Consumers should:

- Protect serialized configuration with appropriate file and directory permissions.
- Avoid logging the full structure through its derived `Debug` implementation.
- Avoid exposing credentials in diagnostics, error messages, or telemetry.
- Treat clones and serialized copies as additional sensitive data instances.
- Apply token rotation, expiry handling, and revocation policies in the authentication and configuration services.
- Validate configuration completeness before attempting authentication, because the model accepts empty strings by default.

The source does not provide redacted debug output, encryption, secret zeroization, or validation. Those controls must therefore be supplied by the surrounding runtime.

## Compatibility and Maintenance

When changing this model, review all serialized configuration readers and writers together. In particular:

1. Preserve field names unless a migration strategy exists.
2. Consider compatibility with older records when adding fields.
3. Update authentication and registration code when changing credential semantics.
4. Keep secret handling out of diagnostic output and test fixtures where possible.
5. Add migration or recovery behavior outside the model if persisted data can be incomplete or corrupt.

The model is sourced from the OpenFrame OSS Library version used by this client. The repository ecosystem records that the `openframe_agent_lib` Cargo dependency is consumed from the OpenFrame OSS Library, so implementation changes should be coordinated with that artifact's version and release process.

## Summary

Models Agent provides the client runtime's serializable configuration shape:

- It identifies the host machine and registered client.
- It stores client and session authentication values.
- It supports Serde-based persistence and transport.
- It remains intentionally behavior-free.
- It relies on surrounding configuration, registration, authentication, and security services for lifecycle management and protection.
