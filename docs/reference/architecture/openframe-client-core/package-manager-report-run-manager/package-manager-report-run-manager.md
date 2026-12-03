# Package Manager Report Run Manager

The Package Manager Report Run Manager is the periodic and event-driven coordinator for publishing package-manager state from the OpenFrame client. It does not detect package managers or construct report payloads itself. Instead, it owns the asynchronous scheduling loop and delegates each report attempt to `PackageManagerReportPublisher`.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the client consumed by OpenFrame OSS Tenant. Source: [report_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_run_manager.rs).

## Purpose And Responsibilities

The Package Manager Report Run Manager has four responsibilities:

- Construct a run manager around a package-manager report publisher.
- Expose a notification handle that other client code can use to request an early report.
- Start a Tokio task that waits for either the periodic schedule or a wake notification.
- Bound each publish attempt with a timeout and log failures without terminating the long-lived loop.

The module is deliberately narrow. Package-manager discovery, dependency inspection, machine identity lookup, report serialization, and NATS delivery remain in the publisher and package-manager services.

## Architecture Overview

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> RunManager["Package Manager Report Run Manager"]
    RunManager --> Scheduler["Tokio Interval And Notify"]
    Scheduler --> Publisher["Package Manager Report Publisher"]
    Publisher --> State["Package Manager State Detection"]
    Publisher --> Nats["NATS Message Publisher"]
    State --> Managers["Brew, Choco, And Winget"]
    Nats --> Tenant["OpenFrame Tenant Services"]
```

The run manager is an orchestration boundary between the client runtime and the report publisher. The publisher obtains the machine identifier, evaluates configured package managers and dependencies, and sends the resulting report to a machine-specific subject.

## Core Components

### Package Manager Report Run Manager

`PackageManagerReportRunManager` stores two pieces of state:

- `publisher`: a cloneable `PackageManagerReportPublisher` used for each report attempt.
- `wake`: an `Arc<Notify>` shared with the scheduler and returned to callers through `wake_handle`.

The structure does not retain a task join handle. Calling `start` schedules the background task and returns immediately.

### Constructor

`new(publisher)` creates a run manager with the supplied publisher and a fresh Tokio notification primitive. Each instance therefore has an independent wake channel.

### Wake Handle

`wake_handle()` returns a cloned `Arc<Notify>`. A caller that owns this handle can call Tokio Notify's notification operation to interrupt the scheduler's wait and request a report before the next periodic tick.

The wake operation is a trigger, not a queue of report records. Multiple notifications may be coalesced by Tokio's notification semantics, and the manager performs one publish attempt after it wakes.

### Start

`start()` clones the publisher and wake handle, logs that the manager is starting, and spawns the asynchronous scheduling loop with `tokio::spawn`.

The method is non-blocking. It does not wait for the first report and does not return a report result. Operational failures are recorded through the tracing `error` macro inside the spawned task.

## Scheduling And Timeout Policy

The scheduler uses the following internal durations:

| Constant or calculation | Value or meaning |
| --- | --- |
| `REPORT_INTERVAL` | 900 seconds, or 15 minutes |
| `PUBLISH_GRACE` | 10 seconds |
| `report_timeout()` | Presence-probe timeout multiplied by the number of manager IDs, plus the publish grace period |
| Tokio ticker interval | The greater of the 15-minute report interval and `report_timeout() + PUBLISH_GRACE` |

The timeout calculation uses `ManagerId::ALL.len().max(1)`, so it remains nonzero even if the manager list is empty. In the current package-manager model, the manager identifiers include Brew, Choco, and Winget. The multiplication allows time for each manager presence probe before adding a final publishing allowance.

The ticker is initialized with `interval(REPORT_INTERVAL.max(report_timeout + PUBLISH_GRACE))`. This prevents the normal schedule from starting a new cycle sooner than the timeout budget allows, while still preserving the intended 15-minute cadence when the probe budget is shorter.

## Runtime Process Flow

```mermaid
flowchart TD
    Start["start() called"] --> Spawn["Spawn Tokio task"]
    Spawn --> Wait["Wait for ticker tick or wake notification"]
    Wait --> Trigger{"Periodic or early trigger?"}
    Trigger -->|"Either trigger"| TimedPublish["Run publisher.publish() with report timeout"]
    TimedPublish --> Outcome{"Publish outcome"}
    Outcome -->|"Success"| Next["Return to scheduler wait"]
    Outcome -->|"Publisher error"| LogError["Log publish failure"]
    Outcome -->|"Timeout"| LogTimeout["Log timeout failure"]
    LogError --> Next
    LogTimeout --> Next
    Next --> Wait
