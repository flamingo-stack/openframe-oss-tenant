# Api Controllers

## Purpose

The Api Controllers module is the HTTP boundary for the OpenFrame API service. It is implemented in the `com.openframe.api.controller` package of the OpenFrame OSS Library and is consumed at runtime by this repository's `openframe/services/openframe-api` service.

The controllers translate HTTP requests into service-layer commands and queries. They apply request validation, bind authenticated principals, select HTTP status codes, expose health and configuration endpoints, and attach audit metadata to security-sensitive operations. Business rules remain in the injected services and processors rather than in the controllers.

The controller implementation is supplied by `com.openframe.oss:openframe-api-service-core` version `7.0.11`.

## Architecture Overview

The module follows a thin-controller architecture:

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Controller["Api Controllers"]
    Controller --> Security["Spring Security and AuthPrincipal"]
    Controller --> Validation["Jakarta Validation"]
    Controller --> Services["Application Services"]
    Services --> Data["OpenFrame Data and Domain Services"]
    Services --> Messaging["Messaging and Agent Operations"]
    Controller --> Audit["Audit Interceptors"]
```

The gateway configuration routes `/api/**` requests to the OpenFrame API service. The controller mappings below are therefore service-relative paths; the externally reachable URL normally includes the gateway's `/api` prefix.

## Controller Responsibilities

### Credential and Agent-Key Controllers

- **AgentKeyController** exposes `GET /agent/keys/{type}` to read a tenant agent key and `POST /agent/keys/{type}/rotate` to replace it. Both operations require the `ADMIN` authority and delegate to `AgentKeyService`. Supported key types are represented by `AgentKeyType`.
- **AgentLogKeyController** exposes `GET /agent/log-key`. It reads the current log key through `AgentLogKeyService` and records the `AGENT_LOG_KEY_VIEW` audit action.
- **AgentRegistrationSecretController** exposes the active registration secret, all registration secrets, and secret generation:
  - `GET /agent/registration-secret/active`
  - `GET /agent/registration-secret`
  - `POST /agent/registration-secret/generate`

  Secret generation returns `201 Created` and logs the operation at information level.
- **ApiKeyController** manages user-scoped API keys. It supports listing, creation, lookup, update, deletion, and regeneration under `/api-keys`. The authenticated `AuthPrincipal` supplies the user identity passed to `ApiKeyService`. Create, update, delete, and regenerate operations carry audit actions, while request bodies are validated with `@Valid`.

### Device and Agent-Operation Controllers

- **DeviceController** handles the internal status transition `PATCH /devices/{machineId}`. It validates `UpdateDeviceStatusRequest`, logs the requested transition, and delegates the status change to `DeviceService`. A successful update returns `204 No Content`.
- **ForceAgentController** provides command-style operations under `/force` for tool-agent installation, update, reinstallation, client update, client uninstall, and feature-flag delivery. It also exposes `all` variants that target all relevant machines or tools. Each operation delegates to a dedicated force-operation service and returns that service's response.

The force endpoints are intentionally orchestration-oriented: the controller selects the operation and maps the request, while processing and delivery behavior belong to the injected services.

### Tenant, Organization, and User Controllers

- **MeController** exposes `GET /me`. When an authenticated principal is available, it returns the principal identifier, email, display name, roles, tenant identifier, and super-user status. If no principal is available, it returns `401 Unauthorized` with a small error object.
- **OrganizationController** owns organization mutations and archive eligibility checks:
  - `POST /organizations`
  - `PUT /organizations/{id}`
  - `GET /organizations/{id}/can-archive`
  - `PATCH /organizations/{id}/status`

  It verifies that an organization exists before update, archive checks, and status changes. Missing organizations are converted into `ORGANIZATION_NOT_FOUND` through `NotFoundException`. Read operations intended for public access are separated into the external API service.
- **UserController** supports paginated user listing, lookup, update, deletion, and ownership transfer under `/users`. Deleting the authenticated user's own account follows a dedicated service path. Ownership transfer requires the `OWNER` authority.
- **InvitationController** supports invitation creation, paginated listing, revocation, and resend under `/invitations`. Creation and resend return `201 Created`; revocation returns `204 No Content`.

### Configuration and Platform-Information Controllers

- **OpenFrameClientConfigurationController** exposes `GET /openframe-client/configuration` and returns the configuration assembled by `OpenFrameClientConfigurationQueryService`.
- **ReleaseVersionController** exposes `GET /release-version`. It maps an available release record into `ReleaseVersionResponse` and returns `404 Not Found` when no release version is available.
- **SSOConfigController** manages SSO provider discovery and provider configuration:
  - `GET /sso/providers` lists enabled providers.
  - `GET /sso/providers/available` lists provider strategies available to administrators.
  - `GET /sso/{provider}` reads provider configuration.
  - `POST /sso/{provider}` creates or upserts configuration.
  - `PUT /sso/{provider}` updates configuration.
  - `PATCH /sso/{provider}/toggle?enabled={value}` changes enablement.
  - `DELETE /sso/{provider}` removes configuration.

  Configuration reads and mutations use the audited method runner. Password-login configuration is treated specially so its audit action and target are represented as authentication-login changes rather than ordinary SSO-provider changes.

### Health and Knowledge-Base Image Controllers

- **HealthController** exposes `GET /health` and returns the plain-text body `OK` with HTTP 200. It is deliberately independent of authentication and application-domain services so it can be used as a basic liveness check.
- **KnowledgeBaseImageController** is enabled only when `storage.s3.disabled=false`. It supports direct-to-object-storage image transfer:
  - `POST /knowledge-base/images` creates an upload record and returns a permanent image path, a signed upload URL, and a content-length constraint.
  - `GET /knowledge-base/images/{id}` generates a short-lived signed download URL and responds with `302 Found` plus a private cache policy.

  The permanent API path remains stable while the storage signature is renewed on demand. Image bytes therefore bypass the API service during upload and download.

## Endpoint Inventory

| Controller | Path | Methods | Main Outcome |
|---|---|---|---|
| AgentKeyController | `/agent/keys/{type}` | `GET`, `POST /rotate` | Read or rotate tenant agent keys |
| AgentLogKeyController | `/agent/log-key` | `GET` | Read the tenant log key |
| AgentRegistrationSecretController | `/agent/registration-secret` | `GET`, `GET /active`, `POST /generate` | Manage registration secrets |
| ApiKeyController | `/api-keys` | `GET`, `POST`, item `GET`, `PUT`, `DELETE`, `POST /regenerate` | Manage user API keys |
| DeviceController | `/devices/{machineId}` | `PATCH` | Update device status |
| ForceAgentController | `/force` | Multiple `POST` operations | Trigger agent and tool operations |
| HealthController | `/health` | `GET` | Return liveness response |
| InvitationController | `/invitations` | `GET`, `POST`, item `DELETE`, `POST /resend` | Manage invitations |
| KnowledgeBaseImageController | `/knowledge-base/images` | `POST`, item `GET` | Create uploads and redirect to signed media |
| MeController | `/me` | `GET` | Return current principal details |
| OpenFrameClientConfigurationController | `/openframe-client/configuration` | `GET` | Return client configuration |
| OrganizationController | `/organizations` | `POST`, `PUT`, `GET /can-archive`, `PATCH /status` | Mutate organizations and check archive eligibility |
| ReleaseVersionController | `/release-version` | `GET` | Return the current release version |
| SSOConfigController | `/sso` | Provider discovery and CRUD operations | Manage SSO configuration |
| UserController | `/users` | `GET`, item `GET`, `PUT`, `DELETE`, `POST /transfer-ownership` | Manage users and ownership |

## Request and Response Flow

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant Gateway as "OpenFrame Gateway"
    participant Controller as "Api Controller"
    participant Security as "Security Context"
    participant Service as "Application Service"
    participant Store as "Data or Messaging Layer"

    Client->>Gateway: HTTP request under /api
    Gateway->>Controller: Forward service-relative request
    Controller->>Security: Resolve principal and authorities
    Security-->>Controller: AuthPrincipal or access decision
    Controller->>Controller: Bind path, query, and validated body
    Controller->>Service: Invoke command or query
    Service->>Store: Read data or publish operation
    Store-->>Service: Domain result
    Service-->>Controller: DTO or operation result
    Controller-->>Client: HTTP status and response body
```

For audited methods, the audit interceptor observes the controller invocation and records the configured action, target, and selected result details. The controller does not persist audit records directly.

## Security and Validation

Security is applied at several levels:

1. Spring Security resolves `AuthPrincipal` for controllers that need the current user or tenant.
2. `@PreAuthorize` protects especially sensitive operations, including agent-key administration and ownership transfer.
3. `@Valid` validates request DTOs before service invocation.
4. `@Audited` or `AuditedMethodRunner` records credential, API-key, log-key, and SSO changes or reads.
5. Explicit existence checks in `OrganizationController` normalize missing organizations to a domain-specific 404 response.

The visible controller code does not define the complete authorization policy for every endpoint. Service security, gateway policy, and the application's Spring Security configuration also participate in request protection.

## Error and Status Semantics

The controllers use conventional REST status codes:

- `200 OK` for successful reads and ordinary updates that return a body.
- `201 Created` for resource creation, key rotation, invitation resend, and upload creation where the implementation explicitly declares it.
- `204 No Content` for successful deletion, status transitions, and ownership transfer.
- `302 Found` for knowledge-base image redirects to signed storage URLs.
- `401 Unauthorized` for the explicit unauthenticated `/me` response.
- `404 Not Found` for an unavailable release version or missing organization, with other missing-resource behavior delegated to service exception handling.

Validation failures, authorization failures, and service exceptions are expected to be translated by the application's shared exception and security infrastructure rather than by individual controllers.

## Dependency Boundaries

The module is part of `openframe-api-service-core` in the OpenFrame OSS Library, not a source module implemented in this repository. The application service in this repository assembles and runs that library through the `openframe-api` service.

The controllers depend on the following kinds of library components:

- API DTOs for request validation and response shaping.
- Domain and application services for organization, user, invitation, key, SSO, device, client-configuration, release-version, and force-operation behavior.
- Security components for `AuthPrincipal`, authority checks, and super-user resolution.
- Audit components for action metadata and audited method execution.
- Data services for organization lookup and signed object-storage URLs.

The controllers do not directly own persistence, messaging clients, signed URL generation, or agent execution. This boundary keeps transport concerns separate from domain behavior and allows the same services to be exercised by tests and other adapters.

## Source Components

All controller implementations documented here come from the pinned OpenFrame OSS Library source revision supplied for this module:

- [AgentKeyController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentKeyController.java)
- [AgentLogKeyController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentLogKeyController.java)
- [AgentRegistrationSecretController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentRegistrationSecretController.java)
- [ApiKeyController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ApiKeyController.java)
- [DeviceController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/DeviceController.java)
- [ForceAgentController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ForceAgentController.java)
- [HealthController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/HealthController.java)
- [InvitationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/InvitationController.java)
- [KnowledgeBaseImageController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/KnowledgeBaseImageController.java)
- [MeController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/MeController.java)
- [OpenFrameClientConfigurationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/OpenFrameClientConfigurationController.java)
- [OrganizationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/OrganizationController.java)
- [ReleaseVersionController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ReleaseVersionController.java)
- [SSOConfigController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/SSOConfigController.java)
- [UserController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/UserController.java)

## Operational Considerations

- Keep gateway route configuration aligned with the controller prefixes, especially `/api`, `/clients`, and the service endpoints used by the frontend and agents.
- Treat API keys, agent keys, registration secrets, log keys, SSO client secrets, and signed storage URLs as sensitive data. Audit annotations and logs should not be weakened when changing these endpoints.
- Preserve the `storage.s3.disabled` condition for knowledge-base images so deployments without object storage do not expose a non-functional upload surface.
- Keep controller methods thin. New domain behavior should be added to application services, processors, or data services and then composed by the controller.
