# Services Package Manager Report Run Manager

The Services Package Manager Report Run Manager module schedules recurring publication of package-manager state from the OpenFrame client. It is implemented in the `openframe_agent_lib` artifact consumed by this repository and coordinates the package-manager report publisher with a periodic timer and an explicit wake-up signal.

Source implementation: [report_run_manager.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_run_manager.rs)

## Purpose And Scope

The Services Package Manager Report Run Manager module is a small asynchronous orchestration layer. It does not probe package managers itself and does not construct the report payload. Instead, it:

- owns a `PackageManagerReportPublisher`;
- schedules report runs at a regular interval;
- accepts an explicit wake-up notification for an out-of-band run;
- bounds each publication attempt with a calculated timeout; and
- logs publication failures and timeouts without stopping the background loop.

The implementation belongs to the OpenFrame client service layer. In this repository, that client is delivered as part of the `openframe_agent_lib` dependency at version `v0.0.5`; the Rust source is maintained in the OpenFrame OSS Library.

## Architectural Position

The manager sits between client startup or service wiring and the package-manager reporting pipeline. The run manager controls *when* work occurs, while the publisher controls *what* is collected and sent.

```mermaid
flowchart LR
    Startup["OpenFrame Client Startup"] --> RunManager["Package Manager Report Run Manager"]
    RunManager --> Publisher["Package Manager Report Publisher"]
    Publisher --> Probe["Package Manager State Probes"]
    Publisher --> Message["Package Manager Report"]
    Message --> Nats["NATS Message Publisher"]
    WakeSource["Client Event or Service Signal"] --> Wake["Tokio Notify"]
    Wake --> RunManager
```

The module is therefore a scheduler and reliability boundary, not a package inventory implementation. The publisher is injected into the manager, which keeps scheduling independent from package-manager detection, configuration lookup, and message transport.

## Main Components

### `PackageManagerReportRunManager`

`PackageManagerReportRunManager` contains two fields:

- `publisher`: a cloneable `PackageManagerReportPublisher` used for each report attempt;
- `wake`: an `Arc<tokio::sync::Notify>` shared with callers that need to request an immediate run.

The manager exposes three operations:

| Operation | Role |
| --- | --- |
| `new(publisher)` | Creates a manager and allocates its shared wake-up notifier. |
| `wake_handle()` | Returns a cloned `Arc<Notify>` that another component can notify. |
| `start()` | Spawns the asynchronous scheduling loop. |

### `PackageManagerReportPublisher`

The injected publisher performs the report work. Based on the supplied implementation, a publication:

1. obtains the machine identifier from the agent configuration service;
2. builds a machine-scoped package-manager subject;
3. checks whether a console user is present;
4. evaluates every `ManagerId` in `ManagerId::ALL`;
5. optionally evaluates dependency presence for managers that are present; and
6. publishes the resulting report through the NATS message publisher.

The run manager treats that operation as an asynchronous `Result` and does not need to know the report schema.

### `Notify` Wake Handle

`wake_handle()` returns the same notifier shared by the background loop. A caller can invoke `notify_one` or `notify_waiters` on the returned handle to cause the loop to leave its wait state and begin a publication attempt. The manager does not expose a separate queue or payload for wake events; the notification only requests another report run.

## Scheduling And Timeout Policy

The implementation defines three timing values or calculations:

| Item | Behavior |
| --- | --- |
| Report interval | `REPORT_INTERVAL`, fixed at 900 seconds, or 15 minutes. |
| Publish grace | `PUBLISH_GRACE`, fixed at 10 seconds. |
| Report timeout | The number of manager IDs, multiplied by the parent package-manager presence probe timeout, plus the publish grace period. |

The timeout calculation is:

```text
report timeout = max(number of manager IDs, 1) × presence probe timeout + 10 seconds
```

Using `max(..., 1)` ensures the calculation still has a nonzero probe budget if the manager list is ever empty. In the current package-manager model, `ManagerId` includes Brew, Choco, and Winget, and the calculation uses the length of `ManagerId::ALL` rather than hard-coding that list in the run manager.

The ticker interval is configured as the larger of the normal report interval and the calculated report timeout plus another publish-grace period. This prevents a long, bounded publication window from being shorter than the scheduler period.

```mermaid
flowchart TD
    Start["Start Background Loop"] --> Calculate["Calculate Report Timeout"]
    Calculate --> Configure["Configure Interval With Maximum"]
    Configure --> Wait["Wait For Timer Or Wake Notification"]
    Wait --> Publish["Run Publisher With Timeout"]
    Publish --> Outcome{"Publication Outcome"}
    Outcome --> Success["Continue Loop"]
    Outcome --> Failure["Log Error And Continue"]
    Outcome --> Timeout["Log Timeout And Continue"]
    Success --> Wait
    Failure --> Wait
    Timeout --> Wait
```

## Execution Flow

### Startup

Calling `start()` clones the publisher and wake notifier into the task, logs that the manager is starting, and launches a Tokio task with `tokio::spawn`. The caller does not receive a join handle, so lifecycle management is intentionally fire-and-forget from the manager API.

### Waiting For Work

The task waits in a `tokio::select!` over two events:

