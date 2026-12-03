# Identity And Tenant Administration

## Overview

The Identity And Tenant Administration module is the administrative HTTP boundary for users, organizations, invitations, API keys, and sign-on configuration in the OpenFrame API service. It is implemented by six Spring MVC controllers from the OpenFrame OSS Library and is assembled into this repository's `openframe-api` service through the pinned `com.openframe.oss:openframe-api-service-core` artifact.

The module has four main responsibilities:

- Expose authenticated-user context through the `/me` endpoint.
- Manage user accounts, ownership transfer, and organization lifecycle operations.
- Manage invitations and user-facing API keys.
- Configure enabled authentication providers, including the OpenFrame password-login provider and external SSO providers.

The controllers are HTTP adapters. Validation, authorization decisions beyond controller annotations, persistence, invitation delivery, API-key generation, SSO strategy handling, and audit persistence are delegated to services and infrastructure outside the supplied controller code.

## Module Placement

The module is a child of `openframe-api-service-core` under its API controllers. The library artifact is consumed at version `7.0.11` by this repository's OpenFrame API service.

```mermaid
flowchart LR
    Client["Administrative Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API"]
    Api --> Controllers["Identity And Tenant Administration Controllers"]
    Controllers --> Services["Domain Services"]
    Services --> Mongo["MongoDB Repositories"]
    Services --> Mail["Notification And Mail Services"]
    Services --> Security["Security And SSO Services"]
    Services --> Audit["Audit Infrastructure"]
```

The module does not define the gateway routes. In the deployed tenant topology, the API gateway forwards the `/api/**` route to `openframe-api`; the controller mappings shown below are therefore the service-relative paths after the gateway prefix has been removed.

## Controller Composition

```mermaid
flowchart TD
    Root["Identity And Tenant Administration"] --> ApiKeys["ApiKeyController\n/api-keys"]
    Root --> Invitations["InvitationController\n/invitations"]
    Root --> Me["MeController\n/me"]
    Root --> Organizations["OrganizationController\n/organizations"]
    Root --> Sso["SSOConfigController\n/sso"]
    Root --> Users["UserController\n/users"]

    ApiKeys --> ApiKeyService["ApiKeyService"]
    Invitations --> InvitationService["InvitationService"]
    Me --> SuperUserResolver["SuperUserResolver"]
    Organizations --> OrganizationServices["Organization Services"]
    Sso --> SsoConfigService["SSOConfigService"]
    Users --> UserService["UserService"]
```

The six controllers come from the OpenFrame OSS Library source tree. Their source files are versioned at the commit used by the supplied component definitions:

- [ApiKeyController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ApiKeyController.java)
- [InvitationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/InvitationController.java)
- [MeController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/MeController.java)
- [OrganizationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/OrganizationController.java)
- [SSOConfigController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/SSOConfigController.java)
- [UserController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/UserController.java)

## API Surface

### Current User

`MeController` exposes `GET /me`. When Spring Security supplies an `AuthPrincipal`, the response contains:

- `authenticated: true`
- User ID, email, and display name
- The principal's roles
- The tenant ID
- Whether `SuperUserResolver` identifies the principal as a super user

If no principal is available, the controller returns HTTP 401 with an `unauthorized` error and the description `No authenticated user found`. This explicit response makes `/me` useful to clients that need to discover session state without treating a missing principal as a server error.

### API Keys

`ApiKeyController` maps `/api-keys` and passes the authenticated principal's ID to `ApiKeyService` for user scoping.

| Method | Path | Result | Controller behavior |
|---|---|---|---|
| GET | `/api-keys` | List of API-key responses | Lists keys for the authenticated user. |
| POST | `/api-keys` | Created API-key response | Validates the request and creates a key; returns HTTP 201. |
| GET | `/api-keys/{keyId}` | API-key response | Fetches a key by ID for the authenticated user. |
| PUT | `/api-keys/{keyId}` | API-key response | Validates and updates a user-owned key. |
| DELETE | `/api-keys/{keyId}` | Empty response | Deletes a user-owned key; returns HTTP 204. |
| POST | `/api-keys/{keyId}/regenerate` | Created API-key response | Regenerates a key for the authenticated user. |

Create, update, delete, and regenerate operations are annotated for auditing. The audit actions distinguish creation, update, deletion, and rotation. Update audit details include request fields only when the service result is null according to the annotation expression, while regeneration records the resulting key ID and enabled state. The controller logs identifiers and names, but the supplied code does not log secret values.

```mermaid
sequenceDiagram
    participant User as Administrative Client
    participant Api as ApiKeyController
    participant Service as ApiKeyService
    participant Audit as Audit Interceptor
    User->>Api: API key request with AuthPrincipal
    Api->>Service: Operation with principal ID
    Service-->>Api: API key response
    Api-->>User: HTTP response
    Api-->>Audit: Audited mutation metadata
```

