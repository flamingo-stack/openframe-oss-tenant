# Jetstream Listeners

The Jetstream Listeners module receives RMM events from NATS JetStream for the OpenFrame client runtime. It defines three Spring-managed listeners that consume operating-system update reports, package-manager bootstrap reports, and script-execution acknowledgements. Each listener binds a JetStream stream and subject to a domain service, then acknowledges messages according to whether the payload is valid and whether processing completed successfully.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library at version `7.0.11`. In this repository, the library is run by the `openframe-client` service.

## Module Scope

Jetstream Listeners is the RMM listener layer within OpenFrame Client Java Core. It is responsible for:

- Registering push consumers with the shared `AbstractJetStreamPushListener` base class.
- Selecting streams, subject filters, consumer names, delivery groups, and delivery subjects.
- Translating NATS messages into domain reports where required.
- Extracting a machine identifier from machine-specific subjects.
- Delegating business processing to RMM services and facades.
- Acknowledging permanently malformed or successfully processed messages.
- Leaving unexpectedly failed messages unacknowledged where the listener supports redelivery.
- Recording receipt, outcome, and failure metrics for operating-system reports.

The listeners do not themselves implement OS-update, package-manager, or script-execution business rules. Those rules are delegated to the injected services described below.

## Architecture Overview

```mermaid
flowchart LR
    Producer["RMM Event Producer"] --> Nats["NATS JetStream"]
    Nats --> OsListener["Machine OS Updates Listener"]
    Nats --> PackageListener["Machine Package Managers Listener"]
    Nats --> AckListener["Script Execution Acknowledge Listener"]
    OsListener --> OsFacade["Device OS Report Facade"]
    PackageListener --> PackageService["Machine Package Managers Service"]
    AckListener --> AckService["Script Execution Acknowledge Service"]
    OsListener --> OsMetrics["Device OS Report Metrics"]
    OsListener --> MachineId["NATS Topic Machine ID Extractor"]
    PackageListener --> MachineId
```

All three classes extend `AbstractJetStreamPushListener`. The base class owns the common NATS connection and listener registration lifecycle; each concrete listener supplies the routing and delivery identifiers through protected methods. The module therefore separates transport configuration from domain processing.

## Components

### Machine OS Updates Listener

`MachineOsUpdatesListener` consumes machine OS-update reports and applies them through `DeviceOsReportFacade`.

Source: [MachineOsUpdatesListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachineOsUpdatesListener.java)

#### Activation

The Spring component is enabled only when the following property is set to `true`:

```yaml
openframe:
  rmm:
    os-update:
      enabled: true
```

The property is evaluated by `ConditionalOnProperty`. If the property is absent or has another value, the listener is not registered as an active component.

#### JetStream Binding

| Setting | Value |
| --- | --- |
| Stream | `MachineOsUpdatesMessage.STREAM` |
| Subject filter | `MachineOsUpdatesMessage.SUBJECT_FILTER` |
| Consumer | `machine-os-updates-processor-v1` |
| Delivery group | `machine-os-updates` |
| Delivery subject | `machine.os-updates.delivery` |

The stream and subject filter are obtained from `MachineOsUpdatesMessage`, so their exact routing contract is defined by the shared message model rather than duplicated in the listener.

#### Processing Flow

```mermaid
flowchart TD
    Start["OS update message arrives"] --> StartTimer["Start report timer"]
    StartTimer --> Receive["Record payload size and received timestamp"]
    Receive --> Extract["Extract machine ID from NATS subject"]
    Extract --> Apply["Apply report through Device OS Report Facade"]
    Apply --> Ack["Acknowledge message"]
    Ack --> RecordOutcome["Record handled outcome"]
    Extract --> Invalid["Invalid subject"]
    Invalid --> Drop["Log and acknowledge malformed report"]
    Drop --> RecordMalformed["Record malformed outcome"]
    Apply --> BadReport["Malformed OS report"]
    BadReport --> Drop
    Apply --> Unexpected["Unexpected processing error"]
    Unexpected --> RecordFailed["Record failure and leave message unacknowledged"]
```

The listener captures the JetStream metadata timestamp as `receivedAt` and passes it, the extracted machine ID, and the raw payload bytes to `DeviceOsReportFacade.applyReport`. This preserves the message timestamp for downstream report handling instead of substituting the local processing time.

#### Outcome and Acknowledgement Semantics

- A successfully applied report is acknowledged and recorded as a handled outcome.
- A `MalformedDeviceOsReportException` is treated as permanently invalid. The listener logs the subject and payload size, acknowledges the message, and records `MALFORMED`.
- An invalid machine-specific subject is converted into `MalformedDeviceOsReportException`, so it follows the permanent-drop path.
- Any other exception is logged and recorded as `FAILED`. The handler does not acknowledge the message, allowing the JetStream delivery policy to determine redelivery.
- A timer is started for every received message, and the resulting outcome is passed to `DeviceOsReportMetrics.recordHandled`.