```

The loop is intentionally resilient. A failed or timed-out report does not break the task; the manager returns to the wait state and allows the next scheduled or explicitly requested attempt to proceed.

## Interaction With The Report Publisher

The publisher performs the work that follows the scheduler trigger:

1. Reads the machine ID from the agent configuration service.
2. Builds a subject using the machine ID and the package-manager report subject suffix.
3. Checks whether a console user is present.
4. Evaluates the state of every identifier in `ManagerId::ALL`.
5. Optionally evaluates dependency state for dependencies whose package manager is present.
6. Logs the detected package-manager and dependency state.
7. Publishes the report through the NATS message publisher.

The manager wraps this complete operation in `timeout(report_timeout(), publisher.publish())`. Consequently, the timeout covers both state collection and message publication, not only network delivery.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Manager as Report Run Manager
    participant Publisher as Report Publisher
    participant Config as Agent Configuration
    participant Probe as Package Manager Probes
    participant Nats as NATS Publisher

    Runtime->>Manager: start()
    Manager->>Manager: Wait for tick or wake notification
    Runtime->>Manager: Notify wake handle, optional
    Manager->>Publisher: publish(), bounded by timeout
    Publisher->>Config: Get machine ID
    Publisher->>Probe: Check manager and dependency state
    Probe-->>Publisher: State results
    Publisher->>Nats: Publish machine-scoped report
    Nats-->>Publisher: Success or error
    Publisher-->>Manager: Result
    Manager->>Manager: Log error if needed, then wait again
```

## Wake-Up Behavior

The wake handle supports event-driven reporting without changing the periodic fallback:

- A caller obtains the handle from `wake_handle()`.
- The caller signals the handle when a fresh report is useful.
- The `select` expression resolves through `wake.notified()` instead of waiting for the ticker.
- The manager runs one bounded publish attempt.
- The loop resumes its normal wait and remains available for future notifications.

This design is useful when package-manager state may have changed after an installation, adoption, or update operation. The periodic ticker remains the recovery mechanism when no event-driven wake occurs.

## Error Handling And Observability

The manager distinguishes two failure classes:

- Publisher failure: `publisher.publish()` returns an error, which is logged as `Failed to report package manager state` with the error value.
- Timeout: the bounded future does not complete within the calculated duration, which is logged as `Package manager report timed out`.

A successful publish produces no manager-level log entry after the initial startup message. Detailed state logging is performed by the publisher before it sends the report.

Because the spawned task continues after either failure class, operators should interpret repeated error messages as failed report attempts rather than evidence that the scheduler has stopped. The source code does not expose retry counters, backoff state, or a shutdown method for this manager.

## Data And Delivery Boundaries

The run manager does not own persistent package-manager state. Its data boundary is the publisher result:

- Input: a cloneable `PackageManagerReportPublisher` and optional wake notifications.
- Processing: scheduling, timeout enforcement, and error logging.
- Output: no direct return value; the publisher sends the report through NATS.

The package-manager model currently distinguishes Brew, Choco, and Winget. Presence detection is delegated to the package-manager core, while dependency reports are derived only when their corresponding manager is present and dependency reporting is enabled.

## Lifecycle And Concurrency

### Startup

The client constructs the manager with `new` and calls `start`. Startup creates one background task. The manager logs its startup before spawning that task.

### Steady State

The task waits on two asynchronous sources: the interval ticker and the shared notification. Once either source resolves, the manager executes exactly one bounded publish attempt and then loops.

### Concurrent Triggers

The periodic ticker and wake notification are selected concurrently. The implementation does not serialize or count separate trigger causes beyond Tokio's `select` and `Notify` behavior. Report construction and publication are awaited within the loop, so the manager does not intentionally start overlapping publishes from this task.

### Shutdown

No explicit stop or cancellation API is defined in this module. Task termination therefore depends on the Tokio runtime being shut down or the spawned task being cancelled externally.

## Operational Considerations

- **Report freshness:** use the wake handle after package-manager changes when an immediate update is required; otherwise reports are refreshed on the periodic schedule.
- **Probe duration:** adding package-manager identifiers increases the calculated timeout because the timeout budget scales with `ManagerId::ALL`.
- **Network availability:** NATS or configuration failures are surfaced as publisher errors and do not stop future attempts.
- **Long-running task ownership:** callers should ensure `start` is invoked once per intended manager instance, because the module does not provide duplicate-start protection.
- **Configuration:** report contents and dependency inclusion are controlled by the publisher and its configuration service, not by the run manager.

## Relationship To Neighboring Package-Manager Services

The module is part of the package-manager service area alongside the package-manager core, report publisher, package-update manager, adoption runner, state model, and update gate. Those neighboring responsibilities should remain separate:

- Package-manager core defines manager identities, dependencies, and presence detection.
- Package-manager report publisher builds and sends the report.
- Package-manager report run manager schedules and bounds publication.
- Package-update and adoption services perform package changes and can use the wake handle to request fresher reporting.
- Package-manager state and update-gate services provide decision and coordination logic outside this scheduler.

The module tree supplied for this documentation identifies these neighboring modules, but no sibling documentation files were generated in this run. References above therefore use module names rather than unverified local links.

## Summary

The Package Manager Report Run Manager is a small but important reliability boundary. It combines a 15-minute periodic schedule with an externally triggerable wake path, calculates a probe-aware timeout, delegates report construction and NATS delivery, and keeps running after individual failures. This separation lets package-manager operations request timely state publication without coupling operational changes to the report transport implementation.
