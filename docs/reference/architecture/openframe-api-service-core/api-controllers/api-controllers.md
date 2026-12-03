# Api Controllers

## Overview

The Api Controllers module is the HTTP boundary for the OpenFrame API service. It is implemented in the `com.openframe.api.controller` package of the OpenFrame OSS Library and is run by this repository's `openframe-api` service. The controllers translate authenticated HTTP requests into application-service calls, apply request validation, select HTTP status codes, and expose responses for tenant administration, agent management, device operations, configuration, and health checks.

The implementation is supplied by the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11`. The source files documented here are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller).

## Architectural Role

Api Controllers are deliberately thin adapters. They do not own persistence or business workflows. Instead, they receive transport-level inputs, resolve the authenticated principal where required, delegate to a domain or application service, and serialize the returned DTO or response entity.

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Controller["Api Controllers"]
    Controller --> Service["Application Services"]
    Service --> Domain["Domain and Data Services"]
    Domain --> Storage["MongoDB, Redis, or External Storage"]
    Service --> Events["Messaging and Agent Workflows"]
    Controller --> Response["HTTP Response and DTO"]
```

The gateway commonly routes `/api/**` traffic to the API service. Authentication is provided through the surrounding security configuration, while selected controllers add method-level authorization with `@PreAuthorize`. Audit annotations and the audited method runner record security-sensitive operations without coupling the controllers to audit persistence.

## Controller Groups

| Area | Controllers | Primary responsibility |
| --- | --- | --- |
| Agent credentials | `AgentKeyController`, `AgentLogKeyController`, `AgentRegistrationSecretController` | Read, rotate, generate, and list credentials used by agents |
| API identity and account context | `ApiKeyController`, `MeController`, `UserController` | Manage user API keys and expose account information |
| Tenant administration | `InvitationController`, `OrganizationController`, `SSOConfigController` | Manage invitations, organizations, and authentication providers |
| Client and device operations | `DeviceController`, `ForceAgentController`, `OpenFrameClientConfigurationController` | Update device state, trigger agent actions, and retrieve client configuration |
| Content and release metadata | `KnowledgeBaseImageController`, `ReleaseVersionController` | Upload or redirect knowledge-base images and report the release version |
| Operational availability | `HealthController` | Provide a lightweight liveness response |

## Detailed Sub-Module Documentation

- [Agent Credentials](agent_credentials.md) covers agent keys, log keys, and registration secrets.
- [Identity and Tenant Administration](identity_and_tenant_administration.md) covers API keys, current-user context, invitations, organizations, SSO, and users.
- [Device and Agent Operations](device_and_agent_operations.md) covers device state changes, forced agent actions, and client configuration.
- [Content and Operations](content_and_operations.md) covers health, knowledge-base images, and release metadata.

## Request Processing Flow

```mermaid
flowchart TD
    Start["Incoming HTTP Request"] --> Mapping["Spring Request Mapping"]
    Mapping --> Auth["Security Context and Principal"]
    Auth --> Validation["Request Validation and Path Binding"]
    Validation --> Audit["Optional Authorization and Audit Hooks"]
    Audit --> Delegate["Controller Delegates to Service"]
    Delegate --> Result["DTO, Response Entity, or No Content"]
    Result --> Http["HTTP Response"]
```

The exact security policy is configured outside this module. Consequently, an endpoint without a local `@PreAuthorize` annotation should not be interpreted as publicly accessible; gateway and global Spring Security rules may still apply.

## Agent Credentials

### AgentKeyController

`AgentKeyController` is mapped to `/agent/keys/{type}` and is restricted to principals with the `ADMIN` authority. It delegates to `AgentKeyService`:

- `GET /agent/keys/{type}` returns the current key as an `AgentKeyResponse`.
- `POST /agent/keys/{type}/rotate` replaces the selected key and returns the new key with HTTP `201 Created`.

The path variable is converted to `AgentKeyType`, allowing the same controller to serve registration and log key types.

Source: [AgentKeyController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentKeyController.java)

### AgentLogKeyController

`AgentLogKeyController` exposes `GET /agent/log-key`. It obtains the current log key from `AgentLogKeyService` and marks the read with the `AGENT_LOG_KEY_VIEW` audit action.

Source: [AgentLogKeyController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentLogKeyController.java)

### AgentRegistrationSecretController

`AgentRegistrationSecretController` exposes registration-secret lifecycle operations:

