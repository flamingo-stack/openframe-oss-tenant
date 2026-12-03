# Api Dto And Contracts

## Purpose

The Api Dto And Contracts module defines the request, response, filter, sort, authentication, and OpenID Connect data shapes used by the OpenFrame API service. The implementation is supplied by the `openframe-api-service-core` artifact in the OpenFrame OSS Library and runs in this repository's `openframe/services/openframe-api` service.

The module is contract-focused rather than business-logic-focused. Its classes provide typed boundaries between HTTP or GraphQL clients and API controllers, serializers, authentication flows, and service-layer processors. The published source is in the OpenFrame OSS Library at [Api Dto And Contracts source](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto).

## Module Scope

The module contains 13 core components grouped into six contract families:

| Contract family | Components | Primary use |
| --- | --- | --- |
| Audit | `LogFilterInput`, `LogSortField`, `LogSortInput` | Filtering and ordering audit-log queries |
| Force update | `ForceClientUpdateRequest`, `ForceToolUpdateRequest`, `ForceToolAgentUpdateResponse` | Requesting client or tool-agent updates and returning per-item results |
| Invitation | `UpdateInvitationStatusRequest` | Updating an invitation status with validation |
| OAuth | `AuthorizationResponse`, `GoogleTokenRequest`, `SocialAuthRequest`, `TokenResponse` | Authorization-code exchange and token responses |
| OpenID Connect | `OpenIDConfiguration`, `UserInfo`, `UserInfoRequest` | Discovery metadata and user identity exchange |
| Organization | `OrganizationSortField` | Typed organization-query sorting |

The module does not contain controllers, persistence repositories, or service orchestration. Those consumers are outside this module and use these types as transport contracts.

## Architecture Overview

The service assembles the contracts from the OpenFrame OSS Library dependency. Request objects enter through API endpoints or GraphQL resolvers, Jackson or GraphQL maps external names into Java fields, and response objects are serialized back to clients.

```mermaid
flowchart LR
    Client["API or GraphQL Client"] --> Gateway["API Boundary"]
    Gateway --> Contracts["Api Dto And Contracts"]
    Contracts --> Controllers["Controllers and Data Fetchers"]
    Controllers --> Services["Application Services"]
    Services --> Responses["Response Contracts"]
    Responses --> Client
    Contracts --> Serialization["Jackson and GraphQL Serialization"]
```

The module is consumed at two contract boundaries:

1. **Query and command boundary**: audit filters, sort inputs, force-update requests, and invitation status updates carry client intent into the API.
2. **Identity and protocol boundary**: OAuth and OpenID Connect DTOs preserve protocol field names such as `access_token`, `authorization_endpoint`, and `email_verified`.

## Contract Relationships

```mermaid
flowchart TD
    Audit["Audit Contracts"] --> LogQuery["Audit Log Query"]
    Force["Force Update Contracts"] --> UpdateFlow["Update Request and Result"]
    Invitation["Invitation Contract"] --> InvitationFlow["Invitation Status Mutation"]
    OAuth["OAuth Contracts"] --> AuthFlow["Authorization Code and Token Flow"]
    OIDC["OpenID Connect Contracts"] --> IdentityFlow["Discovery and User Info"]
    Organization["Organization Contract"] --> OrganizationQuery["Organization Query"]
    LogQuery --> ApiService["API Service"]
    UpdateFlow --> ApiService
    InvitationFlow --> ApiService
    AuthFlow --> ApiService
    IdentityFlow --> ApiService
    OrganizationQuery --> ApiService
```

## Audit Contracts

### Log Filter Input

`LogFilterInput` is a Lombok data and builder class used as a GraphQL input filter for log operations. It supports both calendar-date and timestamp ranges:

- `startDate` and `endDate` represent date-level boundaries.
- `timestampFrom` and `timestampTo` represent precise instant boundaries.
- `eventTypes`, `toolTypes`, and `severities` provide multi-value filters.
- `organizationIds` limits results to selected organizations.
- `deviceId` narrows results to one device.

The class has a no-argument constructor, an all-argument constructor, generated accessors, and a builder. This makes it suitable for GraphQL binding and programmatic construction.

