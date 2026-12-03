# Package Update State And Action Rollups

## Overview

The Package Update State And Action Rollups module provides the MongoDB persistence and read-model logic for package-management actions in OpenFrame. It combines package action records with per-device execution records, derives an action-level status, and exposes summarized results for paging, counting, faceting, and direct lookup.

The module is implemented by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, consumed by OpenFrame OSS Tenant at version `7.0.11`. Its source is external to this repository and is linked in the component references below.

The module has two complementary responsibilities:

- **State finalization:** atomically move one device-level package update from `IN_PROGRESS` to a terminal or otherwise supplied status.
- **Action rollups:** aggregate device execution records into an action-level `SoftwareActionSummary`, including status, machine counts, dispatch time, completion time, and identifying metadata.

## Module Context

Package Update State And Action Rollups is a child of the RMM policy repositories area in the synchronous MongoDB data layer. It is used alongside package-update policy and software-related repository modules, while its computed summaries support higher-level package-management services and API-facing queries.

The module does not execute package updates, publish commands, or decide whether a package update is eligible. Instead, it supplies the durable state transition and read-side aggregation needed after actions have been scheduled or dispatched.

```mermaid
flowchart LR
    ActionRecord["Software Action Result"] --> Rollup["Action Rollup Repository"]
    ExecutionRecord["Script Execution Records"] --> Rollup
    Rollup --> Summary["Software Action Summary"]
    DeviceState["Package Update Device State"] --> Finalizer["Device State Repository"]
    Finalizer --> MongoDB["MongoDB"]
    Rollup --> MongoDB
    QueryClient["Package Management Query"] --> Rollup
```

## Source Components

All core components in this module come from the OpenFrame OSS Library repository rather than the tenant repository.

| Component | Responsibility | Source |
| --- | --- | --- |
| `CustomPackageUpdateDeviceStateRepository` | Declares the conditional device-state finalization operation. | [CustomPackageUpdateDeviceStateRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageUpdateDeviceStateRepository.java) |
| `CustomPackageUpdateDeviceStateRepositoryImpl` | Implements the conditional MongoDB update for a package update device state. | [CustomPackageUpdateDeviceStateRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageUpdateDeviceStateRepositoryImpl.java) |
| `SoftwareActionAggregationRepositoryImpl` | Builds aggregation pipelines and maps MongoDB documents to action summaries. | [SoftwareActionAggregationRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/SoftwareActionAggregationRepositoryImpl.java) |

The aggregation implementation depends on domain documents and enums from the same library, including `SoftwareActionResult`, `SoftwareActionSummary`, `SoftwareActionStatus`, `SoftwareAction`, `SoftwareActionKind`, `SoftwareActionQueryFilter`, `ExecutionStatus`, and `PackageManagerType`.

## Architecture

```mermaid
flowchart TD
    RepositoryContract["Custom Package Update Device State Repository"] --> StateImplementation["Custom Package Update Device State Repository Implementation"]
    StateImplementation --> MongoTemplate["Spring MongoTemplate"]
    MongoTemplate --> PackageState["Package Update Device State Collection"]
    AggregationContract["Software Action Aggregation Repository Contract"] --> AggregationImplementation["Software Action Aggregation Repository Implementation"]
    AggregationImplementation --> ResultCollection["Software Action Result Collection"]
    AggregationImplementation --> ExecutionCollection["script_executions Collection"]
    AggregationImplementation --> SummaryModel["Software Action Summary"]
```

`CustomPackageUpdateDeviceStateRepositoryImpl` and `SoftwareActionAggregationRepositoryImpl` are Spring repositories using constructor-injected `MongoTemplate`. The first performs a targeted update. The second runs aggregation pipelines whose input collection is `SoftwareActionResult` and whose joined execution collection is `script_executions`.

## Device State Finalization

### Contract

`CustomPackageUpdateDeviceStateRepository` exposes:

`finishInProgress(String tenantId, String requestId, String machineId, SoftwareActionStatus status, String failedMessage)`

