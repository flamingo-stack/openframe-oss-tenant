# OAuth Contracts

The Oauth Contracts module defines the data-transfer objects used by the OpenFrame API service for authorization-code and social sign-in exchanges. It is implemented in the `com.openframe.oss:openframe-api-service-core` library and assembled by this repository's `openframe-api` service.

The module contains four Java DTOs. They describe authorization results, provider token-exchange requests, normalized social-authentication requests, and token responses. The DTOs do not perform authentication, call an identity provider, persist credentials, or validate tokens; those responsibilities belong to the surrounding API, authorization, and security services.

## Module Context

The Oauth Contracts module is part of the API DTO and contracts area. Its classes are supplied by the OpenFrame OSS Library at version `7.0.11`, while the source files documented here are pinned to the referenced library commit.

```mermaid
flowchart LR
    Client["OpenFrame Client"] -->|"authorization data"| Api["OpenFrame API Service"]
    Api -->|"deserializes"| Requests["Oauth Request Contracts"]
    Api -->|"serializes"| Responses["Oauth Response Contracts"]
    Requests -->|"provider exchange"| Provider["Identity Provider"]
    Provider -->|"authorization result or tokens"| Api
    Responses -->|"JSON response"| Client
```

The repository's runtime composition is therefore:

1. A client submits an authorization-code payload to an API operation.
2. Jackson maps the JSON payload into `SocialAuthRequest` or `GoogleTokenRequest`.
3. API-layer logic uses the mapped values to communicate with an identity provider or authorization service.
4. The API maps the resulting authorization or token data into `AuthorizationResponse` or `TokenResponse`.
5. Jackson serializes the response back to the client using the explicitly defined OAuth-style property names.

## Contract Inventory

| Contract | Direction | Purpose | JSON naming considerations |
| --- | --- | --- | --- |
| `AuthorizationResponse` | API to client | Carries an authorization code, state, and redirect URI. | Uses Java field names unless configured otherwise. |
| `GoogleTokenRequest` | Client to API | Carries values needed to exchange a Google authorization code. | Declares `code_verifier` and `redirect_uri` directly as Java field names. |
| `SocialAuthRequest` | Client to API | Represents a provider-neutral social authorization-code request. | Jackson maps `code_verifier` to `codeVerifier` and `redirect_uri` to `redirectUri`. |
| `TokenResponse` | API to client | Returns access and refresh tokens with token metadata. | Jackson exposes `access_token`, `refresh_token`, `token_type`, and `expires_in`. |

## Architecture Overview

The classes are deliberately passive contracts. Lombok supplies boilerplate accessors and, where requested, a builder. Jackson annotations establish the wire-level names that differ from Java naming conventions.

```mermaid
flowchart TD
    Input["Authorization-Code Input"] --> Social["SocialAuthRequest"]
    Input --> Google["GoogleTokenRequest"]
    Social --> Exchange["API Authentication Logic"]
    Google --> Exchange
    Exchange --> AuthResult["AuthorizationResponse"]
    Exchange --> TokenResult["TokenResponse"]
    AuthResult --> Output["Serialized API Output"]
    TokenResult --> Output
```

### Contract Responsibilities

- **`AuthorizationResponse`** packages an authorization code flow result together with the state and redirect URI associated with that flow.
- **`GoogleTokenRequest`** models a Google-specific token exchange input. Its `code_verifier` field supports PKCE-style verification, while `redirect_uri` binds the exchange to the redirect used to obtain the code.
- **`SocialAuthRequest`** provides the corresponding provider-neutral request shape and uses `@JsonProperty` to keep the external API naming convention independent from Java field naming.
- **`TokenResponse`** models the token set returned to a client, including token type and lifetime metadata.

## Authorization-Code Data Flow

The following flow describes how the contracts fit together without assuming a particular controller route or identity-provider endpoint. The supplied DTOs define the payload boundaries; the actual orchestration is outside this module.

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant API as OpenFrame API Service
    participant IdP as Identity Provider
    Client->>API: Submit authorization code and PKCE data
    API->>API: Deserialize request contract
    API->>IdP: Exchange code with redirect URI and verifier
    IdP-->>API: Return provider authorization or token data
    API->>API: Build response contract
    API-->>Client: Serialize authorization or token response
