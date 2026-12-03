# Connectivity Listeners

## Overview

The Connectivity Listeners module tracks whether managed machines are online and records liveness based on two event paths in the OpenFrame client:

- `ClientConnectionListener` exposes Spring consumer beans for client-connected and client-disconnected events.
- `MachineHeartbeatListener` creates a native NATS dispatcher and listens for machine heartbeat subjects.

Both listeners delegate state changes to `MachineStatusService`. The listeners are supplied by the `openframe-client-core` artifact from the OpenFrame OSS Library and run as part of the repository's OpenFrame client service.

## Module Position

The module belongs to the `openframe-client-core-java` core-listeners area. It is not an independent deployable service. Its runtime host is the OpenFrame client application, while the listener implementations come from the pinned `com.openframe.oss:openframe-client-core` dependency at version `7.0.11`.

The source files are maintained in the OpenFrame OSS Library:

- [`ClientConnectionListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ClientConnectionListener.java)
- [`MachineHeartbeatListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineHeartbeatListener.java)

## Architecture Overview

```mermaid
flowchart LR
    EventBus["Spring message binding"] --> ConnectionListener["ClientConnectionListener"]
    ConnectionListener --> ObjectMapper["ObjectMapper"]
    ObjectMapper --> ConnectionEvent["ClientConnectionEvent"]
    ConnectionEvent --> StatusService["MachineStatusService"]
    Nats["NATS connection"] --> HeartbeatListener["MachineHeartbeatListener"]
    HeartbeatListener --> SubjectExtractor["NatsTopicMachineIdExtractor"]
    SubjectExtractor --> StatusService
    StatusService --> Presence["Machine presence and status"]
```

The module has two different subscription styles:

| Listener | Input mechanism | Machine identifier | Timestamp | State operation |
| --- | --- | --- | --- | --- |
| `ClientConnectionListener` | Spring `Consumer<String>` beans | `event.client.name` | Parsed from `event.timestamp` | `updateToOnline` or `updateToOffline` |
| `MachineHeartbeatListener` | Native NATS `Dispatcher` | Extracted from the subject | Created with `Instant.now()` | `processHeartbeat` |

The code does not declare the external binding names or connection properties for the two `Consumer<String>` beans. Those values are supplied by the surrounding Spring and NATS configuration.

## Components

### Client Connection Listener

`ClientConnectionListener` is a Spring component and configuration class with two bean-producing methods:

- `machineConnectedConsumer()` handles a serialized `ClientConnectionEvent`, extracts the client name and event timestamp, and calls `MachineStatusService.updateToOnline`.
- `machineDisconnectionConsumer()` performs the same decoding and extraction, then calls `MachineStatusService.updateToOffline`.

The class injects:

- `ObjectMapper` for JSON deserialization.
- `MachineStatusService` for applying the resulting connectivity state.

The listener catches all processing exceptions, logs the failure, and rethrows a `NatsException`. This makes malformed payloads, invalid timestamps, and downstream failures visible to the messaging infrastructure rather than silently acknowledging normal processing.

### Machine Heartbeat Listener

`MachineHeartbeatListener` is a Spring component that uses the injected NATS `Connection` directly. It declares the subscription subject as `machine.*.heartbeat`.

At `ApplicationReadyEvent`, `subscribeToMachineHeartbeats()`:

1. Creates a NATS dispatcher.
2. Subscribes the dispatcher to `machine.*.heartbeat`.
3. Registers `handleMessage` as the callback.
4. Logs the completed subscription.

The callback extracts a machine identifier from the message subject through `NatsTopicMachineIdExtractor`, creates a service-side timestamp, and calls `MachineStatusService.processHeartbeat`.

Unlike the connection-event consumers, heartbeat processing logs failures and returns without rethrowing. This keeps an individual malformed or unexpected heartbeat from escaping the NATS callback. The machine identifier is initialized to `null` so the error log can still identify whether subject parsing completed before the failure.

### Machine Status Service Boundary

`MachineStatusService` is the shared state-transition boundary for both listener implementations. The available code graph shows that it can:

- Record presence through the API presence data-fetching layer.
- Emit first-connected and came-online events.
- Issue machine updates.
- Detect a missing machine through `MachineNotFoundException`.

