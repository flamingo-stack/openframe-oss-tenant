# Api Agentkey Services

## Purpose

The Api Agentkey Services module provides the service-layer strategies used by the OpenFrame API to read and rotate agent authentication keys. It is part of the `openframe-api-service-core` library from OpenFrame OSS Library and runs in this repository's `openframe/services/openframe-api` service.

The module presents a common provider contract for two distinct key types:

- **Registration keys** are used when an agent initially registers.
- **Log keys** are used by agents when sending logs to the logs gateway.

The module keeps those workflows behind a small strategy interface while allowing each key type to preserve its own lifecycle, persistence, auditing, and processor behavior.

## Module Location And Provenance

The implementation is supplied by the pinned Maven dependency `com.openframe.oss:openframe-api-service-core:7.0.11`. The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey).

The three documented components are:

| Component | Responsibility |
| --- | --- |
| `AgentKeyProvider` | Defines the common key type, read, and rotation operations. |
| `LogAgentKeyProvider` | Adapts `AgentLogKeyService` for current-key lookup and log-key rotation. |
| `RegistrationAgentKeyProvider` | Adapts `AgentRegistrationSecretService` for active registration-secret lookup and replacement. |

## Architecture Overview

The module follows a strategy-and-adapter design. Consumers can select a provider by its `AgentKeyType` without knowing whether the underlying implementation uses the log-key service or the registration-secret service.

```mermaid
flowchart LR
    ApiConsumer["API Consumer"] --> ProviderContract["AgentKeyProvider"]
    ProviderContract --> LogProvider["LogAgentKeyProvider"]
    ProviderContract --> RegistrationProvider["RegistrationAgentKeyProvider"]
    LogProvider --> LogService["AgentLogKeyService"]
    RegistrationProvider --> SecretService["AgentRegistrationSecretService"]
    LogService --> LogResponse["AgentKeyResponse"]
    SecretService --> RegistrationResponse["AgentRegistrationSecretResponse"]
    RegistrationResponse --> ResponseMapper["Response Mapping"]
    ResponseMapper --> LogResponse
```

`AgentKeyProvider` is the stable boundary. The concrete providers are Spring components and use constructor injection through Lombok's `@RequiredArgsConstructor`.

## Provider Contract

`AgentKeyProvider` defines three operations:

- `type()` identifies the provider as `LOG` or `REGISTRATION` through `AgentKeyType`.
- `current()` returns the currently usable key as an `AgentKeyResponse`.
- `rotate()` changes the active key according to the semantics of the underlying service and returns the new key response.

The interface documents an important compatibility rule: after rotation, the new key is the key that new agents must present, while already registered agents continue to work. The concrete providers refine that rule according to their respective key stores.

## Log Agent Key Provider

`LogAgentKeyProvider` implements the `LOG` strategy and delegates both operations to `AgentLogKeyService`.

### Current Key

The `current()` operation calls `logKeyService.current()`. It is annotated with the `AGENT_LOG_KEY_VIEW` audit action, so reading the log key is recorded by the application's auditing infrastructure.

### Rotation

The `rotate()` operation calls `logKeyService.rotate()`. It is annotated with `AGENT_LOG_KEY_ROTATE` and disables audit comparison with `compare = false`, which is appropriate for a rotation operation that produces a new secret rather than comparing ordinary entity changes.

The implementation's documented key semantics are specific to the logs gateway: the newest key is current, and rotating the key causes the gateway to stop accepting the previous key.

```mermaid
sequenceDiagram
    participant Consumer as "API Consumer"
    participant Provider as "LogAgentKeyProvider"
    participant Service as "AgentLogKeyService"
    participant Audit as "Audit Infrastructure"

    Consumer->>Provider: current or rotate
    Provider->>Audit: Record view or rotation action
    Provider->>Service: Delegate operation
    Service-->>Provider: AgentKeyResponse
    Provider-->>Consumer: AgentKeyResponse
```

## Registration Agent Key Provider

`RegistrationAgentKeyProvider` implements the `REGISTRATION` strategy and delegates lifecycle operations to `AgentRegistrationSecretService`.

### Current Key

The `current()` operation reads the active registration secret through `secretService.getActiveSecret()`.

### Rotation

The `rotate()` operation calls `secretService.generateNewSecret()`. Delegating rotation through the registration-secret service is significant because it deactivates the old key and preserves the service's processor hooks. The provider does not bypass that lifecycle by manipulating the secret directly.