The method returns a boolean. A value of `true` means that a matching `IN_PROGRESS` state was modified. A value of `false` means that no matching state was changed, which includes cases where the record is absent or has already transitioned away from `IN_PROGRESS`.

### Conditional Write

The implementation matches all of the following fields:

- `tenantId`
- `requestId`
- `machineId`
- `status = IN_PROGRESS`

When the match succeeds, one update changes:

- `status` to the supplied `SoftwareActionStatus`
- `failedMessage` to the supplied message, including a null value when no message is supplied
- `updatedAt` to the current instant

The update uses `updateFirst` against `PackageUpdateDeviceState`. Because the old status is part of the query, the operation provides an atomic compare-and-set style transition: only the first caller that observes the state as `IN_PROGRESS` can finalize it.

```mermaid
flowchart TD
    Start["Finalize Device State"] --> Match["Match Tenant, Request, Machine, And IN_PROGRESS"]
    Match -->|"No matching document"| NoChange["Return false"]
    Match -->|"Matching document"| Update["Set Status, Failure Message, And Updated Time"]
    Update --> Changed["Return true"]
```

### Concurrency Semantics

The conditional status predicate prevents a late or duplicated result from overwriting a state that another worker has already finalized. Callers should treat `false` as an indication that the state transition was not owned by this invocation, not automatically as a database failure.

The method does not validate whether the supplied status is terminal, does not inspect execution history, and does not retry. Those policies belong to the calling service layer.

## Action Aggregation

`SoftwareActionAggregationRepositoryImpl` builds a reusable aggregation pipeline for action summaries. The pipeline starts with tenant and filter criteria, joins device-level execution records, reconciles counts and status, projects the summary shape, and excludes scheduled rows from normal result lists.

### Supported Operations

| Operation | Purpose |
| --- | --- |
| `findPage` | Returns a sorted, paginated list of `SoftwareActionSummary` values. |
| `count` | Counts action summaries matching the tenant, filters, and search text. |
| `facet` | Counts grouped values for a requested field after the common pipeline. |
| `findByExecutionId` | Finds one action summary by tenant and execution ID. |

The implementation maps aggregation documents into `SoftwareActionSummary` and converts persisted string values back into domain enums and Java time values.

### Common Pipeline

```mermaid
flowchart TD
    Input["Tenant And Query Inputs"] --> Match["Match Tenant, Filters, And Package Search"]
    Match --> Lookup["Lookup script_executions By Execution And Tenant"]
    Lookup --> Reconcile["Reconcile Device Counts And Action Status"]
    Reconcile --> Project["Project Software Action Summary Fields"]
    Project --> Exclude["Exclude SCHEDULED Rows"]
    Exclude --> Operation["Page, Count, Facet, Or Find One"]
```

#### Tenant Isolation

Every common pipeline begins with `tenantId`. The execution lookup also requires the joined execution record to have the same tenant ID as the source action. This prevents execution records from another tenant from contributing to counts or status.

#### Filters

`SoftwareActionQueryFilter` can filter by:

- actions
- kinds
- package-manager engines
- statuses

Action, kind, and engine enum values are converted to their names before being used in MongoDB criteria. Kind matching accepts either the explicit `kind` field or, for legacy records, an `action` value when `kind` is null.

#### Package Search

When search text is nonblank, the pipeline searches `packageName` with a case-insensitive regular expression. The search value is trimmed and passed through `Pattern.quote`, so user input is treated as literal text rather than as an arbitrary regular expression.

#### Scheduled Rows

The common pipeline removes rows whose reconciled status is `SCHEDULED`. A status filter containing only `SCHEDULED` therefore produces no normal action results. Scheduled records can still participate in the initial matching stages before being excluded.

## Joining Device Executions

The lookup joins the source action to the `script_executions` collection using both `executionId` and `tenantId`. It ignores execution records where `softwareAction` is null, then groups the matching device executions into one intermediate document.

The grouped values include:

- distinct responding machine IDs
- distinct waiting machine IDs
- an indicator that any execution is queued or running
- an indicator that any execution ended with a script error or failure
- the earliest device dispatch time
- the latest device finish time
- the number of execution leaves

