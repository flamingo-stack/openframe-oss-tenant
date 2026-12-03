# OIDC Contracts

The Oidc Contracts module defines the data-transfer objects used by the OpenID Connect integration in the OpenFrame API service. It does not implement authentication, token issuance, persistence, or HTTP routing. Instead, it provides the serialized request and response shapes exchanged by the API layer and OIDC clients.

The contracts are supplied by the `com.openframe.oss:openframe-api-service-core` library from the OpenFrame OSS Library. In this repository, that library is consumed by the OpenFrame API service at version `7.0.11`.

## Module Scope

The module contains three Java DTOs in the `com.openframe.api.dto.oidc` package:

| Contract | Direction | Purpose |
| --- | --- | --- |
| `OpenIDConfiguration` | API response | Publishes the provider metadata needed for OIDC discovery and client configuration. |
| `UserInfoRequest` | API request or internal service input | Carries the user attributes used when obtaining or constructing user information. |
| `UserInfo` | API response | Represents an OIDC user-information response, including optional identity claims and error details. |

All three classes use Lombok `@Data` and `@Builder`. This supplies accessor methods, mutators, equality support, string representation, and builder-based construction at compile time.

## Architecture Overview

The contracts sit between the OpenFrame API service's transport or application layer and OIDC consumers. The service implementation is outside this module; these classes establish the stable data boundary that implementation code serializes and deserializes.

```mermaid
flowchart LR
    Client["OIDC Client"] -->|"Discovery or user information request"| Api["OpenFrame API Service"]
    Api -->|"Serialize and deserialize"| Contracts["Oidc Contracts"]
    Contracts --> Configuration["OpenIDConfiguration"]
    Contracts --> UserRequest["UserInfoRequest"]
    Contracts --> UserResponse["UserInfo"]
    Api -->|"Provider and user data"| Provider["Identity Provider"]
```

The module's runtime role is therefore contract-oriented:

1. An API endpoint or service constructs a DTO with its builder or receives one through Jackson deserialization.
2. Jackson maps Java properties to the wire names defined by annotations and default naming behavior.
3. The API layer returns or consumes the resulting JSON representation.
4. OIDC clients interpret the response according to the relevant discovery or user-information contract.

## Contract Relationships

`OpenIDConfiguration` describes where OIDC operations are performed. `UserInfoRequest` supplies user lookup or construction input, while `UserInfo` is the corresponding identity representation returned to a caller.

```mermaid
flowchart TD
    Discovery["OIDC Discovery"] --> Configuration["OpenIDConfiguration"]
    Configuration --> Authorization["Authorization Endpoint"]
    Configuration --> Token["Token Endpoint"]
    Configuration --> UserEndpoint["Userinfo Endpoint"]
    Configuration --> Keys["JWKS URI"]
    UserInput["UserInfoRequest"] --> UserService["User Information Processing"]
    UserService --> UserOutput["UserInfo"]
```

These relationships are conceptual rather than direct Java references: the three DTOs do not contain fields typed as one another and do not perform calls themselves.

## OpenIDConfiguration

`OpenIDConfiguration` is the discovery metadata response. Its fields describe the issuer, endpoint URLs, supported protocol capabilities, and supported claims.

Source: [OpenIDConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/OpenIDConfiguration.java)

### Fields

| Java property | JSON property | Type | Meaning |
| --- | --- | --- | --- |
| `issuer` | `issuer` | `String` | Identifier of the OpenID provider issuing the metadata. |
| `authorizationEndpoint` | `authorization_endpoint` | `String` | URL where an authorization request is sent. |
| `tokenEndpoint` | `token_endpoint` | `String` | URL where authorization codes or grants are exchanged for tokens. |
| `userinfoEndpoint` | `userinfo_endpoint` | `String` | URL used to retrieve claims about the authenticated user. |
| `jwksUri` | `jwks_uri` | `String` | URL exposing the provider's JSON Web Key Set. |
| `responseTypesSupported` | `response_types_supported` | `List<String>` | OIDC response type values accepted by the provider. |
| `subjectTypesSupported` | `subject_types_supported` | `List<String>` | Subject identifier types supported by the provider. |
| `idTokenSigningAlgValuesSupported` | `id_token_signing_alg_values_supported` | `List<String>` | Algorithms accepted for signing ID tokens. |
| `scopesSupported` | `scopes_supported` | `List<String>` | OAuth or OIDC scopes supported by the provider. |
| `tokenEndpointAuthMethodsSupported` | `token_endpoint_auth_methods_supported` | `List<String>` | Client authentication methods accepted at the token endpoint. |
| `claimsSupported` | `claims_supported` | `List<String>` | Claim names the provider can return. |