The underlying service returns `AgentRegistrationSecretResponse`. The provider maps it to the common `AgentKeyResponse` representation by copying:

- `secret.getKey()` into the response key
- `secret.getCreatedAt()` into the response creation timestamp

```mermaid
flowchart TD
    RegistrationRequest["Registration Key Request"] --> RegistrationProvider["RegistrationAgentKeyProvider"]
    RegistrationProvider --> SecretService["AgentRegistrationSecretService"]
    SecretService --> ActiveSecret["Active Registration Secret"]
    SecretService --> NewSecret["Generated Registration Secret"]
    ActiveSecret --> Mapper["toResponse"]
    NewSecret --> Mapper
    Mapper --> AgentResponse["AgentKeyResponse"]
```

## Key Rotation Semantics

Although both providers expose the same `rotate()` operation, rotation is intentionally delegated to different domain services:

| Key type | Delegate | Rotation behavior | Additional behavior |
| --- | --- | --- | --- |
| `LOG` | `AgentLogKeyService` | Creates or selects the newest log key. | The logs gateway stops accepting the previous key. The operation is audited. |
| `REGISTRATION` | `AgentRegistrationSecretService` | Generates a new registration secret. | The old key is deactivated and registration-secret processor hooks continue to run. |

This separation prevents the API layer from assuming that all agent keys have identical storage or invalidation rules.

## Request And Response Flow

A typical read or rotation flow is:

1. An API-level consumer selects the provider associated with the requested `AgentKeyType`.
2. The consumer calls `current()` or `rotate()` through the `AgentKeyProvider` contract.
3. The concrete provider delegates to its domain service.
4. The domain service applies key storage and lifecycle rules.
5. The provider returns the result as `AgentKeyResponse`.
6. For log-key operations, auditing records the read or rotation action.
7. For registration-key rotation, the registration-secret service performs deactivation and processor integration before the response is returned.

```mermaid
flowchart TD
    Start["Key Operation"] --> Select["Select Provider By Type"]
    Select --> Decision{{"Log Or Registration?"}}
    Decision -->|"LOG"| LogPath["LogAgentKeyProvider"]
    Decision -->|"REGISTRATION"| RegistrationPath["RegistrationAgentKeyProvider"]
    LogPath --> LogDelegate["AgentLogKeyService"]
    RegistrationPath --> RegistrationDelegate["AgentRegistrationSecretService"]
    LogDelegate --> Result["AgentKeyResponse"]
    RegistrationDelegate --> Result
    Result --> End["Return Key Response"]
```

## Integration Boundaries

### Spring Integration

Both concrete providers are annotated with `@Component`, making them available for Spring dependency injection. Constructor injection is generated by Lombok's `@RequiredArgsConstructor`.

### Domain-Service Integration

The module deliberately depends on domain-oriented services rather than persistence classes:

- `AgentLogKeyService` owns log-key retrieval and rotation.
- `AgentRegistrationSecretService` owns registration-secret retrieval, replacement, deactivation, and processor hooks.

This keeps key policy in the appropriate service and leaves the provider responsible for adapting it to the API-facing strategy contract.

### Audit Integration

Only `LogAgentKeyProvider` declares auditing at this layer. Viewing and rotating log keys use the `AGENT_LOG_KEY_VIEW` and `AGENT_LOG_KEY_ROTATE` actions respectively. Registration-key auditing, if applicable, is owned by the registration-secret service or its surrounding application configuration rather than declared in this provider.

## Operational Considerations

- Treat every returned `AgentKeyResponse` as sensitive data. Callers should avoid logging the key value.
- A log-key rotation has an immediate acceptance consequence for the logs gateway because the prior key is no longer accepted.
- A registration-key rotation must continue through `AgentRegistrationSecretService` so old-key deactivation and processor hooks are not skipped.
- Consumers should use `type()` rather than concrete-class checks when selecting a provider.
- The provider layer does not define persistence, retry, transport, or secret-redaction behavior; those concerns belong to the delegated services and the API application's surrounding configuration.

## Source Components

The source files for this module are in the OpenFrame OSS Library:

- [`AgentKeyProvider.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/AgentKeyProvider.java)
- [`LogAgentKeyProvider.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/LogAgentKeyProvider.java)
- [`RegistrationAgentKeyProvider.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/RegistrationAgentKeyProvider.java)