```

## Contract Details

### AuthorizationResponse

Source: [AuthorizationResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/AuthorizationResponse.java)

`AuthorizationResponse` is a response DTO with three nullable `String` fields:

| Field | Meaning |
| --- | --- |
| `code` | Authorization code produced by an authorization flow. |
| `state` | Client state value used to correlate or protect the flow. |
| `redirectUri` | Redirect URI associated with the authorization result. |

The class uses Lombok `@Data` and `@Builder`. `@Data` generates accessors and common object methods, while `@Builder` supports explicit construction in API-layer code and tests.

### GoogleTokenRequest

Source: [GoogleTokenRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/GoogleTokenRequest.java)

`GoogleTokenRequest` is a Google-oriented request DTO with three `String` fields:

| Field | Wire name in the Java model | Meaning |
| --- | --- | --- |
| `code` | `code` | Authorization code to exchange. |
| `code_verifier` | `code_verifier` | PKCE verifier corresponding to the authorization request. |
| `redirect_uri` | `redirect_uri` | Redirect URI used during authorization. |

The class uses `@Data`. Unlike `SocialAuthRequest`, it declares the snake-case names directly as Java fields, so its Java API is also snake-case.

### SocialAuthRequest

Source: [SocialAuthRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/SocialAuthRequest.java)

`SocialAuthRequest` is the normalized social-authentication input contract:

| Java field | JSON property | Meaning |
| --- | --- | --- |
| `code` | `code` | Authorization code to exchange. |
| `codeVerifier` | `code_verifier` | PKCE verifier for the authorization code. |
| `redirectUri` | `redirect_uri` | Redirect URI associated with the code. |

`@JsonProperty` is applied to `codeVerifier` and `redirectUri`. This lets Java code follow camel-case conventions while preserving the snake-case wire format expected by clients and providers.

### TokenResponse

Source: [TokenResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/TokenResponse.java)

`TokenResponse` is a response DTO with the following fields:

| Java field | JSON property | Type | Meaning |
| --- | --- | --- | --- |
| `accessToken` | `access_token` | `String` | Access credential returned to the client. |
| `refreshToken` | `refresh_token` | `String` | Credential used to obtain a later access token, when supported. |
| `tokenType` | `token_type` | `String` | Token scheme or type. |
| `expiresIn` | `expires_in` | `int` | Token lifetime metadata, generally expressed in seconds by OAuth-compatible providers. |

The class uses `@Data`, `@Builder`, and `@JsonProperty` on every snake-case response property. Because `expiresIn` is a primitive `int`, an absent value is represented by Java's default value rather than `null` unless additional validation is applied by the surrounding API layer.

## Serialization Contract

The intended wire representation of the request and response shapes is summarized below. These examples document field names only; the DTOs do not define endpoint paths, requiredness rules, or provider-specific validation.

```json
{
  "code": "authorization-code",
  "code_verifier": "pkce-verifier",
  "redirect_uri": "https://client.example/callback"
}
```

```json
{
  "access_token": "access-token",
  "refresh_token": "refresh-token",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

`AuthorizationResponse` uses camel-case Java field names and does not declare per-field `@JsonProperty` annotations. Its serialized names therefore depend on the Jackson naming configuration active in the consuming API application. The other contracts explicitly preserve snake-case names where the source code requires them.

## Security Considerations

The contracts carry security-sensitive values and should be handled as credentials at their integration boundaries:

- Do not write authorization codes, access tokens, refresh tokens, or PKCE verifiers to ordinary application logs.
- Preserve the exact `redirect_uri` used by the authorization request when performing a code exchange.
- Treat `state` as flow-correlation data that must be checked by the authentication workflow, not merely echoed by the DTO.
- Apply transport security and normal API authentication controls outside the DTO layer.
- Validate token lifetime and token type in the consuming service before exposing or caching a token response.
- Avoid adding token values to exception messages, metrics labels, tracing attributes, or persistent audit records.

These classes themselves contain no validation annotations, token encryption, expiry enforcement, or secret storage. Those controls must remain in the API and security layers that consume the contracts.

## Extension and Compatibility Guidance

When changing this module:

1. Treat `code_verifier`, `redirect_uri`, `access_token`, `refresh_token`, `token_type`, and `expires_in` as wire-level compatibility points.
2. Prefer adding fields over renaming existing JSON properties when backward compatibility is required.
3. Add explicit `@JsonProperty` annotations when a new Java field must use a stable external name.
4. Preserve the distinction between provider-specific `GoogleTokenRequest` and provider-neutral `SocialAuthRequest` unless their consumers are intentionally unified.
5. Update API serialization tests and authentication-flow tests in the consuming service when contract fields or annotations change.
6. Keep secrets out of `toString` output and diagnostic logging; Lombok-generated methods should be reviewed when sensitive fields are introduced.

## Relationship to the Runtime

The Oauth Contracts module is a boundary model, not an authentication implementation. The `openframe-api` service supplies the runtime behavior that interprets these objects, while the authorization and security libraries provide the surrounding authentication capabilities. The contracts allow those layers to exchange structured data without coupling the client-facing payload shape to provider SDK types.

For implementation details, consult the linked source files in the OpenFrame OSS Library. This document intentionally does not invent endpoint names or routes because none are defined by the four supplied DTOs.
