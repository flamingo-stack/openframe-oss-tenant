# Package Update Listeners

The Package Update Listeners module consumes package-update status events, reconciles them with per-device package-update state, and coordinates delivery completion, prompting, deadline enforcement, and automatic retry behavior. It runs as part of the OpenFrame client service and is supplied by the `com.openframe.oss:openframe-client-core` library.

The implementation is enabled only when both `openframe.rmm.software.enabled` and `openframe.rmm.software.package-update.enabled` are set to `true`.

## Module Scope

Package Update Listeners is the package-update event boundary within OpenFrame Client Core. It handles two inbound paths:

- JetStream package-update status messages emitted by agents.
- Delivery-failure events raised when a package-update order cannot reach a device.

It also contains the retry policy used after eligible automatic-update failures. The module does not directly install packages. Instead, it updates durable state and asks the delivery subsystem to schedule, replace, cancel, or complete package-update orders.

## Source Components

The four components are implemented in the upstream OpenFrame OSS Library:

- [`PackageUpdateStatusListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusListener.java) — receives and validates JetStream status messages.
- [`PackageUpdateStatusProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusProcessor.java) — applies status events to device and request state and drives delivery orchestration.
- [`PackageUpdateDeliveryFailureListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateDeliveryFailureListener.java) — converts undelivered package-update orders into terminal device state when appropriate.
- [`PackageAutoUpdateRetry`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageAutoUpdateRetry.java) — schedules eligible automatic-update retries and disables obsolete policies when a package is no longer installed.

## Architecture Overview

The listener layer separates transport concerns from state reconciliation. The status listener owns message decoding and acknowledgement. The processor owns the workflow and persistence decisions. The delivery-failure listener feeds failures into the same processor, while the retry component schedules a new delivery only after the current policy and request are verified.

```mermaid
flowchart LR
    Agent["Package Update Agent"] -->|"status message"| JetStream["NATS JetStream"]
    JetStream --> StatusListener["Package Update Status Listener"]
    StatusListener --> StatusProcessor["Package Update Status Processor"]
    DeliveryEvents["Delivery Failed Event"] --> FailureListener["Delivery Failure Listener"]
    FailureListener --> StatusProcessor
    StatusProcessor --> Reducer["Package Update State Reducer"]
    StatusProcessor --> DeviceState["Device State Repository"]
    StatusProcessor --> RequestState["Request Repository"]
    StatusProcessor --> Delivery["Delivery Dispatcher and Tracker"]
    StatusProcessor --> Retry["Automatic Update Retry"]
    Retry --> Policy["Automatic Update Policy Repository"]
    Retry --> Delivery
```

## Runtime Activation

All four Spring components are conditional. They are not registered unless software management and package updates are both enabled. This prevents the listeners from consuming package-update traffic or reacting to package-update delivery events in deployments where the feature is disabled.

The module is hosted by the OpenFrame client service. The repository’s published client artifact is `com.openframe:openframe-client` at version `1.0.0-SNAPSHOT`, and the listener implementation comes from the upstream `com.openframe.oss:openframe-client-core` dependency pinned at version `7.0.11`.

## Status Message Ingestion

### JetStream Subscription

`PackageUpdateStatusListener` extends `AbstractJetStreamPushListener` and configures the package-update status subscription with these identifiers:

| Setting | Value | Purpose |
|---|---|---|
| Stream | `PackageUpdateStatusMessage.STREAM` | Selects the package-update status stream. |
| Subject filter | `PackageUpdateStatusMessage.SUBJECT_FILTER` | Limits delivery to package-update status subjects. |
| Consumer | `package-update-status-processor-v1` | Gives the processor a stable JetStream consumer identity. |
| Delivery group | `package-update-status` | Groups related package-update status handling. |
| Delivery subject | `machine.package-update.status.delivery` | Identifies the delivery path for machine package-update statuses. |

For each message, the listener extracts the machine identifier from the subject, decodes the UTF-8 payload as a `PackageUpdateStatusMessage`, and verifies that the event contains an event ID, request ID, machine ID, and state.

### Acknowledgement Behavior

The listener acknowledges messages that are permanently unusable:

- The event is incomplete.
- JSON deserialization fails.
- The payload contains an illegal argument or malformed value.

It leaves unexpected processing failures unacknowledged by not calling `ack` in the general exception branch. This allows the messaging infrastructure to apply its redelivery behavior rather than silently losing a potentially recoverable event.

A decoded event is passed to `PackageUpdateStatusProcessor` only after the completeness check succeeds.

```mermaid
flowchart TD
    Message["JetStream Message"] --> Decode["Decode UTF-8 and JSON"]
    Decode --> Complete{"Complete event?"}
    Complete -->|"No"| AckRejected["Log and acknowledge"]
    Complete -->|"Yes"| Process["Process status event"]
    Process --> Success["Acknowledge"]
    Process --> Permanent["Malformed or illegal input"]
    Permanent --> AckPermanent["Log and acknowledge"]
    Process --> Unexpected["Unexpected processing error"]
    Unexpected --> Redeliver["Leave unacknowledged for redelivery"]
```

## Status Processing Workflow

`PackageUpdateStatusProcessor.process` is the central orchestration method. Its processing order is significant:

1. Resolve the machine from the machine ID in the message subject.
2. Ignore the event when the machine is unknown.
3. Load the device state by tenant, request, and machine, creating a scheduled initial state when none exists.
4. Detect duplicate events by event ID.
5. Detect stale events by event timestamp.
6. Ignore a late `WAITING` event after the device state is already completed.
7. Load the package-update request.
8. Apply the event through `PackageUpdateDeviceStateReducer`.
9. Calculate a later prompt for postponed waiting states.
10. Schedule or withdraw the next prompt as appropriate.
11. Schedule, replace, or withdraw a deadline force when appropriate.
12. Close an acknowledged delivery order once a status proves that the order reached the device.
13. Schedule an automatic retry or disable an obsolete policy when the resulting state requires it.
14. Record execution history and persist the device state.
15. Roll device state up into the request-level status.

```mermaid
sequenceDiagram
    participant Agent as Package Update Agent
    participant Listener as Status Listener
    participant Processor as Status Processor
    participant State as Device State Repository
    participant Delivery as Delivery System
    participant Request as Request Repository

    Agent->>Listener: Publish package-update status
    Listener->>Processor: Validated status event
    Processor->>State: Load state by tenant, request, and machine
    Processor->>Processor: Drop duplicate, stale, or invalidly late event
    Processor->>Processor: Reduce device state
    Processor->>Delivery: Schedule or cancel prompt and deadline orders
    Processor->>State: Save device state and execution history
    Processor->>Request: Roll up device status to request status
    Processor-->>Listener: Return successfully
    Listener-->>Agent: Acknowledge message
```

## Duplicate, Stale, and Late Event Handling

The processor protects the state machine from common delivery races:

- **Duplicate event:** An event with the same event ID as the last recorded event is not applied again. The processor still re-checks request roll-up, which can repair a request-level status if a previous roll-up was interrupted.
- **Stale event:** An event whose timestamp precedes the last recorded event timestamp is ignored.
- **Waiting after completion:** A `WAITING` status that arrives after completion is ignored. This can occur when a deadline force and the original wait order overlap.
- **Unknown machine:** A status for a machine that cannot be resolved is logged and ignored.

These checks are performed before the reducer mutates the device state.

## Prompt and Deadline Orchestration

Package updates can remain in a postponed waiting state. When a postponed event includes a timestamp, the processor calculates `askAgainAt` by adding `openframe.rmm.software.package-update.ask-again-seconds`, which defaults to `86400` seconds. The next prompt is scheduled only when it occurs before the current deadline.

When a deadline exists, the processor schedules one of two force deliveries:

- An approved force when the waiting phase is `APPROVED`.
- A deadline force for other deadline-driven waiting states.

A force is rescheduled when the deadline changes or when a new prompt would otherwise outrank the force held for that deadline. Once the update is terminal, pending prompts and forces are withdrawn when they are no longer needed.

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> Waiting: agent reports WAITING
    Waiting --> Waiting: postponed status and next prompt
    Waiting --> Forced: deadline reached or approved force
    Waiting --> Completed: update completes
    Waiting --> Failed: update fails
    Forced --> Completed: forced update completes
    Forced --> Failed: forced update fails
    Failed --> Retrying: eligible automatic-update failure
    Retrying --> Scheduled: retry delivery becomes due
    Failed --> [*]: no retry remains
    Completed --> [*]
```

## Delivery Order Lifecycle

The processor uses `DeliveryTracker` and `DeliveryDispatcher` to keep delivery records aligned with the device state:

- A status received from the device proves that the package-update order arrived. If the matching order is acknowledged, it is marked done.
- A pending order for a future prompt is retained until its scheduled moment or withdrawn when the update becomes terminal.
- A deadline force is scheduled at the recorded deadline and can replace the force already held for that deadline.
- If the deadline force finishes the update, the original wait order is withdrawn so it does not remain open until its own timeout.

The delivery system therefore represents transport progress, while `PackageUpdateDeviceState` represents the device’s package-update outcome.

## Delivery Failure Handling

`PackageUpdateDeliveryFailureListener` subscribes to `DeliveryFailedEvent` through Spring’s event mechanism. It ignores every delivery type other than `PACKAGE_UPDATE`.

A failure targeting the special deadline-force target is logged but not converted into an undelivered update failure. The deadline force is associated with a wait order that is already on the device and may still complete after the application closes, so the listener must not prematurely close the update from that transport failure.

For other package-update delivery failures, the listener calls `PackageUpdateStatusProcessor.failUndelivered`. Exceptions are caught and logged because this callback can run inside a delivery sweep or delivery-result listener and must not break the surrounding delivery workflow.

`failUndelivered` then:

1. Resolves the machine and tenant.
2. Loads or creates the device state.
3. Leaves the state unchanged when the device has already reported an event.
4. Applies an undelivered failure to the state.
5. Evaluates automatic retry behavior.
6. Records the undelivered execution result.
7. Saves the device state.
8. Rolls the state up to the request.

## Automatic Update Retry

`PackageAutoUpdateRetry` retries only automatic package updates. A retry is due when all of the following conditions hold:

- The request source is `AUTO`.
- The device state status is `FAILED`.
- The failure reason is one of:
  - `MANAGER_ERROR`
  - `TIMEOUT`
  - `CLOSE_FAILED`
  - `NOT_DELIVERED`
- The retry count has not reached the configured maximum.
- The current enabled policy still exists for the tenant, machine, package manager, and package name.
- The request execution ID still matches the current policy version.

The maximum attempt count is read from `openframe.rmm.software.package-update.retry.max-attempts`. The delay before the next attempt is read from `openframe.rmm.software.package-update.retry.backoff-seconds`.

Before dispatching the retry, the component atomically marks the policy version as retry-scheduled. This prevents a policy that has moved on from producing a retry that can no longer be withdrawn. It then creates a `PackageUpdateDeliverySeed`, schedules it for the backoff time, increments the in-memory retry count, and clears the current deadline so the new attempt can establish its own deadline.

```mermaid
flowchart TD
    Failure["Automatic update failure"] --> Eligible{"Retryable reason and attempts remain?"}
    Eligible -->|"No"| Retain["Keep failed state"]
    Eligible -->|"Yes"| Policy["Load current enabled policy"]
    Policy --> Match{"Policy version matches request?"}
    Match -->|"No"| Retain
    Match -->|"Yes"| Mark["Mark retry scheduled"]
    Mark --> Marked{"Policy update succeeded?"}
    Marked -->|"No"| Retain
    Marked -->|"Yes"| Schedule["Schedule delivery after backoff"]
    Schedule --> Reset["Increment retry and reset deadline"]
```

## Automatic Policy Shutdown

When an automatic update reports `NOT_INSTALLED`, `PackageAutoUpdateRetry` checks the current policy and disables it. The disable operation is guarded by the policy’s last version. If the policy moved to a newer version concurrently, no row is disabled and the component logs that the policy was left enabled.

The disable marker is `package-auto-update`, which identifies why the policy was turned off.

## Request-Level Roll-Up

The processor stores state per tenant, request, and machine. After applying a status or an undelivered failure, it loads all device states for the request and delegates the aggregate decision to `PackageUpdateDeviceStateReducer.rollUpStatus`.

If the aggregate status differs from the request’s current status, the request status and update timestamp are changed and persisted. A missing package-update request is tolerated: device state and execution processing can continue, but no request-level roll-up is written.

```mermaid
flowchart LR
    DeviceOne["Device State 1"] --> Rollup["Reducer Roll-Up"]
    DeviceTwo["Device State 2"] --> Rollup
    DeviceMany["Device State N"] --> Rollup
    Rollup --> RequestStatus["Package Update Request Status"]
```

## Persistence and Collaborators

The module coordinates the following collaborators:

| Collaborator | Responsibility |
|---|---|
| `MachineRepository` | Resolves the machine and supplies the tenant ID. |
| `PackageUpdateDeviceStateRepository` | Loads and saves per-device package-update state. |
| `PackageUpdateRequestRepository` | Loads requests and persists rolled-up request status. |
| `PackageAutoUpdatePolicyRepository` | Validates, marks, and disables automatic-update policies. |
| `DeliveryDispatcher` | Schedules package-update prompts, retries, and forces. |
| `DeliveryTracker` | Finds, completes, and cancels delivery records. |
| `PackageUpdateExecutionRecorder` | Records normal and undelivered execution outcomes. |
| `NatsTopicMachineIdExtractor` | Extracts a machine ID from the status subject. |
| `ObjectMapper` | Deserializes status payloads. |
| `PackageUpdateDeviceStateReducer` | Applies events and derives terminal and aggregate statuses. |
| `PackageUpdateWire` | Builds delivery seeds for normal, approved-force, deadline-force, and retry orders. |

## Failure And Recovery Characteristics

The module is designed for at-least-once message delivery and out-of-order status reporting:

- Malformed or contract-breaking messages are acknowledged after logging because retrying them cannot repair the payload.
- Unexpected processing errors are not acknowledged by the status listener, preserving the opportunity for redelivery.
- Duplicate events are safe because event IDs are compared with the last applied event.
- Older events are safe because event timestamps are compared before reduction.
- Delivery failures are routed through the same state processor as agent status events.
- Retry scheduling is guarded by the current policy version and a repository update before delivery dispatch.
- Delivery callback exceptions are contained by the delivery-failure listener.

## Configuration Reference

| Property | Use | Default |
|---|---|---:|
| `openframe.rmm.software.enabled` | Enables the software-management feature gate. | None in this module |
| `openframe.rmm.software.package-update.enabled` | Enables package-update listeners and processing. | None in this module |
| `openframe.rmm.software.package-update.ask-again-seconds` | Delay before prompting again after a postponed update. | `86400` |
| `openframe.rmm.software.package-update.retry.max-attempts` | Maximum automatic-update retry limit. | Required configuration |
| `openframe.rmm.software.package-update.retry.backoff-seconds` | Delay before an automatic retry is dispatched. | Required configuration |

The two retry properties are injected into `PackageAutoUpdateRetry`; deployments should provide them whenever automatic package updates are enabled.

## Operational Invariants

Maintainers should preserve these invariants when changing the module:

1. A status event must not be applied before machine, request, and device-state context are resolved.
2. Duplicate and stale events must remain non-mutating.
3. A deadline force must not be mistaken for an ordinary undelivered order.
4. Policy validation must occur before scheduling an automatic retry.
5. The policy version must be marked before the retry is dispatched.
6. A delivered order must be closed without prematurely closing a future prompt order.
7. Device-state persistence must precede request-level roll-up so the aggregate reads the latest state.
8. Message acknowledgement behavior must continue to distinguish permanent input errors from unexpected processing failures.

## Summary

Package Update Listeners is the reliability boundary for package-update execution in OpenFrame Client Core. It turns agent status messages and delivery failures into durable device state, maintains request-level status, and manages the timing of prompts, deadline forces, and automatic retries. Its behavior is deliberately split across transport listeners, a stateful processor, and policy-aware retry logic so that duplicate messages, delayed deliveries, device races, and concurrent policy changes do not produce inconsistent package-update outcomes.
