# Package Adopt Status Listener

The Package Adopt Status Listener receives package-adoption status events from an OpenFrame client through NATS JetStream. It validates and deserializes each event, extracts the target machine identity from the NATS subject, and delegates state changes to the Package Adopt Status Processor.

The listener is part of the `openframe-client-core` library from OpenFrame OSS Library, consumed by the OpenFrame client service. It is enabled only when the `openframe.rmm.software.enabled` property is set to `true`.

## Purpose and Scope

The Package Adopt Status Listener is responsible for the messaging boundary of package adoption:

- Subscribe to the package-adoption status stream and subject filter.
- Extract a machine ID from the incoming NATS subject.
- Decode the UTF-8 payload as a `PackageAdoptStatusMessage`.
- Reject incomplete or malformed events without redelivery.
- Forward valid events to `PackageAdoptStatusProcessor`.
- Acknowledge messages that are successfully processed or permanently rejected.
- Leave messages unacknowledged when an unexpected processing failure occurs, allowing the JetStream delivery policy to handle redelivery.

It does not decide whether an adoption request should be marked complete or failed. That domain behavior belongs to the Package Adopt Status Processor.

## Module Context

The module is a child of the `package-adopt-listeners` area in `openframe-client-core`. Its immediate collaboration boundary is small: the listener connects NATS delivery to the processor, while shared NATS infrastructure provides the base push-listener lifecycle and the machine-ID extraction service provides subject parsing.

The implementation is supplied by OpenFrame OSS Library version 7.0.11 through the `com.openframe.oss:openframe-client-core` artifact.

### Architecture Overview

```mermaid
flowchart LR
    Nats["NATS JetStream"] --> Base["Abstract JetStream Push Listener"]
    Base --> Listener["Package Adopt Status Listener"]
    Listener --> Extractor["NATS Topic Machine ID Extractor"]
    Listener --> Mapper["Jackson Object Mapper"]
    Listener --> Processor["Package Adopt Status Processor"]
    Processor --> MachineRepo["Machine Repository"]
    Processor --> RequestRepo["Package Update Request Repository"]
    Processor --> DeviceStateRepo["Package Update Device State Repository"]
    Processor --> ExecutionRecorder["Package Update Execution Recorder"]
    Processor --> DeliveryTracker["Delivery Tracker"]
```

### Runtime Relationship

The listener is a Spring component and extends `AbstractJetStreamPushListener`. Spring constructs it with four collaborators:

| Collaborator | Responsibility |
| --- | --- |
| NATS `Connection` | Supplies the connection used by the JetStream listener base class. |
| Jackson `ObjectMapper` | Converts the JSON payload into a `PackageAdoptStatusMessage`. |
| `NatsTopicMachineIdExtractor` | Validates the subject shape and extracts the machine ID. |
| `PackageAdoptStatusProcessor` | Applies the adoption result to the corresponding package-update request and device state. |

The listener is also guarded by the same feature property as the processor. When software RMM functionality is disabled, neither component is registered as an active Spring bean.

## NATS Subscription Configuration

The listener overrides the JetStream subscription identity through five methods:

| Setting | Value | Role |
| --- | --- | --- |
| Stream name | `PackageAdoptStatusMessage.STREAM` | Selects the stream carrying package-adoption status messages. |
| Subject filter | `PackageAdoptStatusMessage.SUBJECT_FILTER` | Limits delivery to package-adoption status subjects. |
| Consumer name | `package-adopt-status-processor-v1` | Identifies the durable or named consumer configuration used by the base listener. |
| Delivery group | `package-adopt-status` | Groups related delivery handling. |
| Delivery subject | `machine.package-adopt.status.delivery` | Identifies the delivery subject used by the listener infrastructure. |

The stream and subject values are constants on `PackageAdoptStatusMessage`. They are intentionally not duplicated in the listener, which keeps the message contract and subscription identifiers together.

## Message Processing Flow

