# Package Manager Package Update

The **Package Manager Package Update** module coordinates package-update requests for the OpenFrame client agent. It accepts update orders, persists them, schedules one installation at a time, pauses when the agent itself is about to restart or be replaced, reports state changes, and settles the delivery records associated with each request.

The module is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside this repository's OpenFrame client. The primary source file is [package update module source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/mod.rs).

## Purpose And Scope

Package updates are asynchronous operations initiated by a `PackageUpdateMessage`. The module turns each message into a durable order keyed by a request ID and machine ID. It then coordinates execution through a background worker and emits status and delivery results as the order advances.

The module is responsible for:

- Maintaining the pending-update queue and its persisted lifecycle.
- Deduplicating repeated deliveries and rejecting stale or already-failed work.
- Replacing an older pending request for the same package when a newer request arrives.
- Running only one package installation at a time through the machine abstraction.
- Respecting agent restart and client-update barriers.
- Re-reading orders before execution so changes made during a long-running install are observed.
- Reporting waiting, progress, completion, failure, rejection, and supersession outcomes.
- Settling every delivery that contributed to an order exactly once when that order ends.

The module does not define the package-manager-specific installation implementation. That behavior is supplied behind the `Machine` abstraction and the package-manager services that construct and start this run manager.

## Position In The Client Architecture

The module is part of the OpenFrame client service layer. Commands arrive through the command listener, are converted into package-update orders, and are consumed by the run manager. Shared models describe the request and status contracts, while delivery and configuration services provide acknowledgement and machine identity support.

```mermaid
flowchart LR
    CommandListener["Command Listener"] --> PackageHandler["Package Update Handler"]
    PackageHandler --> OrderStore["Order Store"]
    PackageHandler --> StatusReporter["Status Reporter"]
    OrderStore --> RunManager["Package Update Run Manager"]
    RunManager --> Machine["Machine Adapter"]
    RunManager --> StatusReporter
    RunManager --> DeliveryResults["Delivery Results"]
    Config["Agent Configuration Service"] --> RunManager
    Restart["Restart Signals"] --> RunManager
    DeliveryResults --> ResultLedger["Delivery Result Store"]
```

At runtime, the module is assembled with the following neighboring responsibilities:

| Responsibility | Component used by the module | Role |
| --- | --- | --- |
| Request intake | `PackageUpdateHandler` | Validates and submits incoming package-update messages to the order store. |
| Durable queue | `OrderStore` | Persists pending, installing, finished, and failed-order state and wakes the worker when it changes. |
| Execution | `Machine` and its `System` implementation | Performs package-manager operations while coordinating tool and package locks. |
| Status events | `StatusReporter` | Publishes state transitions and failure reasons. |
| Delivery settlement | `DeliveryResults` | Answers each dispatch that contributed the request. |
| Identity | `AgentConfigurationService` | Supplies the machine ID used to scope orders. |
| Restart coordination | `RestartSignals` | Prevents new installations while an agent restart or client replacement is pending. |

## Core Components

### Package Update Run Manager

`PackageUpdateRunManager` owns the worker lifecycle. Its constructor receives the durable order store, status reporter, delivery results service, configuration service, restart signals, package-upgrade guard, tool-run manager, and package-manager lock. It wraps those dependencies in a shared worker and tracks whether the worker has already been started.

`start` is intentionally idempotent at the lifecycle level: the first call spawns the asynchronous worker, while later calls log that the worker is already running and return no new task handle. This prevents multiple workers from installing the same package concurrently.

### Restart Signals

`RestartSignals` combines two independent barriers:

- `ClientUpdatePending`, which indicates that the OpenFrame client binary is about to be replaced.
- `LatchView`, which indicates that an agent restart has been requested.

The `pending` check is true when either barrier is active. The worker stops dispatching further orders at that point and resumes after the restart condition clears.

### Order Store

`OrderStore` is the durable coordination boundary. An `Order` contains:

| Field | Meaning |
| --- | --- |
| `request_id` | Stable identifier for the requested package update. |
| `sequence` | Delivery sequence used for ordering and stale-message protection. |
| `source` | Origin of the update request. |
| `package` | Package identity and matching information. |
| `mode` | Requested update mode. |
| `countdown_seconds` | Delay or countdown associated with the installation. |
| `received_at` | Time at which the order was accepted. |
| `revision` | Incremented when a newer resend changes an existing pending order. |
| `deliveries` | Dispatch references that must be settled when the order ends. |

The store scopes pending orders to the current machine ID. If the persisted machine ID changes, orders belonging to the previous identity are discarded while the currently recorded installing marker is retained. This protects a restored or reconfigured client from executing another machine's queue.

### Status Reporter

`StatusReporter` publishes package-update status messages. It can report a rejected request and can report that an order was superseded by a newer request for the same package. The status contract includes the request, machine, source, package, optional installed and available versions, and one of the waiting, done, or failed result sections.

