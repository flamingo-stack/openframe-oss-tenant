# Controller

The Controller module is the HTTP entry point for the OpenFrame client service. It exposes the client-facing endpoints used to obtain agent tokens, register or reinstall agents, uninstall agents, and retrieve the log-shipping key. The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core` and is run by this repository's `openframe-client` service.

The module contains three Spring MVC controllers:

- `AgentAuthController` handles OAuth-style client token issuance.
- `AgentController` handles agent registration, reinstallation, and uninstallation.
- `AgentLogKeyController` returns the agent log key used by the client logging flow.

Source implementations are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller).

## Architecture Overview

The controllers are deliberately thin adapters. They translate HTTP parameters, headers, and request bodies into service calls, then translate service results and selected exceptions into HTTP responses. Business rules remain in the injected services rather than in the web layer.

```mermaid
flowchart LR
    Client["OpenFrame Client or Installer"] --> Gateway["Client Service HTTP Layer"]
    Gateway --> Auth["AgentAuthController"]
    Gateway --> Agent["AgentController"]
    Gateway --> LogKey["AgentLogKeyController"]
    Auth --> AuthService["AgentAuthService"]
    Agent --> Registration["AgentRegistrationService"]
    Agent --> Uninstall["AgentUninstallService"]
    LogKey --> KeyService["AgentLogKeyFetchService"]
    AuthService --> AuthResult["Token Response or Error"]
    Registration --> RegistrationResult["Registration Response"]
    Uninstall --> UninstallResult["No Content"]
    KeyService --> KeyResult["Agent Key Response"]
```

## Request and Response Flow

A request reaches one of the controller mappings through the client service. Spring MVC performs parameter binding and request-body validation before the controller invokes its service dependency. Successful service results are serialized as JSON where the controller returns an object; the uninstall operation explicitly returns an empty `204 No Content` response.

```mermaid
sequenceDiagram
    participant Client as "Client or Installer"
    participant Controller as "Controller Layer"
    participant Service as "Application Service"
    participant Result as "HTTP Response"

    Client->>Controller: Send request with headers, parameters, or JSON body
    Controller->>Service: Invoke validated operation
    Service-->>Controller: Return domain response or throw exception
    Controller->>Result: Map result to HTTP status and body
    Result-->>Client: Return JSON, empty response, or error
