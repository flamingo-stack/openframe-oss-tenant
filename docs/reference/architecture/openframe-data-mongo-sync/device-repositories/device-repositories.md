# Device Repositories

## Purpose

The Device Repositories module provides the MongoDB persistence boundary for tenant-scoped device inventory. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library, pinned by OpenFrame OSS Tenant at version `7.0.11`.

The module is intentionally narrow: it defines and implements the custom machine repository used to query `Machine` documents and perform atomic, field-level device operations. In addition to ordinary inventory reads, it supports cursor pagination, facets, tag-aware filtering, wipe-state transitions, host-fact backfill discovery, and software-dispatch reservations.

The implementation is provided by OpenFrame OSS Library rather than by this repository. The source files are:

- [CustomMachineRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepository.java)
- [CustomMachineRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/CustomMachineRepositoryImpl.java)

## Module Position

The Device Repositories module is a child of the OpenFrame Data Mongo Sync library. OpenFrame OSS Tenant consumes that library and assembles it into the tenant-facing API, management, stream, and client services.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"pins 7.0.11"| Library["OpenFrame OSS Library"]
    Library --> MongoSync["OpenFrame Data Mongo Sync"]
    MongoSync --> DeviceRepo["Device Repositories"]
    DeviceRepo --> Mongo["MongoDB Machine Documents"]
```

The module does not expose an HTTP endpoint itself. Higher-level services call the repository through their service and API layers. Those callers provide tenant identifiers, filters, pagination state, and operation-specific inputs.

## Components

### Custom Machine Repository

`CustomMachineRepository` is the persistence contract. It groups operations into five responsibilities:

1. **Inventory reads**: list machines, count them, return IDs, resolve matching names, and compute facets.
2. **Pagination and scheduling selection**: provide field-sorted or rank-sorted cursor pages, including a specialized availability order for scheduling.
3. **Device lifecycle writes**: update heartbeat and host-fact timestamps, and transition wipe state safely.
4. **Background discovery**: identify devices due for Fleet host-fact collection.
5. **Software dispatch coordination**: increment machine versions conditionally to reserve devices for reconnect or assignment work.

### Custom Machine Repository Implementation

`CustomMachineRepositoryImpl` implements the contract with Spring Data MongoDB's `MongoTemplate`. It constructs tenant-aware `Query` objects for ordinary reads and uses aggregation pipelines when ranking, faceting, or scheduling buckets are required.

The implementation also owns the repository's query conventions:

- Tenant scoping through the `tenantId` field.
- Exclusion of deleted devices unless a caller explicitly constrains or excludes statuses.
- Stable sorting with `_id` as a tie-breaker.
- Cursor validation and conversion to MongoDB `ObjectId` values.
- Conditional updates that avoid unnecessary inventory publication.
- Atomic `findAndModify` operations for wipe transitions.

## Architecture

```mermaid
flowchart TD
    Caller["Service or API Caller"] --> Contract["Custom Machine Repository"]
    Contract --> Impl["Custom Machine Repository Implementation"]
    Impl --> QueryBuilder["Tenant and Device Query Builder"]
    Impl --> CursorEngine["Keyset Cursor and Rank Pagination"]
    Impl --> Aggregations["Facets and Scheduling Aggregations"]
    Impl --> AtomicWrites["Atomic Field and Wipe Updates"]
    QueryBuilder --> MongoTemplate["Spring MongoTemplate"]
    CursorEngine --> MongoTemplate
    Aggregations --> MongoTemplate
    AtomicWrites --> MongoTemplate
    MongoTemplate --> Machines["Machine Collection"]
    MongoTemplate --> Tags["Tag and Tag Assignment Collections"]
