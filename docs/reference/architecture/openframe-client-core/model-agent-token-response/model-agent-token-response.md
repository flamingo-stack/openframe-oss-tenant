# Model Agent Token Response

The Model Agent Token Response module defines the serialized authentication response exchanged when an OpenFrame client obtains or refreshes credentials. It is a small Rust data model in the OpenFrame client library, providing a stable representation for access and refresh tokens, the token scheme, and optional lifetime information.

The model is implemented by `AgentTokenResponse` in the upstream OpenFrame OSS Library client package and is consumed at runtime by this repository's OpenFrame client service.

## Purpose And Scope

The Model Agent Token Response module has one responsibility: represent token response data in a form that can be deserialized from an authentication endpoint and serialized when the client needs to pass the response through another boundary.

It does not perform authentication, persist credentials, refresh tokens, validate claims, or make network requests. Those behaviors belong to the surrounding authentication and configuration services in the client runtime. This module supplies the contract those services use to carry token values.

## Ownership And Source

| Item | Value |
| --- | --- |
| Runtime artifact | `openframe_agent_lib` |
| Upstream source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | `clients/openframe-client/src/models/agent_token_response.rs` |
| Defined type | `AgentTokenResponse` |
| Language | Rust |
| Serialization framework | Serde |
| Local role | Authentication response data model |

The source file is maintained by the OpenFrame OSS Library and is assembled into the client runtime consumed by this repository. The repository ecosystem records the related OpenFrame OSS Library Cargo dependency as `openframe_agent_lib` version `v0.0.5`.

## Architecture Overview

The model sits at the boundary between an authentication client and the services that retain or use the resulting credentials. Authentication code obtains a response, Serde maps wire-format fields to the Rust structure, and configuration or session code can then read the token values.

```mermaid
flowchart LR
    AuthEndpoint["Authentication Endpoint"] -->|"Token Response JSON"| AuthClient["Authentication Client"]
    AuthClient -->|"Serde Deserialize"| TokenModel["AgentTokenResponse"]
    TokenModel -->|"Credential Values"| AuthService["Agent Authentication Service"]
    TokenModel -->|"Token Persistence Input"| ConfigService["Agent Configuration Service"]
    TokenModel -->|"Access Token"| AuthenticatedRequests["Authenticated Client Requests"]
```

The model is intentionally passive. It does not know whether the response came from initial authentication or refresh authentication, and it does not select a storage mechanism. Those decisions remain with the callers.

## Data Model

`AgentTokenResponse` is a public structure with four public fields:

| Rust field | Wire name | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `access_token` | `accessToken` | `String` | Yes | Credential used to authorize authenticated requests. |
| `refresh_token` | `refreshToken` | `String` | Yes | Credential used to obtain a replacement access token. |
| `token_type` | `tokenType` | `String` | Yes | Token scheme supplied by the authentication service, such as a bearer scheme. |
| `expires_in` | `expiresIn` | `Option<i64>` | No | Optional lifetime value supplied by the authentication service. |

The structure derives `Debug` and `Clone`, allowing diagnostics and value duplication where appropriate. It also derives `Serialize` and `Deserialize`, enabling conversion to and from supported Serde formats.

### Wire-Format Mapping

The structure uses `#[serde(rename_all = "camelCase")]`. Rust identifiers therefore map automatically to camelCase field names without per-field rename attributes.

```json
{
  "accessToken": "access-token-value",
  "refreshToken": "refresh-token-value",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

A response may omit `expiresIn` or represent it as `null`, because `expires_in` is optional. The two token strings and the token type are not optional in the model; malformed or incomplete responses are expected to be rejected by deserialization or by validation performed by the calling authentication flow.

## Serialization Contract

The serialization contract is defined by the combination of the public fields and the Serde attributes:

1. Incoming camelCase fields are deserialized into snake_case Rust fields.
2. Outgoing serialization uses camelCase field names.
3. `expiresIn` is represented as an optional signed 64-bit integer.
4. No authentication semantics are inferred from the values.
5. The model does not redact values when formatted with `Debug`; callers should avoid logging instances containing live credentials.

The last point is operationally important. Although `Debug` is useful during development, access and refresh tokens are secrets. Production logging should record authentication outcomes and safe metadata rather than the structure's raw representation.

## Authentication Data Flow

The model participates in both initial authentication and token refresh flows. The surrounding client decides which request to make; this type represents the successful response in either case.

```mermaid
sequenceDiagram
    participant Client as Client Runtime
    participant Auth as Authentication Service
    participant Server as Authentication Endpoint
    participant Config as Configuration Store
    Client->>Auth: Request initial authentication or refresh
    Auth->>Server: Send authentication credentials
    Server-->>Auth: Return camelCase token response
    Auth->>Auth: Deserialize into AgentTokenResponse
    Auth->>Config: Persist or update credential values
    Auth-->>Client: Provide access token for authenticated work
