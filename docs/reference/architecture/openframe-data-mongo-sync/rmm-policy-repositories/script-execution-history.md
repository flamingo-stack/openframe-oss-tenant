# Script Execution History

## Introduction

The Script Execution History module provides the MongoDB persistence and query layer for remote script execution records. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11`, which this repository consumes as part of OpenFrame OSS Tenant.

The module supports two related views:

- **Execution History**: per-script, per-schedule, or software-action execution records, represented by `ScriptExecution` leaf rows.
- **Schedule Runs**: one row per schedule fire, represented by `ScheduleScriptExecution`, with progress calculated from its leaf rows.

The implementation is intentionally repository-focused. It keeps tenant scoping, filtering, search, faceting, cursor pagination, aggregation, and status counting close to MongoDB rather than duplicating those concerns in higher-level services.

## Module Location And Ownership

The module is located under the `rmm-policy-repositories` area of `openframe-data-mongo-sync` in the OpenFrame OSS Library. The tenant repository assembles and runs this code through its pinned Maven dependency; the implementation source is not defined in the tenant repository itself.

| Component | Responsibility | Source |
|---|---|---|
| `CustomScriptExecutionRepository` | Contract for leaf execution persistence, history queries, facets, cursors, and status aggregation | [CustomScriptExecutionRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptExecutionRepository.java) |
| `CustomScriptExecutionRepositoryImpl` | `MongoTemplate` implementation for `ScriptExecution` operations | [CustomScriptExecutionRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptExecutionRepositoryImpl.java) |
| `CustomScheduleScriptExecutionRepository` | Contract for schedule-run pages, counts, facets, cursors, and response progress | [CustomScheduleScriptExecutionRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScheduleScriptExecutionRepository.java) |
| `CustomScheduleScriptExecutionRepositoryImpl` | `MongoTemplate` implementation for `ScheduleScriptExecution` operations | [CustomScheduleScriptExecutionRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScheduleScriptExecutionRepositoryImpl.java) |

## Architectural Role

The module sits between application services and the MongoDB collections that store script execution state. Higher-level services provide owner scopes and filters, while the repositories translate those inputs into MongoDB criteria, queries, and aggregation pipelines.

```mermaid
flowchart LR
    Caller["RMM Service or API Caller"] --> LeafContract["Custom Script Execution Repository"]
    Caller --> ScheduleContract["Custom Schedule Script Execution Repository"]
    LeafContract --> LeafImpl["Script Execution Repository Implementation"]
    ScheduleContract --> ScheduleImpl["Schedule Execution Repository Implementation"]
    LeafImpl --> LeafCollection["ScriptExecution Collection"]
    ScheduleImpl --> ScheduleCollection["ScheduleScriptExecution Collection"]
    ScheduleImpl --> LeafCollection
    LeafImpl --> Mongo["MongoDB via MongoTemplate"]
    ScheduleImpl --> Mongo
    LeafCollection --> Mongo
    ScheduleCollection --> Mongo
