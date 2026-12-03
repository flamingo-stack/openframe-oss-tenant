# Package Manager Adopt

## Overview

The Package Manager Adopt module coordinates requests to make an already-installed application managed by a supported package manager. It is implemented by `PackageAdoptRunner` in the OpenFrame client library and is consumed by this repository's OpenFrame client service.

The runner is deliberately conservative. The supplied implementation dispatches adoption only for macOS Homebrew casks when Homebrew is supported on the device. Other package references are rejected with a `NotSupported` result. Adoption is processed serially, reported through a durable status outbox, and marked as handled in the result store after processing.

The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The source for the runner is [Package Manager Adopt in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/adopt/mod.rs).

## Purpose And Responsibilities

Package Manager Adopt has four primary responsibilities:

- Accept package-adoption orders and place them in a FIFO queue.
- Ensure that only one adoption job runs at a time.
- Delegate supported platform-specific work to the Homebrew implementation on macOS.
- Publish a final adoption status and persist delivery completion for recovery.

The module does not define a general package installation engine. Package-manager selection and package identity are represented by shared package-manager models, while the platform-specific adoption operation is delegated to the macOS Homebrew submodule.

## Module Position

The module sits inside the OpenFrame client service layer. It receives an order from the client command and delivery pipeline, coordinates with package-update and restart state, performs adoption, and emits a machine-scoped status event.

```mermaid
flowchart LR
    CommandHandler["Command Handler"] -->|"PackageAdoptMessage"| Runner["PackageAdoptRunner"]
    Runner -->|"Supported macOS cask"| Homebrew["Homebrew Adoption"]
    Runner -->|"Final status"| Outbox["Status Outbox"]
    Outbox -->|"NATS event"| Backend["OpenFrame Backend"]
    Runner -->|"Handled delivery"| Store["Result Store"]
    PackageModels["Package Models"] --> Runner
    UpdateState["Restart Signals and Update State"] --> Runner
```

The command handler and Homebrew implementation are adjacent components in the library tree. Their detailed behavior is outside the supplied file, so this document describes their integration points rather than inventing command routes or backend APIs.

## Core Components

### PackageAdoptRunner

`PackageAdoptRunner` owns the shared runner state and exposes the module's public lifecycle operations:

- `new(...)` constructs the runner with a NATS publisher, result store, flush notifier, restart signals, package-upgrade activity state, and a Homebrew lock.
- `start()` starts the background Tokio worker once and returns its join handle. Repeated calls return `None` and log that the worker has already started.
- `submit(machine_id, delivery, order)` appends a job to the waiting queue and wakes the worker.
- `owed()` returns dispatch identifiers for queued and currently running jobs. This supports startup or reconciliation logic that needs to identify deliveries still awaiting a terminal result.

The runner uses an `AtomicBool` for one-time startup, a mutex-protected queue for synchronization, and `Notify` for efficient worker wake-up.

### Queue And Job

Each queued `Job` contains:

- The target machine identifier.
- A `DeliveryRef` used to correlate processing and completion.
- The `PackageAdoptMessage` order.
- A deadline set to 30 minutes after submission.

The queue contains a FIFO `waiting` deque and at most one `running` dispatch identifier. A job is moved to the running state when selected and is cleared after its status has been reported and its delivery has been handled.

### InstallGate

`InstallGate` coordinates adoption with package updates and restart-sensitive activity. Its `enter()` method begins an in-progress package-upgrade guard, but refuses entry when restart signals indicate that a client update or agent restart is pending. The guard is released after the adoption attempt finishes.

This prevents adoption from overlapping with a state in which package operations may be unsafe or invalidated by a pending restart.

### Refusal

`Refusal` pairs an `AdoptFailReason` with a human-readable message. It lets the runner preserve a machine-readable failure category while still publishing an explanatory status message.

### Status And Delivery Integration

The runner uses two distinct reliability mechanisms:

1. `StatusOutbox` serializes and publishes a `PackageAdoptStatusMessage` under the machine's package-adoption status subject.
2. `ResultStore` records a `DeliveryResultMessage::done(...)` entry so the delivery can be recognized as handled after processing.

