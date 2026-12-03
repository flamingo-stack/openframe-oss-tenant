# Scheduler

The Scheduler module coordinates recurring background work in the OpenFrame client. It is implemented in the `com.openframe.client.scheduler` package of the OpenFrame OSS Library and runs inside this repository's `openframe-client` service. The module does not contain the business workflows themselves. Instead, each scheduler adapts Spring scheduling and ShedLock to a focused service that performs dispatch, reconciliation, execution, retry, or maintenance work.

The source components are supplied by the `com.openframe.oss:openframe-client-core` artifact from the OpenFrame OSS Library. The tenant service consumes that library at version `7.0.11` and assembles the schedulers into the client runtime.

## Purpose and Scope

The Scheduler module provides:

- Periodic dispatch when devices become online or reconnect.
- Periodic execution of due script and software schedules.
- Recovery of stuck deliveries, executions, and schedule jobs.
- Package adoption failure handling and automatic update triggering.
- Fleet host-facts backfill for machines with incomplete inventory data.
- Periodic validation of tool operating-system support.

Each scheduler is a Spring `@Component` with constructor-injected dependencies. Most jobs use `@Scheduled` and `@SchedulerLock`, allowing multiple client instances to be deployed without processing the same sweep concurrently. Exceptions are caught at the scheduler boundary and logged so that one failed sweep does not terminate the scheduling thread.

## Runtime Context

OpenFrame OSS Tenant publishes and runs the `openframe-client` service. The scheduler implementations come from the upstream library source listed in each component section below. Their collaborators live in the client service layer, while persistence, messaging, and domain contracts are supplied by the broader OpenFrame runtime.

```mermaid
flowchart LR
    Spring["Spring scheduling"] --> Scheduler["Scheduler components"]
    ShedLock["ShedLock coordination"] --> Scheduler
    Scheduler --> Services["RMM and maintenance services"]
    Services --> Persistence["State and result persistence"]
    Services --> Messaging["Device and delivery messaging"]
    Services --> Fleet["Fleet and tool integrations"]
```

## Scheduling and Coordination Model

A scheduler follows this lifecycle:

1. Spring creates the component when its conditional properties allow it.
2. Spring invokes the method according to a fixed delay or UTC cron expression.
3. ShedLock acquires a named distributed lock where configured.
4. The scheduler delegates to one application service or sweep object.
5. The scheduler logs failures and returns, allowing later invocations to retry the work.

`fixedDelay` schedules the next invocation after the previous invocation completes. Cron-based jobs run at specific UTC times. `lockAtMostFor` prevents an abandoned lock from blocking the job forever, while `lockAtLeastFor` prevents rapid repeat execution and provides a minimum lock window.

```mermaid
flowchart TD
    Trigger["Timer fires"] --> Enabled{"Component enabled?"}
    Enabled -->|"No"| Skip["No invocation"]
    Enabled -->|"Yes"| Lock["Acquire distributed lock"]
    Lock --> Acquired{"Lock acquired?"}
    Acquired -->|"No"| Wait["Another instance owns sweep"]
    Acquired -->|"Yes"| Delegate["Call delegated service"]
    Delegate --> Success["Complete and release lock"]
    Delegate --> Failure["Log exception and release lock"]
```

## Scheduler Inventory

| Scheduler | Trigger | Feature gate | Delegated operation |
| --- | --- | --- | --- |
| `DeviceOnlineDispatchScheduler` | Fixed delay, 60 seconds by default | None | Processes devices that became online |
| `FleetHostFactsBackfillScheduler` | Hourly at minute 15 UTC by default | Enabled by default, configurable | Backfills Fleet host facts |
| `PackageAdoptEngineFailureScheduler` | Fixed delay, 60 seconds by default | `openframe.rmm.software.enabled=true` | Sweeps package-adoption engine failures |
| `PackageAutoUpdateTriggerScheduler` | Configured fixed delay | Spring Cloud Stream, software, and auto-update trigger enabled | Starts package auto-update processing |
| `ScheduleJobExecutionWatchdogScheduler` | Fixed delay, 60 seconds by default | `openframe.rmm.schedule.watchdog.enabled=true` | Marks stuck schedule jobs as failed |
| `ScheduleScriptScheduler` | At minute 0 and 30 of every hour UTC by default | `openframe.rmm.schedule.runner.enabled=true` | Runs due script schedules |
| `ScriptDeliveryRetryScheduler` | Configured fixed delay | `openframe.rmm.execution.retry.enabled=true` | Retries stuck queued deliveries |
| `ScriptExecutionWatchdogScheduler` | Configured fixed delay | `openframe.rmm.execution.watchdog.enabled=true` | Marks stuck executions as failed |
| `SoftwareBundleOnlineDispatchScheduler` | Fixed delay, 60 seconds by default | `openframe.rmm.software.enabled=true` | Dispatches software bundles to newly online devices |
| `SoftwareScheduleOnlineDispatchScheduler` | Fixed delay, 60 seconds by default | `openframe.rmm.software.enabled=true` | Dispatches software schedules to reconnected devices |
| `SoftwareScheduleScheduler` | At minute 0 and 30 of every hour UTC by default | Schedule runner and software enabled | Runs due software schedules |
| `ToolOsSupportSweepScheduler` | Every hour after a five-minute initial delay by default | None | Sweeps minimum tool OS-version support |

