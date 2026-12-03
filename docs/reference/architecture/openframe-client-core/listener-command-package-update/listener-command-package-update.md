# Listener Command Package Update

The Listener Command Package Update module is the command-handler boundary for package update requests received by an OpenFrame client. It validates whether the requested package manager is available on the device, normalizes the requested execution countdown, submits the request to the persistent package-update order store, and converts the submission result into the listener's delivery outcome.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of the client included by OpenFrame OSS Tenant. The source file is [package_update.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/package_update.rs).

## Purpose And Scope

This module coordinates the first stage of a package update:

- Accept a `PackageUpdateMessage` from the command listener.
- Associate the request with the machine and delivery reference.
- Reject package managers that are not supported on the current device.
- Persist or attach the request to an existing package-update order.
- Defer the delivery response when the package update must finish asynchronously.
- Handle duplicate, stale, already-failed, and superseded requests.
- Publish rejection or supersession information through the package-update status and delivery-result services.

The module does not install packages itself. Installation, order progression, restart coordination, and final status reporting are delegated to the package-manager package-update services.

## Module Position In The Client

The handler belongs to the `openframe-client-core` package in OpenFrame OSS Library. OpenFrame OSS Tenant consumes that client library at the pinned `openframe_agent_lib` version recorded by the repository ecosystem configuration.

```mermaid
flowchart LR
    CommandBus["Command Listener"] --> Handler["Package Update Handler"]
    Handler --> Support["Package Manager Support Check"]
    Handler --> Orders["Package Update Order Store"]
    Orders --> Runner["Package Update Run Manager"]
    Runner --> Managers["Package Manager Implementations"]
    Handler --> Status["Package Update Status Reporter"]
    Handler --> Results["Delivery Results"]
```

The handler is one of several command handlers. Its role is narrower than the command listener: the listener dispatches a message to the handler, while this module decides whether the package-update request is accepted, deferred, completed as stale, or rejected.

## Core Components

### Package Update Handler

`PackageUpdateHandler` is a cloneable, thread-safe command handler with three dependencies:

| Dependency | Role |
| --- | --- |
| `Arc<OrderStore>` | Stores pending package-update orders and tracks their delivery references. |
| `StatusReporter` | Emits package-update rejection and supersession status events. |
| `DeliveryResults` | Completes or settles delivery-related results when an old order is superseded. |

The handler implements the shared `CommandHandler` contract with `PackageUpdateMessage` as its command type and no additional guard state.

### Constructor

`PackageUpdateHandler::new` receives the order store, status reporter, and delivery-results service, then retains them for the lifetime of the handler. Construction does not start a worker or submit a request; asynchronous processing begins when the command listener invokes `run`.

### Command Identity

The handler identifies itself with the package-update command kind and declares a deferred delivery type. Its subject is generated as follows:

```text
machine.<machine_id>.<package_update_kind>
```

The exact kind and delivery-type values come from the shared package-update model constants. This keeps subscription and response routing consistent with the rest of the client command protocol.

## Request Processing Flow

The following flow describes `begin`, `run`, and the order-store submission outcomes.

```mermaid
flowchart TD
    Start["Package Update Message Arrives"] --> Begin["Begin: Accept Command"]
    Begin --> Manager["Resolve Manager ID From Package"]
    Manager --> Supported{"Manager Supported?"}
    Supported -->|"No"| Reject["Report Not Supported"]
    Reject --> Done["Return Done"]
    Supported -->|"Yes"| Countdown["Calculate Countdown"]
    Countdown --> Submit["Submit Order With Delivery Reference"]
    Submit --> Decision{"Submission Result"}
    Decision -->|"Accepted"| Deferred["Return Deferred"]
    Decision -->|"Attached"| Deferred
    Decision -->|"Already Failed"| Failed["Return Failed"]
    Decision -->|"Stale"| Applied["Return Done"]
    Decision -->|"Superseded"| Supersede["Settle Older Request"]
    Supersede --> Deferred
    Decision -->|"Store Error"| Failed
```

### Begin Phase

`begin` always returns `Begin::Accepted(())`. The handler performs no preflight work in this phase because support detection, countdown normalization, and order submission require the decoded command and delivery context supplied to `run`.

### Support Validation

