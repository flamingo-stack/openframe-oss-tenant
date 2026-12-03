# Rmm Service

## Overview

The Rmm Service module contains shared persistence-layer services for remote monitoring and management workflows. In this repository, the module is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact. The tenant consumes that library at version `7.0.11` and assembles it with the OpenFrame services that run the tenant platform.

The module currently exposes two focused responsibilities:

- **Device Wipe Recording**: records successful or failed device-wipe operations and removes successfully wiped machines from active machine data.
- **Schedule Criteria Device Resolution**: translates schedule targeting criteria into machine queries and performs the same targeting checks against an individual machine.

The implementation is deliberately small. Repository interfaces and machine documents provide the persistence and domain model, while this module coordinates tenant scoping, status filtering, platform compatibility, and post-wipe cleanup.

## Module Location and Source

The implementation is defined in the OpenFrame OSS Library rather than in this tenant repository:

- [DeviceWipeRecorder source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/DeviceWipeRecorder.java)
- [ScheduleCriteriaDeviceResolver source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/ScheduleCriteriaDeviceResolver.java)

The tenant's dependency graph identifies the library artifact as `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. The source links above identify the implementation revision represented by the supplied component snapshot.

## Architecture Overview

Rmm Service sits between higher-level RMM workflows and the machine repository. It does not own HTTP endpoints, message consumers, or scheduling itself. Instead, callers use it to apply consistent device-selection rules or to finalize the persistence state of a wipe operation.

```mermaid
flowchart LR
    Caller["RMM workflow caller"] --> Resolver["Schedule Criteria Device Resolver"]
    Caller --> Wipe["Device Wipe Recorder"]
    Resolver --> Criteria["Schedule device criteria"]
    Resolver --> Repository["Machine repository"]
    Wipe --> Repository
    Wipe --> Cleanup["Deleted machine cleanup"]
    Repository --> Mongo["MongoDB machine data"]
```

### Component Responsibilities

| Component | Role | Main collaborators |
| --- | --- | --- |
| `DeviceWipeRecorder` | Converts wipe outcomes into repository state transitions and triggers cleanup after success. | `MachineRepository`, `DeletedMachineCleanup` |
| `ScheduleCriteriaDeviceResolver` | Resolves or counts eligible machines and evaluates whether one machine matches schedule criteria. | `MachineRepository`, `Machine`, `MachineQueryFilter` |
| `MachineRepository` | Persistence boundary used to complete or fail wipes and query machines. | MongoDB-backed machine data supplied by the data layer |
| `DeletedMachineCleanup` | Cleanup boundary invoked after a wipe is recorded successfully. | Device-related persistence and cleanup services |

Both components are Spring-managed beans. `DeviceWipeRecorder` is a service, and `ScheduleCriteriaDeviceResolver` is a component. Constructor injection is generated through Lombok's `@RequiredArgsConstructor`.

## Device Wipe Recording

`DeviceWipeRecorder` provides two operations for updating a wipe lifecycle.

### Successful Wipes

`recordWiped(tenantId, machineId, wipedAt)` performs the following steps:

1. Adds a five-second clock-drift tolerance to the supplied wipe timestamp.
2. Calls `MachineRepository.completeWipe` with the tenant, machine, original wipe time, and tolerated upper bound.
3. Treats a present repository result as a successful state transition.
4. Calls `DeletedMachineCleanup.cleanUpWipedMachine` only after the transition succeeds.
5. Logs the tenant and machine identifiers and returns `true` when the wipe was recorded.

If the repository returns no result, cleanup is not called and the method returns `false`. This makes the operation safe when the requested machine state no longer matches the repository's expected wipe state.

### Failed Wipes

`recordFailed(tenantId, machineId, error, failedAt)` follows a similar transition pattern:

1. Adds the same five-second clock-drift tolerance to the failure timestamp.
2. Calls `MachineRepository.failWipe` with the tenant, machine, error, and tolerated timestamp.
3. Returns `true` only when the repository reports a state transition.
4. Logs the failure message when the transition succeeds.

A failed wipe does not invoke deleted-machine cleanup. The machine remains available for subsequent failure handling, retry, or operational diagnosis according to the surrounding workflow.

### Clock-Drift Tolerance

The `CLOCK_DRIFT` constant is five seconds. The original event timestamp is preserved for successful wipes, while the derived upper bound is used to tolerate small differences between the event producer and persistence-layer clocks. The failure operation uses the derived value as its repository timestamp bound.

```mermaid
sequenceDiagram
    participant Workflow as "RMM workflow"
    participant Recorder as "Device Wipe Recorder"
    participant Repo as "Machine repository"
    participant Cleanup as "Deleted machine cleanup"

    Workflow->>Recorder: recordWiped tenant, machine, timestamp
    Recorder->>Repo: completeWipe with five-second tolerance
    alt Repository transition succeeds
        Repo-->>Recorder: Present result
        Recorder->>Cleanup: cleanUpWipedMachine
        Recorder-->>Workflow: true
    else Repository transition does not apply
        Repo-->>Recorder: Empty result
        Recorder-->>Workflow: false
    end
```

## Schedule Criteria Device Resolution

`ScheduleCriteriaDeviceResolver` centralizes the targeting rules used by schedule-based RMM operations. It supports three related operations:

- Resolve matching machine IDs.
- Count matching machines.
- Test whether one machine matches.

### Managed Device Rule

Criteria schedules target managed, connected devices only. The resolver builds repository filters using the names of the statuses in `DeviceStatus.CONNECTED`. Pending, deleting, archived, and other non-connected states are excluded from repository-based resolution.

The single-machine `matches` method applies the same connected-device rule directly. A `null` machine or a machine whose status is not connected immediately returns `false`.

