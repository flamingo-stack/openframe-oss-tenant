# Listener Command Package Update

The Listener Command Package Update module accepts package-update commands delivered to an OpenFrame client, validates whether the requested package manager is supported on the device, and places valid requests into the package-update order workflow. It is a command handler in the OpenFrame client runtime, supplied by the `openframe_agent_lib` implementation in the OpenFrame OSS Library.

The handler does not perform the package installation itself. Instead, it records or reuses an order, returns a deferred command outcome when work remains, and lets the package-manager update services publish the eventual status. Unsupported package managers are rejected immediately.

## Module Location and Runtime Ownership

The implementation is defined in [`package_update.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/package_update.rs). The OpenFrame OSS Tenant runs this client library through its client service and consumes the related package-update model and service components from the same library artifact.

The repository ecosystem pins the OpenFrame OSS Library Maven artifacts at version `7.0.11` and consumes the Rust `openframe_agent_lib` artifact at version `v0.0.5`. The source link above identifies the implementation represented by this module documentation.

## Responsibilities

The Listener Command Package Update module has five focused responsibilities:

1. **Identify commands** using the package-update command kind and machine-specific subject.
2. **Accept command delivery** through the common command-handler lifecycle.
3. **Validate package-manager support** before creating an order.
4. **Submit or reconcile an order** with the package-update `OrderStore`.
5. **Translate order state into delivery outcomes**, while delegating status publication and supersession reporting to specialized services.

It deliberately does not own package-manager execution, installation sequencing, restart decisions, or final status serialization. Those concerns belong to the package-manager update services and status models that surround the handler.

## Architecture Overview

```mermaid
flowchart LR
    CommandBus["Command Listener"] --> Handler["PackageUpdateHandler"]
    Handler --> Message["PackageUpdateMessage"]
    Handler --> Support["Package Manager Support Check"]
    Handler --> Orders["OrderStore"]
    Handler --> Status["StatusReporter"]
    Handler --> Results["DeliveryResults"]
    Orders --> Runner["Package Update Run Manager"]
    Runner --> Manager["Platform Package Manager"]
    Runner --> Status
    Status --> StatusStream["Package Update Status Stream"]
    Results --> DeliveryStream["Delivery Result Stream"]
```

### Main Collaborators

| Collaborator | Role in the update-command path |
| --- | --- |
| `CommandHandler` | Common command contract implemented by `PackageUpdateHandler`. It supplies the begin, delivery-ownership, and execution lifecycle. |
| `PackageUpdateMessage` | Incoming command containing the package reference, update mode, request identifier, source, and optional countdown. |
| `ManagerId` and `is_supported` | Resolve the package to a package-manager identity and determine whether that manager is available on the device. |
| `OrderStore` | Persist and reconcile pending package-update orders for a machine. |
| `Submitted` | Describes order-submission outcomes such as accepted, attached, stale, failed, or superseded. |
| `StatusReporter` | Publishes rejection and supersession information on the package-update status channel. |
| `DeliveryResults` | Completes or reconciles delivery-result reporting when an older order is superseded. |
| `Package Update Run Manager` | Downstream service that processes stored orders and coordinates actual package-manager work. |

## Handler Contract

`PackageUpdateHandler` is cloneable and stores three shared collaborators:

- `orders: Arc<OrderStore>` for durable order tracking.
- `status: StatusReporter` for status-stream reporting.
- `results: DeliveryResults` for delivery-result reconciliation.

Its constructor is:

```rust
pub fn new(
    orders: Arc<OrderStore>,
    status: StatusReporter,
    results: DeliveryResults,
) -> Self
```

The handler implements `CommandHandler` with the following contract values:

| Contract element | Value or behavior |
| --- | --- |
| Command type | `PackageUpdateMessage` |
| Guard type | `()`; no additional guard is required before execution |
| Command kind | `PACKAGE_UPDATE_KIND` |
| Deferred delivery type | `Some(PACKAGE_UPDATE_DELIVERY_TYPE)` |
| Subject | `machine.{machine_id}.{PACKAGE_UPDATE_KIND}` |
| Begin phase | Always returns `Begin::Accepted(())` |

The begin phase performs no package validation. Validation and order submission happen in `run`, where the complete command and delivery reference are available.

## Command Processing Flow

```mermaid
flowchart TD
    Start["Receive package-update command"] --> Begin["Accept command lifecycle"]
    Begin --> Resolve["Resolve ManagerId from package"]
    Resolve --> Supported{"Manager supported?"}
    Supported -->|"No"| Reject["Report NotSupported failure"]
    Reject --> Done["Return Done"]
    Supported -->|"Yes"| Countdown["Calculate countdown"]
    Countdown --> Submit["Submit order to OrderStore"]
    Submit --> Decision{"Submission result"}
    Decision -->|"Accepted"| Deferred["Return Deferred"]
    Decision -->|"Attached"| Deferred
    Decision -->|"Superseded"| Reconcile["Report supersession and delivery result"]
    Reconcile --> Deferred
    Decision -->|"Stale"| Applied["Return Done"]
    Decision -->|"AlreadyFailed"| Failed["Return Failed"]
    Decision -->|"Store error"| Failed
```

### 1. Delivery Identification

The common listener routes a command to the handler using the machine-specific subject generated by `subject(machine_id)`. The handler also declares a deferred delivery type, allowing the command system to distinguish an order that is still being processed from a command that has completed synchronously.

### 2. Initial Acceptance

`begin` always returns `Begin::Accepted(())`. This indicates that the handler can process the command structurally. It does not imply that the package manager is supported or that an update was scheduled.

### 3. Package-Manager Support Check

`run` resolves a `ManagerId` from `command.package` and calls `is_supported(manager)`. When the manager is unavailable on the current device, the handler:

1. Calls `StatusReporter::report_rejected` with `FailReason::NotSupported`.
2. Includes a message identifying the unsupported manager.
3. Returns `Outcome::Done` because no deferred order exists.

This immediate rejection prevents unsupported work from entering the order store.

### 4. Order Submission

Supported requests are submitted with:

- The machine identifier.
- A cloned `DeliveryRef`.
- The current timestamp from `now_secs()`.
- The complete `PackageUpdateMessage`.
- The calculated countdown.

The `OrderStore` is responsible for deciding whether the request is new, duplicates a pending request, is stale, has already failed, or supersedes an older request.

### 5. Outcome Mapping

| `OrderStore::submit` result | Handler behavior | Returned outcome |
| --- | --- | --- |
| `Submitted::Accepted` | New order remains pending. | `Outcome::Deferred` |
| `Submitted::Attached` | Reuses the existing pending order and its eventual answer. | `Outcome::Deferred` |
| `Submitted::AlreadyFailed` | Explains that a retry must use a new dispatch. | `Outcome::Failed` |
| `Submitted::Stale` | Treats the request as already applied. | `Outcome::Done` |
| `Submitted::Superseded(old)` | Reports the old request as superseded through `supersede`, then keeps the new order pending. | `Outcome::Deferred` |
| Error | Converts the error to a formatted failure message. | `Outcome::Failed` |

## Countdown Policy

The private `countdown_for` function applies the scheduling contract for update orders.

| Condition | Countdown |
| --- | ---: |
| `UpdateMode::Wait` | `0` seconds |
| Force-style request without a countdown | `300` seconds by default |
| User-originated request with an explicit countdown of `0` | `0` seconds |
| Any other explicit countdown below `60` seconds | Clamped to `60` seconds |
| Any explicit countdown above `1800` seconds | Clamped to `1800` seconds |
| Explicit value within the allowed range | Preserved |

The constants are:

```rust
const DEFAULT_COUNTDOWN_SECS: u64 = 300;
const MIN_COUNTDOWN_SECS: u64 = 60;
const MAX_COUNTDOWN_SECS: u64 = 1800;
```

The zero-countdown exception is intentionally restricted to a user-originated request, determined by `command.source.is_user()`. A non-user request that supplies zero is clamped to the minimum. Values that are clamped produce a warning containing the request identifier, requested value, and effective value.

## Deferred Delivery and Recovery

The handler exposes pending delivery identifiers through `owed_deliveries(machine_id)`. It queries `OrderStore::pending(machine_id)`, flattens the deliveries attached to each pending order, and returns their `dispatch_id` values as a set.

This behavior supports recovery after listener restart or reconnect:

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Handler as PackageUpdateHandler
    participant Store as OrderStore
    participant Runner as Update Run Manager
    participant Stream as Status Stream
    Listener->>Handler: Receive package update
    Handler->>Store: Submit order and delivery reference
    Store-->>Handler: Accepted or Attached
    Handler-->>Listener: Deferred outcome
    Listener->>Handler: Restore owed deliveries
    Handler->>Store: Read pending deliveries
    Store-->>Handler: Pending dispatch identifiers
    Runner->>Store: Process pending order
    Runner->>Stream: Publish terminal status
```

An attached request does not create parallel work. It points the new delivery at the already pending order, preserving one update operation while allowing the caller to receive the eventual result.

## Supersession Semantics

A newer request can supersede an older order. In that case, `OrderStore::submit` returns `Submitted::Superseded(old)`. The handler then calls `supersede(&self.status, &self.results, machine_id, old)` before returning `Outcome::Deferred` for the new request.

Supersession therefore has two distinct effects:

- The old request is reconciled through the package-update status and delivery-result paths.
- The new request remains pending and is processed as the active order.

The handler logs the old request identifier to make this transition observable without treating the new request as a failure.

## State and Data Ownership

The module is intentionally thin and separates transient command handling from durable update state:

```mermaid
flowchart TD
    Input["PackageUpdateMessage"] --> Handler["PackageUpdateHandler"]
    Handler --> Order["Stored Package Update Order"]
    Order --> Pending["Pending delivery set"]
    Order --> Processing["Package update processing"]
    Processing --> Terminal["Done, failed, or waiting status"]
    Terminal --> Status["StatusReporter"]
    Terminal --> Delivery["DeliveryResults"]
```

- The incoming message is immutable input to the handler.
- The order store owns pending-order identity, timestamps, deliveries, and reconciliation decisions.
- The package-update run manager owns execution after submission.
- Status and delivery services own external reporting.
- The handler owns only the routing, support gate, countdown calculation, and outcome translation.

## Failure and Idempotency Behavior

The implementation provides several safeguards:

- **Unsupported-manager rejection:** unsupported package types never enter the update queue.
- **Duplicate attachment:** repeated delivery of a pending request attaches to existing work rather than starting another update.
- **Stale detection:** a request already applied is completed without repeating the operation.
- **Already-failed protection:** a failed dispatch cannot be silently replayed under the same dispatch identity.
- **Supersession reconciliation:** newer requests replace older pending intent while the old delivery is explicitly reported.
- **Countdown bounds:** forced updates cannot request an arbitrarily short or long delay.
- **Pending-delivery recovery:** owed delivery identifiers can be reconstructed from stored orders after interruption.

## Observability

The handler uses structured tracing at important reconciliation points:

- An attached request logs its delivery sequence and explains that a pending answer is reused.
- A stale request logs its delivery sequence and identifies that the update was already applied.
- A superseding request logs the superseded request identifier.
- An out-of-range countdown emits a warning with the request identifier, requested value, and clamped value.

Immediate unsupported-package failures are reported through `StatusReporter`, while storage and processing failures are returned as command failures.

## Testing Considerations

The source file includes a colocated test module through `package_update_tests.rs`. Tests for this module should cover the externally visible policy rather than implementation details:

- Subject and command-kind routing.
- Acceptance during the begin phase.
- Unsupported package-manager rejection.
- Default countdown behavior.
- Wait-mode zero countdown.
- User-only zero-countdown behavior.
- Minimum and maximum countdown clamping.
- Accepted and attached order submissions.
- Stale and already-failed order handling.
- Supersession reporting.
- Conversion of order-store errors into failed outcomes.
- Reconstruction of owed deliveries from pending orders.

## Operational Summary

The Listener Command Package Update module is the admission and reconciliation boundary for package-update commands in the OpenFrame client. It performs inexpensive validation, normalizes scheduling intent, and delegates durable execution to the package-manager update pipeline. Its most important operational property is that a command delivery is not equated with an installation: accepted work is deferred, duplicate work is attached, stale work is completed, unsupported work is rejected, and superseded work is explicitly reconciled.
