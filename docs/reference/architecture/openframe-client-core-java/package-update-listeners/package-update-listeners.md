# Package Update Listeners

## Overview

The Package Update Listeners module is the event-driven backend boundary for software package updates. It runs from the OpenFrame OSS Library `openframe-client-core` artifact inside this repository's `openframe/services/openframe-client` service.

The module has four responsibilities:

- Consume package-update status events from NATS JetStream.
- Apply validated device results to package-update state and execution history.
- Reconcile delivery orders, prompts, deadline forces, and request-level status.
- Close undelivered updates and retry eligible automatic updates safely.

All four Spring components are active only when both `openframe.rmm.software.enabled` and `openframe.rmm.software.package-update.enabled` are `true`.

## Source Components

The implementation is supplied by `com.openframe.oss:openframe-client-core`. The source files are:

- [`PackageUpdateStatusListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusListener.java) — receives and validates NATS status messages.
- [`PackageUpdateStatusProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusProcessor.java) — coordinates state transitions and delivery bookkeeping.
- [`PackageUpdateDeliveryFailureListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateDeliveryFailureListener.java) — handles package-update delivery failures.
- [`PackageAutoUpdateRetry`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageAutoUpdateRetry.java) — schedules policy-controlled automatic retries and disables obsolete policies.

The shared library also supplies the package-update message types, repositories, delivery dispatcher and tracker, execution recorder, and state reducer used by these listeners.

## Architecture Overview

NATS status events and delivery-failure events converge on the status processor. The processor persists device state, records execution history, updates delivery state, and rolls device outcomes up into the package-update request.

```mermaid
flowchart LR
    Agent["OpenFrame Client Agent"] -->|"package-update status"| Nats["NATS JetStream"]
    Nats --> Listener["PackageUpdateStatusListener"]
    Delivery["Delivery Engine"] -->|"DeliveryFailedEvent"| Failure["PackageUpdateDeliveryFailureListener"]
    Listener --> Processor["PackageUpdateStatusProcessor"]
    Failure --> Processor
    Processor --> State["Device State Repository"]
    Processor --> Request["Request Repository"]
    Processor --> History["Execution Recorder"]
    Processor --> Tracker["Delivery Tracker"]
    Processor --> Retry["PackageAutoUpdateRetry"]
    Retry --> Dispatcher["Delivery Dispatcher"]
    Dispatcher --> Delivery
```

### Component Responsibilities

| Component | Responsibility | Main entry points |
| --- | --- | --- |
| `PackageUpdateStatusListener` | Subscribes to JetStream, decodes payloads, validates required fields, and acknowledges permanent input failures. | `handleMessage` |
| `PackageUpdateStatusProcessor` | Applies idempotent state transitions, manages prompts and deadline forces, records results, and rolls status up to the request. | `process`, `failUndelivered` |
| `PackageUpdateDeliveryFailureListener` | Filters delivery events and converts undelivered package-update orders into failures. | `onDeliveryFailed` |
| `PackageAutoUpdateRetry` | Checks retry eligibility, marks the current policy, schedules a later attempt, and disables policies for removed packages. | `scheduleIfDue`, `turnOffIfPackageRemoved` |

## NATS Status Ingestion

`PackageUpdateStatusListener` extends the shared `AbstractJetStreamPushListener`. Its subscription contract is defined by `PackageUpdateStatusMessage`:

- Stream: `PackageUpdateStatusMessage.STREAM`.
- Subject filter: `PackageUpdateStatusMessage.SUBJECT_FILTER`.
- Consumer: `package-update-status-processor-v1`.
- Delivery group: `package-update-status`.
- Delivery subject: `machine.package-update.status.delivery`.

For every message, the listener extracts the machine ID from the subject, decodes the UTF-8 payload with `ObjectMapper`, and requires an event ID, request ID, machine ID, and state.

Malformed JSON, invalid arguments, and incomplete events are permanently invalid. They are logged and acknowledged so they do not remain in a redelivery loop. Unexpected processing failures are logged without acknowledgement, allowing JetStream redelivery.

```mermaid
flowchart TD
    Start["NATS Message"] --> Decode["Decode UTF-8 Payload"]
    Decode --> Extract["Extract Machine ID"]
    Extract --> Validate{{"Complete Event?"}}
    Validate -->|"No"| AckBad["Log and Acknowledge"]
    Validate -->|"Yes"| Process["Call Status Processor"]
    Process --> AckGood["Acknowledge"]
    Process --> Unexpected["Unexpected Failure"]
    Unexpected --> Redeliver["Leave Unacknowledged for Redelivery"]
```

## Status Processing Lifecycle

`PackageUpdateStatusProcessor.process` performs the following sequence:

1. Resolve the machine by machine ID. Unknown machines are logged and ignored.
2. Load state by tenant, request, and machine, or create an initial `SCHEDULED` state.
3. Reject duplicate events. A duplicate still rechecks request roll-up.
4. Reject events older than the last event timestamp.
5. Ignore a late `WAITING` event after the update is already completed.
6. Apply the event through the package-update state reducer.
7. Calculate the next prompt for a postponed wait.
8. Schedule the next prompt or cancel a pending prompt when the state is terminal.
9. Schedule, replace, or cancel the deadline force.
10. Close an acknowledged delivery order after a status proves delivery.
11. Schedule an eligible automatic retry or disable an automatic-update policy when required.
12. Record execution history and save device state.
13. Recompute and persist the request-level aggregate status.

These checks make the processing path idempotent: duplicate NATS deliveries do not repeat state transitions or history records, and out-of-order reports cannot overwrite newer state.

```mermaid
sequenceDiagram
    participant Nats as NATS JetStream
    participant Listener as Status Listener
    participant Processor as Status Processor
    participant Repos as State and Request Repositories
    participant Delivery as Delivery Services
    participant History as Execution Recorder

    Nats->>Listener: Package-update status
    Listener->>Listener: Decode and validate
    Listener->>Processor: process(machineId, event)
    Processor->>Repos: Load machine and device state
    Processor->>Processor: Reject duplicate or stale event
    Processor->>Processor: Apply state transition
    Processor->>Delivery: Schedule or cancel prompt and force
    Processor->>History: Record execution outcome
    Processor->>Repos: Save state and roll up request
    Processor-->>Listener: Return
    Listener->>Nats: Acknowledge message
```

## Prompt And Deadline Coordination

A package update can have a user-controlled wait period followed by a forced-update deadline. The processor keeps these delivery actions consistent:

- A postponed `WAITING` event schedules another prompt after `askAgainSeconds`. The processor default is `86400` seconds.
- A prompt is scheduled only when the request is available.
- When the state becomes terminal, a pending prompt for that request is cancelled.
- A new or changed deadline schedules an approved force when the waiting phase is `APPROVED`; otherwise it schedules a deadline force.
- If the update finishes before the deadline, the force is cancelled.
- If the force completes the update, the original wait order is withdrawn.
- A status proving that an order arrived closes an acknowledged delivery row, while a pending row for the next prompt is retained.

This design accounts for the agent temporarily holding both a wait order and a deadline-force order. A late wait result after force completion is ignored rather than being allowed to reopen the update.

## Delivery Failure Handling

`PackageUpdateDeliveryFailureListener` receives `DeliveryFailedEvent` from the delivery subsystem and ignores events whose type is not `PACKAGE_UPDATE`.

Deadline-force targets are handled specially. The force is already represented by package-update state, so the listener logs the failure and does not pass it through the undelivered-order path. Other package-update failures call `PackageUpdateStatusProcessor.failUndelivered`.

`failUndelivered` then:

1. Resolves the machine and tenant.
2. Loads or creates device state.
3. Leaves state unchanged if the device has already reported an event for the request.
4. Applies an undelivered failure.
5. Offers the failure to automatic retry processing.
6. Records the undelivered result.
7. Saves state and rolls the result up to the request.

The event listener catches and logs exceptions because it can run inside a delivery sweep or delivery-result callback. Package-update cleanup must not break the surrounding delivery workflow.

## Automatic Update Retry

`PackageAutoUpdateRetry` retries only automatic updates whose current policy still identifies the same execution. A retry is eligible when:

- The request source is `AUTO`.
- Device state is `FAILED`.
- The failure reason is known and retryable.
- The retry count is below the configured maximum.
- The current policy is enabled.
- Tenant, package manager, package name, and policy version produce the same automatic-update execution ID as the request.

The retryable reasons are manager error, timeout, close failure, and not delivered. A missing reason is not retried.

The component reads `openframe.rmm.software.package-update.retry.max-attempts` and `openframe.rmm.software.package-update.retry.backoff-seconds`. It conditionally marks the policy as retry-scheduled before dispatching a new delivery. If that conditional update affects no rows, the policy moved on and no retry is sent. After a successful mark, the component schedules a new package-update delivery, increments the retry count, and clears the deadline so the new attempt can establish its own deadline.

```mermaid
flowchart TD
    Failed["Failed Automatic Update"] --> Eligible{{"Retryable and Under Limit?"}}
    Eligible -->|"No"| Keep["Keep Failed State"]
    Eligible -->|"Yes"| Policy["Load Current Enabled Policy"]
    Policy --> Match{{"Execution Still Matches?"}}
    Match -->|"No"| Abandon["Do Not Retry"]
    Match -->|"Yes"| Mark["Mark Retry Scheduled"]
    Mark --> Updated{{"Policy Update Succeeded?"}}
    Updated -->|"No"| Abandon
    Updated -->|"Yes"| Schedule["Schedule After Backoff"]
    Schedule --> Reset["Increment Retry and Reset Deadline"]
```

## Automatic Policy Shutdown

When an automatic update reports `NOT_INSTALLED`, `turnOffIfPackageRemoved` checks the current policy and execution identity. If the policy is still current, it disables the policy with the reason `package-auto-update` and the current timestamp.

The update is conditional on policy ID and last version. If no row changes, a newer policy has superseded the report, so the newer policy remains enabled.

## State And Request Consistency

The processor maintains two levels of status:

- **Device state:** one record for a tenant, request, and machine. It stores event identity and time, action status, waiting information, retry data, deadlines, and failure details.
- **Request status:** an aggregate over all device states belonging to the request.

After a valid event or undelivered failure, the processor loads all device states, computes the reducer's rolled-up status, and saves the request only when the aggregate differs. Missing requests are tolerated during device-state processing, but no request-level roll-up occurs.

The event ID blocks exact duplicates, the event timestamp blocks older events, and the completed-state check blocks a late wait report after a force has completed the update.

## Configuration And Activation

| Property | Purpose | Default |
| --- | --- | --- |
| `openframe.rmm.software.enabled` | Enables the software feature family. | Required to be `true` |
| `openframe.rmm.software.package-update.enabled` | Enables package-update listeners and processing. | Required to be `true` |
| `openframe.rmm.software.package-update.ask-again-seconds` | Delay before another prompt after a postponed wait. | `86400` |
| `openframe.rmm.software.package-update.retry.max-attempts` | Maximum automatic-update retry limit. | Application configuration |
| `openframe.rmm.software.package-update.retry.backoff-seconds` | Delay before an automatic retry. | Application configuration |

The components receive their NATS connection, object mapper, machine repository, package-update repositories, delivery dispatcher, delivery tracker, and execution recorder through Spring dependency injection.

## Failure And Recovery Semantics

| Situation | Behavior |
| --- | --- |
| Unknown machine | Log and ignore the event or undelivered failure. |
| Missing identifiers or state | Log, acknowledge, and discard the status. |
| Invalid JSON or argument | Log, acknowledge, and discard the message. |
| Unexpected processing exception | Leave the NATS message unacknowledged for redelivery. |
| Duplicate event | Do not reapply state; recheck request roll-up. |
| Older event | Ignore it. |
| Waiting event after completion | Ignore it. |
| Package-update order not delivered | Convert it to an undelivered failure unless it is a deadline-force target. |
| Current policy changed | Do not dispatch a retry or disable the newer policy. |
| Retryable automatic-update failure | Schedule a later attempt while the retry limit allows. |
| Package reported as not installed | Disable the matching automatic-update policy. |

## Runtime Dependencies And Boundaries

This module is implemented in the upstream OpenFrame OSS Library and consumed at runtime by this repository's `openframe-client` service. The tenant repository supplies the service assembly and configuration; the library supplies the listener implementation and shared package-update domain, NATS, persistence, and delivery abstractions.

The module does not expose an HTTP endpoint. Its inbound interfaces are NATS JetStream status messages and Spring application delivery-failure events. Its outbound effects are persistence updates, execution-history records, delivery scheduling or cancellation, acknowledgements, and request-level status changes.

## Operational Notes

When diagnosing a package update, correlate the machine ID, request ID, and event ID across listener, processor, delivery, and execution-history logs. Pay particular attention to whether a failure was an undelivered order, a device-reported failure, a duplicate event, or a stale event. For automatic updates, compare the policy's last version and execution ID before attributing a missing retry to the listener.
