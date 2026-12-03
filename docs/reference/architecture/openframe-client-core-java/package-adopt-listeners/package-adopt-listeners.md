# Package Adopt Listeners

## Overview

The Package Adopt Listeners module receives package-adoption status events from OpenFrame agents and converts them into durable execution outcomes for the corresponding software-management request. It runs inside the `openframe-client` service and is supplied by the `com.openframe.oss:openframe-client-core` library at version `7.0.11`.

The module has two cooperating components:

- `PackageAdoptStatusListener` subscribes to the NATS JetStream package-adoption status stream, validates and deserializes each message, and delegates accepted events.
- `PackageAdoptStatusProcessor` correlates an event with a tenant and adoption request, then completes or fails the per-device state, records execution results, updates aggregate request status, and reports delivery status.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusListener.java) and [PackageAdoptStatusProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusProcessor.java).

## Purpose and Scope

Package adoption is the operation that makes an already-installed package managed by OpenFrame, or reinstalls it when the agent reports that behavior. The module is concerned with the result phase of that operation. It does not initiate adoption, select packages, or execute package-manager commands.

Its responsibilities are to:

1. Consume package-adoption status messages from NATS JetStream.
2. Reject malformed or incomplete agent reports without retrying them.
3. Resolve the machine and tenant associated with the report.
4. Ensure the referenced request is specifically a `SoftwareAction.ADOPT` request.
5. Translate successful outcomes into user-facing summaries.
6. Mark the device execution state as completed or failed.
7. Record the execution result and roll up device states into request status.
8. Complete or fail the associated package-adoption delivery.
9. Leave transient processing failures unacknowledged so the messaging system can redeliver them.

## Architecture Overview

The listener is an inbound adapter around the NATS message layer. The processor is the domain/application boundary for state changes. Repositories provide machine and package-update persistence, while the delivery tracker represents dispatch progress to the agent.

```mermaid
flowchart LR
    Agent["OpenFrame Agent"] -->|"package-adopt status"| Nats["NATS JetStream"]
    Nats --> Listener["PackageAdoptStatusListener"]
    Listener -->|"validated event"| Processor["PackageAdoptStatusProcessor"]
    Processor --> MachineRepo["MachineRepository"]
    Processor --> RequestRepo["PackageUpdateRequestRepository"]
    Processor --> StateRepo["PackageUpdateDeviceStateRepository"]
    Processor --> Recorder["PackageUpdateExecutionRecorder"]
    Processor --> Tracker["DeliveryTracker"]
    StateRepo --> RequestRepo
```

The module is enabled only when `openframe.rmm.software.enabled` is set to `true`. Both the listener and processor use this condition, so package-adoption status handling is absent when software RMM functionality is disabled.

## Components

### Package Adopt Status Listener

`PackageAdoptStatusListener` extends `AbstractJetStreamPushListener` and is registered as a Spring component. Its subscription contract is fixed by the package-adoption message type:

| Concern | Value |
| --- | --- |
| JetStream stream | `PackageAdoptStatusMessage.STREAM` |
| Subject filter | `PackageAdoptStatusMessage.SUBJECT_FILTER` |
| Consumer name | `package-adopt-status-processor-v1` |
| Delivery group | `package-adopt-status` |
| Delivery subject | `machine.package-adopt.status.delivery` |
| Feature gate | `openframe.rmm.software.enabled=true` |

For each message, the listener:

1. Decodes the NATS payload as UTF-8.
2. Extracts the machine identifier from the NATS subject with `NatsTopicMachineIdExtractor`.
3. Deserializes the payload into `PackageAdoptStatusMessage` using Jackson.
4. Verifies that the event contains an event ID, request ID, machine ID, and state.
5. Delegates the event and extracted machine ID to `PackageAdoptStatusProcessor`.
6. Acknowledges valid messages after processing returns.

Malformed JSON, an invalid subject or argument, and incomplete contract data are treated as permanent input errors. Those messages are logged and acknowledged to prevent futile redelivery. An unexpected exception is logged without acknowledgement, allowing the JetStream delivery mechanism to retry the message.

