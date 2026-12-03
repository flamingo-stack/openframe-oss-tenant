# Scheduler

## Purpose

The Scheduler module is the periodic-work orchestration layer used by the OpenFrame client service. It is supplied by the `com.openframe.oss:openframe-client-core` library and runs inside this repository's `openframe/services/openframe-client` service.

The module does not implement the underlying RMM, software-management, or Fleet operations itself. Instead, each scheduler is a Spring component that:

- Activates only when its required feature is enabled.
- Invokes one focused application service on a fixed delay or cron schedule.
- Uses ShedLock where multiple service instances could otherwise perform the same sweep concurrently.
- Logs failures at the scheduler boundary so one failed run does not terminate the scheduling process.

The library source for all components documented here is [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler).

## Runtime Context

The Scheduler module runs as part of the OpenFrame client service. It coordinates background work for device connectivity, Fleet metadata, script execution, software delivery, package adoption, and tool operating-system compatibility.

```mermaid
flowchart LR
    App["OpenFrame client service"] --> Spring["Spring scheduling"]
    Spring --> Gates["Property feature gates"]
    Gates --> Jobs["Scheduler components"]
    Jobs --> Services["RMM and Fleet application services"]
    Services --> State["Persistent state and delivery records"]
    Services --> Devices["Connected devices and tool agents"]
    Jobs -.-> Lock["ShedLock coordination"]
```

## Architecture Overview

Each component follows the same high-level control flow. Spring creates the component through constructor injection, schedules its public method, and optionally applies a distributed lock. The method catches exceptions around the delegated operation and records a component-specific error message.

```mermaid
flowchart TD
    Trigger["Timer trigger"] --> Enabled{"Feature enabled?"}
    Enabled -->|"No"| Disabled["Component not created"]
    Enabled -->|"Yes"| LockCheck{"Lock available?"}
    LockCheck -->|"No"| Skip["Run skipped by ShedLock"]
    LockCheck -->|"Yes"| Invoke["Invoke delegated service"]
    Invoke --> Success["Sweep completes"]
    Invoke --> Failure["Log error and finish run"]
```

### Scheduling Primitives

The module uses two Spring scheduling styles:

- **Fixed delay:** The next run is calculated after the previous invocation completes. This is used for short polling, retry, dispatch, and watchdog sweeps.
- **Cron:** The operation runs at wall-clock times, using UTC for schedule runners and the Fleet facts backfill. This is used for due-schedule processing and hourly metadata repair.
- **Initial delay:** The tool OS support sweep waits before its first execution, allowing the client to finish startup before checking support data.

Intervals, cron expressions, lock durations, and initial delays are externalized through Spring properties. Defaults are defined by the scheduler annotations where the source provides them; properties without defaults must be supplied by the deployed configuration.

### Concurrency and Failure Isolation

Most schedulers use `@SchedulerLock` with a stable lock name plus `lockAtMostFor` and `lockAtLeastFor` settings. This prevents duplicate work when multiple client-service instances share the same lock provider. The watchdog scheduler intentionally has no lock annotation in the supplied source, so its deployment should be treated as a single-runner responsibility unless another coordination mechanism is configured around it.

Every scheduler catches `Exception` around its delegated service call. The catch prevents an operation-specific failure from escaping the scheduled invocation and logs a message that identifies the failed sweep. The implementation does not retry inside the scheduler; retry behavior belongs to the delegated service or to a dedicated retry scheduler.

## Scheduler Responsibilities

