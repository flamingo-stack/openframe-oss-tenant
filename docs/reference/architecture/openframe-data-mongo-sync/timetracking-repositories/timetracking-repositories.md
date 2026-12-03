# Timetracking Repositories

## Overview

The Timetracking Repositories module provides the MongoDB persistence boundary for tenant-scoped `TimeEntry` records. It is implemented by the OpenFrame OSS Library and consumed by this service through the `openframe-data-mongo-sync` artifact. The module centralizes query construction, cursor-based pagination, aggregate reporting, sorting rules, and tenant isolation for time-tracking data.

The module contains two core components:

- [`CustomTimeEntryRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepository.java) defines the persistence contract.
- [`CustomTimeEntryRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepositoryImpl.java) implements that contract with Spring Data MongoDB queries and aggregations.

The implementation is available when `openframe.tenant-isolation.enabled` is set to `true`. It extends `TenantAwareRepositorySupport`, so every operation is intended to remain within the active tenant boundary.

## Position in the System

The Timetracking Repositories module sits below service and API layers. Callers provide filters, cursor positions, sort options, and reporting scopes; the repository translates them into MongoDB queries or aggregation pipelines and returns domain records or summary values.

```mermaid
flowchart LR
    ApiLayer["API and Service Layers"] --> RepositoryContract["CustomTimeEntryRepository"]
    RepositoryContract --> RepositoryImpl["CustomTimeEntryRepositoryImpl"]
    RepositoryImpl --> TenantSupport["TenantAwareRepositorySupport"]
    TenantSupport --> MongoTemplate["TenantAwareMongoTemplate"]
    MongoTemplate --> MongoDB["MongoDB TimeEntry Collection"]
    RepositoryImpl --> QueryFilter["TimeEntryQueryFilter"]
    RepositoryImpl --> CursorTypes["CursorPosition and KeysetCursor"]
```

The module is part of the `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11`, which is an upstream dependency of OpenFrame OSS Tenant. The repository code is assembled into the running service rather than duplicated in this repository.

## Responsibilities

### Query Construction

`buildTimeEntryQuery` converts a `TimeEntryQueryFilter` into a Spring Data `Query`. It supports the following criteria:

- User identifiers through `userId`.
- Ticket identifiers through `ticketId`.
- Organization identifiers through `organizationId`.
- Entry sources through `source`.
- An inclusive lower and exclusive upper `startedAt` range.
- Active entries where `endedAt` is null.
- Completed entries where `endedAt` is not null.
- Case-insensitive search over notes and ticket titles.
- Numeric ticket-number matching when the search term parses as an integer.

Null filters produce an unfiltered query object. Empty collection filters are ignored, which preserves the distinction between no restriction and a non-empty inclusion list.

### Tenant Isolation

The implementation is conditional on the tenant-isolation property and inherits tenant criteria support from `TenantAwareRepositorySupport`. Date-sorted reads explicitly add tenant criteria to the aggregation pipeline. Statistics and ticket-duration aggregation also begin with tenant criteria before applying their additional filters.

This design keeps tenant scoping in the persistence layer instead of requiring every caller to add a tenant predicate manually.

### Cursor-Based Pagination

`findTimeEntriesWithCursor` supports forward and backward paging using `CursorPosition` and `KeysetCursor`. The requested sort direction is combined with the paging direction to determine the MongoDB fetch direction. This allows the repository to retrieve the correct adjacent page without offset-based pagination.

Supported sort fields are:

- `_id`
- `date`
- `startedAt`
- `endedAt`
- `durationSeconds`
- `createdAt`
- `updatedAt`

The default sort field is `date`. Every non-date sort adds `_id` as a deterministic tie-breaker. Invalid sort fields can be rejected by callers through `isSortableField` before a query is executed.

### Date Group Sorting

The `date` sort is a compound ordering rather than a direct field sort. The implementation derives `_workDay` from `startedAt` using the UTC calendar day and orders by:

1. `_workDay`.
2. `createdAt`.
3. `_id`.

This keeps entries grouped by the day on which work started. It also gives manually added and backdated entries stable positions within their day group.

```mermaid
flowchart TD
    Request["Page request"] --> ValidateSort["Validate sort field"]
    ValidateSort --> ResolveCursor["Resolve cursor anchor"]
    ResolveCursor --> DateCheck{"Sort by date?"}
    DateCheck -->|"Yes"| DatePipeline["Aggregate by UTC work day"]
    DateCheck -->|"No"| StandardQuery["Build query with sort and ID tie-break"]
    DatePipeline --> ApplyBound["Apply keyset bound"]
    StandardQuery --> ApplyBound
    ApplyBound --> Limit["Apply page limit"]
    Limit --> Results["Return TimeEntry page"]
```

### Cursor Validation and Compatibility

The implementation accepts several cursor forms:

- No cursor, which starts at the beginning of the requested ordering.
- A `KeysetCursor`, which must match the requested sort field and direction.
- A row-ID cursor, which is resolved to the corresponding `TimeEntry` before the keyset is built.
- An older encoded date cursor, which is accepted only for date sorting.