### Package Adopt Status Processor

`PackageAdoptStatusProcessor` is the state-transition component. It accepts a machine ID and a validated `PackageAdoptStatusMessage`, then locates the matching adoption request through the machine's tenant.

The processor ignores a report when:

- The machine does not exist.
- No request with the event request ID exists for the machine's tenant.
- The request exists but its action is not `SoftwareAction.ADOPT`.
- The request has already left the in-progress state and its device state cannot be finished again.

This correlation prevents a package-adoption report from changing another tenant's request or a request for a different software action.

## Event Processing Flow

```mermaid
flowchart TD
    Start["Receive NATS message"] --> Decode["Decode UTF-8 payload"]
    Decode --> Extract["Extract machine ID from subject"]
    Extract --> Parse["Deserialize PackageAdoptStatusMessage"]
    Parse --> Valid{{"Required fields present?"}}
    Valid -->|"No"| AckBad["Log contract error and acknowledge"]
    Valid -->|"Yes"| Correlate["Find machine and tenant-scoped ADOPT request"]
    Correlate --> Found{{"Matching request found?"}}
    Found -->|"No"| Ignore["Log and ignore report"]
    Found -->|"Yes"| State{{"State is DONE?"}}
    State -->|"Yes"| Complete["Complete device state"]
    State -->|"No"| Fail["Fail device state"]
    Complete --> RecordDone["Record success and roll up request"]
    Fail --> RecordFail["Record failure and roll up request"]
    RecordDone --> DeliveryDone["Mark delivery done"]
    RecordFail --> DeliveryFail["Fail delivery"]
    DeliveryDone --> Ack["Acknowledge message"]
    DeliveryFail --> Ack
    Parse -->|"Malformed or invalid input"| AckMalformed["Log malformed message and acknowledge"]
    Parse -->|"Unexpected processing error"| Retry["Log error and leave unacknowledged"]
```

The `DONE` check is based on the event state. Any other state is converted into a failure path by `failedErrorOf`, which combines the event reason and message when available.

## Success Semantics

For a `DONE` event, the processor derives a summary from the optional outcome:

| Agent outcome | Stored summary |
| --- | --- |
| No outcome | `Adopted.` |
| `ADOPTED_IN_PLACE` | `Adopted in place.` |
| `REINSTALLED` | `Reinstalled.` |
| `ALREADY_MANAGED` | `Already managed by Homebrew.` |

When `restartRequired` is true, ` Restart the app.` is appended to the selected summary.

The processor then calls `finishInProgress` with `SoftwareActionStatus.COMPLETED`. If that operation changes the device state, it records a successful execution, recalculates the aggregate request status, and calls `DeliveryTracker.done` for `DeliveryType.PACKAGE_ADOPT`. If the device is no longer adopting, the event is logged as stale and no further mutation is performed.

## Failure Semantics

For a non-`DONE` event, the processor builds an error as follows:

1. If a reason exists and a message exists, use `reason: message`.
2. If only a reason exists, use the reason.
3. If only a message exists, use the message.
4. If neither exists, use `Adoption failed`.

The device state is finalized with `SoftwareActionStatus.FAILED` and the error. A newly failed state causes the processor to record a failed execution and roll up the request. The corresponding delivery is then looked up by type, request ID, and machine ID; when a dispatch ID is present, the delivery is failed through a `DeliveryRef`.

As with success processing, a report for a device that is no longer in progress is treated as stale and does not overwrite the newer state.

## Request Status Roll-Up

After a device succeeds or fails, `rollUp` loads all `PackageUpdateDeviceState` records for the tenant and request. It delegates aggregate-status calculation to `PackageUpdateDeviceStateReducer.rollUpStatus`.

If the reducer returns no status, or returns the request's existing status, the request is unchanged. Otherwise, the processor updates the request status, sets `updatedAt` to the current time, and saves the request through `PackageUpdateRequestRepository`.