| Scheduler | Trigger and default | Feature gate | Delegated operation | Coordination |
| --- | --- | --- | --- | --- |
| `DeviceOnlineDispatchScheduler` | Fixed delay, 60 seconds | None | Processes devices that became online | ShedLock, 10 seconds minimum and 2 minutes maximum by default |
| `FleetHostFactsBackfillScheduler` | At minute 15 of every hour, UTC | `openframe.fleet.host-facts.backfill.enabled`, enabled by default | Backfills Fleet host facts | ShedLock, 5 minutes minimum and 1 hour maximum by default |
| `PackageAdoptEngineFailureScheduler` | Fixed delay, 60 seconds | `openframe.rmm.software.enabled=true` | Sweeps failed package-adoption engine work | ShedLock, 10 seconds minimum and 2 minutes maximum by default |
| `PackageAutoUpdateTriggerScheduler` | Configured fixed delay | Spring Cloud Stream, software support, and auto-update trigger all enabled | Starts the package auto-update trigger | ShedLock, all timing values required from configuration |
| `ScheduleJobExecutionWatchdogScheduler` | Fixed delay, 60 seconds | `openframe.rmm.schedule.watchdog.enabled=true` | Marks stuck schedule jobs as failed | No ShedLock annotation in source |
| `ScheduleScriptScheduler` | At minute 0 and 30 of every hour, UTC | `openframe.rmm.schedule.runner.enabled=true` | Runs due script schedules | ShedLock, 10 seconds minimum and 5 minutes maximum by default |
| `ScriptDeliveryRetryScheduler` | Configured fixed delay | `openframe.rmm.execution.retry.enabled=true` | Retries stuck queued deliveries | ShedLock, timing values required from configuration |
| `ScriptExecutionWatchdogScheduler` | Configured fixed delay | `openframe.rmm.execution.watchdog.enabled=true` | Marks stuck script executions as failed | ShedLock, timing values required from configuration |
| `SoftwareBundleOnlineDispatchScheduler` | Fixed delay, 60 seconds | `openframe.rmm.software.enabled=true` | Processes software bundles for devices that became online | ShedLock, 10 seconds minimum and 2 minutes maximum by default |
| `SoftwareScheduleOnlineDispatchScheduler` | Fixed delay, 60 seconds | `openframe.rmm.software.enabled=true` | Processes software schedules for reconnected devices | ShedLock, 10 seconds minimum and 2 minutes maximum by default |
| `SoftwareScheduleScheduler` | At minute 0 and 30 of every hour, UTC | Schedule runner and software support both enabled | Runs due software schedules | ShedLock, 10 seconds minimum and 5 minutes maximum by default |
| `ToolOsSupportSweepScheduler` | Fixed delay, 1 hour, after a 5-minute initial delay | None | Sweeps minimum operating-system support for tools | ShedLock, 5 minutes minimum and 2 hours maximum by default |

## Connectivity and Device Dispatch

### Device Online Dispatch

`DeviceOnlineDispatchScheduler` invokes `DeviceOnlineDispatchService.processDevicesBecameOnline()` every 60 seconds by default. Its purpose is to find work that became eligible when devices transitioned online and dispatch that work through the client RMM flow.

The `deviceOnlineDispatch` lock ensures that only one service instance performs the online-device sweep at a time. Failures are logged as `DEVICE_ONLINE dispatch sweep failed` and do not stop later executions.

### Software Bundle Online Dispatch

`SoftwareBundleOnlineDispatchScheduler` is enabled only when `openframe.rmm.software.enabled` is `true`. It invokes `SoftwareBundleOnlineDispatchService.processDevicesBecameOnline()` every 60 seconds by default. This separates software-bundle delivery from general device-online dispatch while using the same online transition as its trigger.

### Software Schedule Online Dispatch

`SoftwareScheduleOnlineDispatchScheduler` is also gated by `openframe.rmm.software.enabled`. It invokes `SoftwareScheduleOnlineDispatchService.processReconnectedDevices()` every 60 seconds by default. The operation is specifically for devices that reconnect, allowing software schedules missed during disconnection to be considered again.

```mermaid
flowchart TD
    Online["Device becomes online or reconnects"] --> DeviceSweep["Device online dispatch"]
    Online --> BundleSweep["Software bundle online dispatch"]
    Online --> ScheduleSweep["Software schedule reconnect dispatch"]
    DeviceSweep --> DeviceService["DeviceOnlineDispatchService"]
    BundleSweep --> BundleService["SoftwareBundleOnlineDispatchService"]
    ScheduleSweep --> ScheduleService["SoftwareScheduleOnlineDispatchService"]
    DeviceService --> Delivery["RMM delivery work"]
    BundleService --> Delivery
    ScheduleService --> Delivery
```

## Scheduled Script and Software Work

### Script Schedule Runner

`ScheduleScriptScheduler` is created only when `openframe.rmm.schedule.runner.enabled` is `true`. At 00 and 30 minutes of every UTC hour by default, it calls `ScheduleScriptExecutionService.runDueSchedules()`.

The scheduler lock is named `scriptScheduleRunner`. The default five-minute maximum lock duration bounds a stuck run, while the ten-second minimum keeps a very short run from being immediately repeated by another instance.

### Software Schedule Runner

`SoftwareScheduleScheduler` requires both `openframe.rmm.schedule.runner.enabled=true` and `openframe.rmm.software.enabled=true`. It uses the same twice-hourly UTC pattern as the script runner and delegates to `SoftwareScheduleExecutionService.runDueSchedules()`.

Its separate `softwareScheduleRunner` lock prevents software schedule work from sharing a lock namespace with script schedules. This allows the two domains to be configured and monitored independently.