### Invitations

`InvitationController` maps `/invitations` and delegates to `InvitationService`.

| Method | Path | Result | Default behavior |
|---|---|---|---|
| POST | `/invitations` | Invitation response | Validates and creates an invitation; returns HTTP 201. |
| GET | `/invitations` | Invitation page response | Lists invitations using `page=0` and `size=20` when omitted. |
| DELETE | `/invitations/{id}` | Empty response | Revokes the invitation; returns HTTP 204. |
| POST | `/invitations/{id}/resend` | Invitation response | Renews or resends the invitation; returns HTTP 201. |

The controller does not expose the invitation delivery mechanism. That behavior belongs to `InvitationService` and the notification infrastructure used by the service layer. The supplied controller also does not declare a principal parameter or a method-level `PreAuthorize` annotation, so effective access control must be understood from the surrounding security configuration and service implementation rather than inferred from this file alone.

### Organizations

`OrganizationController` maps `/organizations` and is explicitly documented in the source as the internal mutation API. Read operations are described as belonging to the external API.

| Method | Path | Result | Controller behavior |
|---|---|---|---|
| POST | `/organizations` | Organization response | Creates an organization through `OrganizationCommandService`; returns HTTP 201. |
| PUT | `/organizations/{id}` | Organization response | Requires the organization to exist, updates it, and returns HTTP 200. |
| GET | `/organizations/{id}/can-archive` | Boolean | Requires the organization to exist and checks whether it can be archived. |
| PATCH | `/organizations/{id}/status` | Empty response | Requires the organization to exist and changes its status; returns HTTP 204. |

The controller uses `OrganizationService` to look up organizations and to evaluate archive eligibility. It uses `OrganizationCommandService` for create, update, and status mutations, and `OrganizationMapper` to convert domain objects to `OrganizationResponse` values.

Unknown organization IDs are normalized to `NotFoundException` with `ORGANIZATION_NOT_FOUND`, producing a not-found result instead of allowing the underlying domain lookup to surface as a bad-argument response. The source comments state that archiving an organization with active devices produces HTTP 409 Conflict in the command layer.

```mermaid
flowchart TD
    Request["Organization Mutation"] --> Exists{"Organization Exists?"}
    Exists -->|"No"| NotFound["ORGANIZATION_NOT_FOUND"]
    Exists -->|"Yes"| Operation["Create, Update, Or Status Command"]
    Operation --> ArchiveCheck{"Archive Request?"}
    ArchiveCheck -->|"Yes"| Devices["Check Active Devices"]
    ArchiveCheck -->|"No"| Persist["Persist Organization Change"]
    Devices -->|"Active Devices Present"| Conflict["Conflict Response"]
    Devices -->|"No Active Devices"| Persist
    Persist --> Response["Organization Response Or No Content"]
```

### Users

`UserController` maps `/users` and delegates user operations to `UserService`.

| Method | Path | Result | Controller behavior |
|---|---|---|---|
| GET | `/users` | User page response | Lists users with default `page=0` and `size=20`. |
| GET | `/users/{id}` | User response | Retrieves a user by ID. |
| PUT | `/users/{id}` | User response | Validates and updates a user. |
| DELETE | `/users/{id}` | Empty response | Deletes the current user's own account when IDs match; otherwise deletes the specified user. |
| POST | `/users/{id}/transfer-ownership` | Empty response | Transfers ownership and requires the `OWNER` authority. |

Account deletion has two explicit paths. If the authenticated principal ID equals the route ID, the controller calls `deleteOwnAccount`; otherwise it calls `deleteUser`. Ownership transfer is protected with `@PreAuthorize("hasAuthority('OWNER')")` and passes the authenticated owner's ID to the service.

The supplied code does not place a `@PreAuthorize` annotation on listing, retrieval, update, or deletion methods. Their effective authorization therefore depends on the application security configuration and service-layer rules.

### SSO Configuration

`SSOConfigController` maps `/sso` and provides provider discovery and administrative configuration operations.

| Method | Path | Result | Controller behavior |
|---|---|---|---|
| GET | `/sso/providers` | SSO status list | Returns configured and enabled providers for login components. |
| GET | `/sso/providers/available` | Provider information list | Returns providers with available strategy implementations. |
| GET | `/sso/{provider}` | SSO configuration response | Returns the provider configuration and audits secret viewing only when a client secret is present. |
| POST | `/sso/{provider}` | SSO configuration response | Creates or upserts provider configuration; returns HTTP 201. |
| PUT | `/sso/{provider}` | SSO configuration response | Updates or upserts provider configuration; returns HTTP 200. |
| PATCH | `/sso/{provider}/toggle?enabled={value}` | Empty response | Enables or disables a provider. |
| DELETE | `/sso/{provider}` | Empty response | Deletes provider configuration, or changes password-login state for the OpenFrame provider. |

