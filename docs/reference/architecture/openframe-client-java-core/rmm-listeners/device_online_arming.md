# Device Online Arming

The Device Online Arming module converts a device-online event into a durable, one-time dispatch marker for active RMM schedules whose trigger is `DEVICE_ONLINE`. It is implemented by `DeviceOnlineCriteriaArmingListener` in the OpenFrame OSS Library and runs inside this repository's `openframe-client` service.

The listener does not execute scripts itself. Instead, it identifies eligible schedules, verifies each schedule's device criteria, and persists a `DeviceFirstOnlineDispatch` record in `NEW` state. A downstream scheduling or dispatch workflow can use that record to perform the scheduled action.

**Implementation source:** [DeviceOnlineCriteriaArmingListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java)

## Purpose and Scope

Device Online Arming handles the boundary between device lifecycle state and RMM schedule dispatch state:

- Receives `DeviceCameOnlineEvent` through Spring's application-event mechanism.
- Rejects events that do not contain a machine, tenant identifier, or machine identifier.
- Loads active schedules for the machine's tenant whose trigger is `DEVICE_ONLINE`.
- Uses `ScheduleDeviceTargetResolver` to evaluate schedule criteria against the machine.
- Creates at most one `DeviceFirstOnlineDispatch` marker for each tenant, machine, and schedule combination.
- Records the first qualifying online observation with an `Instant` timestamp.
- Treats concurrent duplicate inserts as an expected idempotency race rather than an application failure.

The module is intentionally limited to arming. It does not select scripts independently, run a script, publish a result, or mark the dispatch as completed.

## Position in the Runtime

The implementation belongs to the `openframe-client-core` library from the OpenFrame OSS Library, version `7.0.11` as consumed by OpenFrame OSS Tenant. The tenant repository runs that library through the `openframe-client` service.

The principal collaborators are:

| Collaborator | Role in Device Online Arming |
| --- | --- |
| `DeviceOnlineCriteriaArmingListener` | Spring component that receives the event and coordinates arming. |
| `DeviceCameOnlineEvent` | Input event carrying the machine that has come online. |
| `Machine` | Device identity and attributes used for tenant scoping and criteria matching. |
| `ScriptScheduleRepository` | Finds active `DEVICE_ONLINE` schedules for a tenant. |
| `ScheduleDeviceTargetResolver` | Determines whether a schedule targets the machine. |
| `DeviceOnlineDispatchRepository` | Reads and stores the per-device, per-schedule arming marker. |
| `DeviceFirstOnlineDispatch` | Durable dispatch-sentinel document. |
| `DeviceOnlineDispatchStatus` | Initial lifecycle state, set to `NEW`. |
| `ScheduleScript` | Schedule definition, including its identifier and trigger configuration. |
| `ScheduleScriptTrigger` | Trigger enumeration containing `DEVICE_ONLINE`. |
| `ScriptStatus` | Schedule status filter; only `ACTIVE` schedules are considered. |

## Architecture Overview

```mermaid
flowchart LR
    EventSource["Device Lifecycle Event Source"] --> OnlineEvent["DeviceCameOnlineEvent"]
    OnlineEvent --> Listener["DeviceOnlineCriteriaArmingListener"]
    Listener --> ScheduleRepo["ScriptScheduleRepository"]
    Listener --> TargetResolver["ScheduleDeviceTargetResolver"]
    Listener --> DispatchRepo["DeviceOnlineDispatchRepository"]
    ScheduleRepo --> Schedules["Active DEVICE_ONLINE Schedules"]
    TargetResolver --> Match["Schedule Criteria Match"]
    DispatchRepo --> Sentinel["DeviceFirstOnlineDispatch"]
    Sentinel --> Downstream["Dispatch Workflow"]
```

The event source and downstream dispatch workflow are outside this module's implementation boundary. The listener provides the durable hand-off between them.

## Event Processing Flow

When a device comes online, Spring invokes `onDeviceCameOnline`. The method uses the machine in the event for both tenant isolation and target matching.