```mermaid
flowchart LR
    Clock["UTC cron trigger"] --> ScriptGate["Script runner gate"]
    Clock --> SoftwareGate["Software runner and software feature gates"]
    ScriptGate --> ScriptRunner["ScheduleScriptScheduler"]
    SoftwareGate --> SoftwareRunner["SoftwareScheduleScheduler"]
    ScriptRunner --> ScriptService["ScheduleScriptExecutionService"]
    SoftwareRunner --> SoftwareService["SoftwareScheduleExecutionService"]
    ScriptService --> ScriptDelivery["Script execution and delivery"]
    SoftwareService --> SoftwareDelivery["Software schedule execution"]
```

## Reliability, Retry, and Watchdogs

### Package Adoption Failure Sweep

`PackageAdoptEngineFailureScheduler` runs only when software functionality is enabled. Every 60 seconds by default, it invokes `PackageAdoptEngineFailureSweep.sweep()` to process package-adoption engine failures. The scheduler provides the periodic trigger and distributed coordination; recovery semantics are implemented by the sweep service.

### Script Delivery Retry

`ScriptDeliveryRetryScheduler` is enabled by `openframe.rmm.execution.retry.enabled`. It invokes `ScriptDeliveryRetryService.retryStuckQueuedDeliveries()` at the configured fixed delay. Its log message identifies the target state as `QUEUED`, making the scheduler useful for diagnosing deliveries that remain queued without progressing.

### Script Execution Watchdog

`ScriptExecutionWatchdogScheduler` is enabled by `openframe.rmm.execution.watchdog.enabled`. It calls `ScriptExecutionWatchdogService.markStuckExecutionsAsFailed()` at the configured interval. This turns stale execution records into explicit failures rather than leaving them indefinitely active.

### Schedule Job Watchdog

`ScheduleJobExecutionWatchdogScheduler` is enabled by `openframe.rmm.schedule.watchdog.enabled`. It calls `ScheduleJobExecutionWatchdogService.markStuckScheduleJobsAsFailed()` every 60 seconds by default. Unlike the other watchdog and retry schedulers documented here, the supplied class has no `@SchedulerLock`, so the runtime topology must ensure that duplicate watchdog sweeps are acceptable or that only one active instance executes it.

```mermaid
flowchart TD
    Queued["Queued delivery remains unchanged"] --> Retry["Script delivery retry"]
    Running["Script execution remains active"] --> ExecutionWatchdog["Script execution watchdog"]
    Scheduled["Schedule job remains active"] --> ScheduleWatchdog["Schedule job watchdog"]
    Adopted["Package adoption engine failure"] --> AdoptWatchdog["Package adoption failure sweep"]
    Retry --> Reattempt["Retry delivery"]
    ExecutionWatchdog --> FailedExecution["Mark execution failed"]
    ScheduleWatchdog --> FailedSchedule["Mark schedule job failed"]
    AdoptWatchdog --> Recovery["Continue failure handling"]
```

## Fleet Metadata Repair

`FleetHostFactsBackfillScheduler` repairs missing hardware facts for machines known to Fleet. The source describes facts such as serial number, computer name, model, manufacturer, and OS UUID. It runs at minute 15 of every UTC hour by default and delegates to `FleetHostFactsBackfillService.backfill()`.

The component is enabled by default through `matchIfMissing = true`. Set `openframe.fleet.host-facts.backfill.enabled=false` to disable it. The backfill service controls which machines qualify and how failed or previously unavailable machines are reconsidered; the scheduler only supplies the periodic trigger and lock boundary.

## Tool Operating-System Support

`ToolOsSupportSweepScheduler` runs once per hour by default, with a five-minute initial delay. It invokes `ToolOsSupportSweepService.sweep()` and uses the `toolOsSupportSweep` ShedLock name.

The `PT1H` and `PT5M` defaults use ISO-8601 duration syntax. The sweep's error message says `Minimum OS version sweep failed`, indicating that the operation evaluates tool compatibility against minimum operating-system support requirements. No feature-gate annotation is present, so the component is registered whenever its containing application context is active.

## Configuration Reference

The following properties are read directly by the scheduler components. The exact value syntax is interpreted by Spring scheduling and ShedLock.

### Device and Fleet Scheduling

- `openframe.rmm.device-online.dispatch.interval`
- `openframe.rmm.device-online.dispatch.lock-at-most-for`
- `openframe.rmm.device-online.dispatch.lock-at-least-for`
- `openframe.fleet.host-facts.backfill.enabled`
- `openframe.fleet.host-facts.backfill.cron`
- `openframe.fleet.host-facts.backfill.lock-at-most-for`
- `openframe.fleet.host-facts.backfill.lock-at-least-for`

