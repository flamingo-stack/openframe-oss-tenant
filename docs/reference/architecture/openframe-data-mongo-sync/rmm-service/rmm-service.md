# Rmm Service

## Overview

The Rmm Service module provides shared persistence-side services for remote monitoring and management (RMM) workflows. It is supplied by the OpenFrame OSS Library's `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11` and runs inside this repository's tenant services.

The module currently contains two focused services:

- `DeviceWipeRecorder` records the terminal outcome of a device wipe and triggers cleanup after a successful wipe.
- `ScheduleCriteriaDeviceResolver` converts schedule targeting criteria into managed-device queries, counts matching devices, and evaluates an individual device against the same rules.

These services do not expose HTTP routes directly. They are data and domain helpers used by higher-level RMM APIs, scheduling workflows, and device-management processes.

## Architecture Overview

Rmm Service sits between RMM orchestration and the Mongo-backed device repository. The orchestration layer supplies tenant context, wipe events, or schedule criteria. The module applies domain rules, delegates persistence operations to `MachineRepository`, and invokes cleanup when a wipe completes.

```mermaid
flowchart LR
    Orchestrator["RMM Orchestration"] --> Wipe["Device Wipe Recorder"]
    Orchestrator --> Resolver["Schedule Criteria Device Resolver"]
    Wipe --> MachineRepo["Machine Repository"]
    Resolver --> MachineRepo
    Wipe --> Cleanup["Deleted Machine Cleanup"]
    MachineRepo --> Mongo["Mongo Device Store"]
```

The module is part of the data layer rather than an independently deployed service. Its library implementation is assembled into tenant applications through the OpenFrame OSS Tenant service images and shared application configuration.

## Core Components

### Device Wipe Recorder

`DeviceWipeRecorder` is a Spring `Service` responsible for recording wipe completion and failure states for a machine within a tenant.

#### Successful Wipes

`recordWiped` adds a five-second clock-drift tolerance to the supplied wipe timestamp and calls `MachineRepository.completeWipe`. When the repository reports a matching wipe was completed, the recorder invokes `DeletedMachineCleanup.cleanUpWipedMachine` and logs the successful operation. The boolean result indicates whether a repository record was actually updated.

This ordering is significant: cleanup occurs only after persistence confirms the wipe, preventing cleanup of a machine whose wipe event did not match an active wipe request.

#### Failed Wipes

`recordFailed` also applies the five-second tolerance, then calls `MachineRepository.failWipe` with the tenant, machine, error text, and effective deadline. It logs the error only when a matching wipe record was updated and returns whether the failure was recorded.

```mermaid
flowchart TD
    WipeEvent["Wipe Result"] --> WipeDecision{{"Completed?"}}
    WipeDecision -->|"yes"| Complete["Complete Wipe Record"]
    Complete --> Updated["Repository Update Accepted"]
    Updated --> Cleanup["Clean Up Wiped Machine"]
    Cleanup --> WipeLog["Log Success"]
    WipeDecision -->|"no"| Failed["Fail Wipe Record"]
    Failed --> FailureLog["Log Failure When Updated"]
```

### Schedule Criteria Device Resolver

`ScheduleCriteriaDeviceResolver` is a Spring `Component` that centralizes device-targeting rules for scheduled RMM work. It supports three complementary operations:

- `resolveMachineIds` returns machine identifiers matching schedule criteria.
- `count` returns the number of matching machines.
- `matches` evaluates one `Machine` in memory using equivalent targeting rules.

#### Managed Device Scope

Schedule criteria target only managed, connected devices. Pending, deleting, and archived devices are excluded by applying the names of `DeviceStatus.CONNECTED` to the repository filter. The resolver can additionally constrain results by organization, device type, operating system, and package-manager capability.

#### Platform Intersection

The resolver combines the operating systems requested by a schedule with the platforms supported by the caller:

1. If neither side specifies platforms, no platform restriction is applied.
2. If only supported platforms are supplied, those platforms form the scope.
3. If only schedule platforms are supplied, the schedule platforms form the scope.
4. If both are supplied, the intersection is used.
5. An empty intersection returns no machine identifiers and a count of zero.

The same platform scope is used for repository queries and individual-device matching, reducing the risk that a scheduled job is counted differently from the devices it can actually target.

```mermaid
flowchart TD
    Criteria["Schedule Criteria"] --> Scope["Build Platform Scope"]
    Supported["Supported Platforms"] --> Scope
    Scope --> Empty{{"Scope Empty?"}}
    Empty -->|"yes"| None["Return No Matches"]
    Empty -->|"no"| Filter["Build Managed Device Filter"]
    Filter --> Optional["Apply Organization, Type, and Package Manager Rules"]
    Optional --> Query["Query Machine Repository"]
    Query --> Ids["Machine IDs or Count"]
```

## Data Flow and Consistency Rules

The resolver constructs a `MachineQueryFilter` with connected statuses and converts empty organization and device-type lists to `null`, allowing the repository to interpret them as unconstrained fields. Operating-system filtering is passed separately as a platform scope. The in-memory `matches` method mirrors the organization, device type, connected-status, and platform checks, but does not perform repository access.

Both components are tenant-aware. Every persistence operation carries a `tenantId`, ensuring that wipe transitions and schedule resolution remain isolated between tenants. Repository behavior, Mongo indexes, and cleanup implementation belong to the upstream OpenFrame OSS Library artifact.

## Dependencies

- `MachineRepository` — persistence boundary for wipe transitions, machine identifier resolution, and machine counts. Implemented in the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.
- `DeletedMachineCleanup` — cleanup collaborator invoked after a successful wipe. Implemented in the same upstream artifact.
- `Machine`, `DeviceStatus`, `DeviceType`, `MachineQueryFilter`, `ScheduleDeviceCriteria`, `OsType`, and `PackageManagerType` — domain and filtering types supplied by the OpenFrame OSS Library's data modules.
- Spring dependency injection and logging — runtime integration used by the tenant applications that assemble this library.

## Operational Considerations

- Wipe timestamps are treated with a five-second clock-drift allowance. Callers should provide the event timestamp rather than a local receipt time when possible.
- A `false` result from either wipe-recording method means that no matching repository transition was confirmed. Callers should treat it as an unmatched or already-processed event, not as proof that the physical wipe failed.
- Schedule resolution returns no targets when requested and supported operating-system sets do not overlap.
- Null or empty criteria are intentionally permissive, subject to the connected-device rule and any supported-platform restriction.
- All queries must retain the tenant boundary supplied by the caller.

## Source Components

The implementation is maintained in the OpenFrame OSS Library:

- [`DeviceWipeRecorder`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/DeviceWipeRecorder.java)
- [`ScheduleCriteriaDeviceResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/ScheduleCriteriaDeviceResolver.java)

## Module Boundaries

Rmm Service intentionally focuses on persistence-facing RMM rules. API contracts, GraphQL data fetchers, RMM scheduling orchestration, and device lifecycle event handling are provided by adjacent OpenFrame modules and are not duplicated here. Refer to the relevant platform documentation for those modules.
