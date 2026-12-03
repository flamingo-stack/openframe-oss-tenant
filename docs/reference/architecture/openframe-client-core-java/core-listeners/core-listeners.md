# Core Listeners

## Overview

The Core Listeners module is the event-ingestion boundary for the OpenFrame client service. It receives machine, user, agent, tool, and delivery events, converts serialized payloads into domain messages, extracts identifiers from NATS subjects, and delegates state changes to application services.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library at version `7.0.11` and runs in this repository's `openframe-client` service. The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).

The module contains nine listeners:

- Connectivity and liveness: `ClientConnectionListener` and `MachineHeartbeatListener`.
- Machine inventory: `MachineHostnameListener`, `MachineOsInfoListener`, and `MachineTimezoneListener`.
- Agent and tool state: `InstalledAgentListener`, `UserInstalledAgentListener`, `ToolConnectionListener`, and `ToolUninstallDoneListener`.

## Architecture Overview

Most listeners are Spring components backed by NATS. JetStream listeners extend `AbstractJetStreamPushListener`, which supplies the subscription lifecycle and delivery configuration. The two connection consumers are Spring `Consumer<String>` beans, the heartbeat listener uses a NATS dispatcher, and the uninstall listener consumes an in-process `DeliveryDoneEvent`.

```mermaid
flowchart LR
    Agent["OpenFrame Agent"] --> Nats["NATS and JetStream"]
    Nats --> Subjects["Machine and User Subjects"]
    Subjects --> Listeners["Core Listeners"]
    Listeners --> Json["ObjectMapper Deserialization"]
    Json --> Services["Client Domain Services"]
    Services --> State["Machine, Agent, and Tool State"]
    Delivery["DeliveryDoneEvent"] --> Uninstall["ToolUninstallDoneListener"]
    Uninstall --> Reconcile["Tool OS Support Reconciler"]
```

## Listener Responsibilities

| Listener | Input | Main action | Acknowledgement or failure behavior |
| --- | --- | --- | --- |
| `ClientConnectionListener` | Connection and disconnection string payloads | Marks a machine online or offline using the event timestamp | Wraps parsing and service failures in `NatsException` |
| `MachineHeartbeatListener` | `machine.*.heartbeat` | Records a service-side heartbeat timestamp and updates machine liveness | Logs callback failures; drains its dispatcher during shutdown |
| `InstalledAgentListener` | `machine.*.installed-agent` | Adds an installed agent for a machine | Acknowledges successful processing; leaves failures for redelivery |
| `MachineHostnameListener` | `machine.*.hostname` | Updates the machine hostname | Acknowledges valid updates and blank values; leaves processing failures unacknowledged |
| `MachineOsInfoListener` | Machine OS information subject | Updates OS version and build | Acknowledges malformed or incomplete messages as non-retryable; leaves service failures for redelivery |
| `MachineTimezoneListener` | `machine.*.timezone` | Updates the machine timezone | Acknowledges valid or blank-value messages; leaves failures unacknowledged |
| `ToolConnectionListener` | `machine.*.tool-connection` | Records a connected tool and its agent tool identifier | Acknowledges successful processing; leaves failures for redelivery |
| `ToolUninstallDoneListener` | `DeliveryDoneEvent` | Removes or reconciles records after a tool uninstall completes | Ignores other delivery types and logs reconciliation failures |
| `UserInstalledAgentListener` | `user.*.installed-agent` | Upserts an installed agent for a user | Acknowledges successful processing; leaves failures for redelivery |

## Event Flow

```mermaid
sequenceDiagram
    participant Agent as "OpenFrame Agent"
    participant NATS as "NATS or JetStream"
    participant Listener as "Core Listener"
    participant Service as "Domain Service"
    participant Store as "Persistent State"

    Agent->>NATS: Publish event
    NATS->>Listener: Deliver payload and subject
    Listener->>Listener: Extract identifier and deserialize JSON
    Listener->>Service: Apply machine, agent, or tool update
    Service->>Store: Persist state
    Store-->>Service: Confirm update
    Service-->>Listener: Return success
    Listener-->>NATS: Acknowledge message
```

## Delivery Semantics

### JetStream Processing

The JetStream listeners use subject-derived identifiers and explicit consumer metadata. Successful processing calls `message.ack()`. Most exceptions intentionally leave the message unacknowledged so JetStream can redeliver it. Blank fields and, for OS information, malformed payloads are treated as non-retryable input and acknowledged after logging.

`InstalledAgentListener` and `ToolConnectionListener` also inspect the delivery count and pass a `lastAttempt` indicator to their services. This allows downstream services to distinguish ordinary retries from the final delivery attempt.

### Dispatcher Processing

`MachineHeartbeatListener` creates a NATS dispatcher after `ApplicationReadyEvent`, subscribes to `machine.*.heartbeat`, and generates the event timestamp at receipt time. During bean destruction it drains the dispatcher for up to five seconds, allowing in-flight callbacks to finish.

### Spring Event Processing

`ToolUninstallDoneListener` is not a NATS consumer. It observes `DeliveryDoneEvent`, filters for `DeliveryType.TOOL_UNINSTALL`, and calls the reconciliation service with the machine and tool agent identifiers from the event.

## Submodule Guides

The listener responsibilities are divided into focused guides:

- [Connectivity Listeners](connectivity_listeners.md) covers online, offline, and heartbeat events.
- [Machine Inventory Listeners](machine_inventory_listeners.md) covers hostname, OS, and timezone updates.
- [Agent and Tool Lifecycle Listeners](agent_tool_lifecycle_listeners.md) covers installed-agent, tool-connection, user-agent, and uninstall events.

## Operational Considerations

- NATS subject conventions are part of the listener contract. Machine listeners extract the machine identifier from `machine.*`, while user agent events extract the user identifier from `user.*`.
- Consumer names and delivery subjects are stable operational identifiers. Changes can affect existing JetStream consumers and redelivery behavior.
- Logs include identifiers, event categories, and delivery counts. Payload logging is used on error paths, so production log access should be treated as potentially sensitive.
- The connection listener contains a documented heartbeat fallback concern if NATS is unavailable; the current implementation does not implement that fallback.
- The source implementation for each listener is in the OpenFrame OSS Library, not in this repository. Refer to the source links in the generated submodule guides when changing listener behavior.

## Source Components

The nine components documented here are:

- `ClientConnectionListener`
- `InstalledAgentListener`
- `MachineHeartbeatListener`
- `MachineHostnameListener`
- `MachineOsInfoListener`
- `MachineTimezoneListener`
- `ToolConnectionListener`
- `ToolUninstallDoneListener`
- `UserInstalledAgentListener`