## Device and Fleet Dispatch

### Device Online Dispatch

`DeviceOnlineDispatchScheduler` invokes `DeviceOnlineDispatchService.processDevicesBecameOnline()`. It runs every 60 seconds by default and uses the `deviceOnlineDispatch` ShedLock. The operation is intended to identify devices that transitioned online and dispatch work that became eligible because of that transition.

Configuration keys:

- `openframe.rmm.device-online.dispatch.interval`, default `60000`.
- `openframe.rmm.device-online.dispatch.lock-at-most-for`, default `2m`.
- `openframe.rmm.device-online.dispatch.lock-at-least-for`, default `10s`.

Source: [DeviceOnlineDispatchScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/DeviceOnlineDispatchScheduler.java)

### Fleet Host Facts Backfill

`FleetHostFactsBackfillScheduler` invokes `FleetHostFactsBackfillService.backfill()` once per hour at minute 15 UTC by default. It repairs missing Fleet facts such as serial number, computer name, model, manufacturer, operating-system UUID, and related host metadata. The service retries machines that could not be filled, with the retry interval controlled outside the scheduler by `openframe.fleet.host-facts.backfill.recheck-after`.

The component is enabled by default and can be disabled with `openframe.fleet.host-facts.backfill.enabled=false`. Its lock is named `fleetHostFactsBackfill`.

Configuration keys:

- `openframe.fleet.host-facts.backfill.enabled`, default enabled.
- `openframe.fleet.host-facts.backfill.cron`, default `0 15 * * * *` in UTC.
- `openframe.fleet.host-facts.backfill.lock-at-most-for`, default `1h`.
- `openframe.fleet.host-facts.backfill.lock-at-least-for`, default `5m`.

Source: [FleetHostFactsBackfillScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/FleetHostFactsBackfillScheduler.java)

### Software Online Dispatch

`SoftwareBundleOnlineDispatchScheduler` invokes `SoftwareBundleOnlineDispatchService.processDevicesBecameOnline()` for devices that became online. `SoftwareScheduleOnlineDispatchScheduler` invokes `SoftwareScheduleOnlineDispatchService.processReconnectedDevices()` for devices that reconnected. Both are enabled only when `openframe.rmm.software.enabled=true`, run every 60 seconds by default, and use independent ShedLock names.

The separate jobs allow bundle dispatch and schedule dispatch to evolve independently while sharing the software feature gate. Their lock and interval properties are:

- `openframe.rmm.software.bundle.online-dispatch.interval`, with a 60-second default.
- `openframe.rmm.software.bundle.online-dispatch.lock-at-most-for`, with a two-minute default.
- `openframe.rmm.software.bundle.online-dispatch.lock-at-least-for`, with a ten-second default.
- `openframe.rmm.software.schedule.online-dispatch.interval`, with a 60-second default.
- `openframe.rmm.software.schedule.online-dispatch.lock-at-most-for`, with a two-minute default.
- `openframe.rmm.software.schedule.online-dispatch.lock-at-least-for`, with a ten-second default.

Sources: [SoftwareBundleOnlineDispatchScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/SoftwareBundleOnlineDispatchScheduler.java) and [SoftwareScheduleOnlineDispatchScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/SoftwareScheduleOnlineDispatchScheduler.java)

## Script and Software Scheduling