```mermaid
sequenceDiagram
    participant Source as Device Lifecycle Source
    participant Listener as Device Online Arming Listener
    participant ScheduleRepo as Schedule Repository
    participant Resolver as Target Resolver
    participant DispatchRepo as Dispatch Repository
    participant Store as Dispatch Store

    Source->>Listener: DeviceCameOnlineEvent
    Listener->>Listener: Validate machine, tenant ID, and machine ID
    alt Event data is incomplete
        Listener-->>Source: Ignore event
    else Event data is valid
        Listener->>ScheduleRepo: Find active DEVICE_ONLINE schedules for tenant
        ScheduleRepo-->>Listener: Matching trigger schedules
        loop Each schedule
            Listener->>Resolver: Match schedule criteria against machine
            alt Criteria do not match
                Resolver-->>Listener: No match
            else Criteria match
                Listener->>DispatchRepo: Find tenant, machine, and schedule marker
                alt Marker already exists
                    DispatchRepo-->>Listener: Existing dispatch
                else Marker is absent
                    Listener->>Store: Save NEW DeviceFirstOnlineDispatch
                    Store-->>Listener: Persisted marker
                end
            end
        end
    end
```

## Processing Rules

### Event Validation

The listener immediately returns when any of the following is missing:

- The event's `Machine` object.
- `Machine.tenantId`.
- `Machine.machineId`.

This guard prevents repository lookups and persistence without a tenant or device identity. It also avoids creating records that cannot be associated with a tenant-scoped schedule.

### Schedule Selection

For a valid event, the listener queries schedules with all of these constraints:

```text
Tenant = machine.tenantId
Trigger = DEVICE_ONLINE
Status = ACTIVE
```

The listener does not inspect inactive schedules and does not process schedules configured for other triggers. Schedule selection is delegated to `ScriptScheduleRepository`, keeping query behavior outside the listener.

### Criteria Matching

Each selected schedule is passed to `ScheduleDeviceTargetResolver.matchesCriteria(schedule, machine)`. Only a positive match proceeds to dispatch-marker creation.

This separation is important: the listener does not duplicate the schedule targeting rules and does not assume that every `DEVICE_ONLINE` schedule applies to every device in the tenant.

### One-Time Arming

For a matching schedule, the listener checks for an existing dispatch using the compound identity:

```text
tenantId + machineId + scheduleId
```

If a record exists, the listener returns without changing it. The implementation therefore supports one-time arming for a given schedule and device, including the case where the existing marker has already progressed beyond `NEW` in a downstream workflow.

### New Dispatch Marker

When no marker exists, the listener creates a `DeviceFirstOnlineDispatch` with:

| Field | Value |
| --- | --- |
| `tenantId` | The event machine's tenant identifier. |
| `machineId` | The event machine's identifier. |
| `scheduleId` | The matching schedule's identifier. |
| `firstSeenAt` | The current timestamp from `Instant.now()`. |
| `status` | `DeviceOnlineDispatchStatus.NEW`. |

The timestamp represents when this client observed and armed the qualifying online condition. It is not taken from the event payload because the event does not expose an event-time field in this component.

## Idempotency and Concurrency

The listener uses two layers of duplicate protection:

1. **Read-before-write check:** An existing record for the tenant, machine, and schedule causes the method to return.
2. **Database uniqueness protection:** If two event deliveries race after both read no record, the repository save may raise `DuplicateKeyException`. The listener catches that exception and logs that another invocation armed the sentinel first.

```mermaid
flowchart TD
    Start["Matching schedule"] --> Lookup["Look up dispatch marker"]
    Lookup --> Exists{"Marker exists?"}
    Exists -->|"Yes"| Ignore["Leave existing marker unchanged"]
    Exists -->|"No"| Save["Save NEW marker"]
    Save --> Saved["Marker persisted"]
    Save --> Duplicate{"Duplicate key race?"}
    Duplicate -->|"Yes"| Concurrent["Treat as already armed"]
    Duplicate -->|"No"| Failure["Propagate unexpected persistence failure"]
```

The duplicate-key branch is intentionally non-fatal. It makes repeated or concurrent online events safe as long as the persistence layer enforces the same logical uniqueness constraint used by the repository lookup.

