# Core Listeners

## Purpose

The Core Listeners module is the event-ingestion boundary for the OpenFrame client service. It consumes machine, user, and delivery events, converts NATS or Spring application events into typed messages, extracts the affected machine or user identity, and delegates state changes to application services.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library and is run by this repository's `openframe/services/openframe-client` service. The documented source is the pinned library revision shown in each source link below.

The listeners deliberately keep transport concerns separate from business state changes:

- NATS subjects identify the target machine or user.
- Jackson deserializes message payloads into event models.
- Listener-specific services perform persistence, reconciliation, or status updates.
- JetStream acknowledgements determine whether a message is considered complete or is eligible for redelivery.

## Architecture Overview

```mermaid
flowchart LR
    Agent["Machine or User Agent"] --> Nats["NATS Subjects"]
    Nats --> JetStream["JetStream Push Listeners"]
    Nats --> Dispatcher["NATS Heartbeat Dispatcher"]
    Spring["Spring Application Events"] --> Delivery["Delivery Event Listener"]
    JetStream --> Decode["Decode and Validate"]
    Dispatcher --> Decode
    Delivery --> Decode
    Decode --> Services["Client Application Services"]
    Services --> State["Machine, User, Tool, and Agent State"]
    Decode --> Ack["Acknowledge or Leave Unacked"]
    Ack --> JetStream
```

## Listener Inventory

| Listener | Input | Routing | Delegated operation |
| --- | --- | --- | --- |
| `ClientConnectionListener` | Spring Cloud Stream `Consumer<String>` messages | Bean consumers for connected and disconnected events | Marks a machine online or offline using the event timestamp |
| `InstalledAgentListener` | JetStream message | `INSTALLED_AGENTS`, `machine.*.installed-agent` | Adds an installed agent for a machine |
| `MachineHeartbeatListener` | Core NATS message | `machine.*.heartbeat` | Processes a heartbeat with a service-side timestamp |
| `MachineHostnameListener` | JetStream message | `MACHINE_HOSTNAME`, `machine.*.hostname` | Updates a machine hostname |
| `MachineOsInfoListener` | JetStream message | `MachineOsInfoMessage.STREAM`, `MachineOsInfoMessage.SUBJECT_FILTER` | Updates operating-system version and build information |
| `MachineTimezoneListener` | JetStream message | `MACHINE_TIMEZONE`, `machine.*.timezone` | Updates a machine timezone |
| `ToolConnectionListener` | JetStream message | `TOOL_CONNECTIONS`, `machine.*.tool-connection` | Adds or reconciles a tool connection |
| `ToolUninstallDoneListener` | `DeliveryDoneEvent` | Spring application event bus | Completes tool-uninstall reconciliation |
| `UserInstalledAgentListener` | JetStream message | `INSTALLED_AGENTS`, `user.*.installed-agent` | Upserts an installed agent for a user |

## Message Processing Model

Most NATS listeners extend `AbstractJetStreamPushListener`. That base class is responsible for the common JetStream push-listener setup; each concrete listener supplies the stream, subject filter, consumer identity, delivery group, delivery subject, and message handler.

The common processing sequence is:

```mermaid
flowchart TD
    Received["Message Received"] --> Identity["Extract Machine or User Identity"]
    Identity --> Deserialize["Deserialize JSON Payload"]
    Deserialize --> Validate["Validate Required Fields"]
    Validate --> Delegate["Call Domain Service"]
    Delegate --> Acknowledge["Acknowledge Message"]
    Deserialize --> Invalid["Malformed or Invalid Input"]
    Invalid --> Drop["Log and Acknowledge When Permanently Invalid"]
    Delegate --> Failure["Transient Processing Failure"]
    Failure --> Redeliver["Leave Unacked for Redelivery"]
```

The exact invalid-input policy varies by listener:

- Installed-agent, tool-connection, hostname, timezone, and user-installed-agent listeners generally leave messages unacknowledged when processing throws, allowing JetStream redelivery.
- Hostname and timezone messages with blank values are acknowledged without an update because the payload is structurally processable but contains no useful value.
- OS-info messages that cannot be parsed, have an invalid subject identity, or lack an OS version are acknowledged and dropped as permanently unusable.
- OS-info processing failures after validation are logged without acknowledgement, preserving the opportunity for redelivery.

