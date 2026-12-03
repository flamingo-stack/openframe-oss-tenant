# Package Update Listeners

## Purpose

The Package Update Listeners module is the event-driven backend boundary for package-update status processing in the OpenFrame client. It runs in the `openframe-client` service and is supplied by the `com.openframe.oss:openframe-client-core` library from the OpenFrame OSS Library.

The module receives package-update status messages over NATS JetStream, validates and delegates them, persists per-device progress, updates request-level status, manages delivery records, and coordinates retry behavior for eligible automatic updates. It also closes package-update requests that cannot be delivered to a device.

The implementation is conditional: all four components are enabled only when both `openframe.rmm.software.enabled` and `openframe.rmm.software.package-update.enabled` are `true`.

## Source Components

The implementation is defined in the OpenFrame OSS Library at version `7a569d782b661df3a80986fb78063b66ec1c244b`:

- [`PackageUpdateStatusListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusListener.java) receives and validates NATS messages.
- [`PackageUpdateStatusProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusProcessor.java) orchestrates state transitions, delivery handling, retries, recording, and request roll-up.
- [`PackageAutoUpdateRetry`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageAutoUpdateRetry.java) schedules eligible automatic-update retries and disables policies when a package is no longer installed.
- [`PackageUpdateDeliveryFailureListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateDeliveryFailureListener.java) converts undelivered package-update orders into terminal processing state.

## Architecture Overview

The module separates transport concerns from business orchestration. The status listener owns JetStream subscription and message acknowledgement. The processor owns the package-update state machine coordination. Retry and delivery-failure listeners handle asynchronous events that do not arrive as device status messages.

```mermaid
flowchart LR
    Agent["OpenFrame Agent"] -->|"package-update status"| Nats["NATS JetStream"]
    Nats --> Listener["Package Update Status Listener"]
    Listener --> Processor["Package Update Status Processor"]
    Delivery["Delivery Failure Event"] --> Failure["Delivery Failure Listener"]
    Failure --> Processor
    Processor --> State["Device State Repository"]
    Processor --> Request["Request Repository"]
    Processor --> Machine["Machine Repository"]
    Processor --> DeliveryTracker["Delivery Tracker"]
    Processor --> Dispatcher["Delivery Dispatcher"]
    Processor --> Retry["Automatic Update Retry"]
    Retry --> Policy["Automatic Update Policy Repository"]
    Retry --> Dispatcher
    Processor --> Recorder["Execution Recorder"]
```

## Message Ingress

`PackageUpdateStatusListener` extends the shared JetStream push-listener abstraction. It subscribes to the package-update status stream and uses the following transport identifiers:

| Setting | Value |
| --- | --- |
| Stream | `PackageUpdateStatusMessage.STREAM` |
| Subject filter | `PackageUpdateStatusMessage.SUBJECT_FILTER` |
| Consumer | `package-update-status-processor-v1` |
| Delivery group | `package-update-status` |
| Delivery subject | `machine.package-update.status.delivery` |

For each message, the listener:

1. Decodes the payload as UTF-8.
2. Extracts the machine identifier from the NATS subject using `NatsTopicMachineIdExtractor`.
3. Deserializes the payload as `PackageUpdateStatusMessage`.
4. Rejects incomplete events when the event ID, request ID, machine ID, or state is missing.
5. Passes valid events to `PackageUpdateStatusProcessor`.
6. Acknowledges malformed or incomplete messages so permanently invalid messages are not redelivered.
7. Leaves unexpected processing failures unacknowledged, allowing the JetStream delivery behavior to handle recovery and redelivery.

The listener deliberately checks completeness before processing. This protects the processor and repositories from events that cannot be correlated to a request, device, or state transition.

## Status Processing

`PackageUpdateStatusProcessor.process` is the main orchestration path.

### Processing Sequence

```mermaid
sequenceDiagram
    participant Agent as "OpenFrame Agent"
    participant Nats as "NATS JetStream"
    participant Listener as "Status Listener"
    participant Processor as "Status Processor"
    participant Repos as "Package Update Repositories"
    participant Dispatcher as "Delivery Dispatcher"

    Agent->>Nats: Publish package-update status
    Nats->>Listener: Deliver status message
    Listener->>Processor: Process machine and event
    Processor->>Repos: Load machine and device state
    Processor->>Processor: Drop duplicate or stale event when applicable
    Processor->>Repos: Load package-update request
    Processor->>Processor: Apply state reduction and schedule next action
    Processor->>Dispatcher: Schedule prompt or deadline force when required
    Processor->>Repos: Record state and execution outcome
    Processor->>Repos: Roll up device status to request status
    Listener->>Nats: Acknowledge message
```

### Device Resolution and State Creation

The processor first resolves the machine by machine ID. Unknown machines are logged and ignored. For a known machine, the tenant ID comes from the machine record and is used for all subsequent request and device-state lookups.

If no device-state document exists for the tenant, request, and machine combination, the processor creates an initial state with:

- `SCHEDULED` software-action status
- The tenant ID, request ID, and machine ID
- Current creation and update timestamps

### Duplicate and Stale Event Handling

The processor protects the state machine against common delivery and ordering problems:

- An event with the same event ID as the stored last event is treated as a duplicate. The processor does not apply it again, but rechecks request roll-up so an earlier partial update can be reflected.
- An event whose timestamp precedes the stored last-event timestamp is stale and is ignored.
- A `WAITING` event received after the device state is already `COMPLETED` is ignored. This accounts for a wait order that can report after a deadline-force order has completed the update.

These checks make status handling idempotent at the device-state boundary while preserving request-level reconciliation.

### State Reduction and Scheduling

For a new event, the processor delegates the event-to-state transition to `PackageUpdateDeviceStateReducer`. It then coordinates the consequences of that transition:

- Computes the next prompt time for postponed updates.
- Schedules a follow-up prompt when the device should ask again.
- Schedules an approved force or deadline force when a deadline is present.
- Closes an acknowledged delivery order once the status proves that the device received it.
- Invokes automatic-update retry handling.
- Turns off an automatic-update policy when the package is reported as not installed.
- Records execution history.
- Saves the device state.
- Recalculates the aggregate request status across all device states.

The processor schedules a postponed prompt only when its calculated ask-again time is earlier than the deadline. A terminal state cancels a pending prompt or deadline force when the update finishes before that scheduled action is needed.

## Delivery Coordination

Package updates can have more than one delivery record during a single request. In particular, a wait order may coexist with a force order created for a deadline. The processor therefore distinguishes the request ID from the special deadline-force target generated by `PackageUpdateDeliverySeed`.

The delivery rules are:

- An acknowledged package-update order is marked done after a status event proves that it reached the device.
- A pending next-prompt order remains held for its scheduled time.
- A terminal device state withdraws a pending prompt if the update finished first.
- Before a deadline, a terminal state withdraws the deadline force.
- After the deadline force completes the update, the original wait order is cancelled because the force order owns the resulting status.

This coordination prevents delivery timeouts from incorrectly reopening or leaving completed software actions unresolved.

## Delivery Failure Handling

`PackageUpdateDeliveryFailureListener` listens for `DeliveryFailedEvent` events and filters them to `DeliveryType.PACKAGE_UPDATE`.

A deadline-force target is treated specially. The deadline force represents an order already held by the device and may still produce an installation result after the application closes, so the listener logs the failure without closing the package-update state.

For other package-update targets, the listener calls `PackageUpdateStatusProcessor.failUndelivered`. Exceptions are caught and logged because this callback can execute inside delivery-sweep or delivery-result processing; an exception must not break those broader flows.

`failUndelivered`:

1. Resolves the machine and tenant.
2. Loads or creates the device state.
3. Leaves the state unchanged if the device has already reported an event.
4. Applies an undelivered failure through `PackageUpdateDeviceStateReducer`.
5. Evaluates automatic-update retry behavior.
6. Records the undelivered execution result.
7. Saves the device state.
8. Rolls the device result up to the package-update request.

## Automatic Update Retry

`PackageAutoUpdateRetry` applies only to requests whose source is `AUTO`, whose device status is `FAILED`, and whose failure reason is retryable. The retryable reasons are:

- `MANAGER_ERROR`
- `TIMEOUT`
- `CLOSE_FAILED`
- The internal not-delivered reason

Retries stop when the configured maximum-attempt threshold is reached. The implementation checks `state.getRetries() + 1 < maxAttempts`, so the configured value must be interpreted together with the current retry counter.

Before scheduling a retry, the component verifies that the current enabled policy still matches:

- Tenant ID
- Machine ID
- Package manager
- Package name
- The auto-update execution ID derived from the policy's latest version

This prevents a failure from rescheduling an obsolete policy or a newer package version. The policy is marked as retry-scheduled before the delivery is written, so a policy that has moved on cannot leave behind a retry that cannot be withdrawn.

The retry delivery is scheduled after `openframe.rmm.software.package-update.retry.backoff-seconds`. The device retry counter is incremented and the deadline is cleared so the new attempt can establish its own deadline.

### Policy Shutdown on Missing Package

When an automatic update reports `NOT_INSTALLED`, the component checks the current policy and disables it using the marker `package-auto-update`. If the policy changed between the report and the disable operation, no policy is modified and the event is logged as a concurrent policy change.

## Request Status Roll-Up

After processing a device event or an undelivered failure, the processor loads all device states for the request and asks `PackageUpdateDeviceStateReducer.rollUpStatus` for the aggregate status. When the aggregate differs from the stored request status, the request is updated and saved.

This gives the system two levels of status:

- **Device state:** detailed state, timestamps, failure reason, retry count, deadline, and event identity for one machine.
- **Request state:** the rolled-up software action status for the package-update request across its target devices.

If the request record cannot be found, device-level processing may still complete, but no request-level status update occurs.

## Configuration and Operational Behavior

The module depends on the following configuration groups:

- `openframe.rmm.software.enabled`
- `openframe.rmm.software.package-update.enabled`
- `openframe.rmm.software.package-update.ask-again-seconds`, defaulting to `86400` seconds when not set
- `openframe.rmm.software.package-update.retry.max-attempts`
- `openframe.rmm.software.package-update.retry.backoff-seconds`

The module uses NATS JetStream for inbound status delivery and the shared delivery dispatcher and tracker for prompts, deadline forces, retries, acknowledgements, cancellations, and completion. Persistence is provided through machine, package-update request, package-update device-state, and automatic-update policy repositories.

## Failure and Recovery Characteristics

| Condition | Behavior |
| --- | --- |
| Unknown machine | Log and ignore the event or undelivered order. |
| Missing required event fields | Log, acknowledge, and discard the message. |
| Malformed payload | Log, acknowledge, and discard the message. |
| Duplicate event ID | Skip state mutation and recheck request roll-up. |
| Older event timestamp | Ignore as stale. |
| Waiting event after completion | Ignore as a late wait result. |
| Delivery failure for a normal order | Convert the order into an undelivered device-state failure. |
| Delivery failure for a deadline-force order | Log only and preserve the force's expected device-side result. |
| Retryable automatic-update failure | Mark the policy retry and schedule a delayed retry when within the attempt limit. |
| Package reported not installed | Disable the matching automatic-update policy. |
| Unexpected processing exception | Do not acknowledge the status message, allowing message-delivery recovery behavior. |

## Relationship to the OpenFrame Client

The Package Update Listeners module is one part of the OpenFrame client runtime supplied by the OpenFrame OSS Library. It relies on shared client-core concerns for NATS listening, package-update wire formats, delivery dispatch, delivery tracking, repositories, and state reduction. The module itself does not expose an HTTP endpoint; its externally observable interface is the NATS package-update status subject and the delivery-event callback.

The consuming service in this repository is the `openframe-client` application. The implementation source and library ownership remain in the OpenFrame OSS Library, as identified by the source links above.
