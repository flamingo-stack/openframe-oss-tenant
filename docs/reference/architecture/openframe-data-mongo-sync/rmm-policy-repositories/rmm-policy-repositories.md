# Rmm Policy Repositories

## Purpose

The Rmm Policy Repositories module provides MongoDB persistence operations for remote monitoring and management (RMM) policies, scripts, scheduled script runs, package-update state, and software-action summaries. It is implemented in the OpenFrame OSS Library's synchronous MongoDB data layer and consumed by this repository through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact, version `7.0.11`.

The module is deliberately query-oriented. Its custom repositories use Spring Data MongoDB's `MongoTemplate` when derived repository methods are insufficient for bulk upserts, conditional state transitions, keyset pagination, cursor validation, faceted counts, and cross-collection aggregation.

## Module Location and Ownership

- **Logical module:** `rmm-policy-repositories`
- **Package:** `com.openframe.data.repository.rmm`
- **Source artifact:** `com.openframe.oss:openframe-data-mongo-sync:7.0.11`
- **Source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Persistence technology:** MongoDB through Spring Data `MongoTemplate`
- **Tenant boundary:** RMM queries include `tenantId` in their predicates, including cross-collection lookups and aggregations.

The source implementation is external to this repository. The links in this document point to the verified source files supplied for this module.

## Architecture Overview

The module has four cooperating persistence areas:

1. **Policy state** maintains package auto-update policies and per-device package-update state.
2. **Script catalog and execution history** stores scripts, schedule definitions, script executions, and schedule-run views.
3. **Software-action reporting** rolls up per-device execution leaves into tenant-scoped action summaries.
4. **Query infrastructure** provides stable sorting, cursor encoding, filter counts, facets, and aggregation-backed projections.

```mermaid
flowchart LR
    Services["RMM Services"] --> Repositories["RMM Policy Repositories"]
    Repositories --> Policy["Package Policy State"]
    Repositories --> Scripts["Scripts and Schedules"]
    Repositories --> Executions["Execution History"]
    Repositories --> Actions["Software Action Summaries"]
    Policy --> Mongo["MongoDB"]
    Scripts --> Mongo
    Executions --> Mongo
    Actions --> Mongo
    Executions --> DeviceLeaves["script_executions"]
    Actions --> DeviceLeaves
```

## Repository Components

### Package Auto-Update Policy Repository

The [`CustomPackageAutoUpdatePolicyRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageAutoUpdatePolicyRepository.java) contract and its [`CustomPackageAutoUpdatePolicyRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageAutoUpdatePolicyRepositoryImpl.java) implementation manage package policies at machine scope.

- `enable` performs unordered bulk upserts for distinct machine IDs. The key is tenant, machine, package manager, and package name.
- `updateSettings` updates settings and audit metadata for enabled policies matching the tenant, software, package manager, package name, and selected machines.
- `disableBySoftwareId` disables every enabled policy linked to a software record.
- `disableOthersOfSoftware` disables conflicting enabled policies so a machine retains one policy per software/package combination.
- `findSoftwareIds` and `findEnabledSoftwareIds` provide distinct software identifiers for a tenant.
- Existing `lastVersion` values are preserved when settings are updated; enabling writes the template's version and applies insert-only creation metadata.

The implementation returns early for an empty enable/update target and records `updatedAt` and `updatedBy` for mutations.

### Package Update Device State Repository

The [`CustomPackageUpdateDeviceStateRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageUpdateDeviceStateRepository.java) and [`CustomPackageUpdateDeviceStateRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomPackageUpdateDeviceStateRepositoryImpl.java) implement an atomic completion transition.

`finishInProgress` matches tenant, request, machine, and `IN_PROGRESS` status. It changes the row to the supplied terminal status, stores an optional failure message, and returns `true` only when the conditional update modified a row. Repeated completion attempts therefore become harmless no-ops instead of overwriting a result that has already been finalized.

### Script Repository

The [`CustomScriptRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptRepository.java) and [`CustomScriptRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptRepositoryImpl.java) expose the tenant-scoped script catalog.

Supported behavior includes:

- Keyset pagination with `_id` or a compound `(sortField, _id)` position.
- Stable sorting by ID, name, creation time, or update time.
- Case-insensitive, escaped substring search on script name.
- Filtering by status, shell, supported platform, creator, and tag assignments.
- Default exclusion of soft-deleted scripts, while allowing explicit status filters for audit use cases.
- Facets for shells, supported platforms, and authors, with the active facet's own filter removed from its aggregation.
- Rejection of malformed or incompatible cursors through `InvalidCursorException`.

System and software-managed script types are excluded from the normal managed-script catalog.

### Script Schedule Repository

The [`CustomScriptScheduleRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptScheduleRepository.java) and [`CustomScriptScheduleRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptScheduleRepositoryImpl.java) persist and query scheduled scripts.

They support tenant-scoped search, status/platform/author filters, inclusive `startAt` ranges, count queries, and platform and author facets. Pagination uses compound keysets where needed so repeated values such as schedule repeat intervals do not cause skipped or duplicated rows.

Two sorts require aggregation pipelines:

- **Device count:** looks up schedule-machine assignments, computes the count, and applies a `(deviceCount, _id)` cursor.
- **Start time:** adds a trigger bucket so `DEVICE_ONLINE` schedules, which have no start time, have deterministic placement and cursor behavior.

Deleted schedules are hidden by default unless an explicit status filter is supplied.

### Script Execution Repository

The [`CustomScriptExecutionRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptExecutionRepository.java) and [`CustomScriptExecutionRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptExecutionRepositoryImpl.java) manage per-machine execution leaves.