The five endpoint and capability fields use explicit `@JsonProperty` names because their wire format follows the snake-case naming used by OIDC discovery metadata, while the Java fields use camelCase.

### Serialization Example

The following illustrates the wire shape. Values are representative and are not configuration defaults supplied by this module.

```json
{
  "issuer": "https://identity.example.invalid",
  "authorization_endpoint": "https://identity.example.invalid/authorize",
  "token_endpoint": "https://identity.example.invalid/token",
  "userinfo_endpoint": "https://identity.example.invalid/userinfo",
  "jwks_uri": "https://identity.example.invalid/.well-known/jwks.json",
  "response_types_supported": ["code"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "profile", "email"],
  "token_endpoint_auth_methods_supported": ["client_secret_basic"],
  "claims_supported": ["sub", "name", "email"]
}
```

## UserInfoRequest

`UserInfoRequest` is a compact input DTO containing the identifiers and profile values used by the user-information flow.

Source: [UserInfoRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfoRequest.java)

### Fields

| Java property | Default JSON property | Type | Meaning |
| --- | --- | --- | --- |
| `userId` | `userId` | `String` | Application or identity-provider user identifier. |
| `email` | `email` | `String` | User email address. |
| `firstName` | `firstName` | `String` | User's given name in the request model. |
| `lastName` | `lastName` | `String` | User's family name in the request model. |

Unlike the discovery and user-information response classes, `UserInfoRequest` has no `@JsonProperty` annotations. Its JSON names therefore follow the default Jackson property naming behavior for the Java fields unless a consuming application supplies a different global naming strategy.

## UserInfo

`UserInfo` represents the user-information response. It supports both identity claims and an error form in the same DTO. The `@JsonInclude(JsonInclude.Include.NON_NULL)` annotation prevents unset properties from being emitted, allowing a successful response and an error response to remain concise.

Source: [UserInfo.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfo.java)

### Fields

| Java property | JSON property | Type | Meaning |
| --- | --- | --- | --- |
| `sub` | `sub` | `String` | Subject identifier for the authenticated user. |
| `name` | `name` | `String` | Display name. |
| `email` | `email` | `String` | Email address. |
| `givenName` | `given_name` | `String` | Given name. |
| `familyName` | `family_name` | `String` | Family name. |
| `emailVerified` | `email_verified` | `Boolean` | Whether the provider has verified the email address. |
| `error` | `error` | `String` | OIDC-style error code or error identifier. |
| `errorDescription` | `error_description` | `String` | Human-readable explanation of the error. |

The Boolean wrapper type allows `emailVerified` to remain absent when the provider does not supply a verification result. The response class also permits partial identity data because none of its fields are marked as required by the DTO itself.

### Response Shapes

A successful response commonly contains identity claims:

```json
{
  "sub": "user-123",
  "name": "Example User",
  "email": "user@example.invalid",
  "given_name": "Example",
  "family_name": "User",
  "email_verified": true
}
```

An error response can contain only the error fields:

```json
{
  "error": "invalid_token",
  "error_description": "The access token is not valid"
}
```

Because null-valued fields are excluded, the successful shape does not contain empty error properties and the error shape does not contain empty identity properties unless the caller explicitly supplies values.

## Data Flow

The following flow shows how the DTOs participate in a typical OIDC interaction without implying that this module owns the transport or identity-provider call.