### Script Schedule Runner

`ScheduleScriptScheduler` invokes `ScheduleScriptExecutionService.runDueSchedules()` at minute 0 and minute 30 of every hour in UTC by default. It is gated by `openframe.rmm.schedule.runner.enabled` and uses the `scriptScheduleRunner` lock. The runner is responsible for handing due script schedules to the execution service; it does not itself execute scripts or manage delivery state.

The schedule is configured through:

- `openframe.rmm.schedule.runner.enabled`.
- `openframe.rmm.schedule.runner.cron`, default `0 0,30 * * * *` in UTC.
- `openframe.rmm.schedule.runner.lock-at-most-for`, default `5m`.
- `openframe.rmm.schedule.runner.lock-at-least-for`, default `10s`.

Source: [ScheduleScriptScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScheduleScriptScheduler.java)

### Software Schedule Runner

`SoftwareScheduleScheduler` invokes `SoftwareScheduleExecutionService.runDueSchedules()` on the same default half-hour cadence as script schedules. It requires both `openframe.rmm.schedule.runner.enabled=true` and `openframe.rmm.software.enabled=true`, and uses the separate `softwareScheduleRunner` lock.

Configuration keys:

- `openframe.rmm.software-schedule.runner.cron`, default `0 0,30 * * * *` in UTC.
- `openframe.rmm.software-schedule.runner.lock-at-most-for`, default `5m`.
- `openframe.rmm.software-schedule.runner.lock-at-least-for`, default `10s`.

Source: [SoftwareScheduleScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/SoftwareScheduleScheduler.java)

### Package Auto-Update Trigger

`PackageAutoUpdateTriggerScheduler` invokes `PackageAutoUpdateTrigger.run()`. It is active only when all three of the following are true:

- `spring.cloud.stream.enabled=true`.
- `openframe.rmm.software.enabled=true`.
- `openframe.rmm.software.auto-update.trigger.enabled=true`.

Unlike the schedulers with documented defaults, its interval and lock values are required configuration properties:

- `openframe.rmm.software.auto-update.trigger.interval`.
- `openframe.rmm.software.auto-update.trigger.lock-at-most-for`.
- `openframe.rmm.software.auto-update.trigger.lock-at-least-for`.

Source: [PackageAutoUpdateTriggerScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/PackageAutoUpdateTriggerScheduler.java)

### Package Adoption Failure Sweep

`PackageAdoptEngineFailureScheduler` invokes `PackageAdoptEngineFailureSweep.sweep()` every 60 seconds by default. It requires the software feature to be enabled and uses the `packageAdoptEngineFailureSweep` lock.

Configuration keys:

- `openframe.rmm.software.adopt.failure-sweep.interval`, default `60000`.
- `openframe.rmm.software.adopt.failure-sweep.lock-at-most-for`, default `2m`.
- `openframe.rmm.software.adopt.failure-sweep.lock-at-least-for`, default `10s`.

Source: [PackageAdoptEngineFailureScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/PackageAdoptEngineFailureScheduler.java)

## Watchdogs and Retry Recovery

The recovery schedulers turn incomplete work into explicit terminal or retryable outcomes. They are intentionally separate from the normal runners so that a slow or unavailable downstream system does not leave records indefinitely in an active state.

### Schedule Job Watchdog

`ScheduleJobExecutionWatchdogScheduler` calls `ScheduleJobExecutionWatchdogService.markStuckScheduleJobsAsFailed()`. It runs at a 60-second fixed delay by default and is enabled with `openframe.rmm.schedule.watchdog.enabled=true`. This scheduler does not use ShedLock in the supplied implementation, so deployment-level scheduling configuration must account for that if multiple client instances run the component.

Source: [ScheduleJobExecutionWatchdogScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScheduleJobExecutionWatchdogScheduler.java)

### Script Delivery Retry

`ScriptDeliveryRetryScheduler` calls `ScriptDeliveryRetryService.retryStuckQueuedDeliveries()`. It is enabled with `openframe.rmm.execution.retry.enabled=true`, uses the `scriptDeliveryRetry` lock, and requires explicit interval and lock properties:

- `openframe.rmm.execution.retry.interval`.
- `openframe.rmm.execution.retry.lock-at-most-for`.
- `openframe.rmm.execution.retry.lock-at-least-for`.

Source: [ScriptDeliveryRetryScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScriptDeliveryRetryScheduler.java)

### Script Execution Watchdog

`ScriptExecutionWatchdogScheduler` calls `ScriptExecutionWatchdogService.markStuckExecutionsAsFailed()`. It is enabled with `openframe.rmm.execution.watchdog.enabled=true`, uses the `scriptExecutionWatchdog` lock, and requires explicit interval and lock properties:

- `openframe.rmm.execution.watchdog.interval`.
- `openframe.rmm.execution.watchdog.lock-at-most-for`.
- `openframe.rmm.execution.watchdog.lock-at-least-for`.

Source: [ScriptExecutionWatchdogScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ScriptExecutionWatchdogScheduler.java)

```mermaid
flowchart LR
    Due["Due schedule"] --> Runner["Schedule runner"]
    Runner --> Delivery["Queued delivery"]
    Delivery --> Retry["Delivery retry sweep"]
    Delivery --> Execute["Script execution"]
    Execute --> Watchdog["Execution watchdog"]
    Runner --> JobWatchdog["Schedule job watchdog"]
    Retry --> Result["Recovered or terminal result"]
    Watchdog --> Result
    JobWatchdog --> Result
```

## Tool OS Support Sweep

`ToolOsSupportSweepScheduler` invokes `ToolOsSupportSweepService.sweep()`. It runs every hour by default, beginning five minutes after application startup. It uses the `toolOsSupportSweep` ShedLock and has a two-hour maximum lock and five-minute minimum lock by default.

Configuration keys:

- `openframe.tool-os-support.sweep.interval`, default `PT1H`.
- `openframe.tool-os-support.sweep.initial-delay`, default `PT5M`.
- `openframe.tool-os-support.sweep.lock-at-most-for`, default `2h`.
- `openframe.tool-os-support.sweep.lock-at-least-for`, default `5m`.

Despite the implementation's error message referring to a minimum OS version sweep, the scheduler's public role is the broader tool OS support sweep. The delegated service owns the support decision and any resulting state changes.

Source: [ToolOsSupportSweepScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/scheduler/ToolOsSupportSweepScheduler.java)

## Failure Handling and Observability

Every scheduler catches `Exception` around its delegated operation and writes a component-specific error message. This design provides isolation between scheduled tasks, but it also means that successful method return indicates only that the scheduler handed control to the service without an uncaught exception. Detailed outcomes, retry decisions, and domain metrics belong to the delegated services and their collaborators.

Several jobs emit debug messages immediately before a sweep, including the Fleet backfill, schedule runners, schedule watchdog, delivery retry, and execution watchdog. Operational monitoring should therefore combine scheduler logs with the service-level state of deliveries, executions, schedules, and device dispatch records.

## Configuration Guidance

When enabling a scheduler in a multi-instance deployment:

1. Set the feature gate explicitly rather than relying on defaults.
2. Set the interval or cron expression appropriate for workload volume.
3. Set `lockAtMostFor` longer than the normal worst-case sweep duration.
4. Set `lockAtLeastFor` only as high as needed to prevent duplicate work.
5. Verify that the ShedLock provider is configured for the tenant deployment.
6. For `ScheduleJobExecutionWatchdogScheduler`, account for the absence of a scheduler lock in the supplied implementation.
7. Ensure required properties are present for the package auto-update, delivery retry, and execution watchdog schedulers, because those properties have no defaults in the source shown here.

## Dependency Boundaries

The Scheduler module depends on services rather than implementing domain operations directly. The important boundaries are:

- Device online dispatch delegates to device RMM dispatch services.
- Fleet backfill delegates to the Fleet registration integration.
- Script and software runners delegate to schedule execution services.
- Retry and watchdog jobs delegate to RMM recovery services.
- Package jobs delegate to software and package-management services.
- Tool support validation delegates to the tool OS support service.

This separation keeps scheduling policy, feature activation, and distributed coordination in the scheduler package while keeping persistence and business rules in the service layer.

## Source and Ownership

All twelve scheduler components documented here are from the OpenFrame OSS Library, not from local tenant source files. The tenant runtime uses them through the `openframe-client` service and the pinned `com.openframe.oss:openframe-client-core:7.0.11` dependency. Consult the linked upstream source files for exact annotations and property expressions when changing deployment configuration or reviewing behavior.