### Tenant and Organization Scope

All repository operations receive a tenant ID. When criteria contain organization IDs, the resolver limits the query to those organizations. For an individual machine, the organization must be present in the criteria list when that list is non-empty.

An empty organization list is treated as no organization restriction. The repository filter receives `null` rather than an empty list so that an empty list does not accidentally produce a query that matches nothing.

### Device Type Scope

Criteria can restrict schedules to selected device types. For repository queries, enum values are converted to their names. For an individual machine, a missing machine type fails a non-empty device-type restriction, while an unrestricted criterion accepts any type.

### Platform Scope

Platform selection combines two inputs:

- Platforms explicitly requested by the schedule criteria.
- Platforms supported by the caller or operation.

The effective scope follows these rules:

| Criteria platforms | Supported platforms | Effective scope |
| --- | --- | --- |
| Empty or absent | Empty or absent | No platform restriction |
| Empty or absent | Non-empty | Supported platforms |
| Non-empty | Empty or absent | Criteria platforms |
| Non-empty | Non-empty | Intersection of criteria and supported platforms |

Null platform values are discarded, and duplicate criteria platforms are removed. If the intersection is empty, resolution returns no IDs and counting returns zero without querying the repository. For an individual machine, a missing OS type or a type outside the effective scope fails the match.

### Package Manager Scope

The overload of `resolveMachineIds` that accepts manageable package-manager types forwards those values to `MachineQueryFilter`. This allows package-oriented schedules to restrict results to devices manageable by the required package managers. The overload without that argument leaves the package-manager restriction unset.

### Resolution and Count Flow

```mermaid
flowchart TD
    Start["Schedule criteria request"] --> Scope["Calculate effective platform scope"]
    Scope --> Empty{{"Scope empty?"}}
    Empty -->|"Yes"| None["Return no IDs or zero"]
    Empty -->|"No"| Filter["Build managed-device query filter"]
    Filter --> Tenant["Apply tenant and criteria constraints"]
    Tenant --> Package["Apply package-manager constraint when provided"]
    Package --> Query["Query machine repository"]
    Query --> Result["Return IDs or count"]
```

### Individual-Machine Matching

`matches` is intentionally implemented independently of the repository query path. It checks:

1. Machine presence and connected status.
2. Organization membership when organizations are specified.
3. Device type membership when device types are specified.
4. Effective OS platform scope when one exists.

This gives callers a low-cost local check while preserving the same targeting semantics used for bulk resolution. It does not apply package-manager filtering because the method signature does not receive package-manager requirements.

## Data and Dependency Boundaries

The module depends on domain and persistence types supplied by the data layer:

- `Machine` represents the individual device evaluated by `matches`.
- `DeviceStatus` and `DeviceType` provide status and device-type constraints.
- `OsType` represents operating-system platform scope.
- `ScheduleDeviceCriteria` carries organization, device-type, and OS criteria.
- `PackageManagerType` expresses package-manager capability constraints.
- `MachineQueryFilter` is the repository query object.
- `MachineRepository` performs wipe transitions and machine selection queries.

The module therefore coordinates policy and query construction but does not define the MongoDB schema, repository implementation, or scheduling trigger. Those concerns remain in the surrounding OpenFrame data and service layers.

## Operational Invariants

The following invariants are important when changing this module:

- Every repository operation is tenant-scoped through `tenantId`.
- Schedule criteria never select a non-connected machine.
- A successful wipe transition is the only condition that triggers deleted-machine cleanup.
- A repository transition that returns an empty result is reported as `false`, not as an exception or implicit success.
- Explicit platform criteria are intersected with caller-supported platforms rather than allowing unsupported platforms through.
- Null and empty criteria are treated as unrestricted for organizations, device types, and platforms unless supported-platform input introduces a platform scope.
- Platform and device-type enum values are converted to the representations expected by the repository filter.

## Failure and Edge-Case Behavior

| Situation | Behavior |
| --- | --- |
| `recordWiped` finds no applicable repository state | Returns `false`; cleanup is skipped. |
| `recordFailed` finds no applicable repository state | Returns `false`; only a successful transition is logged. |
| Machine passed to `matches` is `null` | Returns `false`. |
| Machine is not connected | Returns `false`. |
| Criteria platform intersection is empty | Bulk resolution returns an empty list; count returns `0`. |
| Criteria contains null platforms | Null values are ignored. |
| Criteria has no organization or device-type values | Those dimensions are unrestricted. |
| Supported platform collection is null | It is treated as empty. |
| Package-manager restrictions are supplied | They are attached to the repository filter for ID resolution. |

## Integration Context

Rmm Service is one of the shared data services used by the tenant's RMM-oriented functionality. The wider dependency set includes OpenFrame API, client, management, stream, authorization, gateway, and Mongo data artifacts. The module itself should be viewed as a reusable persistence coordination layer rather than a standalone deployed process.

At runtime, higher-level RMM operations can use it to select eligible devices for scheduled work and to finalize device-wipe outcomes. The tenant's deployed services and message flows determine when these operations are invoked; Rmm Service only enforces the data-side rules described here.

## Change Guidance

When modifying this module:

1. Preserve tenant scoping on every repository call.
2. Keep bulk resolution and individual matching behavior aligned for status, organization, device type, and platform criteria.
3. Preserve the five-second clock-drift tolerance unless the repository transition contract changes with it.
4. Keep cleanup conditional on a successful wipe transition.
5. Update tests in the owning library when changing repository filter semantics or lifecycle transitions.
6. Verify compatibility with the pinned `com.openframe.oss:openframe-data-mongo-sync` dependency consumed by this tenant.
