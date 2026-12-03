# Agent Tool Lifecycle Listeners

## Overview

The Agent Tool Lifecycle Listeners module connects asynchronous agent and tool lifecycle events to the OpenFrame client’s local state-management services. It is implemented in the `openframe-client-core` library and runs as part of this repository’s `openframe-client` service.

The module handles four event paths:

- Machine-scoped installed-agent notifications.
- User-scoped installed-agent notifications.
- Machine-scoped tool-connection notifications.
- Completion events for tool uninstall deliveries.

The first three paths consume and acknowledge messages from NATS JetStream. The uninstall path observes an in-process `DeliveryDoneEvent` and reconciles local tool support records after a tool uninstall delivery completes.

## Responsibilities

The listeners provide the transport-facing portion of lifecycle processing. They do not implement the underlying persistence or reconciliation rules. Instead, each listener performs the following work:

1. Receives a NATS or Spring application event.
2. Extracts the machine or user identity from the event metadata.
3. Deserializes NATS payloads into the appropriate lifecycle message model.
4. Delegates the state change to a service supplied by `openframe-client-core`.
5. Acknowledges successfully processed NATS messages, or leaves failed messages unacknowledged for redelivery.

The component boundaries are deliberately narrow: NATS listeners own subscription and acknowledgement behavior, while the injected services own domain processing.

## Position in the Client

The module is a child of `openframe-client-core-java` under its `core-listeners` area. At runtime, Spring discovers the listener classes as components and supplies their dependencies through constructors. The surrounding OpenFrame client supplies the NATS connection, JSON mapper, identity extractors, and lifecycle services.

```mermaid
flowchart LR
    Client["OpenFrame Client Service"] --> ListenerGroup["Agent Tool Lifecycle Listeners"]
    ListenerGroup --> Nats["NATS JetStream"]
    ListenerGroup --> Events["Spring Application Events"]
    ListenerGroup --> AgentServices["Installed Agent Services"]
    ListenerGroup --> ConnectionService["Tool Connection Service"]
    ListenerGroup --> Reconciler["Tool OS Support Reconciler"]
    Nats --> ListenerGroup
    Events --> ListenerGroup
```

The implementation source is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core`. The four source files are available at the pinned library revision:

- [InstalledAgentListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/InstalledAgentListener.java)
- [ToolConnectionListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ToolConnectionListener.java)
- [ToolUninstallDoneListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ToolUninstallDoneListener.java)
- [UserInstalledAgentListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/UserInstalledAgentListener.java)

## Component Inventory

| Component | Input | Identity Source | Delegated Operation | Completion Behavior |
| --- | --- | --- | --- | --- |
| `InstalledAgentListener` | `machine.*.installed-agent` | `NatsTopicMachineIdExtractor` | `InstalledAgentService.addInstalledAgent` | Acknowledges after processing; failed messages remain unacknowledged |
| `UserInstalledAgentListener` | `user.*.installed-agent` | `NatsTopicUserIdExtractor` | `UserInstalledAgentService.upsertInstalledAgent` | Acknowledges after processing; failed messages remain unacknowledged |
| `ToolConnectionListener` | `machine.*.tool-connection` | `NatsTopicMachineIdExtractor` | `ToolConnectionService.addToolConnection` | Acknowledges after processing; failed messages remain unacknowledged |
| `ToolUninstallDoneListener` | `DeliveryDoneEvent` | Event `machineId()` and `targetId()` | `ToolOsSupportReconciler.completeUninstall` | No NATS acknowledgement; logs reconciliation failures |

## NATS JetStream Listeners

### Shared Processing Pattern

`InstalledAgentListener`, `UserInstalledAgentListener`, and `ToolConnectionListener` extend `AbstractJetStreamPushListener`. Each listener supplies stream, subject, consumer, delivery group, and delivery subject values through protected methods. The base listener therefore owns the common push-consumer integration while each concrete class defines its event contract and domain delegate.

```mermaid
sequenceDiagram
    participant Publisher as Event Publisher
    participant JetStream as NATS JetStream
    participant Listener as Lifecycle Listener
    participant Mapper as Object Mapper
    participant Service as Domain Service

    Publisher->>JetStream: Publish lifecycle payload
    JetStream->>Listener: Deliver message
    Listener->>Listener: Read subject and UTF-8 payload
    Listener->>Mapper: Deserialize payload
    Mapper-->>Listener: Lifecycle message
    Listener->>Service: Apply machine or user state change
    Service-->>Listener: Return successfully
    Listener->>JetStream: Acknowledge message
