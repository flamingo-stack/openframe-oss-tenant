# Rmm Service

## Purpose

The Rmm Service module provides shared persistence-facing services for remote monitoring and management (RMM) workflows. In the OpenFrame OSS Tenant, it is supplied by the `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11` and runs as part of the tenant's Spring-based service stack.

The module currently contains two focused components:

- `DeviceWipeRecorder` records successful or failed device-wipe operations and triggers cleanup after a successful wipe.
- `ScheduleCriteriaDeviceResolver` turns schedule targeting criteria into managed-device queries and performs the equivalent in-memory matching operation.

The implementation is deliberately narrow. It delegates persistence and cleanup to collaborators rather than owning MongoDB access, device lifecycle policy, or scheduling orchestration.

## Architectural Role

Rmm Service sits between higher-level RMM workflows and the device persistence layer. Callers provide tenant-scoped commands or scheduling criteria; the module applies RMM-specific rules and delegates durable operations to repositories and cleanup services.

```mermaid
flowchart LR
    Caller["RMM Workflow"] --> Wipe["Device Wipe Recorder"]
    Caller --> Resolver["Schedule Criteria Device Resolver"]
    Wipe --> MachineRepo["Machine Repository"]
    Wipe --> Cleanup["Deleted Machine Cleanup"]
    Resolver --> MachineRepo
    MachineRepo --> Mongo["MongoDB Device Data"]
```

### Runtime Boundaries

| Boundary | Responsibility |
| --- | --- |
| RMM workflow caller | Initiates wipe recording or resolves schedule targets. |
| Rmm Service | Applies clock-drift tolerance, managed-device filtering, platform intersection, and criteria matching. |
| `MachineRepository` | Persists wipe state and queries or counts machines. |
| `DeletedMachineCleanup` | Removes or finalizes data associated with a successfully wiped machine. |
| MongoDB device data | Stores machine state consumed by repository operations. |

Both components are Spring-managed beans. `DeviceWipeRecorder` is a service, while `ScheduleCriteriaDeviceResolver` is a component. Constructor injection is generated through Lombok's `@RequiredArgsConstructor`.

## Components

### Device Wipe Recorder

Source: [DeviceWipeRecorder.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/DeviceWipeRecorder.java)

`DeviceWipeRecorder` translates device-agent wipe outcomes into repository updates.

#### Successful Wipes

`recordWiped(tenantId, machineId, wipedAt)` adds a five-second clock-drift allowance to the supplied timestamp and calls `MachineRepository.completeWipe`. The repository result determines whether a machine was actually transitioned:

1. Calculate `requestedUntil` as `wipedAt` plus five seconds.
2. Attempt the tenant-scoped completion through `completeWipe`.
3. If a machine was updated, invoke `DeletedMachineCleanup.cleanUpWipedMachine`.
4. Log the successful wipe and return `true`.
5. Return `false` when the repository reports that no matching wipe was completed.

The cleanup step is conditional on a successful repository transition, preventing cleanup from running for stale, duplicate, or otherwise unmatched callbacks.

#### Failed Wipes

`recordFailed(tenantId, machineId, error, failedAt)` follows the same timestamp tolerance pattern:

1. Calculate `requestedUntil` as `failedAt` plus five seconds.
2. Call `MachineRepository.failWipe` with the tenant, device, error, and deadline.
3. Log the failure only when the repository reports a state transition.
4. Return whether the failure was recorded.

The `error` value is retained as part of the repository operation so downstream RMM views can explain why the wipe failed.

```mermaid
sequenceDiagram
    participant Workflow as "RMM Workflow"
    participant Recorder as "Device Wipe Recorder"
    participant Repository as "Machine Repository"
    participant Cleanup as "Deleted Machine Cleanup"

    Workflow->>Recorder: Record wipe outcome
    Recorder->>Recorder: Add five second clock drift
    alt Wipe succeeded
        Recorder->>Repository: Complete wipe with deadline
        Repository-->>Recorder: Machine updated
        Recorder->>Cleanup: Clean up wiped machine
        Recorder-->>Workflow: Return true
    else Wipe failed
        Recorder->>Repository: Fail wipe with error and deadline
        Repository-->>Recorder: Machine updated or no match
        Recorder-->>Workflow: Return transition status
    end
```

### Schedule Criteria Device Resolver

Source: [ScheduleCriteriaDeviceResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/ScheduleCriteriaDeviceResolver.java)

`ScheduleCriteriaDeviceResolver` centralizes the rules used to identify devices targeted by scheduled scripts or other RMM actions.

It exposes three operations:

| Operation | Behavior |
| --- | --- |
| `resolveMachineIds` | Returns tenant-scoped machine IDs matching criteria, supported platforms, and optionally manageable package managers. |
| `count` | Counts tenant-scoped machines matching criteria and supported platforms. |
| `matches` | Evaluates one `Machine` object against the same managed-device and criteria rules in memory. |

#### Managed-Device Eligibility

Criteria schedules target only connected devices. The resolver builds repository filters with the names of statuses in `DeviceStatus.CONNECTED`. Pending, deleting, archived, and other non-connected devices are excluded.

The in-memory `matches` method applies the same primary guard by returning `false` when the machine is null or does not have a connected status.

#### Organization and Device-Type Filters

When present, organization IDs and device types are copied into the repository filter. Empty lists are normalized to `null`, which allows the repository layer to treat an omitted criterion as unrestricted.

