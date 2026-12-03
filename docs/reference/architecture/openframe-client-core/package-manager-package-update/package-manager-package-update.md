# Package Manager Package Update

The Package Manager Package Update module is the durable, single-worker orchestration layer for updating operating-system packages on an OpenFrame client. It accepts package-update requests, orders them per machine, prevents conflicting installs, pauses when the agent itself is about to restart or be replaced, persists completion history, and settles every delivery associated with a request.

The module is implemented in the OpenFrame OSS Library client and runs in this repository through the `openframe_agent_lib` artifact. The documented source is [package manager package-update implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/mod.rs).

## Purpose and Scope

Package Manager Package Update coordinates the lifecycle of a package update rather than implementing one package-manager command directly. Its responsibilities are to:

- accept and coalesce incoming update requests for a machine;
- select pending orders according to package-manager priority;
- execute at most one installation at a time through the machine abstraction;
- poll long-running work and retain in-memory progress between wake-ups;
- stop scheduling work while an agent restart or client replacement is pending;
- persist finished and failed request identifiers to provide replay protection;
- publish state transitions through `StatusReporter`; and
- settle all delivery references with either a successful or failed result.

The module is not a general operating-system update service. It handles package-manager orders represented by `PackageUpdateMessage`, while package discovery, package-manager-specific execution, and platform details are delegated to neighboring package-manager and platform components in the OpenFrame OSS Library.

## Architectural Position

Package Manager Package Update sits between command delivery and the local package-manager execution layer. A command handler submits a request to `OrderStore`. `PackageUpdateRunManager` then reads durable orders, asks the machine implementation to inspect or advance an installation, and reports the outcome through status and delivery-result services.

```mermaid
flowchart LR
    Delivery["Command delivery"] --> Handler["Package update command handler"]
    Handler --> Orders["OrderStore"]
    Orders --> Worker["PackageUpdateRunManager"]
    Worker --> Machine["Machine execution abstraction"]
    Machine --> Managers["Brew, Choco, or Winget"]
    Worker --> Status["StatusReporter"]
    Worker --> Results["DeliveryResults"]
    Worker --> Config["Agent configuration"]
    Worker --> Signals["Restart signals"]
```

The implementation belongs to the `openframe_agent_lib` client artifact, version `0.0.5` in the repository ecosystem. The tenant publishes service-side Maven artifacts, but this module executes in the Rust client supplied by the OpenFrame OSS Library.

## Core Components

### Package Update Run Manager

`PackageUpdateRunManager` owns the worker lifecycle. It contains an `Arc<Worker>` and an atomic `started` flag. Its `start` method is idempotent: the first call spawns the asynchronous worker and later calls return `None` while logging that the worker is already running.

The worker is assembled with:

- an `OrderStore` for durable pending-order state;
- a `StatusReporter` for update status events;
- `DeliveryResults` for settling source deliveries;
- `AgentConfigurationService` for the machine identifier;
- `RestartSignals` for client-update and agent-restart gates;
- an `InProgress` guard for package-upgrade activity;
- a platform-backed `Machine` implementation; and
- package-manager locking through `BrewLock`.

### Restart Signals

`RestartSignals` combines two independent latches:

- `ClientUpdatePending`, which indicates that the client binary is about to be replaced; and
- `LatchView` for an agent restart request.

The worker treats either signal as a reason to stop beginning or advancing package installs. Existing order state remains durable, so processing can continue after the restart condition clears.

### Order Store

`OrderStore` keeps serialized order state behind a mutex and uses a notification primitive to wake the worker when the state changes. Each `Order` includes:

- a request identifier and delivery sequence;
- the update source and package reference;
- the requested update mode;
- a normalized countdown duration;
- the receipt timestamp;
- a revision number that increases when a request is resent with newer data; and
- all `DeliveryRef` values that must be answered when the order ends.

The store also tracks the machine identifier, the currently installing request, recently finished requests, and failed dispatch identifiers. This state supports both deduplication and restart recovery.

### Status Reporter

`StatusReporter` emits package-update status messages. Rejection and supersession are explicit failure states: a rejected request includes a failure reason and detail, while a superseded order reports that a newer request replaced it.

The status payload includes the request and machine identities, source and package, optional installed and available versions, the current update state, and optional waiting, done, or failed details.

### Machine Boundary

The worker depends on the `Machine` trait rather than directly embedding platform commands. The `System` implementation is constructed with tool-run coordination and a Brew lock. This boundary allows the orchestration loop to remain independent of whether the underlying manager is Brew, Choco, or Winget and keeps platform-specific process handling outside this module.

## Request Lifecycle