```

## Query and Filtering Model

### Tenant Isolation

Every tenant-facing query is built with a `tenantId` criterion. This includes machine searches, facets, tag resolution, criteria-based counts, and wipe completion or failure. Aggregation paths add the tenant predicate explicitly because aggregation bypasses any template-level automatic scoping.

Methods that accept a tenant identifier validate it before querying where the operation requires a non-blank value. This makes tenant context part of the repository contract rather than an optional caller convention.

### Supported Filters

`MachineQueryFilter` can constrain inventory by:

- Device status and excluded statuses.
- Telemetry connectivity.
- Client version freshness, represented by `agentVersionKey` and a configured minimum supported key.
- Device type and operating-system type.
- Organization identifiers.
- Explicit machine IDs.
- Hostname and nickname/display-name exact matches.
- Wildcard or pattern-based names.
- Directory sources and directory-user-link state.
- Package managers capable of managing software.
- Device tag keys and tag values.

Free-text search is applied across hostname, display name, nickname, IP address, serial number, manufacturer, model, and directory username. Search terms are quoted before being used as regular expressions, preventing user input from becoming an unintended regular-expression expression.

Deleted devices are excluded by default. A caller that explicitly supplies status constraints or excluded statuses controls that behavior through the filter.

### Tag Filtering

Tag filters require a two-step lookup:

1. Resolve tenant-scoped device tags by key when tag keys are supplied.
2. Resolve `TagAssignment` records by tag ID and values, then restrict the machine query to the resulting entity IDs.

This keeps tag data normalized while presenting a single device-filtering operation to callers.

## Inventory Reads

### Listing and Counts

The repository supports both full and bounded inventory reads:

- `findMachines` returns machines matching a tenant and filter.
- `findMachinesAfter` provides a simple ascending page after a machine ID.
- `countMachines` counts machines using the same filter and search semantics.
- `findMachineIds` returns distinct machine IDs for bulk operations.
- `findMachineIdsByCriteria` and `countMachinesByCriteria` add an operating-system scope for RMM workflows.

### Name Matching

`findMatchingNames` checks requested hostnames and nicknames against tenant-scoped machines. Exact matching is case-insensitive and is performed through an aggregation that returns per-request boolean flags. This lets callers distinguish names that were requested from names that actually exist without returning the full machine list.

### Facets

`facet` groups matching machines by a requested `DeviceFacetDimension`. Null grouping keys are omitted from the result because they do not represent selectable facet values.

Client freshness is handled separately. The implementation always returns both `true` and `false` buckets, including zero counts. A client is outdated when its numeric `agentVersionKey` is below the configured `ClientVersionThreshold`. Missing or null version keys are treated as not outdated.

## Cursor Pagination

The repository uses keyset pagination rather than offset pagination. A cursor contains the sort field, direction, sort value, and machine ID. The machine ID provides deterministic ordering when multiple machines share the same sort value.

Supported sortable fields are:

- `_id`
- `hostname`
- `displayName`
- `nickname`
- `status`
- `connectivity`
- `clientOutdated`
- `lastSeen`

The default sort field is `_id`. Unknown fields are rejected through `isSortableField`, and malformed cursors produce `InvalidCursorException` rather than silently returning an incorrect page.

### Ordinary Sorts

For ordinary fields, the implementation applies a compound sort using the requested field followed by `_id`. It handles null sort values explicitly so that forward and backward traversal do not skip leading or trailing null rows.

### Ranked Sorts

Three logical sort fields require computed ranks:

- `status`: managed and online devices are ordered ahead of less active states according to the repository's status order.
- `connectivity`: online devices rank ahead of devices whose telemetry status is not online.
- `clientOutdated`: outdated clients rank ahead of supported or unknown versions.

For these fields, the implementation adds rank fields in an aggregation pipeline, applies the cursor predicate to the rank and ID pair, then sorts by rank and ID.

## Scheduling Availability Order

`findAvailableForScheduleWithCursor` uses a four-bucket ordering instead of a normal device sort. The bucket is calculated from two properties:

- Assignment state: already assigned devices are preferred.
- Connectivity: online devices are preferred within each assignment group.

The effective order is:

1. Assigned and online.
2. Assigned and not online.
3. Unassigned and online.
4. Unassigned and not online.

The cursor is `(bucket, _id)`. The implementation accepts the current keyset format and also recognizes an older encoded cursor format for compatibility. Row-ID cursors are rejected for this specialized query because a row ID alone cannot describe the availability bucket.

```mermaid
flowchart TD
    Start["Candidate Machines"] --> Assigned{{"Already Assigned?"}}
    Assigned -->|"yes"| OnlineAssigned{{"Telemetry Online?"}}
    Assigned -->|"no"| OnlineUnassigned{{"Telemetry Online?"}}
    OnlineAssigned -->|"yes"| Bucket0["Bucket 0: Assigned and Online"]
    OnlineAssigned -->|"no"| Bucket1["Bucket 1: Assigned and Offline"]
    OnlineUnassigned -->|"yes"| Bucket2["Bucket 2: Unassigned and Online"]
    OnlineUnassigned -->|"no"| Bucket3["Bucket 3: Unassigned and Offline"]
