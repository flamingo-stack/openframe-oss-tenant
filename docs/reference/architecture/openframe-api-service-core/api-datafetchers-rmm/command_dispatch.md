# Command Dispatch

The Command Dispatch module exposes the GraphQL mutation boundary for ad-hoc remote monitoring and management (RMM) command execution. It is implemented by `CommandDataFetcher` in the OpenFrame API service core library and runs as part of this repository's `openframe-api` service.

The resolver accepts validated command-dispatch inputs, obtains the authenticated user's identifier for operations that require it, and delegates execution to `CommandDispatchService`. It does not contain command execution, persistence, transport, or cancellation logic itself.

## Module Location And Ownership

- **Runtime service:** `openframe-api` in OpenFrame OSS Tenant.
- **Library:** `com.openframe.oss:openframe-api-service-core`, pinned by this repository to version `7.0.11`.
- **Source component:** [`CommandDataFetcher.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/CommandDataFetcher.java).
- **GraphQL integration:** Netflix DGS through `@DgsComponent` and `@DgsMutation`.
- **Security integration:** Spring Security's `SecurityContextHolder`, JWT authentication, and the OpenFrame `AuthPrincipal` adapter.

The module belongs to the RMM data-fetcher area of the API service. The provided component is a library implementation assembled into the tenant service rather than a tenant-local source file.

## Responsibilities

The module has four focused responsibilities:

1. Register a GraphQL component with the DGS runtime.
2. Expose mutations for one command, multiple commands, and execution cancellation.
3. Apply Jakarta Bean Validation to incoming mutation arguments.
4. Resolve the current user's OpenFrame identifier from the authenticated JWT before delegating user-scoped operations.

The module deliberately keeps orchestration outside the resolver. `CommandDispatchService` owns the behavior behind each operation, while the resolver provides the API-facing adapter and security context boundary.

## Architecture Overview

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API"]
    Api --> Resolver["CommandDataFetcher"]
    Resolver --> Validation["Jakarta Validation"]
    Resolver --> Security["Spring Security Context"]
    Resolver --> Service["CommandDispatchService"]
    Service --> Dispatch["Command Dispatch Workflow"]
    Dispatch --> Agent["RMM Agent Or Runtime"]
    Service --> Response["DispatchResponse"]
    Response --> Client
```

### Component Roles

| Component | Role | Boundary |
| --- | --- | --- |
| GraphQL client | Starts a command or cancellation request | External API consumer |
| OpenFrame Gateway | Routes API traffic to the API service | Tenant deployment infrastructure |
| `CommandDataFetcher` | Maps GraphQL mutations to service calls | This module |
| Jakarta Validation | Validates `@InputArgument` values marked with `@Valid` | Request validation boundary |
| Spring Security | Supplies the authenticated principal | Security boundary |
| `CommandDispatchService` | Performs dispatch and cancellation use cases | Service layer, not implemented in the provided file |
| `DispatchResponse` | Carries the service result back through GraphQL | API response contract |

## Mutation Operations

The resolver registers three DGS mutations. Their exact GraphQL field names are derived from the Java method names by the DGS convention unless the surrounding schema configuration overrides them.

| Mutation method | Input type | Delegation | User identifier |
| --- | --- | --- | --- |
| `runCommand` | `RunCommandInput` | `commandDispatchService.runCommand(input, getCurrentUserId())` | Resolved from the current JWT |
| `batchRunCommand` | `BatchRunCommandInput` | `commandDispatchService.batchRunCommand(input, getCurrentUserId())` | Resolved from the current JWT |
| `cancelExecution` | `CancelExecutionInput` | `commandDispatchService.cancelExecution(input)` | Not explicitly passed by the resolver |

All three methods return `DispatchResponse`. The resolver does not transform the result, catch service exceptions, or construct a separate response object.

## Request Processing Flow

```mermaid
sequenceDiagram
    participant C as GraphQL Client
    participant G as OpenFrame Gateway
    participant D as DGS Runtime
    participant F as CommandDataFetcher
    participant S as Spring Security
    participant V as CommandDispatchService

    C->>G: Submit command mutation
    G->>D: Forward authenticated GraphQL request
    D->>F: Invoke resolver method
    F->>F: Bind input argument
    F->>F: Validate input with @Valid
    F->>S: Read SecurityContextHolder
    S-->>F: Return JWT principal
    F->>F: Convert JWT to AuthPrincipal
    F->>V: Delegate command operation and user ID
    V-->>F: Return DispatchResponse
    F-->>D: Return response
    D-->>C: Serialize GraphQL response
```

For cancellation, the security lookup is not performed in this resolver method. The cancellation input is passed directly to the service, so any authorization or ownership checks for cancellation must be implemented in the service layer or in the surrounding security configuration.

## Authentication Context

`runCommand` and `batchRunCommand` call `getCurrentUserId()` before entering the service layer. The helper performs the following steps:

1. Reads the current `Authentication` from `SecurityContextHolder`.
2. Treats the authentication principal as a Spring Security `Jwt`.
3. Converts the JWT through `AuthPrincipal.fromJwt(...)`.
4. Returns the identifier exposed by `AuthPrincipal.getId()`.

This design gives the service layer a normalized OpenFrame user identifier instead of making it depend directly on Spring Security's JWT representation.

The implementation assumes that the request has already been authenticated and that the principal is a JWT. Missing authentication, a non-JWT principal, or a JWT that cannot be adapted by `AuthPrincipal` will fail during user-ID resolution. The provided resolver does not define a fallback identity or an anonymous execution path.

## Validation Boundary

Each mutation argument is declared with `@InputArgument` and `@Valid`. The class is also annotated with `@Validated`, enabling method-level validation support when configured by the application.

Validation therefore occurs at the API boundary before the service receives the input. The resolver itself does not document or duplicate the constraints declared on `RunCommandInput`, `BatchRunCommandInput`, or `CancelExecutionInput`; those input classes and the GraphQL schema are the authoritative sources for required fields and value rules.

A validation failure should be treated as a rejected request rather than a dispatch attempt. Because the resolver contains no recovery or translation logic, the application's GraphQL and Spring validation exception handlers determine the final error shape.

## Delegation Contract

The resolver's methods are intentionally thin:

```java
runCommand(input, currentUserId)
batchRunCommand(input, currentUserId)
cancelExecution(input)
```

The service layer is responsible for behavior that is not visible in the provided component, including command routing, execution creation, delivery to an agent, state tracking, persistence, and cancellation semantics. This separation allows the GraphQL API to remain stable while the dispatch workflow evolves independently.

Because the source component does not expose the implementation or interface of `CommandDispatchService`, this document does not assert transport protocols, execution states, retry policies, timeout values, or persistence collections. Those details must be documented from the service and model implementations when they are available.

## Response Handling

All operations return `DispatchResponse` directly. The resolver does not:

- Map service fields to a different DTO.
- Add request metadata.
- Hide or rewrite service errors.
- Poll for command completion.
- Convert an asynchronous dispatch into a synchronous execution result.

Consequently, the meaning of a successful response, including whether it represents acceptance, queuing, or completion, is defined by `DispatchResponse` and `CommandDispatchService` rather than by this module.

## Error And Failure Boundaries

Potential failure points are distributed across the request path:

| Boundary | Possible failure | Owning layer |
| --- | --- | --- |
| GraphQL binding | Input cannot be mapped to the declared input type | DGS and GraphQL schema |
| Bean Validation | Input violates declared constraints | Jakarta Validation |
| Authentication lookup | No authentication or incompatible principal | Spring Security and resolver helper |
| JWT adaptation | Required OpenFrame identity cannot be extracted | `AuthPrincipal` |
| Dispatch invocation | Command cannot be accepted, delivered, or cancelled | `CommandDispatchService` |
| Response serialization | Result cannot be represented by the GraphQL contract | DGS and GraphQL schema |

The resolver does not catch these failures. Centralized application error handling therefore controls the client-visible error response and logging behavior.

## Security Considerations

- Command execution is tied to the authenticated user's OpenFrame identifier for single and batch dispatch.
- The resolver trusts the configured Spring Security context and does not parse raw authorization headers itself.
- Input validation is necessary but is not an authorization mechanism; service-layer authorization must still verify that the caller may act on the requested devices or executions.
- Cancellation receives no explicit user ID from this resolver. Review the cancellation service and authorization configuration before treating cancellation as user-scoped.
- Avoid logging command arguments or JWT contents at this boundary unless sensitive values have been removed or masked. The provided class uses Lombok logging but does not emit request or token data.

## Operational Integration

The module is part of the API path exposed through the tenant deployment. The repository's recorded gateway configuration routes `/api/**` traffic to `openframe-api`; GraphQL mutation requests therefore reach this resolver through the API service rather than invoking the class directly.

At runtime, successful dispatch usually continues beyond the API process into the RMM execution subsystem. The resolver's contract ends after obtaining a `DispatchResponse`; delivery, agent communication, and execution tracking belong to downstream service components.

## Testing Guidance

Tests for this module should verify the resolver boundary without duplicating service implementation tests:

1. A valid `runCommand` input delegates to `runCommand` with the current user's ID.
2. A valid `batchRunCommand` input delegates to `batchRunCommand` with the current user's ID.
3. A valid `cancelExecution` input delegates directly to `cancelExecution`.
4. The resolver returns the exact `DispatchResponse` supplied by the service.
5. An authenticated JWT is converted through `AuthPrincipal` and its OpenFrame ID is passed to user-scoped operations.
6. Invalid input is rejected by validation before service invocation.
7. Missing or incompatible authentication fails rather than silently dispatching as an anonymous user.
8. Service exceptions are propagated to the configured GraphQL error handling path.

Service-level tests should separately cover command authorization, delivery, retries, cancellation state transitions, and persistence because those behaviors are outside the provided fetcher.

## Maintenance Notes

When changing this module, preserve the separation between API adaptation and dispatch orchestration. Changes to mutation inputs should be coordinated with the GraphQL schema and their DTO validation constraints. Changes to identity extraction should be reviewed with the application's Spring Security configuration and `AuthPrincipal` contract.

The source implementation is maintained in the OpenFrame OSS Library. Update the library dependency and verify the assembled `openframe-api` application when adopting a newer implementation, rather than assuming that a tenant-local copy of the resolver is authoritative.