```mermaid
flowchart LR
    Action["Software Action Result"] -->|"executionId And tenantId"| Lookup["MongoDB Lookup"]
    Executions["script_executions"] --> Lookup
    Lookup --> Group["Group Device Execution Facts"]
    Group --> Responded["Responded Machines"]
    Group --> Waiting["Waiting Machines"]
    Group --> Progress["In Progress Indicator"]
    Group --> Failed["Failure Indicator"]
    Group --> Times["First Dispatch And Last Finish"]
```

A machine ID is collected only when the corresponding condition is true. The resulting arrays may contain null placeholders for nonmatching records; `machineCount` removes null values and counts the remaining distinct IDs.

## Status Reconciliation

When at least one execution leaf exists, the implementation derives the action status using this precedence:

1. `WAITING` when at least one device is running and marked as waiting.
2. `IN_PROGRESS` when there is no waiting device but at least one device is queued or running.
3. `FAILED` when there is no waiting or in-progress device but at least one device has `SCRIPT_ERROR` or `FAILED` status.
4. `COMPLETED` when execution leaves exist and none of the preceding conditions apply.
5. The stored action status when no execution leaves exist.

This precedence deliberately lets a waiting device keep the entire action in `WAITING`, even if other devices have completed or failed. A queued or running execution similarly keeps the action in progress until no such execution remains.

```mermaid
flowchart TD
    Leaves["Execution Leaves Exist?"] -->|"No"| Stored["Use Stored Action Status"]
    Leaves -->|"Yes"| Waiting["Any Waiting Device?"]
    Waiting -->|"Yes"| WaitingStatus["WAITING"]
    Waiting -->|"No"| Active["Any Queued Or Running Device?"]
    Active -->|"Yes"| ActiveStatus["IN_PROGRESS"]
    Active -->|"No"| Error["Any Script Error Or Failure?"]
    Error -->|"Yes"| FailedStatus["FAILED"]
    Error -->|"No"| Completed["COMPLETED"]
```

### Counts and Times

When execution leaves exist:

- `respondedMachineCount` is the number of distinct machines with terminal execution statuses: `SUCCESS`, `SCRIPT_ERROR`, or `FAILED`.
- `waitingMachineCount` is the number of distinct machines with a running execution whose `waiting` flag is true.
- `finishedAt` is the latest execution `finishedAt` when the reconciled action status is `COMPLETED` or `FAILED`.
- `dispatchedAt` keeps the action's stored value when present, otherwise it falls back to the earliest device execution dispatch time.

When no execution leaves exist, response and waiting counts are zero and the stored action fields remain authoritative. The implementation also intentionally avoids setting a completion time unless the action status is in the finished set.

## Paging, Sorting, And Faceting

### Paging

`findPage` validates the requested sort field before constructing the pipeline. It applies sorting, a nonnegative skip value, and the requested limit. Results receive deterministic tie breakers using `dispatchedAt` and ascending `executionId`.

Supported sort fields are:

| Requested field | Sort keys |
| --- | --- |
| `dispatchedAt` | `dispatchedAt` |
| `status` | Computed `statusRank` |
| `packageName` | `packageName` |
| `totalMachineCount` | `totalMachineCount` |
| `respondedMachineCount` | `respondedMachineCount`, then `totalMachineCount` |

Status sorting uses `SoftwareActionStatus.SORT_ORDER`. The implementation computes the index of each status in that order and sorts by the resulting `statusRank`.

An unknown sort field raises `IllegalArgumentException` rather than silently selecting a default order. The direction applies to the requested sort keys and the dispatch-time tie breaker, while `executionId` remains ascending for stable ordering.

### Counting

`count` appends a MongoDB `$count` stage after the common pipeline. It returns zero when no aggregation document is produced.

### Facets

`facet` groups by the requested field and counts documents in each group. Null group IDs are omitted from the returned `Map<String, Integer>`. The field name is appended to a MongoDB expression, so callers should provide only approved field names appropriate for the query surface.

### Direct Lookup