| Method | Path | Result |
| --- | --- | --- |
| `GET` | `/agent/registration-secret/active` | Returns the active registration secret |
| `GET` | `/agent/registration-secret` | Lists all registration secrets |
| `POST` | `/agent/registration-secret/generate` | Generates a new secret and returns `201 Created` |

The controller delegates to `AgentRegistrationSecretService` and logs generation requests.

Source: [AgentRegistrationSecretController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentRegistrationSecretController.java)

## API Keys and Current User

### ApiKeyController

`ApiKeyController` manages user-owned API keys under `/api-keys`. It obtains the authenticated `AuthPrincipal`, passes the principal ID to `ApiKeyService`, and records create, update, delete, and regenerate operations using audit actions.

| Method | Path | Behavior |
| --- | --- | --- |
| `GET` | `/api-keys` | Lists keys belonging to the current user |
| `POST` | `/api-keys` | Validates and creates a key, returning `201 Created` |
| `GET` | `/api-keys/{keyId}` | Reads one key for the current user |
| `PUT` | `/api-keys/{keyId}` | Validates and updates key metadata |
| `DELETE` | `/api-keys/{keyId}` | Deletes a key and returns `204 No Content` |
| `POST` | `/api-keys/{keyId}/regenerate` | Rotates the secret and returns the replacement response |

The controller logs identifiers and user IDs, but the secret value is returned through the service response rather than assembled in the controller.

Source: [ApiKeyController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ApiKeyController.java)

### MeController

`MeController` serves `GET /me`. With an authenticated principal it returns authentication status, user identity, roles, tenant ID, display name, email, and the result of `SuperUserResolver.isSuperUser`. If Spring supplies no principal, it explicitly returns HTTP `401 Unauthorized` with a small error object.

Source: [MeController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/MeController.java)

## Tenant Administration

### InvitationController

`InvitationController` delegates invitation creation, pagination, revocation, and renewal to `InvitationService`:

- `POST /invitations` creates an invitation and returns `201 Created`.
- `GET /invitations?page=0&size=20` returns a paginated response.
- `DELETE /invitations/{id}` revokes an invitation and returns `204 No Content`.
- `POST /invitations/{id}/resend` renews an invitation and returns `201 Created`.

Request bodies are validated with Jakarta Validation where applicable.

Source: [InvitationController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/InvitationController.java)

### OrganizationController

`OrganizationController` owns organization mutations under `/organizations`. Read operations are intentionally described as belonging to the external API. The controller validates requests, checks that target organizations exist before update or archive checks, maps domain objects to `OrganizationResponse`, and delegates mutation logic to `OrganizationCommandService`.

| Method | Path | Behavior |
| --- | --- | --- |
| `POST` | `/organizations` | Creates an organization and returns `201 Created` |
| `PUT` | `/organizations/{id}` | Updates an existing organization |
| `GET` | `/organizations/{id}/can-archive` | Checks whether active devices prevent archiving |
| `PATCH` | `/organizations/{id}/status` | Sets `ACTIVE` or `ARCHIVED`, returning `204 No Content` |

Unknown organization IDs are converted to `NotFoundException` with `ORGANIZATION_NOT_FOUND`, preventing a domain bad-argument result from surfacing as an incorrect `400` response.

Source: [OrganizationController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/OrganizationController.java)

### SSOConfigController

`SSOConfigController` manages provider configuration under `/sso`. It distinguishes enabled providers, available provider implementations, provider configuration reads, upserts, toggles, and deletion. Secret reads and configuration changes use audit actions, and password-login configuration is handled as a special OpenFrame provider case.

| Method | Path | Behavior |
| --- | --- | --- |
| `GET` | `/sso/providers` | Lists enabled providers for login components |
| `GET` | `/sso/providers/available` | Lists provider strategies available to administrators |
| `GET` | `/sso/{provider}` | Reads a provider configuration |
| `POST` | `/sso/{provider}` | Creates or upserts provider configuration |
| `PUT` | `/sso/{provider}` | Updates provider configuration |
| `PATCH` | `/sso/{provider}/toggle?enabled={boolean}` | Enables or disables a provider |
| `DELETE` | `/sso/{provider}` | Deletes configuration or toggles password login as appropriate |

`AuditedMethodRunner` centralizes conditional audit behavior, comparison, and result-derived details so the controller does not duplicate audit storage logic.

