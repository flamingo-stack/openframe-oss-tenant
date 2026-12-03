# Controller

The Controller module is the HTTP boundary for the OpenFrame client service. It exposes endpoints for agent authentication, agent lifecycle operations, and log-key retrieval, then delegates business behavior to application services supplied by the `openframe-client-core` library.

The deployed OpenFrame client service assembles this module from `com.openframe.oss:openframe-client-core` version `7.0.11`. The controller classes are implemented in the OpenFrame OSS Library rather than in this repository. Their source is linked below at the exact library revision used by the component inventory.

## Responsibilities

The Controller module has three responsibilities:

- Issue client access tokens through the OAuth-compatible token endpoint.
- Register, reinstall, and uninstall agents through lifecycle endpoints.
- Retrieve the agent log key through a dedicated read endpoint.

Controllers intentionally remain thin. They validate transport-level input, select the HTTP response status, and delegate domain work to services such as `AgentAuthService`, `AgentRegistrationService`, `AgentUninstallService`, and `AgentLogKeyFetchService`.

## Architecture Overview

```mermaid
flowchart TD
    Client["OpenFrame Client or Agent"] --> Gateway["OpenFrame Gateway"]
    Gateway --> AuthController["Agent Auth Controller"]
    Gateway --> AgentControllerNode["Agent Controller"]
    Gateway --> LogKeyController["Agent Log Key Controller"]
    AuthController --> AuthService["Agent Auth Service"]
    AgentControllerNode --> RegistrationService["Agent Registration Service"]
    AgentControllerNode --> UninstallService["Agent Uninstall Service"]
    LogKeyController --> LogKeyService["Agent Log Key Fetch Service"]
    AuthService --> AuthResponse["Agent Token Response"]
    RegistrationService --> RegistrationResponse["Agent Registration Response"]
    LogKeyService --> LogKeyResponse["Agent Key Response"]
```

The gateway routes requests to the client service. Within that service, each controller maps a resource-oriented HTTP surface to a focused application service. Response DTOs are returned directly where the operation succeeds; error responses are selected at the authentication boundary for known token and tenant states.

## Endpoint Surface

| Controller | Method | Path | Purpose | Successful response |
|---|---|---|---|---|
| Agent Auth Controller | `POST` | `/oauth/token` | Issue a client token using grant and client credentials | `200 OK` with `AgentTokenResponse` |
| Agent Controller | `POST` | `/api/agents/register` | Register a new agent | `200 OK` with `AgentRegistrationResponse` |
| Agent Controller | `POST` | `/api/agents/reinstall` | Reinstall or re-associate an existing agent | `200 OK` with `AgentRegistrationResponse` |
| Agent Controller | `POST` | `/api/agents/uninstall` | Remove an agent association | `204 No Content` |
| Agent Log Key Controller | `GET` | `/agent/log-key` | Fetch the agent log key | `200 OK` with `AgentKeyResponse` |

The effective externally visible paths may also include a gateway prefix or deployment-specific host configuration. The paths listed here are the controller-level Spring mappings shown by the source code.

## Agent Authentication Controller

Source: [AgentAuthController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentAuthController.java)

`AgentAuthController` is a Spring REST controller rooted at `/oauth`. Its `POST /token` operation accepts OAuth-style request parameters:

- `grant_type`, required.
- `refresh_token`, optional.
- `client_id`, optional.
- `client_secret`, optional.

The controller logs the requested client identifier at debug level and delegates token issuance to `AgentAuthService.issueClientToken(...)`. It produces JSON and returns the service-produced `AgentTokenResponse` on success.

### Authentication Response Mapping

```mermaid
flowchart TD
    TokenRequest["POST /oauth/token"] --> TokenService["Issue client token"]
    TokenService --> Success["Token issued"]
    TokenService --> Deleted["Machine deleted"]
    TokenService --> Blocked["Tenant blocked"]
    TokenService --> Invalid["Invalid argument"]
    TokenService --> Unexpected["Unexpected failure"]
    Success --> Ok["200 OK with token response"]
    Deleted --> Gone["410 GONE with message"]
    Blocked --> Forbidden["403 FORBIDDEN with message"]
    Invalid --> Unauthorized["401 with message"]
    Unexpected --> BadRequest["400 with server error description"]
```

Known failures are translated as follows:

| Condition | Status | Body |
|---|---:|---|
| `MachineDeletedException` | `410 Gone` | Object containing `message` |
| `TenantBlockedException` | `403 Forbidden` | Object containing `message` |
| `IllegalArgumentException` | `401 Unauthorized` | Object containing `message` |
| Any other exception | `400 Bad Request` | `error=server_error` and a generic `error_description` |

Unexpected failures are logged with the exception and a generic response is returned, preventing internal exception details from reaching the caller. The implementation uses `ResponseEntity<?>` because the successful token DTO and the error maps have different shapes.

## Agent Controller

Source: [AgentController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentController.java)

`AgentController` is rooted at `/api/agents` and coordinates agent lifecycle operations. Request bodies are annotated with `@Valid`, so Jakarta Bean Validation is applied before the registration service receives the request.

