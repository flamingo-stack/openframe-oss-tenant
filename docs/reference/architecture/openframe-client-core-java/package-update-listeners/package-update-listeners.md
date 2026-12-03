# Package Update Listeners

## Purpose

The Package Update Listeners module processes package-update lifecycle events for the OpenFrame client service. It consumes package-update status messages from NATS JetStream, applies them to per-device state, records execution history, maintains delivery tracking, and rolls device outcomes up to the package-update request.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library and runs in this repository's `openframe/services/openframe-client` service. The documented source files are pinned to the OpenFrame OSS Library revision exposed in the component metadata.

## Architecture Overview

The module has four cooperating responsibilities:

- **Status ingestion**: `PackageUpdateStatusListener` receives and validates agent status messages.
- **State orchestration**: `PackageUpdateStatusProcessor` applies events, handles delivery state, schedules prompts or deadline forces, and updates request roll-ups.
- **Automatic retry**: `PackageAutoUpdateRetry` conditionally reschedules retryable automatic updates and disables policies when a package is no longer installed.
- **Undelivered-order closure**: `PackageUpdateDeliveryFailureListener` converts delivery failures into terminal device outcomes, except for deadline-force orders that are already represented by the device-side update flow.

```mermaid
flowchart LR
    Agent["OpenFrame Client Agent"] -->|"package-update status"| Nats["NATS JetStream"]
    Nats --> Listener["Package Update Status Listener"]
    Listener --> Processor["Package Update Status Processor"]
    Processor --> State["Device State Repository"]
    Processor --> Request["Request Repository"]
    Processor --> History["Execution Recorder"]
    Processor --> Delivery["Delivery Dispatcher and Tracker"]
    Processor --> Retry["Package Auto Update Retry"]
    Delivery --> Agent
    Failure["Delivery Failed Event"] --> FailureListener["Delivery Failure Listener"]
    FailureListener --> Processor
```

## Runtime Activation

All four components are Spring components guarded by the same feature gate. They are active only when both of these properties are `true`:

- `openframe.rmm.software.enabled`
- `openframe.rmm.software.package-update.enabled`

When either property is disabled, the listeners and retry component are not registered by Spring.

## Event Ingestion and Validation

`PackageUpdateStatusListener` extends the shared JetStream push-listener base. It subscribes to the package-update status stream and filter subject exposed by `PackageUpdateStatusMessage`. It uses the following consumer and delivery identifiers:

- Consumer: `package-update-status-processor-v1`
- Delivery group: `package-update-status`
- Delivery subject: `machine.package-update.status.delivery`

For every message, it extracts the machine identifier from the NATS subject and deserializes the payload. An event is considered complete only when it contains an event ID, request ID, machine ID, and state. Incomplete or malformed messages are acknowledged and rejected so they do not retry indefinitely. Unexpected processing failures are left unacknowledged, allowing the JetStream delivery policy to retry them.

See the detailed [Package Update Listeners implementation](package_update_listeners.md) for the component-level behavior and source references.

## State Processing Flow

The processor first resolves the machine and tenant, then loads or creates the device state for the request. It protects the state machine from repeated or out-of-order events:

1. Duplicate event IDs trigger a request roll-up recheck without applying the event again.
2. Events older than the last recorded event time are ignored.
3. A `WAITING` event received after completion is ignored because a deadline force may have completed the update first.
4. Valid events are reduced into device state and may schedule the next user prompt or a deadline force.
5. Delivered orders are closed in the delivery tracker once the device has reported on them.
6. Execution history is recorded and the device state is persisted.
7. All device states for the request are aggregated into the request-level status.

```mermaid
flowchart TD
    Start["Status event arrives"] --> Machine["Resolve machine and tenant"]
    Machine --> Load["Load or create device state"]
    Load --> Duplicate{"Duplicate event?"}
    Duplicate -->|"Yes"| Rollup["Recheck request roll-up"]
    Duplicate -->|"No"| Stale{"Older than last event?"}
    Stale -->|"Yes"| Ignore["Ignore event"]
    Stale -->|"No"| Completed{"Waiting after completion?"}
    Completed -->|"Yes"| Ignore
    Completed -->|"No"| Reduce["Reduce device state"]
    Reduce --> Schedule["Schedule prompt or deadline force"]
    Schedule --> Close["Close delivered order when acknowledged"]
    Close --> Record["Record execution and save state"]
    Record --> RequestStatus["Roll up request status"]
```

## Delivery and Deadline Coordination

A package update can have a waiting order, a later prompt, and a deadline force. The processor coordinates these representations through the shared delivery dispatcher and tracker:

- A postponed waiting event schedules another prompt after `openframe.rmm.software.package-update.ask-again-seconds`, defaulting to 86,400 seconds.
- A deadline schedules either an approved force or a regular deadline force.
- A terminal state cancels a still-pending prompt or deadline force when it is no longer needed.
- Once a status proves that an order reached the device, an acknowledged delivery row is marked done.
- When a deadline force completes the update, the original waiting order is withdrawn so it does not wait for a second result.

## Automatic Retry Behavior

Automatic updates retry only for configured, retryable failures such as manager errors, timeouts, close failures, or orders that were not delivered. Retries are bounded by `openframe.rmm.software.package-update.retry.max-attempts` and delayed by `openframe.rmm.software.package-update.retry.backoff-seconds`.

Before dispatching a retry, the policy is checked for the same tenant, machine, package manager, package name, enabled state, and auto-update execution ID. The policy is marked as having a retry scheduled before the delivery is created, preventing a stale retry from being dispatched after the policy changes. If an automatic update reports that the package is not installed, the matching policy can be disabled using the `package-auto-update` actor marker.

## Failure Handling and Acknowledgement

Delivery failures are handled separately from agent status messages. `PackageUpdateDeliveryFailureListener` accepts only `PACKAGE_UPDATE` delivery events. Deadline-force targets are not converted into undelivered failures because the force row is part of the device-side completion flow. Other failures call `PackageUpdateStatusProcessor.failUndelivered`.

The processor ignores an undelivered failure when a device status has already been recorded. Otherwise it applies an undelivered failure state, records the result, persists the state, and rolls the request status up. Exceptions are contained by the event listener and logged with the request and machine identifiers.

## Configuration and Dependencies

The module relies on the following runtime contracts:

- NATS JetStream connection and package-update subjects from the OpenFrame OSS Library.
- Machine, package-update request, and package-update device-state repositories.
- Delivery dispatch and tracking services for scheduling, cancellation, and completion.
- Package auto-update policy repository for retry concurrency and policy validation.
- Jackson object mapping for status payloads.
- Feature properties described in [Runtime Activation](#runtime-activation).

The source implementation is in the OpenFrame OSS Library:

- [PackageAutoUpdateRetry.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageAutoUpdateRetry.java)
- [PackageUpdateDeliveryFailureListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateDeliveryFailureListener.java)
- [PackageUpdateStatusListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusListener.java)
- [PackageUpdateStatusProcessor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusProcessor.java)

## Operational Considerations

- Keep the NATS consumer and delivery subject stable unless the corresponding stream and routing configuration are migrated together.
- Treat malformed messages as contract violations; they are acknowledged intentionally and therefore will not be retried.
- Investigate repeated unexpected processing exceptions, since those messages remain eligible for redelivery.
- Tune retry limits and backoff with the package-update policy and delivery timeout behavior so retries do not overlap active attempts.
- Preserve request and machine identifiers in logs when diagnosing roll-up or delivery races.