```

## Endpoint Surface

| Controller | Method | Route | Inputs | Successful response |
| --- | --- | --- | --- | --- |
| `AgentAuthController` | `POST` | `/oauth/token` | Required `grant_type`; optional `refresh_token`, `client_id`, and `client_secret` request parameters | `200 OK` with an `AgentTokenResponse` |
| `AgentController` | `POST` | `/api/agents/register` | `X-Initial-Key` header and validated `AgentRegistrationRequest` body | `200 OK` with an `AgentRegistrationResponse` |
| `AgentController` | `POST` | `/api/agents/reinstall` | `X-Initial-Key`, `X-Machine-Id`, and `X-Client-Secret` headers plus a validated registration request | `200 OK` with an `AgentRegistrationResponse` |
| `AgentController` | `POST` | `/api/agents/uninstall` | `X-Machine-Id` and `X-Client-Secret` headers | `204 No Content` |
| `AgentLogKeyController` | `GET` | `/agent/log-key` | No request parameters | `200 OK` with an `AgentKeyResponse` |

## Authentication and Token Issuance

`AgentAuthController` is mapped beneath `/oauth` and exposes `POST /oauth/token`. It accepts the OAuth-style `grant_type` parameter and forwards the optional refresh and client credentials to `AgentAuthService.issueClientToken`.

The controller uses explicit status mappings so callers can distinguish lifecycle and authorization failures:

| Condition | Status | Body |
| --- | --- | --- |
| Token issued successfully | `200 OK` | Serialized `AgentTokenResponse` |
| Machine was deleted | `410 Gone` | Object containing `message` |
| Tenant is blocked | `403 Forbidden` | Object containing `message` |
| Invalid token request or credentials represented by `IllegalArgumentException` | `401 Unauthorized` | Object containing `message` |
| Unexpected processing failure | `400 Bad Request` | `error: server_error` and a generic `error_description` |

The unexpected-error response intentionally avoids exposing the underlying exception. The exception is logged server-side with the request context, while the client receives a stable generic error contract.

## Agent Lifecycle Operations

`AgentController` is mapped beneath `/api/agents`. It coordinates the agent lifecycle without implementing registration policy itself.

### Registration

`POST /api/agents/register` requires the `X-Initial-Key` header and a validated `AgentRegistrationRequest`. The request is passed to `AgentRegistrationService.register`, which returns an `AgentRegistrationResponse` describing the newly registered agent.

### Reinstallation

`POST /api/agents/reinstall` requires the initial key, machine identity, and existing client secret:

- `X-Initial-Key` identifies the authorization context used for registration.
- `X-Machine-Id` identifies the machine being reinstalled.
- `X-Client-Secret` authenticates the existing client installation.

The validated request is passed to `AgentRegistrationService.reinstall` with all three credentials and registration details.

### Uninstallation

`POST /api/agents/uninstall` requires `X-Machine-Id` and `X-Client-Secret`. `AgentUninstallService.uninstall` performs the operation, after which the controller returns `204 No Content`. No response body is produced for a successful uninstall.

## Log-Key Retrieval

`AgentLogKeyController` exposes `GET /agent/log-key`. It delegates to `AgentLogKeyFetchService.fetch` and returns the resulting `AgentKeyResponse`. This endpoint keeps log-key acquisition separate from token issuance and agent lifecycle operations, allowing the logging subsystem to obtain its credential through a focused contract.

## Validation and Dependency Boundaries

The Controller module has the following boundary responsibilities:

- Spring MVC maps routes and binds request parameters, headers, and bodies.
- Jakarta Bean Validation applies to registration request bodies through `@Valid`.
- Constructor injection, generated by Lombok's `@RequiredArgsConstructor`, supplies service dependencies.
- Service classes perform authentication, registration, uninstallation, and key-fetching decisions.
- Response serialization is handled by Spring's HTTP message conversion layer.

The controllers do not directly access persistence, messaging, operating-system integrations, or external RMM systems. Those concerns are hidden behind the injected services and their downstream dependencies.

## Security Considerations

The endpoint contracts carry credentials in different parts of the request according to their operation:

- Token issuance accepts client credentials as request parameters when supplied.
- Registration uses the initial key in `X-Initial-Key`.
- Reinstallation and uninstallation use machine identity and client secret headers.
- Log-key retrieval has no explicit controller-level parameter or header requirement in the provided implementation; deployment-level security and service-level authorization should therefore be reviewed when exposing this route.

Sensitive values should not be placed in ordinary request logs. `AgentAuthController` logs the client identifier at debug level, while token issuance failures are logged with the exception server-side. Production logging configuration should ensure that debug logs and exception messages do not disclose credentials or tokens.

## Component Responsibilities

### AgentAuthController

`AgentAuthController` is the OAuth-facing adapter. It validates the presence of the required grant type through Spring request binding, delegates token issuance, and converts known machine, tenant, and argument failures into stable HTTP responses.

Source: [AgentAuthController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentAuthController.java)

### AgentController

`AgentController` is the agent lifecycle adapter. It exposes registration, reinstallation, and uninstallation routes and forwards the supplied credentials and validated request model to the appropriate service.

Source: [AgentController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentController.java)

### AgentLogKeyController

`AgentLogKeyController` is the logging credential adapter. It exposes a single read operation and returns the `AgentKeyResponse` supplied by `AgentLogKeyFetchService`.

Source: [AgentLogKeyController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/controller/AgentLogKeyController.java)

## Operational Notes

- The controllers are part of the client service assembled from `com.openframe.oss:openframe-client-core` version `7.0.11`.
- Route availability depends on the `openframe-client` service being deployed and configured with its service-layer dependencies.
- Request validation failures for `@Valid` registration bodies are handled by the surrounding Spring application configuration; no custom validation response handler is defined in the provided controller code.
- Token endpoint failures are intentionally more granular than the lifecycle endpoints because `AgentAuthController` explicitly maps known exceptions.
- The source files are owned by the upstream OpenFrame OSS Library, so changes to controller behavior should be coordinated with that artifact rather than treated as tenant-local implementation.
