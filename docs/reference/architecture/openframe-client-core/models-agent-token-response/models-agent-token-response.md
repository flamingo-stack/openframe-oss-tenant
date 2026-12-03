# Models Agent Token Response

The Models Agent Token Response module defines the Rust data-transfer model used to carry authentication tokens returned to an OpenFrame client. It is a deliberately small boundary type: it describes the token payload, provides JSON serialization and deserialization, and leaves authentication policy, persistence, refresh scheduling, and HTTP transport to the surrounding client services.

The implementation is provided by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. In this repository, that library is consumed by the client runtime at version `v0.0.5`.

## Module Scope

The Models Agent Token Response module contains one public type:

- `AgentTokenResponse` in `openframe-oss-lib/clients/openframe-client/src/models/agent_token_response.rs`

The type has no methods, constructors, validation routines, or token-refresh behavior. Its responsibilities are limited to:

1. Representing an access token returned by an authentication service.
2. Representing the refresh token used by a later authentication operation.
3. Preserving the token type supplied by the server.
4. Optionally carrying the token lifetime.
5. Converting between Rust values and camelCase JSON through Serde.

## Architecture Overview

The module sits at the model boundary of the OpenFrame client. Authentication clients and authentication services can use the model as the typed representation of a successful token response, while transport and lifecycle components remain outside this module.

```mermaid
flowchart LR
    AuthService["Authentication Service"] -->|"Token response JSON"| AuthClient["Authentication Client"]
    AuthClient -->|"Deserialize"| TokenModel["AgentTokenResponse"]
    TokenModel -->|"Access and refresh tokens"| AuthLifecycle["Authentication Lifecycle"]
    AuthLifecycle -->|"Persist or apply credentials"| ClientRuntime["OpenFrame Client Runtime"]
    TokenModel -->|"Serialize when required"| AuthClient
```

The diagram describes the model's role rather than a specific endpoint. The source file does not define an HTTP route, persistence location, retry policy, or refresh schedule.

## Source And Artifact

The model is assembled from the OpenFrame OSS Library rather than defined directly in this repository.

| Item | Value |
| --- | --- |
| Library artifact | `openframe_agent_lib` |
| Consumed version | `v0.0.5` |
| Source repository | OpenFrame OSS Library |
| Source file | `clients/openframe-client/src/models/agent_token_response.rs` |
| Source reference | [Agent token response source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_token_response.rs) |
| Language | Rust |
| Serialization library | Serde |

## Data Model

`AgentTokenResponse` is a public struct with four public fields.

| Field | Rust type | JSON name | Requiredness | Meaning |
| --- | --- | --- | --- | --- |
| `access_token` | `String` | `accessToken` | Required | Token used to authorize access-token requests. |
| `refresh_token` | `String` | `refreshToken` | Required | Token used to obtain or renew authentication credentials. |
| `token_type` | `String` | `tokenType` | Required | Scheme or token type supplied by the authentication service. |
| `expires_in` | `Option<i64>` | `expiresIn` | Optional | Token lifetime or expiry interval when supplied by the authentication service. |

The required fields are non-optional strings. A missing required field causes Serde deserialization to fail under its normal struct rules. `expiresIn` may be absent or represented as a JSON null value, in which case the Rust value is `None`.

## Rust Definition

The source declares the model as follows:

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct AgentTokenResponse {
    pub access_token: String,
    pub refresh_token: String,
    pub token_type: String,
    pub expires_in: Option<i64>,
}
```

### Derive Behavior

The type derives four traits:

- `Debug` supports diagnostic formatting. Callers should take care not to log values containing live tokens.
- `Clone` permits an in-memory copy when a client operation requires ownership transfer.
- `Serialize` converts the struct into Serde-supported formats.
- `Deserialize` converts a Serde-supported payload into a typed struct.

The `#[serde(rename_all = "camelCase")]` attribute applies the naming convention to all fields. Rust callers use snake_case field names, while the wire representation uses camelCase names.

## Wire Representation

A complete JSON representation has the following shape:

```json
{
  "accessToken": "access-token-value",
  "refreshToken": "refresh-token-value",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

Because `expires_in` is optional, a response may omit `expiresIn` or set it to null:

```json
{
  "accessToken": "access-token-value",
  "refreshToken": "refresh-token-value",
  "tokenType": "Bearer"
}
```

The model itself does not document or enforce a particular token scheme. For example, `tokenType` is carried as server-provided data; interpretation and HTTP authorization-header construction belong to the authentication client or service layer.

## Serialization And Deserialization Flow

```mermaid
sequenceDiagram
    participant Server as Authentication Service
    participant Client as Authentication Client
    participant Model as AgentTokenResponse
    participant Store as Credential Lifecycle
    Server-->>Client: JSON token response
    Client->>Model: Deserialize camelCase payload
    Model-->>Client: Typed token response
    Client->>Store: Pass credentials and optional lifetime
    Store-->>Client: Credential state updated
    Client-->>Server: Later authenticated request
