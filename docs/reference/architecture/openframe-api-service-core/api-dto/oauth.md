# Oauth

The Oauth module defines the data-transfer objects used by the OpenFrame API service for authorization-code and social-provider authentication flows. It belongs to the `openframe-api-service-core` library and is consumed at runtime by the tenant's `openframe-api` service.

The module is deliberately narrow: the provided implementation contains request and response models, not controllers, token exchange clients, persistence, or authorization policy. Those behaviors are expected to be implemented by the surrounding API and security layers that consume these models.

## Scope and Ownership

| Property | Value |
|---|---|
| Java package | `com.openframe.api.dto.oauth` |
| Source artifact | `com.openframe.oss:openframe-api-service-core` |
| Runtime consumer | `openframe-api` |
| Library version in this repository | `7.0.11` |
| Model style | Lombok `@Data`, with `@Builder` on response types |
| Serialization framework indicated by the code | Jackson |

The four core types are:

- `AuthorizationResponse`: carries an authorization code, state, and redirect URI.
- `GoogleTokenRequest`: carries the fields required to exchange a Google authorization code for tokens.
- `SocialAuthRequest`: carries a provider-neutral authorization-code request with explicit JSON names for OAuth fields.
- `TokenResponse`: carries access and refresh tokens together with token type and lifetime.

## Architecture Overview

Oauth sits at the API DTO boundary. An API controller or service outside the provided module creates or receives these objects, while the module supplies the stable shape used to serialize authentication data across the HTTP boundary.

```mermaid
flowchart LR
    Client["Web or Mobile Client"] -->|"authorization request"| Api["OpenFrame API"]
    Api -->|"AuthorizationResponse"| Client
    Client -->|"SocialAuthRequest or GoogleTokenRequest"| Api
    Api -->|"TokenResponse"| Client
    Api -->|"provider exchange and security processing"| Security["Authentication Services"]
    Oauth["Oauth DTO Module"] --> Api
    Oauth -->|"request and response models"| Security
```

The diagram describes the module's integration role rather than claiming concrete endpoint names. No endpoint mapping is present in the supplied source files.

## Component Inventory

### AuthorizationResponse

`AuthorizationResponse` is a mutable response DTO with Lombok-generated accessors and a builder. It exposes three fields:

| Field | Java type | Role |
|---|---|---|
| `code` | `String` | Authorization code returned by the authorization step. |
| `state` | `String` | State value associated with the authorization exchange. |
| `redirectUri` | `String` | Redirect URI associated with the authorization result. |

The class does not declare Jackson property overrides, so its serialized names follow the Java property names unless global object-mapper configuration changes that behavior.

Source: [`AuthorizationResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/AuthorizationResponse.java)

### GoogleTokenRequest

`GoogleTokenRequest` is a mutable request DTO intended for a Google token-exchange operation. It has no builder and uses Lombok `@Data` for accessors and value methods.

| Java field | Java type | Wire-level name in the source |
|---|---|---|
| `code` | `String` | `code` |
| `code_verifier` | `String` | `code_verifier` |
| `redirect_uri` | `String` | `redirect_uri` |

The field names use snake case directly. This is distinct from `SocialAuthRequest`, which uses Java camel-case fields and Jackson annotations to produce the same OAuth wire names.

Source: [`GoogleTokenRequest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/GoogleTokenRequest.java)

### SocialAuthRequest

`SocialAuthRequest` is a provider-neutral request DTO for social authentication. It uses camel-case Java names while explicitly preserving the conventional OAuth JSON names:

| Java field | Java type | JSON property |
|---|---|---|
| `code` | `String` | `code` |
| `codeVerifier` | `String` | `code_verifier` |
| `redirectUri` | `String` | `redirect_uri` |

The `@JsonProperty` annotations make the external contract explicit for `codeVerifier` and `redirectUri`, reducing dependence on a global Jackson naming strategy.

Source: [`SocialAuthRequest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/SocialAuthRequest.java)

### TokenResponse

`TokenResponse` is the token-exchange response DTO. It uses Lombok `@Builder` and maps Java camel-case fields to the standard snake-case token response names.

| Java field | Java type | JSON property | Meaning |
|---|---|---|---|
| `accessToken` | `String` | `access_token` | Access credential issued by the authentication flow. |
| `refreshToken` | `String` | `refresh_token` | Credential used to obtain a refreshed access credential when supported. |
| `tokenType` | `String` | `token_type` | Token scheme or type. |
| `expiresIn` | `int` | `expires_in` | Token lifetime value represented as an integer. |

The model does not define validation annotations, nullability rules, or token redaction behavior. Those concerns remain the responsibility of the API and security layers.

Source: [`TokenResponse.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/TokenResponse.java)

## Request and Response Data Flow

The available DTOs represent two related stages: returning authorization data to a client and accepting a code for token exchange. The code does not show provider calls or endpoint paths, so the flow below stays at the model-contract level.

```mermaid
sequenceDiagram
    participant Client as Client
    participant Api as OpenFrame API
    participant Provider as Social Provider
    Client->>Api: Authorization operation
    Api-->>Client: AuthorizationResponse with code and state
    Client->>Api: SocialAuthRequest or GoogleTokenRequest
    Api->>Provider: Provider token exchange
    Provider-->>Api: Provider credentials
    Api-->>Client: TokenResponse
```

