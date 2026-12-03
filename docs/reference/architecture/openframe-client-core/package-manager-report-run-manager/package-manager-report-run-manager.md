# Package Manager Report Run Manager

## Overview

The Package Manager Report Run Manager is the asynchronous scheduling component that periodically asks the package-manager report publisher to publish the client machine's package-manager state. It belongs to the OpenFrame client library and is executed by the tenant's client application through the `openframe_agent_lib` artifact.

The manager combines two triggers:

- A periodic timer, configured for a nominal 15-minute interval.
- An externally controlled wake notification, exposed through `wake_handle`, for situations where a report should be attempted before the next scheduled tick.

Each triggered run is bounded by a timeout derived from the number of package-manager probes. A successful publication is silent, while publisher failures and timeouts are recorded through `tracing` error events.

## Responsibilities

The module has a deliberately narrow responsibility:

1. Own a `PackageManagerReportPublisher`.
2. Own a shared Tokio `Notify` used to wake the reporting loop.
3. Start one background Tokio task that waits for either a timer tick or a wake notification.
4. Invoke the publisher with a calculated deadline.
5. Log publication failures without terminating the long-lived loop.

It does not discover package managers, construct the report payload, persist report state, or define the transport protocol. Those concerns belong to the package-manager core and report-publisher components.

## Module Position

The module is part of the package-manager service area in the OpenFrame client library. In this repository, that library is consumed at runtime by the client application rather than reimplemented in the tenant service.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> RunManager["Package Manager Report Run Manager"]
    RunManager --> Publisher["Package Manager Report Publisher"]
    Publisher --> ManagerState["Package Manager State and Presence"]
    Publisher --> Nats["NATS Message Publisher"]
    Publisher --> Config["Agent Configuration Service"]
```

The implementation source is in the [OpenFrame OSS Library report run manager](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_run_manager.rs). The library artifact consumed by the client is `openframe_agent_lib` version `v0.0.5`.

## Core Types And Functions

### `PackageManagerReportRunManager`

The manager stores two fields:

- `publisher`: a cloneable `PackageManagerReportPublisher` used to produce and send reports.
- `wake`: an `Arc<tokio::sync::Notify>` shared with the background task and returned to callers that need to request an early run.

### `new`

`new(publisher)` constructs the manager and creates a fresh notification primitive. The publisher is retained by value, while the notification is reference-counted so the caller and the spawned task can share it safely.

### `wake_handle`

`wake_handle()` returns an `Arc<Notify>` pointing at the manager's wake signal. The method does not start the manager or publish a report. A caller can use the handle to notify the waiting task and cause an early reporting attempt.

### `start`

`start()` clones the publisher and wake handle, logs startup, and spawns an asynchronous Tokio task. The method itself does not await the task and has no result value. Once started, the task continues until its runtime is shut down.

The implementation does not expose a stop method or a task join handle. Callers should therefore treat the manager as a runtime-scoped background service.

## Scheduling Model

Two constants control the normal schedule:

- `REPORT_INTERVAL`: 900 seconds, or 15 minutes.
- `PUBLISH_GRACE`: 10 seconds.

The effective timer interval is calculated as:

```text
max(REPORT_INTERVAL, report_timeout() + PUBLISH_GRACE)
```

This prevents the next nominal tick from being scheduled sooner than the allowed publication window when the number of package-manager probes makes the timeout larger than 15 minutes.

The loop waits for either event:

```mermaid
flowchart TD
    Start["Background Task Started"] --> Wait["Wait For Timer Or Wake Notification"]
    Wait -->|"Timer Tick"| Deadline["Run Publisher With Deadline"]
    Wait -->|"Wake Notification"| Deadline
    Deadline --> Result{{"Publication Completed?"}}
    Result -->|"Success"| Wait
    Result -->|"Publisher Error"| LogError["Log Publication Error"]
    Result -->|"Timeout"| LogTimeout["Log Timeout Error"]
    LogError --> Wait
    LogTimeout --> Wait
```

A wake notification does not replace periodic scheduling. It only causes an additional attempt; the ticker remains active after the attempt completes.

## Timeout Calculation

The private `report_timeout()` function derives the deadline from the number of manager identifiers:

```text
probe_count = max(number of ManagerId::ALL entries, 1)
report_timeout = probe_count * PRESENCE_PROBE_TIMEOUT_SECS + PUBLISH_GRACE
```

The minimum probe count of one ensures that the timeout remains meaningful even if the manager identifier collection is empty. With the current package-manager model, the identifiers include Brew, Choco, and Winget. Their presence checks can differ by platform, so the timeout is scaled to the configured probe budget rather than hard-coded to one operation.

The additional 10-second grace period gives the publisher time to assemble and transmit the report after presence probes complete.

## Publication Flow

The run manager delegates all report work to `PackageManagerReportPublisher::publish()`. The available publisher structure contains a NATS publisher, an agent configuration service, and a flag controlling whether report dependencies are included.

```mermaid
sequenceDiagram
    participant Timer as Scheduler
    participant Run as Run Manager
    participant Pub as Report Publisher
    participant Probe as Manager Presence Checks
    participant Config as Agent Configuration
    participant Bus as NATS

    Timer->>Run: Timer tick or wake notification
    Run->>Run: Calculate report timeout
    Run->>Pub: publish()
    Pub->>Probe: Inspect configured package managers
    Probe-->>Pub: Presence and state results
    Pub->>Config: Read reporting identity or credentials
    Config-->>Pub: Configuration data
    Pub->>Bus: Publish package-manager report
    Bus-->>Pub: Publish result
    Pub-->>Run: Ok or error
    Run-->>Timer: Continue waiting