The controller treats the OpenFrame password-login provider specially. For that provider, toggle and delete operations use password-login audit semantics rather than ordinary SSO configuration semantics. Deleting the OpenFrame provider is represented as enabling password login in the audit details, rather than as a normal provider deletion.

When setting a configuration, the controller determines whether the provider is new, builds audit metadata, and delegates persistence to `SSOConfigService`. For a new configuration, audit details can include the client ID, Microsoft tenant ID, automatic user provisioning flag, allowed domains, and enabled state. Existing configuration updates do not record those settings in the `detailsOfSet` path. Secret viewing is separately audited when the response contains a client secret.

```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant Controller as SSOConfigController
    participant Runner as AuditedMethodRunner
    participant Service as SSOConfigService
    Admin->>Controller: Discover, read, save, toggle, or delete provider
    Controller->>Service: Provider operation
    Controller->>Runner: Audit action and change metadata
    Runner->>Service: Execute audited operation when applicable
    Service-->>Controller: Provider result
    Controller-->>Admin: HTTP response
```

## Request Processing Patterns

### Validation

Create and update request bodies are annotated with `@Valid` in the API-key, invitation, organization, SSO, and user controllers. The request DTOs define the field-level constraints; validation failures are handled by the application's common Spring error handling rather than by these controllers.

### Authentication Context

The module uses two forms of identity context:

- `AuthPrincipal` is injected into API-key and current-user operations, and into user deletion and ownership transfer.
- Spring Security method authorization protects ownership transfer through the `OWNER` authority.

The tenant ID and roles returned by `/me` are taken directly from the authenticated principal. Tenant isolation for service operations is consequently dependent on principal construction, security filters, and service/repository rules.

### Auditing

The module uses two audit mechanisms:

- `@Audited` annotations on API-key mutations and SSO secret reads.
- `AuditedMethodRunner` and `AuditCall` for SSO configuration changes whose audit action depends on whether the provider is the OpenFrame password-login provider.

The source identifies API-key actions for create, update, delete, and rotation, and SSO actions for configuration set, toggle, delete, secret view, and password-login toggle. Audit target IDs are generally provider names, key IDs, or result key IDs.

## End-To-End Administrative Flows

### User And Tenant Administration

```mermaid
flowchart LR
    Admin["Administrator"] --> UserApi["User Endpoints"]
    Admin --> InviteApi["Invitation Endpoints"]
    Admin --> OrgApi["Organization Endpoints"]
    UserApi --> UserService["UserService"]
    InviteApi --> InviteService["InvitationService"]
    OrgApi --> OrgService["Organization Services"]
    UserService --> UserStore["User Repositories"]
    InviteService --> MailStore["Invitation And Mail Infrastructure"]
    OrgService --> OrgStore["Organization Repositories"]
```

### Authentication Provider Administration

```mermaid
flowchart TD
    LoginClient["Login Client"] --> Providers["GET /sso/providers"]
    Providers --> Enabled["Enabled Provider Status"]
    AdminClient["Administrative Client"] --> Available["GET /sso/providers/available"]
    AdminClient --> Config["Provider Configuration"]
    Config --> SsoService["SSOConfigService"]
    SsoService --> Store["SSO Persistence And Provider Strategies"]
    SsoService --> AuditTrail["SSO Audit Trail"]
```

## Operational Considerations

- The controllers are supplied by the OpenFrame OSS Library rather than authored in this tenant repository. Runtime behavior therefore depends on the `7.0.11` library artifact and the services wired into the OpenFrame API application.
- The controller mappings are service-relative. Deployment-level routing places the API behind the gateway's `/api/**` route.
- API keys are always passed to the service together with the authenticated user ID, which is the controller-level ownership boundary for key operations.
- Organization archive eligibility is checked separately, and the organization mutation path is designed to reject archiving when active devices remain.
- SSO client secrets are treated as sensitive: the secret-view audit condition only records the read audit event when the response contains a secret, while configuration writes use structured audit details.
- Invitation, user, organization, and SSO authorization behavior not expressed in controller annotations must be verified in the corresponding security configuration and service implementations before changing access policy.

## Source And Ownership

Identity And Tenant Administration is assembled from the following upstream artifact:

- `com.openframe.oss:openframe-api-service-core:7.0.11`, published by the OpenFrame OSS Library.

The supplied source headers identify the OpenFrame OSS Library as the source repository for every controller documented here. This tenant repository runs those controllers as part of the `openframe-api` service; it does not redefine the controller classes in the provided component set.