```

For any exception during identity extraction, deserialization, metadata access, service processing, or acknowledgement preparation, the listeners log the failure and do not acknowledge the message. This allows JetStream delivery policy to redeliver it. The listener source explicitly describes this as leaving the message unacknowledged for potential redelivery.

### Machine Installed-Agent Processing

`InstalledAgentListener` consumes the `INSTALLED_AGENTS` stream with the subject `machine.*.installed-agent`. It uses the consumer `installed-agent-processor-v1`, delivery group `installed-agent`, and delivery subject `machine.installed-agent.delivery`.

The listener extracts a machine ID from the subject and deserializes the payload as `InstalledAgentMessage`. It passes the message’s `agentType`, `version`, and retry state to `InstalledAgentService.addInstalledAgent`.

The retry state is derived from the JetStream delivery count. The listener calls `isLastAttempt(deliveredCount)` and supplies that Boolean to the service. This gives the service visibility into whether the current delivery is the final configured attempt, without making the listener decide how the operation should be persisted.

```mermaid
flowchart TD
    MachineAgent["Machine Installed-Agent Message"] --> Subject["Extract Machine ID From Subject"]
    Subject --> Decode["Deserialize InstalledAgentMessage"]
    Decode --> Attempt["Read Delivery Count"]
    Attempt --> Process["Call addInstalledAgent"]
    Process --> Ack["Acknowledge Message"]
    Decode --> Failure["Log Error And Leave Unacknowledged"]
    Process --> Failure
```

### User Installed-Agent Processing

`UserInstalledAgentListener` consumes the same `INSTALLED_AGENTS` stream, but its subject is `user.*.installed-agent`. It uses the consumer `user-installed-agent-processor-v1`, delivery group `user-installed-agent`, and delivery subject `user.installed-agent.delivery`.

The listener extracts a user ID with `NatsTopicUserIdExtractor` and deserializes the payload as `UserInstalledAgentMessage`. It forwards the `agentType` and `version` to `UserInstalledAgentService.upsertInstalledAgent`.

Unlike the machine-scoped installed-agent listener, the supplied implementation does not calculate or pass a last-attempt flag. It acknowledges after the upsert returns successfully and leaves the message unacknowledged when processing fails.

### Tool Connection Processing

`ToolConnectionListener` consumes the `TOOL_CONNECTIONS` stream with the subject `machine.*.tool-connection`. Its active consumer is `tool-connection-processor-v2`, with delivery group `tool-connection` and delivery subject `machine.tool-connection.delivery`.

The `v2` consumer name is intentional. The source comment explains that a new consumer was introduced because the previous consumer did not have a delivery group and could not be updated safely in existing environments. The previous consumer is deprecated.

The listener extracts a machine ID, deserializes `ToolConnectionMessage`, reads `toolType` and `agentToolId`, and invokes `ToolConnectionService.addToolConnection`. As with machine installed-agent processing, it derives a last-attempt flag from the JetStream delivery count and passes it to the service.

```mermaid
flowchart LR
    ConnectionMessage["Tool Connection Message"] --> ConnectionSubject["Extract Machine ID"]
    ConnectionSubject --> ConnectionDecode["Deserialize ToolConnectionMessage"]
    ConnectionDecode --> ConnectionAttempt["Calculate Last Attempt"]
    ConnectionAttempt --> ConnectionService["Call addToolConnection"]
    ConnectionService --> ConnectionAck["Acknowledge Message"]
    ConnectionDecode -.-> ConnectionRetry["Log And Redeliver"]
    ConnectionService -.-> ConnectionRetry
```

## Tool Uninstall Completion

`ToolUninstallDoneListener` is a Spring `@EventListener`, not a NATS JetStream push listener. It receives `DeliveryDoneEvent` notifications and filters them by `DeliveryType.TOOL_UNINSTALL`.

For a matching event:

- `event.machineId()` identifies the machine.
- `event.targetId()` identifies the tool agent.
- `ToolOsSupportReconciler.completeUninstall(machineId, toolAgentId)` removes or reconciles the records associated with the completed uninstall.

Events for every other delivery type are ignored immediately. If reconciliation throws an exception, the listener logs the machine and tool identifiers. There is no message acknowledgement or retry mechanism implemented in this class; any retry behavior must therefore be provided by the event publisher or by the injected reconciliation service.

```mermaid
flowchart TD
    DeliveryEvent["DeliveryDoneEvent"] --> TypeCheck{{"Tool Uninstall?"}}
    TypeCheck -->|"No"| Ignore["Ignore Event"]
    TypeCheck -->|"Yes"| ReadIds["Read Machine And Tool IDs"]
    ReadIds --> Reconcile["Call completeUninstall"]
    Reconcile --> Complete["Log Completion"]
    Reconcile -.-> ReconcileFailure["Log Reconciliation Error"]