```mermaid
sequenceDiagram
    participant Client as OIDC Client
    participant Api as OpenFrame API Service
    participant Idp as Identity Provider
    Client->>Api: Request discovery metadata
    Api-->>Client: OpenIDConfiguration JSON
    Client->>Api: Submit user information request
    Api->>Idp: Resolve or validate user information
    Idp-->>Api: Claims or OIDC error
    Api-->>Client: UserInfo JSON
```

`UserInfoRequest` is the model used at the user-information processing boundary shown between the client and service. `UserInfo` is the serialized result of that processing. `OpenIDConfiguration` is used earlier to tell a client which endpoints and capabilities are available.

## Construction And Serialization

The DTOs are builder-friendly because each class is annotated with Lombok `@Builder`. A Java caller can construct an object by setting only the fields relevant to its response or request. Lombok `@Data` also generates the standard bean accessors expected by Jackson and common Spring-based API infrastructure.

The effective serialization rules are:

- OIDC snake-case names are explicit wherever the DTO differs from the Java camelCase property name.
- `UserInfo` omits null properties.
- `OpenIDConfiguration` and `UserInfoRequest` do not declare null-exclusion behavior in the source shown, so their output depends on the application's Jackson defaults for null handling.
- The DTOs do not validate URLs, supported algorithm names, scopes, claims, identifiers, or email addresses. Validation and protocol enforcement belong to the surrounding API or security layers.
- The DTOs do not fetch signing keys, exchange tokens, authenticate clients, or call an identity provider.

## Integration Boundaries

### API Service Boundary

The OpenFrame API service consumes these types as part of its OIDC-facing API contract. The service is responsible for selecting values, invoking downstream identity functionality, handling HTTP status codes, and deciding which fields are safe to expose.

### Jackson Boundary

Jackson maps the Java objects to JSON. The explicit annotations are the source of truth for the following wire names:

```text
authorizationEndpoint -> authorization_endpoint
tokenEndpoint -> token_endpoint
userinfoEndpoint -> userinfo_endpoint
jwksUri -> jwks_uri
responseTypesSupported -> response_types_supported
subjectTypesSupported -> subject_types_supported
idTokenSigningAlgValuesSupported -> id_token_signing_alg_values_supported
scopesSupported -> scopes_supported
tokenEndpointAuthMethodsSupported -> token_endpoint_auth_methods_supported
claimsSupported -> claims_supported
givenName -> given_name
familyName -> family_name
emailVerified -> email_verified
errorDescription -> error_description
```

### Identity Provider Boundary

The DTOs model provider metadata and claims, but they do not define provider-specific behavior. A provider may return fewer optional claims than the model can represent. Consumers should treat absent optional properties as unavailable rather than as false or empty values.

## Compatibility Considerations

When changing these contracts, preserve the existing JSON names because OIDC clients depend on them. In particular:

1. Do not rename an annotated Java field without preserving its `@JsonProperty` value.
2. Do not replace `Boolean emailVerified` with primitive `boolean` if absence must remain distinguishable from `false`.
3. Additive fields should remain optional unless the surrounding API explicitly introduces a required-field policy.
4. Keep error fields nullable so successful responses remain free of error properties.
5. Treat changes to endpoint and capability lists as protocol compatibility changes, not merely DTO refactoring.
6. Coordinate any response-shape change with the API endpoint and the clients that consume the discovery or user-information response.

## Testing Focus

Tests for integrations using this module should verify:

- Snake-case serialization and deserialization for every annotated property.
- Default naming behavior for the four `UserInfoRequest` properties.
- Omission of null properties from `UserInfo` output.
- Preservation of `false` as a present value for `email_verified`.
- Correct handling of both successful and error `UserInfo` responses.
- Round-trip serialization for discovery metadata lists, including empty and absent lists where the surrounding API permits both.
- Builder-created objects expose the same values through generated getters as objects populated through Jackson.

## Summary

Oidc Contracts is a deliberately small boundary module with a broad interoperability role. `OpenIDConfiguration` describes the provider, `UserInfoRequest` carries user-information inputs, and `UserInfo` represents claims or an OIDC error. Their annotations define the externally visible JSON vocabulary, while authentication, validation, persistence, transport, and identity-provider integration remain responsibilities of the surrounding OpenFrame API and security components.
