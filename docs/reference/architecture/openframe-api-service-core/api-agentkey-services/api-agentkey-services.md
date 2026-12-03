# Api Agentkey Services

## Purpose

The Api Agentkey Services module provides a strategy-based abstraction for viewing and rotating the two agent credentials exposed by the OpenFrame API service:

- **Registration agent key**: the initial credential used while an agent registers.
- **Log agent key**: the credential agents present to the logs gateway.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's `openframe/services/openframe-api` application. The dependency is pinned in the repository ecosystem to `com.openframe.oss:openframe-api-service-core` version `7.0.11`.

The module deliberately separates API-facing key operations from the underlying key services. Each credential type implements the same `AgentKeyProvider` contract, allowing a coordinating API layer to select a provider by key type without coupling that layer to credential-specific storage or lifecycle behavior.

## Source And Ownership

The documented classes are supplied by the OpenFrame OSS Library rather than defined in this repository:

- [`AgentKeyProvider`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/AgentKeyProvider.java)
- [`LogAgentKeyProvider`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/LogAgentKeyProvider.java)
- [`RegistrationAgentKeyProvider`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/RegistrationAgentKeyProvider.java)

The source files are Spring components where applicable and use constructor injection through Lombok's `@RequiredArgsConstructor`.

## Architecture Overview

```mermaid
flowchart LR
    ApiLayer["API Layer"] --> ProviderContract["AgentKeyProvider"]
    ProviderContract --> LogProvider["LogAgentKeyProvider"]
    ProviderContract --> RegistrationProvider["RegistrationAgentKeyProvider"]
    LogProvider --> LogService["AgentLogKeyService"]
    RegistrationProvider --> SecretService["AgentRegistrationSecretService"]
    LogService --> LogResponse["AgentKeyResponse"]
    SecretService --> RegistrationResponse["AgentRegistrationSecretResponse"]
    RegistrationResponse --> ResponseMapper["Response Mapping"]
    ResponseMapper --> RegistrationKeyResponse["AgentKeyResponse"]
```

`AgentKeyProvider` is the stable boundary. The concrete providers translate the common `current()` and `rotate()` operations into the domain service appropriate for each credential type.

## Provider Contract

### AgentKeyProvider

`AgentKeyProvider` defines the behavior required for one agent-key type:

- `type()` identifies the credential category.
- `current()` returns the currently active key and its creation time.
- `rotate()` creates or selects the next key and returns it in the common response format.

The contract documents an important compatibility rule: after rotation, the new key is the key agents must present, while agents that are already registered continue to work. The interface itself does not implement storage, authentication, persistence, or rotation policy. Those responsibilities remain with the injected domain services.

The shared response type is `AgentKeyResponse`, supplied by the OpenFrame core agent-key functionality. It gives both providers a consistent API-facing result shape.

## Log Agent Key Flow

### LogAgentKeyProvider

`LogAgentKeyProvider` implements the `LOG` strategy and delegates directly to `AgentLogKeyService`.

#### Current Key

`current()` calls `logKeyService.current()` and is annotated with the `AGENT_LOG_KEY_VIEW` audit action. Reading the key is therefore an auditable operation at the API service boundary.

#### Rotation

`rotate()` calls `logKeyService.rotate()` and is annotated with `AGENT_LOG_KEY_ROTATE`. The annotation sets `compare = false`, which indicates that rotation should be audited as an action without comparing the returned values as an ordinary before-and-after change.

The provider's source documentation states that the newest log key is the current key. Rotation adds a new key, after which the logs gateway stops accepting the previous key. The provider does not reproduce that policy; it delegates the operation to `AgentLogKeyService`.

```mermaid
sequenceDiagram
    participant Api as "API Layer"
    participant Provider as "LogAgentKeyProvider"
    participant Service as "AgentLogKeyService"
    participant Audit as "Audit Interceptor"

    Api->>Provider: current()
    Provider->>Audit: Record AGENT_LOG_KEY_VIEW
    Provider->>Service: current()
    Service-->>Provider: AgentKeyResponse
    Provider-->>Api: AgentKeyResponse
    Api->>Provider: rotate()
    Provider->>Audit: Record AGENT_LOG_KEY_ROTATE
    Provider->>Service: rotate()
    Service-->>Provider: New AgentKeyResponse
    Provider-->>Api: New AgentKeyResponse
```

## Registration Agent Key Flow

### RegistrationAgentKeyProvider

`RegistrationAgentKeyProvider` implements the `REGISTRATION` strategy and delegates to `AgentRegistrationSecretService`.

#### Current Key

`current()` obtains the active registration secret through `secretService.getActiveSecret()`. The result is an `AgentRegistrationSecretResponse`, which is converted to the shared `AgentKeyResponse` format.

#### Rotation

