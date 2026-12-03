# Scheduling

## Introduction

The Scheduling module provides device-local scheduling for remote monitoring and management (RMM) script execution. It runs as part of the OpenFrame client service and is supplied by the pinned `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library.

The module translates a schedule's wall-clock definition into a device-specific occurrence, evaluates device availability, records an idempotent per-device dispatch sentinel, and dispatches runnable scripts through the delivery system. It also provides a small recurrence utility for advancing future run times.

The implementation is intentionally conservative around time zones, offline devices, missed windows, and concurrent scheduler ticks. A schedule occurrence is advanced only after a durable status is recorded, preventing duplicate dispatch when multiple evaluations race.

## Scope And Responsibilities

Scheduling contains four closely related responsibilities:

- **Occurrence calculation:** Determine the current due occurrence for a device's reported time zone.
- **Schedule evaluation:** Find active device-local schedules, resolve their target devices, and choose online or offline handling.
- **Fire dispatch:** Resolve active scripts, persist execution records, build delivery messages, and route one message per target device.
- **Recurrence advancement:** Compute the next future instant for interval-based schedules.

The module does not own schedule authoring, target selection policy, script execution on the endpoint, or the underlying persistence implementations. Those capabilities are supplied through repositories, resolvers, delivery services, and RMM data models.

## Runtime Context

Scheduling is part of the RMM services area of `openframe-client-core`. The tenant repository consumes that library at version `7.0.11` through the `com.openframe.oss:openframe-client-core` artifact. At runtime, the OpenFrame client service assembles these classes with the client configuration, RMM repositories, device state, and NATS delivery infrastructure.

```mermaid
flowchart LR
    Scheduler["Client scheduler"] --> LocalService["DeviceLocalScheduleService"]
    LocalService --> Occurrence["DeviceLocalOccurrence"]
    LocalService --> Dispatcher["ScheduleFireDispatcher"]
    LocalService --> Repositories["Schedule and device repositories"]
    Dispatcher --> Execution["Execution records"]
    Dispatcher --> Delivery["DeliveryRouter and NATS delivery"]
    Delivery --> Device["Target device"]
```

The source implementations are in OpenFrame OSS Library:

- [DeviceLocalOccurrence.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalOccurrence.java)
- [DeviceLocalScheduleService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceLocalScheduleService.java)
- [ScheduleFireDispatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleFireDispatcher.java)
- [ScheduleRecurrence.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/ScheduleRecurrence.java)

## Component Architecture

```mermaid
flowchart TD
    Run["runDueDeviceLocalSchedules"] --> Query["Find ACTIVE DATE_TIME DEVICE_LOCAL schedules"]
    Query --> Evaluate["Evaluate each schedule"]
    Evaluate --> Targets["Resolve target machine IDs"]
    Targets --> State["Load machine state and dispatch sentinels"]
    State --> Online{"Machine online?"}
    Online -->|"Yes"| OnlinePath["Evaluate online occurrence"]
    Online -->|"No"| OfflinePath["Evaluate offline occurrence"]
    OnlinePath --> Record["Record occurrence status"]
    OfflinePath --> Record
    Record --> Fire["ScheduleFireDispatcher"]
    Fire --> Persist["Persist execution header and leaf rows"]
    Persist --> Publish["Publish delivery message per machine"]
