# Api Controllers

The Api Controllers module is the HTTP boundary for the OpenFrame API service. It is implemented in the `com.openframe.api.controller` package of the `com.openframe.oss:openframe-api-service-core` library and is executed by this repository's `openframe/services/openframe-api` application.

The controllers translate HTTP requests into service calls, apply request validation and selected authorization rules, shape service results into HTTP responses, and attach audit metadata to security-sensitive operations. They deliberately keep domain and persistence decisions in injected services.

## Module Scope

The module contains 16 Spring MVC controllers covering:

- Agent credentials and registration secrets.
- User-owned API keys and the current authenticated user.
- Device status and forced client or tool-agent operations.
- Invitations, organizations, and SSO configuration.
- Knowledge Base image upload and download redirects.
- OpenFrame Client configuration and release-version discovery.
- Liveness checking.

The implementation comes from the OpenFrame OSS Library at version `7.0.11` in this repository's dependency graph. The component source files are linked individually below because the controller implementation is supplied by that library rather than maintained in this repository.

## Architecture Overview

The API service application hosts these controllers. Spring MVC performs route selection, JSON binding, validation, and response serialization. Controllers then delegate to application services, which use shared security, audit, data, storage, and messaging components as needed.

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> App["OpenFrame API Application"]
    App --> Controllers["Api Controllers"]
    Controllers --> Security["Spring Security and Auth Principal"]
    Controllers --> Services["Application Services"]
    Controllers --> Audit["Audit Interceptors and Audit Runner"]
    Services --> Data["Data and Domain Services"]
    Services --> Storage["Object Storage Services"]
    Services --> Messaging["Messaging and Agent Operations"]
    Services --> Response["DTOs and HTTP Responses"]