`rotate()` calls `secretService.generateNewSecret()` and maps the generated secret to `AgentKeyResponse`. Using the registration-secret service for rotation is significant: the provider's source documentation states that the old key is deactivated and processor hooks continue to run through this service path.

#### Response Mapping

The provider maps:

- `secret.getKey()` to the response key.
- `secret.getCreatedAt()` to the response creation timestamp.

This keeps the registration-secret DTO private to the registration service while exposing the same common response type used by the log-key provider.

```mermaid
flowchart TD
    Start["Registration Key Operation"] --> Decision{{"Current or Rotate?"}}
    Decision -->|"Current"| Active["getActiveSecret()"]
    Decision -->|"Rotate"| Generate["generateNewSecret()"]
    Active --> Secret["AgentRegistrationSecretResponse"]
    Generate --> Secret
    Secret --> Map["Map key and createdAt"]
    Map --> Result["AgentKeyResponse"]
```

## Responsibilities And Boundaries

| Component | Responsibility | Delegated dependency | Key behavior |
| --- | --- | --- | --- |
| `AgentKeyProvider` | Defines the common key strategy contract | None | Identifies a type and supports read and rotation operations |
| `LogAgentKeyProvider` | Adapts log-key operations to the API service contract | `AgentLogKeyService` | Audits reads and rotations, and uses the `LOG` type |
| `RegistrationAgentKeyProvider` | Adapts registration-secret operations to the API service contract | `AgentRegistrationSecretService` | Uses the active secret and preserves registration-secret lifecycle hooks |
| `AgentKeyResponse` | Common response representation | OpenFrame core agent-key functionality | Carries the key and creation time |

The providers do not perform the following work themselves:

- They do not persist keys.
- They do not validate presented credentials.
- They do not implement authorization checks in the shown classes.
- They do not expose HTTP routes directly.
- They do not define the storage or retention rules of the delegated services.

Those concerns belong to the surrounding API layer, audit infrastructure, core agent-key services, and registration-secret services.

## Runtime Integration

The module is part of the API service assembled by this repository. At runtime, Spring discovers the two concrete providers as components. A higher-level API service can inject one or more `AgentKeyProvider` implementations, inspect `type()`, and dispatch the operation to the provider for the requested credential category.

The available component set establishes these integration points:

1. The API layer requests a current key or rotation through the provider contract.
2. Spring supplies `LogAgentKeyProvider` or `RegistrationAgentKeyProvider`.
3. The selected provider delegates to its domain service.
4. The domain service returns a domain response or a shared `AgentKeyResponse`.
5. The provider returns the common response to the API layer.
6. Log-key operations additionally pass through audit annotations for view and rotation events.

Because the concrete source is supplied by the OpenFrame OSS Library, changes to provider behavior should be evaluated against the pinned library version and the corresponding API-service integration in this repository.

## Operational Considerations

### Key Rotation

Rotation is not interchangeable between the two strategies:

- **Log key rotation** makes the newest key current and causes the logs gateway to stop accepting the previous key, according to the provider documentation.
- **Registration key rotation** goes through `AgentRegistrationSecretService`, which deactivates the old registration key and preserves processor hooks.

Callers should therefore select the provider based on the credential's lifecycle semantics rather than treating all key rotations as identical.

### Auditing

Only the log-key provider shows explicit audit annotations in the supplied components:

- `AGENT_LOG_KEY_VIEW` for reading the current log key.
- `AGENT_LOG_KEY_ROTATE` for rotating the log key.

No audit annotation is shown on the registration provider. This does not establish that registration operations are unaudited elsewhere; it only describes the behavior visible in the provided source components.

### Compatibility

The `AgentKeyProvider` contract states that already registered agents continue to work after rotation. The concrete services own the implementation of that compatibility behavior. Consumers should use the returned current key for new presentations and should not assume that every old key remains valid for every credential type.

## Extension Guidance

To add another agent-key category, implement `AgentKeyProvider` and provide:

1. A distinct `AgentKeyType` value.
2. A domain service that owns the credential's persistence and lifecycle rules.
3. `current()` and `rotate()` delegation methods.
4. Conversion to `AgentKeyResponse` when the domain service returns a specialized DTO.
5. Audit annotations when the operation requires API-level audit events.
6. Spring component registration if the provider is to be discovered through dependency injection.

The provider should remain an adapter. Credential storage, validation, rotation semantics, and side effects should remain in the injected domain service.

## Summary

Api Agentkey Services is a small adapter layer with a deliberately narrow contract. `AgentKeyProvider` standardizes key selection, retrieval, and rotation. `LogAgentKeyProvider` connects that contract to log-key management and explicit audit events. `RegistrationAgentKeyProvider` connects it to registration-secret management while preserving the secret service's deactivation and processor behavior. Together, the providers give the API service a consistent way to manage different agent credentials without collapsing their distinct operational semantics.
