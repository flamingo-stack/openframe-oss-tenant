# Api Dto

## Purpose

The Api Dto module defines the typed request, response, filter, sorting, and identity payloads used by the OpenFrame API service. It is supplied by the `com.openframe.oss:openframe-api-service-core` artifact from OpenFrame OSS Library version `7.0.11` and runs as part of this repository's `openframe-api` service.

The module is intentionally transport-oriented. Its classes shape GraphQL inputs, REST and OAuth JSON payloads, OpenID Connect metadata, and API responses without containing persistence or orchestration logic.

## Architecture Overview

Api Dto is organized by protocol and business boundary. Audit DTOs describe log queries, force DTOs carry update commands, invitation DTOs validate invitation state changes, OAuth DTOs model authorization and token exchange, OIDC DTOs describe discovery and user identity, and organization DTOs constrain sorting.

```mermaid
flowchart LR
    Client["API Client"] --> Transport["GraphQL or REST Transport"]
    Transport --> Dto["Api Dto"]
    Dto --> Controllers["API Controllers and Data Fetchers"]
    Controllers --> Services["API Service Logic"]
    Services --> Data["Repositories and External Providers"]
    Dto --> Identity["OAuth and OIDC Consumers"]
```

## Module Boundaries

| Area | Responsibility | Main Payloads |
|---|---|---|
| Audit | Filter and sort audit-log queries | `LogFilterInput`, `LogSortInput`, `LogSortField` |
| Force Updates | Request client or tool-agent updates and return per-item results | `ForceClientUpdateRequest`, `ForceToolUpdateRequest`, `ForceToolAgentUpdateResponse` |
| Invitations | Carry a validated invitation-status transition | `UpdateInvitationStatusRequest` |
| OAuth | Model authorization callbacks, social login input, and token responses | `AuthorizationResponse`, `GoogleTokenRequest`, `SocialAuthRequest`, `TokenResponse` |
| OIDC | Publish discovery metadata and user-information payloads | `OpenIDConfiguration`, `UserInfo`, `UserInfoRequest` |
| Organizations | Define the typed organization sort surface | `OrganizationSortField` |

## Request and Response Flow

```mermaid
flowchart TD
    Start["Incoming API Request"] --> Parse["Deserialize Transport Payload"]
    Parse --> Validate["Apply DTO Validation and Type Constraints"]
    Validate --> Dispatch["Dispatch to Controller or Data Fetcher"]
    Dispatch --> Execute["Execute API Service Logic"]
    Execute --> Build["Build DTO Response"]
    Build --> Serialize["Serialize JSON or GraphQL Result"]
    Serialize --> Finish["Client Response"]
```

The DTO layer establishes the boundary between wire names and Java property names. Jackson annotations expose OAuth and OIDC names such as `access_token`, `authorization_endpoint`, and `given_name`, while Lombok supplies boilerplate accessors and builders where the transport layer benefits from them.

## Sub-Modules

- [Audit](api-dto/audit/audit.md) defines log filtering and timestamp sorting.
- [Force](api-dto/force/force.md) defines forced client and tool-agent update payloads.
- [Invitation](api-dto/invitation/invitation.md) defines invitation-status update input.
- [OAuth](api-dto/oauth/oauth.md) defines authorization-code and token-exchange payloads.
- [OIDC](api-dto/oidc/oidc.md) defines discovery, user-information, and identity-provider integration payloads.
- [Organization](api-dto/organization/organization.md) defines organization query sorting.

## Serialization and Validation Conventions

- Lombok `@Data` provides accessors, equality, and string representation for mutable transport objects.
- Lombok `@Builder` is used for response and metadata objects that are assembled by service code.
- `@JsonProperty` preserves protocol-specific snake-case field names while Java fields remain idiomatic camel case.
- `@JsonInclude(JsonInclude.Include.NON_NULL)` on `UserInfo` omits absent optional claims and error details.
- `@NotNull` on `UpdateInvitationStatusRequest.status` makes the invitation transition explicit and rejects incomplete input before processing.
- Java time types distinguish calendar-date filtering (`LocalDate`) from event-time filtering (`Instant`).

## Dependency and Runtime Context

Api Dto is part of the API service-core library rather than a standalone runtime. Controllers and data fetchers in the same library consume these payloads, while the surrounding OpenFrame service supplies authentication, persistence, and external integrations. The module does not own database schemas, token issuance, or update execution.

The implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto), and the service consumes it through `com.openframe.oss:openframe-api-service-core:7.0.11`.

## Design Considerations

- Keep DTOs stable because their fields form public GraphQL and JSON contracts.
- Add protocol aliases with Jackson annotations rather than changing Java field naming conventions.
- Extend enum values deliberately: `LogSortField.TIMESTAMP` and `OrganizationSortField.LAST_ACTIVITY` define the currently supported sort contracts.
- Preserve nullable response behavior for OIDC claims and error responses.
- Keep business rules in controllers and services so DTOs remain easy to serialize, validate, and reuse.