```

## Message and Identity Contracts

### Subject-Derived Identity

The machine and user NATS subjects use a wildcard segment for the identity:

| Subject Pattern | Extracted Identity |
| --- | --- |
| `machine.*.installed-agent` | Machine ID |
| `user.*.installed-agent` | User ID |
| `machine.*.tool-connection` | Machine ID |

The listeners do not parse the subject themselves. They delegate extraction to `NatsTopicMachineIdExtractor` or `NatsTopicUserIdExtractor`, keeping subject parsing consistent with the rest of the client.

### Payload Fields Used

| Payload Type | Fields Read By Listener |
| --- | --- |
| `InstalledAgentMessage` | `agentType`, `version` |
| `UserInstalledAgentMessage` | `agentType`, `version` |
| `ToolConnectionMessage` | `toolType`, `agentToolId` |

Payload bytes are decoded as UTF-8 before deserialization with the injected Jackson `ObjectMapper`.

## Error Handling And Delivery Semantics

The NATS listeners use acknowledgement as the success boundary:

1. Decode the message and extract its identity.
2. Execute the delegated service operation.
3. Call `message.ack()` only after the operation completes.
4. If an exception occurs, log the payload and leave the message unacknowledged.

This ordering prevents a message from being acknowledged before the local lifecycle operation has run. It also means that malformed payloads, invalid subjects, dependency failures, and service exceptions all follow the same redelivery-oriented path.

The source logs the full payload when an unexpected error occurs. Operators should consider the sensitivity of lifecycle payloads when configuring log collection and retention.

## Dependency Relationships

The module depends on the following categories of collaborators:

- **Messaging:** NATS `Connection`, NATS `Message`, and `AbstractJetStreamPushListener`.
- **Serialization:** Jackson `ObjectMapper`.
- **Identity extraction:** Machine and user subject extractors.
- **Domain services:** Installed-agent, user-installed-agent, and tool-connection services.
- **Tool reconciliation:** `ToolOsSupportReconciler` for completed uninstall deliveries.
- **Event contracts:** `DeliveryDoneEvent` and `DeliveryType`.

The listener classes are adapters. They should remain lightweight and should not absorb persistence, retry policy, or OS-support reconciliation logic that belongs to the injected services.

## Operational Considerations

### Consumer Configuration

The stream and consumer values are part of the listener contract. Changes to a stream name, subject, delivery group, or consumer name can affect existing deployments and message ownership. In particular, the tool-connection consumer uses a versioned name to support migration from an older consumer configuration.

### Redelivery Diagnosis

Repeated deliveries should be investigated through:

- Listener error logs containing the serialized payload.
- The delivery count reported by JetStream metadata.
- The relevant delegated service logs.
- The validity of the identity-bearing subject.
- The availability of the NATS connection and downstream persistence dependencies.

A message that cannot be deserialized or whose subject cannot be interpreted will continue through the unacknowledged path until the surrounding JetStream policy handles it.

### Logging Levels

Machine and user installed-agent paths log normal processing and acknowledgement at `INFO`. Tool connection processing uses `DEBUG` for normal processing and acknowledgement. All four listeners log failures at `ERROR`. This difference should be considered when creating dashboards or troubleshooting filters.

## Extension Guidance

A new NATS lifecycle listener should follow the established pattern:

1. Extend `AbstractJetStreamPushListener`.
2. Provide the NATS connection explicitly to the superclass.
3. Define stable stream, subject, consumer, delivery group, and delivery subject values.
4. Inject an identity extractor appropriate to the subject.
5. Decode UTF-8 payload bytes with the shared object mapper.
6. Delegate domain work to a service rather than implementing persistence in the listener.
7. Acknowledge only after successful processing.
8. Leave failures unacknowledged so the configured delivery policy can redeliver them.

A new Spring event listener should filter unrelated event types before doing work, use event-provided identifiers, and document how failures are expected to be retried because an in-process event handler does not have NATS acknowledgement semantics.

## Summary

The Agent Tool Lifecycle Listeners module is the event-ingress layer for agent installation, user agent installation, tool connection, and tool uninstall completion. Three listeners provide durable NATS JetStream processing with explicit acknowledgement and redelivery behavior. The fourth listens for completed uninstall delivery events and invokes local OS-support reconciliation. Together, they translate external lifecycle notifications into narrowly scoped calls to the OpenFrame client’s domain services while keeping transport concerns separate from state-management logic.
