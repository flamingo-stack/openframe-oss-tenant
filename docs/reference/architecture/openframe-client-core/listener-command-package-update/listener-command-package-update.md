# Listener Command Package Update

## Introduction

The Listener Command Package Update module accepts package-update commands for the OpenFrame client, validates whether the requested package manager is supported on the device, and records accepted work as an order for deferred processing. It does not install a package directly. Instead, it coordinates command delivery, durable order state, status reporting, and eventual delivery results.

The implementation is provided by the OpenFrame OSS Library `openframe_agent_lib` and runs inside the OpenFrame client used by this repository. The source of truth is [`package_update.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/package_update.rs).

## Purpose and Scope

`PackageUpdateHandler` is the command-layer adapter for package updates. Its responsibilities are to:

- Subscribe to the machine-specific package-update subject.
- Accept every syntactically recognized `PackageUpdateMessage` at the command-begin stage.
- Reject package managers that are unsupported on the current device.
- Normalize the execution countdown for `FORCE`-style updates.
- Submit accepted commands to the package-update order store.
- Reuse, defer, complete, fail, or supersede work according to the order-store result.
- Report immediate rejection and supersession outcomes through the package-update status and delivery-result services.

Package installation, package-manager execution, restart handling, and status publication after deferred execution belong to the package-manager and service layers. This module only decides how an incoming command enters that workflow.

## Position in the Client Architecture

The module is a child of the OpenFrame client core listener-command area. The command listener supplies the common `CommandHandler` lifecycle, while package-update models define the incoming command and its wire constants. The package-update order manager persists and advances the work after this handler returns `Outcome::Deferred`.

```mermaid
flowchart LR
    CommandListener["Command Listener"] -->|"dispatches package update"| PackageUpdateHandler["Package Update Handler"]
    PackageUpdateHandler -->|"checks manager"| SupportCheck["Package Manager Support Check"]
    PackageUpdateHandler -->|"submits or attaches"| OrderStore["Package Update Order Store"]
    PackageUpdateHandler -->|"reports rejection or supersession"| StatusReporter["Package Update Status Reporter"]
    PackageUpdateHandler -->|"settles superseded delivery"| DeliveryResults["Delivery Results"]
    OrderStore -->|"deferred work"| PackageUpdateRunManager["Package Update Run Manager"]
```

The handler is assembled with three collaborators:

| Collaborator | Role in this module |
| --- | --- |
| `Arc<OrderStore>` | Tracks pending package-update orders and determines whether a request is accepted, attached, stale, failed, or superseding an earlier request. |
| `StatusReporter` | Publishes an immediate rejection or a supersession status for the affected machine and command. |
| `DeliveryResults` | Participates in settling the delivery associated with a superseded order. |

These collaborators are supplied by the surrounding client runtime through `PackageUpdateHandler::new`.

## Core Components

### `PackageUpdateHandler`

`PackageUpdateHandler` is a cloneable command handler with shared ownership of the order store. It declares:

- `Command = PackageUpdateMessage`
- `Guard = ()`
- `KIND = PACKAGE_UPDATE_KIND`
- `DEFERRED_TYPE = Some(PACKAGE_UPDATE_DELIVERY_TYPE)`

The deferred type indicates that a command can remain outstanding after the initial command dispatch. The command listener can therefore correlate a later package-update delivery with the original request.

### `new`

`new(orders, status, results)` constructs the handler from the order store, status reporter, and delivery-results service. Construction does not perform validation or start background work.

### `subject`

`subject(machine_id)` creates the machine-scoped subject:

```text
machine.<machine_id>.<package-update-kind>
```

The package-update kind is supplied by the model constant rather than duplicated in the handler. This keeps subject construction aligned with the protocol definition.

### `begin`

`begin` returns `Begin::Accepted(())` for every `PackageUpdateMessage`. Support validation is intentionally deferred to `run`, where the handler has the machine identifier and can report a meaningful rejection.

### `owed_deliveries`

`owed_deliveries(machine_id)` reads pending orders for the machine, flattens their delivery references, and returns the dispatch identifiers as a set. This allows the command framework to identify deliveries that are still owed because their package-update orders have not reached a terminal state.

## Command Processing Flow

```mermaid
flowchart TD
    Receive["Receive Package Update Message"] --> Begin["Accept Command Begin"]
    Begin --> Identify["Resolve ManagerId From Package"]
    Identify --> Supported{"Manager Supported?"}
    Supported -->|"No"| Reject["Report Not Supported"]
    Reject --> DoneReject["Return Done"]
    Supported -->|"Yes"| Countdown["Compute Countdown"]
    Countdown --> Submit["Submit Order With Delivery And Timestamp"]
    Submit --> Result{"Submission Result"}
    Result -->|"Accepted"| Deferred["Return Deferred"]
    Result -->|"Attached"| Deferred
    Result -->|"Already Failed"| Failed["Return Failed"]
    Result -->|"Stale"| Done["Return Done"]
    Result -->|"Superseded"| Supersede["Report Supersession And Settle Old Delivery"]
    Supersede --> Deferred
    Result -->|"Error"| Failed
```

### 1. Resolve the Package Manager

`run` converts `command.package` into a `ManagerId` with `ManagerId::of`. It then calls `is_supported(manager)`.

When the manager is unsupported, the handler:

1. Calls `StatusReporter::report_rejected`.
2. Uses `FailReason::NotSupported`.
3. Includes a message stating that the resolved manager is not supported on the device.
4. Returns `Outcome::Done`.

The command is terminal in this case because there is no valid package-manager execution path to defer to.

### 2. Compute the Countdown

The handler calculates the countdown before submitting the order. The constants are:

| Constant | Value | Meaning |
| --- | ---: | --- |
| `DEFAULT_COUNTDOWN_SECS` | 300 seconds | Default delay for a force update without an explicit countdown. |
| `MIN_COUNTDOWN_SECS` | 60 seconds | Minimum accepted countdown for a non-user force update. |
| `MAX_COUNTDOWN_SECS` | 1,800 seconds | Maximum accepted countdown for a non-user force update. |

The rules are:

- `UpdateMode::Wait` always produces a countdown of `0`.
- A force update with no countdown uses the five-minute default.
- A force update with an explicit `0` uses zero only when `command.source.is_user()` is true.
- Any other explicit countdown is clamped to the inclusive range from 60 to 1,800 seconds.
- If clamping changes the requested value, a warning is logged with the request identifier, requested value, and effective value.

This distinction gives an explicit user action an immediate path while preserving a bounded delay for automated or non-user force requests.

```mermaid
flowchart TD
    Mode["Read Update Mode"] --> Wait{"Mode Is Wait?"}
    Wait -->|"Yes"| Zero["Countdown 0"]
    Wait -->|"No"| Requested{"Countdown Provided?"}
    Requested -->|"No"| Default["Countdown 300 Seconds"]
    Requested -->|"Yes"| UserZero{"Requested 0 And Source Is User?"}
    UserZero -->|"Yes"| Zero
    UserZero -->|"No"| Clamp["Clamp To 60 Through 1800 Seconds"]
    Clamp --> Log{"Value Changed?"}
    Log -->|"Yes"| Warn["Log Clamp Warning"]
    Log -->|"No"| Submit["Use Effective Countdown"]
    Warn --> Submit
    Default --> Submit
    Zero --> Submit
```

## Order Submission Outcomes

The handler calls `OrderStore::submit` with the machine identifier, the incoming `DeliveryRef`, the current timestamp from `now_secs()`, the command, and the computed countdown.

| `Submitted` result | Handler behavior | Meaning |
| --- | --- | --- |
| `Accepted` | Returns `Outcome::Deferred`. | A new order was accepted and will be processed asynchronously. |
| `Attached` | Logs that the delivery was sent again and returns `Outcome::Deferred`. | The incoming dispatch joins or reuses a still-pending order. |
| `AlreadyFailed` | Returns `Outcome::Failed` with a message directing a retry to a new dispatch. | The same order cannot be rerun through the failed dispatch. |
| `Stale` | Logs that the order was already applied and returns `Outcome::Done`. | The request is no longer actionable because its desired state has already been reached. |
| `Superseded(old)` | Reports the old order as superseded, settles its delivery, and returns `Outcome::Deferred`. | A newer request replaces an earlier pending request. |
| `Err(error)` | Returns `Outcome::Failed` with the formatted error. | The order could not be submitted. |

The `Attached` and `Superseded` cases are important for idempotency and ordering. Repeated deliveries do not automatically create duplicate package-update work, while a newer request can replace an older pending request without losing the older delivery's terminal result.

## Supersession Handling

When submission returns `Submitted::Superseded(old)`, the handler calls the package-update `supersede` helper with the status reporter, delivery-results service, machine identifier, and old order. That helper is responsible for communicating the superseded state and settling the old delivery. The new order remains deferred for normal processing.

```mermaid
sequenceDiagram
    participant Bus as Command Delivery
    participant Handler as Package Update Handler
    participant Orders as Order Store
    participant Status as Status Reporter
    participant Results as Delivery Results
    participant Runner as Package Update Run Manager
    Bus->>Handler: PackageUpdateMessage
    Handler->>Orders: submit new order
    Orders-->>Handler: Superseded old order
    Handler->>Status: report superseded old order
    Handler->>Results: settle old delivery
    Handler-->>Bus: Deferred for new order
    Orders->>Runner: make new order available
```

## Deferred Execution Boundary

`Outcome::Deferred` is the principal success path for supported package updates. It means that command handling has completed, but package work and its final delivery outcome have not. The order store and package-update run manager own the next phase.

The module therefore separates two concerns:

1. **Command admission:** support checks, countdown normalization, deduplication, and order submission.
2. **Package execution:** manager selection, installation or update operations, restart signals, and status progression.

The second concern is represented in the module tree by the package-manager package-update components, including `PackageUpdateRunManager`, `RestartSignals`, order storage, and status reporting. Those components should be consulted for execution-state transitions rather than duplicating them here.

## Delivery Recovery and Outstanding Work

The `DEFERRED_TYPE` declaration and `owed_deliveries` implementation work together:

- `DEFERRED_TYPE` tells the command framework that package-update commands can produce deferred delivery results.
- `owed_deliveries` reconstructs the dispatch identifiers for pending orders.
- The order store is the source of truth for which package-update deliveries remain unresolved.

Because `owed_deliveries` returns a `HashSet`, duplicate delivery identifiers are collapsed. This is appropriate for recovery and reconciliation, where the question is whether a dispatch is outstanding rather than how many pending order records reference it.

## Error and Logging Behavior

The handler uses two log levels for non-terminal control-flow events:

- `info` records repeated or stale deliveries and supersession of an older request.
- `warn` records a countdown that was outside the permitted range and had to be clamped.

Unsupported managers are not merely logged. They receive a structured rejection through `StatusReporter`, including `FailReason::NotSupported`. Submission failures are returned as `Outcome::Failed`, allowing the surrounding command framework to apply its normal delivery handling.

## Design Properties

### Idempotency

Pending-order lookup and the `Attached` and `Stale` outcomes prevent repeated deliveries from blindly creating duplicate work or repeating already-applied updates.

### Bounded Automation Delay

Automated force updates cannot request an arbitrary countdown. Values are constrained to one through thirty minutes, while the default is five minutes. A user-originated zero countdown is the deliberate exception.

### Explicit Unsupported-Platform Feedback

The handler determines support before creating an order. Unsupported requests therefore fail fast and receive a typed reason instead of remaining indefinitely pending.

### Durable Deferred Processing

The handler does not keep package-update execution in the command callback. It submits to an order store and returns a deferred outcome, allowing the package-manager run manager to process work independently of the inbound delivery lifecycle.

### Shared Runtime Ownership

`Arc<OrderStore>` allows cloned handlers to share the same pending-order state. The handler itself remains lightweight and contains no mutable per-command execution state.

## Operational Considerations

When diagnosing a package-update command, inspect the flow in this order:

1. Confirm that the command reached the machine-specific subject generated by `subject`.
2. Check whether `ManagerId::of` resolved to a manager supported by `is_supported`.
3. Inspect the effective countdown and any clamp warning associated with the request identifier.
4. Determine whether the order was accepted, attached, stale, already failed, or superseded.
5. For deferred work, continue investigation in the package-update order store and run manager rather than treating `Outcome::Deferred` as a completed installation.
6. For a superseded request, verify both the status report and the old delivery settlement.

## Summary

Listener Command Package Update is the admission and coordination boundary for package-update commands in the OpenFrame client. It validates package-manager support, applies safe countdown rules, submits work to durable order state, and maps order-store outcomes to command outcomes. Its asynchronous design preserves delivery semantics while delegating actual package operations to the package-manager services supplied by the OpenFrame OSS Library.
