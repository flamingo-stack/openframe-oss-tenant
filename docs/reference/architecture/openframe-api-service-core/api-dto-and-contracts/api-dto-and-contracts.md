# Api Dto And Contracts

The Api Dto And Contracts module defines the typed request, response, filter, sort, authentication, and OpenID Connect payloads used by the OpenFrame API service. It is implemented in the `openframe-api-service-core` library and consumed at runtime by this repository's OpenFrame API application.

The module is a contract boundary rather than a business-service layer. Its classes provide Java representations for GraphQL inputs, REST request and response bodies, OAuth exchanges, OIDC discovery and user information, and organization or audit-log sorting. Serialization and validation annotations preserve the wire format expected by API clients.

## Module Provenance

The documented classes come from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core`, pinned by this repository at version `7.0.11`. Source links below point to the exact library revision supplied in the component metadata.

## Architecture Overview

Api Dto And Contracts sits between API adapters and the application services that process requests. Controllers and data fetchers construct or consume these types, while Jackson, GraphQL, Bean Validation, and Lombok provide transport, validation, and object-model behavior.

```mermaid
flowchart LR
    Client["API Client"] --> Adapter["Controller or GraphQL Adapter"]
    Adapter --> Contract["Api Dto And Contracts"]
    Contract --> Service["Application Services"]
    Service --> Data["Repositories and External Services"]
    Contract --> Codec["Jackson and GraphQL Serialization"]
    Contract --> Validation["Bean Validation"]
```

## Contract Families

The module is organized by protocol and API concern:

- [Audit Contracts](audit-contracts.md) model log filtering and typed ordering.
- [Force Update Contracts](force-update-contracts.md) carry requests and results for forcing client or tool-agent updates.
- [Invitation Contracts](invitation-contracts.md) validate invitation-status changes.
- [OAuth Contracts](oauth-contracts.md) represent social-login authorization and token exchanges.
- [OIDC Contracts](oidc-contracts.md) expose discovery metadata and user-information payloads.
- [Organization Contracts](organization-contracts.md) define the typed organization sorting surface.

## Data Flow

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant Adapter as "API Adapter"
    participant Contract as "Contract Object"
    participant Service as "Application Service"

    Client->>Adapter: Send JSON, GraphQL input, or OAuth parameters
    Adapter->>Contract: Deserialize and validate payload
    Contract->>Service: Provide typed request or filter
    Service->>Contract: Produce typed result
    Contract->>Adapter: Serialize response fields
    Adapter->>Client: Return API response
```

## Cross-Cutting Contract Behavior

### Serialization

Jackson annotations define external names where protocol conventions use snake case. `TokenResponse` maps Java properties to `access_token`, `refresh_token`, `token_type`, and `expires_in`. OAuth request types similarly map `code_verifier` and `redirect_uri`. `OpenIDConfiguration` maps discovery metadata such as `authorization_endpoint` and `jwks_uri`, while `UserInfo` maps OIDC claim names such as `given_name` and `email_verified`.

### Validation

`UpdateInvitationStatusRequest.status` is annotated with `@NotNull`, making the invitation status mandatory when Bean Validation is applied by the API boundary. Other DTOs are structurally permissive and rely on controller, service, or protocol-level validation for required values.

### Object Construction

Lombok annotations reduce boilerplate. DTOs use combinations of `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`; response and configuration types commonly support builders, while request types commonly support no-argument construction for deserialization.

### Null Handling

`UserInfo` uses `@JsonInclude(JsonInclude.Include.NON_NULL)`, so optional OIDC claims and error fields are omitted when absent. Other DTOs retain the default serializer behavior configured by the hosting API application.

## Component Inventory

| Contract area | Components | Primary role |
|---|---|---|
| Audit | `LogFilterInput`, `LogSortField`, `LogSortInput` | Filter audit logs by date, timestamp, event, tool, severity, organization, or device and sort by timestamp. |
| Force update | `ForceClientUpdateRequest`, `ForceToolUpdateRequest`, `ForceToolAgentUpdateResponse` | Select machines for client or tool-agent updates and return update items. |
| Invitation | `UpdateInvitationStatusRequest` | Carry a required invitation status transition. |
| OAuth | `AuthorizationResponse`, `GoogleTokenRequest`, `SocialAuthRequest`, `TokenResponse` | Support authorization callbacks, social-provider token requests, and token responses. |
| OIDC | `OpenIDConfiguration`, `UserInfo`, `UserInfoRequest` | Publish discovery metadata, user claims, and internal user-information inputs. |
| Organization | `OrganizationSortField` | Restrict organization sorting to the supported last-activity field. |

## Protocol and Domain Relationships

```mermaid
flowchart TD
    Audit["Audit Contracts"] --> LogQuery["Log Query Boundary"]
    Force["Force Update Contracts"] --> UpdateApi["Update API Boundary"]
    Invitation["Invitation Contracts"] --> InvitationApi["Invitation API Boundary"]
    OAuth["OAuth Contracts"] --> Identity["Identity Provider Flow"]
    OIDC["OIDC Contracts"] --> Identity
    Organization["Organization Contracts"] --> OrganizationQuery["Organization Query Boundary"]
    Identity --> Security["Authentication and Authorization"]
    LogQuery --> Services["API Services"]
    UpdateApi --> Services
    InvitationApi --> Services
    OrganizationQuery --> Services
```

## Integration Notes

- The source library is external to this repository. Changes to these classes must be coordinated with the pinned OpenFrame OSS Library version and the API clients that consume the serialized contracts.
- Enum values are wire-level values when used by GraphQL or JSON. Adding or renaming an enum value can change client behavior even when Java compilation succeeds.
- Snake-case JSON names are intentional protocol contracts and should not be replaced with Java field names.
- The `ForceToolAgentUpdateResponse` references `ForceToolAgentUpdateResponseItem`, which is outside the supplied component list. Its item shape should be documented from the library source before changing the response contract.
- `InvitationStatus`, `SortDirection`, and related shared types are likewise external to this component subset. Treat them as shared contract dependencies.

## Source Files

- [LogFilterInput](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogFilterInput.java)
- [LogSortField](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortField.java)
- [LogSortInput](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/audit/LogSortInput.java)
- [ForceClientUpdateRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceClientUpdateRequest.java)
- [ForceToolUpdateRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceToolUpdateRequest.java)
- [ForceToolAgentUpdateResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/response/ForceToolAgentUpdateResponse.java)
- [UpdateInvitationStatusRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/invitation/UpdateInvitationStatusRequest.java)
- [AuthorizationResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/AuthorizationResponse.java)
- [GoogleTokenRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/GoogleTokenRequest.java)
- [SocialAuthRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/SocialAuthRequest.java)
- [TokenResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/TokenResponse.java)
- [OpenIDConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/OpenIDConfiguration.java)
- [UserInfo](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfo.java)
- [UserInfoRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfoRequest.java)
- [OrganizationSortField](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/organization/OrganizationSortField.java)