```mermaid
flowchart TD
    Device["Device state finalized"] --> Load["Load all device states for request"]
    Load --> Reduce["PackageUpdateDeviceStateReducer.rollUpStatus"]
    Reduce --> Changed{{"Aggregate status changed?"}}
    Changed -->|"No"| NoOp["No request update"]
    Changed -->|"Yes"| Update["Set status and updatedAt"]
    Update --> Save["Save PackageUpdateRequest"]
```

## Engine Failure Handling

`failByEngine` handles failures detected locally by the adoption engine rather than reported by the agent. It uses the same in-progress guard and failure recording path as an agent-reported failure.

If the device state is still active, the processor marks it failed, records the execution failure, rolls up the request, and logs the software and request identifiers. If the state is already finalized, it logs that no further adoption is being performed and leaves the existing result intact.

## Acknowledgement and Retry Policy

The acknowledgement behavior is intentional:

| Situation | Acknowledge? | Rationale |
| --- | --- | --- |
| Valid event processed | Yes | The event has been applied or safely ignored as stale or uncorrelated. |
| Missing required event fields | Yes | The producer violated the message contract; retrying cannot repair the payload. |
| Malformed JSON or invalid input argument | Yes | The message is permanently malformed. |
| Unexpected repository, tracker, or processing exception | No | The failure may be transient, so JetStream can redeliver it. |

The processor's idempotency boundary is `finishInProgress`. Once a device state is no longer active, repeated success or failure reports are ignored rather than applied again.

## Dependencies and Data Boundaries

The module consumes the following collaborators:

- `Connection`: inherited JetStream connectivity for receiving messages.
- `ObjectMapper`: conversion from JSON payloads to `PackageAdoptStatusMessage`.
- `NatsTopicMachineIdExtractor`: extraction of the machine ID from the NATS subject.
- `MachineRepository`: machine lookup and tenant resolution.
- `PackageUpdateRequestRepository`: tenant-scoped adoption-request lookup and aggregate request persistence.
- `PackageUpdateDeviceStateRepository`: atomic finalization of per-device in-progress state.
- `PackageUpdateExecutionRecorder`: durable success and failure execution records.
- `DeliveryTracker`: delivery completion and failure tracking.
- `PackageUpdateDeviceStateReducer`: aggregate status calculation shared with package-update processing.

The listener and processor consume package-adoption message and document types from the OpenFrame OSS library's data modules. The concrete listener and processor themselves come from `com.openframe.oss:openframe-client-core` version `7.0.11`, which this repository runs in the `openframe-client` service.

## Operational Considerations

### Feature Configuration

Set `openframe.rmm.software.enabled` to `true` in the `openframe-client` runtime configuration to activate this module. When the property is false or absent, Spring does not create either component.

### Observability

Logs use the `[package-adopt]` prefix in the processor for correlation. Important identifiers include the request ID, machine ID, software ID, and error or outcome summary. The listener logs malformed payloads and contract violations with the subject and payload context.

### Troubleshooting Guidance

- A report logged as coming from an unknown machine indicates that machine registration or the subject machine ID may be incorrect.
- A report logged without an adopt request indicates a request ID or tenant-correlation mismatch, or that the report belongs to another operation.
- A report logged as no longer adopting is a stale or duplicate event and should not be re-applied.
- Repeated unexpected-error logs with no acknowledgement indicate a processing dependency failure and may result in redelivery.
- A delivery failure without a dispatch record means the device state was failed, but there was no delivery entry available to update.

## Design Invariants

The implementation preserves these invariants:

1. Only tenant-scoped requests with `SoftwareAction.ADOPT` can be changed.
2. A device state is finalized at most once through the repository's in-progress guard.
3. Aggregate request status is recalculated only after a device result is recorded.
4. Permanent input defects are acknowledged, while unexpected processing failures remain retryable.
5. Delivery tracking uses `DeliveryType.PACKAGE_ADOPT`, keeping adoption results separate from package-update deliveries.
6. The module is unavailable unless software RMM processing is explicitly enabled.

## Source Reference

The authoritative implementation is in the OpenFrame OSS Library artifact consumed by this repository:

- [PackageAdoptStatusListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusListener.java)
- [PackageAdoptStatusProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusProcessor.java)