```mermaid
flowchart TD
    Receive["Receive NATS Message"] --> Decode["Decode Payload as UTF-8"]
    Decode --> Subject["Read NATS Subject"]
    Subject --> Machine["Extract Machine ID"]
    Machine --> Deserialize["Deserialize Status Event"]
    Deserialize --> Complete{"Event Complete?"}
    Complete -->|"No"| RejectContract["Log Contract Violation"]
    RejectContract --> AckContract["Acknowledge Message"]
    Complete -->|"Yes"| Process["Invoke Package Adopt Status Processor"]
    Process --> AckSuccess["Acknowledge Message"]
    Machine -->|"Invalid subject"| RejectMalformed["Treat as Permanently Malformed"]
    Deserialize -->|"Malformed JSON or invalid argument"| RejectMalformed
    RejectMalformed --> AckMalformed["Log and Acknowledge Message"]
    Process -->|"Unexpected exception"| LeavePending["Log Error and Leave Unacknowledged"]
```

### Step-by-Step Handling

1. The base JetStream listener invokes `handleMessage` with a NATS `Message`.
2. The listener converts the message bytes to a UTF-8 string and stores the NATS subject.
3. `NatsTopicMachineIdExtractor.extract` validates that the subject is non-empty, has at least three dot-separated segments, begins with `machine`, and contains a non-empty second segment. That second segment becomes the machine ID.
4. Jackson deserializes the payload into `PackageAdoptStatusMessage`.
5. `isComplete` checks that the event exists and contains nonblank event ID, request ID, and machine ID values, plus a non-null state.
6. Complete events are passed to `packageAdoptStatusProcessor.process(machineId, event)`.
7. Successful processing is followed by `message.ack()`.
8. Contract violations, malformed subjects, malformed JSON, and other `IllegalArgumentException` failures are logged and acknowledged because retrying cannot repair the message.
9. Other exceptions are logged without an acknowledgement. This preserves the message for the configured JetStream retry or redelivery behavior.

## Validation and Acknowledgement Semantics

The listener distinguishes permanent input failures from potentially recoverable processing failures.

| Condition | Log behavior | Acknowledgement | Expected result |
| --- | --- | --- | --- |
| Valid event and processor succeeds | No rejection log | Yes | Message is removed from pending delivery. |
| Event is null or missing required fields | Error with machine ID and payload | Yes | Invalid producer contract is not retried. |
| Subject extraction throws `IllegalArgumentException` | Error with subject and payload | Yes | Invalid routing metadata is not retried. |
| Jackson throws `JacksonException` | Error with subject and payload | Yes | Malformed payload is not retried. |
| Processor or infrastructure throws another exception | Unexpected-error log | No | JetStream can redeliver according to its policy. |

The acknowledgement decision is important: acknowledging permanent failures prevents poison messages from repeatedly blocking the consumer, while withholding acknowledgement for unexpected failures preserves a chance to recover from transient infrastructure or database problems.

## Package Adopt Status Processor Boundary

For a complete event, the listener delegates all business state transitions to `PackageAdoptStatusProcessor`.

The processor first looks up the machine and uses its tenant ID to locate the request. It accepts only requests whose action is `ADOPT`. If no matching adoption request exists, the event is logged and ignored.

For a `DONE` state, the processor:

- Builds a completion summary from the outcome.
- Adds a restart hint when `restartRequired` is true.
- Finishes the device state as `COMPLETED`.
- Records the successful execution.
- Rolls up the request status across devices.
- Marks the package-adoption delivery as done.

For a non-`DONE` state, the processor:

- Builds an error from the event reason and message.
- Finishes the device state as `FAILED`.
- Records the failed execution.
- Rolls up the request status.
- Fails the corresponding delivery when a dispatch record exists.

The listener therefore acts as an input adapter, while the processor owns request lookup, idempotent state completion, execution recording, delivery tracking, and request roll-up.

## Completion Outcomes

When the event state is `DONE`, the processor maps the optional outcome to a user-facing summary:

| Outcome | Summary |
| --- | --- |
| Missing outcome | `Adopted.` |
| `ADOPTED_IN_PLACE` | `Adopted in place.` |
| `REINSTALLED` | `Reinstalled.` |
| `ALREADY_MANAGED` | `Already managed by Homebrew.` |

If `restartRequired` is true, ` Restart the app.` is appended to the selected summary.

For failed adoption, the processor prefers a combined `reason: message` representation. If only one is present, it uses that value; if neither is present, it uses `Adoption failed`.

## Event Contract Requirements

The listener requires these fields before delegation:

| Field | Requirement | Why it matters |
| --- | --- | --- |
| `eventId` | Nonblank | Identifies the emitted status event. |
| `requestId` | Nonblank | Correlates the status with a package-update request. |
| `machineId` | Nonblank | Identifies the agent-reported target machine. |
| `state` | Non-null | Determines completion versus failure handling in the processor. |

The machine ID is present both in the subject-derived routing context and in the event body. The listener validates that the body value is present, but the processor call uses the ID extracted from the subject as its machine context. This makes the NATS subject part of the routing contract and means subject validation must remain consistent with the publisher's subject format.

## Error Handling and Reliability

### Permanent Input Failures

`JacksonException` and `IllegalArgumentException` are treated as permanently bad input. The listener logs the subject or machine context and payload, acknowledges the message, and stops processing it. This covers malformed JSON, invalid subject formats, empty machine IDs, and other invalid arguments.

Incomplete events are handled separately but have the same delivery outcome. They are logged as contract violations and acknowledged immediately.

### Unexpected Failures

The broad exception handler logs an unexpected processing failure and does not call `ack`. This is appropriate for failures that may be transient, such as repository connectivity problems or an unavailable downstream dependency. Redelivery behavior is delegated to the JetStream consumer configuration inherited from the base listener.

### Idempotency Boundary

The processor protects state transitions by checking whether a device is still in progress before completing or failing it. If the request is no longer adopting, repeated `DONE` or failure reports are logged and ignored. This allows the listener to safely participate in at-least-once delivery without implementing duplicate-state logic itself.

## Configuration and Activation

Activation depends on the following Spring property:

```yaml
openframe:
  rmm:
    software:
      enabled: true
```

When the property is absent or not equal to `true`, Spring does not create the listener bean. The exact deployment configuration is owned by the service that embeds `openframe-client-core`; this module only declares the conditional activation rule.

## Observability

The listener uses SLF4J through Lombok's `@Slf4j` annotation. Its logs expose the key correlation values needed to investigate a status report:

- Machine ID for incomplete events.
- NATS subject for malformed messages.
- Raw payload for contract, deserialization, and unexpected processing failures.
- Request ID, machine ID, software ID, and derived error or summary in processor logs.

Payload logging is useful for diagnosing producer contract violations, but operators should treat it as potentially sensitive operational data and apply the service's normal log retention and access controls.

## Design Constraints

- The listener must remain conditional on `openframe.rmm.software.enabled` so package-management consumers are not activated when software RMM is disabled.
- Subscription names and filters should continue to come from `PackageAdoptStatusMessage` constants rather than being copied into multiple components.
- Subject parsing must preserve the `machine.{machineId}.{suffix}` contract enforced by `NatsTopicMachineIdExtractor`.
- Permanent input failures must be acknowledged to avoid poison-message loops.
- Unexpected failures must remain unacknowledged unless the retry policy is intentionally changed.
- Business state transitions belong in `PackageAdoptStatusProcessor`, not in the NATS listener.

## Source Reference

The listener implementation is provided by the OpenFrame OSS Library and is consumed from its `openframe-client-core` artifact:

[PackageAdoptStatusListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusListener.java)

The dependency is consumed at version `7.0.11` by OpenFrame OSS Tenant. The listener runs as part of the OpenFrame client service rather than as an independently deployed component.