### Machine Package Managers Listener

`MachinePackageManagersListener` consumes package-manager bootstrap reports and delegates valid reports to `MachinePackageManagersService`.

Source: [MachinePackageManagersListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachinePackageManagersListener.java)

#### Activation

The listener is enabled only when this property is `true`:

```yaml
openframe:
  rmm:
    package-manager-bootstrap:
      enabled: true
```

#### JetStream Binding

| Setting | Value |
| --- | --- |
| Stream | `MachinePackageManagersMessage.STREAM` |
| Subject filter | `MachinePackageManagersMessage.SUBJECT_FILTER` |
| Consumer | `machine-package-managers-processor-v1` |
| Delivery group | `machine-package-managers` |
| Delivery subject | `machine.package-managers.delivery` |

The listener uses the shared `MachinePackageManagersMessage` model for its stream and subject constants.

#### Processing Flow

```mermaid
flowchart TD
    Start["Package-manager message arrives"] --> Decode["Decode UTF-8 payload"]
    Decode --> Extract["Extract machine ID from subject"]
    Extract --> Parse["Deserialize Machine Package Managers Message"]
    Parse --> Check["Check package-manager entries"]
    Check --> Empty["No entries"]
    Empty --> AckEmpty["Log warning and acknowledge"]
    Check --> Present["Entries present"]
    Present --> Apply["Apply report through Machine Package Managers Service"]
    Apply --> Ack["Acknowledge message"]
    Parse --> Malformed["JSON or subject is invalid"]
    Malformed --> Drop["Log and acknowledge malformed report"]
    Apply --> Unexpected["Unexpected processing error"]
    Unexpected --> Retry["Log error and leave message unacknowledged"]
```

The raw bytes are decoded as UTF-8 and deserialized with `ObjectMapper` into `MachinePackageManagersMessage`. The listener then reads the report's package-manager map.

#### Outcome and Acknowledgement Semantics

- A valid report with entries is passed to `MachinePackageManagersService.apply`, then acknowledged.
- A valid report with an empty or absent package-manager map is logged as a warning and acknowledged without updating state. This is treated as a non-actionable report, not as a retryable failure.
- A `JacksonException` or `IllegalArgumentException`, including an invalid subject or malformed JSON, is treated as permanently malformed. The message is logged and acknowledged.
- Any other exception is logged but not acknowledged, preserving the possibility of redelivery.
- Unlike the OS-update listener, this listener does not emit a dedicated metrics outcome in the supplied implementation.

### Script Execution Acknowledge Listener

`ScriptExecutionAcknowledgeListener` consumes acknowledgements emitted after script execution and forwards the deserialized acknowledgement to `ScriptExecutionAcknowledgeService`.

Source: [ScriptExecutionAcknowledgeListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptExecutionAcknowledgeListener.java)

This listener is a component without a conditional property in the supplied code, so it is registered whenever component scanning and its required dependencies are active.

#### JetStream Binding

| Setting | Value |
| --- | --- |
| Stream | `EXECUTION_ACKNOWLEDGE` |
| Subject filter | `machine.*.execution.acknowledge` |
| Consumer | `execution-acknowledge-processor-v1` |
| Delivery group | `execution-acknowledge` |
| Delivery subject | `machine.execution.acknowledge.delivery` |

The wildcard in the subject filter represents the machine-specific portion of the NATS subject. Unlike the other two listeners, this listener passes the complete acknowledgement object to its service and does not extract the machine ID itself.

#### Processing Flow

```mermaid
flowchart TD
    Start["Execution acknowledgement arrives"] --> Decode["Decode UTF-8 payload"]
    Decode --> Parse["Deserialize Script Execution Acknowledge Message"]
    Parse --> Apply["Acknowledge through Script Execution Acknowledge Service"]
    Apply --> Ack["Acknowledge NATS message"]
    Parse --> Failure["Any processing exception"]
    Apply --> Failure
    Failure --> Log["Log error and leave message unacknowledged"]
```

The listener acknowledges the NATS message only after deserialization and service processing complete without an exception. All exceptions use the same log-and-no-ack path in the supplied implementation; there is no separate malformed-payload classification.

## Message Lifecycle

The three listeners share a push-consumer lifecycle but differ in validation and error handling.

```mermaid
sequenceDiagram
    participant Producer as RMM Producer
    participant JetStream as NATS JetStream
    participant Listener as JetStream Listener
    participant Service as Domain Service
    participant Metrics as OS Report Metrics

    Producer->>JetStream: Publish RMM event
    JetStream->>Listener: Deliver message
    Listener->>Listener: Decode and validate payload
    Listener->>Service: Apply domain operation
    Service-->>Listener: Return or throw
    Listener->>JetStream: Acknowledge on success or permanent invalidity
    Listener->>Metrics: Record OS report outcome when applicable
    JetStream-->>Listener: Redeliver when processing remains unacknowledged
```

