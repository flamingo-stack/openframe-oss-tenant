# Agent Credentials

The Agent Credentials module exposes the OpenFrame API endpoints used to read, rotate, and generate credentials associated with agents. It is implemented by three Spring MVC controllers in the `com.openframe.api.controller` package of the `com.openframe.oss:openframe-api-service-core` library. In this repository, that library is consumed by the OpenFrame API service.

The module covers two related credential families:

- **Agent keys**, including the tenant registration key and log key. These are accessed through `AgentKeyController` and `AgentLogKeyController`.
- **Agent registration secrets**, which can be viewed as active or historical secrets and can be regenerated through `AgentRegistrationSecretController`.

The controllers are intentionally thin. They map HTTP requests to service methods, apply the controller-level security and audit annotations that are visible in the source, and return service-layer response objects.

## Scope and Source

The implementation comes from OpenFrame OSS Library version `7.0.11`, consumed by the OpenFrame OSS Tenant service. The source files are:

- [`AgentKeyController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentKeyController.java)
- [`AgentLogKeyController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentLogKeyController.java)
- [`AgentRegistrationSecretController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/AgentRegistrationSecretController.java)

The supplied controller code does not include service implementations, response DTO definitions, persistence details, exception mappings, or the broader Spring Security configuration. Those behaviors should therefore be treated as service- or application-level concerns rather than inferred from this module.

## Architecture Overview

The module follows a controller-to-service boundary. Spring resolves an HTTP request to one of the controllers, the controller delegates to the corresponding credential service, and the service returns a response object that Spring serializes to the HTTP response.

```mermaid
flowchart LR
    Caller["Authorized API caller"] --> Router["Spring MVC routing"]
    Router --> KeyController["AgentKeyController"]
    Router --> LogController["AgentLogKeyController"]
    Router --> SecretController["AgentRegistrationSecretController"]
    KeyController --> KeyService["AgentKeyService"]
    LogController --> LogService["AgentLogKeyService"]
    SecretController --> SecretService["AgentRegistrationSecretService"]
    KeyService --> KeyResponse["AgentKeyResponse"]
    LogService --> KeyResponse
    SecretService --> SecretResponse["AgentRegistrationSecretResponse"]
```

### Component Responsibilities

| Component | Responsibility | Service dependency | Response type |
| --- | --- | --- | --- |
| `AgentKeyController` | Reads or rotates a tenant agent key selected by a path variable | `AgentKeyService` | `AgentKeyResponse` |
| `AgentLogKeyController` | Reads the current agent log key | `AgentLogKeyService` | `AgentKeyResponse` |
| `AgentRegistrationSecretController` | Reads the active secret, lists secrets, or generates a new secret | `AgentRegistrationSecretService` | `AgentRegistrationSecretResponse` or a list of those responses |

All three controllers use Lombok `@RequiredArgsConstructor`, so their service dependencies are constructor-injected. No credential generation or persistence logic is present in the controllers themselves.

## API Surface

The routes below are taken directly from the controller mappings. The effective external URL may also include a service-level context path or gateway prefix, which is outside the supplied controller code.

### Agent Key Operations

`AgentKeyController` is mapped to `/agent/keys/{type}` and is protected with `@PreAuthorize("hasAuthority('ADMIN')")` at the controller class level. Both operations therefore require the `ADMIN` authority before the service method is invoked.

| Method | Path | Success status | Operation |
| --- | --- | --- | --- |
| `GET` | `/agent/keys/{type}` | Default `200 OK` | Returns the current key for the requested `AgentKeyType` |
| `POST` | `/agent/keys/{type}/rotate` | `201 Created` | Rotates the requested key and returns the replacement |

The controller documentation identifies the supported conceptual key paths as the registration key (`initialKey`) and the log key (`logKey`). The actual path variable is typed as `AgentKeyType`, so accepted values and invalid-value handling are defined by that enum and the surrounding Spring conversion configuration.

### Agent Log Key Operation

`AgentLogKeyController` is mapped to `/agent/log-key`.

| Method | Path | Success status | Operation |
| --- | --- | --- | --- |
| `GET` | `/agent/log-key` | Default `200 OK` | Returns the current log key |

The operation is annotated with `@Audited(action = AGENT_LOG_KEY_VIEW)`, which marks log-key reads for the audit mechanism. Unlike `AgentKeyController`, this controller does not declare a local `@PreAuthorize` annotation in the supplied source. Whether access is restricted by global security configuration, route configuration, or service-layer checks is not shown here and must not be inferred from this controller alone.

### Agent Registration Secret Operations

`AgentRegistrationSecretController` is mapped to `/agent/registration-secret`.

| Method | Path | Success status | Operation |
| --- | --- | --- | --- |
| `GET` | `/agent/registration-secret/active` | Default `200 OK` | Returns the active registration secret |
| `GET` | `/agent/registration-secret` | Default `200 OK` | Returns all registration secrets |
| `POST` | `/agent/registration-secret/generate` | `201 Created` | Generates and returns a new registration secret |

The controller logs an informational message when generation is requested. The supplied code does not show an audit annotation or controller-level authorization annotation for these endpoints.

## Request Processing Flows

### Reading or Rotating an Agent Key

```mermaid
sequenceDiagram
    participant Caller as API caller
    participant Spring as Spring MVC
    participant Controller as AgentKeyController
    participant Service as AgentKeyService
    Caller->>Spring: GET or POST /agent/keys/{type}
    Spring->>Controller: Resolve AgentKeyType and invoke handler
    Controller->>Service: current(type) or rotate(type)
    Service-->>Controller: AgentKeyResponse
    Controller-->>Spring: Response object
    Spring-->>Caller: JSON response
```

For rotation, the `POST` handler explicitly sets the response status to `201 Created`. The current-key handler does not set a status annotation, so it uses Spring's normal successful response status.

### Reading the Log Key

```mermaid
sequenceDiagram
    participant Caller as API caller
    participant Spring as Spring MVC
    participant Controller as AgentLogKeyController
    participant Service as AgentLogKeyService
    participant Audit as Audit interceptor
    Caller->>Spring: GET /agent/log-key
    Spring->>Controller: Invoke getLogKey()
    Controller->>Audit: Apply AGENT_LOG_KEY_VIEW audit metadata
    Controller->>Service: current()
    Service-->>Controller: AgentKeyResponse
    Controller-->>Spring: Response object
    Spring-->>Caller: JSON response
```

The audit annotation supplies metadata to the application audit infrastructure. The supplied controller does not show where the audit record is stored or whether auditing occurs before or after the service call.

### Listing or Generating Registration Secrets

```mermaid
flowchart TD
    Request["Registration-secret request"] --> Route["Spring route resolution"]
    Route --> Active["GET active"]
    Route --> All["GET all"]
    Route --> Generate["POST generate"]
    Active --> ActiveService["getActiveSecret()"]
    All --> AllService["getAllSecrets()"]
    Generate --> GenerateService["generateNewSecret()"]
    Generate --> Log["Informational generation log"]
    ActiveService --> Response["Registration-secret response"]
    AllService --> ResponseList["List of registration-secret responses"]
    GenerateService --> Response
```

## Credential Lifecycle Semantics

The visible API distinguishes retrieval from replacement or creation:

1. A current agent key is read with `GET /agent/keys/{type}`.
2. A selected agent key is replaced with `POST /agent/keys/{type}/rotate`.
3. The current log key has a dedicated read endpoint, `GET /agent/log-key`.
4. The active registration secret is read with `GET /agent/registration-secret/active`.
5. All registration secrets can be requested with `GET /agent/registration-secret`.
6. A new registration secret is created with `POST /agent/registration-secret/generate`.

The controllers return credential response objects directly. They do not redact fields, transform the response, compare versions, or invalidate previously issued credentials in controller code. Those policies belong to the delegated services and their dependencies.

## Security and Audit Considerations

- `AgentKeyController` requires the `ADMIN` authority through `@PreAuthorize` for both reading and rotating keys.
- `AgentLogKeyController` marks reads with the `AGENT_LOG_KEY_VIEW` audit action.
- `AgentRegistrationSecretController` has no visible controller-level authorization or audit annotation in the supplied source. Application-wide security and audit configuration should be reviewed before exposing these routes.
- The endpoints return credential-bearing response objects. Callers and operators should protect transport, access logs, traces, browser history, and client-side storage so secrets are not unintentionally disclosed.
- Rotation and generation are state-changing operations. Clients should avoid automatic retries unless the service contract defines idempotency or provides a way to determine whether the first request succeeded.
- The source does not document caching behavior. Credential responses should not be cached by intermediaries unless the security policy explicitly permits it.

## Error and Validation Boundaries

The controllers provide no explicit exception handling. In particular, the supplied code does not define behavior for:

- An unsupported `AgentKeyType` path value.
- Missing or unauthenticated credentials.
- Callers without the `ADMIN` authority.
- Service-layer failures during lookup, rotation, listing, or generation.
- Empty registration-secret histories.
- Persistence or audit failures.

These cases are expected to be handled by Spring conversion, Spring Security, service implementations, repository behavior, and application-wide exception handlers. API consumers should use the service's standardized error contract rather than relying on controller-local behavior.

## Integration With the OpenFrame Client

The OpenFrame client is a separate consumer area in the broader OpenFrame OSS Tenant dependency graph. The client-side registration and authentication components use the platform's agent credential concepts, while this module provides the API boundary for managing those credentials. The supplied controller files do not establish direct Java calls from this module to client components, so the runtime connection should be understood as an HTTP/API interaction mediated by the deployed OpenFrame API service.

At deployment level, the tenant's gateway configuration routes `/api/**` traffic to the OpenFrame API service. The exact public URL for these controller paths depends on that gateway configuration and any additional ingress or context-path settings. This document therefore records controller-relative paths rather than inventing a public URL.

## Operational Guidance

### Reading a Credential

Use the endpoint that matches the credential family and treat the returned response as sensitive. For agent keys, select the appropriate `AgentKeyType`; for registration secrets, use the active endpoint when only the currently active secret is needed.

### Rotating or Generating a Credential

Use the agent-key rotation endpoint for an existing key type and the registration-secret generation endpoint to create a new registration secret. Record the returned `201 Created` response only in approved secure operational systems. Coordinate rotation with agents that still depend on the previous credential, because the supplied controller code does not describe overlap or grace-period behavior.

### Auditing Access

Log-key reads are explicitly associated with `AGENT_LOG_KEY_VIEW`. For the other operations, consult the service and application audit configuration before assuming that reads, rotations, or generations are audited.

## Design Summary

Agent Credentials is a deliberately narrow API-controller module:

- It exposes three credential-management controller classes.
- It delegates all credential state and business decisions to specialized services.
- It enforces an explicit `ADMIN` authority at the agent-key controller boundary.
- It marks log-key reads for auditing.
- It uses `200 OK` for normal reads and `201 Created` for key rotation and registration-secret generation.
- It leaves persistence, secret format, response fields, error mapping, global authorization, and rotation invalidation policy to the surrounding OpenFrame services.