```

The run manager does not inspect the returned report or interpret package-manager states. It only distinguishes the publisher's successful result, returned error, and timeout.

## Error Handling

The publisher call is wrapped in Tokio's `timeout`:

- `Ok(Ok(()))`: the report completed successfully and no error is logged by this module.
- `Ok(Err(error))`: the publisher returned an error. The manager logs `Failed to report package manager state` and continues its loop.
- `Err(_)`: the deadline elapsed before publication completed. The manager logs `Package manager report timed out` and continues its loop.

Errors are intentionally non-fatal to the client process. A transient NATS, configuration, or platform-probe problem affects the current report attempt but does not stop future periodic or explicitly awakened attempts.

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Publishing: timer or wake
    Publishing --> Waiting: success
    Publishing --> Waiting: publisher error
    Publishing --> Waiting: timeout
    Waiting --> [*]: runtime shutdown
```

## Concurrency And Lifecycle

The manager uses Tokio primitives for lifecycle and synchronization:

- `tokio::spawn` runs the scheduler independently of the caller.
- `Arc` shares the publisher and notification handle between the caller-owned manager and the task.
- `Notify` provides an event-like wake-up without polling.
- `tokio::select!` waits efficiently for either scheduling source.

The task performs one publication attempt at a time. A timer tick or wake notification is consumed before entering the timeout-wrapped publisher call; the code does not create overlapping publication calls within a single task.

`start()` has no idempotence guard in the shown implementation. Calling it more than once creates more than one background loop, each with its own ticker but sharing the same publisher and wake notification. Integration code should start one manager instance once unless duplicate reporting loops are explicitly intended.

## Integration Guidance

A typical integration sequence is:

1. Construct or obtain a `PackageManagerReportPublisher`.
2. Pass it to `PackageManagerReportRunManager::new`.
3. Obtain `wake_handle()` if another service needs to request an immediate report.
4. Call `start()` from an active Tokio runtime.
5. Keep the manager and its runtime alive for as long as reports are required.

The wake handle should be treated as a trigger, not as a completion signal. Notifying it requests an attempt but does not report whether publication succeeded. Publication outcomes are observable through the manager's tracing logs and the publisher's own behavior.

## Operational Behavior

### Normal Operation

Under normal conditions, the manager publishes approximately every 15 minutes. The actual interval is never shorter than the calculated timeout plus grace period, because the ticker uses the maximum of those values.

### Event-Driven Reporting

A caller can notify the returned `Notify` handle after a package-manager change, configuration update, or another event that makes a fresh report useful. The next loop iteration wakes immediately rather than waiting for the next periodic tick.

### Slow Or Unavailable Dependencies

If presence checks or NATS publication exceed the calculated deadline, the manager emits a timeout error and returns to its wait state. It does not retry immediately inside the same iteration; the next attempt comes from a later timer tick or wake notification.

### Runtime Shutdown

Because the scheduler is spawned with Tokio and no join handle is retained, shutting down the Tokio runtime terminates the task as part of runtime teardown. The module does not provide explicit shutdown coordination.

## Related Package-Manager Responsibilities

The surrounding package-manager components divide responsibilities as follows:

- Package-manager core defines manager identities, dependency concepts, and presence classification.
- Package-manager report publisher prepares and sends the report.
- Package-manager state represents states such as present, missing, unsupported, and unknown.
- Package-manager adopt and package-update components handle package changes; they are not invoked directly by this scheduler.
- The report run manager coordinates when reporting occurs and bounds how long a report attempt may run.

Keeping these responsibilities separate allows package discovery and update operations to evolve without changing the scheduler's timer, wake, and timeout behavior.

## Observability

The manager emits one informational startup event:

```text
Starting package manager report run manager
```

It emits error events for publisher failures and deadline expiration:

```text
Failed to report package manager state: <error>
Package manager report timed out
```

These events are useful for distinguishing an application that is not scheduling reports from one that is scheduling reports but cannot complete publication.

## Summary

The Package Manager Report Run Manager is a small, long-lived orchestration loop. It provides periodic and event-driven execution, calculates a probe-aware deadline, delegates report creation and transport to the publisher, and isolates individual failures from the client runtime. Its principal integration contract is the `start` method for lifecycle activation and the `wake_handle` method for requesting an early report.