```

### DeviceLocalOccurrence

`DeviceLocalOccurrence` is a stateless time-calculation and sentinel helper. Its key operations are:

- `currentDueOccurrence` returns the latest occurrence at or before the current time, or `null` when the schedule has not started.
- `parseZone` converts a stored time-zone identifier into a `ZoneId` and returns `null` for invalid input.
- `latestPossibleFireAt` converts a wall-clock time using the stored zone, or uses the global `UTC-12` upper bound when the zone is missing or invalid.
- `isHandled` and `isAlreadyHandled` determine whether a persisted per-device sentinel has already advanced past an occurrence.

The schedule start is represented as a wall-clock value. The service derives that value from the stored start instant using UTC, then interprets it in each machine's reported zone. This lets the same schedule execute at the corresponding local time on different devices.

### DeviceLocalScheduleService

`DeviceLocalScheduleService` is the orchestration service. Its public entry point, `runDueDeviceLocalSchedules`, queries active schedules with the date-time trigger and device-local time reference. Each schedule is then evaluated independently so an exception in one schedule does not stop processing of the others.

The service loads:

- Target machine IDs from `ScheduleDeviceTargetResolver`.
- Existing occurrence sentinels from `ScheduleDeviceLocalDispatchRepository`.
- Machine telemetry and time-zone state from `MachineRepository`.

It then chooses online or offline behavior and delegates successful fires to `ScheduleFireDispatcher`.

### ScheduleFireDispatcher

`ScheduleFireDispatcher` converts a schedule occurrence into a durable execution and delivery batch. It:

1. Resolves target machines and separates machines already held by a delivery route.
2. Determines whether non-online machines should be skipped or retried on reconnect.
3. Resolves only active scripts, preserving the schedule's stored order and removing duplicate script IDs.
4. Creates one shared execution ID for the fire.
5. Persists one schedule execution header and one queued script execution leaf per script-machine pair.
6. Builds a shared script batch and publishes one delivery message for each target machine.
7. Stores retry state before routing the delivery seed.

### ScheduleRecurrence

`ScheduleRecurrence.nextRunAfter` advances an interval schedule until its next instant is strictly after `now`. It starts from the current next-run value when present, otherwise from `now`. Null or non-positive repeat intervals produce no next run.

## Online Device Flow

For an online device, the service performs the following checks:

1. A one-shot schedule is ignored if its sentinel already contains an occurrence.
2. A reported device time zone is required. The tick is skipped until the client has reported one.
3. An invalid stored time zone causes the device to be skipped and logged.
4. The current due occurrence is calculated from the schedule start, repeat interval, device zone, and current instant.
5. An occurrence already recorded by the sentinel is ignored.
6. If the local fire time is beyond the configured fire window, the occurrence is recorded as `MISSED`.
7. Otherwise, the occurrence is recorded as `FIRED` before scripts are dispatched.

The order of steps six and seven ensures that a missed occurrence advances the sentinel without producing a delivery, while a fired occurrence cannot be dispatched twice by a later scheduler tick.

```mermaid
sequenceDiagram
    participant Tick as Scheduler tick
    participant Service as DeviceLocalScheduleService
    participant Clock as DeviceLocalOccurrence
    participant Store as Dispatch repository
    participant Fire as ScheduleFireDispatcher
    participant Route as DeliveryRouter

    Tick->>Service: Evaluate active device-local schedule
    Service->>Clock: Calculate current due occurrence
    Clock-->>Service: Occurrence or no occurrence
    Service->>Store: Save FIRED sentinel
    Store-->>Service: Save succeeds or duplicate race
    Service->>Fire: Dispatch schedule for machine
    Fire->>Route: Publish one delivery seed
    Route-->>Tick: Delivery is routed
```

## Offline Device Flow

Offline behavior depends on the schedule configuration and the information available for the device.

### Known Time Zone

When the device is offline but has a valid reported time zone, the service calculates the due occurrence normally. If the schedule uses `RETRY_ON_RECONNECT` and the reconnect deadline has not elapsed, the service either:

- Marks the occurrence as `FIRED` and asks the delivery path to hold the batch until the deadline when the route already holds the device, or
- Arms a reconnect retry sentinel through `ScheduleFireDispatcher` and records `ARMED_FOR_RECONNECT`.

If the reconnect window expires while the device remains offline, the occurrence is recorded as `MISSED`. Other offline policies also result in `MISSED` for the local occurrence rather than an immediate script delivery.

### Missing Time Zone

For a one-shot schedule with no known device time zone, the service uses the global latest possible fire bound at `UTC-12`. If that bound plus the fire window has passed, the occurrence is marked `MISSED`. Repeating schedules wait for a known time zone instead of guessing the device's local time.

```mermaid
flowchart TD
    Offline["Device offline"] --> Zone{"Known valid time zone?"}
    Zone -->|"No"| OneShot{"One-shot schedule?"}
    OneShot -->|"Yes"| Bound["Use UTC-12 latest possible bound"]
    Bound --> Expired{"Window expired?"}
    Expired -->|"Yes"| Missed["Record MISSED"]
    Expired -->|"No"| Wait["Wait for later evaluation"]
    OneShot -->|"No"| Wait
    Zone -->|"Yes"| Occurrence["Calculate due occurrence"]
    Occurrence --> Policy{"Retry on reconnect?"}
    Policy -->|"No"| Missed
    Policy -->|"Yes"| Deadline{"Reconnect deadline reached?"}
    Deadline -->|"No"| Retry["Hold route or arm reconnect retry"]
    Deadline -->|"Yes"| Missed
```

## Time And Recurrence Semantics

### Wall-Clock And Instant Values

The schedule's `startAt` is converted to a `LocalDateTime` in UTC and treated as the schedule's wall-clock definition. For each machine, that wall-clock value is interpreted using the machine's time zone. The resulting `Instant` is the actual fire time used for window checks and delivery timing.

The dispatch sentinel stores the occurrence as the UTC interpretation of the wall-clock occurrence. The service compares this value monotonically with the previously stored occurrence to prevent replay.

### Repeating Schedules

For a positive repeat interval, `currentDueOccurrence` calculates the largest elapsed interval that has begun by `now`. It then corrects backward if time-zone conversion or a boundary condition makes the candidate instant fall after `now`. This makes the method suitable for scheduler ticks that arrive late: the service evaluates the latest due occurrence rather than attempting to replay every missed interval.

`ScheduleRecurrence.nextRunAfter` has a different purpose: it advances a stored next-run instant to the first value strictly after the current time. It may advance through multiple intervals when a scheduler has been paused.

### Fire Windows

The normal fire window comes from `openframe.rmm.schedule.device-local.catchup-seconds`. For a retry-on-reconnect schedule with a positive reconnect window, the reconnect window takes precedence. A due occurrence outside that effective window is marked `MISSED`.

## Dispatch Persistence And Delivery

A successful fire creates a consistent execution model:

- One `ScheduleScriptExecution` header represents the schedule fire.
- One shared execution ID identifies the fire across all scripts and machines.
- One `ScriptExecution` leaf is created for every script-machine pair, initially with a queued status.
- One `ScriptScheduleExecutionMessage` is published per target machine.
- The message contains the schedule ID, execution ID, initiating user, and ordered script items with custom parameters.
- Retry state is stored for the execution and machine before the delivery seed is submitted to the router.

```mermaid
flowchart LR
    Schedule["ScheduleScript"] --> Resolve["Resolve active scripts"]
    Resolve --> FireId["Create shared execution ID"]
    FireId --> Header["Schedule execution header"]
    FireId --> Leaves["Script execution leaves"]
    FireId --> Message["Script schedule message"]
    Message --> Retry["Store delivery retry state"]
    Retry --> Seed["Create delivery seed with offline rule"]
    Seed --> Router["DeliveryRouter"]
    Router --> MachineA["Machine A"]
    Router --> MachineB["Machine B"]
