# Model Agent Configuration

## Overview

The Model Agent Configuration module defines the persisted credential and identity model used by the OpenFrame client agent. It is implemented by the `AgentConfiguration` Rust struct in the OpenFrame OSS Library and consumed at runtime by this repository's `openframe-client` application through the `openframe_agent_lib` artifact.

The model groups the values required to identify an installed agent and authenticate it with OpenFrame services:

- A machine identity.
- Client credentials used for authentication or registration workflows.
- Short-lived and renewable access credentials.

The type is deliberately a data model rather than a service. It does not perform registration, token refresh, file I/O, validation, encryption, or network requests itself. Those responsibilities belong to the client services that read, create, update, and persist the model.

## Source And Ownership

The implementation is supplied by the OpenFrame OSS Library at version `v0.0.5` of the `openframe_agent_lib` Cargo artifact. The tenant repository runs the model as part of its OpenFrame client runtime.

Source implementation: [`agent_configuration.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_configuration.rs)

The module's defining component is:

- `openframe-oss-lib.clients.openframe-client.src.models.agent_configuration::AgentConfiguration`

## Responsibilities And Boundaries

### Responsibilities

`AgentConfiguration` provides a stable, serializable container for the following agent state:

- Machine identity associated with the installation.
- OAuth-style client identifier and client secret.
- Current access token.
- Refresh token used to obtain a new access token.

The struct derives `Clone`, allowing services to pass configuration snapshots between operations, and `PartialEq`, which supports comparisons in tests or state-change detection. It also derives `Debug`, `Serialize`, `Deserialize`, and `Default`.

### Boundaries

The model does not define the following behavior:

- How credentials are obtained from an authorization or registration endpoint.
- Where credentials are stored on disk.
- How corrupt persisted data is quarantined or repaired.
- When an access token is refreshed.
- Whether a token is expired or valid.
- How secrets are redacted from logs.
- How authorization headers are constructed.

These concerns are coordinated by the client configuration, authentication, registration, and token-refresh services in the surrounding OpenFrame client core.

## Data Model

The complete model consists of five public string fields:

| Field | Type | Meaning | Runtime Role |
| --- | --- | --- | --- |
| `machine_id` | `String` | Persistent identity of the machine or agent installation | Associates credentials and client activity with a device |
| `client_id` | `String` | Identifier for the registered client | Identifies the client during authentication and service calls |
| `client_secret` | `String` | Secret paired with the client identifier | Proves client identity during credential-based authentication |
| `access_token` | `String` | Current bearer-style access credential | Authorizes requests made on behalf of the agent |
| `refresh_token` | `String` | Credential used to obtain a replacement access token | Supports reauthentication without repeating initial registration |

All fields are required at the Rust type level and represented as strings. Because the struct derives `Default`, a default instance contains empty strings for every field. An empty default instance should be treated as unconfigured state, not as a valid authenticated configuration.

## Serialization Contract

`AgentConfiguration` derives Serde's `Serialize` and `Deserialize` traits. This gives the surrounding client services a format-independent conversion boundary for persisted configuration and service payloads. The source model does not add field renaming, custom serializers, optional fields, or validation attributes; the serialized field names therefore correspond to the Rust field names unless a caller applies an external Serde configuration.

A representative JSON shape is:

```json
{
  "machine_id": "machine-identifier",
  "client_id": "client-identifier",
  "client_secret": "client-secret",
  "access_token": "access-token",
  "refresh_token": "refresh-token"
}
```

The values above are illustrative placeholders, not credentials. Production code must obtain and handle real values through the client authentication and configuration services.

## Architecture Context

The model sits at the boundary between the OpenFrame client runtime and the services responsible for agent identity and authentication. The runtime's registration path can create or save configuration, while the authentication path can read client credentials and tokens. Token refresh updates the token portion without changing the model's shape.

```mermaid
flowchart LR
    Registration["Agent Registration Service"] -->|"creates registration data"| Configuration["Agent Configuration"]
    Configuration -->|"serialized state"| Persistence["Client Configuration Storage"]
    Persistence -->|"loads state"| Authentication["Agent Auth Service"]
    Authentication -->|"uses client credentials"| AuthServer["Authorization Server"]
    AuthServer -->|"returns tokens"| TokenRefresh["Token Refresh Run Manager"]
    TokenRefresh -->|"updates access and refresh tokens"| Configuration
    Configuration -->|"credentials for requests"| ClientServices["OpenFrame Client Services"]
```

The model is supplied by the library artifact, while the application and service composition that uses it are part of the OpenFrame client runtime. The authorization server is an external runtime dependency represented here as a logical boundary; this module does not expose an endpoint for it.

## Configuration Lifecycle

A typical lifecycle is a sequence of state transitions coordinated by neighboring services:

1. The agent is provisioned or registered and receives machine and client identity data.
2. Registration or initial authentication produces the client credentials and tokens.
3. The surrounding configuration service serializes and stores the resulting model.
4. Client startup loads the configuration for authenticated operations.
5. A token refresh operation replaces the access token and, when issued, the refresh token.
6. Updated state is persisted for the next process start.

```mermaid
stateDiagram-v2
    [*] --> Unconfigured
    Unconfigured --> Registered: identity and client credentials received
    Registered --> Authenticated: access and refresh tokens received
    Authenticated --> Authenticated: token refresh updates token fields
    Authenticated --> Unconfigured: configuration replaced or removed
    Registered --> Unconfigured: registration data rejected or reset
```

The state names in this diagram describe the presence of meaningful values, not enum variants in `AgentConfiguration`. The struct itself has no state machine or transition methods.

## Authentication Data Flow

The access and refresh tokens have different operational lifetimes. The access token is used for normal authenticated calls. When it can no longer be used, the surrounding authentication service uses the refresh token and writes the resulting token values back into the model.

```mermaid
sequenceDiagram
    participant Startup as Client Startup
    participant Store as Configuration Storage
    participant Model as Agent Configuration
    participant Auth as Agent Auth Service
    participant Server as Authorization Server
    participant API as OpenFrame Service
    Startup->>Store: Load serialized configuration
    Store-->>Model: Deserialize five string fields
    Model->>Auth: Provide client credentials and tokens
    Auth->>API: Send authenticated request
    API-->>Auth: Return response or authentication failure
    Auth->>Server: Refresh using refresh token
    Server-->>Auth: Return replacement token values
    Auth->>Model: Update access and refresh tokens
    Model->>Store: Serialize updated configuration
```

The sequence shows the model as a data handoff point. It does not imply that `AgentConfiguration` performs any of the calls or persistence operations.

## Component Interaction

The module's closest conceptual collaborators in the supplied client module tree are:

- **Agent Configuration Service**: Reads machine and credential values, saves registration data, replaces corrupt configuration, and updates tokens.
- **Agent Authentication Service**: Performs initial authentication and reauthentication using configuration data.
- **Agent Registration Service**: Reads persisted credentials and registers the agent.
- **Initial Configuration Service**: Manages installation-time settings such as server identity and organization context. Those values are separate from the five fields in `AgentConfiguration`.
- **Token Refresh Run Manager**: Coordinates recurring token refresh work and relies on the configuration service to apply updates.
- **Auth Client**: Communicates with authentication endpoints using the credentials prepared by higher-level services.
- **Registration Client**: Communicates with registration endpoints and supplies the identity data needed to establish the agent configuration.

These are module-tree relationships rather than additional APIs defined by `AgentConfiguration`. The model's only listed core component is the struct itself.

## Security Considerations

Every field except `machine_id` can contain sensitive authentication material, and the `client_secret`, `access_token`, and `refresh_token` must be treated as secrets. Consumers should:

- Restrict access to persisted configuration files and parent directories.
- Avoid printing the structure with `Debug` in normal logs, because the derived implementation may expose all field values.
- Redact secret fields in diagnostics, error messages, and telemetry.
- Use atomic and failure-safe persistence through the surrounding configuration utilities.
- Replace stale tokens rather than retaining unnecessary historical values.
- Treat deserialized values as untrusted until the consuming authentication flow accepts them.
- Avoid sending the refresh token to services that only require the access token.

The model itself provides no encryption, redaction, access control, or secret lifecycle management. Those protections must be implemented by its callers and by the storage layer.

## Error And Recovery Implications

Because all fields are plain strings and the struct has a permissive default value, successful deserialization alone does not establish that the configuration is usable. Callers should distinguish at least these conditions:

- Missing or empty machine identity.
- Missing client credentials.
- Missing access token during an authenticated operation.
- Missing refresh token when reauthentication is required.
- Structurally valid but rejected credentials.
- Corrupt or unreadable serialized storage.

The surrounding agent configuration service exposes operations for replacing corrupt data and updating tokens. Recovery behavior belongs there rather than in this model. In particular, creating `AgentConfiguration::default()` is a construction operation, not proof that the agent is registered.

## Testing Guidance

Tests for consumers of this module should cover both serialization behavior and lifecycle assumptions:

1. Serialize a fully populated configuration and verify the five expected field names.
2. Deserialize the same representation and verify equality with the original value.
3. Verify that the default value contains empty strings and is recognized as unconfigured by the caller.
4. Confirm that token refresh changes token fields without unintentionally changing `machine_id` or client identity.
5. Confirm that diagnostic paths do not expose secrets even though the type derives `Debug`.
6. Exercise corrupt-storage recovery in the configuration service rather than expecting the model to repair input.

The `PartialEq` and `Default` derives support these tests, but the model does not provide validation methods or custom test fixtures.

## Operational Summary

Model Agent Configuration is the canonical in-memory and serialized shape for the OpenFrame client's machine identity, client credentials, and authentication tokens. It is intentionally small and behavior-free. Its value comes from giving registration, authentication, persistence, and token-refresh services a shared contract while leaving network, storage, validation, and security policy to those services.