A request starts as a `PackageUpdateMessage`. The command-handling layer supplies its delivery reference and converts the optional countdown into the order representation. `OrderStore::submit` then applies ordering and replay rules before notifying the worker.

```mermaid
flowchart TD
    Receive["Receive PackageUpdateMessage"] --> Identify["Resolve machine identifier"]
    Identify --> Submit["Submit request to OrderStore"]
    Submit --> Decision{{"Existing request or package order?"}}
    Decision -->|"New request"| Queue["Append pending order"]
    Decision -->|"Same request"| Revise["Attach delivery or revise order"]
    Decision -->|"Older completed sequence"| Stale["Mark stale"]
    Decision -->|"Previously failed dispatch"| Failed["Return already failed"]
    Queue --> Wake["Notify worker"]
    Revise --> Wake
    Wake --> Process["Process pending order"]
    Process --> End["Settle deliveries"]
```

### Submission and Coalescing

`OrderStore::submit` handles several important cases:

1. If the persisted machine identifier differs from the current machine, old pending orders are discarded while the installation marker is retained.
2. A dispatch already recorded as failed is rejected as `AlreadyFailed`.
3. A request whose sequence is no newer than a finished request is treated as `Stale`.
4. A matching pending request collects a new delivery reference without duplicating the same dispatch.
5. A newer sequence for the same request updates the package, source, mode, countdown, and revision.
6. A new request for the same package replaces an older pending order unless that older order is currently installing.

When replacement occurs, the old order is returned as `Superseded`. The public `supersede` function reports that status and settles every delivery collected by the old order as done, because the newer request has taken ownership of the desired package state.

## Worker Scheduling and Progress

The worker runs continuously. Its scheduling loop is event-driven when possible and falls back to a bounded polling interval defined by the package-update run module.

```mermaid
flowchart TD
    Start["Start worker"] --> MachineId{{"Machine identifier available?"}}
    MachineId -->|"No"| WaitId["Log warning and wait"]
    WaitId --> MachineId
    MachineId -->|"Yes"| Load["Load pending orders"]
    Load --> Abandon["Abandon progress for removed orders"]
    Abandon --> Empty{{"Orders pending?"}}
    Empty -->|"No"| Changed["Wait for store change"]
    Changed --> Load
    Empty -->|"Yes"| Restart{{"Restart signal pending?"}}
    Restart -->|"Yes"| Sleep["Wait for restart or store change"]
    Restart -->|"No"| Inspect["Inspect next eligible order"]
    Inspect --> Verdict{{"Installation continues or ends?"}}
    Verdict -->|"Continue"| Schedule["Record next poll time"]
    Verdict -->|"Finished"| Finish["Finish order and settle deliveries"]
    Schedule --> More{{"More orders?"}}
    Finish --> More
    More -->|"Yes"| Restart
    More -->|"No"| Wake["Wait for store change or next poll"]
    Wake --> Load
    Sleep --> Load
```

The loop performs the following work on each pass:

- Reads the machine identifier. If it is unavailable, the worker waits and retries instead of processing orders without machine identity.
- Loads and priority-sorts pending orders for that machine.
- Removes in-memory progress entries for requests that are no longer pending and calls the worker's abandonment path for them.
- Stops the current pass when restart signals are pending.
- Re-reads an order immediately before inspecting it. This prevents a long-running earlier installation from causing later decisions to use stale order data.
- Skips an unchanged order until its recorded `next_at` time, but examines a resent order immediately when its revision changes.
- Records the next wake-up time for continuing work.
- Finishes orders, removes their progress, persists the ending, and settles their collected deliveries.

The worker waits on either an `OrderStore` change notification or a timer. This avoids a tight loop when no requests are available while still reacting quickly to new or revised orders.

## State and Delivery Semantics

### Successful Completion

For `Ending::Done`, the store removes the pending order, records its request and sequence in finished history, and returns all associated delivery references. `answer` then emits a done `DeliveryResultMessage` for each delivery.

### Retryable or Failed Completion

For `Ending::Retry`, the store removes the pending order and records the dispatch identifiers as failed. Each delivery receives a failed result containing the failure reason and explanatory message. The failed-dispatch memory prevents the same dispatch from being silently re-applied after a restart or duplicate delivery.

### Supersession

Supersession is different from an installation failure. It means a newer request for the same package replaced an older pending request. The old request receives a superseded status, and all of its deliveries are settled as done because the replacement request is now responsible for reaching the desired state.

### Abandoned In-Memory Progress

An order can disappear from the durable pending list while progress still exists in the worker's local map. The worker detects this mismatch and invokes its abandonment path. This prevents stale progress from being reused if an order was replaced, completed elsewhere, or removed during recovery.