## Core Listener Details

### Client Connection Listener

`ClientConnectionListener` exposes two Spring `Consumer<String>` beans. Each consumer parses a `ClientConnectionEvent`, obtains the machine identifier from `event.client.name`, and parses the event timestamp as an `Instant`.

- `machineConnectedConsumer` calls `MachineStatusService.updateToOnline`.
- `machineDisconnectionConsumer` calls `MachineStatusService.updateToOffline`.
- Deserialization, timestamp parsing, and service failures are logged and wrapped in `NatsException`.

This listener uses the timestamp supplied by the event rather than the local receipt time. The source contains a TODO indicating that a heartbeat fallback may be needed when NATS is unavailable.

Source: [ClientConnectionListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ClientConnectionListener.java)

### Installed Agent Listener

`InstalledAgentListener` consumes machine-scoped installed-agent events from the `INSTALLED_AGENTS` stream. It extracts the machine identifier from the `machine.*.installed-agent` subject, deserializes `InstalledAgentMessage`, and forwards the agent type and version to `InstalledAgentService.addInstalledAgent`.

The listener also reads the JetStream delivery count and computes whether the current attempt is the final permitted attempt through the inherited `isLastAttempt` helper. That value is passed to the service so the service can distinguish normal processing from terminal retry handling. Successful processing is acknowledged; failures remain unacknowledged.

Source: [InstalledAgentListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/InstalledAgentListener.java)

### Machine Heartbeat Listener

`MachineHeartbeatListener` uses a NATS `Dispatcher` rather than JetStream. At `ApplicationReadyEvent`, it creates the dispatcher and subscribes to `machine.*.heartbeat`. Each callback extracts the machine identifier and calls `MachineStatusService.processHeartbeat` with `Instant.now()`.

The listener owns dispatcher shutdown. During bean destruction it drains the dispatcher with a five-second timeout, allowing in-flight callbacks to finish while preventing an abrupt process-level disconnect.

Unlike the connection listener, heartbeat processing does not use a timestamp from the payload. The service records the time at which the client service received and processed the heartbeat.

Source: [MachineHeartbeatListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineHeartbeatListener.java)

### Machine Hostname Listener

`MachineHostnameListener` consumes `MACHINE_HOSTNAME` events on `machine.*.hostname`. It extracts the machine identifier, deserializes `MachineHostnameMessage`, and validates the hostname with a blank-value check.

A blank hostname is logged and acknowledged without changing state. A non-blank hostname is passed to `MachineHostnameService.updateHostname` and acknowledged only after the service call succeeds. Other failures leave the message unacknowledged for redelivery.

Source: [MachineHostnameListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineHostnameListener.java)

### Machine OS Info Listener

`MachineOsInfoListener` consumes the stream and subject filter declared by `MachineOsInfoMessage`. It extracts the machine identifier and parses `MachineOsInfoMessage`, which contains the operating-system version and build.

Malformed JSON and invalid subject identity are treated as permanently bad input: the listener logs the payload, acknowledges the message, and stops processing it. A blank OS version follows the same drop-with-ack pattern. Valid messages call `MachineOsInfoService.updateOsInfo` with the machine identifier, OS version, and OS build.

Source: [MachineOsInfoListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineOsInfoListener.java)

### Machine Timezone Listener

`MachineTimezoneListener` consumes `MACHINE_TIMEZONE` events on `machine.*.timezone`. It extracts the machine identifier, deserializes `MachineTimezoneMessage`, and checks that the timezone is not blank.

Blank timezone values are acknowledged without an update. Valid values are sent to `MachineTimezoneService.updateTimezone`, after which the message is acknowledged. Exceptions are logged and leave the message unacknowledged so JetStream can redeliver it.

Source: [MachineTimezoneListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineTimezoneListener.java)

### Tool Connection Listener

`ToolConnectionListener` consumes `TOOL_CONNECTIONS` events on `machine.*.tool-connection`. It extracts the machine identifier, parses `ToolConnectionMessage`, and forwards the tool type and agent-tool identifier to `ToolConnectionService.addToolConnection`.