### Log Sort Input

`LogSortInput` combines a `LogSortField` with the shared `SortDirection` type. The local enum currently exposes only `TIMESTAMP`, keeping the audit-log sorting surface explicit and allowing future fields to be added without accepting arbitrary strings.

### Audit Query Flow

```mermaid
flowchart LR
    Input["LogFilterInput and LogSortInput"] --> Resolver["Log Query Resolver"]
    Resolver --> Filter["Date, Time, Device, and Facet Filters"]
    Filter --> Sort["Timestamp Sort"]
    Sort --> Result["Audit Log Result"]
```

## Force Update Contracts

`ForceClientUpdateRequest` carries a list of `machineIds` for client update requests. `ForceToolUpdateRequest` carries the same machine target list plus a `toolAgentId`, allowing a request to target a specific tool agent on those machines.

`ForceToolAgentUpdateResponse` contains an `items` list of `ForceToolAgentUpdateResponseItem` values. The item type is referenced by the supplied response contract but is not part of the provided core-component set, so its fields are intentionally not inferred here.

These DTOs separate command input from result output:

```mermaid
sequenceDiagram
    participant User as "API Client"
    participant API as "API Service"
    participant Agent as "Client or Tool Agent"

    User->>API: Submit machine IDs and optional tool agent ID
    API->>Agent: Dispatch update request
    Agent-->>API: Return update result
    API-->>User: Serialize force-update response
```

The request classes use Lombok-generated accessors and do not declare validation annotations in the supplied source. Required identifiers and authorization therefore remain responsibilities of the endpoint and service layers.

## Invitation Contract

`UpdateInvitationStatusRequest` contains a single `status` field of type `InvitationStatus`. The field is annotated with `@NotNull`, making the status mandatory when the request is validated through Jakarta Bean Validation.

This contract deliberately models the status as an enum rather than a free-form string. That gives callers a constrained set of legal states and allows validation or schema generation to expose the allowed values.

```mermaid
flowchart TD
    Request["UpdateInvitationStatusRequest"] --> Validation{"Status present?"}
    Validation -->|"yes"| Processor["Invitation Processor"]
    Validation -->|"no"| Rejected["Validation Error"]
    Processor --> Updated["Invitation Updated"]
```

## OAuth Contracts

### Authorization Response

`AuthorizationResponse` contains `code`, `state`, and `redirectUri`. It represents the authorization result before or during the token-exchange stage and uses a builder for response construction.

### Social Authentication Request

`SocialAuthRequest` contains `code`, `codeVerifier`, and `redirectUri`. Jackson maps the Java fields `codeVerifier` and `redirectUri` to the external names `code_verifier` and `redirect_uri`.

### Google Token Request

`GoogleTokenRequest` exposes the same protocol values using Java fields named `code_verifier` and `redirect_uri` directly. This is a notable serialization contract difference from `SocialAuthRequest`: consumers must preserve the external snake-case names when binding this DTO.

### Token Response

`TokenResponse` models an OAuth token response. Its Java properties are mapped to standard OAuth names:

| Java property | External property |
| --- | --- |
| `accessToken` | `access_token` |
| `refreshToken` | `refresh_token` |
| `tokenType` | `token_type` |
| `expiresIn` | `expires_in` |

The response uses a builder and includes an integer `expiresIn`, which represents the token lifetime in the protocol response.

### OAuth Flow

```mermaid
sequenceDiagram
    participant Browser as "Client Browser"
    participant API as "OpenFrame API"
    participant Provider as "Social Identity Provider"

    Browser->>API: Send authorization code and redirect URI
    API->>Provider: Exchange code with verifier
    Provider-->>API: Return provider tokens
    API-->>Browser: Return TokenResponse
```

## OpenID Connect Contracts

### OpenID Configuration

`OpenIDConfiguration` models discovery metadata, including:

- issuer and endpoint URLs for authorization, token, user-info, and JSON Web Key Set retrieval
- supported response types and subject types
- supported ID-token signing algorithms
- supported scopes and token-endpoint authentication methods
- supported claims