### Register

`POST /api/agents/register` requires the `X-Initial-Key` header and an `AgentRegistrationRequest` body. The controller delegates to `AgentRegistrationService.register(initialKey, request)` and returns the resulting `AgentRegistrationResponse`.

This operation is intended for initial enrollment. The initial key provides the bootstrap credential, while the request body carries the agent registration data.

### Reinstall

`POST /api/agents/reinstall` requires three headers:

- `X-Initial-Key`
- `X-Machine-Id`
- `X-Client-Secret`

It also accepts a validated `AgentRegistrationRequest`. The controller delegates to `AgentRegistrationService.reinstall(initialKey, machineId, clientSecret, request)`. Supplying both the machine identity and client secret allows the service layer to distinguish reinstallation from first-time registration and to authorize the existing machine.

### Uninstall

`POST /api/agents/uninstall` requires `X-Machine-Id` and `X-Client-Secret`. It delegates to `AgentUninstallService.uninstall(machineId, clientSecret)` and returns an empty `204 No Content` response after the service completes.

The controller does not construct a response body for uninstall. Validation, authorization, persistence, and any domain-specific failure behavior remain in `AgentUninstallService` and the surrounding exception handling configuration.

## Agent Log Key Controller

Source: [AgentLogKeyController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentLogKeyController.java)

`AgentLogKeyController` is rooted at `/agent/log-key` and exposes `GET /`. It delegates to `AgentLogKeyFetchService.fetch()` and returns the resulting `AgentKeyResponse`.

The endpoint has no request parameters or request body. Authentication and authorization are therefore expected to be provided by the service security configuration or the request security chain rather than by explicit controller arguments.

## Request Flow

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Gateway as "Gateway"
    participant Controller as "Controller"
    participant Service as "Application Service"
    participant Store as "Domain and Data Services"

    Caller->>Gateway: Send HTTP request
    Gateway->>Controller: Route by path and method
    Controller->>Controller: Bind headers, parameters, and body
    Controller->>Service: Delegate validated operation
    Service->>Store: Authenticate, persist, or retrieve data
    Store-->>Service: Return domain result
    Service-->>Controller: Return response DTO or raise exception
    Controller-->>Gateway: Build HTTP response
    Gateway-->>Caller: Return status and JSON or empty body
```

## Validation And Error Boundaries

The controllers establish the transport boundary but do not contain domain rules:

- Spring MVC binds request parameters, headers, and JSON bodies.
- `@Valid` is applied to agent registration and reinstall request bodies.
- Authentication-specific known exceptions are converted to explicit HTTP statuses by `AgentAuthController`.
- Agent lifecycle and log-key failures are allowed to propagate to the service application's common exception and security handling unless the surrounding application configures a more specific handler.
- The token controller intentionally uses a generic response for unexpected failures and logs the underlying exception server-side.

## Security Considerations

The endpoint contracts carry credentials in headers or request parameters. Deployments should therefore use TLS and avoid exposing request logs containing secrets. In particular:

- Treat `X-Initial-Key` and `X-Client-Secret` as sensitive credentials.
- Avoid enabling request-body or header logging at a level that would disclose authentication material.
- Protect `/oauth/token`, `/api/agents/*`, and `/agent/log-key` with the service's configured authentication and authorization chain.
- Preserve the distinction between `410`, `403`, and `401` responses because clients may use those statuses to decide whether to stop, reauthorize, or retry.

## Runtime And Dependency Context

This module is part of the `openframe-client` service published and assembled by OpenFrame OSS Tenant. The controller implementation comes from the pinned `com.openframe.oss:openframe-client-core:7.0.11` library. The service's broader runtime also uses the tenant's shared configuration, gateway routing, and supporting messaging and data services, but those concerns are outside the controller classes themselves.

The relevant application-level path is:

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> ClientService["openframe-client service"]
    ClientService --> Library["openframe-client-core 7.0.11"]
    Library --> Controllers["Controller module"]
    Controllers --> Services["Agent authentication and lifecycle services"]
    Services --> Runtime["Configured security, data, and messaging runtime"]
```

## Maintenance Guidance

When changing this module:

1. Preserve the public path and HTTP method unless all clients and gateway routes are updated together.
2. Keep controller methods focused on binding, validation, delegation, and response mapping.
3. Add or update request and response DTO validation in the DTO and service layers rather than duplicating domain rules in controllers.
4. Review security implications whenever a header, request parameter, or response body changes.
5. Keep error payloads stable for clients that depend on `message`, `error`, or `error_description` fields.
6. Update the corresponding source documentation in the OpenFrame OSS Library when the implementation changes, because this repository consumes the controller through the pinned library artifact.

## Summary

The Controller module provides the OpenFrame client service's narrow HTTP API for token issuance, agent enrollment and removal, and log-key retrieval. `AgentAuthController` owns explicit token error mapping, `AgentController` exposes validated agent lifecycle commands, and `AgentLogKeyController` provides a small read endpoint. Business behavior remains in injected services, allowing the HTTP boundary to stay predictable and straightforward to integrate with the gateway and agent clients.
