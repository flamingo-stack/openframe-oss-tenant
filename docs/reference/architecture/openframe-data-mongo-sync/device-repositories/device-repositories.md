# Device Repositories

The Device Repositories module is the MongoDB persistence boundary for tenant-scoped machine inventory in OpenFrame. It is supplied by the `openframe-data-mongo-sync` library in the OpenFrame OSS Library and consumed by services that need to search, page, aggregate, reserve, or transition device records.

The module contains two core components:

- [`CustomMachineRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepository.java), the repository contract.
- [`CustomMachineRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepositoryImpl.java), the Spring Data MongoDB implementation.

## Module Scope

Device Repositories focuses on the `Machine` document and deliberately combines two persistence responsibilities:

1. **Read-side inventory operations**: filtering, searching, counting, faceting, name matching, distinct machine selection, and cursor-based pagination.
2. **Atomic device state operations**: heartbeat timestamps, Fleet host-fact markers, software-dispatch reservations, and device-wipe state transitions.

The implementation uses `MongoTemplate` directly rather than relying only on generated repository methods. This allows it to express tenant-aware predicates, aggregation pipelines, keyset pagination, conditional updates, and field-level writes that avoid publishing irrelevant inventory events.

## Architecture Overview

```mermaid
flowchart LR
    Consumers["Device and RMM Services"] --> Contract["CustomMachineRepository"]
    Contract --> Implementation["CustomMachineRepositoryImpl"]
    Implementation --> Template["Spring Data MongoTemplate"]
    Template --> Machines[("Machine Documents")]
    Implementation --> Aggregation["MongoDB Queries and Aggregations"]
    Aggregation --> Machines
    Implementation --> Updates["Atomic Field and State Updates"]
    Updates --> Machines
    Implementation --> Threshold["ClientVersionThreshold"]
```

`CustomMachineRepositoryImpl` is part of the `com.openframe.oss:openframe-data-mongo-sync` artifact, version `7.0.11` in this repository's dependency graph. The implementation depends on the MongoDB document model, cursor types, device filters, package-manager state, tag assignments, and client-version threshold configuration provided by the same library family.

## Repository Contract

