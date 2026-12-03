# Controller

The Controller module is the HTTP boundary for the OpenFrame client service. It exposes agent registration and lifecycle operations, OAuth-style client-token issuance, and retrieval of the agent log key. The implementation is supplied by the `com.openframe.oss:openframe-client-core` library and runs as part of this repository's `openframe-client` service.

The module contains three Spring Web controllers:

- [AgentController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentController.java) handles agent registration, reinstallation, and uninstallation.
- [AgentAuthController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentAuthController.java) issues client access tokens and maps authentication and tenant-state failures to HTTP responses.
- [AgentLogKeyController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentLogKeyController.java) returns the current agent log key.

## Purpose And Scope

The Controller module is intentionally thin. It performs request binding, header and body validation declarations, delegation to application services, and response shaping. Registration, authentication, uninstall behavior, and log-key retrieval remain in the injected services rather than being implemented in the controllers.

The module therefore provides four boundary responsibilities:

1. Accept bootstrap credentials and agent metadata for registration.
2. Accept existing machine credentials for reinstallation and uninstallation.
3. Translate token-service outcomes into stable HTTP status codes and JSON bodies.
4. Expose the log-key retrieval service through a simple read endpoint.

The controllers do not directly access persistence, messaging, or operating-system facilities.

## Architecture Overview

The controllers are hosted by the OpenFrame client application. Each controller delegates to a focused service, which in turn belongs to the broader client-core service layer. The source code is consumed from the OpenFrame OSS Library at version `7.0.11` in this repository's dependency graph.

```mermaid
flowchart LR
    Client["Agent or Client"] --> Gateway["HTTP Entry Point"]
    Gateway --> Auth["AgentAuthController"]
    Gateway --> Agent["AgentController"]
    Gateway --> LogKey["AgentLogKeyController"]
    Auth --> AuthService["AgentAuthService"]
    Agent --> Registration["AgentRegistrationService"]
    Agent --> Uninstall["AgentUninstallService"]
    LogKey --> LogService["AgentLogKeyFetchService"]
    AuthService --> Domain["Client Service Domain"]
    Registration --> Domain
    Uninstall --> Domain
    LogService --> Domain
```

### Runtime Placement

The tenant gateway configuration documents `/sas/**` for the authorization server and `/api/**` for the OpenFrame API service. The Controller module belongs to the separate `openframe-client` service and defines the client-service endpoints shown below. These controller mappings are therefore service-local; the effective externally visible prefix and exposure of `/api/agents/**` depend on the client service's deployment and routing configuration. This page documents the controller mappings themselves.

## Endpoint Surface

### Token Endpoint

`AgentAuthController` is mounted at `/oauth` and exposes:

| Method | Path | Purpose | Success Response |
|---|---|---|---|
| `POST` | `/oauth/token` | Issues a client token using a grant type and optional refresh or client credentials | `200 OK` with `AgentTokenResponse` as JSON |

The required `grant_type` request parameter is always bound. The `refresh_token`, `client_id`, and `client_secret` parameters are optional and are forwarded unchanged to `AgentAuthService`.

The controller logs the supplied client identifier at debug level. It does not log the client secret or refresh token.

### Agent Lifecycle Endpoints

`AgentController` is mounted at `/api/agents` and exposes:

| Method | Path | Required Headers | Body | Purpose |
|---|---|---|---|---|
| `POST` | `/api/agents/register` | `X-Initial-Key` | Validated `AgentRegistrationRequest` | Registers a new agent |
| `POST` | `/api/agents/reinstall` | `X-Initial-Key`, `X-Machine-Id`, `X-Client-Secret` | Validated `AgentRegistrationRequest` | Reinstalls or re-registers an existing machine |
| `POST` | `/api/agents/uninstall` | `X-Machine-Id`, `X-Client-Secret` | None | Uninstalls an agent and returns no content |

The register and reinstall methods return `AgentRegistrationResponse` directly. The uninstall method returns `204 No Content` after `AgentUninstallService` completes successfully.

`@Valid` is applied to both registration request bodies. Missing required headers or invalid request bodies are handled by Spring's request validation and exception-resolution pipeline rather than by method-level controller logic.

### Log-Key Endpoint

`AgentLogKeyController` is mounted at `/agent/log-key` and exposes:

| Method | Path | Purpose | Success Response |
|---|---|---|---|
| `GET` | `/agent/log-key` | Fetches the agent log key | `200 OK` with `AgentKeyResponse` |

The controller has no request parameters. It delegates the operation to `AgentLogKeyFetchService.fetch()`.

## Request And Response Flows

### Agent Registration Flow