For in-memory matching:

- An organization criterion rejects machines whose organization ID is not listed.
- A device-type criterion rejects machines with a missing or unlisted type.

#### Platform Scope

Platform scope is the intersection of schedule criteria and platforms supported by the caller:

- With neither criteria platforms nor supported platforms, no platform restriction is applied.
- With only supported platforms, supported platforms define the scope.
- With only criteria platforms, the criteria define the scope.
- With both, only platforms present in both collections are retained.
- An explicitly incompatible intersection produces an empty scope and therefore no matches.

Null platform values are discarded, and duplicate criteria platforms are removed. The same scope is used by repository queries and by the in-memory matcher.

#### Package-Manager Capability

The overload of `resolveMachineIds` that accepts `manageableByPackageManagers` passes those capabilities into `MachineQueryFilter`. This allows callers to restrict scheduled targets to devices manageable by selected package managers without changing the general organization, device-type, or platform rules.

```mermaid
flowchart TD
    Start["Schedule criteria"] --> Scope["Calculate platform scope"]
    Scope --> Empty{{"Scope empty?"}}
    Empty -->|"yes"| None["Return no devices"]
    Empty -->|"no"| Filter["Build managed-device filter"]
    Filter --> Optional["Apply organizations, device types, and package managers"]
    Optional --> Query["Query machine repository"]
    Query --> Result["Return IDs or count"]
```

## Data and Control Flows

### Repository-Based Resolution

The normal scheduling path is query-based. A caller supplies a tenant ID and `ScheduleDeviceCriteria`; the resolver derives a platform scope, constructs a `MachineQueryFilter`, adds connected-device status restrictions, and delegates to `MachineRepository`.

```mermaid
sequenceDiagram
    participant Scheduler as "RMM Scheduler"
    participant Resolver as "Schedule Criteria Device Resolver"
    participant Repository as "Machine Repository"
    participant Store as "MongoDB Device Data"

    Scheduler->>Resolver: Resolve machine IDs for tenant
    Resolver->>Resolver: Intersect criteria and supported platforms
    Resolver->>Resolver: Build connected-device filter
    Resolver->>Repository: Find machine IDs by criteria
    Repository->>Store: Query tenant device records
    Store-->>Repository: Matching records
    Repository-->>Resolver: Machine IDs
    Resolver-->>Scheduler: Target IDs
```

### In-Memory Validation

The `matches` operation is useful when a caller already has a `Machine` object and needs to validate it without issuing another repository query. It applies connected status, organization, device type, and platform checks in that order. It does not apply package-manager capability filtering because that capability is part of the repository-query overload rather than a property evaluated from the method's arguments.

## Multi-Tenant and Consistency Considerations

- Every repository operation receives a `tenantId`, keeping wipe transitions and schedule queries tenant-scoped.
- Wipe recording relies on repository transition results, so repeated or stale callbacks do not trigger cleanup a second time.
- The five-second clock-drift allowance helps reconcile timestamps produced by a device and timestamps maintained by the server or persistence layer.
- Query and in-memory matching paths share the connected-device and platform-scope rules, reducing discrepancies between previewed targets and scheduled targets.
- Cleanup is performed only after a successful wipe transition, preserving the distinction between an acknowledged callback and a completed state change.

## Error and Edge-Case Behavior

| Condition | Result |
| --- | --- |
| Wipe callback does not match an updateable machine | Return `false`; do not clean up. |
| Successful wipe transition | Clean up the wiped machine and return `true`. |
| Failed wipe callback does not match | Return `false`; only log when a transition occurred. |
| Null machine passed to `matches` | Return `false`. |
| Non-connected machine passed to `matches` | Return `false`. |
| Empty effective platform scope | Return no IDs or a count of zero. |
| Null or empty organization or device-type criteria | Leave that dimension unrestricted. |
| Null supported-platform collection | Treat supported platforms as empty. |
| Null platform entries | Ignore them when calculating scope. |

## Integration with OpenFrame OSS Tenant

The tenant consumes Rmm Service transitively through the pinned OpenFrame OSS Library dependency `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. The service is part of the runtime data layer used by the tenant's RMM-related API, client, management, and stream workflows; those higher-level services provide orchestration while this module supplies device persistence operations and targeting logic.

The source implementation is maintained in the OpenFrame OSS Library rather than in this tenant repository. The source links above point to the exact upstream revision represented by the provided components.

## Maintenance Guidance

When changing this module, preserve these invariants:

1. Keep all repository operations tenant-scoped.
2. Do not invoke wipe cleanup unless the repository confirms a successful transition.
3. Keep platform intersection behavior consistent between `resolveMachineIds`, `count`, and `matches`.
4. Preserve connected-device filtering for schedule criteria.
5. Treat clock drift as part of wipe transition matching, not as a reason to alter the recorded event timestamp.
6. Update callers and tests when adding a new schedule criterion so query and in-memory paths remain behaviorally aligned.

## Summary

Rmm Service is a compact RMM data-service boundary with two responsibilities: reliably recording device-wipe outcomes and resolving eligible devices for scheduled operations. It combines tenant-aware repository delegation with explicit eligibility rules, platform intersection, package-manager capability filtering, and guarded cleanup behavior. Its implementation comes from the OpenFrame OSS Library and is assembled into the OpenFrame OSS Tenant through the pinned `7.0.11` library artifact.