Source: [SSOConfigController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/SSOConfigController.java)

### UserController

`UserController` provides paginated user listing and individual user operations under `/users`. It supports reading, validated updates, deletion, and ownership transfer. Deleting the current user's own account uses `deleteOwnAccount`; deleting another account uses `deleteUser`. Ownership transfer is explicitly restricted to the `OWNER` authority.

## Device and Agent Operations

### DeviceController

`DeviceController` handles `PATCH /devices/{machineId}`. It validates `UpdateDeviceStatusRequest`, logs the requested transition, delegates to `DeviceService.updateStatusByMachineId`, and returns `204 No Content`. This is an internal status mutation rather than a general device CRUD controller.

Source: [DeviceController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/DeviceController.java)

### ForceAgentController

`ForceAgentController` starts operational actions for clients and tool agents through `Force*Service` implementations. All operations are `POST` requests under `/force`:

- `/force/tool-agent/install` and `/force/tool-agent/install/all`
- `/force/client/update` and `/force/client/update/all`
- `/force/tool-agent/update` and `/force/tool-agent/update/all`
- `/force/client/uninstall`
- `/force/client/feature-flags`
- `/force/tool-agent/reinstall` and `/force/tool-agent/reinstall/all`

The controller adapts reinstall requests into installation requests where necessary, while the services decide how commands are delivered and how results are represented.

Source: [ForceAgentController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ForceAgentController.java)

## Client Configuration and Content

### OpenFrameClientConfigurationController

`GET /openframe-client/configuration` returns `ClientConfigurationResponse` from `OpenFrameClientConfigurationQueryService`. This endpoint keeps client configuration assembly in the service layer and exposes a stable read-only transport contract.

Source: [OpenFrameClientConfigurationController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/OpenFrameClientConfigurationController.java)

### KnowledgeBaseImageController

`KnowledgeBaseImageController` is enabled only when `storage.s3.disabled` is `false`. It supports direct-to-object-storage image uploads and non-expiring application URLs:

1. `POST /knowledge-base/images` validates metadata and asks `KnowledgeBaseImageService` for an image record and signed upload URL.
2. The response contains a permanent application URL, the signed upload URL, and a content-length range header.
3. `GET /knowledge-base/images/{id}` creates a short-lived signed download URL and returns `302 Found` with a private cache duration just below the URL lifetime.

The redirect means markdown can retain the stable application URL while image bytes are served directly by storage.

Source: [KnowledgeBaseImageController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/KnowledgeBaseImageController.java)

## Release and Health Endpoints

### ReleaseVersionController

`GET /release-version` asks `ReleaseVersionQueryService` for the current release. It maps the domain version to `ReleaseVersionResponse`, returns `200 OK` when present, and returns `404 Not Found` when no release version exists.

Source: [ReleaseVersionController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ReleaseVersionController.java)

### HealthController

`GET /health` logs the probe and returns the literal `OK` body with `200 OK`. It has no service or datastore dependency, making it suitable for a lightweight availability check.

Source: [HealthController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/HealthController.java)

## Cross-Cutting Conventions

- **Dependency injection:** Controllers use Lombok `@RequiredArgsConstructor` for constructor injection.
- **Validation:** Mutable request bodies commonly use `@Valid`; Spring binds path and query parameters directly to typed method arguments.
- **Status codes:** Creation methods use `201 Created`, deletions and state-only mutations commonly use `204 No Content`, and optional reads use explicit `404 Not Found` responses.
- **Authentication:** `AuthPrincipal` is injected with `@AuthenticationPrincipal` where user or tenant identity is needed.
- **Authorization:** Local restrictions include `ADMIN` for agent-key rotation and `OWNER` for ownership transfer. Global security remains outside this module.
- **Auditing:** API-key, SSO, and log-key operations use `@Audited` or `AuditedMethodRunner` so sensitive actions remain traceable.
- **Service delegation:** Controllers do not directly access repositories. They delegate to service interfaces that own business rules, persistence, messaging, and external storage integration.

## Maintenance Guidance

When changing an endpoint, update its request DTO, response DTO, service contract, validation behavior, audit action, and gateway route as a coordinated change. Preserve the distinction between internal mutation endpoints in this module and read-oriented or public endpoints implemented by other API modules. For source-level behavior, consult the linked OpenFrame OSS Library file rather than duplicating implementation details in this repository.
