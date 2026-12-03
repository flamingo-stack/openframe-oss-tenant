# Oidc

The Oidc module defines the data-transfer objects used by the OpenFrame API service for OpenID Connect discovery, user-information exchange, and user identity input. It is supplied by the `com.openframe.oss:openframe-api-service-core` library from OpenFrame OSS Library version `7.0.11` and runs as part of the repository's `openframe/services/openframe-api` service.

The module is intentionally model-only. Its three Java classes describe the JSON contract exchanged by OIDC-related API flows; they do not issue tokens, validate signatures, call an identity provider, or persist users.

## Module Position

The Oidc module belongs to the API service DTO area in OpenFrame OSS Library. The tenant service assembles that library into the OpenFrame API runtime.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> ApiService["OpenFrame API Service"]
    ApiService --> ApiCore["openframe-api-service-core"]
    ApiCore --> Oidc["Oidc DTOs"]
    Oidc --> Discovery["OIDC Discovery Contract"]
    Oidc --> Identity["User Identity Contract"]
```

The source implementation is maintained in the library repository:

- [OpenIDConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/OpenIDConfiguration.java)
- [UserInfo.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfo.java)
- [UserInfoRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfoRequest.java)

## Architecture Overview

The module has three complementary responsibilities:

1. **Discovery metadata** — `OpenIDConfiguration` describes the provider endpoints and capabilities that an OIDC client needs to begin an authorization flow.
2. **User information output** — `UserInfo` represents a normalized identity response, including optional profile fields and OIDC-style error fields.
3. **User information input** — `UserInfoRequest` carries application-level identity attributes such as the user identifier and contact name.

```mermaid
flowchart TD
    Provider["OIDC Provider"] --> Configuration["OpenIDConfiguration"]
    Provider --> UserResponse["UserInfo"]
    Client["OIDC Client"] --> Configuration
    Client --> UserRequest["UserInfoRequest"]
    Configuration --> Api["OpenFrame API"]
    UserResponse --> Api
    UserRequest --> Api
```

## Components

### OpenIDConfiguration

`OpenIDConfiguration` is a Lombok `@Data` and `@Builder` class that models OIDC provider metadata. Jackson `@JsonProperty` annotations map Java camelCase properties to the snake_case names expected by the discovery document format.

| Java property | JSON property | Purpose |
| --- | --- | --- |
| `issuer` | `issuer` | Identifies the issuer for the provider configuration. |
| `authorizationEndpoint` | `authorization_endpoint` | Authorization endpoint used to begin an authorization request. |
| `tokenEndpoint` | `token_endpoint` | Endpoint used to exchange an authorization grant for tokens. |
| `userinfoEndpoint` | `userinfo_endpoint` | Endpoint used to retrieve user claims. |
| `jwksUri` | `jwks_uri` | URI for the provider's JSON Web Key Set. |
| `responseTypesSupported` | `response_types_supported` | Supported authorization response types. |
| `subjectTypesSupported` | `subject_types_supported` | Supported subject identifier types. |
| `idTokenSigningAlgValuesSupported` | `id_token_signing_alg_values_supported` | Supported ID token signing algorithms. |
| `scopesSupported` | `scopes_supported` | Scopes advertised by the provider. |
| `tokenEndpointAuthMethodsSupported` | `token_endpoint_auth_methods_supported` | Supported token endpoint authentication methods. |
| `claimsSupported` | `claims_supported` | Claims that the provider can return. |

All fields are represented as strings or lists of strings. The class does not encode a fixed list of allowed values, so protocol validation and compatibility checks remain responsibilities of the consuming service or client.

### UserInfo

`UserInfo` is a Lombok `@Data` and `@Builder` class representing identity data returned after user authentication. It uses `@JsonInclude(JsonInclude.Include.NON_NULL)`, so unset fields are omitted during JSON serialization rather than emitted as explicit `null` values.

| Java property | JSON property | Purpose |
| --- | --- | --- |
| `sub` | `sub` | Subject identifier for the authenticated user. |
| `name` | `name` | Display name. |
| `email` | `email` | User email address. |
| `givenName` | `given_name` | Given or first name. |
| `familyName` | `family_name` | Family or last name. |
| `emailVerified` | `email_verified` | Optional indication that the email address was verified. |
| `error` | `error` | Optional error code when the user-information operation fails. |
| `errorDescription` | `error_description` | Optional human-readable error description. |

The model can therefore represent both a successful identity response and a compact error response. It does not itself establish whether an identity is trusted or whether an email address should be used for account matching.

### UserInfoRequest

`UserInfoRequest` is a Lombok `@Data` and `@Builder` class for receiving user identity attributes inside the API layer.

| Property | Purpose |
| --- | --- |
| `userId` | Application or identity-provider user identifier. |
| `email` | User email address. |
| `firstName` | User's first name. |
| `lastName` | User's last name. |

Unlike `UserInfo`, this request model uses Java property names directly because it does not declare alternate Jackson names. Its `firstName` and `lastName` properties therefore serialize using those names unless an enclosing mapper configuration changes the naming strategy.

## Data Flow

The typical conceptual flow separates provider metadata discovery from user identity handling.

```mermaid
sequenceDiagram
    participant Client as OIDC Client
    participant Api as OpenFrame API
    participant Provider as OIDC Provider

    Client->>Api: Request OIDC configuration
    Api-->>Client: OpenIDConfiguration metadata
    Client->>Provider: Authenticate user
    Provider-->>Client: Authorization result and tokens
    Client->>Api: Submit identity attributes
    Api-->>Client: UserInfo or error fields