Malformed object identifiers, missing cursor rows, incompatible sort metadata, malformed date keys, and invalid numeric duration values result in `InvalidCursorException`. This prevents silently returning an incorrectly positioned page.

For nullable sort fields, the keyset predicates explicitly account for null groups. For date sorting, the cursor stores the day key, creation timestamp, and record identifier so equal-day and equal-creation-time records remain ordered consistently.

## Reporting and Aggregation

The repository exposes four reporting operations in addition to ordinary reads.

### Total Duration

`sumDurationSeconds` sums `durationSeconds` for completed entries. It can scope the calculation by user identifiers, organization identifiers, and a half-open `startedAt` interval. Missing aggregate results return `0`.

### Completed Entry Count

`countCompletedEntries` counts entries whose `endedAt` is not null, using the same optional user, organization, and time-range scope as total duration.

### Distinct Active Days

`countDistinctActiveDays` filters completed entries, converts `startedAt` to a UTC day key in `YYYY-MM-DD` form, groups by that key, and returns the number of distinct active days.

### Duration by Ticket

`sumDurationSecondsByTicketIds` initializes every requested ticket identifier to zero, then aggregates completed entries by `ticketId`. This means callers receive a zero value for requested tickets with no matching completed time entries. An empty or null ticket list returns an empty map without querying MongoDB.

```mermaid
flowchart LR
    Scope["Tenant and reporting scope"] --> Match["Match completed TimeEntry records"]
    Match --> Duration["Sum duration seconds"]
    Match --> Count["Count completed entries"]
    Match --> Days["Group UTC start dates"]
    Match --> Tickets["Group by ticket identifier"]
    Duration --> Summary["Reporting results"]
    Count --> Summary
    Days --> Summary
    Tickets --> Summary
```

## Contract Reference

The repository contract exposes these operations:

| Operation | Purpose | Result |
| --- | --- | --- |
| `buildTimeEntryQuery` | Translate a domain filter into a MongoDB query | `Query` |
| `findTimeEntriesWithCursor` | Read a page using keyset pagination | List of `TimeEntry` records |
| `keysetCursor` | Create a cursor from a returned record | `KeysetCursor` |
| `countTimeEntries` | Count records matching a query | `long` |
| `sumDurationSeconds` | Sum completed durations by optional scope | `long` |
| `countCompletedEntries` | Count completed records by optional scope | `long` |
| `countDistinctActiveDays` | Count distinct UTC work days | `long` |
| `sumDurationSecondsByTicketIds` | Sum completed duration per ticket | Map of ticket ID to seconds |
| `isSortableField` | Check whether a requested field is supported | `boolean` |
| `getDefaultSortField` | Return the default ordering field | `String` |

## Data and Query Semantics

The implementation uses these `TimeEntry` fields directly:

- Identity and relationships: `_id`, `userId`, `ticketId`, and `organizationId`.
- Work state and timing: `startedAt`, `endedAt`, `durationSeconds`, and `date`.
- Searchable ticket context: `notes`, `ticketNumber`, and `ticketTitle`.
- Ordering metadata: `createdAt` and `updatedAt`.
- Origin metadata: `source`.

Time ranges use `startedAt >= from` and `startedAt < to` when bounds are present. Reporting methods additionally require a completed entry. The API therefore treats the upper bound as exclusive and does not include active entries in duration, completed-count, or active-day statistics.

## Operational Considerations

### Configuration

The repository implementation is activated only when tenant isolation is enabled:

```yaml
openframe:
  tenant-isolation:
    enabled: true
```

The MongoDB template supplied to the implementation must be tenant-aware. The implementation does not provide a fallback non-tenant repository in this module.

### Pagination Stability

Consumers should use the sort field and direction returned or expected by the API consistently when reusing a cursor. A cursor is tied to both ordering metadata and a record identifier. Changing the sort field or direction between requests can cause an invalid cursor or an incorrectly interpreted position.

The date ordering uses UTC when deriving work-day keys. Consumers presenting local-calendar summaries should account for that boundary choice rather than assuming the repository groups by the caller's local timezone.

### Query Performance

The most selective filters should be applied before paging or aggregation. Deployments should evaluate indexes for tenant identity, `startedAt`, `endedAt`, `ticketId`, and the supported sort fields against the actual collection size and query workload. Date sorting requires an aggregation stage that derives `_workDay`, so it should be monitored separately from ordinary field sorting.

## Failure Modes

- A malformed or incompatible cursor raises `InvalidCursorException` rather than returning an arbitrary page.
- A row-ID cursor referring to a missing record cannot be converted into a keyset cursor and is rejected.
- A non-numeric ticket search term simply omits numeric ticket-number matching while still searching notes and ticket titles.
- Empty user or organization scopes mean no additional filter for the corresponding dimension, subject to tenant isolation.
- Empty ticket input for per-ticket aggregation returns an empty result immediately.
- Missing aggregate output is normalized to zero for scalar statistics.

## Source Components

The implementation is supplied by the OpenFrame OSS Library. Refer to the verified source files for the authoritative contract and behavior:

- [`CustomTimeEntryRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepository.java)
- [`CustomTimeEntryRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepositoryImpl.java)