```

The sequence does not imply that the model itself performs persistence. It marks the data handoff between the authentication operation and the services responsible for credential lifecycle management.

## Component Relationships

The closest conceptual relationships in the supplied module tree are:

- **Authentication client**: initiates an authentication request and receives token response data.
- **Agent authentication service**: coordinates initial authentication and reauthentication behavior around the response.
- **Agent configuration service**: exposes and updates access, refresh, and client credential values.
- **Token refresh run manager**: schedules or runs refresh activity, using the response model as the representation of refreshed credentials.
- **Agent registration response model**: represents a separate registration contract. It should not be conflated with `AgentTokenResponse`; registration establishes agent identity, while this model carries authentication tokens.

These are architectural relationships inferred from the client module organization and naming supplied for this documentation run. The Model Agent Token Response module remains independent of their implementations.

## Lifecycle And State Handling

`AgentTokenResponse` is a value object rather than a state machine. Its lifecycle is normally:

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Deserialized: Valid JSON shape
    Received --> Rejected: Missing or invalid required field
    Deserialized --> Stored: Configuration update succeeds
    Deserialized --> InMemory: Caller retains response temporarily
    Stored --> Used: Access token requested
    InMemory --> Used: Access token requested
    Used --> RefreshRequired: Lifetime expires or refresh is requested
    RefreshRequired --> Received: New response returned
    Rejected --> [*]
    Used --> [*]
```

The model does not calculate expiration or transition between these states. It only makes the optional `expiresIn` value available to the lifecycle code that owns those decisions.

## Error And Validation Boundaries

The model itself has no methods or custom validation logic. Error handling is therefore divided across boundaries:

- **Transport layer**: handles connectivity, HTTP status, and response body retrieval.
- **Serde layer**: handles JSON shape and type conversion.
- **Authentication service**: determines whether returned credentials are usable and coordinates retry or reauthentication behavior.
- **Configuration service**: handles secure storage, corruption recovery, and token replacement.
- **Request layer**: applies the access token to subsequent authenticated calls.

This separation keeps the data model predictable, but it also means callers must not treat successful deserialization as proof that a token is authorized or currently valid.

## Security Considerations

Token responses contain credentials and should be handled as sensitive data:

- Do not write complete `AgentTokenResponse` values to application logs.
- Do not expose access or refresh tokens in diagnostics, metrics labels, or error messages.
- Protect persisted token data with the client configuration service's secure storage conventions.
- Treat refresh tokens as long-lived credentials and restrict their access accordingly.
- Avoid copying the structure more often than necessary when handling secrets.
- Use `token_type` according to the authentication service contract instead of assuming a scheme in generic model code.

The model provides no masking, encryption, expiration enforcement, or revocation behavior. Those controls must be implemented by the authentication and configuration layers.

## Implementation Summary

The implementation is deliberately compact:

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct AgentTokenResponse {
    pub access_token: String,
    pub refresh_token: String,
    pub token_type: String,
    pub expires_in: Option<i64>,
}
```

The derives provide the common value-object operations needed by the client, while the Serde naming rule keeps the Rust API idiomatic and the wire contract compatible with camelCase authentication payloads.

## Maintenance Guidance

When changing this model, review all authentication and configuration paths that exchange token responses. In particular:

1. Preserve wire compatibility unless the authentication API is changed at the same time.
2. Update both deserialization and serialization expectations when adding or renaming fields.
3. Keep secret values out of test snapshots and diagnostic output.
4. Confirm that optionality matches the server contract before changing `expires_in`.
5. Check refresh and initial-authentication flows separately, because both may consume the same model.
6. Treat changes to field names as an API contract change, even when the Rust identifier remains similar.

## Source Reference

The authoritative implementation is available in the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_token_response.rs).