```

The schedule-run implementation reads the leaf collection for device response progress. This keeps the schedule header and the per-device execution state consistent without loading every leaf row into application memory.

## Data Model

### Leaf Execution Rows

`ScriptExecution` stores one execution row for a machine and script combination. The repository creates rows from `RunningExecutionRows` and records the following categories of data:

- **Identity and tenancy**: tenant ID, execution ID, script ID, schedule ID, and machine ID.
- **Execution context**: privilege level, timeout, initiator, source, and test-run flag.
- **Software context**: package manager, package name, software action, software bundle ID, software schedule ID, and package-update request ID.
- **Lifecycle state**: status, dispatched timestamp, status-changed timestamp, and finished timestamp.
- **Output**: standard output and standard error, which are searchable by the history query.

The leaf collection is the source of truth for per-machine status. A single schedule fire can therefore have multiple rows for each target machine when multiple scripts are involved.

### Schedule-Run Rows

`ScheduleScriptExecution` represents a schedule fire. It is used for the Schedule Runs view and contains the schedule-level identity and dispatch metadata needed for pagination, filtering, and display.

The schedule-run repository does not use the header row alone to calculate device response progress. Instead, it groups terminal leaf rows by `(executionId, machineId)` and then counts the distinct machines for each execution ID.

## Repository Contracts

### Custom Script Execution Repository

The leaf repository exposes the following operations:

| Operation | Behavior |
|---|---|
| `saveRunning` | Creates one `RUNNING` row per machine in the request. |
| `saveQueued` | Creates one `QUEUED` row per machine in the request. |
| `findByMachineIdAndExecutionIdAndScriptId` | Reads one machine/script execution using the primary read preference. |
| `findByMachineIdAndExecutionIdAndScriptIdIn` | Reads matching rows for one machine and execution ID across a collection of script IDs. Empty script ID collections return an empty list. |
| `findPage` | Returns a cursor-paginated page for a script, schedule, or software owner. |
| `count` | Returns the full matching count independently of pagination. |
| `facet` | Returns value-to-count options for status, initiator, or machine facets. |
| `countLeavesByStatus` | Counts queued/running, failed, and script-error leaf rows for a schedule fire. |
| `encodeCursor` | Encodes the active sort value and row ID for the next request. |
| `isSortableField` and `getDefaultSortField` | Validate and establish sort behavior. |

`ExecutionOwnerScope` selects the owner predicate. Script owners use `scriptId`, schedule owners use `scheduleId`, and software owners use the package manager, package name, and software action tuple.

### Custom Schedule Script Execution Repository

The schedule repository exposes the following operations:

| Operation | Behavior |
|---|---|
| `findPageForSchedule` | Returns a cursor-paginated page for one tenant and schedule. |
| `countForSchedule` | Returns the full schedule-run count without pagination. |
| `facet` | Groups schedule runs by a requested raw field such as status or initiator. |
| `countRespondedDevicesByExecutionIds` | Counts distinct machines with terminal leaves for every execution ID in a page. |
| `encodeCursor` | Encodes an `_id` cursor or a `dispatchedAt` plus `_id` compound cursor. |
| `isSortableField` and `getDefaultSortField` | Restrict and define schedule-run ordering. |

The default schedule-run sort is `_id` descending, which presents newer fires first. The supported alternate sort is `dispatchedAt`.

## Query Scoping And Filtering

Every query begins with a tenant predicate. Owner predicates are then applied before optional filters and search criteria. This ordering is important: the repositories never intentionally query execution history without tenant scope.

### Execution History Filters

`ScriptExecutionQueryFilter` can constrain:

- Status values.
- Initiator IDs.
- Machine IDs.
- Excluded sources.
- Whether test runs are excluded.
- An inclusive `dispatchedAt` range.

The query also accepts a case-insensitive substring search over `executionId`, `machineId`, `stdout`, and `stderr`. Blank search values do not add a predicate.

### Schedule-Run Filters

`ScheduleRunQueryFilter` can constrain:

- Status values.
- An inclusive `dispatchedAt` range.
- A case-insensitive substring search over `executionId`.

### Facet Semantics

Facet queries intentionally omit the filter arm for the facet being grouped. For example, the status facet applies tenant, owner, search, date, and all other filters, but does not apply the selected status list. This lets a filter panel continue to show every switchable status and its count.

Rows with no value for the grouped field are omitted from the returned facet map. This applies, for example, to executions without a recorded initiator.

## Cursor Pagination

Both repositories use keyset pagination rather than offset pagination. Callers normally request `pageSize + 1` rows so they can determine whether another page exists without a separate existence query.

### Leaf History Cursors

The leaf repository permits these sort fields:

- `_id`
- `dispatchedAt`
- `finishedAt`
- `statusChangedAt`

The default sort field is `_id`. When sorting by `_id`, the cursor is the raw ObjectId hexadecimal value. For timestamp sorts, the cursor is encoded as:

```text
<epoch-milliseconds>|<hex-object-id>
```

The ObjectId is the deterministic tie-breaker for equal timestamp values. Null timestamp values are handled explicitly so forward and backward traversal remain stable.

### Schedule-Run Cursors

Schedule runs permit `_id` and `dispatchedAt` as sort fields. The cursor format is the raw ObjectId for `_id`, or the timestamp and ObjectId compound format for `dispatchedAt`.

Forward and backward navigation invert the effective comparison direction. Invalid ObjectId, timestamp, or compound cursor values fail fast with `InvalidCursorException`; they are not silently discarded or replaced with a first-page query.

```mermaid
flowchart TD
    Request["Page Request"] --> Validate["Validate Sort And Cursor"]
    Validate --> Base["Build Tenant, Owner, And Filter Criteria"]
    Base --> Search["Add Optional Search Criteria"]
    Search --> Cursor["Add Keyset Cursor Predicate"]
    Cursor --> Query["Apply Direction And Limit"]
    Query --> Fetch["Fetch Page Plus One Row"]
    Fetch --> Encode["Encode Boundary Cursor"]
    Encode --> Response["Return Items, Count, Facets, And Page Info"]
