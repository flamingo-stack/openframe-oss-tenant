# Package Adopt Listeners

## Overview

The Package Adopt Listeners module receives package-adoption status events from OpenFrame clients and reconciles them with server-side package-update requests. It is implemented by the `openframe-client-core` artifact from the OpenFrame OSS Library, version `7.0.11`, and runs in this repository's OpenFrame client service.

The module has two responsibilities:

- Subscribe to the NATS JetStream package-adoption status subject.
- Validate, interpret, and persist adoption outcomes while updating delivery tracking and aggregate request state.

The listener is enabled only when `openframe.rmm.software.enabled` is `true`.

## Architecture Overview

```mermaid
flowchart LR
    Agent["OpenFrame Client Agent"] -->|"package-adopt status"| Nats["NATS JetStream"]
    Nats --> Listener["PackageAdoptStatusListener"]
    Listener --> Processor["PackageAdoptStatusProcessor"]
    Processor --> Machine["MachineRepository"]
    Processor --> Request["PackageUpdateRequestRepository"]
    Processor --> DeviceState["PackageUpdateDeviceStateRepository"]
    Processor --> Recorder["PackageUpdateExecutionRecorder"]
    Processor --> Tracker["DeliveryTracker"]
    DeviceState --> Rollup["Aggregate request status"]
    Request --> Rollup
```

`PackageAdoptStatusListener` is the transport boundary. It decodes JSON, extracts the machine identifier from the NATS subject, validates the event contract, and delegates domain handling. `PackageAdoptStatusProcessor` is the state boundary. It resolves the tenant and adoption request, records completion or failure exactly once, updates delivery state, and rolls up device results to the request level.

## Module Components

### Package Adopt Status Listener

`PackageAdoptStatusListener` extends the shared `AbstractJetStreamPushListener`. Its subscription configuration is fixed by the package-adoption message contract:

- Stream: `PackageAdoptStatusMessage.STREAM`
- Subject filter: `PackageAdoptStatusMessage.SUBJECT_FILTER`
- Consumer: `package-adopt-status-processor-v1`
- Delivery group: `package-adopt-status`
- Delivery subject: `machine.package-adopt.status.delivery`

For each message, the listener:

1. Decodes the payload as UTF-8.
2. Extracts the machine identifier from the subject with `NatsTopicMachineIdExtractor`.
3. Deserializes the payload as `PackageAdoptStatusMessage`.
4. Requires event ID, request ID, machine ID, and state.
5. Delegates valid events to `PackageAdoptStatusProcessor`.
6. Acknowledges valid events and permanently malformed or incomplete events.

Unexpected processing failures are logged without an explicit acknowledgement, allowing the JetStream delivery policy to retry the message.

### Package Adopt Status Processor

`PackageAdoptStatusProcessor` maps a client status event to an existing adoption request. It first resolves the machine, obtains its tenant, and finds the request by tenant and request ID. Requests are accepted only when their action is `SoftwareAction.ADOPT`; unrelated or unknown requests are ignored.

For a `DONE` event, the processor derives a user-facing summary from the outcome:

| Outcome | Summary |
| --- | --- |
| No outcome | `Adopted.` |
| `ADOPTED_IN_PLACE` | `Adopted in place.` |
| `REINSTALLED` | `Reinstalled.` |
| `ALREADY_MANAGED` | `Already managed by Homebrew.` |

When `restartRequired` is true, ` Restart the app.` is appended to the summary.

For non-`DONE` events, the processor creates an error from the event reason and message. When both are present, the format is `reason: message`; when neither is present, it uses `Adoption failed`.

## Detailed Component Documentation

- [Package Adopt Status Listener](package_adopt_status_listener.md) — NATS JetStream subscription, payload validation, acknowledgement, and retry behavior.
- [Package Adopt Status Processor](package_adopt_status_processor.md) — tenant-aware request correlation, terminal state transitions, execution recording, delivery tracking, and status roll-up.

