# Models Agent Token

## Overview

The Models Agent Token module defines the wire model used when the OpenFrame client receives authentication tokens for an agent. It is implemented by the `AgentTokenResponse` Rust struct in the shared `openframe_agent_lib` artifact, which this repository consumes at version `v0.0.5`.

The model is intentionally small: it carries an access token, a refresh token, the token type, and an optional lifetime. Serialization uses camel-case field names so the Rust representation maps directly to the authentication service contract.

Source implementation: [`agent_token_response.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_token_response.rs).

## Purpose And Scope

Models Agent Token is a data-transfer boundary rather than a service or a token-management component. Its responsibilities are to:

- Represent a successful agent-token response in strongly typed Rust.
- Deserialize authentication responses received by the client.
- Serialize the same response shape when required by client-side integrations, diagnostics, or tests.
- Preserve token lifetime information when the server supplies it.

The module does not issue tokens, refresh them, persist credentials, validate signatures, or decide when reauthentication is required. Those behaviors belong to the authentication and configuration services that consume this model.

## Module Position

The module is a child of the `openframe-client-core` module in the OpenFrame OSS Library. Within the client model layer, it sits beside the agent configuration, registration, and registration-response models.

The surrounding client tree identifies these primary integration points:

- The `Auth Client` performs authentication operations and is the likely producer of `AgentTokenResponse` values.
- The `Agent Auth Service` coordinates initial authentication and reauthentication.
- The `Agent Configuration Service` exposes access and refresh credentials and updates stored tokens.
- The `Token Refresh Run Manager` coordinates recurring refresh work.
- The `Agent Registration Service` and `Agent Registration Response` model support the preceding registration lifecycle, but are separate from the token response itself.

The component list does not expose callers for this definition in the available graph snapshot. Therefore, the relationships above describe the client architecture and named integration points, not a claim that every listed component directly references the struct.

```mermaid
flowchart LR
    AuthService["Agent Auth Service"] --> AuthClient["Auth Client"]
    AuthClient --> TokenModel["Agent Token Response"]
    TokenModel --> ConfigService["Agent Configuration Service"]
    ConfigService --> RefreshManager["Token Refresh Run Manager"]
    Registration["Agent Registration Service"] -.-> AuthService
```

## Data Model

`AgentTokenResponse` contains four public fields:

| Field | Rust Type | Wire Name | Meaning |
| --- | --- | --- | --- |
| `access_token` | `String` | `accessToken` | Credential used to authorize subsequent API or service requests. |
| `refresh_token` | `String` | `refreshToken` | Credential used to obtain a replacement access token. |
| `token_type` | `String` | `tokenType` | Scheme associated with the access token, such as a bearer-style token type. |
| `expires_in` | `Option<i64>` | `expiresIn` | Optional lifetime or expiry interval supplied by the authentication service. |

All fields are public because the model is intended to be consumed by the surrounding client services. The token strings are required, while the lifetime is optional to support responses that do not provide expiry metadata.

## Rust Definition

The implementation derives `Debug`, `Clone`, `Serialize`, and `Deserialize`:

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

These derives provide the following behavior:

- `Deserialize` converts an authentication response into a typed value.
- `Serialize` emits the same contract using camel-case field names.
- `Clone` allows a token response to be passed between asynchronous client components without moving the original value.
- `Debug` supports diagnostics, although callers should take care not to log the value because it contains credentials.

## Wire Format

With the default `serde` behavior and the `camelCase` rename rule, the logical response shape is:

```json
{
  "accessToken": "access-token-value",
  "refreshToken": "refresh-token-value",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

Because `expires_in` is an `Option<i64>`, the model accepts a numeric `expiresIn` value or a null value. The field is not annotated with `skip_serializing_if`, so serialization behavior for an absent value follows the default Serde representation for an optional field.

The model does not define custom validation. For example, it does not verify that the token strings are non-empty, that `tokenType` is a known scheme, or that `expiresIn` is positive. Such checks, if required, must be implemented by the authentication workflow or the server contract layer.

## Authentication Data Flow

The normal conceptual flow is:

```mermaid
sequenceDiagram
    participant Auth as Auth Client
    participant Server as Authorization Service
    participant Model as Agent Token Response
    participant Config as Agent Configuration Service
    participant Refresh as Token Refresh Run Manager
    Auth->>Server: Submit agent credentials
    Server-->>Auth: Return token response
    Auth->>Model: Deserialize camel-case payload
    Model-->>Config: Provide access and refresh tokens
    Config-->>Refresh: Expose refresh credentials
    Refresh->>Server: Request replacement tokens when needed
    Server-->>Auth: Return updated token response
```

The model is the contract object at the response boundary. It does not own the request, network connection, retry policy, expiration timer, or persistence path.

## Serialization And Deserialization Contract

The `#[serde(rename_all = "camelCase")]` attribute applies to every field in the struct. Consequently, the Rust names and wire names differ consistently:

| Rust Name | Serialized Name |
| --- | --- |
| `access_token` | `accessToken` |
| `refresh_token` | `refreshToken` |
| `token_type` | `tokenType` |
| `expires_in` | `expiresIn` |

This convention is important at the API boundary. A producer or consumer that uses snake-case names would not match the contract represented by this type unless it applies a separate translation layer.

## Lifecycle And Ownership

Models Agent Token has no internal state transitions. Each instance represents one token response snapshot.

```mermaid
stateDiagram-v2
    [*] --> Received: Authentication response parsed
    Received --> Stored: Configuration service accepts credentials
    Stored --> Replaced: Refresh succeeds
    Replaced --> Stored: New response applied
    Stored --> Invalidated: Credentials expire or are revoked
    Invalidated --> Received: Reauthentication succeeds
    Received --> [*]: Response rejected by workflow
```

The states in this diagram belong to the surrounding authentication lifecycle, not to `AgentTokenResponse`; the struct itself remains an immutable-shaped data carrier after construction.

## Security Considerations

The model contains bearer-like credentials and should be treated as sensitive data:

- Do not log an `AgentTokenResponse` with debug formatting in production. The derived `Debug` implementation includes field values.
- Avoid including access or refresh tokens in error messages, telemetry, or support bundles.
- Persist tokens only through the client configuration mechanisms that enforce the product's credential-storage policy.
- Keep access and refresh tokens in memory only for as long as the authentication workflow requires.
- Treat `expiresIn` as metadata supplied by the server, not as proof that a token is valid. Token validity and revocation remain server-side concerns.

## Error Handling Boundaries

`AgentTokenResponse` does not define an error type or recovery behavior. Failures can occur before or after the model boundary:

1. Transport or authorization failures can prevent a response from being received.
2. JSON shape or type mismatches can cause Serde deserialization to fail.
3. Authentication workflow validation can reject otherwise parseable values.
4. Configuration persistence can fail when updated credentials are saved.
5. Refresh operations can fail because a refresh token is expired, revoked, or rejected.

The caller is responsible for mapping these failures to reauthentication, retry, suspension, or shutdown behavior.

## Compatibility Notes

- The model is part of the Rust `openframe_agent_lib` artifact consumed by the client.
- The consumed library version recorded for this repository is `v0.0.5`.
- The source file is maintained in the `openframe-oss-lib` repository, so changes to field names or Serde attributes must be coordinated with the authentication-service contract.
- Adding a required field would make older responses fail to deserialize unless a default or compatibility strategy is introduced.
- Changing `expires_in` from optional to required would reduce compatibility with servers that omit expiry metadata.
- Renaming any field or changing the casing rule is a wire-contract change, even if the Rust API remains syntactically valid.

## Testing Guidance

Tests for this module should focus on contract compatibility rather than business logic:

- Deserialize a complete camel-case response.
- Deserialize a response with a null or absent optional expiry value, according to the server's actual contract.
- Serialize the Rust value and verify the camel-case field names.
- Preserve large but valid `i64` expiry values without truncation.
- Confirm that malformed token field types are rejected by deserialization.
- Ensure diagnostic and error paths do not expose credential contents.

No test component was supplied specifically for `AgentTokenResponse`, and the available graph snapshot does not identify test references. The absence of a reported test reference should not be interpreted as proof that no tests exist.

## Summary

Models Agent Token is the typed authentication-response model for the OpenFrame client. Its single public type, `AgentTokenResponse`, bridges the camel-case authorization-service payload and the Rust client runtime. It deliberately keeps protocol representation separate from authentication orchestration, token persistence, refresh scheduling, and security policy.