The listener uses consumer `tool-connection-processor-v2`. The version suffix is intentional: the source explains that a new consumer was introduced so a delivery group could be applied without modifying older environments. The delivery group is `tool-connection`, and the delivery subject is `machine.tool-connection.delivery`.

As with installed-agent processing, the JetStream delivery count is converted into a last-attempt flag. Successful processing is acknowledged; failures are left unacknowledged for redelivery.

Source: [ToolConnectionListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ToolConnectionListener.java)

### Tool Uninstall Done Listener

`ToolUninstallDoneListener` listens to the Spring application event bus for `DeliveryDoneEvent`. It ignores every event whose `DeliveryType` is not `TOOL_UNINSTALL`. For a matching event, it uses the event's machine identifier and target identifier as the machine and tool-agent identifiers, then calls `ToolOsSupportReconciler.completeUninstall`.

Failures are caught and logged. Because this is an in-process application event rather than a JetStream message, there is no NATS acknowledgement or automatic redelivery in this listener.

Source: [ToolUninstallDoneListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ToolUninstallDoneListener.java)

### User Installed Agent Listener

`UserInstalledAgentListener` consumes user-scoped installed-agent events from the same `INSTALLED_AGENTS` stream as machine-scoped installed-agent events. Its subject filter is `user.*.installed-agent`; it extracts the user identifier with `NatsTopicUserIdExtractor`, parses `UserInstalledAgentMessage`, and calls `UserInstalledAgentService.upsertInstalledAgent`.

Successful processing is acknowledged. Failures leave the message unacknowledged for JetStream redelivery. Unlike the machine-installed-agent listener, this listener does not pass a last-attempt flag to its service.

Source: [UserInstalledAgentListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/UserInstalledAgentListener.java)

## Lifecycle and Failure Semantics

### Startup

Spring discovers the listener classes as components. JetStream listeners are constructed with a NATS connection and their collaborators. The heartbeat listener waits for `ApplicationReadyEvent` before creating its dispatcher and subscribing.

### Normal Processing

A listener decodes the message, resolves the target identity from the subject or payload, validates required fields, invokes its application service, and acknowledges only after successful state handling. This ordering prevents a successful acknowledgement from preceding persistence or reconciliation.

### Retry and Redelivery

For JetStream listeners, an exception during identity extraction, deserialization, validation, or service execution generally results in the message remaining unacknowledged. JetStream can then redeliver it according to the stream and consumer configuration. The listener logs delivery counts where retry-aware service behavior is required.

Malformed or semantically unusable OS-info messages are the explicit exception: they are acknowledged and dropped to avoid repeatedly retrying data that cannot succeed.

### Shutdown

The heartbeat dispatcher is drained during destruction with a five-second limit. JetStream listener lifecycle management is inherited from `AbstractJetStreamPushListener`.

## Dependencies and Boundaries

The module depends on the following runtime roles:

- **NATS connection and message APIs:** provide core subscriptions, JetStream messages, delivery metadata, and acknowledgements.
- **Jackson `ObjectMapper`:** converts JSON payloads into typed event models.
- **Identity extractors:** derive machine or user identifiers from subject tokens.
- **Client application services:** perform the actual status, inventory, metadata, and reconciliation updates.
- **Spring component and event infrastructure:** registers listeners, supplies lifecycle callbacks, and dispatches `DeliveryDoneEvent`.

The listeners do not own persistence schemas or the business rules implemented by the delegated services. They are adapters between transport events and service operations.

## Operational Considerations

- Monitor logs for `Leaving message unacked`, malformed payload warnings, and repeated delivery counts; these indicate redelivery or producer-data problems.
- Keep JetStream stream, subject, consumer, delivery-group, and delivery-subject configuration aligned with the values declared by each listener.
- Treat `tool-connection-processor-v2` as a compatibility-sensitive consumer name because it was introduced to support delivery-group migration.
- Verify that heartbeat subscription startup and dispatcher draining are visible in service logs during deployment and shutdown.
- Investigate service-level failures separately from transport failures: acknowledgement behavior is controlled here, but state mutation and retry-safe behavior belong to the delegated services.

## Source and Ownership

The Core Listeners implementation is part of OpenFrame OSS Library artifact `com.openframe.oss:openframe-client-core`, consumed by the OpenFrame client service in this repository. The source links in this document point to the exact upstream revision used for the documented implementation.