The handler derives a `ManagerId` from `command.package` and calls the package-manager support check. Unsupported managers are rejected immediately:

1. `StatusReporter::report_rejected` publishes a failed package-update status with `FailReason::NotSupported`.
2. The status includes a diagnostic stating that the resolved manager is not supported on the device.
3. The handler returns `Outcome::Done`, because the delivery has been handled and no asynchronous order remains.

This prevents unsupported package requests from entering the persistent order queue.

### Order Submission

Supported requests are submitted with:

- The machine identifier.
- A cloned `DeliveryRef`.
- The current timestamp from the result-store time utility.
- The original `PackageUpdateMessage`.
- The normalized countdown.

The order store owns the durable lifecycle after submission. A successful asynchronous submission returns `Outcome::Deferred`, allowing the package-update runner to answer the delivery once the order reaches a terminal state.

## Submission Outcomes

| Order-store result | Handler behavior | Listener outcome |
| --- | --- | --- |
| `Submitted::Accepted` | New order is accepted for processing. | `Deferred` |
| `Submitted::Attached` | The delivery is attached to an already-pending order, avoiding duplicate work. | `Deferred` |
| `Submitted::AlreadyFailed` | The previous dispatch already failed; a rerun must use a new dispatch. | `Failed` |
| `Submitted::Stale` | The requested update was already applied or is older than the current order state. | `Done` |
| `Submitted::Superseded(old)` | A newer request replaces the older request. The old request is settled through `supersede`. | `Deferred` |
| Error | Order persistence or validation failed. | `Failed` with formatted error text |

The `Attached` and `Stale` cases are important for idempotency. Re-delivery does not automatically create another installation operation, and an update that has already been applied is acknowledged without repeating work.

## Countdown Policy

The private `countdown_for` function determines the delay used for force-style updates. The policy has three layers:

1. `WAIT` mode never waits and always uses zero seconds.
2. A force-style request without a value uses the five-minute default.
3. A user-initiated request may explicitly request zero seconds.
4. Other explicit values are clamped to the contract range.

| Case | Result |
| --- | ---: |
| `UpdateMode::Wait` | `0` seconds |
| Force update with no countdown | `300` seconds |
| User-originated force update with `0` | `0` seconds |
| Force update below the minimum | `60` seconds |
| Force update above the maximum | `1800` seconds |
| Force update within range | Requested value |

The implementation logs a warning when a requested value is clamped. The request identifier, requested value, and effective value are included in that warning so operators can distinguish client-side normalization from a server-side change.

```mermaid
flowchart TD
    Input["Package Update Command"] --> Mode{"Mode Is Wait?"}
    Mode -->|"Yes"| Immediate["Use 0 Seconds"]
    Mode -->|"No"| Present{"Countdown Present?"}
    Present -->|"No"| Default["Use 300 Seconds"]
    Present -->|"Yes"| UserZero{"User Source And Value Is 0?"}
    UserZero -->|"Yes"| Immediate
    UserZero -->|"No"| Clamp["Clamp To 60–1800 Seconds"]
    Clamp --> Log{"Value Changed?"}
    Log -->|"Yes"| Warn["Log Warning"]
    Log -->|"No"| Effective["Use Effective Countdown"]
    Warn --> Effective
```

## Deferred Delivery Recovery

The handler declares a deferred delivery type and implements `owed_deliveries`. Before command subscriptions are active, the command listener can use this method to discover delivery identifiers belonging to pending orders for a machine. It obtains pending orders from `OrderStore`, flattens their delivery references, and collects each `dispatch_id` into a set.

This supports recovery after a process restart:

- Pending orders remain represented by the order store.
- Their delivery identifiers can be reconstructed before message handling resumes.
- The eventual package-update result can be associated with the original delivery.
- Duplicate delivery identifiers are removed by the `HashSet`.

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Handler as Package Update Handler
    participant Store as Order Store
    participant Runner as Package Update Runner
    participant Status as Status Reporter

    Listener->>Handler: owed_deliveries(machine_id)
    Handler->>Store: pending(machine_id)
    Store-->>Handler: Pending orders and deliveries
    Handler-->>Listener: Dispatch ID set
    Listener->>Handler: run(machine_id, delivery, command)
    Handler->>Store: submit(order, countdown)
    Store-->>Handler: Accepted or Attached
    Handler-->>Listener: Deferred
    Runner->>Store: Advance pending order
    Runner->>Status: Publish terminal update status