- the periodic ticker becoming ready; or
- the shared notifier receiving a wake-up notification.

Either event leads to the same publication path. A wake-up does not cancel or replace a publication that is already running because the notification is only observed while the task is in the select wait.

### Publishing

The selected path calls `publisher.publish()` inside `tokio::time::timeout(report_timeout, ...)`. The result is handled in three ways:

- `Ok(Ok(()))`: the report completed successfully and the loop waits for the next trigger;
- `Ok(Err(error))`: the publisher returned an error, which is logged as a failed package-manager-state report;
- `Err(_)`: the timeout elapsed before publication completed, which is logged as a package-manager-report timeout.

Neither an application error nor a timeout terminates the task. The next scheduled or explicitly requested run can proceed.

### Publication Data Flow

```mermaid
sequenceDiagram
    participant Timer as Scheduler
    participant Manager as Report Run Manager
    participant Publisher as Report Publisher
    participant Config as Agent Configuration
    participant Probe as Manager Probes
    participant Nats as NATS Publisher

    Timer->>Manager: Timer tick or wake notification
    Manager->>Publisher: publish within timeout
    Publisher->>Config: Read machine identifier
    Config-->>Publisher: Machine identifier
    Publisher->>Probe: Evaluate manager presence
    Probe-->>Publisher: Manager states
    Publisher->>Nats: Publish machine package-manager report
    Nats-->>Publisher: Result
    Publisher-->>Manager: Success or error
    Manager-->>Timer: Continue scheduling
```

## Failure Handling And Reliability

The manager provides bounded, nonfatal failure handling:

- **Publisher error:** logged with the publisher error value; the scheduling loop remains active.
- **Timeout:** logged as a package-manager report timeout; the task remains active.
- **Repeated failures:** not internally backoff-managed by this module. The ticker continues to provide future attempts at its configured interval, and external callers may still request wake-triggered attempts.
- **Concurrent runs:** the implementation has one loop and awaits each publication before returning to the select. It therefore does not start a second publication from this manager while the previous publication is still in progress.
- **Shutdown:** no explicit stop or cancellation API is defined in the supplied component. Task cancellation is consequently owned by the Tokio runtime or by the broader client lifecycle.

## Relationship To Package Manager Reporting

The manager depends on the package-manager reporting abstractions in the same service area:

- `ManagerId` supplies the set of package managers considered by the report and includes Brew, Choco, and Winget.
- Presence detection determines whether each manager is present, absent, or unknown.
- The publisher converts manager and dependency observations into the report payload.
- The NATS publisher delivers the payload to a machine-specific subject.

The manager deliberately does not decide whether dependency reporting is enabled, interpret individual dependency states, or select the transport subject. Those responsibilities remain with the publisher and its collaborators.

## Operational Considerations

### Triggering An Immediate Report

Components that receive the `Arc<Notify>` returned by `wake_handle()` can request an immediate report without waiting for the next periodic tick. The notification carries no reason or report content, so consumers should use it only as a scheduling signal.

### Interpreting Logs

The following log messages identify the manager's lifecycle and failure states:

- `Starting package manager report run manager` indicates that the background task was launched.
- `Failed to report package manager state: ...` indicates that the publisher returned an application error.
- `Package manager report timed out` indicates that the bounded publication window expired.

A successful publication does not emit a manager-specific success message in the supplied implementation, although the publisher logs the package-manager report details before sending it.

### Configuration Dependencies

The manager itself has no configuration fields beyond the injected publisher and notifier. Runtime behavior still depends indirectly on the publisher's configuration service, NATS connectivity, package-manager probe behavior, and the parent package-manager timeout constant. Changes to the number of manager IDs or probe timeout affect the calculated publication deadline.

## API Summary

```rust
pub struct PackageManagerReportRunManager {
    publisher: PackageManagerReportPublisher,
    wake: Arc<Notify>,
}

impl PackageManagerReportRunManager {
    pub fn new(publisher: PackageManagerReportPublisher) -> Self;
    pub fn wake_handle(&self) -> Arc<Notify>;
    pub fn start(&self);
}
```

The API is intentionally minimal: construction injects the reporting dependency, `wake_handle` exposes a scheduling signal, and `start` activates the long-running task.

## Design Notes

1. **Dependency injection:** accepting `PackageManagerReportPublisher` in `new` keeps scheduling separate from report assembly and transport.
2. **Shared notification:** `Arc<Notify>` allows external client services to request a report without coupling them to the task implementation.
3. **Dynamic timeout sizing:** basing the deadline on `ManagerId::ALL` scales the timeout with the number of presence probes.
4. **Resilient loop:** logging errors and continuing prevents a transient configuration, probe, or transport failure from permanently disabling package-manager reporting.
5. **Single-flight execution:** the loop waits for each publication to finish or time out before accepting the next trigger, avoiding overlapping report attempts within this manager.

## Source And Dependency Context

The implementation documented here is supplied by the OpenFrame OSS Library source file linked above and runs through this repository's OpenFrame client. The repository's pinned upstream artifact is `openframe_agent_lib` version `v0.0.5`; the source file shown in the component context is from commit `7a569d782b661df3a80986fb78063b66ec1c244b` of that library.