## State and Handoff

The listener creates a `DeviceFirstOnlineDispatch` in `NEW` state. The component does not transition the record to a terminal state and does not claim ownership of execution.

```mermaid
stateDiagram-v2
    [*] --> NEW: Matching device comes online
    NEW --> Processing: Downstream dispatcher claims marker
    Processing --> Completed: Scheduled action succeeds
    Processing --> Failed: Scheduled action fails
    NEW --> [*]: Marker remains available for dispatch workflow
```

The `Processing`, `Completed`, and `Failed` transitions illustrate the expected downstream lifecycle conceptually; the provided listener only creates the `NEW` record and does not implement those transitions.

## Failure and Observability Behavior

| Condition | Behavior | Logging |
| --- | --- | --- |
| Missing machine or identity fields | Return without querying or persisting. | No log emitted by this component. |
| No active online schedules | Return after an empty repository result. | No log emitted by this component. |
| Schedule criteria do not match | Skip that schedule. | No log emitted by this component. |
| Existing dispatch marker | Skip persistence. | No log emitted by this component. |
| Successful arming | Persist a `NEW` marker. | `INFO` log with machine, schedule, and tenant identifiers. |
| Concurrent duplicate insert | Treat as already armed. | `DEBUG` log with machine, schedule, and tenant identifiers. |
| Other persistence failure | Not caught by this component. | The exception is allowed to propagate to the caller's event-processing context. |

The success and duplicate logs include identifiers needed to correlate an arming decision without logging the complete machine or schedule object.

## Data and Isolation Considerations

Tenant isolation is established before schedule lookup and is carried into every dispatch-marker key. A schedule is queried only within the tenant extracted from the event machine, and the persisted marker retains that tenant identifier.

The logical uniqueness boundary should remain aligned across these operations:

- `findByTenantIdAndMachineIdAndScheduleId(...)` lookup.
- `DeviceFirstOnlineDispatch` persistence constraints.
- Any downstream query that claims or processes the marker.

If those boundaries diverge, repeated online events could create duplicate work or cause a downstream workflow to process a marker outside its intended tenant or device scope.

## Operational Characteristics

- **Trigger:** Spring application event `DeviceCameOnlineEvent`.
- **Execution model:** Synchronous listener method as invoked by the Spring event infrastructure; no scheduling loop is defined in this component.
- **Read pattern:** One tenant-scoped schedule query, followed by one criteria evaluation per schedule and one dispatch lookup per matching schedule.
- **Write pattern:** At most one insert attempt per matching schedule and device event, with duplicate-key races absorbed.
- **External interfaces:** No HTTP endpoint, CLI command, or direct message subscription is declared in the component.
- **Persistence result:** A durable `DeviceFirstOnlineDispatch` sentinel in `NEW` state.

## Extension and Maintenance Guidance

Changes to this module should preserve the following invariants:

1. Do not arm a dispatch without a non-null tenant and machine identifier.
2. Keep schedule selection restricted to active `DEVICE_ONLINE` schedules.
3. Keep target matching delegated to `ScheduleDeviceTargetResolver`.
4. Preserve tenant, machine, and schedule identity in the dispatch marker.
5. Retain both the existing-marker check and database-level duplicate protection.
6. Do not execute the scheduled script from the event listener unless ownership of dispatch execution is explicitly moved into this component.
7. Keep duplicate-key races non-fatal so duplicate event delivery remains safe.

The implementation source is maintained in the OpenFrame OSS Library rather than this repository. When changing the listener, update the library artifact consumed by OpenFrame OSS Tenant and verify the corresponding client-service integration.

## Summary

Device Online Arming is a small coordination component with a critical reliability role. It translates a qualifying online observation into a tenant-scoped, device-scoped, schedule-scoped dispatch sentinel. Active schedules are filtered by trigger and status, device criteria are evaluated centrally, and persistence-level duplicate protection makes the operation safe under repeated or concurrent events. Execution and result processing remain responsibilities of downstream RMM workflows.
