# Agent Key Services

## Purpose

The Agent Key Services module provides API-service strategies for reading and rotating credentials presented by OpenFrame agents. It places the common key lifecycle behind one provider contract and delegates storage and domain-specific side effects to dedicated services.

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core` and runs in this repository's `openframe-api` service. The module contains strategies for registration keys and log keys.

## Architecture Overview

Every provider exposes a key type, its current response, and a rotation operation. The registration provider delegates to the registration-secret service. The log provider delegates to the log-key service and adds audit metadata to view and rotation operations.

```mermaid
flowchart LR
    Api["OpenFrame API"] --> Provider["Agent Key Provider"]
    Provider --> Registration["Registration Agent Key Provider"]
    Provider --> Log["Log Agent Key Provider"]
    Registration --> Secret["Agent Registration Secret Service"]
    Log --> LogService["Agent Log Key Service"]
    Secret --> RegistrationResponse["Agent Key Response"]
    LogService --> LogResponse["Agent Key Response"]
```

## Core Contract

### Agent Key Provider

`AgentKeyProvider` is the strategy interface for one agent-key type. It defines three operations:

- `type()` identifies the provider's key category.
- `current()` reads the currently active key and returns an `AgentKeyResponse`.
- `rotate()` rotates the key and returns the new `AgentKeyResponse`.

The interface documents an important compatibility rule: after rotation, the new key is the key agents must present, while already registered agents continue to work. The interface itself does not implement persistence or choose a concrete key type.

Source: [AgentKeyProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/AgentKeyProvider.java)

## Provider Implementations

### Registration Agent Key Provider

`RegistrationAgentKeyProvider` handles the registration key, identified by `AgentKeyType.REGISTRATION`. It delegates reads to `AgentRegistrationSecretService.getActiveSecret()` and rotations to `AgentRegistrationSecretService.generateNewSecret()`.

Both service results are `AgentRegistrationSecretResponse` values. The provider converts them to the shared `AgentKeyResponse` shape by copying the key and creation timestamp. Rotation intentionally goes through `AgentRegistrationSecretService`, allowing the existing deactivation behavior and processor hooks to run rather than bypassing the registration-secret lifecycle.

Source: [RegistrationAgentKeyProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/RegistrationAgentKeyProvider.java)

### Log Agent Key Provider

`LogAgentKeyProvider` handles the log key, identified by `AgentKeyType.LOG`. It delegates `current()` to `AgentLogKeyService.current()` and `rotate()` to `AgentLogKeyService.rotate()`.

The provider is a Spring component and uses constructor injection. Its operations are audited separately:

- Viewing the key records `AGENT_LOG_KEY_VIEW`.
- Rotating the key records `AGENT_LOG_KEY_ROTATE` with comparison disabled.

The implementation's documented rotation behavior is that the newest key is current, so the logs gateway stops accepting the previous key after rotation.

Source: [LogAgentKeyProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/agentkey/LogAgentKeyProvider.java)

## Read Flow

A read operation selects the provider for a key category, calls `current()`, and returns the shared response type. The provider does not duplicate key retrieval logic; it forwards the request to the service responsible for that key's lifecycle.

```mermaid
sequenceDiagram
    participant API as "OpenFrame API"
    participant Provider as "Key Provider"
    participant Service as "Key Lifecycle Service"
    API->>Provider: current()
    Provider->>Service: Read active key
    Service-->>Provider: Key and creation time
    Provider-->>API: AgentKeyResponse
```

For log keys, the read is additionally recorded with the `AGENT_LOG_KEY_VIEW` audit action. The supplied implementation does not show an equivalent audit annotation on registration-key reads.

## Rotation Flow

Rotation should be performed through the provider rather than directly against a backing service. This preserves the lifecycle behavior of the selected key type.

```mermaid
flowchart TD
    Start["Rotation requested"] --> Select["Select provider by key type"]
    Select --> RegistrationCheck{{"Registration key?"}}
    RegistrationCheck -->|"yes"| GenerateSecret["Generate new registration secret"]
    RegistrationCheck -->|"no"| RotateLog["Rotate log key"]
    GenerateSecret --> Convert["Convert to Agent Key Response"]
    RotateLog --> Audit["Record log rotation audit event"]
    Audit --> Convert
    Convert --> Result["Return new current key"]
```

### Registration Rotation Semantics

`generateNewSecret()` is the authoritative rotation path. The provider converts the returned registration-secret response and preserves its key and creation timestamp. The provider's source documentation states that the old key is deactivated and processor hooks still run through this service path.

### Log Rotation Semantics

`AgentLogKeyService.rotate()` is the authoritative rotation path. The newest key becomes current, and the provider records `AGENT_LOG_KEY_ROTATE`. The annotation sets `compare = false`, which indicates that the audit operation should not use comparison behavior for this rotation.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `AgentKeyProvider` | Defines the common type, read, and rotation contract. |
| `RegistrationAgentKeyProvider` | Adapts registration-secret operations to the common agent-key response. |
| `LogAgentKeyProvider` | Adapts log-key operations and applies log-key audit actions. |
| `AgentRegistrationSecretService` | Owns registration-secret retrieval and generation, including its documented lifecycle hooks. |
| `AgentLogKeyService` | Owns log-key retrieval and rotation. |
| `AgentKeyResponse` | Shared response returned by the providers. |

## Integration and Operational Considerations

- Treat `rotate()` as a lifecycle operation, not a simple value replacement. The concrete service must remain responsible for deactivation, gateway acceptance rules, and processor hooks.
- Consumers should select a provider by its `type()` value instead of depending on implementation class names.
- A rotation changes which key is current. Callers should distribute or configure the returned key according to the consuming agent workflow.
- Log-key reads and rotations have explicit audit actions. These events are part of the security and operational trace for log credential management.
- The provider implementations are Spring components, so they are discovered and constructed through the application's dependency-injection container.

## Source and Ownership

All three module components are defined in the OpenFrame OSS Library at versioned source locations. This repository consumes that library code through the API service; the source links above point to the exact library revision represented by the provided component definitions.