If the result store is disabled, the handled-delivery record is skipped. If recording fails, the runner logs a warning and leaves recovery to later startup processing. Status serialization failures are logged as errors rather than silently discarded.

## Supported Adoption Decision

The dispatch decision is platform-conditional:

- On macOS, a Homebrew cask package is delegated to `brew::adopt(...)` only when the Homebrew manager is supported.
- On other platforms, the Homebrew-specific branch is not compiled and the request falls through to `NotSupported`.
- Package references that are not supported by the active platform and manager are refused without acquiring an adoption result guard.

The shared package-manager model defines manager identities for Brew, Chocolatey, and WinGet. The current runner implementation shown here only routes the Brew cask case; the presence of other manager identities does not imply that this module adopts them.

```mermaid
flowchart TD
    Receive["Receive adoption order"] --> PackageKind{"Supported package kind?"}
    PackageKind -->|"macOS Brew cask"| ManagerCheck{"Homebrew supported?"}
    ManagerCheck -->|"Yes"| Gate["Enter install gate"]
    ManagerCheck -->|"No"| Refuse["Refuse as not supported"]
    PackageKind -->|"Other package reference"| Refuse
    Gate --> Adopt["Run Homebrew adoption"]
    Adopt --> Outcome["Build adoption outcome"]
    Refuse --> Failure["Build refusal state"]
    Outcome --> Report["Publish status and mark handled"]
    Failure --> Report
```

## Processing Lifecycle

### Startup

`start()` performs an atomic compare-and-set equivalent using `started.swap(true, Ordering::AcqRel)`. The first call spawns the asynchronous `run(...)` loop. Later calls do not create additional workers, avoiding concurrent consumers of the single queue.

### Submission

`submit(...)` locks the queue, appends a `Job`, assigns a deadline of 1,800 seconds, and calls `Notify::notify_one()`. Submission itself does not perform adoption and does not block on the package manager.

### Worker Selection

The worker repeatedly calls `Shared::next()`:

1. Lock the queue.
2. Pop the oldest waiting job.
3. Store its dispatch identifier as the running job.
4. Return the job to the asynchronous loop.

When no job exists, the worker awaits notification instead of polling continuously.

### Adoption

The worker invokes `adopt(...)` with the order, install gate, Homebrew lock, and job deadline. The Homebrew branch is responsible for platform-specific checks and operation details. The shared module provides `wait_until(...)`, which repeatedly evaluates an asynchronous readiness predicate until it succeeds or the deadline no longer leaves enough time for the required keep-and-poll interval.

### Reporting And Completion

The worker reports either a successful outcome or a refusal, then records the delivery as handled. The running guard is dropped after reporting, and the queue's running marker is cleared. This ordering ensures that the job remains visible as owed while its terminal status is being produced.

```mermaid
sequenceDiagram
    participant Source as "Command Pipeline"
    participant Runner as "PackageAdoptRunner"
    participant Worker as "Adoption Worker"
    participant Manager as "Homebrew Adapter"
    participant Outbox as "Status Outbox"
    participant Store as "Result Store"

    Source->>Runner: Submit order and delivery reference
    Runner->>Worker: Notify queued job
    Worker->>Worker: Select oldest job and set running identifier
    Worker->>Manager: Attempt supported adoption
    Manager-->>Worker: Outcome or refusal
    Worker->>Outbox: Publish machine-scoped status event
    Worker->>Store: Record delivery as done
    Worker->>Worker: Release guard and clear running marker
```

## Status Model

The published `PackageAdoptStatusMessage` contains an event identifier, request identifier, machine identifier, UTC timestamp with millisecond precision, a flattened state, and a message.

### Successful Outcomes

The runner maps outcomes to `AdoptState::Done` and sets `restart_required` when the outcome is `Reinstalled`:

| Outcome | Meaning | Restart Required |
|---|---|---:|
| `AdoptedInPlace` | The installed application is now managed without reinstalling it. | No |
| `Reinstalled` | The application was reinstalled through Homebrew. | Yes |
| `AlreadyManaged` | Homebrew already manages the application. | No |