```

The model is passive in this flow. It does not issue the request, select credentials, write files, or schedule a refresh.

## Field-Level Semantics

### Access Token

`access_token` is a required `String` mapped to `accessToken`. It represents the short-lived or request-facing credential returned by the authentication service. The model does not impose length, character, format, or expiry validation.

### Refresh Token

`refresh_token` is a required `String` mapped to `refreshToken`. It represents the credential needed by the surrounding authentication lifecycle to obtain renewed access credentials. The model does not determine whether the refresh token is single-use, rotating, long-lived, or persisted.

### Token Type

`token_type` is a required `String` mapped to `tokenType`. The value is preserved without normalization. Consumers decide how to combine it with `access_token` when constructing an authorization mechanism.

### Expiry Interval

`expires_in` is an `Option<i64>` mapped to `expiresIn`. The optional signed 64-bit integer allows the response to carry a numeric lifetime while also representing an absent lifetime. The model does not convert the value into a timestamp, reject negative values, or calculate refresh timing.

## Component Interaction

The module is adjacent to several client concerns, but each concern has a separate responsibility:

```mermaid
flowchart TD
    Registration["Agent Registration"] -->|"May establish client credentials"| AuthService["Agent Authentication Service"]
    AuthService -->|"Uses token response model"| TokenResponse["AgentTokenResponse"]
    TokenResponse -->|"Typed access and refresh data"| Configuration["Agent Configuration Service"]
    Configuration -->|"Supplies stored credentials"| RefreshManager["Token Refresh Run Manager"]
    RefreshManager -->|"Refresh operation"| AuthClient["Authentication Client"]
    AuthClient -->|"Produces next response"| TokenResponse
```

These relationships identify the model's natural integration points from the client architecture. The `AgentTokenResponse` source itself only defines the struct and serialization metadata; it does not call registration, configuration, or refresh components.

## Lifecycle And Ownership

A typical lifecycle for a value of this type is:

1. An authentication client receives a successful response payload.
2. Serde deserializes the camelCase fields into `AgentTokenResponse`.
3. The surrounding authentication service reads the access token, refresh token, token type, and optional lifetime.
4. A configuration or credential-management component may persist or replace the relevant credentials.
5. A refresh operation may later produce another `AgentTokenResponse`.
6. The value is dropped when no longer needed, unless a caller retains or clones it.

The model does not define whether all fields are persisted together. That decision belongs to the component that owns credential storage.

## Error And Edge-Case Behavior

The model has no custom error type or validation implementation. Behavior follows the default Serde behavior for the declared field types:

- Missing `accessToken`, `refreshToken`, or `tokenType` causes deserialization failure.
- A non-string value for any required string field causes deserialization failure.
- A non-integer value for `expiresIn` causes deserialization failure.
- An omitted or null `expiresIn` becomes `None`.
- Unknown fields are not explicitly denied by this struct's attributes; handling therefore follows the configured Serde deserializer.
- Serialization emits the camelCase field names configured by `rename_all`.

These are data-shape behaviors, not authentication decisions. HTTP status handling, malformed-response reporting, retry behavior, and credential invalidation must be implemented by the caller.

## Security Considerations

All four fields should be treated as sensitive authentication material or authentication metadata.

- Do not log an `AgentTokenResponse` with `Debug` formatting in normal operational logs because the derived `Debug` implementation includes field values.
- Avoid including token values in error messages, telemetry labels, metrics, or user-visible diagnostics.
- Keep token handling in memory for the shortest practical duration.
- Apply the storage and access controls defined by the credential-management component when tokens are persisted.
- Treat cloned values as additional copies of the credentials that require the same protection.
- Do not infer security properties from `expiresIn`; the model only transports the value.

## Testing Guidance

Tests for this module should focus on its data-contract behavior rather than network behavior:

1. Deserialize a complete camelCase payload and verify all four fields.
2. Deserialize a payload without `expiresIn` and verify `expires_in` is `None`.
3. Deserialize a payload with a null `expiresIn` and verify the same optional behavior.
4. Verify that missing required fields are rejected.
5. Serialize a Rust value and verify the emitted keys are `accessToken`, `refreshToken`, `tokenType`, and `expiresIn`.
6. Verify that the optional expiry is emitted according to the project's Serde configuration when it is `None`.
7. Ensure diagnostic or snapshot tests do not accidentally expose realistic credentials.

A minimal test fixture should use clearly synthetic values:

```json
{
  "accessToken": "test-access-token",
  "refreshToken": "test-refresh-token",
  "tokenType": "Bearer",
  "expiresIn": 900
}
```

## Design Boundaries

The Models Agent Token Response module intentionally does not provide:

- An HTTP client or authentication endpoint.
- A bearer-token header builder.
- Token validation or cryptographic verification.
- Expiry timestamp calculation.
- Refresh scheduling or retry handling.
- Credential encryption or persistence.
- Registration logic.
- Authorization policy.

Keeping these concerns outside the model makes the type reusable across initial authentication and refresh operations while allowing each service to own its operational policy.

## Summary

Models Agent Token Response is the typed wire model for client authentication token responses. `AgentTokenResponse` maps four server values from camelCase JSON into a cloneable, serializable Rust struct. Three values are required, the token lifetime is optional, and no business or security policy is embedded in the type. Authentication clients and credential lifecycle services provide the surrounding behavior; this module provides the stable data contract between them.