The [`CustomMachineRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepository.java) interface defines the stable persistence API for machine operations.

### Inventory Queries

The contract supports several query shapes:

- `findMachines` returns machines matching a tenant and `MachineQueryFilter`.
- `findMachinesAfter` provides simple machine-ID continuation paging.
- `findMatchingNames` identifies which requested hostnames or visible names exist.
- `countMachines` counts the filtered result set.
- `findMachineIds` returns distinct machine identifiers.
- `findMachineIdsByCriteria` and `countMachinesByCriteria` add an operating-system scope.
- `facet` returns counts for a requested device facet.

### Cursor-Based Pagination

`findMachinesWithCursor` supports forward and backward keyset pagination. The cursor contains the selected sort field, direction, sort value, and machine identifier. The machine identifier provides a deterministic tie-breaker when multiple devices have the same sort value.

The repository exposes matching cursor builders through:

- `keysetCursor`, for ordinary machine lists.
- `availableForScheduleKeysetCursor`, for schedule assignment ordering.

### Lifecycle and Scheduling Writes

The contract also exposes targeted writes:

- `updateLastSeen` records a heartbeat timestamp.
- `markHostFactsChecked` records the last Fleet host-facts check.
- `startWipe`, `takeBackWipe`, `completeWipe`, and `failWipe` implement guarded wipe transitions.
- `reserveForSoftwareReconnect` and `reserveForSoftwareAssignments` increment machine versions for software dispatch coordination.
- `findDueForFleetHostFacts` selects devices requiring host-fact collection.

Finally, `isSortableField` and `getDefaultSortField` keep caller-provided sorting within the implementation's supported field set. The default sort is `_id`.

## Query Construction and Tenant Isolation

Every public inventory query builds a device predicate and adds a `tenantId` criterion. The base predicate excludes deleted devices unless the caller explicitly constrains or excludes statuses. This prevents ordinary inventory views from returning logically deleted machines while preserving explicit status queries.

The filter builder supports:

- Device status and excluded status values.
- Telemetry connectivity.
- Client version freshness through `ClientVersionThreshold`.
- Device type and operating system.
- Organization identifiers.
- Explicit machine-ID restrictions.
- Package-manager manageability.
- Exact hostname, nickname, and display-name matching.
- Wildcard or literal name patterns.
- Directory sources and directory-user-link states.
- Search across hostname, display name, nickname, IP address, serial number, manufacturer, model, and directory username.
- Device tags, resolved through tenant-scoped `Tag` and `TagAssignment` queries.

Tag filtering is implemented as a two-stage lookup: matching device tags are resolved to machine IDs, then those IDs are added to the machine query. This keeps tag semantics separate from the machine document predicate while preserving tenant scoping.

## Filtering and Search Flow

```mermaid
flowchart TD
    Request["Tenant and Machine Query Filter"] --> Base["Build Device Predicate"]
    Base --> Status["Apply Status and Deleted Rules"]
    Base --> Inventory["Apply Connectivity, OS, Type, and Organization"]
    Base --> Names["Apply Names and Text Search"]
    Base --> Directory["Apply Directory Filters"]
    Base --> Software["Apply Package Manager and Version Rules"]
    Request --> Tags["Resolve Tenant Device Tags"]
    Tags --> MachineIds["Constrain Machine IDs"]
    Status --> Tenant["Add Tenant Criterion"]
    Inventory --> Tenant
    Names --> Tenant
    Directory --> Tenant
    Software --> Tenant
    MachineIds --> Tenant
    Tenant --> Mongo["MongoDB Machine Query"]
    Mongo --> Result["Machine Results or Counts"]
```

Search terms are quoted before being used in case-insensitive regular expressions. Name patterns support `*` and `?` wildcards; exact name filters use anchored expressions so a requested name must match the complete field value.

## Facets and Aggregations

For ordinary facet dimensions, the implementation groups matching machines by the corresponding document field and counts each group. Null grouping keys are omitted from the returned options, which is appropriate for facets such as organization where an absent value is not a selectable organization.

`CLIENT_OUTDATED` is handled separately. It always returns both `true` and `false` buckets, including zero counts. A device is outdated when its numeric `agentVersionKey` is below the minimum supported key from `ClientVersionThreshold`. Missing or nonnumeric version keys are treated as not outdated.

Name matching uses an aggregation that evaluates each requested hostname and visible name against the relevant fields. The result is converted into a `MachineNameMatches` value containing only the requested names that were found.

## Keyset Pagination and Sorting

The implementation supports the following sortable fields:

- `_id`
- `hostname`
- `displayName`
- `nickname`
- `status`
- `connectivity`
- `clientOutdated`
- `lastSeen`

For ordinary fields, MongoDB sorts by the requested field and then `_id`. Cursor predicates account for null values so that null-valued rows are not silently lost when moving between pages.

Three logical sorts use computed ranks:

- **Status**: `MANAGED`, `ONLINE`, `OFFLINE`, `PENDING`, `WIPED`, and `PENDING_DELETION` are assigned a stable order; unknown statuses receive the lowest rank.
- **Connectivity**: online telemetry receives the highest rank and all other telemetry states receive the lower rank.
- **Client outdated**: versions below the configured threshold receive the outdated rank.

The rank is added in an aggregation pipeline, followed by a keyset predicate over the rank and `_id`. Invalid cursor formats, invalid object identifiers, sort mismatches, and unsupported cursor variants raise `InvalidCursorException` rather than returning ambiguous data.

### Schedule Availability Ordering

`findAvailableForScheduleWithCursor` uses a four-bucket ordering derived from two properties:

1. Whether the machine is already assigned.
2. Whether the machine is online.

Assigned online machines are prioritized, followed by assigned offline machines, unassigned online machines, and unassigned offline machines. The bucket and machine `_id` form the cursor key. This ordering allows scheduling workflows to page through eligible devices consistently without loading the entire inventory into application memory.

## Atomic Machine Updates

### Heartbeats and Host Facts

`updateLastSeen` changes only `lastSeen`. `markHostFactsChecked` changes only `hostFactsCheckedAt`. Both updates increment the optimistic-lock version by zero. This prevents a background observation from creating a user-edit conflict and avoids invoking a full machine save path.

The implementation also deliberately bypasses the normal machine writer for these markers. They are not part of the Pinot payload, so heartbeat and host-fact timestamps do not create unnecessary publishing events.

### Software Dispatch Reservations

The two reservation methods use `updateMulti` with an aggregation update that increments `version`, treating a missing version as zero. The reconnect operation additionally requires a tenant, machine ID, observed version, and managed status. The assignment operation targets a tenant, a collection of machine IDs, and managed statuses.

The returned modified count tells the caller how many machines were successfully reserved. Because the update is conditional, it provides a lightweight coordination mechanism for preventing stale software assignments.

### Device Wipe State Machine

Wipe operations use guarded `findAndModify` or `updateFirst` operations:

```mermaid
stateDiagram-v2
    [*] --> Eligible
    Eligible --> Pending: startWipe
    Pending --> Previous: takeBackWipe
    Pending --> Wiped: completeWipe
    Pending --> Failed: failWipe
    Failed --> Wiped: completeWipe
    Wiped --> Wiped: repeat matching completion
    Previous --> Pending: new wipe request
```

- `startWipe` accepts only connected machines whose previous wipe is not still in flight. It returns the previous machine document when the reservation succeeds.
- `takeBackWipe` restores a previous wipe only if the request ID still matches and the current state is pending.
- `completeWipe` accepts a pending or failed request whose request time is within the caller's cutoff, and also treats an identical already-completed result as idempotent.
- `failWipe` transitions only pending requests within the cutoff and records the error.

Tenant and machine identifiers are included in completion and failure predicates. Update timestamps are maintained for state transitions, and successful completion clears the wipe error.

## Fleet Host-Fact Backfill

`findDueForFleetHostFacts` selects non-frozen machines that satisfy both conditions:

1. At least one configured Fleet host fact is absent, null, or empty.
2. The machine has never been checked or was checked before the supplied cutoff.

Results are ordered with never-checked machines first through ascending `hostFactsCheckedAt` and `machineId`, then limited to the requested batch size. The implementation notes that the “any fact blank” predicate is evaluated server-side over the tenant's machines for each backfill run rather than relying on a single index for all possible missing facts.

## Operational Invariants

The module's behavior depends on several invariants:

- Tenant criteria must be included in all tenant-facing reads and aggregations.
- Deleted devices are excluded by default, but explicit status filters remain authoritative.
- Cursor sort metadata must match the requested sort field and direction.
- Machine `_id` is the deterministic tie-breaker for ordinary and rank-based pagination.
- Background timestamp markers must not behave like full entity saves.
- Software reservations must be conditional on the observed machine state.
- Wipe transitions must be idempotent or guarded by request identity and timestamps.
- Unsupported sort fields and malformed cursors must fail explicitly.

## Dependency and Runtime Context

The Device Repositories module runs inside the OpenFrame OSS Library's synchronous MongoDB data layer and is consumed through the repository artifact used by this tenant service. Its immediate persistence dependency is Spring Data MongoDB's `MongoTemplate`; its domain dependencies include `Machine`, device status and wipe models, query filters, cursor models, tag documents, package-manager state, and client-version policy.

At runtime, the repository stores and queries tenant-partitioned machine inventory in MongoDB. Other OpenFrame services can use the resulting machine records for device management, remote operations, software management, operating-system update workflows, reporting, and scheduling. Those higher-level workflows are outside this module; Device Repositories supplies their query and state-transition primitives.

## Source Components

- [CustomMachineRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepository.java)
- [CustomMachineRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepositoryImpl.java)
