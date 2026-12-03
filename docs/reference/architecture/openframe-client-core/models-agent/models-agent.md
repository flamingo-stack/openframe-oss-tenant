# Models Agent

## Overview

The Models Agent module defines the Rust data model used to represent an OpenFrame client agent's configuration. It is a small, serialization-ready value object containing the identifiers, credentials, and tokens required to associate a client installation with the OpenFrame platform.

The implementation is supplied by the `openframe_agent_lib` Cargo artifact from OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. The model is declared in [`agent_configuration.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_configuration.rs).

## Module Role

Models Agent is a contract layer rather than a service. It does not perform registration, authentication, persistence, token refresh, or network communication itself. Instead, it provides a strongly typed structure that other client components can pass between configuration and authentication workflows.

The module's responsibilities are:

- Represent the machine identifier associated with an installed agent.
- Represent the client identifier and client secret used for client authentication.
- Hold access and refresh tokens after authentication.
- Serialize and deserialize the configuration with Serde.
- Supply a default, empty configuration through Rust's `Default` trait.

The model derives `Debug`, `Clone`, `Serialize`, `Deserialize`, `PartialEq`, and `Default`. These traits support diagnostics, safe value passing, wire or file conversion, equality checks, and initialization without adding behavior to the model.

## Source And Artifact Context

| Item | Value |
| --- | --- |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | `clients/openframe-client/src/models/agent_configuration.rs` |
| Rust artifact | `openframe_agent_lib` |
| Consuming repository | OpenFrame OSS Tenant |
| Pinned upstream version | `v0.0.5` |
| Model type | `AgentConfiguration` |

The repository also publishes a Maven artifact named `com.openframe:openframe-client`, but the implementation documented here is the Rust client model supplied by `openframe_agent_lib`.

## Architecture Overview

Models Agent sits between client services that obtain or update agent state and the mechanisms that persist or transmit that state. The model itself remains passive: callers create or receive an `AgentConfiguration`, then use its public fields as needed.

```mermaid
flowchart LR
    ConfigService["Agent configuration workflow"] -->|"creates or updates"| AgentConfig["AgentConfiguration"]
    AuthService["Agent authentication workflow"] -->|"reads credentials and tokens"| AgentConfig
    RegistrationService["Agent registration workflow"] -->|"supplies identity data"| AgentConfig
    AgentConfig -->|"Serialize or deserialize"| Serde["Serde representation"]
    AgentConfig -->|"Clone, compare, or default"| Runtime["Client runtime"]
```

The surrounding workflows are represented here as consumers of the model's data contract. Their operational behavior belongs to the client services that use this type, not to Models Agent.

## Data Model

`AgentConfiguration` is a public struct with five public string fields:

| Field | Type | Meaning | Empty default |
| --- | --- | --- | --- |
| `machine_id` | `String` | Identifier for the machine or client installation. | `""` |
| `client_id` | `String` | Client identifier used by the agent's authentication flow. | `""` |
| `client_secret` | `String` | Client credential paired with `client_id`. | `""` |
| `access_token` | `String` | Access token held for authenticated requests. | `""` |
| `refresh_token` | `String` | Refresh token held for obtaining a new access token. | `""` |

The type does not encode validation rules, token expiration, optionality, encryption, or field-level redaction. Consumers must apply those policies at the configuration, authentication, or storage boundary.

### Rust Definition

The implementation is intentionally direct and contains no custom methods or computed fields:

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Default)]
pub struct AgentConfiguration {
    pub machine_id: String,
    pub client_id: String,
    pub client_secret: String,
    pub access_token: String,
    pub refresh_token: String,
}
```

## Serialization Contract

Because the type derives Serde's `Serialize` and `Deserialize` traits, its field names form the default serialization contract. Unless a caller applies a custom Serde format or wrapper, the logical representation uses the following keys:

```json
{
  "machine_id": "machine-identifier",
  "client_id": "client-identifier",
  "client_secret": "client-secret",
  "access_token": "access-token",
  "refresh_token": "refresh-token"
}
```

The source does not define a custom rename policy, flattening rule, omission rule, or validation hook. Consequently, format-specific behavior is determined by the Serde serializer and by the boundary that reads or writes the value.

## Lifecycle And Data Flow

A typical lifecycle treats the model as a hand-off object. The exact persistence and authentication implementations are outside this module, but the data flow can be described from the model's fields and derived traits:

```mermaid
flowchart TD
    Start["Client startup"] --> Load["Load or construct configuration"]
    Load --> Identity["Populate machine and client identity"]
    Identity --> Credentials["Provide client credentials"]
    Credentials --> Authenticate["Authentication workflow"]
    Authenticate --> Tokens["Store access and refresh tokens"]
    Tokens --> Serialize["Serialize for the owning boundary"]
    Serialize --> Ready["Configuration available to client runtime"]
    Authenticate -->|"Authentication fails"| Retry["Caller handles retry or remediation"]
```

Important lifecycle boundaries:

1. `Default` can create an empty value, but it does not make the configuration usable.
2. Registration or provisioning workflows can populate `machine_id`, `client_id`, and `client_secret`.
3. Authentication workflows can populate or replace `access_token` and `refresh_token`.
4. Serialization can move the complete value across a storage or messaging boundary.
5. The model does not itself decide when tokens expire or when credentials must be rotated.

## Component Interactions

The model's public fields make interaction straightforward, while its derived traits support common client operations:

```mermaid
sequenceDiagram
    participant Client as Client workflow
    participant Model as AgentConfiguration
    participant Auth as Authentication boundary
    participant Store as Configuration boundary
    Client->>Model: Construct or load value
    Client->>Auth: Provide client identity and secret
    Auth-->>Client: Return access and refresh tokens
    Client->>Model: Update token fields
    Client->>Store: Serialize configuration
    Store-->>Client: Deserialize configuration on next startup
```

This sequence describes data ownership rather than an API implemented by Models Agent. `AgentConfiguration` has no constructor or methods listed in the source; callers instantiate and modify the public fields directly.

## Trait Behavior

### `Serialize` And `Deserialize`

Serde integration allows the configuration to cross supported serialization boundaries. This is useful for persisted client state and structured messages, but the source does not prescribe a storage format or transport protocol.

### `Clone`

`Clone` permits a caller to create an independent value copy. Callers should treat copies containing secrets and tokens as sensitive data and avoid unnecessary duplication.

### `Debug`

`Debug` provides standard Rust formatting for diagnostics. Since the derived implementation includes all fields, callers should avoid logging an `AgentConfiguration` directly unless their logging policy safely handles secrets and tokens.

### `PartialEq`

`PartialEq` enables complete value comparison. Equality includes every field, so two configurations differ when any identity, credential, or token string differs.

### `Default`

`Default` creates a configuration whose five `String` fields are empty. It is an initialization convenience, not a readiness check or credential validator.

## Security Considerations

`client_secret`, `access_token`, and `refresh_token` are sensitive values. Models Agent stores them as ordinary `String` values because the type is a data contract; it does not provide secrecy guarantees.

Consumers should:

- Avoid printing the full structure with derived `Debug` formatting.
- Protect serialized representations at rest and in transit.
- Apply access control to any persistence location containing this model.
- Clear or replace obsolete tokens according to the authentication lifecycle.
- Treat an empty field as missing data rather than as an authenticated state.
- Avoid copying the value more often than necessary.

These requirements are integration responsibilities because the model does not implement redaction, encryption, secure memory handling, or validation.

## Error Handling And Validation

Models Agent defines no error type and no validation methods. Construction, deserialization, and field assignment can therefore produce an object that is structurally valid Rust but operationally incomplete, for example a value with empty credentials or tokens.

Validation belongs at the boundary that consumes the model:

- Configuration loading should reject malformed or incomplete persisted data when required.
- Registration should verify the identity and credential fields it receives.
- Authentication should validate credentials and token responses.
- Runtime request handling should ensure an access token is available before authenticated calls.

## Operational Guidance

When using `AgentConfiguration` in client code:

1. Use `Default` only as an initial container.
2. Populate identity and credential fields through the appropriate registration or configuration workflow.
3. Update token fields only after the authentication boundary returns them.
4. Persist or transmit the value using an explicitly protected boundary.
5. Do not infer validity from successful deserialization alone.
6. Keep diagnostic output field-aware and redact all secrets and tokens.

## Testing Considerations

Tests around this module should focus on its data-contract behavior:

- Confirm that all five fields serialize under their expected names.
- Confirm that a serialized value deserializes back to an equal value.
- Confirm that `Default` produces empty strings for every field.
- Confirm that equality changes when any individual field changes.
- Confirm that logging or diagnostics do not expose the value in production paths.

Behavioral tests for registration, authentication, token refresh, or persistence should remain in the owning service modules, because those behaviors are not implemented by `AgentConfiguration`.

## Boundaries And Non-Responsibilities

Models Agent does not provide:

- A constructor beyond the derived `Default` implementation.
- Network clients or HTTP requests.
- Registration or deregistration logic.
- OAuth or token refresh behavior.
- File, database, or secret-store persistence.
- Credential validation or token-expiration checks.
- Secret redaction or encryption.
- Platform-specific behavior.

Keeping these concerns outside the model makes the type reusable across the OpenFrame client workflows while keeping policy and side effects at explicit integration boundaries.

## Summary

Models Agent is the OpenFrame client's canonical Rust value object for machine identity, client credentials, and authentication tokens. Its implementation is deliberately minimal: five public strings plus standard Rust and Serde traits. The surrounding client services own lifecycle, validation, persistence, security, and authentication policy; Models Agent supplies the shared typed representation that lets those services exchange configuration consistently.