```

## Device Lifecycle and Background Writes

### Heartbeats and Host Facts

`updateLastSeen` updates only `lastSeen`. `markHostFactsChecked` updates only `hostFactsCheckedAt`. Both operations increment the optimistic-lock version by zero so that a background observation does not conflict with a user edit.

These writes deliberately bypass normal save paths. The implementation comments explain that these fields are not part of the Pinot payload, so heartbeat and host-fact timestamps must not publish an otherwise unchanged inventory event.

`findDueForFleetHostFacts` returns live, non-frozen machines where at least one Fleet host fact is absent or empty and where the device has never been checked or was checked before the supplied cutoff. Results are ordered by check time and machine ID and limited server-side.

### Wipe State Transitions

Wipe operations use conditional updates to prevent stale workers from overwriting newer requests:

- `startWipe` installs a pending wipe only when the machine is connected and no current request is still in flight. It returns the previous machine document when the reservation succeeds.
- `takeBackWipe` restores a previous wipe only when the request ID still matches and the state is pending.
- `completeWipe` changes a pending or failed request to `WIPED`, records the wipe time, and clears an earlier error. Repeating the same completed transition is accepted.
- `failWipe` changes a still-valid pending request to `FAILED` and records the error.

Completion and failure are tenant-scoped and constrained by the original request deadline. This prevents late results from changing a newer wipe request.

```mermaid
stateDiagram-v2
    [*] --> NoActiveWipe
    NoActiveWipe --> Pending: startWipe
    Pending --> NoActiveWipe: takeBackWipe
    Pending --> Wiped: completeWipe
    Pending --> Failed: failWipe
    Failed --> Wiped: completeWipe
    Wiped --> Wiped: repeat matching completion
```

### Software Dispatch Reservations

`reserveForSoftwareReconnect` increments the machine `version` only when tenant, machine ID, observed version, and managed status all match. `reserveForSoftwareAssignments` performs the same reservation for a collection of machine IDs and managed statuses.

The update is an aggregation update that treats a missing version as zero before incrementing. The modified-row count tells the caller how many devices were successfully reserved. These reservations do not publish inventory changes because they coordinate software work without changing the device inventory payload.

## Data Access and Consistency

The implementation uses three MongoDB access styles:

- `MongoTemplate.find`, `count`, and `findDistinct` for ordinary reads.
- Aggregation pipelines for computed ranks, facets, name matching, and scheduling buckets.
- `updateFirst`, `updateMulti`, and `findAndModify` for targeted or atomic writes.

Several consistency safeguards are built into the repository:

- Tenant criteria are included in all tenant-sensitive paths.
- Cursor sort metadata must match the requested sort field and direction.
- Cursor IDs must be valid MongoDB object IDs where an object ID anchor is required.
- Wipe transitions include request identity, state, tenant, and time-window checks.
- Background timestamp updates avoid optimistic-lock conflicts with user edits.
- Software reservations update only devices still matching the expected version and status.

## Operational Considerations

### Indexing

The repository relies on MongoDB indexes appropriate to the deployed machine collection. Most list operations can benefit from compound indexes beginning with `tenantId` and including commonly filtered or sorted fields. Tag filtering also benefits from tenant, entity type, tag ID, and assignment entity indexes.

The implementation explicitly notes that the Fleet host-facts query has no index that serves the condition “any fact is blank.” That query scans the tenant's machines once per backfill run, so callers should use a bounded limit and schedule the work appropriately.

### Publication Boundaries

Ordinary machine saves can participate in the broader device publishing pipeline. The repository intentionally avoids that path for `lastSeen`, host-fact check markers, and software reservation versions because those changes are coordination or telemetry metadata rather than inventory payload changes.

### Version Compatibility

The repository consumes the OpenFrame OSS Library at version `7.0.11`. Cursor serialization, machine document fields, device status values, filter enums, and the `Machine` mapping must remain compatible with that library version. Changes to those contracts should be reviewed together with the callers that build filters or decode cursors.

## Summary

The Device Repositories module is the persistence and concurrency boundary for device inventory. Its two core components combine tenant-safe MongoDB queries with deterministic pagination, operational facets, scheduling-aware selection, and guarded lifecycle updates. The module is implemented upstream in OpenFrame OSS Library and is brought into OpenFrame OSS Tenant through the pinned OpenFrame Data Mongo Sync dependency.
