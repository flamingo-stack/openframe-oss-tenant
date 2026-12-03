# Services Package Manager Adopt

## Overview

The Services Package Manager Adopt module is the client-side worker that receives package-adoption orders, serializes them into a single queue, attempts a supported adoption operation, and publishes a durable status event for the device. Adoption means bringing an already-installed application under package-manager control rather than simply installing an arbitrary package.

The module is implemented in the OpenFrame OSS Library and consumed by the OpenFrame client. Its source is [`clients/openframe-client/src/services/package_manager/adopt/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/adopt/mod.rs).

At the current implementation boundary, the operation is deliberately narrow:

- macOS Homebrew cask adoption is the supported adoption path when the Homebrew manager is supported.
- Unsupported package references are rejected with `AdoptFailReason::NotSupported`.
- Requests are processed one at a time in FIFO order.
- Completion status is written through a status outbox and handled deliveries are recorded in the result store when persistence is enabled.
- A worker can be started only once; repeated starts are ignored and logged.

## Role In The Client

The module sits between command or message handling and platform-specific package-manager behavior. The surrounding OpenFrame client supplies the order model, NATS publishing, delivery persistence, package-manager capability checks, and update coordination signals. The adoption worker owns scheduling and reporting, while the platform-specific Homebrew implementation owns the mechanics of adoption.

```mermaid
flowchart LR
    Command["Package adoption command"] --> Handler["PackageAdoptHandler"]
    Handler --> Runner["PackageAdoptRunner"]
    Runner --> Queue["FIFO adoption queue"]
    Queue --> Dispatch["Platform adoption dispatch"]
    Dispatch --> Brew["macOS Homebrew cask adapter"]
    Dispatch --> Reject["Unsupported package refusal"]
    Brew --> Outcome["Adoption outcome"]
    Reject --> Failure["Adoption failure"]
    Outcome --> Report["Status outbox"]
    Failure --> Report
    Report --> Nats["NATS status subject"]
    Runner --> Store["Result store"]
```

The most direct integration points in the module tree are:

- `listener-command-package-adopt`: constructs and invokes the command-side package-adoption handler.
- `models-package-adopt`: defines `PackageAdoptMessage`, the incoming order.
- `models-package-adopt-status`: defines `AdoptState`, `AdoptOutcome`, `AdoptFailReason`, and `PackageAdoptStatusMessage`.
- `models-package-ref`: supplies package references and Homebrew package kinds.
- `services-package-manager-core`: supplies manager identity and support checks.
- `services-package-manager-update`: supplies `RestartSignals`, which prevents adoption while a restart is pending.
- `services-result-store-core` and `services-result-store-ledger`: provide durable delivery tracking and recovery primitives.
- `services-nats-message-publisher`: provides the NATS publisher used by the status outbox.

These names identify neighboring responsibilities; the adoption module remains responsible for coordinating the operation and reporting its result.

## Core Components

### Package Adopt Runner

`PackageAdoptRunner` is the public coordinator for the module. It contains shared state behind an `Arc`, including the queue, notification primitive, status outbox, result store, installation gate, and Homebrew lock.

Its principal methods are:

- `new`: wires the runner to the NATS publisher, result store, flush notifier, restart signals, in-progress package-upgrade state, and Homebrew lock.
- `start`: atomically starts the Tokio worker loop. It returns a join handle on the first call and `None` on subsequent calls.
- `submit`: appends a job to the waiting queue and wakes the worker.
- `owed`: returns dispatch identifiers for queued and currently running jobs. This allows startup or recovery logic to determine which deliveries still require acknowledgement.

### Queue And Job State

A `Queue` contains a FIFO `VecDeque<Job>` and an optional running dispatch identifier. Each `Job` captures:

- The target `machine_id`.
- The delivery reference used for acknowledgement and recovery.
- The `PackageAdoptMessage` order.
- A deadline set to 30 minutes after submission.

The queue is protected by a mutex. `Notify` avoids polling when there is no work. Only one job is removed from the queue and marked running at a time, so adoption operations do not overlap.

### Installation Gate

`InstallGate` combines two controls:

1. `RestartSignals`, which reports whether a restart is pending.
2. An `InProgress` tracker for package upgrades.

The gate begins an in-progress package-operation guard and returns it only when no restart is pending. The guard is retained until the adoption attempt has been reported and the worker has finished handling the job. This coordinates adoption with package updates and prevents an adoption from proceeding through a restart boundary.

### Status Outbox And Result Store

The runner reports a result through `StatusOutbox` using the `package-adopt-status` outbox kind and the device-specific package-adoption status subject. The event includes a generated event identifier, request identifier, machine identifier, UTC timestamp with millisecond precision, state, and human-readable message.

After reporting, `handled` records a `DeliveryResultMessage::done` entry under the device delivery-result subject when the result store is enabled. If that write fails, the worker logs that the next start may report the delivery as lost. This separates status publication from delivery bookkeeping and preserves a recovery path.

## Processing Flow

The worker loop waits for a queued job, runs adoption, publishes status, records delivery completion, releases the in-progress guard, and clears the running marker. If the queue is empty, it waits on `Notify` rather than spinning.

```mermaid
sequenceDiagram
    participant H as Package Adopt Handler
    participant R as Package Adopt Runner
    participant Q as Queue
    participant A as Adoption Dispatch
    participant O as Status Outbox
    participant S as Result Store

    H->>R: submit(machine, delivery, order)
    R->>Q: append job and notify worker
    R->>Q: claim next job
    Q-->>R: FIFO job with deadline
    R->>A: adopt(order, install gate, Homebrew lock)
    A-->>R: outcome or refusal
    R->>O: publish adoption status event
    R->>S: record delivery done when enabled
    R->>Q: clear running dispatch identifier
    R-->>H: asynchronous processing continues
```

### Deadline Handling

Each submitted job receives `BACKEND_RESULT_TIMEOUT`, currently 1,800 seconds. The deadline is passed to the platform-specific adoption implementation. The helper `wait_until` repeatedly evaluates an asynchronous readiness function and sleeps between polls. It stops successfully when readiness is true or fails when the remaining deadline is too short to preserve the required keep and poll intervals.

The top-level worker does not independently cancel the job at the deadline. Instead, the deadline is part of the adoption operation's contract and is consumed by the platform-specific implementation.

## Adoption Decision Logic

The `adopt` function dispatches on the package reference:

1. On macOS, a Homebrew cask is sent to the Homebrew adoption implementation when the Homebrew manager is supported.
2. Any other package reference, including unsupported manager kinds or non-macOS builds, returns a refusal with `AdoptFailReason::NotSupported`.
3. A refusal does not acquire an in-progress guard.

This compile-time and runtime filtering keeps platform-specific Homebrew behavior out of unsupported targets while preserving a consistent status model.

```mermaid
flowchart TD
    Start["Adoption request"] --> Ref["Inspect PackageRef"]
    Ref --> Supported{{"macOS Homebrew cask and manager supported?"}}
    Supported -->|"yes"| Gate["Acquire install gate and Homebrew lock"]
    Supported -->|"no"| Unsupported["Create NotSupported refusal"]
    Gate --> Wait["Run platform adoption until outcome or deadline"]
    Wait --> Result["AdoptOutcome"]
    Unsupported --> Failed["AdoptState Failed"]
    Result --> State["AdoptState Done"]
    State --> Publish["Publish status and record delivery"]
    Failed --> Publish
```

## Outcomes And Status Messages

Successful adoption maps to `AdoptState::Done` and includes a boolean `restart_required`. That flag is true only for `AdoptOutcome::Reinstalled`.

The built-in messages are:

| Outcome | Meaning | Restart Required |
| --- | --- | --- |
| `AdoptedInPlace` | Homebrew now manages the existing application. | No |
| `Reinstalled` | The application was reinstalled through Homebrew. | Yes, the user should restart the application. |
| `AlreadyManaged` | Homebrew already manages the application. | No |

A refusal maps to `AdoptState::Failed` with the refusal's `AdoptFailReason` and explanatory message. The current top-level refusal message identifies the package reference and states that it is not adopted on the device.

Status events are published to the subject returned by `package_adopt_status_subject(machine_id)`. The module serializes the event as JSON before handing it to the outbox. Serialization failure is logged as an error and does not produce a status payload.

## State Model

The runner's operational state is intentionally small. Queue state and delivery state are separate: the queue indicates what the worker is processing, while the result store indicates what has been durably handled.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Queued: submit
    Queued --> Running: worker claims FIFO job
    Running --> Reporting: adoption returns
    Reporting --> Handled: status published and delivery recorded
    Reporting --> Handled: status published, result recording fails
    Handled --> Idle: running marker cleared
    Queued --> Queued: additional jobs wait
    Running --> Running: one job owns the worker
```

The worker's single-start guard is independent of this job state. Calling `start` twice does not create a second worker; the second call logs a warning and returns no handle.

## Concurrency And Coordination

The module uses several complementary concurrency mechanisms:

- `AtomicBool` protects worker startup from duplicate launches.
- `Mutex<Queue>` protects FIFO submission, claiming, and running-job bookkeeping.
- `Notify` wakes the worker when a submission arrives.
- `Arc<Shared>` allows the spawned Tokio task and submitter-facing methods to share the same state.
- `InProgress` coordinates package adoption with other package operations.
- `BrewLock` serializes access to Homebrew-specific operations.
- `RestartSignals` blocks adoption when the client is already committed to a restart.

The combination means the module accepts multiple incoming orders but executes only one adoption at a time. Submission is lightweight and asynchronous; the caller does not wait for the package operation to finish.

## Recovery And Delivery Semantics

`owed` reports both waiting deliveries and the currently running delivery. This is important when the client restarts or reconciles delivery state: a request remains visible as owed until the worker has completed its handling step.

The normal completion sequence is:

1. Produce and enqueue a package-adoption status event.
2. Record a completed delivery result if the result store is enabled.
3. Release the package-operation guard.
4. Clear the queue's running dispatch identifier.

If result persistence is disabled, status publication still occurs, but no delivery record is written. If persistence is enabled but recording fails, the status path is not retried by this module; a warning identifies the dispatch and signals that a later start may treat it as lost.

## Platform And Dependency Boundaries

The module is part of the `openframe_agent_lib` client artifact supplied by the OpenFrame OSS Library. In this repository, it runs as part of the client service rather than as an independently deployed process.

Its boundaries are:

- **Input boundary:** package-adoption orders and delivery references from the client command or message layer.
- **Capability boundary:** package-manager support checks from the package-manager core model.
- **Execution boundary:** platform-specific Homebrew adoption code and synchronization through `BrewLock`.
- **Coordination boundary:** restart and in-progress-operation state shared with package updates.
- **Output boundary:** package-adoption status subjects and delivery-result subjects through NATS and the result store.

No general package installation behavior should be inferred from this module. Tool installation, package updates, package-manager inventory, and report publication are neighboring responsibilities represented by separate modules in the module tree.

## Operational Considerations

### Starting The Worker

Construct the runner with the shared client dependencies, then call `start` once during client service initialization. Retain the returned Tokio join handle if the service lifecycle needs to supervise the worker.

### Submitting Work

Submit the machine identifier, delivery reference, and complete `PackageAdoptMessage`. The worker assigns the 30-minute backend deadline at submission time and processes jobs in arrival order.

### Diagnosing A Stuck Request

Inspect the following signals together:

- Whether the dispatch identifier appears in `owed`.
- Whether a restart is pending through the package update coordination state.
- Whether the Homebrew operation is waiting on its lock or readiness checks.
- Whether a status event was published.
- Whether the result store is enabled and accepted the delivery completion record.

### Unsupported Requests

A non-supported package reference is expected to produce a failed adoption status rather than an installation attempt. Consumers should use the structured failure reason, not parse the human-readable message, when deciding how to present or retry the request.

## Source And Maintenance Notes

The authoritative implementation for this module is the pinned OpenFrame OSS Library source linked in the overview. Changes to package-adoption wire models, delivery subjects, restart coordination, or result-store behavior should be reviewed together with the corresponding neighboring components listed above. In particular, changing `AdoptOutcome` or `AdoptFailReason` requires preserving the status mapping and message semantics described in this document.