```

## Supersession Behavior

When a newer request supersedes an older order, the handler does not silently discard the old delivery. It calls the shared `supersede` operation with the status reporter, delivery-results service, machine identifier, and old order.

The older request is therefore settled explicitly while the newer request remains deferred. This preserves delivery accounting and makes replacement visible through the package-update status path. The handler logs the superseded request identifier for operational tracing.

## Data And Service Contracts

### Input: Package Update Message

The request model contains:

- `request_id`: caller-visible identity for the update request.
- `source`: origin of the request, including whether it is a user's own action.
- `package`: package reference used to resolve the manager and target package.
- `mode`: update behavior, including wait versus force semantics.
- `countdown_seconds`: optional requested delay.

### Output: Command Outcome

The shared command listener interprets the handler's `Outcome` as follows:

- `Done`: the request has been handled synchronously or is stale.
- `Deferred`: the package-update subsystem owns the request and will answer later.
- `Failed`: the request cannot proceed and includes a diagnostic message.

### Status Stream

Status events are produced outside this handler's core decision logic by `StatusReporter`. The package-update status contract can represent lifecycle state, waiting details, successful completion, and failure details. This handler directly uses that channel for unsupported requests and supersession handling, while the package-update runner reports progress and terminal outcomes.

## State And Concurrency Considerations

`PackageUpdateHandler` is `Clone`, `Send`, and `Sync` through its dependency design. The order store is shared through `Arc`, allowing multiple command-processing paths to refer to the same pending-order state. The handler itself does not maintain mutable per-request state; durable state and coordination belong to `OrderStore` and the package-update run manager.

The design separates responsibilities:

- The listener controls message dispatch and delivery acknowledgment.
- The handler performs protocol-level validation and order admission.
- The order store controls deduplication, attachment, staleness, and persistence.
- The package-update runner performs package-manager work.
- Status and delivery services publish externally observable outcomes.

## Failure And Edge Cases

### Unsupported Package Manager

The request is rejected before an order is stored. This is a terminal handling result, not a retryable deferred operation.

### Duplicate Delivery

A duplicate request can attach to a pending order. The existing work is reused and the duplicate remains deferred until the shared order completes.

### Previously Failed Order

A dispatch whose order already failed is not replayed in place. The handler returns a failure explaining that a new dispatch is required for a rerun.

### Stale Request

A request that is older than or already covered by applied state returns `Done`. No package operation is repeated.

### Replacement By A Newer Request

Supersession settles the old request and retains the newer order as the active asynchronous operation.

### Invalid Countdown

Out-of-range force countdowns are not rejected. They are normalized to the minimum or maximum permitted value, with a warning log.

### Order-Store Error

Any error returned by submission becomes `Outcome::Failed` using the formatted error chain. The handler does not claim the order was accepted when persistence fails.

## Observability

The module emits structured logs for notable state transitions:

- Repeated submission attached to a pending order.
- A stale request was already applied.
- A previous request was superseded.
- A countdown was clamped.

The request sequence, request identifier, requested countdown, and effective countdown are available where relevant. Status events and delivery results provide the externally consumed record of rejection, supersession, and eventual completion.

## Testing Focus

The source file includes a dedicated `package_update_tests.rs` test module. Tests for this module should preserve the following behavioral guarantees:

- The handler accepts commands during `begin`.
- Unsupported managers produce a not-supported status and `Done`.
- Missing force countdowns use 300 seconds.
- Wait mode uses zero seconds.
- User-originated zero countdowns remain immediate.
- Other countdowns are clamped to 60 through 1800 seconds.
- Accepted and attached orders return `Deferred`.
- Already-failed orders return `Failed`.
- Stale orders return `Done`.
- Superseded orders settle the old delivery and return `Deferred` for the active request.
- Submission errors return a failed outcome.
- Pending delivery identifiers are recovered without duplicates.

## Summary

Listener Command Package Update is the admission and routing layer for remote package-update commands. It combines support validation, countdown policy, durable order submission, duplicate handling, supersession, and deferred-delivery recovery without embedding package-manager installation logic. Its central invariant is that each accepted request is either represented by a durable pending order or is resolved with an explicit terminal outcome.