The listener module does not own persistence or presence-event semantics. It translates transport messages into calls to this service and leaves state management to the service layer.

### NATS Topic Machine ID Extractor

`NatsTopicMachineIdExtractor` isolates the subject-format knowledge required by heartbeat processing. `MachineHeartbeatListener` does not split or interpret the subject itself; it delegates that responsibility to this extractor. This keeps NATS topic parsing separate from lifecycle and status handling.

## Connectivity Data Flow

```mermaid
flowchart TD
    ConnectedMessage["Connected JSON message"] --> ConnectedDecode["Deserialize ClientConnectionEvent"]
    ConnectedDecode --> ConnectedId["Read client name and event timestamp"]
    ConnectedId --> Online["MachineStatusService.updateToOnline"]
    Online --> OnlineState["Machine marked online"]
    DisconnectedMessage["Disconnected JSON message"] --> DisconnectedDecode["Deserialize ClientConnectionEvent"]
    DisconnectedDecode --> DisconnectedId["Read client name and event timestamp"]
    DisconnectedId --> Offline["MachineStatusService.updateToOffline"]
    Offline --> OfflineState["Machine marked offline"]
    HeartbeatMessage["machine.*.heartbeat"] --> HeartbeatSubject["Extract machine identifier"]
    HeartbeatSubject --> HeartbeatTime["Create service-side timestamp"]
    HeartbeatTime --> HeartbeatProcess["MachineStatusService.processHeartbeat"]
    HeartbeatProcess --> HeartbeatState["Machine presence refreshed"]
```

### Connection Event Processing

A connection event is expected to contain a client object and a timestamp that can be parsed as an ISO-8601 `Instant`. The processing sequence is:

1. Receive the serialized message through a Spring consumer bean.
2. Deserialize the message into `ClientConnectionEvent`.
3. Read the machine identifier from `event.client.name`.
4. Parse `event.timestamp`.
5. Apply the online or offline transition.
6. Convert any exception into `NatsException` after logging it.

The event timestamp is preserved as the source-of-event time. This allows the status service to apply the transition using the event's timing rather than the listener's receive time.

### Heartbeat Processing

Heartbeat messages carry machine identity in the NATS subject rather than in a JSON payload used by this listener. The processing sequence is:

1. Wait until the application is ready.
2. Subscribe to `machine.*.heartbeat`.
3. Receive a NATS `Message` on the dispatcher thread.
4. Extract the machine identifier from the subject.
5. Generate the current service timestamp.
6. Call `processHeartbeat`.
7. Log unexpected errors without rethrowing them from the callback.

The heartbeat timestamp is intentionally generated at the service side. It represents when the client application observed and processed the heartbeat, not a timestamp supplied in the message body.

## Component Interaction

```mermaid
sequenceDiagram
    participant Spring as Spring runtime
    participant Connection as Client connection listener
    participant Mapper as Object mapper
    participant Status as Machine status service
    participant Nats as NATS server
    participant Heartbeat as Machine heartbeat listener
    participant Extractor as Topic machine ID extractor

    Spring->>Connection: Invoke connected or disconnected consumer
    Connection->>Mapper: Deserialize message
    Mapper-->>Connection: ClientConnectionEvent
    Connection->>Status: Apply online or offline transition
    Status-->>Connection: Complete state update
    Spring->>Heartbeat: Publish application ready event
    Heartbeat->>Nats: Subscribe to machine.*.heartbeat
    Nats-->>Heartbeat: Deliver heartbeat message
    Heartbeat->>Extractor: Extract machine identifier
    Extractor-->>Heartbeat: Return machine identifier
    Heartbeat->>Status: Process heartbeat with current timestamp
    Status-->>Heartbeat: Complete presence update
```

## Lifecycle and Shutdown

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Ready: Spring creates component
    Ready --> Subscribed: ApplicationReadyEvent
    Subscribed --> Processing: Heartbeat arrives
    Processing --> Subscribed: Callback completes
    Subscribed --> Draining: PreDestroy invoked
    Draining --> Stopped: Dispatcher drains for up to five seconds
    Stopped --> [*]
    Ready --> Processing: Connection consumer invoked
    Processing --> Ready: Connection event completes