```

The gateway configuration routes `/api/**` requests to the API service. The controllers themselves use paths such as `/api-keys`, `/organizations`, and `/health`; the externally visible prefix depends on the gateway and deployment configuration.

## Request Processing Model

Most endpoints follow the same sequence:

1. Spring selects a controller method from the HTTP method and path.
2. Path variables, query parameters, authentication principals, and JSON bodies are bound to method arguments.
3. `@Valid` request objects are validated before service execution.
4. Method-level security annotations, where present, enforce role or authority checks.
5. The controller delegates to one service method and maps the result to a response.
6. `@ResponseStatus`, `ResponseEntity`, or Spring's default status handling determines the HTTP response.
7. Audited methods record security-sensitive actions and selected result or request details.

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant MVC as "Spring MVC"
    participant Controller as "Controller"
    participant Service as "Application Service"
    participant Store as "Data or Storage"

    Client->>MVC: HTTP request
    MVC->>Controller: Bind path, query, principal, and body
    MVC->>Controller: Validate request and authorize method
    Controller->>Service: Delegate operation
    Service->>Store: Read or mutate state
    Store-->>Service: Domain result
    Service-->>Controller: DTO or operation result
    Controller-->>MVC: HTTP status and response body
    MVC-->>Client: HTTP response
```

## Endpoint Catalog

### Health and Identity

| Controller | Endpoint | Behavior | Response |
|---|---|---|---|
| `HealthController` | `GET /health` | Logs that the health check was called and returns a constant readiness-style response. | `200 OK`, body `OK` |
| `MeController` | `GET /me` | Returns the authenticated principal's identity, roles, tenant, and super-user status. | `200 OK`; `401` with an error object when no principal is available |

`MeController` obtains identity from `AuthPrincipal` and uses `SuperUserResolver` for the elevated-status flag. It does not expose a service-backed user lookup.

### Agent Credentials and Registration

| Controller | Endpoint | Behavior | Security and status |
|---|---|---|---|
| `AgentKeyController` | `GET /agent/keys/{type}` | Returns the current tenant agent key for the requested `AgentKeyType`. | Controller-wide `ADMIN` authority; normal success response |
| `AgentKeyController` | `POST /agent/keys/{type}/rotate` | Rotates the selected tenant agent key and returns the replacement. | Controller-wide `ADMIN` authority; `201 Created` |
| `AgentLogKeyController` | `GET /agent/log-key` | Returns the current log key through `AgentLogKeyService`. | Audited as `AGENT_LOG_KEY_VIEW`; normal success response |
| `AgentRegistrationSecretController` | `GET /agent/registration-secret/active` | Returns the active registration secret. | Normal success response |
| `AgentRegistrationSecretController` | `GET /agent/registration-secret` | Lists all registration secrets. | Normal success response |
| `AgentRegistrationSecretController` | `POST /agent/registration-secret/generate` | Generates a new registration secret and logs the operation. | `201 Created` |

`AgentKeyController` uses a typed path variable, so unsupported key types are rejected during path-variable conversion rather than silently treated as arbitrary strings. The key and secret controllers delegate storage, generation, and rotation to their respective services.

### API Key Management

`ApiKeyController` exposes user-scoped API key operations under `/api-keys`:

| Endpoint | Behavior | Status and audit action |
|---|---|---|
| `GET /api-keys` | Lists keys belonging to the authenticated principal. | `200 OK` |
| `POST /api-keys` | Validates and creates a key for the authenticated principal. | `201 Created`; `API_KEY_CREATE` |
| `GET /api-keys/{keyId}` | Reads one key for the authenticated principal. | `200 OK` |
| `PUT /api-keys/{keyId}` | Validates and updates key metadata and state. | `200 OK`; `API_KEY_UPDATE` |
| `DELETE /api-keys/{keyId}` | Deletes a key for the authenticated principal. | `204 No Content`; `API_KEY_DELETE` |
| `POST /api-keys/{keyId}/regenerate` | Replaces the key material while returning the newly generated representation. | Normal success response; `API_KEY_ROTATE` |

Every operation except the health endpoint and anonymous fallback obtains `AuthPrincipal` from Spring Security. The controller passes the principal ID to `ApiKeyService`, making tenant or user ownership enforcement part of the service call rather than a client-controlled request field. Audit expressions capture the key identifier, name, expiration, enabled state, and generated key identifier where appropriate.

### Device and Forced Agent Operations

`DeviceController` provides an internal device mutation:

- `PATCH /devices/{machineId}` validates `UpdateDeviceStatusRequest`, logs the transition, and calls `DeviceService.updateStatusByMachineId`.
- The endpoint returns `204 No Content` and does not expose a response body.

`ForceAgentController` is a command boundary for operations that cause clients or tool agents to change state:

| Endpoint | Delegated operation |
|---|---|
| `POST /force/tool-agent/install` | Install a tool agent for selected machines |
| `POST /force/client/update` | Update a client |
| `POST /force/tool-agent/update` | Update a tool agent |
| `POST /force/client/uninstall` | Uninstall a client |
| `POST /force/client/feature-flags` | Apply client feature flags |
| `POST /force/client/update/all` | Update all clients |
| `POST /force/tool-agent/install/all` | Install a tool agent across the applicable scope |
| `POST /force/tool-agent/update/all` | Update a tool agent across the applicable scope |
| `POST /force/tool-agent/reinstall` | Reinstall a tool agent for supplied machines |
| `POST /force/tool-agent/reinstall/all` | Reinstall a tool agent across the applicable scope |

The force controller selects the service based on the operation and returns the service's result DTO. The reinstall path adapts `ForceToolReinstallationRequest` into a `ForceToolInstallationRequest` before delegating, keeping reinstall behavior centralized in the installation service.

### Invitations, Users, and Organizations

| Controller | Endpoint family | Responsibility |
|---|---|---|
| `InvitationController` | `/invitations` | Create, page, revoke, and resend invitations. Paging defaults to page `0` and size `20`; create and resend return `201`, while revoke returns `204`. |
| `UserController` | `/users` | Page users, retrieve a user, update a user, delete a user, and transfer ownership. Paging defaults to page `0` and size `20`. Transfer ownership requires `OWNER`. Deleting the current principal uses the self-account path; deleting another user uses the administrative service path. |
| `OrganizationController` | `/organizations` | Create and update organizations, check archive eligibility, and update organization status. Mutations are validated and return `201`, `200`, or `204` as appropriate. |

Before organization updates, status changes, and archive checks, `OrganizationController` explicitly verifies that the organization exists. It converts the data-layer absence into `ORGANIZATION_NOT_FOUND` rather than allowing a domain-level bad-argument response to surface as an incorrect `400`.

The controller documentation comments distinguish organization mutation from public read operations, which are handled elsewhere in the API surface. This module therefore owns the command-side organization boundary rather than the complete organization query model.

### SSO Configuration

`SSOConfigController` manages provider discovery and provider configuration under `/sso`:

| Endpoint | Behavior |
|---|---|
| `GET /sso/providers` | Lists enabled providers for login components. |
| `GET /sso/providers/available` | Lists provider strategies available to administrators. |
| `GET /sso/{provider}` | Reads an administrator-facing provider configuration. |
| `POST /sso/{provider}` | Creates or upserts provider configuration. |
| `PUT /sso/{provider}` | Updates or upserts provider configuration. |
| `PATCH /sso/{provider}/toggle?enabled={boolean}` | Enables or disables a provider. |
| `DELETE /sso/{provider}` | Removes provider configuration or handles the special OpenFrame login provider path. |

The controller uses `AuditedMethodRunner` for conditional and change-aware audit recording. Secret reads are audited only when a client secret is present. Configuration writes record settings for new configurations, while toggles and deletion select different audit actions when the provider represents the built-in OpenFrame password login.

### Knowledge Base Images

`KnowledgeBaseImageController` is active only when `storage.s3.disabled` is `false`. It implements an indirection pattern for markdown image URLs:

1. `POST /knowledge-base/images` validates file metadata and asks `KnowledgeBaseImageService` for an upload record and signed upload URL.
2. The response includes a permanent application URL, the signed upload URL, and a content-length-range header.
3. `GET /knowledge-base/images/{id}` creates a fresh signed download URL.
4. The controller returns `302 Found` with a private cache lifetime just shorter than the signature lifetime.
5. Image bytes are served directly by object storage rather than through the API process.

This design keeps embedded markdown URLs stable while allowing the storage signature to rotate. Uploads and image reads are user-associated through `AuthPrincipal` for the creation path.

### Runtime Configuration and Release Discovery

| Controller | Endpoint | Behavior |
|---|---|---|
| `OpenFrameClientConfigurationController` | `GET /openframe-client/configuration` | Returns the client configuration from `OpenFrameClientConfigurationQueryService`. |
| `ReleaseVersionController` | `GET /release-version` | Maps the optional release-version domain object to `ReleaseVersionResponse`; returns `404 Not Found` when no version is available. |

These endpoints are query-only boundaries. The controller layer performs only response mapping and optional-result status selection.

## Security and Audit Boundaries

Security behavior is intentionally not uniform across every controller and must be checked against the endpoint's deployment role:

- `AgentKeyController` applies `@PreAuthorize("hasAuthority('ADMIN')")` to the entire controller.
- `UserController.transferOwnership` requires `OWNER`.
- `ApiKeyController` scopes service calls with the authenticated principal ID.
- `MeController` handles a missing principal explicitly with a structured `401` response.
- `AgentLogKeyController`, `ApiKeyController`, SSO configuration methods, and selected configuration changes use audit annotations or `AuditedMethodRunner`.
- Request DTOs marked `@Valid` establish input validation at the MVC boundary.
- Internal-operation logging is present on device and organization mutations, secret generation, and release-version lookup, but logs do not replace authorization or audit records.

The supplied controller sources do not show a common class-level authorization annotation for every route. Effective access therefore also depends on the application's global Spring Security configuration and gateway exposure rules.

## Dependency Relationships

```mermaid
flowchart TD
    Routes["HTTP Routes"] --> Controllers["Api Controllers"]
    Controllers --> Principal["AuthPrincipal and Method Security"]
    Controllers --> ApiServices["API Application Services"]
    Controllers --> CoreServices["OpenFrame Core Services"]
    Controllers --> AuditServices["Audit Services"]
    Controllers --> StorageServices["Storage URL Services"]
    ApiServices --> Domain["Domain and Data Services"]
    ApiServices --> AgentOps["Agent and Messaging Operations"]
    StorageServices --> ObjectStore["Object Storage"]
    AuditServices --> AuditStore["Audit Records"]
```

Important injected collaborators include `ApiKeyService`, `AgentKeyService`, `AgentLogKeyService`, `AgentRegistrationSecretService`, `DeviceService`, force-operation services, `InvitationService`, `KnowledgeBaseImageService`, `SuperUserResolver`, `OpenFrameClientConfigurationQueryService`, `OrganizationCommandService`, `OrganizationService`, `ReleaseVersionQueryService`, `SSOConfigService`, and `UserService`.

## Operational Notes

- The runtime service consumes the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core` at pinned version `7.0.11` according to the repository ecosystem metadata.
- Controller paths are application paths. The gateway's `/api/**` route and any ingress prefix determine the public URL presented to clients.
- Signed image URLs, agent credentials, API keys, and SSO secrets are sensitive outputs. Integrations should avoid logging response bodies or persisting them beyond their intended use.
- `201 Created` is used for several command endpoints even when the controller does not emit a `Location` header. Clients should rely on the documented response body and status rather than assuming a location header.
- Pagination defaults are implemented in controller method parameters for invitation and user listing endpoints.

## Source Components

All implementation links below are verified source links from the OpenFrame OSS Library snapshot supplied with this module:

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

## Maintenance Guidance

When adding or changing an endpoint, update the route catalog, response-status description, security and audit notes, and the relevant source link. Preserve the controller boundary: validation, authorization metadata, HTTP mapping, and delegation belong here; domain rules, persistence, messaging workflows, and signed-URL construction belong in the injected services.
