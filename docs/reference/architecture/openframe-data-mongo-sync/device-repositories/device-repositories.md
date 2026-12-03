# Device Repositories

## Purpose

The Device Repositories module provides the MongoDB persistence boundary for tenant-scoped device inventory. It is part of the `openframe-data-mongo-sync` artifact in OpenFrame OSS Library and is consumed by services that search, paginate, facet, schedule work for, monitor, and wipe managed machines.

The module is intentionally narrower than a general-purpose CRUD repository. It combines read-side inventory queries with carefully scoped field-level and state-transition writes. Its implementation bypasses ordinary entity saves for heartbeat, host-fact, and software-reservation updates when those changes must not publish an inventory event.

## Source Components

The module contains two components in the upstream OpenFrame OSS Library:

| Component | Responsibility | Source |
| --- | --- | --- |
| `CustomMachineRepository` | Contract for machine search, pagination, facets, scheduling selection, lifecycle writes, wipe transitions, and software reservations. | [CustomMachineRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepository.java) |
| `CustomMachineRepositoryImpl` | Spring Data MongoDB implementation using `MongoTemplate`, MongoDB queries, aggregations, keyset cursors, and atomic updates. | [CustomMachineRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepositoryImpl.java) |

The implementation depends on shared OpenFrame Library types such as `Machine`, `MachineQueryFilter`, `DeviceStatus`, `DeviceWipe`, `DeviceFacetDimension`, `CursorPosition`, `KeysetCursor`, and `ClientVersionThreshold`. Those types define the domain vocabulary; this module defines how that vocabulary is translated into MongoDB operations.

## Architectural Position

Device Repositories sits between application services and the MongoDB machine collection. Callers provide a tenant identifier and optional filter, search, sort, and cursor inputs. The repository adds tenant isolation, translates filters into MongoDB criteria, and returns domain `Machine` objects or focused projections such as identifiers, counts, facets, and cursors.

```mermaid
flowchart LR
    Callers["API and RMM Services"] --> Contract["Custom Machine Repository"]
    Contract --> Impl["Custom Machine Repository Implementation"]
    Impl --> QueryBuilder["Tenant and Device Query Builder"]
    Impl --> Pagination["Keyset Pagination and Ranking"]
    Impl --> Writes["Atomic Field and State Writes"]
    QueryBuilder --> Mongo["MongoDB Machine Collection"]
    Pagination --> Mongo
    Writes --> Mongo
    Impl -.-> Tags["Device Tags and Tag Assignments"]
    Impl -.-> Threshold["Client Version Threshold"]
```

The repository is an upstream library component rather than a source file owned by this tenant repository. The tenant service pins `com.openframe.oss:openframe-data-mongo-sync` at version `7.0.11`.

## Repository Contract

`CustomMachineRepository` exposes five functional areas:

1. **Inventory retrieval**: list machines, retrieve identifiers, count results, and find exact-name matches.
2. **Filtering and aggregation**: apply device, operating-system, organization, directory, package-manager, tag, status, connectivity, and client-version filters.
3. **Stable pagination**: provide cursor-based traversal over ordinary fields, ranked fields, and scheduling buckets.
4. **Operational writes**: update heartbeat timestamps, host-fact timestamps, wipe state, and software reservation versions.
5. **Background selection**: find devices requiring Fleet host facts or eligible for software operations.

## Query Construction and Tenant Isolation

Every public read path that accepts a tenant identifier builds its query through `buildTenantQuery`. The method:

- starts with `buildDeviceQuery`, which combines filter and search criteria;
- adds `tenantId` as a mandatory criterion;
- resolves device tag filters through tenant-scoped `Tag` and `TagAssignment` queries;
- adds the resulting machine identifiers to the machine query.

The default behavior excludes devices whose status is `DELETED`. Callers can explicitly constrain statuses or provide excluded statuses, in which case the default exclusion is adjusted to preserve the caller's requested semantics.

Search is case-insensitive and matches the quoted search text against hostname, display name, nickname, IP address, serial number, manufacturer, model, and directory username. Quoting the search term prevents regular-expression metacharacters from becoming unintended patterns.

### Supported Filter Dimensions

The filter builder supports the following criteria when present in `MachineQueryFilter`:

| Dimension | MongoDB behavior |
| --- | --- |
| Status | Includes requested statuses or excludes requested statuses. Deleted devices remain hidden by default. |
| Connectivity | Matches the machine telemetry status. |
| Client outdated | Compares `agentVersionKey` with the configured minimum supported version. Unknown versions are treated as not outdated. |
| Device type | Matches the requested device types. |
| Operating system | Matches one of the requested `OsType` values. |
| Organization | Matches one of the requested organization identifiers. |
| Machine restriction | Limits results to a supplied identifier set. An empty restriction matches no machines. |
| Package manager | Includes machines with no package-manager field or with a requested manager in the `MANAGEABLE` state. |
| Names | Supports exact hostname, nickname, and display-name matching, or wildcard name patterns using `*` and `?`. |
| Directory | Filters by directory source and directory user-link state. `NONE` includes missing or null links. |
| Tags | Resolves tenant-scoped device tags and restricts results to assigned machine identifiers. |

The `excludeField` parameter used by facet queries prevents the facet's own field from narrowing the population it measures. This allows a facet to report all values under the other active filters.

## Inventory Reads

### Listing and Counting

- `findMachines` returns all matching `Machine` documents for a tenant and filter.
- `findMachinesAfter` provides a simple machine-ID continuation query, ordered ascending by `machineId`.
- `countMachines` returns the matching count while preserving the same tenant, filter, and search semantics.
- `findMachineIds` returns distinct `machineId` values rather than full documents.
- `findMachineIdsByCriteria` and `countMachinesByCriteria` add an operating-system scope for consumers that need a narrower selection.

The implementation validates required tenant identifiers and positive page limits on the relevant operations.

### Name Matching

`findMatchingNames` returns which requested hostnames and visible names exist for the tenant. It uses an aggregation that generates boolean flags for each requested name, performs case-insensitive exact matching, and checks hostname, nickname, and display-name fields as appropriate. If no exact-name filter is supplied, it returns empty match lists without querying for name matches.

### Facets

`facet` groups the filtered machine population by the field represented by `DeviceFacetDimension` and returns a value-to-count map. Null group keys are omitted because they are not selectable facet values.

`CLIENT_OUTDATED` is handled separately so that both `true` and `false` buckets are always returned, including zero-count buckets. A machine is outdated only when its numeric `agentVersionKey` is below `ClientVersionThreshold.getMinSupportedKey()`. Missing or nonnumeric version information is treated as not outdated.

## Keyset Pagination

`findMachinesWithCursor` provides stable forward and backward traversal without offset pagination. The sort direction is normalized from the caller's string value, with `DESC` mapped to descending and all other values mapped to ascending.

### Sortable Fields

The implementation accepts these sort fields:

- `_id`
- `hostname`
- `displayName`
- `nickname`
- `status`
- `connectivity`
- `clientOutdated`
- `lastSeen`

The default sort field is `_id`. Unknown fields are rejected by `isSortableField` before they should reach the query path.

Ordinary fields use a two-part ordering: the requested field followed by MongoDB `_id` as a deterministic tie-breaker. Cursor values contain the sort field, direction, and machine identifier. Null sort values receive explicit handling so that null rows are neither skipped nor duplicated when traversing pages.

### Ranked Sorts

Three logical sorts are represented by computed integer ranks:

| Logical field | Rank behavior for descending order |
| --- | --- |
| `status` | `MANAGED`, `ONLINE`, `OFFLINE`, `PENDING`, `WIPED`, and `PENDING_DELETION` receive a defined order. Unknown or null statuses receive rank zero. |
| `connectivity` | Online telemetry receives the leading rank; every other telemetry state follows. |
| `clientOutdated` | Outdated clients receive the leading rank; supported and unknown versions follow. |

For these fields, the implementation adds a computed aggregation field, applies a rank-aware cursor predicate, sorts by rank and `_id`, and converts the aggregation documents back into `Machine` objects.

```mermaid
flowchart TD
    Request["Page Request"] --> Validate["Validate Sort and Cursor"]
    Validate --> FieldSort{{"Ranked Sort?"}}
    FieldSort -->|"No"| FieldQuery["Query Sort Field and _id"]
    FieldSort -->|"Yes"| RankStage["Add Computed Rank"]
    RankStage --> RankCursor["Apply Rank and _id Cursor"]
    FieldQuery --> Fetch["Fetch Limited Page"]
    RankCursor --> Fetch
    Fetch --> Cursor["Return Machines and Next Cursor"]
```

### Scheduling Availability Pagination

`findAvailableForScheduleWithCursor` orders devices by a four-bucket value derived from two dimensions:

- assigned machines precede unassigned machines;
- online machines precede machines that are not online.

The resulting bucket is `(assigned ? 0 : 2) + (online ? 0 : 1)`, producing this order:

1. assigned and online;
2. assigned and not online;
3. unassigned and online;
4. unassigned and not online.