```

Missing or inactive script IDs are dropped. If no runnable scripts remain, the dispatcher logs the condition and performs no persistence or delivery for that fire.

## Idempotency And Concurrency

Scheduling uses two levels of protection against duplicate work:

1. **Occurrence sentinel:** `ScheduleLocalMachineTimeDispatch` records the latest occurrence and status for a schedule-machine pair. A previously handled occurrence is not dispatched again.
2. **Duplicate-key handling:** The sentinel write is treated as the ownership step. If another scheduler evaluation wins the unique-key race, the losing evaluation stops without dispatching.

Reconnect retry state uses the same pattern with `DeviceFirstOnlineDispatch`. A concurrent insert is logged and does not cause a second retry registration.

This design assumes the dispatch sentinel repositories enforce the relevant uniqueness constraints. The code handles the race, but the database constraint is what makes the race deterministic.

## Status And Failure Behavior

| Condition | Result |
| --- | --- |
| No active device-local schedules | The tick exits without work. |
| Schedule has no start time | The schedule is skipped and a warning is logged. |
| No resolved target machines | The schedule is skipped for that evaluation. |
| Machine record is absent | That machine is skipped. |
| Online machine lacks a time zone | The tick is skipped for that machine. |
| Invalid machine time zone | The machine is skipped and a warning is logged. |
| Occurrence is beyond its fire window | The occurrence is recorded as `MISSED`. |
| Offline retry window is open | The delivery is held or reconnect retry is armed. |
| Offline retry window expires | The occurrence is recorded as `MISSED`. |
| No active scripts remain | No execution or delivery is created. |
| Sentinel write loses a duplicate-key race | The current evaluation stops without dispatch. |
| Evaluation throws an unexpected exception | The schedule is logged as failed; other schedules continue. |

## Configuration And Integration Points

The module reads the following scheduling configuration directly in the provided implementation:

- `openframe.rmm.schedule.device-local.catchup-seconds`: fallback fire window for device-local scheduling.

The remaining behavior is supplied by schedule data and injected collaborators:

- `ScriptScheduleRepository` supplies active schedules.
- `ScheduleDeviceTargetResolver` resolves assigned machine IDs.
- `MachineRepository` supplies telemetry status and reported time zones.
- `ScheduleDeviceLocalDispatchRepository` persists per-device occurrence state.
- `ScheduleScriptExecutionRepository` and `ScriptExecutionRepository` persist fire and leaf execution records.
- `DeliveryRouter` routes schedule delivery seeds and can hold offline-device batches.
- `ScriptDeliveryRetryStore` preserves delivery retry state.

Values such as offline behavior, reconnect window, trigger, time reference, script IDs, and custom script parameters come from the schedule model rather than from hard-coded module defaults.

## Operational Considerations

- Ensure client machines report a valid time zone before relying on device-local schedules.
- Monitor `MISSED`, `ARMED_FOR_RECONNECT`, and duplicate-key log messages to distinguish expected scheduling decisions from persistence contention.
- Keep the catch-up window large enough for normal scheduler jitter, but small enough to prevent unexpectedly late execution.
- Treat a repeating schedule as latest-occurrence processing, not as a queue of every interval that elapsed while the service was unavailable.
- Preserve the execution ID when tracing a fire across persistence, retry storage, NATS delivery, and endpoint execution.
- Validate schedule time zones at the point where schedules or machine metadata are written, even though the runtime evaluator defensively handles invalid values.

## Summary

Scheduling turns device-local RMM schedule definitions into bounded, idempotent script deliveries. `DeviceLocalOccurrence` handles time interpretation, `DeviceLocalScheduleService` evaluates machine state and offline policy, `ScheduleFireDispatcher` persists and publishes executions, and `ScheduleRecurrence` advances future interval runs. Together they provide predictable behavior across time zones, delayed scheduler ticks, offline devices, reconnect windows, and concurrent evaluations.
