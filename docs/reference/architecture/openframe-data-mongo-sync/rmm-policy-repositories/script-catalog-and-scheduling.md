# Script Catalog And Scheduling

The Script Catalog And Scheduling module provides the MongoDB data-access layer for tenant-scoped RMM scripts and scheduled script executions. It is implemented by the OpenFrame OSS Library and consumed by the OpenFrame tenant service at version `7.0.11` through the `openframe-data-mongo-sync` artifact.

The module contains two complementary repository pairs:

- `CustomScriptRepository` and `CustomScriptRepositoryImpl` query the reusable script catalog.
- `CustomScriptScheduleRepository` and `CustomScriptScheduleRepositoryImpl` query schedules that assign scripts to devices.

Both repository implementations use Spring Data MongoDB's `MongoTemplate` for filtering, counting, aggregation, sorting, and cursor-based pagination. Every list and count operation is tenant-scoped, and soft-deleted records are hidden unless a caller explicitly requests statuses.

## Module Position

The module belongs to the RMM policy repository area of `openframe-data-mongo-sync`. It sits alongside script execution history, package auto-update policies, and package update rollups. The catalog stores script definitions, while the scheduling repository stores recurring or trigger-based assignments that run those scripts for devices.

The implementation source is maintained in the OpenFrame OSS Library:

- [`CustomScriptRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptRepository.java)
- [`CustomScriptRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptRepositoryImpl.java)
- [`CustomScriptScheduleRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptScheduleRepository.java)
- [`CustomScriptScheduleRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/CustomScriptScheduleRepositoryImpl.java)

## Architecture Overview

```mermaid
flowchart LR
    Caller["RMM Service Or API Caller"] --> ScriptRepo["Custom Script Repository"]
    Caller --> ScheduleRepo["Custom Script Schedule Repository"]
    ScriptRepo --> ScriptImpl["Custom Script Repository Implementation"]
    ScheduleRepo --> ScheduleImpl["Custom Script Schedule Repository Implementation"]
    ScriptImpl --> Mongo["MongoTemplate"]
    ScheduleImpl --> Mongo
    Mongo --> Scripts["Scripts Collection"]
    Mongo --> Schedules["Script Schedules Collection"]
    Mongo --> Tags["Tag Assignments Collection"]
    Mongo --> Assignments["Schedule Machine Assignments Collection"]
```

The interfaces define the query contract used by higher layers. The implementations contain the MongoDB-specific behavior, including criteria construction, aggregation pipelines, cursor validation, and conversion of aggregation documents back to domain objects.

## Repository Responsibilities

### Script Catalog Repository

The script repository exposes operations for:

- Fetching one page of scripts for a tenant.
- Applying status, shell, platform, tag, author, and name-search filters.
- Counting all matching scripts independently of pagination.
- Returning facet counts for shell, supported platform, and author filters.
- Creating keyset cursors from returned script rows.
- Validating supported sort fields and supplying the default sort field.

The catalog excludes managed system and software scripts through a type shield. This keeps the custom-script view focused on scripts that users can manage through the catalog.

### Script Schedule Repository

The schedule repository exposes operations for:

- Fetching one page of schedules for a tenant.
- Applying status, platform, author, start-time range, and name-search filters.
- Counting all matching schedules independently of pagination.
- Returning facet counts for supported platform and author filters.
- Encoding a row into a raw cursor value for the active sort.
- Validating supported sort fields and supplying the default sort field.

Schedule queries additionally support sorting by computed device count and by start time with a special ordering for device-online schedules.

## Query Lifecycle

```mermaid
flowchart TD
    Request["List Request"] --> Tenant["Apply Tenant Scope"]
    Tenant --> Filters["Apply Filters And Search"]
    Filters --> SortChoice["Validate Sort Field"]
    SortChoice --> Cursor["Apply Keyset Cursor"]
    Cursor --> QueryMode{{"Computed Sort?"}}
    QueryMode -->|"No"| Find["Mongo Find Query"]
    QueryMode -->|"Yes"| Aggregate["Mongo Aggregation Pipeline"]
    Find --> Limit["Apply Limit"]
    Aggregate --> Limit
    Limit --> Response["Return Rows And Cursor Metadata"]
```

The caller normally requests one more row than the visible page size. That extra row indicates whether another page exists without requiring a separate existence query. The independent count operation provides the total number of rows matching the filters.

## Tenant Isolation And Visibility Rules

Both implementations begin with a required `tenantId` criterion. The tenant criterion is included in ordinary queries and in lookups used to calculate schedule device counts. This prevents records or assignments from another tenant from entering a result set.

Default visibility rules are consistent across the two repositories:

- A missing or empty status filter excludes `DELETED` records.
- An explicit status filter is honored as provided, including an explicit request for `DELETED` records.
- The script catalog additionally excludes `SYSTEM` and `SOFTWARE` script types.
- Legacy documents without a status remain visible because the default predicate is not-equal to `DELETED`.

## Script Catalog Filtering

The script catalog builds one shared base predicate for both page queries and counts. The predicate includes the following optional constraints:

| Filter | Stored Field | Matching Behavior |
| --- | --- | --- |
| Statuses | `status` | Matches any explicitly requested status; otherwise excludes deleted scripts. |
| Shells | `shell` | Matches any requested shell. |
| Supported platforms | `supportedPlatforms` | Matches scripts whose platform array contains any requested platform. |
| Tags | `tag_assignments` | Resolves requested tag IDs to script IDs for entity type `SCRIPT`. |
| Authors | `createdBy` | Matches any requested creator ID. |
| Search | `name` | Case-insensitive substring search with regex metacharacters escaped. |

A `null` tag list means no tag restriction. When a non-null tag list resolves to no script IDs, the repository applies an empty ID set and returns no scripts. Tag resolution is performed in the data layer, so tag filtering remains part of the same tenant-scoped catalog query contract.

## Schedule Filtering

The schedule repository builds a shared base predicate for page queries and counts:

| Filter | Stored Field | Matching Behavior |
| --- | --- | --- |
| Statuses | `status` | Matches explicitly requested statuses; otherwise excludes deleted schedules. |
| Supported platforms | `supportedPlatforms` | Matches any requested platform in the array. |
| Authors | `createdBy` | Matches any requested creator ID. |
| Start-time range | `startAt` | Applies inclusive lower and upper bounds. |
| Search | `name` | Case-insensitive substring search with regex metacharacters escaped. |

Device-online schedules have no `startAt`. Consequently, applying a start-time range naturally excludes those schedules because a null value cannot satisfy the requested time window.

## Keyset Pagination

### Script Pagination

Script pages use a keyset cursor rather than offset pagination. The cursor is based on the active sort:

- `_id` sorting uses the row ID alone.
- `name` sorting uses `(name, _id)`.
- `createdAt` sorting uses `(createdAt, _id)`.
- `updatedAt` sorting uses `(updatedAt, _id)`.

The ID is always the tie-breaker. This makes ordering deterministic when multiple scripts have the same name or timestamp. Forward and backward pagination reverse the scan direction and the comparison operator. A backward result is expected to be reversed by the caller for display order.

The repository accepts three cursor positions:

- `None` for the first page.
- A `KeysetCursor` containing the active sort and boundary values.
- A row ID, which is resolved to the complete row when the active sort requires another sort value.

A cursor with an invalid object ID, an incompatible sort, an unknown position type, or a missing boundary row raises `InvalidCursorException`.

### Schedule Pagination

Schedules also use compound keyset pagination. The supported sort fields are:

- `_id`
- `name`
- `startAt`
- `repeat`
- `deviceCount`

For ordinary sorts, the cursor is either the ID or `sortValue|id`. The rightmost separator is used when decoding, so a schedule name containing the separator can still be handled correctly.

Compound cursors are required for fields with repeated values, especially `repeat`. An ID-only cursor could skip or duplicate schedules when several rows share the same repeat interval.

Null values receive explicit handling. Ascending and descending scans account for MongoDB's null ordering so that null groups are neither skipped nor revisited.

## Specialized Schedule Sorts

### Device Count Sort

`deviceCount` is not stored directly on the schedule document. The repository uses an aggregation pipeline that:

1. Matches the tenant, filters, and search predicate.
2. Looks up assignments in `script_schedules_machines_assigned`.
3. Restricts the lookup to the same tenant and schedule ID.
4. Adds the array size as `deviceCount`.
5. Applies a compound cursor over `(deviceCount, _id)`.
6. Sorts and limits the results.

The resulting aggregation documents are converted back to `ScheduleScript` through the MongoDB converter.

### Start-Time Sort

Start-time sorting uses a computed trigger bucket. The `DEVICE_ONLINE` trigger is assigned to a separate bucket because it has no start time. The aggregation then sorts by:

1. Trigger bucket.
2. `startAt` within the bucket.
3. `_id` as the deterministic tie-breaker.

The cursor contains `bucket|milliseconds|id`; the milliseconds component is empty when the schedule has no start time. Cursor predicates handle transitions between buckets, null start times, equal timestamps, and equal timestamps with different IDs.

## Faceted Counts

Facets support filter dropdowns without applying the dropdown's own active value. This allows the interface to continue showing every switchable value while honoring the other filters.

The common facet pipeline is:

```text
match remaining filters -> optionally unwind array field -> group by field -> count
```

Script catalog facets:

- Shell counts grouped by `shell`.
- Platform counts after unwinding `supportedPlatforms`.
- Author counts grouped by `createdBy`.

Schedule facets:

- Platform counts after unwinding `supportedPlatforms`.
- Author counts grouped by `createdBy`.

Null facet values are omitted. For scripts, tag filtering and the managed-script shield remain active while the facet-specific field is removed from the predicate. For schedules, status, start-time, and the other non-facet filters remain active.

## Sort Allowlist

The repositories reject arbitrary sort fields by exposing an allowlist check. The default sort is `_id` for both catalog and schedule queries.

| Repository | Allowed Sort Fields |
| --- | --- |
| Script catalog | `_id`, `name`, `createdAt`, `updatedAt` |
| Script schedules | `_id`, `name`, `startAt`, `repeat`, `deviceCount` |

The implementation-level contract states that an unsupported field falls back to the default sort field. Higher layers should validate or normalize the requested field before constructing a cursor, because a cursor must use the same sort field and direction as the query that produced it.

## Data Flow Examples

### Script List Request

```mermaid
sequenceDiagram
    participant Caller as RMM Caller
    participant Repo as Script Repository
    participant Tags as Tag Assignments
    participant Mongo as MongoDB
    Caller->>Repo: Request tenant page with filters
    Repo->>Tags: Resolve SCRIPT tag assignments when tagIds are supplied
    Tags-->>Repo: Matching script IDs
    Repo->>Mongo: Find scripts with tenant, filters, cursor, sort, and limit
    Mongo-->>Repo: Script rows
    Repo-->>Caller: Page rows and keyset boundary
```

### Schedule List Request With Computed Device Count

```mermaid
sequenceDiagram
    participant Caller as RMM Caller
    participant Repo as Schedule Repository
    participant Mongo as MongoDB
    Caller->>Repo: Request schedules sorted by deviceCount
    Repo->>Mongo: Match tenant, filters, and search
    Repo->>Mongo: Lookup same-tenant machine assignments
    Mongo-->>Repo: Schedule rows with computed counts
    Repo->>Repo: Apply count and ID cursor ordering
    Repo-->>Caller: Page rows and encoded cursor
```

## Error Handling And Edge Cases

The implementations deliberately reject malformed pagination state rather than silently returning an inconsistent page. Invalid conditions include:

- A cursor that is not a valid MongoDB `ObjectId`.
- A cursor with missing separators or the wrong number of components.
- A cursor whose sort metadata does not match the requested sort.
- A row-ID cursor that cannot be resolved within the requested tenant.
- A schedule cursor containing an invalid numeric sort value.
- An unrecognized cursor position type.

Other important edge cases are handled explicitly:

- Blank searches do not add a name predicate.
- Search input is trimmed and regex-escaped before matching.
- Empty explicit filter collections are treated as no constraint, except for non-null tag lists, where an empty resolved ID set matches nothing.
- Null sort values are included in the correct position during keyset scans.
- Facets omit null grouping keys.
- The schedule device-count lookup counts only assignments belonging to the schedule's tenant.

## Operational Considerations

The module depends on MongoDB collections for scripts, schedules, tag assignments, and schedule-to-machine assignments. Query performance depends on indexes supporting tenant-scoped filtering, active sort fields, and the lookup keys used by schedule device-count aggregation.

The fetch-one-extra-row convention avoids a second pagination probe, while the separate count operation enables a UI to display a filtered total before all pages are loaded. Aggregation-backed sorts are more expensive than ordinary document queries because they compute values before sorting; they should be monitored separately from catalog queries.

## Extension Guidelines

When adding a catalog or schedule filter:

1. Add it to the shared base criteria used by both page and count operations.
2. Decide whether the filter should also apply to facets.
3. Exclude the facet's own field when calculating that field's options.
4. Include the filter in any aggregation path, not only the ordinary `find` path.
5. Define cursor encoding, decoding, null handling, and tie-breaking when adding a sort field.
6. Preserve tenant scope in every lookup and row-resolution query.
7. Keep the sort allowlist synchronized with cursor construction.

When adding a new repository method, retain the interface/implementation split: the interface describes the service-facing data contract, while MongoDB criteria and aggregation details remain in the implementation.

## Summary

Script Catalog And Scheduling is the tenant-safe persistence boundary for custom scripts and their schedules. It combines reusable filter predicates, deterministic keyset pagination, facet aggregation, soft-delete visibility, tag resolution, and computed schedule ordering. The OpenFrame tenant service receives these capabilities from the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, while the repository implementations remain responsible for translating the catalog and scheduling contracts into efficient MongoDB operations.