The corresponding user-facing messages are generated by `done_message(...)`. In particular, a reinstall tells the user that the application should be restarted.

### Failure Reasons

The shared status model supports these failure categories: `NotSupported`, `ManagerMissing`, `NoUserSession`, `NotFound`, `IdentityUnknown`, `IdentityMismatch`, `NeedsAdmin`, `NotOlder`, `VersionUnknown`, `AppRunning`, `RunningUnknown`, `RestartPending`, `ManagerError`, and `Timeout`.

The shown top-level dispatch explicitly creates `NotSupported` for unsupported package references. Other reasons can be produced by the platform-specific adoption implementation or related package-manager logic; their use should be verified in that implementation before treating them as possible outcomes of a particular platform path.

### Subject Naming

Status events are published using `package_adopt_status_subject(machine_id)`, which formats the subject as:

```text
machine.<machine-id>.package-adopt-status
```

The subject is a machine-scoped event channel. The exact transport configuration and subscriber behavior belong to the surrounding NATS and backend modules and are not defined in this file.

## Reliability And Recovery

Package adoption is designed to tolerate process interruption:

- The queue and running identifier expose outstanding dispatches through `owed()`.
- The result store records a completed delivery after reporting.
- The status outbox separates event publication from the adoption operation and can use its flush notifier for delivery coordination.
- A failed completion record produces a warning that explicitly indicates the next start may report the delivery as lost.
- Mutex poisoning is handled by recovering the contained queue with `PoisonError::into_inner()` rather than abandoning the queue.

The result store is a completion ledger, not the package-manager state itself. Whether an application is installed, managed, or reinstalled is represented by the adoption outcome returned by the platform-specific implementation.

## Concurrency And Exclusivity

The module enforces several layers of exclusivity:

- One Tokio worker is started for each runner instance.
- The queue tracks only one active job.
- `InstallGate` prevents adoption while restart signals are pending and marks package-upgrade activity as in progress.
- The Homebrew lock is passed to the macOS adapter to coordinate Homebrew-specific operations.
- The deadline travels with the job so asynchronous readiness checks cannot wait indefinitely.

These controls are complementary: the queue serializes requests within the runner, the install gate coordinates with other client update activity, and the Homebrew lock protects package-manager operations shared with other Homebrew workflows.

## Configuration And Integration Notes

No configuration keys, HTTP routes, or command-line flags are defined in the supplied implementation. Integration is through constructor dependencies and message models:

- `NatsMessagePublisher` supplies event transport.
- `ResultStore` supplies delivery persistence.
- `Notify` coordinates outbox flushing.
- `RestartSignals` and `InProgress` coordinate package updates and restart state.
- `BrewLock` coordinates Homebrew access.
- `PackageAdoptMessage` carries the request identifier, package reference, and optional bundle identifier.
- `DeliveryRef` provides delivery correlation.

The repository consumes the OpenFrame OSS Library package-manager functionality at the pinned library version recorded by the repository's dependency metadata. The source file itself is part of the library artifact rather than a local implementation in this repository.

## Operational Guidance

When diagnosing adoption behavior, inspect the following signals in order:

1. Whether the request was accepted and appears in the runner's owed set.
2. Whether the package reference is a macOS Homebrew cask supported by the current device.
3. Whether a restart or package-update signal prevented entry into the install gate.
4. Whether the Homebrew adapter returned a success outcome or a typed refusal.
5. Whether the status outbox serialized and published the event.
6. Whether the result store recorded the delivery as done.

A status of `Reinstalled` is successful but operationally different from an in-place adoption because the application should be restarted. A `NotSupported` status indicates a dispatch or platform mismatch, not necessarily a Homebrew command failure.

## Summary

Package Manager Adopt is a serialized, deadline-bound orchestration layer for converting an installed application into package-manager ownership. Its current shared dispatch path supports macOS Homebrew casks, coordinates with restart and package-update state, reports machine-scoped terminal status through an outbox, and records delivery completion for recovery. Platform-specific adoption logic remains behind the Homebrew adapter, allowing the runner to keep queueing, reporting, and reliability concerns separate from package-manager commands.