```

The DTOs define the payload shapes at the API boundary. The supplied components do not show the controller, service, token exchange, persistence, or provider adapter that would orchestrate this sequence.

## Serialization Contract

The module relies on Jackson and follows these serialization rules:

- `OpenIDConfiguration` uses explicit snake_case names for OIDC discovery fields whose wire names differ from Java names.
- `UserInfo` uses explicit snake_case names for `given_name`, `family_name`, `email_verified`, and `error_description`.
- `UserInfo` omits properties whose values are `null`.
- `UserInfoRequest` has no field-level `@JsonProperty` annotations, so its Java names are the default wire names.
- Lombok `@Data` supplies accessors and value-oriented utility methods, while `@Builder` supplies builder-based construction.

```mermaid
flowchart LR
    JavaModel["Java DTO"] --> Jackson["Jackson Mapping"]
    Jackson --> WirePayload["OIDC JSON Payload"]
    WirePayload --> Jackson
    Jackson --> JavaModel
    Config["OpenIDConfiguration"] --> Jackson
    UserInfoModel["UserInfo"] --> Jackson
    UserRequestModel["UserInfoRequest"] --> Jackson
```

## Boundaries And Responsibilities

### Included Responsibilities

- Describing OIDC discovery metadata.
- Representing user identity claims and optional OIDC-style errors.
- Carrying user identity input through the API layer.
- Mapping Java property names to protocol-oriented JSON names where required.
- Providing builder-based object construction through Lombok.

### Excluded Responsibilities

- Authorization-code, client-credentials, or refresh-token processing.
- Access-token or ID-token validation.
- JSON Web Signature verification using the advertised JWKS URI.
- Provider discovery over the network.
- User lookup, creation, or persistence.
- Authorization decisions and tenant access control.
- Input validation or normalization.

Those concerns must be implemented by the surrounding API, security, and identity-provider integration components.

## Usage Guidance

When producing an `OpenIDConfiguration` response, populate endpoint URLs and capability lists from the configured identity provider rather than treating the lists as universal defaults. In particular, clients may use the advertised authentication methods, response types, signing algorithms, scopes, and claims to select a compatible flow.

When producing a `UserInfo` response, populate `sub` with the stable provider subject identifier and include only claims available for the authenticated user. For failures, use `error` and, when useful, `errorDescription`; the non-null inclusion policy keeps absent optional fields out of the response.

When accepting a `UserInfoRequest`, treat the supplied identity fields as input data. Authentication context, authorization, validation, and account-linking policy should be enforced before using the values for a security-sensitive operation.

## Example Payloads

### Discovery Metadata

```json
{
  "issuer": "https://idp.example.test",
  "authorization_endpoint": "https://idp.example.test/oauth2/authorize",
  "token_endpoint": "https://idp.example.test/oauth2/token",
  "userinfo_endpoint": "https://idp.example.test/oauth2/userinfo",
  "jwks_uri": "https://idp.example.test/.well-known/jwks.json",
  "response_types_supported": ["code"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "profile", "email"],
  "token_endpoint_auth_methods_supported": ["client_secret_basic"],
  "claims_supported": ["sub", "name", "email"]
}
```

The values in this example are illustrative payload shapes; deployments must use values supplied by their configured provider.

### User Information

```json
{
  "sub": "provider-user-123",
  "name": "Example User",
  "email": "user@example.test",
  "given_name": "Example",
  "family_name": "User",
  "email_verified": true
}
```

Because null properties are omitted from `UserInfo`, a response containing only `sub` and `email` does not need to include absent profile fields.

### User Information Error

```json
{
  "error": "invalid_token",
  "error_description": "The access token is not valid"
}
```

## Operational Considerations

- Keep discovery endpoint values aligned with the active identity-provider configuration.
- Treat `jwks_uri` and the advertised signing algorithms as metadata for a separate token-validation implementation, not as proof that a token is valid.
- Avoid logging access tokens or other credentials while diagnosing DTO serialization.
- Test both successful and error-shaped `UserInfo` payloads because the same model supports both forms.
- Verify the configured Jackson naming strategy when integrating `UserInfoRequest`, since its field names are not explicitly converted to snake_case by these classes.

## Summary

Oidc is a small contract module with a broad boundary role. `OpenIDConfiguration` exposes provider capabilities, `UserInfo` models returned identity claims and optional errors, and `UserInfoRequest` carries identity input into the API. The classes provide serialization metadata and convenient construction, while the surrounding OpenFrame API and security components remain responsible for protocol execution, validation, authorization, and persistence.
