# Package Manager Adopt

## Introduction

The Package Manager Adopt module is the client-side worker that handles requests to take ownership of an already-installed application through a supported operating-system package manager. It accepts package-adoption orders, serializes them through a FIFO queue, executes the platform-specific adoption operation, publishes a durable status event, and records the delivery as handled.

The implementation is part of the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/adopt/mod.rs).

## Responsibilities

The Package Manager Adopt module is responsible for:

- Accepting `PackageAdoptMessage` orders associated with a machine and delivery reference.
- Maintaining a single FIFO queue and tracking the currently running delivery.
- Enforcing a 30-minute backend-result deadline for each queued job.
- Routing supported requests to the platform-specific adoption implementation.
- Preventing adoption while a restart is pending or another package operation is in progress.
- Publishing `PackageAdoptStatusMessage` events through the status outbox.
- Recording completed deliveries in the result store so they can be recovered or reconciled after a restart.
- Exposing the set of delivery identifiers that are still owed a result.

The module does not provide a general package installation API. Its current dispatch logic supports Homebrew Cask adoption on macOS when the Brew manager is supported. Unsupported package references are rejected with a `NotSupported` failure reason.

## Architecture Overview

The module sits between the command-delivery layer and the platform package-manager implementation. The command listener supplies adoption orders, while the runner owns scheduling, concurrency, timeout, reporting, and delivery accounting.

```mermaid
flowchart LR
    Listener["Command Listener"] --> Runner["PackageAdoptRunner"]
    Runner --> Queue["FIFO Job Queue"]
    Queue --> Gate["Install Gate"]
    Gate --> Platform["Platform Adoption Logic"]
    Platform --> Brew["Homebrew Cask on macOS"]
    Runner --> Outbox["Status Outbox"]
    Outbox --> Nats["NATS Status Subject"]
    Runner --> Store["Result Store"]
    Signals["Restart Signals"] --> Gate
    PackageModels["Package Adoption Models"] --> Runner
```

The surrounding client exposes the runner through the listener command path. The `listener-command-package-adopt` component constructs the command handler, and the Package Manager Adopt module performs the asynchronous work after the command has been accepted.

## Core Components

### PackageAdoptRunner

`PackageAdoptRunner` is the public orchestration type. It contains shared state in an `Arc<Shared>` and an atomic started flag.

Its main operations are:

- `new(...)` creates the runner with a publisher, result store, outbox flush notifier, restart signals, package-operation tracker, and Brew lock.
- `start()` starts the worker task once and returns its Tokio join handle. A second call logs a warning and returns `None`.
- `submit(machine_id, delivery, order)` appends a job to the waiting queue and wakes the worker.
- `owed()` returns the dispatch identifiers for the queued and currently running jobs.

The runner intentionally separates submission from execution. Callers can enqueue an order without blocking on package-manager work, while the worker remains the single owner of execution order.

### Shared State

The internal `Shared` state contains:

| Field | Purpose |
| --- | --- |
| `queue` | Mutex-protected waiting queue and current delivery identifier. |
| `queued` | Tokio notification used to wake the worker when a new job arrives. |
| `status` | Status outbox used to publish adoption results. |
| `store` | Result store used to record handled deliveries. |
| `install` | Restart and package-operation gate. |
| `brew` | Homebrew-specific synchronization state. |

The queue stores each job's machine identifier, delivery reference, adoption order, and absolute deadline. Queue poisoning is recovered with `PoisonError::into_inner`, allowing the worker to continue using the protected state.

### InstallGate

`InstallGate` coordinates package adoption with package upgrades and restart activity. Entering the gate begins an `InProgress` package-operation guard. The operation is admitted only when restart signals do not report a pending restart.

The guard is returned to the worker and dropped after status handling completes. This makes package adoption visible to other package-manager operations and prevents conflicting work from being treated as independent.

### Refusal

`Refusal` is the internal error representation used before a failure is serialized into a status event. It combines:

- An `AdoptFailReason` value for machine-readable handling.
- A human-readable message explaining why the request was refused.

## Request And Result Models

### Adoption Request

`PackageAdoptMessage` contains:

| Field | Description |
| --- | --- |
| `request_id` | Correlates the operation with the originating request. |
| `package` | A `PackageRef` identifying the package and package-manager form. |
| `bundle_id` | Optional application bundle identity used by platform-specific adoption logic. |

The runner logs the request identifier and package before dispatching the job.

### Adoption Outcomes

A successful operation returns one of three `AdoptOutcome` values:

| Outcome | Meaning | Restart Required |
| --- | --- | --- |
| `AdoptedInPlace` | The package manager now manages the existing application without reinstalling it. | No |
| `Reinstalled` | The application was reinstalled through the package manager. | Yes |
| `AlreadyManaged` | The package manager already manages the application. | No |

The runner converts `Reinstalled` into `restart_required: true` in the emitted `AdoptState`.

### Failure Reasons

The model defines failure reasons for platform and lifecycle conditions, including missing managers, missing user sessions, missing applications, identity mismatches, administrative requirements, running applications, pending restarts, manager errors, and timeouts. The orchestration layer itself explicitly produces `NotSupported` for requests that do not match its supported dispatch branch; platform-specific code can return the other reasons.

### Status Event

`PackageAdoptStatusMessage` contains:

- A new UUID `event_id`.
- The original `request_id`.
- The target `machine_id`.
- An RFC 3339 timestamp with millisecond precision.
- A flattened `AdoptState` containing either a successful outcome or failure reason.
- A human-readable `message`.

Successful messages are selected by `done_message`:

- `AdoptedInPlace`: “Homebrew manages the installed app now”.
- `Reinstalled`: “Reinstalled through Homebrew; the user should restart the app”.
- `AlreadyManaged`: “Homebrew already manages this app”.

## Request Processing Flow

```mermaid
flowchart TD
    Submit["Submit Adoption Order"] --> Enqueue["Append Job To Waiting Queue"]
    Enqueue --> Notify["Notify Worker"]
    Notify --> Next["Claim Oldest Job"]
    Next --> Deadline["Create Or Use 30 Minute Deadline"]
    Deadline --> Dispatch{"Supported Package?"}
    Dispatch -->|"Yes"| Gate["Enter Install Gate"]
    Dispatch -->|"No"| Refuse["Create Not Supported Refusal"]
    Gate --> Adopt["Run Platform Adoption"]
    Adopt --> Report["Build Status Event"]
    Refuse --> Report
    Report --> Publish["Publish Through Status Outbox"]
    Publish --> Handled["Record Delivery As Done"]
    Handled --> Release["Release Operation Guard"]
    Release --> Next
```

### Queueing

`submit` pushes a job onto `Queue.waiting` and calls `Notify::notify_one`. The worker's `run` loop calls `next`, removes the oldest waiting job, and stores its dispatch identifier in `Queue.running`.

The worker is intentionally single-consumer: one loop processes one adoption at a time. This avoids concurrent changes to package-manager ownership state and provides a predictable ordering for requests received close together.

### Dispatch

The `adopt` function matches the request's package reference. The supported branch is:

- Operating system: macOS.
- Package reference: Homebrew Cask.
- Manager availability: `is_supported(ManagerId::Brew)` must be true.

Matching requests are delegated to the platform-specific Brew adoption implementation with the order, install gate, Brew lock, and job deadline. Every other package reference returns a `NotSupported` refusal and does not acquire the install guard.

### Deadline And Polling

Each job receives `BACKEND_RESULT_TIMEOUT`, which is 1,800 seconds. The deadline is created when the job is submitted rather than when it begins execution. This means time spent waiting behind earlier jobs consumes part of the backend-result window.

The shared `wait_until` helper supports platform-specific readiness checks. It repeatedly evaluates an asynchronous predicate and stops when either:

- The predicate reports readiness.
- The remaining deadline is shorter than the required keep-and-poll interval.

The helper sleeps for the configured poll interval between checks and returns `false` when the deadline cannot safely accommodate another poll.

## Status Publication And Durability

### Status Outbox

The runner creates a `PackageAdoptStatusMessage`, serializes it with `serde_json`, and submits it to the status outbox using:

- Outbox kind: `package-adopt-status`.
- Subject: `machine.<machine_id>.package-adopt-status`, produced by `package_adopt_status_subject`.
- Event key: the generated `event_id`.

The outbox receives a flush notifier from the constructor, allowing publication to participate in the client's broader result-delivery mechanism. Serialization failures are logged and do not produce a status publication.

### Delivery Ledger

After reporting, `handled` records a `DeliveryResultMessage::done` entry under the machine's delivery-result subject. If the result store is disabled, this step is skipped.

If recording fails, the worker logs that the adoption may be reported as lost after the next start. The status publication and handled-delivery record are therefore separate concerns: one communicates the operation result, while the other acknowledges processing of the inbound delivery.

### Recovery Visibility

`owed()` combines dispatch identifiers from the waiting queue with the currently running identifier. This gives lifecycle and recovery code a compact view of work that has not yet been settled. It returns an empty set only when no queued or running jobs are present; it does not itself persist or retry jobs.

## Concurrency And Lifecycle

The lifecycle is guarded at two levels:

1. `PackageAdoptRunner::start` uses an atomic flag to prevent multiple worker loops from being spawned for the same runner.
2. The install gate and Brew lock coordinate adoption with package upgrades, restart requests, and Homebrew-specific operations.

After `report` and `handled` finish, the worker drops the operation guard and clears `Queue.running`. The queue lock is recovered from poisoning if a previous holder panicked, preserving the worker's ability to drain remaining jobs.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Started: start succeeds
    Created --> Created: repeated start rejected
    Started --> Idle: no queued job
    Idle --> Running: notification received
    Running --> Reporting: adoption completes or is refused
    Reporting --> Settling: status publication attempted
    Settling --> Idle: delivery handled and running cleared
    Idle --> [*]: process stops
```

## Platform Support

The orchestration code is designed for multiple package-manager identities, including Brew, Chocolatey, and WinGet in the shared package-manager model. However, this module's dispatch code currently selects only the macOS Homebrew Cask path. The presence of other manager identities does not imply that Package Manager Adopt currently implements adoption for those managers.

Platform-specific behavior is isolated behind the adoption dispatch branch and the Brew lock. This keeps queueing, result reporting, and delivery accounting platform-neutral while allowing package-manager-specific checks such as application identity, user-session availability, running-process detection, and manager errors to remain in platform code.

## Operational Considerations

- Start the runner once during client service initialization and retain the returned join handle if shutdown supervision requires it.
- Submit the original `DeliveryRef` unchanged so the delivery ledger can correlate completion with the inbound command.
- Treat `NotSupported` as a capability or request-shape result, not as a transient package-manager failure.
- Observe status events by machine subject when diagnosing adoption results.
- Account for queue wait time when investigating timeout failures because the deadline begins at submission.
- Use `owed()` during recovery or shutdown accounting to identify work that has not reached the handled-delivery stage.
- Expect a successful reinstall to require an application restart, as indicated by both the outcome message and `restart_required`.

## Failure Handling Summary

| Stage | Failure Or Condition | Result |
| --- | --- | --- |
| Startup | Worker already started | Warning logged, no second task created. |
| Dispatch | Package or manager is unsupported | `AdoptState::Failed` with `NotSupported`. |
| Platform operation | Manager, identity, permission, session, process, or timeout issue | Platform-specific `AdoptFailReason` in a failed status. |
| Serialization | Status event cannot be encoded | Error logged; no outbox event is published. |
| Delivery recording | Result store write fails | Warning logged; later startup may treat the delivery as lost. |
| Result store | Persistence is disabled | Status publication continues, but handled-delivery recording is skipped. |

## Extension Points

Future package-manager support should be added at the dispatch boundary rather than by duplicating queue and reporting logic. An extension should provide:

1. A package-reference match for the new manager and package type.
2. A manager capability check.
3. An operation that honors the supplied deadline and install gate.
4. Platform-specific refusal reasons where applicable.
5. An appropriate lock or synchronization mechanism when the manager cannot safely run concurrently.

The existing `AdoptOutcome`, `AdoptFailReason`, and status-event contract can then preserve a consistent API for clients and backend consumers.