## Processing Flows

### Successful Adoption

```mermaid
flowchart TD
    Start["Status event received"] --> Resolve["Resolve machine and tenant"]
    Resolve --> Find["Find ADOPT request"]
    Find --> Done{{"State is DONE?"}}
    Done -->|"yes"| Summary["Build outcome summary"]
    Summary --> Finish["Finish device state as COMPLETED"]
    Finish --> Record["Record successful execution"]
    Record --> Rollup["Roll up request status"]
    Rollup --> Delivery["Mark package delivery done"]
    Delivery --> Ack["Acknowledge message"]
    Done -->|"no"| Failure["Build failure error"]
    Failure --> Failed["Finish device state as FAILED"]
    Failed --> FailureRecord["Record failed execution"]
    FailureRecord --> FailureRollup["Roll up request status"]
    FailureRollup --> FailureDelivery["Fail tracked delivery"]
    FailureDelivery --> Ack
```

Completion and failure updates are guarded by `finishInProgress`. If the device is no longer in progress, the event is treated as a duplicate or late report and no further delivery transition is performed.

### Engine Failure

The public `failByEngine` operation handles failures detected locally by the package-adoption engine rather than reported through NATS. It uses the same in-progress guard, records the failure, rolls up the request, and logs the engine failure. If another path has already finalized the device state, the operation is ignored.

### Request Status Roll-Up

After a device-level completion or failure, `rollUp` loads all device states for the request and delegates aggregate status calculation to `PackageUpdateDeviceStateReducer.rollUpStatus`. The request is saved only when the calculated status is non-null and differs from its current status. The update timestamp is refreshed before persistence.

## Validation and Acknowledgement Semantics

The listener distinguishes permanent contract problems from transient processing problems:

- Missing IDs or state: logged as a contract violation and acknowledged.
- JSON parsing errors or illegal arguments: logged as malformed and acknowledged.
- Unexpected exceptions: logged without acknowledgement so the message can be retried.
- Unknown machine, missing request, or non-adoption request: ignored by the processor after the event has reached it.

This policy prevents malformed client messages from blocking the consumer while preserving retry behavior for failures that may be temporary.

## Dependencies and Boundaries

The module consumes shared infrastructure from the OpenFrame OSS Library. The two implementation files are supplied by `com.openframe.oss:openframe-client-core:7.0.11`; the application in this repository runs that library code as part of the OpenFrame client service.

The module depends on the following boundary abstractions:

- NATS connection and JetStream listener infrastructure for delivery.
- `PackageAdoptStatusMessage` for stream, subject, state, outcome, and event fields.
- Machine and package-update repositories for tenant-scoped lookup and state persistence.
- Package-update execution recording for audit and execution history.
- `DeliveryTracker` for package-adoption delivery completion and failure.
- `PackageUpdateDeviceStateReducer` for request-level aggregation.

The module does not create an adoption request. It consumes the request and device state established by the broader package-management workflow.

## Operational Considerations

- Enable the software RMM feature before expecting the listener or processor to be instantiated.
- Preserve the NATS subject format because machine ID extraction depends on it.
- Monitor rejected contract events separately from unexpected exceptions. Rejected events are acknowledged and will not be retried.
- Treat repeated `DONE` or failure events as expected at-least-once delivery behavior. The in-progress guard makes finalization idempotent.
- Use the delivery and execution records together when diagnosing an adoption that reached the client but did not complete server-side.

## Source Files

The implementation is maintained in the OpenFrame OSS Library:

- [`PackageAdoptStatusListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusListener.java)
- [`PackageAdoptStatusProcessor.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusProcessor.java)

## Summary

Package Adopt Listeners forms the inbound completion path for package adoption. The listener provides durable NATS consumption and contract filtering, while the processor provides tenant-aware request resolution, idempotent device finalization, execution recording, delivery tracking, and request-level status roll-up.