### Delivery Settlement

When an order ends, the run manager iterates over all `DeliveryRef` values collected by the order. A successful ending produces a `DONE` delivery result. A retryable or failed ending produces a `FAILED` result with the package-update failure reason and detail. Superseded orders are reported as superseded in status, but their collected deliveries are settled as done because the replacement request has taken over the work.

## Request And Status Model

A request is represented by `PackageUpdateMessage`:

```rust
pub struct PackageUpdateMessage {
    pub request_id: String,
    pub source: UpdateSource,
    pub package: PackageRef,
    pub mode: UpdateMode,
    pub countdown_seconds: Option<u64>,
}
```

The optional countdown is normalized into the durable `Order` when the request is submitted. The order also records the delivery sequence and all unique dispatch references that carried the request.

A status event is represented by `PackageUpdateStatusMessage`:

```rust
pub struct PackageUpdateStatusMessage {
    pub event_id: String,
    pub request_id: String,
    pub machine_id: String,
    pub at: String,
    pub source: UpdateSource,
    pub package: PackageRef,
    pub installed_version: Option<String>,
    pub available_version: Option<String>,
    pub state: UpdateStatus,
    pub waiting: Option<Waiting>,
    pub done: Option<Done>,
    pub failed: Option<Failed>,
}
```

`UpdateStatus` and its associated waiting, done, and failed payloads provide the observable state machine. The package identity is supplied by `PackageRef`, while `UpdateSource` and `UpdateMode` preserve the origin and requested behavior of the operation.

## Order Admission And Replacement

The order store applies the following admission rules:

1. A request must include a delivery sequence. Requests without one are rejected as invalid input.
2. A dispatch already recorded as failed is not accepted again.
3. A request older than an already finished request with the same request ID is treated as stale.
4. A duplicate dispatch for a pending request is attached only once.
5. A resend with a newer sequence updates the pending order and increments its revision.
6. A new request for the same package replaces an older pending request unless that older request is currently installing.
7. A replaced order is returned as `Submitted::Superseded`, allowing the caller to publish superseded status and settle its deliveries.
8. A request for a package that is already installing is queued behind the active installation rather than replacing it.

This behavior separates three concerns: idempotency for repeated deliveries, freshness for newer commands, and serialization for package installations.

```mermaid
flowchart TD
    Incoming["Incoming Package Update"] --> Sequence{"Has Sequence?"}
    Sequence -->|"No"| Reject["Reject Request"]
    Sequence -->|"Yes"| Duplicate{"Already Failed Dispatch?"}
    Duplicate -->|"Yes"| Ignore["Return Already Failed"]
    Duplicate -->|"No"| Existing{"Matching Pending Request?"}
    Existing -->|"Yes"| Revision{"Newer Sequence?"}
    Revision -->|"No"| Attach["Attach Delivery Once"]
    Revision -->|"Yes"| Revise["Replace Payload And Bump Revision"]
    Existing -->|"No"| PackageMatch{"Matching Package Pending?"}
    PackageMatch -->|"Yes, Not Installing"| Supersede["Supersede Older Order"]
    PackageMatch -->|"No Or Installing"| Enqueue["Enqueue New Order"]
    Attach --> Persist["Persist And Notify Worker"]
    Revise --> Persist
    Supersede --> Persist
    Enqueue --> Persist
```

## Worker Lifecycle

The worker is an event-driven polling loop. It first obtains the machine ID. If configuration is not ready, it logs the condition, waits for the package-update polling interval, and tries again.

Once it has an identity, the worker:

1. Reads pending orders for that machine.
2. Removes in-memory progress entries for orders that no longer exist and abandons those runs through the worker's execution path.
3. Waits on the order store when no work is pending.
4. Checks restart signals before each order.
5. Reuses progress for an order while respecting its next scheduled wake time.
6. Re-reads the current order before inspecting it, because an earlier installation can take minutes and the durable order may have changed meanwhile.
7. Either schedules another inspection or finishes the order and settles its deliveries.
8. Sleeps until the next deadline or wakes immediately when the order store reports a change.

```mermaid
sequenceDiagram
    participant Store as Order Store
    participant Worker as Run Manager
    participant Config as Configuration
    participant Machine as Machine Adapter
    participant Status as Status Reporter
    participant Results as Delivery Results

    Worker->>Config: Get machine ID
    Config-->>Worker: Machine ID or not ready
    Worker->>Store: Read pending orders
    Store-->>Worker: Ordered pending queue
    Worker->>Worker: Check restart signals
    Worker->>Store: Re-read current order
    Worker->>Machine: Inspect or install package
    Machine-->>Worker: Progress, wait, or ending
    Worker->>Status: Report state transition
    Worker->>Store: Finish ended order
    Worker->>Results: Settle collected deliveries
    Worker->>Store: Wait for change or next deadline
```

## Scheduling And Progress