An acknowledgement is a transport-level completion signal. It is intentionally delayed until domain processing succeeds, except for reports that the listener has determined cannot be processed successfully and should not be retried.

## Dependency Relationships

| Listener | Transport dependency | Parsing dependency | Machine identity | Domain dependency | Observability |
| --- | --- | --- | --- | --- | --- |
| Machine OS Updates Listener | `Connection`, `AbstractJetStreamPushListener` | Raw bytes consumed by the facade | `NatsTopicMachineIdExtractor` | `DeviceOsReportFacade` | `DeviceOsReportMetrics` |
| Machine Package Managers Listener | `Connection`, `AbstractJetStreamPushListener` | `ObjectMapper` and `MachinePackageManagersMessage` | `NatsTopicMachineIdExtractor` | `MachinePackageManagersService` | Structured logs |
| Script Execution Acknowledge Listener | `Connection`, `AbstractJetStreamPushListener` | `ObjectMapper` and `ScriptExecutionAcknowledgeMessage` | Encoded in the deserialized message | `ScriptExecutionAcknowledgeService` | Structured logs |

The listener constructors use dependency injection for the NATS connection, serializers, machine-ID extraction, domain services, and metrics. This keeps transport handling testable without constructing those collaborators inside the listener classes.

## Configuration and Deployment Considerations

The supplied code establishes the following configuration boundary:

- OS-update consumption is controlled by `openframe.rmm.os-update.enabled`.
- Package-manager bootstrap consumption is controlled by `openframe.rmm.package-manager-bootstrap.enabled`.
- Script-execution acknowledgement consumption has no listener-specific conditional property in the supplied code.

The listener classes do not define NATS server URLs, stream retention, acknowledgement wait durations, retry limits, or dead-letter behavior. Those concerns belong to the shared NATS connection and JetStream infrastructure configured elsewhere in the OpenFrame client runtime.

When changing a stream or subject contract, update both the producer and consumer contract. For the OS-update and package-manager listeners, prefer changing the shared message-model constants rather than duplicating literal routing values in the listener.

## Failure Handling Matrix

| Condition | OS Updates | Package Managers | Script Acknowledgements |
| --- | --- | --- | --- |
| Valid payload and successful service call | Acknowledge | Acknowledge | Acknowledge |
| Invalid machine subject | Convert to malformed, acknowledge | Log as malformed, acknowledge | Not extracted by listener |
| Malformed serialized payload | Domain-specific malformed path, acknowledge | Log as malformed, acknowledge | Log as error, no acknowledgement |
| Empty package-manager map | Not applicable | Log warning, acknowledge without update | Not applicable |
| Unexpected service or runtime exception | Log, record failure, no acknowledgement | Log, no acknowledgement | Log, no acknowledgement |
| Processing metrics | Timer and outcome metrics | No dedicated metrics in supplied code | No dedicated metrics in supplied code |

The distinction between acknowledgement and non-acknowledgement is operationally significant. Permanent input defects are acknowledged to prevent repeated delivery, while unexpected failures remain eligible for the JetStream redelivery policy.

## Observability

Machine OS Updates Listener provides the most explicit instrumentation:

- `startReport` begins a per-message timer.
- `recordReceived` records payload size and the JetStream message timestamp.
- `recordHandled` records the resulting outcome after processing.
- `recordFailed` records unexpected exceptions.
- Structured logs include the machine ID, received timestamp, subject, payload size, and failure context where appropriate.

The package-manager and script-acknowledgement listeners use logging for malformed and unexpected messages. Their logs include the subject or payload, so operators can correlate failures with the originating NATS delivery. Payload logging should be considered when messages can contain sensitive operational data.

## Extension Guidance

A new listener following this module's pattern should:

1. Extend `AbstractJetStreamPushListener`.
2. Inject the shared NATS `Connection` and domain-specific collaborators through its constructor.
3. Define a stable stream, subject filter, consumer name, delivery group, and delivery subject.
4. Classify malformed input separately from unexpected processing failures.
5. Acknowledge only after successful domain processing or an explicit permanent-drop decision.
6. Preserve message metadata needed by downstream services, such as the OS-update timestamp.
7. Add metrics when the event is part of a monitored delivery workflow.
8. Keep business rules in a service or facade rather than inside the transport listener.

## Traceability

The current module contains these three core components:

- `MachineOsUpdatesListener`
- `MachinePackageManagersListener`
- `ScriptExecutionAcknowledgeListener`

All three are defined in the OpenFrame OSS Library's `openframe-client-core` artifact and are executed by this repository's OpenFrame client service. The source links above point to the exact library revision represented by the supplied component code.
