# Package Update Listeners

## Overview

The Package Update Listeners module processes package-update status events for the OpenFrame client. It is implemented in the OpenFrame OSS Library's `openframe-client-core` artifact and runs as part of this repository's `openframe/services/openframe-client` service.

The module connects three concerns:

- Consuming package-update status messages from NATS JetStream.
- Reconciling device state, delivery state, execution history, and request-level status.
- Recovering from delivery and update failures, including policy-controlled automatic retries.

All four components are conditional Spring components. They are active only when both `openframe.rmm.software.enabled` and `openframe.rmm.software.package-update.enabled` are set to `true`.

## Source Components

The implementation comes from `com.openframe.oss:openframe-client-core`. The source files are:

- [`PackageUpdateStatusListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusListener.java) — receives and validates NATS messages.
- [`PackageUpdateStatusProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateStatusProcessor.java) — coordinates state transitions and delivery bookkeeping.
- [`PackageUpdateDeliveryFailureListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageUpdateDeliveryFailureListener.java) — converts undelivered orders into package-update failures.
- [`PackageAutoUpdateRetry`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/packageupdate/PackageAutoUpdateRetry.java) — schedules eligible automatic-update retries and disables policies when a package is absent.

The module relies on shared data, delivery, and NATS types supplied by the OpenFrame OSS Library. Those types include package-update requests and device state documents, package-update wire messages, repositories, delivery tracking, and event dispatching.

## Architecture Overview

The listener is an event-driven adapter around the package-update state model. Incoming agent messages enter through NATS, while delivery failures enter through the Spring application event bus. Both paths converge on `PackageUpdateStatusProcessor`.

```mermaid
flowchart LR
    Agent["OpenFrame Client Agent"] -->|"package-update status"| Nats["NATS JetStream"]
    Nats --> Listener["PackageUpdateStatusListener"]
    Delivery["Delivery Engine"] -->|"DeliveryFailedEvent"| Failure["PackageUpdateDeliveryFailureListener"]
    Listener --> Processor["PackageUpdateStatusProcessor"]
    Failure --> Processor
    Processor --> State["Package Update Device State"]
    Processor --> Request["Package Update Request"]
    Processor --> History["Execution History"]
    Processor --> Tracker["Delivery Tracker"]
    Processor --> Retry["PackageAutoUpdateRetry"]
    Retry --> Dispatcher["Delivery Dispatcher"]
    Dispatcher --> Delivery
```

### Component Responsibilities

| Component | Responsibility | Entry Point |
| --- | --- | --- |
| `PackageUpdateStatusListener` | Subscribes to the package-update status stream, decodes messages, validates required fields, and acknowledges permanent failures. | `handleMessage` |
| `PackageUpdateStatusProcessor` | Loads or creates device state, rejects duplicates and stale events, applies state transitions, manages prompts and deadline forces, records execution history, and rolls state up to the request. | `process` and `failUndelivered` |
| `PackageUpdateDeliveryFailureListener` | Filters delivery-failure events to package updates and closes orders that never reached a device. | `onDeliveryFailed` |
| `PackageAutoUpdateRetry` | Decides whether an automatic update may be retried, marks the policy before dispatch, and schedules the next attempt. | `scheduleIfDue` and `turnOffIfPackageRemoved` |

## NATS Status Ingestion

`PackageUpdateStatusListener` extends the shared `AbstractJetStreamPushListener`. Its subscription contract is defined by `PackageUpdateStatusMessage`:

- Stream: `PackageUpdateStatusMessage.STREAM`.
- Subject filter: `PackageUpdateStatusMessage.SUBJECT_FILTER`.
- Consumer name: `package-update-status-processor-v1`.
- Delivery group: `package-update-status`.
- Delivery subject: `machine.package-update.status.delivery`.

For each message, the listener extracts the machine identifier from the NATS subject, decodes the UTF-8 payload with `ObjectMapper`, and checks that the event contains an event ID, request ID, machine ID, and state.

Malformed JSON, invalid arguments, and incomplete events are treated as permanently bad input and acknowledged so that they do not remain in the consumer's redelivery loop. Unexpected processing failures are logged without acknowledgement, allowing the JetStream delivery mechanism to retry the message according to its configuration.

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

`PackageUpdateStatusProcessor.process` is the main orchestration path:

1. Resolve the machine by the machine ID extracted from the subject. Unknown machines are logged and ignored.
2. Load the device state by tenant, request, and machine, or create an initial `SCHEDULED` state.
3. Reject duplicate events. A duplicate still triggers request roll-up, which repairs an incomplete aggregate without reapplying the event.
4. Reject events older than the last recorded event time.
5. Ignore a late `WAITING` event after the update has already completed.
6. Apply the event to the device state through the package-update reducer.
7. Calculate the next user prompt when the event represents a postponed wait.
8. Schedule the next prompt or withdraw a pending prompt when the state is terminal.
9. Schedule, replace, or cancel the deadline force as required.
10. Close an acknowledged delivery order after a status proves that the order reached the device.
11. Schedule an eligible automatic-update retry or disable an automatic-update policy when appropriate.
12. Record execution history and save the device state.
13. Roll the device status up across all devices belonging to the request.

The processor deliberately performs idempotency checks before applying the reducer. This protects state and execution history from duplicate NATS deliveries and out-of-order device reports.

```mermaid
sequenceDiagram
    participant Nats as NATS JetStream
    participant Listener as Status Listener
    participant Processor as Status Processor
    participant Repos as State and Request Repositories
    participant Delivery as Delivery Services
    participant History as Execution Recorder

    Nats->>Listener: Package-update status
    Listener->>Listener: Decode and validate event
    Listener->>Processor: process(machineId, event)
    Processor->>Repos: Load machine and device state
    Processor->>Processor: Reject duplicate or stale event
    Processor->>Processor: Apply state transition
    Processor->>Delivery: Schedule or cancel prompt and force
    Processor->>History: Record execution outcome
    Processor->>Repos: Save device state
    Processor->>Repos: Roll up request status
    Processor-->>Listener: Return
    Listener->>Nats: Acknowledge message
```

## Prompt And Deadline Coordination

Package updates can have a user-controlled wait period and a later forced-update deadline. The processor keeps these actions ordered:

- A postponed `WAITING` event with a timestamp schedules the next prompt after `askAgainSeconds`. The default is 86,400 seconds when the property is not set.
- A prompt is scheduled only when a request is available. If the state is terminal, a pending prompt for the same request is cancelled.
- A new or changed deadline schedules either an approved force or a deadline force. An approved force is selected when the waiting phase is `APPROVED`; otherwise the deadline force is used.
- If the update completes before the deadline, the deadline force is cancelled.
- If the deadline force completes the update, the original wait order is withdrawn so the two delivery rows do not compete for the result.
- A status event that proves delivery closes an acknowledged delivery order. A pending order is preserved when it represents the next prompt.

This coordination accounts for the agent holding more than one order for a request. In particular, a wait order may report after a deadline force has already completed the update, so late `WAITING` events are ignored after completion.

## Delivery Failure Handling

`PackageUpdateDeliveryFailureListener` receives `DeliveryFailedEvent` from the delivery subsystem and ignores every delivery type except `PACKAGE_UPDATE`.

The listener also distinguishes the deadline-force target. A deadline-force order is already represented by the device update state and is intentionally not closed through the undelivered-order path. For other package-update targets, the listener calls `PackageUpdateStatusProcessor.failUndelivered`.

`failUndelivered` then:

1. Resolves the machine and tenant.
2. Loads or creates the package-update device state.
3. Leaves the state unchanged if the device has already reported an event for the request.
4. Applies an undelivered failure to the state.
5. Offers the failure to automatic retry processing.
6. Records the undelivered execution result.
7. Saves the state and rolls the status up to the request.

Exceptions are contained and logged by the event listener because this callback can run inside a delivery sweep or a delivery-result listener. A failure in package-update closure must not break the surrounding delivery workflow.

## Automatic Update Retry

`PackageAutoUpdateRetry` is enabled by the same two feature properties as the other components. It retries only automatic updates whose current policy still identifies the exact execution.

### Retry Eligibility

A retry is due only when all of the following are true:

- The request exists and its source is `AUTO`.
- The device state is `FAILED`.
- The failure reason is known and retryable.
- The retry count is below the configured maximum.
- The current policy is enabled.
- The policy's package manager, package name, tenant, and last version produce the same automatic-update execution ID as the request.

The retryable reasons are manager error, timeout, close failure, and not delivered. A missing reason is not retried. This is explicit because the retry-reason set does not accept null values.

The maximum attempt count is read from `openframe.rmm.software.package-update.retry.max-attempts`. The delay is read from `openframe.rmm.software.package-update.retry.backoff-seconds`.

### Retry Ordering And Concurrency

The policy is marked as retry-scheduled before a new delivery is dispatched. If the conditional repository update affects no rows, the policy has moved on and the retry is abandoned. This prevents dispatching an attempt that no longer belongs to the current policy version.

When the policy update succeeds, the component creates a package-update delivery seed, schedules it for the backoff time, increments the device retry count, and clears the device deadline so that the new attempt establishes its own deadline.

```mermaid
flowchart TD
    Failure["Failed Automatic Update"] --> Eligible{{"Retryable and Under Limit?"}}
    Eligible -->|"No"| KeepFailed["Keep Failed State"]
    Eligible -->|"Yes"| Policy["Load Current Enabled Policy"]
    Policy --> Match{{"Execution Still Matches?"}}
    Match -->|"No"| Abandon["Do Not Retry"]
    Match -->|"Yes"| Mark["Mark Retry Scheduled"]
    Mark --> Updated{{"Policy Update Succeeded?"}}
    Updated -->|"No"| Abandon
    Updated -->|"Yes"| Schedule["Schedule Delivery After Backoff"]
    Schedule --> Reset["Increment Retry and Reset Deadline"]
```

## Automatic Update Policy Shutdown

When an automatic update reports `NOT_INSTALLED`, `turnOffIfPackageRemoved` checks the same current-policy and execution identity conditions used for retry scheduling. If the policy is still current, it is disabled with the reason `package-auto-update` and the current timestamp.

The policy update is conditional on the policy ID and last version. If no row is changed, the policy has moved on since the report and remains enabled. This protects a newer policy version from being disabled by an older device result.

## State And Request Consistency

The processor maintains two levels of status:

- **Device state:** one state for a tenant, request, and machine. It stores the latest event identity and time, action status, waiting information, retry data, deadline information, and failure details.
- **Request status:** the aggregate status across all device states for the request.

After a valid event or undelivered failure, the processor loads all device states for the request, computes the reducer's rolled-up status, and saves the request only when the aggregate differs from its current status. A missing request is tolerated for device-state processing, but no request-level roll-up occurs.

The event identity and event timestamp provide complementary safeguards:

- The event ID blocks exact duplicates.
- The event timestamp blocks older events that arrive after a newer event.
- The completed-state check blocks a late wait report after a force has completed the update.

## Configuration And Activation

The module has two activation switches:

- `openframe.rmm.software.enabled`
- `openframe.rmm.software.package-update.enabled`

Both must be `true` for the listeners, processor, and retry component to be registered.

The processing behavior also reads these settings:

| Property | Use | Default |
| --- | --- | --- |
| `openframe.rmm.software.package-update.ask-again-seconds` | Delay before scheduling another prompt after a postponed wait. | `86400` in the processor |
| `openframe.rmm.software.package-update.retry.max-attempts` | Upper bound used by automatic-update retry eligibility. | Supplied by application configuration |
| `openframe.rmm.software.package-update.retry.backoff-seconds` | Delay before dispatching an automatic-update retry. | Supplied by application configuration |

The module also depends on the application's NATS connection, JSON object mapper, machine repository, package-update repositories, delivery dispatcher, delivery tracker, and execution recorder. These dependencies are injected by Spring and are not constructed by the listeners themselves.

## Failure And Recovery Semantics

| Situation | Behavior |
| --- | --- |
| Unknown machine | Log and ignore the event or undelivered failure. |
| Missing event identifiers or state | Log, acknowledge, and discard the malformed status. |
| Invalid JSON or invalid argument | Log, acknowledge, and discard the message. |
| Unexpected processing exception | Do not acknowledge the NATS message, allowing delivery retry. |
| Duplicate event | Do not reapply state; re-check request roll-up. |
| Older event | Ignore it. |
| Waiting event after completion | Ignore it. |
| Package-update order never delivered | Convert it to an undelivered failure unless it is a deadline-force target. |
| Retry policy changed since failure | Do not dispatch a retry. |
| Automatic update reports package absent | Disable the still-current matching policy. |
| Delivery callback throws while closing an order | Log the error and protect the surrounding delivery workflow. |

## Operational Observability

The components use structured log prefixes such as `[package-update]` for state changes and recovery decisions. Useful fields include request ID, machine ID, event ID, retry count, due time, deadline, failure reason, and final state.

When investigating a package-update issue, correlate these values in order:

1. The request ID and machine ID identify the device-level state.
2. The event ID and event timestamp show whether a message was applied, duplicated, or rejected as stale.
3. The delivery target and dispatch state show whether the order reached the device.
4. The failure reason determines whether automatic retry is possible.
5. The policy ID, last version, and execution ID determine whether the retry still belongs to the current automatic-update policy.
6. The rolled-up request status shows the aggregate result across devices.

## Design Summary

Package Update Listeners is intentionally narrow: it does not implement package installation on the device. Instead, it provides the server-side event and delivery boundary that turns agent reports into durable state, coordinates follow-up orders, and keeps request-level status consistent.

Its most important design properties are:

- Feature-gated activation prevents package-update processing when the capability is disabled.
- Explicit validation and acknowledgement rules prevent malformed messages from being retried forever.
- Duplicate, stale, and late-wait protections make event processing idempotent.
- Delivery tracking and device state are coordinated so prompts, deadline forces, and retries do not leave conflicting orders behind.
- Automatic retries are guarded by conditional policy updates and execution identity checks, preventing obsolete policy versions from generating work.
- Request roll-up is performed after both normal status events and undelivered-order failures, keeping aggregate status aligned with device state.