```

The heartbeat dispatcher has an explicit shutdown path. During destruction, `cleanup()` drains the dispatcher with a five-second timeout and logs either successful draining or a drain error. The connection consumer beans do not implement their own shutdown hook; their lifecycle is managed by the Spring messaging setup.

## Error Handling

| Failure point | Client connection events | Heartbeats |
| --- | --- | --- |
| Deserialization failure | Log error and throw `NatsException` | Not applicable in the shown path |
| Invalid event timestamp | Log error and throw `NatsException` | Not applicable in the shown path |
| Subject parsing failure | Not applicable in the shown path | Log error and return from callback |
| Status service failure | Log error and throw `NatsException` | Log error and return from callback |
| Subscription setup failure | Not applicable in the shown path | Log error and throw `RuntimeException` |
| Dispatcher drain failure | Not applicable in the shown path | Log error during destruction |

This difference is operationally significant. Connection-event failures are propagated to the messaging consumer boundary, while heartbeat failures are contained within the callback. The implementation therefore favors message-level failure signaling for connection events and callback isolation for recurring liveness signals.

## Configuration and Integration Notes

- The heartbeat subject is fixed in the listener as `machine.*.heartbeat`.
- The NATS `Connection` is supplied by dependency injection.
- The connection-event consumers are exposed as Spring beans named `machineConnectedConsumer` and `machineDisconnectionConsumer`.
- The code shown does not define the external subject or destination binding for those consumer beans. Verify the active Spring messaging configuration before changing deployment bindings.
- A source comment identifies a future concern: a heartbeat fallback is needed when NATS is unavailable. The current implementation does not provide that fallback.
- The implementation depends on the `openframe-client-core` artifact from the OpenFrame OSS Library, pinned by this repository at version `7.0.11`.

## Operational Considerations

### Ordering and Timestamps

Connection events use timestamps carried by the event. Heartbeats use local receipt time. Consumers of machine status should account for these different timestamp origins when reconciling an offline event with a later heartbeat or when diagnosing delayed delivery.

### Unknown Machines

`MachineStatusService` can raise `MachineNotFoundException`. For connection events, this is converted into `NatsException` by the listener. For heartbeats, it is logged as an unexpected callback failure. Registration and machine lifecycle behavior therefore remains outside this module.

### NATS Availability

Heartbeat subscription setup fails application readiness if dispatcher creation or subscription throws. After subscription, callback failures are contained and logged. The source TODO explicitly calls out the absence of a heartbeat fallback when NATS is down, so connectivity status may require external recovery or reconciliation behavior during a NATS outage.

### Shutdown Behavior

The dispatcher is drained for up to five seconds. Operators should allow that period during graceful termination so in-flight heartbeat callbacks can complete. Drain errors are logged and are not rethrown from `cleanup()`.

## Testing and Verification Focus

When validating this module, cover the following behaviors:

1. A valid connected event updates the correct machine to online using the event timestamp.
2. A valid disconnected event updates the correct machine to offline using the event timestamp.
3. Malformed JSON produces a logged `NatsException` for connection consumers.
4. An invalid event timestamp follows the same connection-event error path.
5. Application readiness creates a dispatcher and subscribes to the exact heartbeat subject.
6. A heartbeat subject produces the expected machine identifier and calls `processHeartbeat` with a current timestamp.
7. Subject parsing and status-service failures do not escape the heartbeat callback.
8. Destruction drains an existing dispatcher and handles drain failures.
9. Missing-machine behavior is observable through the status service's error handling.

The available code graph associates `MachineStatusService` with `MachineFieldLevelWritesIT` and associates `NatsTopicMachineIdExtractor` with multiple OpenFrame client integration and listener wiring tests. Those tests are useful integration points when changing the listener contracts, although the listener source itself is maintained in the OpenFrame OSS Library.

## Summary

Connectivity Listeners provide the transport-facing edge of machine presence tracking. `ClientConnectionListener` translates structured connection and disconnection events into timestamped status transitions, while `MachineHeartbeatListener` translates NATS subject activity into periodic liveness updates. Both depend on `MachineStatusService`, and heartbeat subject parsing is isolated behind `NatsTopicMachineIdExtractor`. The module's most important boundaries are the unshown Spring message bindings, the explicit NATS subject subscription, and the different error-propagation strategies used by the two listener types.
