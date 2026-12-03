# Device Online Arming

## Overview

The Device Online Arming module listens for device-online events and prepares active, criteria-based RMM scripts for one-time execution on matching devices. It belongs to the Java client listener layer of `openframe-client-core`, which this repository runs as the OpenFrame client service.

When a machine comes online, the module finds active schedules whose trigger is `DEVICE_ONLINE`, evaluates each schedule against the machine, and creates a durable dispatch sentinel for every match. The sentinel records that the schedule has been armed for that device. It does not execute the script itself.

The implementation is provided by the OpenFrame OSS Library dependency `com.openframe.oss:openframe-client-core` at version `7.0.11`. The source is available in [`DeviceOnlineCriteriaArmingListener.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java).

## Responsibilities

The Device Online Arming module has four focused responsibilities:

1. Receive `DeviceCameOnlineEvent` notifications through Spring's application event mechanism.
2. Reject incomplete events that do not contain a machine, tenant identifier, or machine identifier.
3. Select active schedules for the machine's tenant that use the `DEVICE_ONLINE` trigger.
4. Resolve schedule criteria and persist one `DeviceFirstOnlineDispatch` record per schedule and device.

Execution, result handling, and subsequent dispatch processing are outside this listener. The listener establishes the durable `NEW` state that downstream RMM processing can consume.

## Architecture Overview

The module is a small event-driven coordinator. It depends on repositories for schedule lookup and dispatch persistence, while the target resolver encapsulates the criteria-matching rules.

```mermaid
flowchart LR
    EventSource["Device Came Online Event"] --> Listener["Device Online Criteria Arming Listener"]
    Listener --> ScheduleRepository["Script Schedule Repository"]
    Listener --> TargetResolver["Schedule Device Target Resolver"]
    Listener --> DispatchRepository["Device Online Dispatch Repository"]
    ScheduleRepository --> Schedules["Active Device Online Schedules"]
    TargetResolver --> Match["Schedule Criteria Match"]
    DispatchRepository --> Sentinel["Device First Online Dispatch"]
```

### Component Roles

| Component | Role in Device Online Arming |
| --- | --- |
| `DeviceOnlineCriteriaArmingListener` | Receives the event, coordinates lookups, evaluates schedules, and arms matching dispatches. |
| `DeviceCameOnlineEvent` | Carries the machine that has transitioned to an online state. |
| `Machine` | Supplies the tenant and device identity used for schedule selection and dispatch creation. |
| `ScriptScheduleRepository` | Finds schedules for a tenant by trigger and script status. |
| `ScheduleDeviceTargetResolver` | Determines whether a schedule's targeting criteria match the machine. |
| `DeviceOnlineDispatchRepository` | Checks for an existing dispatch and stores a new dispatch sentinel. |
| `DeviceFirstOnlineDispatch` | Durable record representing the armed schedule-device pair. |
| `DeviceOnlineDispatchStatus` | Provides the initial `NEW` state for an armed dispatch. |

## Event Processing Flow

The listener is registered as a Spring component and uses `@EventListener` to process `DeviceCameOnlineEvent`. Processing is synchronous within the event callback: the listener obtains schedules, evaluates them, and attempts to persist each matching dispatch before returning.

```mermaid
sequenceDiagram
    participant EventBus as Spring Event Bus
    participant Listener as Arming Listener
    participant ScheduleRepo as Schedule Repository
    participant Resolver as Target Resolver
    participant DispatchRepo as Dispatch Repository
    participant Store as Dispatch Store
    EventBus->>Listener: DeviceCameOnlineEvent
    Listener->>Listener: Read machine from event
    alt Machine identity is incomplete
        Listener-->>EventBus: Ignore event
    else Machine identity is valid
        Listener->>ScheduleRepo: Find active DEVICE_ONLINE schedules for tenant
        ScheduleRepo-->>Listener: Schedule list
        loop For each schedule
            Listener->>Resolver: Match schedule criteria against machine
            Resolver-->>Listener: Match result
            alt Criteria match
                Listener->>DispatchRepo: Find tenant, machine, and schedule dispatch
                alt Dispatch already exists
                    DispatchRepo-->>Listener: Existing dispatch
                else Dispatch is absent
                    Listener->>DispatchRepo: Save NEW first-online dispatch
                    DispatchRepo->>Store: Persist sentinel
                    Store-->>DispatchRepo: Saved or duplicate key
                end
            end
        end
        Listener-->>EventBus: Processing complete
    end
```

## Processing Details

### Event Validation

The listener reads the `Machine` from the event and returns immediately when any of the following is missing:

- The event's machine object.
- `Machine.tenantId`.
- `Machine.machineId`.

This prevents incomplete events from producing tenantless or device-less dispatch records.

### Schedule Selection

For a valid machine, the listener calls the schedule repository with:

- The machine's tenant identifier.
- `ScheduleScriptTrigger.DEVICE_ONLINE`.
- `ScriptStatus.ACTIVE`.

Only active schedules belonging to the same tenant and configured for the device-online trigger enter the criteria-matching loop. Inactive schedules and schedules for other trigger types are excluded at repository lookup time.

### Criteria Matching

Each selected schedule is passed to `ScheduleDeviceTargetResolver.matchesCriteria(schedule, machine)`. A schedule is armed only when this resolver returns a match. Keeping this decision in a dedicated service prevents the listener from duplicating or owning the details of device-targeting criteria.

The listener does not modify the schedule and does not infer criteria from the event. It supplies the complete schedule and machine to the resolver and uses the result as the gate for persistence.

### Idempotent Arming

For a matching schedule, the listener checks the dispatch repository using the tuple:

```text
(tenantId, machineId, scheduleId)
```

If a dispatch already exists for that tuple, the listener returns without writing another record. The existing record may represent an armed or already-fired one-time dispatch; the listener treats either case as sufficient and does not re-arm it.

If no record exists, the listener creates a `DeviceFirstOnlineDispatch` with:

- `tenantId`: the machine's tenant identifier.
- `machineId`: the machine's identifier.
- `scheduleId`: the matching schedule identifier.
- `firstSeenAt`: the current timestamp from `Instant.now()`.
- `status`: `DeviceOnlineDispatchStatus.NEW`.

## Concurrency Behavior

The read-before-write check handles the common case efficiently, but two event handlers can still observe an absent record concurrently. The persistence layer therefore remains the final protection against duplicate arming.

If the save operation raises `DuplicateKeyException`, the listener logs a debug message and treats the race as successful duplicate suppression. This behavior assumes the dispatch repository's persistence constraints enforce uniqueness for the tenant, machine, and schedule identity.

```mermaid
flowchart TD
    Start["Matching schedule"] --> Lookup["Look up dispatch by tenant, machine, and schedule"]
    Lookup --> Exists{{"Dispatch exists?"}}
    Exists -->|"Yes"| Ignore["Do not write another sentinel"]
    Exists -->|"No"| Save["Save NEW dispatch sentinel"]
    Save --> Race{{"Duplicate key race?"}}
    Race -->|"No"| Armed["Dispatch is armed"]
    Race -->|"Yes"| Concurrent["Treat concurrent arming as already armed"]
```

## State Transition

The listener creates the dispatch in the `NEW` state. It does not transition the record to a running, completed, failed, or cancelled state. Those transitions belong to the downstream RMM dispatch and result-processing components.

```mermaid
stateDiagram-v2
    [*] --> New: Matching device-online event
    New --> Dispatched: Downstream dispatch processing
    Dispatched --> Completed: Script result accepted
    Dispatched --> Failed: Script result failed
    New --> [*]: Duplicate or already-existing sentinel
```

The `Dispatched`, `Completed`, and `Failed` states represent the broader dispatch lifecycle conceptually. The provided listener directly implements only creation of the `NEW` sentinel and duplicate suppression.

## Data and Persistence Model

The module uses three identifiers to define the one-time arming scope:

```text
Tenant + Machine + Schedule
```

This scope is important because the same schedule can apply to many devices, and a tenant can contain many schedules. A dispatch for one device must not prevent the same schedule from being armed for another device, while repeated online events for the same device must not create repeated sentinels.

`firstSeenAt` captures the time at which this listener first observed the qualifying online event for the schedule-device pair. It is set at persistence time and is independent of the schedule's configured trigger or criteria.

## Failure and Logging Behavior

| Condition | Behavior |
| --- | --- |
| Event has no machine | Return without repository calls. |
| Machine has no tenant identifier | Return without repository calls. |
| Machine has no machine identifier | Return without repository calls. |
| No active `DEVICE_ONLINE` schedules | Return after the schedule lookup. |
| Schedule criteria do not match | Skip that schedule. |
| Dispatch already exists | Skip persistence. |
| Concurrent insert creates a duplicate key | Suppress the race and log at debug level. |
| New dispatch is saved | Log an informational message containing machine, schedule, and tenant identifiers. |

The listener does not expose an HTTP endpoint, retry failed event handling, or throw a duplicate-key race back to the event publisher. Repository or criteria-resolution failures other than the explicitly handled duplicate-key condition are not caught by this class and therefore follow the surrounding Spring event and persistence error handling.

## Integration With the OpenFrame Client

The module is one listener in the Java RMM client portion of `openframe-client-core`. It complements other client responsibilities represented in the module tree, including RMM listeners, scheduling, execution, result handling, and device lifecycle services. The Device Online Arming module should remain focused on arming; execution and result processing should be documented with their respective modules rather than duplicated here.

At runtime, the surrounding OpenFrame client supplies the device-online event and the RMM data services. The listener uses the shared OpenFrame data and scheduling abstractions rather than implementing its own database access or targeting language.

## Operational Considerations

- **Tenant isolation:** Schedule lookup is tenant-scoped, and the tenant identifier is stored on every dispatch sentinel.
- **One-time semantics:** Existing dispatch records are treated as authoritative, so repeated online events do not re-arm the same schedule-device pair.
- **Database uniqueness:** Correct concurrent behavior depends on a uniqueness constraint recognized by the dispatch repository and surfaced as `DuplicateKeyException`.
- **Event completeness:** Producers must provide a machine with both tenant and machine identifiers for arming to occur.
- **Observability:** Successful arming is logged at info level; duplicate races are logged at debug level. The log fields identify the tenant, machine, and schedule but do not include script contents.
- **Time source:** The first-seen timestamp is generated on the client process using the current `Instant`.

## Source Reference

The implementation documented here is [`DeviceOnlineCriteriaArmingListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java) in the OpenFrame OSS Library's `openframe-client-core` artifact.