### Authorization Result Flow

1. A client completes an authorization interaction handled by the surrounding API and provider integration.
2. The API can represent the result with `AuthorizationResponse`.
3. The response carries the authorization `code`, the correlation `state`, and the `redirectUri`.
4. The client can use the returned values in the next stage of its authentication flow.

### Token Exchange Request Flow

`SocialAuthRequest` and `GoogleTokenRequest` both carry `code`, `code_verifier`, and `redirect_uri` at the serialized boundary. They differ in modeling style:

- `GoogleTokenRequest` uses snake-case Java field names.
- `SocialAuthRequest` uses idiomatic camel-case Java fields and Jackson annotations.

This distinction should be preserved when selecting a DTO. Callers should not assume that the two classes are interchangeable merely because their serialized fields overlap; provider-specific handling may depend on the selected type.

### Token Response Flow

After the surrounding authentication implementation completes an exchange, it can construct `TokenResponse` using its builder and serialize the result using the annotated property names. The DTO itself does not perform token acquisition, refresh, validation, storage, or revocation.

## Serialization Contract

The module exposes two naming conventions at the JSON boundary:

```text
AuthorizationResponse: code, state, redirectUri
GoogleTokenRequest:    code, code_verifier, redirect_uri
SocialAuthRequest:     code, code_verifier, redirect_uri
TokenResponse:         access_token, refresh_token, token_type, expires_in
```

`SocialAuthRequest` and `TokenResponse` explicitly annotate their nonstandard JSON names with `@JsonProperty`. `GoogleTokenRequest` achieves the same wire naming by declaring snake-case Java fields. `AuthorizationResponse` has no explicit property annotations in the supplied source.

When changing these classes, verify both Java-level callers and serialized HTTP payloads. A rename such as `redirectUri` to another Java property can change the external contract unless its `@JsonProperty` mapping is retained or added.

## Component Interaction

```mermaid
flowchart TD
    Authorization["AuthorizationResponse"] -->|"returns code, state, redirect URI"| Client["Client Authentication Flow"]
    Client -->|"submits authorization data"| Social["SocialAuthRequest"]
    Client -->|"submits Google-specific data"| Google["GoogleTokenRequest"]
    Social --> Exchange["API Token Exchange Layer"]
    Google --> Exchange
    Exchange -->|"returns token metadata"| Token["TokenResponse"]
```

The DTOs have no direct dependency on one another in the supplied source. Their relationship is contractual: an application-level authentication flow can use an authorization response as input to a subsequent request and can return a token response after processing.

## Dependencies and Integration Boundaries

The module depends on:

- Lombok for generated getters, setters, equality methods, string representations, and builders where declared.
- Jackson annotations for explicit JSON property names in `SocialAuthRequest` and `TokenResponse`.
- The Java type system, using `String` for OAuth values and `int` for `expiresIn`.

The module is part of `com.openframe.oss:openframe-api-service-core`, which this repository consumes at version `7.0.11`. At runtime, the tenant's `openframe-api` service assembles this library with its API, security, and data layers.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"consumes 7.0.11"| Library["openframe-api-service-core"]
    Library --> Oauth["Oauth DTOs"]
    Oauth --> ApiBoundary["API HTTP Boundary"]
    ApiBoundary --> Auth["Authentication and Security Logic"]
```

The supplied source does not establish a direct dependency from these DTOs to persistence repositories, token stores, or provider SDKs. Those are intentionally outside this module's documented implementation scope.

## Security and Validation Considerations

The DTOs carry security-sensitive values, especially authorization codes, access tokens, refresh tokens, and PKCE code verifiers. Implementations surrounding this module should therefore:

- Avoid logging request and response objects without redaction.
- Validate authorization `state` before accepting a callback result.
- Validate redirect URIs against the registered client configuration rather than trusting arbitrary input.
- Treat `code_verifier` as confidential during the authorization-code exchange.
- Apply provider, client, tenant, and expiration checks outside the DTOs.
- Protect refresh tokens and access tokens in transit and at rest according to the service's security policy.
- Define explicit behavior for absent, blank, malformed, or expired values because the DTOs contain no validation annotations.

These are integration responsibilities, not behaviors implemented by the four model classes.

## Extension Guidance

When adding an OAuth field:

1. Decide whether it is an internal Java property or an external JSON property.
2. Preserve the established snake-case names for protocol-facing fields.
3. Prefer explicit `@JsonProperty` annotations when Java naming differs from the wire contract.
4. Add validation at the API boundary or service layer rather than assuming Lombok-generated methods validate input.
5. Update serialization tests and client-contract tests in the owning API layer.
6. Check whether the field contains credentials or other secrets before exposing it in diagnostics.

When changing `TokenResponse`, preserve compatibility for existing consumers of `access_token`, `refresh_token`, `token_type`, and `expires_in` unless a coordinated API version change is intended.

## Limitations of the Provided Implementation

The supplied Oauth module contains only four DTOs. It does not define:

- HTTP routes or controller methods.
- OAuth provider configuration.
- Authorization-code generation or validation.
- PKCE verification.
- Token exchange, refresh, revocation, or introspection.
- User identity mapping or session creation.
- Persistence repositories.
- Error response models.

For these behaviors, refer to the surrounding API and security implementation in the application that consumes this library. No additional local documentation links are included here because no corresponding files were verified in the provided module tree.
