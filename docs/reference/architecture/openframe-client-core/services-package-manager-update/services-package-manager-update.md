# Services Package Manager Update

## Overview

The Services Package Manager Update module runs scheduled package-update orders for an OpenFrame client. It is implemented in the OpenFrame OSS Library's Rust client and consumed at runtime by this repository's `openframe-client` through the `openframe_agent_lib` artifact.

The module coordinates four responsibilities:

- Persisting and selecting update orders for the current machine.
- Executing pending package updates one at a time through the package-manager machine abstraction.
- Pausing work when the client is being replaced or the agent is preparing to restart.
- Publishing state changes and settling every delivery associated with a completed, retried, abandoned, or superseded order.

The primary implementation is [`package_manager/package_update/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/mod.rs) in the OpenFrame OSS Library.

## Scope And Runtime Context

Services Package Manager Update is a worker within the OpenFrame client service layer. It does not define an HTTP endpoint. Instead, it consumes package-update requests received by the client command-listener path, stores them as orders, and emits status and delivery-result messages through the client's messaging services.

The module is part of the `openframe_agent_lib` Cargo artifact, pinned by OpenFrame OSS Tenant to the OpenFrame OSS Library dependency chain. The worker is created with client-owned services for configuration, delivery results, tool execution coordination, and package-manager locking.

```mermaid
flowchart LR
    Command["Package Update Command"] --> OrderStore["Order Store"]
    OrderStore --> Worker["Package Update Run Manager"]
    Worker --> Machine["Package Manager Machine"]
    Machine --> Status["Status Reporter"]
    Worker --> Results["Delivery Results"]
    Signals["Restart Signals"] --> Worker
    Config["Agent Configuration"] --> Worker
    Worker --> Signals
```

## Responsibilities

### Order Scheduling

`PackageUpdateRunManager` continuously looks up orders belonging to the current machine. Each order contains a request identifier, package reference, update source, update mode, optional countdown converted to persisted scheduling state, a resend revision, and the delivery references that must eventually receive a result.

The run loop is event-driven but also polls at the package-update interval. It wakes when either the order store reports a change or the next scheduled order becomes eligible. A re-sent order with a newer revision is evaluated immediately rather than waiting for its prior schedule.

### Serialized Installation

The worker delegates package-manager-specific behavior to the `Machine` abstraction, instantiated as `System`. The system combines `ToolRunManager` and `BrewLock`, allowing package operations to participate in existing tool-operation coordination and package-manager locking.

The worker evaluates pending orders in sequence and runs at most one installation at a time. Progress is held in an in-memory map keyed by request identifier. The map tracks the next wake time and the order revision currently being observed, while durable order data remains in `OrderStore`.

### Restart Safety

`RestartSignals` combines two independent signals:

- `ClientUpdatePending`, indicating that the OpenFrame client itself is about to be replaced.
- `LatchView` for an agent restart request.

When either signal is active, the worker stops beginning additional package operations. Existing order state remains available for the next worker pass after restart or client replacement.

### Status And Delivery Reporting

`StatusReporter` publishes package-update state transitions. When an order ends, the worker answers every delivery reference collected by that order:

- `DONE` is produced for a successful ending.
- `FAILED` is produced for a retryable or unsuccessful ending and includes the failure reason.

A superseded order is reported as superseded, and all deliveries attached to the old order are settled as done because the newer request has replaced its work.

## Main Components

### Package Update Run Manager

`PackageUpdateRunManager` owns the shared worker and guards startup with an `AtomicBool`. Its public operations are:

| Operation | Purpose |
| --- | --- |
| `new` | Builds a worker from order storage, status reporting, delivery results, configuration, restart signals, progress tracking, tool coordination, and the Brew lock. |
| `start` | Starts the Tokio worker once and returns its join handle. Repeated starts are rejected with a warning. |
| `supersede` | Reports that an older order was replaced and settles its collected deliveries. |

The manager does not execute work during construction. Execution begins only after `start` successfully claims the one-time startup flag.

### Order Store

`OrderStore` persists orders and provides change notification. The order model includes the following scheduling and correlation fields:

| Field | Meaning |
| --- | --- |
| `request_id` | Stable identity of the update request. |
| `sequence` | Ordering information associated with the request. |
| `source` | Package source or manager origin. |
| `package` | Package identity and matching information. |
| `mode` | Requested update mode. |
| `countdown_seconds` | Delay requested by the incoming update message. |
| `revision` | Incremented when an order is re-sent, ensuring waiting state can be reported again. |
| `deliveries` | All dispatches that introduced the request and must be settled once. |

The store supplies pending orders for a machine, re-reads an order immediately before processing, removes or finishes orders, and notifies the worker when persisted state changes.

### Status Reporter

`StatusReporter` receives the machine identifier and order context needed to publish package-update status. The status payload can include the request, package source, installed and available versions, current state, waiting details, completion details, or failure details.

This separates operational status from delivery settlement: status tells observers how the package operation is progressing, while delivery results answer the dispatches that requested it.

### Machine And Package Manager Coordination

The implementation constructs `System` as the concrete `Machine`. It receives:

- `ToolRunManager`, which coordinates concurrent tool operations and client-update state.
- `BrewLock`, which serializes Homebrew-related activity.

The package-manager core identifies supported managers including Brew, Choco, and Winget. The update worker itself remains manager-agnostic and delegates platform and manager details below the machine boundary.

## Order Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Waiting: countdown or gate
    Waiting --> Installing: eligible
    Installing --> Waiting: retryable failure
    Installing --> Completed: success
    Submitted --> Superseded: newer request
    Waiting --> Superseded: newer request
    Installing --> Abandoned: order removed
    Completed --> Settled
    Superseded --> Settled
    Abandoned --> Settled
    Settled --> [*]
```

The exact low-level verdict is represented by the worker's internal `Progress` and `Verdict` values. A continued order records its next wake time. A finished order is removed from in-memory progress, finalized in the order store, and then used to settle its deliveries.

## Processing Flow

```mermaid
sequenceDiagram
    participant W as Worker
    participant C as Agent Configuration
    participant O as Order Store
    participant M as Machine
    participant S as Status Reporter
    participant R as Delivery Results
    participant G as Restart Signals

    W->>C: Read machine identifier
    C-->>W: Machine identifier or error
    W->>O: Load pending orders for machine
    O-->>W: Pending orders
    W->>G: Check restart and client-update signals
    G-->>W: Continue or pause
    W->>O: Re-read selected order
    O-->>W: Current order
    W->>M: Evaluate and run package operation
    M-->>S: State changes
    M-->>W: Continue or finished verdict
    W->>O: Finish completed order
    W->>R: Settle each collected delivery
    W->>O: Wait for change notification or next wake time
```

If the machine identifier is unavailable, the worker logs the condition, waits for the configured poll interval, and retries. If no orders are pending, it waits on the order store's change notification rather than repeatedly executing package work.

## Scheduling And Progress Tracking

The run loop maintains a `HashMap` of request identifiers to progress records. Each pass performs the following steps:

1. Resolve the current machine identifier from `AgentConfigurationService`.
2. Read pending orders for that machine.
3. Detect progress entries whose orders no longer exist and abandon those entries.
4. Stop scheduling new work when restart signals are pending.
5. Skip an unchanged order until its `next_at` time.
6. Re-read an eligible order before acting on it, protecting against changes made while an earlier installation was running.
7. Continue the order with a new wake time or finish it and settle its deliveries.
8. Sleep until either an order changes or the next scheduled wake time arrives.

The re-read is significant because package installations can take several minutes. It prevents the worker from acting on stale order contents after another operation has modified the order store.

## Completion, Retry, And Supersession

### Successful Completion

For an `Ending::Done` result, the manager completes the order and sends a done delivery result for every delivery reference. The order's progress entry is removed before the next pass.

### Retryable Failure

For an `Ending::Retry` result, the manager settles each delivery with a failed result. The reason name is prefixed to the returned message so consumers can distinguish the failure class from the human-readable detail. A subsequent order or retry policy can submit work again.

### Superseded Requests

`supersede` handles replacement by a newer request. It first calls `StatusReporter::report_superseded` for the old order, then settles every delivery collected by that order using a done result. This prevents old dispatches from remaining unresolved after the newer request takes ownership of the package update.

### Abandoned Progress

If an order disappears from the pending set while a progress entry still exists, the worker removes that entry and invokes the worker's abandonment path. This keeps transient scheduling state aligned with durable order state and ensures the abandoned operation is reported rather than silently forgotten.

## Dependencies And Collaborating Modules

The module relies on adjacent OpenFrame client capabilities represented in the supplied module tree:

- **Package Manager Core** supplies package-manager identity, dependency, and presence concepts.
- **Package Manager Update Orders** supplies order persistence, pending-order lookup, change notification, installation markers, and completion transitions.
- **Package Manager Update Status** supplies status reporting, including rejected and superseded outcomes.
- **Package Manager Update Gate** determines whether an application or package operation may proceed when another process, application bundle, or holder blocks it.
- **Package Manager Adopt** handles adoption workflows that are distinct from update execution.
- **Package Manager Report Publisher** and its run manager publish package inventory and package-manager reports; they are reporting paths rather than the update worker itself.
- **Tool Run Manager** coordinates running tools and client-update-pending state so package changes do not conflict with tool operations or client replacement.
- **Delivery Results** settles the result of each dispatch after the update order reaches a terminal outcome.
- **Agent Configuration Service** supplies the machine identifier used to partition orders.
- **Brew Lock** and the platform-specific package-manager implementations serialize manager access.

These relationships are summarized below without duplicating the implementation of the neighboring modules.

```mermaid
flowchart TD
    Incoming["Package Update Request"] --> Orders["Package Manager Update Orders"]
    Orders --> RunManager["Services Package Manager Update"]
    RunManager --> Core["Package Manager Core"]
    RunManager --> Gate["Package Manager Update Gate"]
    RunManager --> ToolRuns["Tool Run Manager"]
    RunManager --> Locks["Package Manager Locks"]
    RunManager --> Config["Agent Configuration Service"]
    RunManager --> Status["Package Manager Update Status"]
    RunManager --> Delivery["Delivery Results"]
    Status --> Observers["Status Consumers"]
    Delivery --> Dispatchers["Dispatch Result Consumers"]
```

## Concurrency And Safety Properties

- **Single worker start:** `AtomicBool` prevents multiple Tokio workers from processing the same order store through one manager instance.
- **Single installation at a time:** pending orders are traversed serially, and the machine abstraction owns the package operation boundary.
- **Restart-aware scheduling:** client replacement and agent restart signals stop new package work before it conflicts with lifecycle changes.
- **Durable order identity:** request identifiers and revisions allow re-sent requests to be recognized and re-evaluated.
- **Delivery settlement:** every collected delivery is answered when an order reaches an ending state.
- **Change-driven wakeups:** `Notify` reduces unnecessary polling while retaining a bounded retry interval for missing configuration or scheduled work.
- **Fresh order reads:** the order is fetched again immediately before processing to avoid stale decisions.

## Operational Considerations

### Missing Machine Identity

A missing machine identifier prevents the worker from selecting orders. The worker logs a warning and retries after the package-update polling interval. Operators should treat repeated messages as an agent-configuration or registration problem rather than a package-manager failure.

### Pending Restart

When the worker reports that package updates resume after an agent restart, the order has not necessarily failed. It has been left pending so processing can continue after the lifecycle event clears.

### Repeated Startup

A second call to `start` returns no new task and records a warning. Application wiring should create and start one manager per client lifecycle.

### Delivery Diagnostics

A package-update status event and a delivery result serve different diagnostic purposes. Use status events to reconstruct progress and waiting states. Use delivery results to determine whether a particular dispatch was completed, failed, or superseded.

## Testing Surface

The implementation declares unit tests in `mod_tests.rs` and end-to-end tests in `end_to_end_tests.rs` alongside the module. The most important behaviors for regression coverage are:

- One-time worker startup.
- Waiting for a machine identifier.
- Pausing on restart signals.
- Resuming on order-store changes and scheduled wake times.
- Re-reading changed orders.
- Superseding older requests.
- Settling all deliveries exactly once.
- Handling removed orders and retryable endings.

## Source And Version Context

The documented implementation comes from the OpenFrame OSS Library commit `7a569d782b661df3a80986fb78063b66ec1c244b`. OpenFrame OSS Tenant consumes the corresponding OpenFrame client library through its pinned library dependency chain. Refer to the linked source file for implementation-level details not reproduced here.