Jackson annotations map Java camel-case properties to OpenID Connect field names such as `authorization_endpoint`, `jwks_uri`, and `id_token_signing_alg_values_supported`.

### User Info Request

`UserInfoRequest` carries an internal identity representation with `userId`, `email`, `firstName`, and `lastName`. It uses a builder and is intended for constructing user-information requests or internal handoff data.

### User Info Response

`UserInfo` models identity claims including `sub`, `name`, `email`, `givenName`, `familyName`, and `emailVerified`. It also supports `error` and `errorDescription` fields for protocol-level error responses. The class is annotated with `@JsonInclude(JsonInclude.Include.NON_NULL)`, so absent claims and errors are omitted from serialized output. `givenName`, `familyName`, `emailVerified`, and `errorDescription` use standard snake-case OpenID Connect names.

### OpenID Connect Flow

```mermaid
flowchart LR
    Discovery["OpenIDConfiguration"] --> Provider["Identity Provider Metadata"]
    Provider --> Authorization["Authorization Endpoint"]
    Authorization --> Token["Token Endpoint"]
    Token --> UserInfo["UserInfo Endpoint"]
    UserInfo --> Response["UserInfo"]
```

## Organization Contract

`OrganizationSortField` is an enum for organization-query ordering. It currently exposes `LAST_ACTIVITY`, described in the source as the canonical last-activity timestamp. The enum keeps the GraphQL surface typed and leaves room for additional sortable fields without changing the sort input to an unbounded string.

## Serialization And Validation Rules

### Java And External Names

The contracts use three naming strategies:

- Java camel-case names where the API surface is internal or GraphQL-oriented.
- Explicit Jackson `@JsonProperty` mappings for OAuth and OpenID Connect protocol names.
- Direct snake-case Java fields in `GoogleTokenRequest`, which should be treated as an intentional compatibility detail.

### Validation

Only `UpdateInvitationStatusRequest.status` has an explicit validation constraint in the supplied components. Other DTOs are structurally permissive and rely on endpoint authorization, service validation, downstream protocol checks, or persistence rules.

### Construction Patterns

- Lombok `@Data` supplies accessors and value-style utility methods for mutable request and response objects.
- Lombok `@Builder` is used where callers commonly construct protocol responses or input objects programmatically.
- No-argument and all-argument constructors are explicitly supplied for `LogFilterInput` and `LogSortInput`.

## Dependency And Delivery Context

This module is part of the `com.openframe.oss:openframe-api-service-core` artifact, pinned by this repository at version `7.0.11`. The service consumes it through the OpenFrame OSS Library rather than defining these Java classes locally.

At runtime, the surrounding API service is delivered as the `openframe-api` container. The repository's gateway routes `/api/**` traffic to that service, while the DTOs described here define the typed payloads handled inside the API boundary.

```mermaid
flowchart LR
    Gateway["OpenFrame Gateway"] -->|"/api/**"| API["openframe-api"]
    API --> Lib["openframe-api-service-core 7.0.11"]
    Lib --> DTO["Api Dto And Contracts"]
    API --> Data["API Services and Data Access"]
    DTO --> Data
```

## Maintenance Guidance

When changing a contract:

1. Preserve protocol field names for OAuth and OpenID Connect properties unless a versioned compatibility change is intended.
2. Update both Java property mappings and generated GraphQL or JSON schemas where applicable.
3. Keep enum changes coordinated with clients because `LogSortField`, `OrganizationSortField`, and invitation status values form constrained public surfaces.
4. Add validation annotations when a field becomes mandatory, and verify that the endpoint invokes Jakarta Bean Validation.
5. Check consumers in controllers, data fetchers, authentication processors, and service implementations before renaming fields or changing nullability.

## Source Components

All component descriptions in this document are based on the following verified source files in the OpenFrame OSS Library:

- [LogFilterInput](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogFilterInput.java)
- [LogSortField](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortField.java)
- [LogSortInput](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortInput.java)
- [Force update contracts](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force)
- [Invitation request](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/invitation/UpdateInvitationStatusRequest.java)
- [OAuth contracts](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth)
- [OpenID Connect contracts](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc)
- [OrganizationSortField](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/organization/OrganizationSortField.java)