`findByExecutionId` matches by both tenant and execution ID, performs the lookup and reconciliation stages, and returns the first mapped summary. It does not apply the normal scheduled-row exclusion or status-filter stages used by the common list pipeline, which allows direct retrieval of a scheduled action when its execution ID is known.

## Summary Shape

The projected and mapped summary includes:

- `executionId`
- `packageManager`
- `packageName`
- `version`
- `action`
- `kind`, falling back to `action` when the stored kind is null
- `status`
- `totalMachineCount`
- `respondedMachineCount`
- `waitingMachineCount`
- `dispatchedAt`
- `finishedAt`
- `initiatedBy`
- `bundleId`
- `scheduleId`

The result is a read model. It does not persist the reconciled status or counts back to the source action document.

## End-To-End Processing Flow

```mermaid
sequenceDiagram
    participant Caller as Package Management Caller
    participant Repo as Aggregation Repository
    participant Mongo as MongoDB
    participant Mapper as Summary Mapper
    Caller->>Repo: Request page, count, facet, or direct lookup
    Repo->>Mongo: Match tenant and query criteria
    Mongo-->>Repo: Action records
    Repo->>Mongo: Lookup matching script executions
    Mongo-->>Repo: Aggregated execution facts
    Repo->>Repo: Reconcile status, counts, and timestamps
    Repo->>Mapper: Map projected documents
    Mapper-->>Caller: Software action summaries or aggregate result
```

For device-level completion, the flow is separate:

```mermaid
sequenceDiagram
    participant Worker as Completion Worker
    participant StateRepo as Device State Repository
    participant Mongo as MongoDB
    Worker->>StateRepo: finishInProgress tenant, request, machine, status
    StateRepo->>Mongo: Conditional update where status is IN_PROGRESS
    alt State is still in progress
        Mongo-->>StateRepo: Modified document count is positive
        StateRepo-->>Worker: true
    else State already changed or missing
        Mongo-->>StateRepo: No document modified
        StateRepo-->>Worker: false
    end
```

## Operational Considerations

### Idempotency

Device-state finalization is guarded by the previous status and is therefore safe against repeated completion notifications. Action aggregation is read-only and can be rerun without changing persisted state.

### Data Consistency

Action summaries are calculated from the current action and execution collections at query time. Counts and status can change as device execution records arrive. Consumers should treat summaries as a current projection rather than as an immutable event history.

### Legacy Data Compatibility

The kind filter and projection support records where `kind` is absent by falling back to `action`. Dispatch time also supports records where the action-level timestamp was not populated before device execution began.

### Failure Interpretation

The aggregation considers both `SCRIPT_ERROR` and `FAILED` unsuccessful execution statuses. A failed device does not necessarily make the action failed if another device is still waiting or in progress, because waiting and active states have higher precedence.

### Indexing And Query Performance

The implementation relies on tenant-scoped matching, execution ID joins, status filtering, search by package name, sorting, and pagination. Deployments should ensure that the MongoDB collections and indexes used by the surrounding OpenFrame OSS Library are present and sized for the expected number of action and execution records. Index definitions are not part of the supplied module components, so this document does not prescribe an index shape.

## Responsibilities Outside This Module

The module does not define:

- package-manager command execution
- package update scheduling or eligibility rules
- device command dispatch
- API controller routes
- message publication or subscription
- package catalog management
- tenant authentication or authorization

Those responsibilities belong to the surrounding OpenFrame services and library modules. This module should be viewed as the persistence boundary for device-state finalization and the query boundary for package action rollups.

## Key Invariants

1. A device state can be finalized only while its persisted status is `IN_PROGRESS`.
2. A state-finalization result of `false` means no matching state was modified.
3. Every action and execution lookup is tenant-scoped.
4. Waiting device executions take precedence over in-progress, failed, and completed action states.
5. Queued or running executions take precedence over failure and completion.
6. Terminal device executions contribute to the responded-machine count.
7. Scheduled rows are excluded from normal list, count, and facet pipelines.
8. Unknown paging sort fields fail explicitly.
9. Aggregation computes summaries without writing reconciled values back to the source action record.