```

## Persistence And Status Lifecycle

`saveRunning` and `saveQueued` share one private creation path. For each machine ID in the request, the implementation copies execution metadata into a new `ScriptExecution`, stamps `dispatchedAt` and `statusChangedAt` with the same current instant, assigns the requested initial status, and inserts all rows with `MongoTemplate.insertAll`.

An empty machine list produces no database operation and returns an empty list.

For schedule-level status summarization, `countLeavesByStatus` calculates:

- `inProgress`: queued plus running rows.
- `failed`: failed rows.
- `scriptErrors`: script-error rows.

The returned `LeafStatusCounts.settledStatus()` resolves the final status using failure precedence: `FAILED`, then `SCRIPT_ERROR`, otherwise `SUCCESS`. The header remains in progress while `inProgress` is greater than zero.

```mermaid
stateDiagram-v2
    [*] --> Queued
    [*] --> Running
    Queued --> Running
    Queued --> Failed
    Queued --> ScriptError
    Running --> Success
    Running --> Failed
    Running --> ScriptError
    Success --> [*]
    Failed --> [*]
    ScriptError --> [*]
```

## Schedule-Run Device Progress

The `countRespondedDevicesByExecutionIds` operation calculates progress for a page of schedule runs in one aggregation pipeline:

1. Match the tenant, requested execution IDs, and non-running leaf rows.
2. Group by execution ID and machine ID to collapse multiple script rows for the same device.
3. Group by execution ID and count the distinct machine groups.
4. Return a map from execution ID to responded-device count.

Execution IDs with no terminal leaf rows are absent from the map, and callers treat the missing value as zero. This avoids an N+1 query pattern while preserving per-device progress semantics.

```mermaid
flowchart LR
    Headers["Schedule Run Page"] --> Ids["Execution IDs"]
    Ids --> Match["Match Tenant And Terminal Leaves"]
    Match --> DeviceGroup["Group By Execution And Machine"]
    DeviceGroup --> ExecutionGroup["Group By Execution ID"]
    ExecutionGroup --> Progress["Responded Device Counts"]
    Progress --> Headers
```

## MongoDB Query Behavior

The implementations use `MongoTemplate` for direct query and aggregation control:

- `Query` and `Criteria` handle tenant, owner, filter, search, cursor, and read-preference behavior.
- `Aggregation.match` and `Aggregation.group` produce facet and progress counts.
- Primary read preference is used for machine/execution lookup and status counts where the caller needs current execution state.
- Search values are escaped with `Pattern.quote` before being used as case-insensitive regular expressions.
- Facet and count queries deliberately ignore pagination so the UI can display complete totals while loading pages incrementally.

The repository implementation keeps cursor predicates separate from base criteria. This prevents a cursor from accidentally changing tenant, owner, or filter scope.

## Error Handling And Edge Cases

The module handles several boundary conditions explicitly:

- Null tenant or execution ID in `countLeavesByStatus` returns zero counts.
- Null or empty machine/script collections return empty results rather than issuing broad queries.
- Blank search and cursor strings impose no additional condition.
- Unsupported sort fields are rejected by the contract's sort validation method; callers should select the default field when no sort is supplied.
- Malformed ObjectId and timestamp cursor values throw `InvalidCursorException`.
- Null timestamp values in leaf execution cursors use explicit ordering rules and preserve the ObjectId tie-breaker.
- Facet rows with null group values are excluded from facet options.
- The schedule progress aggregation returns no entry for executions with zero responded devices; the caller supplies zero when rendering progress.

## Performance Characteristics

The design is optimized for large execution-history collections:

- Keyset pagination avoids the increasing skip cost of offset pagination.
- Compound cursors use the selected sort value plus `_id` to provide deterministic page boundaries.
- Count and facet operations operate on the same filtered scope as the page query but do not load all matching documents.
- Schedule progress is computed for an entire page of execution IDs in one aggregation rather than one query per schedule run.
- Leaf status aggregation allows a schedule header to determine its state without loading every leaf document.
- Tenant and owner predicates are applied at the database layer, which limits the candidate document set before grouping or sorting.

## Operational Guidance

When changing this module, maintain the following invariants:

1. Keep tenant criteria mandatory for every history, schedule, count, facet, and progress query.
2. Preserve the sort plus `_id` tie-breaker relationship when adding sortable fields.
3. Update both cursor encoding and cursor parsing together for any new sort field.
4. Keep forward and backward page semantics symmetric.
5. Preserve facet self-exclusion so filter controls remain discoverable.
6. Avoid replacing page-plus-one behavior with offset pagination.
7. Keep schedule progress based on distinct responding machines, not raw leaf-row counts.
8. Treat malformed cursors as client input errors rather than silently falling back to the first page.

## Summary

Script Execution History is the persistence boundary for RMM script execution visibility. Its two repository contracts cover detailed machine-level history and schedule-level run summaries, while their `MongoTemplate` implementations provide tenant-safe filtering, searchable history, faceted options, stable keyset pagination, status aggregation, and efficient responded-device progress. The tenant service consumes these capabilities from the OpenFrame OSS Library dependency rather than implementing a second local query layer.