The worker keeps an in-memory `Progress` entry for each request ID. The entry records the next time the order should be inspected and the order revision used to calculate that schedule.

A resent order is examined immediately, even if its previous schedule has not elapsed. For an unchanged revision, the worker skips the order until `next_at`. This avoids busy polling while still making updates responsive. Before an inspection, the worker fetches the order again from the store, ensuring that a newer request or revision is not hidden by a stale snapshot.

The worker processes pending orders in the priority order returned by `OrderStore`. It calculates the earliest next wake time across all orders and waits either for that deadline or for an order-store notification. Consequently, new submissions and revisions can interrupt a long idle period without waiting for the full polling interval.

## Installation Gates And Serialization

The run manager is constructed with a package-upgrade `InProgress` guard, a `ToolRunManager`, and a `BrewLock`. These dependencies protect package operations from conflicting client or tool activity. The machine abstraction centralizes the platform-specific checks and installation actions.

The related update gate can block an application update when non-service processes belonging to the application installation are still running. This is important when package changes affect a running application. A blocked decision carries the process holders so the caller can explain why the operation must wait.

The package-update worker itself also serializes installation by processing one order at a time. A package request that arrives while another request for the same package is actively installing is retained for a subsequent pass rather than replacing the active work.

## Completion, Retry, And Supersession

An order can finish in one of two broad ways:

- `Ending::Done`: the order is removed from pending state, remembered as finished with its sequence, and all associated deliveries are settled as done.
- `Ending::Retry`: the order is removed from pending state, its dispatch IDs are remembered as failed, and all associated deliveries are settled as failed with a reason and message.

Finished and failed identifiers are bounded by the store's retention limit. This gives restarts enough history to avoid replaying completed work while preventing the durable state from growing without bound.

Supersession is different from an installation failure. When a newer request replaces an older pending request, `supersede` publishes a `Superseded` failure status for the old request and settles its deliveries as done. The newer request becomes the authoritative operation for that package.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Waiting: countdown or retry delay
    Waiting --> Installing: gate clear and due
    Installing --> Waiting: temporary wait
    Installing --> Done: installation succeeds
    Installing --> Retry: retryable failure
    Pending --> Superseded: newer package request
    Done --> [*]
    Retry --> [*]
    Superseded --> [*]
```

## Reliability Properties

### Idempotent Delivery Handling

Each delivery reference is stored once per order. Replayed command deliveries therefore do not cause duplicate settlement messages.

### Durable Progress Boundaries

Order state is persisted before the worker is notified. When finishing an order, the in-memory state advances even if persistence reports an error, preventing a tight in-process retry loop; a client restart may replay the order once if the durable write failed.

### Machine Scoping

Pending orders are returned only when their stored machine ID matches the current machine ID. This prevents a client from executing work left by a previous machine identity.

### Restart Safety

The worker stops dispatching new package operations when a client update or agent restart is pending. Existing installation work is allowed to reach its controlled boundary, and queued work resumes after the restart condition is cleared.

### Change-Aware Waiting

The order store's notification channel wakes the worker when submissions, revisions, or completions change the queue. The worker does not depend solely on fixed-interval polling.

## Operational Observability

Useful events and state transitions to monitor include:

- Worker start and duplicate-start warnings.
- Repeated waits for a missing machine ID.
- Restart barriers that pause package updates.
- Order rejection, stale admission, and supersession.
- Waiting reasons and countdown progress.
- Installation start and completion.
- Retryable versus terminal failures.
- Delivery settlement failures or delayed result publication.
- Persistence warnings when completed-order state cannot be written.

The status stream is the authoritative external view of package-update state. Delivery results are the authoritative response for command dispatches, and the order store is the recovery source for pending work after process interruption.

## Extension And Maintenance Guidance

Changes to this module should preserve the following invariants:

- Do not start more than one package-update worker for a client process.
- Keep order admission, revision handling, and delivery deduplication atomic with persistence.
- Re-read an order before execution because queue processing is not instantaneous.
- Do not settle a delivery more than once.
- Preserve the distinction between superseded, retryable, and completed outcomes.
- Keep restart and client-update barriers ahead of new installation dispatch.
- Maintain machine-ID scoping when changing persistence or recovery behavior.
- Ensure a new status state has a corresponding delivery and operational interpretation.

The module's tests include unit coverage in `mod_tests.rs` and end-to-end coverage in `end_to_end_tests.rs` adjacent to the upstream source file. When changing scheduling, persistence, or replacement behavior, both categories are relevant: unit tests protect local state transitions, while end-to-end tests protect the interaction between intake, installation, status reporting, and delivery settlement.

## Summary

Package Manager Package Update is the client-side orchestration layer for durable, serialized package changes. It combines an order store, a restart-aware worker, a machine execution boundary, status reporting, and delivery settlement. Its central design goal is safe convergence: newer requests supersede obsolete pending work, repeated deliveries remain idempotent, installations do not overlap, and every accepted dispatch receives a terminal result.