Execution rows are created in `QUEUED` or `RUNNING` state from a `RunningExecutionRows` request. The repository also provides:

- Owner-scoped history for scripts, schedules, and software actions.
- Search across execution ID, machine ID, standard output, and standard error.
- Filtering by status, initiator, machine, source, test-run inclusion, and dispatch time.
- Facets for status, initiator, and machine.
- Primary-read lookups for machine/execution/script combinations.
- Cursor pagination over ID, dispatch time, finish time, or status-change time.
- Leaf status counts used to derive an aggregate settled status for a schedule fire.

Non-ID cursors encode the sort value and object ID. This tie-breaker makes pagination deterministic when multiple execution rows share the same timestamp.

### Schedule Script Execution Repository

The [`CustomScheduleScriptExecutionRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScheduleScriptExecutionRepository.java) and [`CustomScheduleScriptExecutionRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScheduleScriptExecutionRepositoryImpl.java) provide the schedule-runs view.

The repository queries schedule-header execution rows while aggregating the `script_executions` leaf collection for response progress. It supports status and dispatch-time filters, case-insensitive execution-ID search, counts, status/initiator facets, and forward/backward keyset pagination. The default order is newest-first by `_id`; dispatch-time sorting uses `dispatchedAt` plus `_id` as a tie-breaker.

`countRespondedDevicesByExecutionIds` counts distinct machines with at least one terminal leaf in one aggregation rather than issuing one query per execution. This avoids an N+1 query pattern for schedule-run progress indicators.

### Software Action Aggregation Repository

[`SoftwareActionAggregationRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/SoftwareActionAggregationRepositoryImpl.java) aggregates action results with their device-level execution leaves.

Its pipeline:

1. Matches action results by tenant, action kind, package manager, and package-name search.
2. Looks up matching `script_executions` rows using both execution ID and tenant ID.
3. Counts distinct responded and waiting machines and detects in-progress or unsuccessful leaves.
4. Reconciles the action status using waiting, in-progress, failed, and completed precedence.
5. Derives dispatch and finish timestamps from execution leaves when the action row lacks them.
6. Projects a compact `SoftwareActionSummary`.

The supported sort keys include dispatch time, status rank, package name, total machine count, and responded machine count. The repository also supports total counts, facets, and lookup by execution ID.

## Data Flow

```mermaid
sequenceDiagram
    participant Service as "RMM Service"
    participant Repo as "Repository"
    participant Mongo as "MongoDB"
    participant Leaves as "Execution Leaves"

    Service->>Repo: Request tenant-scoped policy or execution operation
    Repo->>Mongo: Build criteria, update, or aggregation
    Mongo-->>Repo: Rows, count, or summary
    Repo-->>Service: Domain documents or result map
    Service->>Repo: Request action progress
    Repo->>Leaves: Aggregate terminal and waiting device states
    Leaves-->>Repo: Distinct machine counts and status signals
    Repo-->>Service: Reconciled action summary
```

## Consistency and Safety Rules

### Tenant Isolation

Every list, count, update, and cross-collection lookup is tenant-scoped. This is especially important for action aggregation and schedule assignment lookups, where matching only on an execution or schedule identifier could cross tenant boundaries.

### Idempotent and Conditional Writes

Policy enablement uses upsert semantics, while package-update completion requires the current status to be `IN_PROGRESS`. These choices support retries without creating duplicate policy rows or changing a terminal result.

### Stable Keyset Pagination

List repositories use an allowlist of sortable fields. Non-ID sorts add `_id` as a deterministic tie-breaker, and cursor values are validated before they become MongoDB predicates. Callers should request one more row than the page size when they need to determine whether a next page exists.

### Facet Semantics

Facet aggregations apply all active filters except the field being faceted. This keeps alternative values visible in filter controls while preserving tenant, status, date, search, and unrelated filter constraints.

### Aggregation over Leaf State

Schedule and software-action summaries are derived from per-device execution leaves. Terminal states represent a response, waiting states remain visible as incomplete, and unsuccessful terminal states take precedence when reconciling an aggregate action status.

## Integration and Dependency Context

This module is part of the `openframe-data-mongo-sync` library consumed by OpenFrame services. The current repository pins that library at version `7.0.11`. The module writes and reads RMM documents used by API, client, management, stream, and test-service layers, but the repository graph does not establish a recorded downstream consumer for this service artifact; absence should not be interpreted as proof that no runtime deployment consumes it.

The surrounding deployment publishes OpenFrame service images and configures MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS. Those deployment relationships are outside this repository module's persistence contract; this document therefore describes only the verified RMM repository behavior and its MongoDB interactions.

## Operational Considerations

- Preserve the tenant predicates when extending queries or aggregation `$lookup` stages.
- Add a cursor tie-breaker whenever a new sortable field is introduced.
- Keep cursor encoding and parsing symmetric, including null sort values.
- Prefer one aggregation over per-row follow-up queries for progress and facet data.
- Treat `InvalidCursorException` as a client-visible invalid-pagination request rather than silently falling back to the first page.
- Preserve mutation audit fields such as `updatedBy`, `updatedAt`, `createdBy`, and `createdAt` when adding policy writes.
- Review MongoDB indexes alongside any new tenant, status, execution, schedule, or machine predicate.

## Summary

Rmm Policy Repositories is the persistence boundary for OpenFrame's RMM policy and automation workflows. It combines tenant-safe MongoDB writes, conditional state transitions, cursor-based list queries, facets, and cross-collection rollups. The implementation is supplied by the OpenFrame OSS Library and assembled into this service through the pinned synchronous MongoDB data artifact.