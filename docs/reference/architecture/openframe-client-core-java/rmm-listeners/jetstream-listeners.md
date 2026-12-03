# Jetstream Listeners

## Introduction

The Jetstream Listeners module contains the RMM message consumers used by the OpenFrame client service. It connects the client to NATS JetStream, selects messages from dedicated streams and subjects, extracts device context where required, and delegates each report to a focused application service.

The module is supplied by the `com.openframe.oss:openframe-client-core` artifact from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). In this repository, the library code runs as part of `openframe/services/openframe-client`. The dependency is pinned to version `7.0.11` by the OpenFrame OSS Tenant service.

Three listeners are included:

- `MachineOsUpdatesListener` applies operating-system update reports and records report metrics.
- `MachinePackageManagersListener` applies the package-manager inventory reported by a machine.
- `ScriptExecutionAcknowledgeListener` processes acknowledgements for script execution.

Each listener extends the shared `AbstractJetStreamPushListener`, which supplies the NATS connection integration while the concrete listener defines its stream, subject filter, consumer identity, delivery group, delivery subject, and message handler.

## Module Position

Jetstream Listeners belongs to the RMM listener area of OpenFrame Client Core. It is an inbound boundary: messages arrive from NATS JetStream, are validated and decoded, and are passed into RMM services for state changes or acknowledgement processing.

```mermaid
flowchart LR
    Nats["NATS JetStream"] --> ListenerBase["Abstract JetStream Push Listener"]
    ListenerBase --> OsListener["Machine OS Updates Listener"]
    ListenerBase --> PackageListener["Machine Package Managers Listener"]
    ListenerBase --> AckListener["Script Execution Acknowledge Listener"]
    OsListener --> OsFacade["Device OS Report Facade"]
    PackageListener --> PackageService["Machine Package Managers Service"]
    AckListener --> AckService["Script Execution Acknowledge Service"]
    OsFacade --> ClientState["Client RMM State"]
    PackageService --> ClientState
    AckService --> DeliveryState["Execution Acknowledgement State"]
```

The listener classes are library components rather than files authored in this repository. Their verified source definitions are:

- [`MachineOsUpdatesListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachineOsUpdatesListener.java)
- [`MachinePackageManagersListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachinePackageManagersListener.java)
- [`ScriptExecutionAcknowledgeListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptExecutionAcknowledgeListener.java)

## Listener Configuration

The following table describes the JetStream topology configured by each listener.

| Listener | Activation | Stream | Subject filter | Consumer | Delivery group | Delivery subject |
| --- | --- | --- | --- | --- | --- | --- |
| Machine OS Updates Listener | `openframe.rmm.os-update.enabled=true` | `MachineOsUpdatesMessage.STREAM` | `MachineOsUpdatesMessage.SUBJECT_FILTER` | `machine-os-updates-processor-v1` | `machine-os-updates` | `machine.os-updates.delivery` |
| Machine Package Managers Listener | `openframe.rmm.package-manager-bootstrap.enabled=true` | `MachinePackageManagersMessage.STREAM` | `MachinePackageManagersMessage.SUBJECT_FILTER` | `machine-package-managers-processor-v1` | `machine-package-managers` | `machine.package-managers.delivery` |
| Script Execution Acknowledge Listener | Always registered as a Spring component | `EXECUTION_ACKNOWLEDGE` | `machine.*.execution.acknowledge` | `execution-acknowledge-processor-v1` | `execution-acknowledge` | `machine.execution.acknowledge.delivery` |

The first two listeners are conditionally enabled so deployments can turn OS-update reporting and package-manager bootstrap processing on or off independently. The acknowledgement listener has no property condition in its class definition.

## Common Processing Model

The listeners receive an injected NATS `Connection` and pass it to `AbstractJetStreamPushListener`. The base class is responsible for establishing the push-listener relationship; the concrete classes provide the topology values and the handler implementation.

```mermaid
sequenceDiagram
    participant JS as NATS JetStream
    participant L as Listener
    participant S as Domain Service
    participant Store as Client State
    JS->>L: Deliver message
    L->>L: Decode payload and validate subject
    L->>S: Apply report or acknowledgement
    S->>Store: Update domain state
    Store-->>S: Processing result
    S-->>L: Return
    L->>JS: Acknowledge on successful handling
```

Acknowledgement is deliberately part of the concrete handling logic. A message is acknowledged after successful application, or when it is classified as permanently malformed. Unexpected processing failures are logged without acknowledgement in the OS-update and package-manager listeners. The acknowledgement listener also leaves unexpected failures unacknowledged. This allows the JetStream delivery policy to determine whether a failed message is retried.

## Machine OS Updates Listener

`MachineOsUpdatesListener` consumes operating-system update reports for machines. Spring creates the component only when `openframe.rmm.os-update.enabled` is set to `true`.

### Processing Flow

1. The listener starts a report timer.
2. It obtains the JetStream message timestamp and records the payload size and receipt time.
3. It extracts the machine identifier from the NATS subject through `NatsTopicMachineIdExtractor`.
4. It delegates the raw payload, machine identifier, and receipt time to `DeviceOsReportFacade.applyReport`.
5. It acknowledges a successfully applied report.
6. It acknowledges and drops a report that has an invalid subject or otherwise raises `MalformedDeviceOsReportException`.
7. It logs unexpected failures, records a failed metric, and returns a failed outcome without acknowledging the message.
8. It records the final handling outcome with `DeviceOsReportMetrics`.

```mermaid
flowchart TD
    Start["OS update message delivered"] --> Timer["Start report timer"]
    Timer --> Metadata["Record size and receipt timestamp"]
    Metadata --> Subject["Extract machine ID from subject"]
    Subject --> Valid{{"Subject and payload valid?"}}
    Valid -->|"No"| Drop["Log malformed report and acknowledge"]
    Valid -->|"Yes"| Apply["Apply report through device OS report facade"]
    Apply --> Applied{{"Application succeeded?"}}
    Applied -->|"Yes"| Ack["Acknowledge message"]
    Applied -->|"No"| Fail["Log failure and leave unacknowledged"]
    Drop --> Metrics["Record handled outcome"]
    Ack --> Metrics
    Fail --> Metrics
    Metrics --> Finish["Finish"]
```

The listener distinguishes permanent input errors from transient or unexpected failures. In particular, an invalid subject is converted into `MalformedDeviceOsReportException`, preventing a permanently invalid report from being retried indefinitely. The handler logs the subject rather than the complete payload when reporting unexpected errors.

### Metrics

`DeviceOsReportMetrics` is used at three points:

- `startReport` begins timing.
- `recordReceived` records payload size and the message receipt timestamp.
- `recordHandled` records the resulting outcome.
- `recordFailed` records an unexpected exception.

This makes OS-update processing observable independently of the domain facade.

## Machine Package Managers Listener

`MachinePackageManagersListener` consumes the package-manager inventory reported by a machine. Spring activates it only when `openframe.rmm.package-manager-bootstrap.enabled` is `true`.

### Processing Flow

1. The message bytes are decoded as UTF-8.
2. The machine identifier is extracted from the message subject.
3. Jackson deserializes the payload into `MachinePackageManagersMessage`.
4. The listener reads the report's map of `PackageManagerState` entries.
5. An empty or missing map is treated as a valid but non-actionable report. The listener logs a warning and acknowledges it without updating state.
6. A non-empty report is passed to `MachinePackageManagersService.apply`.
7. Successful processing is acknowledged.
8. Jackson failures and invalid subject or extraction arguments are logged as malformed input and acknowledged.
9. Other exceptions are logged without acknowledgement.

```mermaid
flowchart TD
    Start["Package-manager message delivered"] --> Decode["Decode UTF-8 payload"]
    Decode --> Extract["Extract machine ID"]
    Extract --> Parse["Deserialize package-manager report"]
    Parse --> Entries{{"Package-manager entries present?"}}
    Entries -->|"No"| Empty["Warn and acknowledge without update"]
    Entries -->|"Yes"| Apply["Apply through package-managers service"]
    Apply --> Success{{"Application succeeded?"}}
    Success -->|"Yes"| Ack["Acknowledge message"]
    Success -->|"No"| Retry["Log unexpected error and leave unacknowledged"]
    Parse --> Bad["Malformed input"]
    Extract --> Bad
    Bad --> Drop["Log and acknowledge"]
```

The listener logs the decoded payload when reporting malformed or unexpected package-manager processing. Payload logging should therefore be considered part of the operational behavior when configuring log collection and retention.

## Script Execution Acknowledge Listener

`ScriptExecutionAcknowledgeListener` consumes machine-specific execution acknowledgement messages. It is always registered as a Spring component in the provided class definition and uses the wildcard subject `machine.*.execution.acknowledge`.

### Processing Flow

1. The message is decoded as UTF-8.
2. Jackson maps it to `ScriptExecutionAcknowledgeMessage`.
3. `ScriptExecutionAcknowledgeService.acknowledge` processes the acknowledgement.
4. The message is acknowledged only after the service returns successfully.
5. Any exception is logged with the decoded payload and the message is left unacknowledged.

```mermaid
flowchart TD
    Start["Execution acknowledgement delivered"] --> Decode["Decode UTF-8 payload"]
    Decode --> Parse["Deserialize acknowledgement"]
    Parse --> Process["Process through acknowledgement service"]
    Process --> Result{{"Processing succeeded?"}}
    Result -->|"Yes"| Ack["Acknowledge message"]
    Result -->|"No"| Error["Log error and leave unacknowledged"]
```

Unlike the two report listeners, this listener does not define a separate malformed-input branch. Deserialization errors and service errors are handled by the same broad exception path.

## Error And Acknowledgement Semantics

| Condition | Machine OS Updates | Machine Package Managers | Script Execution Acknowledge |
| --- | --- | --- | --- |
| Successful domain processing | Acknowledge | Acknowledge | Acknowledge |
| Permanently malformed input | Acknowledge and classify as malformed | Acknowledge and drop | Log only, no acknowledgement |
| Empty package-manager map | Not applicable | Acknowledge without update | Not applicable |
| Unexpected exception | Log, record failure, no acknowledgement | Log, no acknowledgement | Log, no acknowledgement |

The acknowledgement choices prevent known-bad input from remaining in the stream while preserving failed processing attempts for the JetStream consumer's retry behavior. The exact redelivery count and dead-letter behavior are controlled by the stream and consumer configuration outside these listener classes.

## Dependencies And Responsibilities

| Dependency | Used By | Responsibility at This Boundary |
| --- | --- | --- |
| `AbstractJetStreamPushListener` | All three listeners | Shared push-consumer integration and listener lifecycle |
| NATS `Connection` | All three listeners | Connects the listeners to NATS JetStream |
| `NatsTopicMachineIdExtractor` | OS updates and package managers | Derives the machine identifier from a subject |
| `DeviceOsReportFacade` | OS updates | Applies an operating-system report and returns a processing outcome |
| `DeviceOsReportMetrics` | OS updates | Measures receipt, handling, failure, and timing information |
| `MachinePackageManagersService` | Package managers | Applies package-manager state for a machine |
| `ScriptExecutionAcknowledgeService` | Execution acknowledgements | Applies the execution acknowledgement to client state |
| Jackson `ObjectMapper` | Package managers and acknowledgements | Converts UTF-8 message payloads into typed message objects |
| `MachineOsUpdatesMessage` | OS updates | Supplies the OS-update stream and subject filter constants |
| `MachinePackageManagersMessage` | Package managers | Supplies the package-manager stream and subject filter constants |
| `ScriptExecutionAcknowledgeMessage` | Execution acknowledgements | Defines the acknowledgement payload type |

The listeners intentionally contain orchestration and message-boundary concerns, not domain persistence logic. Domain services and facades own the application of reports and acknowledgements.

## Operational Considerations

- Enable the OS-update listener only when the corresponding RMM OS-update pipeline is provisioned and its stream subject is available.
- Enable package-manager bootstrap processing only when machines are expected to publish package-manager reports.
- Monitor unacknowledged messages and redeliveries for all three consumers. They indicate failures that were not classified as permanently malformed.
- Monitor the OS-update metrics for received, handled, malformed, and failed outcomes.
- Treat payload-bearing error logs from the package-manager and acknowledgement listeners as potentially sensitive operational data.
- Keep consumer names and delivery subjects stable unless the associated JetStream topology is migrated together with the code.

## Source And Ownership

The implementation is owned by the OpenFrame OSS Library and consumed by the OpenFrame OSS Tenant's OpenFrame client service. The source links above point to the exact library revision represented by the supplied components. Changes to listener behavior should therefore be coordinated with the library artifact version used by this repository.