The cursor is composed of bucket and MongoDB `_id`. The implementation accepts current keyset cursors and a legacy serialized cursor format, but rejects a row-ID cursor for this specialized ordering.

## Operational Writes

### Heartbeat and Host Facts

`updateLastSeen` updates only `lastSeen`. `markHostFactsChecked` updates only `hostFactsCheckedAt`. Both operations use a direct MongoDB update and increment the optimistic-lock version by zero. This avoids treating background stamps as user edits and avoids triggering the normal save path.

The repository documentation explicitly notes that these writes bypass the Pinot publishing aspect because the changed markers are not part of the Pinot payload. A heartbeat therefore does not produce an unnecessary Kafka inventory message.

### Software Reservation Versions

The two reservation methods use atomic multi-document updates:

- `reserveForSoftwareReconnect` matches one tenant, machine, observed version, and allowed managed statuses.
- `reserveForSoftwareAssignments` matches one tenant, a set of machine identifiers, and allowed managed statuses.

Both increment the machine `version` using an aggregation update and return the number of modified documents. The operation acts as a reservation guard for software dispatch while deliberately avoiding an inventory publication.

### Fleet Host-Fact Backfill Selection

`findDueForFleetHostFacts` returns live, non-frozen machines with at least one missing or blank Fleet host fact and either no check timestamp or a timestamp older than the supplied cutoff. Results are ordered by check time and machine identifier, then limited to the requested batch size.

A host fact is considered blank when its path is absent, null, or an empty string. The implementation intentionally performs this predicate server-side over the tenant's machines because no single index serves the "any fact is blank" condition.

## Wipe Lifecycle

The repository implements conditional wipe transitions as atomic MongoDB operations:

```mermaid
stateDiagram-v2
    [*] --> NoPendingWipe
    NoPendingWipe --> WipePending: startWipe for connected machine
    WipePending --> PreviousState: takeBackWipe with matching request
    WipePending --> Wiped: completeWipe within request window
    WipePending --> Failed: failWipe within request window
    Failed --> Wiped: completeWipe within request window
    Wiped --> Wiped: repeat matching completion
```

- `startWipe` applies a pending wipe only to a connected machine when no newer wipe is in flight. It returns the previous machine document when the reservation succeeds.
- `takeBackWipe` restores a prior wipe only when the machine, request identifier, and pending state still match.
- `completeWipe` marks a pending or failed wipe as `WIPED`, records the wipe timestamp, and clears any prior error. A matching already-completed wipe is idempotent.
- `failWipe` changes only a still-pending wipe within the requested time window to `FAILED` and records the error.

Tenant and machine identifiers are included in completion and failure predicates. Request timestamps prevent stale workers from completing or failing a newer wipe request.

## Consistency and Eventing Rules

The implementation distinguishes between changes that should publish inventory and changes that are internal coordination markers:

- normal machine persistence and publishing behavior is left to the broader data layer;
- `lastSeen` and `hostFactsCheckedAt` use direct field updates and avoid publishing;
- software reservation version increments use direct aggregation updates and avoid publishing;
- wipe transitions use conditional `findAndModify` or direct updates so the state transition is atomic and guarded by its current document state.

This separation reduces event volume and prevents background coordination activity from appearing as a user-visible inventory mutation.

## Error and Input Handling

The repository uses Spring assertions for required tenant identifiers and positive limits. Cursor parsing is defensive:

- invalid cursor formats raise `InvalidCursorException`;
- cursor sort fields and directions must match the current request;
- malformed numeric rank values are rejected;
- malformed MongoDB object identifiers are rejected;
- row-ID anchors must resolve to a machine in the requested tenant;
- unsupported cursor variants are rejected for operations that cannot interpret them.

These checks protect both pagination correctness and tenant boundaries.

## Integration Notes

Device Repositories is supplied by the OpenFrame OSS Library dependency `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. In the tenant deployment, it works with the application services that expose device inventory, RMM operations, software dispatch, host-fact collection, and wipe workflows. The repository itself does not define HTTP routes, messaging topics, or deployment configuration; those concerns belong to the calling service and the surrounding OpenFrame data and publishing layers.

When changing this module, preserve the following invariants:

1. Every tenant-scoped read must retain the tenant predicate.
2. Every cursor sort must have deterministic `_id` tie-breaking.
3. Ranked and scheduling cursors must use the same rank calculation as their query sort.
4. Background marker and reservation updates must not accidentally enter the inventory publication path.
5. Wipe transitions must remain conditional and idempotent where the current contract requires it.
6. Facet counts must exclude the facet's own criterion while retaining all other active filters.