```mermaid
sequenceDiagram
    participant Agent as "Agent"
    participant Controller as "AgentController"
    participant Registration as "AgentRegistrationService"
    participant Domain as "Client Service Domain"

    Agent->>Controller: POST /api/agents/register with X-Initial-Key
    Controller->>Controller: Bind and validate AgentRegistrationRequest
    Controller->>Registration: register(initialKey, request)
    Registration->>Domain: Create or configure agent
    Domain-->>Registration: Registration result
    Registration-->>Controller: AgentRegistrationResponse
    Controller-->>Agent: 200 response
```

### Token Issuance Flow

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Controller as "AgentAuthController"
    participant Auth as "AgentAuthService"

    Client->>Controller: POST /oauth/token with grant parameters
    Controller->>Auth: issueClientToken(grantType, refreshToken, clientId, clientSecret)
    Auth-->>Controller: AgentTokenResponse
    Controller-->>Client: 200 JSON token response
```

If the service raises a known exception, the controller converts it as follows:

| Condition | Status | Response Body |
|---|---:|---|
| `MachineDeletedException` | `410 Gone` | JSON object containing `message` |
| `TenantBlockedException` | `403 Forbidden` | JSON object containing `message` |
| `IllegalArgumentException` | `401 Unauthorized` | JSON object containing `message` |
| Any other exception | `400 Bad Request` | `error: server_error` and a generic `error_description` |

Unexpected exceptions are logged at error level with the exception message and stack trace. The response intentionally avoids returning internal exception details.

## Component Responsibilities

### AgentAuthController

`AgentAuthController` owns the `/oauth/token` contract. Its responsibilities are to:

- Bind the OAuth-like form parameters.
- Delegate token issuance to `AgentAuthService`.
- Return `AgentTokenResponse` with `200 OK` on success.
- Distinguish deleted machines, blocked tenants, invalid arguments, and unexpected failures.
- Prevent implementation details from leaking in the generic error response.

The class uses constructor injection through Lombok's `@RequiredArgsConstructor` and is registered as a Spring `@RestController`.

### AgentController

`AgentController` owns the agent lifecycle contract. Its responsibilities are to:

- Require the bootstrap key for registration.
- Require bootstrap and machine credentials for reinstall.
- Require machine credentials for uninstall.
- Apply Bean Validation to registration payloads.
- Delegate registration and reinstall to `AgentRegistrationService`.
- Delegate uninstall to `AgentUninstallService`.
- Return an empty successful response for uninstall.

Header names are centralized as constants in the class: `X-Initial-Key`, `X-Machine-Id`, and `X-Client-Secret`.

### AgentLogKeyController

`AgentLogKeyController` owns the `/agent/log-key` read contract. It delegates to `AgentLogKeyFetchService` and returns the resulting `AgentKeyResponse`. No authentication or error translation is implemented locally, so those concerns are supplied by the service and the surrounding application configuration.

## Error And Validation Behavior

The Controller module has two distinct error-handling styles:

1. **Explicit token error mapping:** `AgentAuthController` catches selected exceptions and creates status-specific response bodies.
2. **Framework and service propagation:** the lifecycle and log-key controllers return service results directly. Header binding, body validation, service exceptions, and cross-cutting security behavior are resolved by Spring configuration or higher-level exception handlers.

This difference is important when changing an endpoint. Adding a new exception catch to the token endpoint changes its public contract, while changing lifecycle error behavior may require inspecting the application's global exception handling rather than this module alone.

## Security Considerations

The controllers handle sensitive bootstrap and machine credentials:

- `X-Initial-Key` is used for initial registration and reinstall.
- `X-Machine-Id` identifies the machine for reinstall and uninstall.
- `X-Client-Secret` authenticates reinstall and uninstall operations.
- `client_secret` and `refresh_token` are accepted by the token endpoint.

The current controller implementation forwards these values to services and does not include secrets in its debug log statement. Callers and operators should still protect transport with the service's configured TLS and gateway security controls.

## Extension Guidance

When adding an endpoint to this module:

1. Keep transport concerns in the controller and domain behavior in a service.
2. Reuse the established base path for the relevant controller.
3. Use explicit request DTOs and `@Valid` for structured input.
4. Avoid logging client secrets, refresh tokens, or other credential material.
5. Define status and response-body behavior for expected service failures.
6. Add or update integration tests in the client service's test modules.
7. Verify gateway and deployment routing separately, because controller mappings alone do not establish the public URL.

## Source And Ownership

All three implementations are upstream library components from `com.openframe.oss:openframe-client-core`:

- [AgentAuthController source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentAuthController.java)
- [AgentController source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentController.java)
- [AgentLogKeyController source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentLogKeyController.java)

The repository consumes the library at pinned version `7.0.11`, while the source links above identify the exact upstream revision represented by the supplied components.
