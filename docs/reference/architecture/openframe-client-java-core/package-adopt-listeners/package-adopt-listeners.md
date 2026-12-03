# Package Adopt Listeners

## Overview

The Package Adopt Listeners module consumes package-adoption status events from the OpenFrame client’s NATS JetStream pipeline and reconciles those events with package-adoption requests stored for a machine. It is implemented by the `com.openframe.oss:openframe-client-core` library, version `7.0.11`, and runs as part of this repository’s `openframe-client` service.

The module has two responsibilities:

- `PackageAdoptStatusListener` subscribes to the package-adoption status stream, validates and deserializes incoming messages, and delegates valid events.
- `PackageAdoptStatusProcessor` finds the corresponding adoption request, records completion or failure, updates per-machine and aggregate request state, and reports delivery outcomes.

Both components are enabled only when `openframe.rmm.software.enabled` is `true`.

Source implementation:

- [PackageAdoptStatusListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusListener.java)
- [PackageAdoptStatusProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageadopt/PackageAdoptStatusProcessor.java)

## Architectural Role

The module is an event-consumer boundary between the package manager running on an endpoint and the client’s persistence and delivery-tracking services. A package-adoption operation produces a status event on NATS. The listener accepts the event and the processor applies it to the matching adoption request.

```mermaid
flowchart LR
    Agent["Endpoint package manager"] -->|"package-adopt status event"| Nats["NATS JetStream"]
    Nats --> Listener["PackageAdoptStatusListener"]
    Listener -->|"validated event"| Processor["PackageAdoptStatusProcessor"]
    Processor --> MachineRepo["MachineRepository"]
    Processor --> RequestRepo["PackageUpdateRequestRepository"]
    Processor --> StateRepo["PackageUpdateDeviceStateRepository"]
    Processor --> Recorder["PackageUpdateExecutionRecorder"]
    Processor --> Tracker["DeliveryTracker"]
    StateRepo --> Aggregate["Request status roll-up"]
    RequestRepo --> Aggregate
```

## Components

### Package Adopt Status Listener

`PackageAdoptStatusListener` extends the shared `AbstractJetStreamPushListener` and is registered as a Spring component. Its subscription settings are defined by the package-adoption event contract:

| Setting | Value | Purpose |
| --- | --- | --- |
| Stream | `PackageAdoptStatusMessage.STREAM` | Selects the JetStream stream containing package-adoption status events. |
| Subject filter | `PackageAdoptStatusMessage.SUBJECT_FILTER` | Limits delivery to package-adoption status subjects. |
| Consumer name | `package-adopt-status-processor-v1` | Identifies the durable processing consumer. |
| Delivery group | `package-adopt-status` | Groups delivery handling for this event type. |
| Delivery subject | `machine.package-adopt.status.delivery` | Identifies the delivery channel used by the listener infrastructure. |

The listener extracts the machine identifier from the NATS subject through `NatsTopicMachineIdExtractor`, decodes the payload as UTF-8, and deserializes it as `PackageAdoptStatusMessage`.

#### Validation and Acknowledgement

Before delegation, the listener requires all of the following:

- A non-null event.
- A non-empty event identifier.
- A non-empty request identifier.
- A non-empty machine identifier in the event.
- A non-null state.

Malformed JSON, illegal arguments, and events that fail this completeness contract are logged and acknowledged. Acknowledgement prevents permanently invalid messages from being redelivered indefinitely.

A valid event is delegated to `PackageAdoptStatusProcessor`. If processing completes normally, the listener acknowledges the message. Unexpected processing exceptions are logged without an explicit acknowledgement, allowing the surrounding JetStream delivery policy to determine whether the message is retried.

```mermaid
flowchart TD
    Receive["Receive NATS message"] --> Decode["Decode UTF-8 payload"]
    Decode --> Extract["Extract machine ID from subject"]
    Extract --> Parse["Deserialize PackageAdoptStatusMessage"]
    Parse --> Complete{{"Event contract complete?"}}
    Complete -->|"No"| AckInvalid["Log and acknowledge"]
    Complete -->|"Yes"| Process["Invoke status processor"]
    Process --> AckValid["Acknowledge after processing"]
    Parse -->|"Malformed"| AckMalformed["Log and acknowledge"]
    Process -->|"Unexpected exception"| Retry["Log without explicit acknowledgement"]
```

### Package Adopt Status Processor

`PackageAdoptStatusProcessor` applies a status event to the persisted package-adoption operation. It depends on repositories for machine, request, and device-state data, an execution recorder, and a delivery tracker.

The processor is deliberately scoped to adoption requests. It looks up the machine from the machine identifier extracted from the NATS subject, obtains the machine tenant, and searches for a request with the same request identifier whose action is `SoftwareAction.ADOPT`.

If the machine is unknown or the request is absent, the event is logged and ignored. The listener still acknowledges the message because the processor returns normally and there is no valid adoption operation to retry.

## Processing Flow