### Software and Package Scheduling

- `openframe.rmm.software.enabled`
- `openframe.rmm.software.adopt.failure-sweep.interval`
- `openframe.rmm.software.adopt.failure-sweep.lock-at-most-for`
- `openframe.rmm.software.adopt.failure-sweep.lock-at-least-for`
- `openframe.rmm.software.auto-update.trigger.enabled`
- `openframe.rmm.software.auto-update.trigger.interval`
- `openframe.rmm.software.auto-update.trigger.lock-at-most-for`
- `openframe.rmm.software.auto-update.trigger.lock-at-least-for`
- `openframe.rmm.software.bundle.online-dispatch.interval`
- `openframe.rmm.software.bundle.online-dispatch.lock-at-most-for`
- `openframe.rmm.software.bundle.online-dispatch.lock-at-least-for`
- `openframe.rmm.software.schedule.online-dispatch.interval`
- `openframe.rmm.software.schedule.online-dispatch.lock-at-most-for`
- `openframe.rmm.software.schedule.online-dispatch.lock-at-least-for`
- `openframe.rmm.software-schedule.runner.cron`
- `openframe.rmm.software-schedule.runner.lock-at-most-for`
- `openframe.rmm.software-schedule.runner.lock-at-least-for`

### Script and Watchdog Scheduling

- `openframe.rmm.schedule.runner.enabled`
- `openframe.rmm.schedule.runner.cron`
- `openframe.rmm.schedule.runner.lock-at-most-for`
- `openframe.rmm.schedule.runner.lock-at-least-for`
- `openframe.rmm.schedule.watchdog.enabled`
- `openframe.rmm.schedule.watchdog.interval`
- `openframe.rmm.execution.retry.enabled`
- `openframe.rmm.execution.retry.interval`
- `openframe.rmm.execution.retry.lock-at-most-for`
- `openframe.rmm.execution.retry.lock-at-least-for`
- `openframe.rmm.execution.watchdog.enabled`
- `openframe.rmm.execution.watchdog.interval`
- `openframe.rmm.execution.watchdog.lock-at-most-for`
- `openframe.rmm.execution.watchdog.lock-at-least-for`

### Tool Support Scheduling

- `openframe.tool-os-support.sweep.interval`
- `openframe.tool-os-support.sweep.initial-delay`
- `openframe.tool-os-support.sweep.lock-at-most-for`
- `openframe.tool-os-support.sweep.lock-at-least-for`

## Operational Considerations

1. **Use UTC consistently for cron jobs.** Both schedule runners and Fleet backfill explicitly set `zone = "UTC"`, so operational expectations should be expressed in UTC rather than host-local time.
2. **Keep lock durations longer than normal work.** A lock that expires while a sweep is still running can permit overlapping work in another instance.
3. **Do not rely on scheduler catches for recovery.** A caught exception is logged, not retried automatically. Configure the appropriate retry or watchdog scheduler when the workflow supports one.
4. **Check feature gates before diagnosing missing work.** A component may be absent because a required `@ConditionalOnProperty` condition is false.
5. **Treat the unlocked schedule watchdog specially.** If the client service can run multiple replicas, validate whether its underlying operation is idempotent or provide deployment-level single-runner behavior.
6. **Monitor log messages by sweep name.** Each scheduler uses a distinct success/debug or error phrase, which allows failures to be grouped by workflow.

## Source Components

The Scheduler module is implemented in the OpenFrame OSS Library at the following verified source locations:

- [Device Online Dispatch Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/DeviceOnlineDispatchScheduler.java)
- [Fleet Host Facts Backfill Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/FleetHostFactsBackfillScheduler.java)
- [Package Adopt Engine Failure Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/PackageAdoptEngineFailureScheduler.java)
- [Package Auto Update Trigger Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/PackageAutoUpdateTriggerScheduler.java)
- [Schedule Job Execution Watchdog Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScheduleJobExecutionWatchdogScheduler.java)
- [Schedule Script Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScheduleScriptScheduler.java)
- [Script Delivery Retry Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScriptDeliveryRetryScheduler.java)
- [Script Execution Watchdog Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScriptExecutionWatchdogScheduler.java)
- [Software Bundle Online Dispatch Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/SoftwareBundleOnlineDispatchScheduler.java)
- [Software Schedule Online Dispatch Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/SoftwareScheduleOnlineDispatchScheduler.java)
- [Software Schedule Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/SoftwareScheduleScheduler.java)
- [Tool OS Support Sweep Scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ToolOsSupportSweepScheduler.java)