## Update Gating and Coordination

Package updates share resources with client and tool updates. The run manager therefore coordinates with several surrounding mechanisms:

- restart latches prevent package activity while the agent is restarting;
- `ClientUpdatePending` prevents package work during client replacement;
- `InProgress` records package-upgrade activity for other client subsystems;
- `ToolRunManager` coordinates local tool execution; and
- `BrewLock` serializes access to Brew-managed operations.

The package-manager update gate can also block an application update when non-service processes are holding files beneath an application installation directory. Its decision model distinguishes a clear gate from a blocked gate with process-holder details. This gate is complementary to the run manager: the run manager controls package-order scheduling, while the gate protects application files and process ownership.

## Supported Manager Model

The package-manager core identifies three manager families:

| Manager | Role |
|---|---|
| Brew | Package operations on Brew-compatible systems |
| Choco | Package operations on Chocolatey-compatible Windows systems |
| Winget | Package operations on Windows Package Manager systems |

Package presence is represented separately as `Present`, `Absent`, or `Unknown`. Package update orchestration should not assume that an unknown presence result means a package is absent; the platform manager is responsible for resolving that condition.

## Persistence and Recovery

The order store persists changes after submission and after normal completion. The in-memory state is updated even if persisting a finished order fails, which prevents a single loop from repeatedly executing the same order. The trade-off is that a process restart may re-run an order when its final state could not be written to disk.

The design intentionally keeps a bounded memory of finished and failed entries. Finished entries protect against stale sequence replay, and failed dispatch entries protect against repeating a known failed delivery. Because pending orders and their delivery references are durable, a restarted client can resume work and eventually settle the deliveries it recovered.

## Concurrency and Safety Properties

The module uses several complementary safety controls:

- `AtomicBool` guarantees that the run manager starts at most one worker.
- `Mutex`-protected order state makes submissions and worker reads consistent.
- `Notify` wakes the worker after durable order mutations.
- The `installing` marker identifies the order currently allowed to install.
- The worker processes orders serially in one asynchronous loop.
- Re-reading orders before inspection prevents decisions based on stale snapshots.
- Revision numbers make resent requests observable even when their schedule has not elapsed.
- Restart signals prevent package work from racing with agent replacement or restart.
- Delivery references are settled exactly once from the order's collected dispatch set.

## Operational Observability

The module emits log events for the main control-plane conditions:

- worker startup;
- duplicate worker-start attempts;
- missing machine identifiers;
- pending agent restart or client replacement; and
- failures while persisting a finished order.

Status messages provide the externally consumable lifecycle view. Delivery results provide command-level acknowledgement, while status events provide package-level progress and failure detail. Operators should correlate both with the request identifier and machine identifier.

## Failure and Edge-Case Behavior

| Condition | Behavior |
|---|---|
| Machine identifier unavailable | Worker waits for the next poll interval and does not process orders |
| Worker started twice | Second start returns no task and logs a warning |
| Agent restart or client update pending | Current scheduling pass pauses and resumes later |
| Duplicate delivery for an order | Delivery reference is not added twice |
| Older sequence for a finished request | Submission is marked stale |
| Previously failed dispatch | Submission is marked already failed |
| Newer request for same package | Older pending order is superseded unless it is installing |
| Order removed while progress exists | Progress is abandoned and removed from the local map |
| Finished-state persistence error | In-memory state advances, and the error is logged |
| Installation ends with retryable failure | Deliveries receive failed results and dispatch identifiers enter failed history |

## Extension Points

The module is designed to evolve through explicit boundaries rather than changes to the scheduling loop:

- Add package-manager behavior behind the `Machine` abstraction.
- Extend `Order` and `PackageUpdateMessage` when the wire contract changes.
- Add status states through the package-update status model and `StatusReporter`.
- Adjust admission and replacement rules in `OrderStore`.
- Add platform-specific restart or file-lock signals to `RestartSignals`.
- Change polling behavior in the run/progress implementation without altering order durability.

Changes to request identifiers, sequence handling, delivery settlement, or finished/failed retention should be treated as compatibility-sensitive because they affect replay behavior after retries and client restarts.

## Summary

Package Manager Package Update is a durable orchestration loop for client-side package changes. It turns delivery messages into serialized package orders, protects installations from conflicting client lifecycle activity, tracks progress across asynchronous polling, and provides two complementary completion channels: package status events and delivery results. Its strongest guarantees come from the combination of persisted order state, single-worker execution, revision-aware resubmission, explicit supersession, and restart-aware gating.