```mermaid
sequenceDiagram
    participant Nats as "NATS JetStream"
    participant Listener as "Status Listener"
    participant Processor as "Status Processor"
    participant Repos as "Machine and request repositories"
    participant State as "Device state repository"
    participant Delivery as "Delivery tracker"

    Nats->>Listener: Package-adopt status event
    Listener->>Listener: Extract subject machine ID and validate payload
    Listener->>Processor: process(machine ID, event)
    Processor->>Repos: Find machine and ADOPT request
    Repos-->>Processor: Matching request or no match
    alt No matching adoption request
        Processor-->>Listener: Ignore event
    else State is DONE
        Processor->>State: Finish in-progress state as COMPLETED
        State-->>Processor: State transition result
        Processor->>Processor: Record success and roll up request
        Processor->>Delivery: Mark package adoption delivery done
        Processor-->>Listener: Processing complete
    else State is not DONE
        Processor->>State: Finish in-progress state as FAILED
        State-->>Processor: State transition result
        Processor->>Processor: Record failure and roll up request
        Processor->>Delivery: Fail package adoption delivery
        Processor-->>Listener: Processing complete
    end
    Listener->>Nats: Acknowledge message
```

### Successful Adoption

An event with `State.DONE` is treated as successful. The processor creates a user-facing summary from the optional outcome:

| Outcome | Summary |
| --- | --- |
| Missing outcome | `Adopted.` |
| `ADOPTED_IN_PLACE` | `Adopted in place.` |
| `REINSTALLED` | `Reinstalled.` |
| `ALREADY_MANAGED` | `Already managed by Homebrew.` |

When `restartRequired` is true, ` Restart the app.` is appended to the summary.

The processor then:

1. Changes the matching machine state from in-progress to `COMPLETED`.
2. Records successful execution details through `PackageUpdateExecutionRecorder`.
3. Recalculates the aggregate request status with `rollUp`.
4. Marks the `PACKAGE_ADOPT` delivery as done through `DeliveryTracker`.

If the device state is no longer in progress, the transition returns false and the event is logged as already handled. This guards against duplicate or late status events.

### Failed Adoption

Any state other than `DONE` follows the failure path. The error text is built from the event’s reason and message:

- If a reason and message exist, the result is `reason: message`.
- If only a reason exists, the reason is used.
- If only a message exists, the message is used.
- If neither exists, the fallback is `Adoption failed`.

The processor then changes the machine state to `FAILED`, records the failure, rolls up the request status, and fails the matching package-adoption delivery when a dispatch record can be found.

### Engine-Reported Failure

`failByEngine` handles failures detected by the adoption engine rather than reported by an endpoint status event. It uses the same in-progress-to-failed state transition and execution recording as the ordinary failure path. If the operation has already left the in-progress state, the engine failure is ignored as a late result.

### Aggregate Status Roll-Up

After a successful or failed device-level transition, `rollUp` loads all device states for the request and delegates aggregate status calculation to `PackageUpdateDeviceStateReducer.rollUpStatus`.

The request is saved only when the reducer returns a non-null status that differs from the current request status. When changed, the processor also updates the request timestamp with the current instant. This keeps the request-level status derived from its device-level states rather than from a single event.

## State and Failure Semantics

The module separates message validity from business applicability:

- **Malformed or incomplete message:** logged and acknowledged because it cannot be repaired by retrying.
- **Unknown machine or missing non-adoption request:** logged and ignored because no matching operation exists.
- **Completed or failed state transition:** persisted and acknowledged after normal processing.
- **Duplicate or late event:** ignored when the device state is no longer in progress.
- **Unexpected runtime failure:** logged without explicit acknowledgement so infrastructure-level retry behavior can apply.

This design makes device-state transitions idempotent at the processor boundary. The repository transition is the gate that determines whether execution recording, aggregate roll-up, and delivery tracking should occur again.

## Configuration and Runtime Dependencies

The module is conditional on the `openframe.rmm.software.enabled` property being set to `true`. When disabled, neither the listener nor the processor is registered by Spring.

At runtime, the module requires:

- A NATS `Connection` configured for JetStream message delivery.
- Jackson `ObjectMapper` support for `PackageAdoptStatusMessage` deserialization.
- Subject-to-machine-ID extraction through `NatsTopicMachineIdExtractor`.
- Package request and device-state repositories.
- Execution recording through `PackageUpdateExecutionRecorder`.
- Delivery lifecycle tracking through `DeliveryTracker`.

The module consumes the `fleetmdm` and OpenFrame data abstractions supplied by the OpenFrame OSS Library rather than defining a separate package-adoption transport or persistence model in this repository.

## Relationship to Adjacent Functionality

Package adoption is one operation in the broader package-management lifecycle. This module handles the status callback for adoption specifically. Package-update status handling, package-manager execution, and request creation are separate concerns owned by adjacent client-core components and are not duplicated here.

The listener and processor share package-update state and execution concepts with those adjacent components, including `PackageUpdateRequest`, `PackageUpdateDeviceState`, `SoftwareAction`, and `SoftwareActionStatus`. The adoption processor restricts request matching to `SoftwareAction.ADOPT`, which prevents an adoption event from mutating an unrelated package-update operation.

## Operational Considerations

- Enable the software RMM feature before expecting the listener to consume events.
- Monitor rejected payload logs for contract violations and malformed messages.
- Monitor unexpected processing exceptions separately because those messages are not explicitly acknowledged by the listener.
- Use request and machine identifiers from the logs to correlate device-level state transitions with delivery records.
- Treat duplicate status events as normal delivery behavior; the in-progress state transition prevents duplicate completion or failure side effects.
