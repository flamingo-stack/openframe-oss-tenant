# Timetracking Repositories

## Purpose

The Timetracking Repositories module provides the tenant-aware MongoDB persistence boundary for time-entry records. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library and consumed by this repository at version `7.0.11`.

The module has two cooperating components:

- `CustomTimeEntryRepository` defines the query, pagination, counting, and time-based aggregation contract.
- `CustomTimeEntryRepositoryImpl` implements that contract with `TenantAwareMongoTemplate`, MongoDB criteria, and aggregation pipelines.

Source files:

- [`CustomTimeEntryRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepository.java)
- [`CustomTimeEntryRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepositoryImpl.java)

## Module Scope

Timetracking Repositories is a data-access module rather than an HTTP or messaging endpoint. It operates on `TimeEntry` documents and accepts filter and cursor abstractions from the surrounding OpenFrame data layer:

- `TimeEntryQueryFilter` describes user, ticket, organization, source, date-range, search, and state filters.
- `TimeEntryStateFilter` distinguishes active entries from completed entries.
- `CursorPosition` and `KeysetCursor` support stable, cursor-based pagination.
- `TenantAwareMongoTemplate` and `TenantAwareRepositorySupport` apply tenant isolation to repository operations.

The implementation is enabled only when `openframe.tenant-isolation.enabled` is `true`. This conditional activation prevents the custom implementation from being used outside the tenant-isolated persistence mode.

## Architecture Overview

```mermaid
flowchart LR
    Consumer["Time Tracking Consumer"] --> Contract["Custom Time Entry Repository"]
    Contract --> Implementation["Custom Time Entry Repository Implementation"]
    Implementation --> Filters["Query Filters and Cursor Types"]
    Implementation --> TenantTemplate["Tenant Aware Mongo Template"]
    TenantTemplate --> MongoDB[("MongoDB Time Entry Documents")]
    Implementation --> QueryResults["Paged Rows and Aggregates"]
```

The interface keeps consumers independent from MongoDB query construction. The implementation combines caller-supplied filters with tenant criteria, executes ordinary queries for row retrieval, and uses aggregation pipelines for statistics and date-aware ordering.

## Repository Contract

`CustomTimeEntryRepository` exposes four functional areas.

### Query Construction

`buildTimeEntryQuery(TimeEntryQueryFilter filter)` converts a filter object into a MongoDB `Query`. It supports:

- Inclusion filters for user IDs, ticket IDs, organization IDs, and sources.
- An inclusive `startedAt` lower bound and an exclusive `startedAt` upper bound.
- Case-insensitive search over notes and ticket title.
- Numeric ticket-number matching when the search value can be parsed as an integer.
- Active entries, represented by a null `endedAt` value.
- Completed entries, represented by a non-null `endedAt` value.

A null filter produces an empty query, allowing the implementation to perform an unfiltered tenant-scoped lookup.

### Cursor-Based Retrieval

`findTimeEntriesWithCursor(...)` retrieves a bounded page of `TimeEntry` records. The method accepts:

- A base MongoDB query.
- A cursor position.
- A direction flag for forward or backward paging.
- A page limit.
- A requested sort field and sort direction.

The implementation uses keyset pagination rather than offset pagination. Every sort includes `_id` as a deterministic tie-breaker, preventing duplicate or skipped rows when multiple entries share the same primary sort value.

`keysetCursor(...)` converts a returned entry into the cursor needed for the next request. Cursor validation rejects malformed object IDs, incompatible sort metadata, and invalid date cursor values with `InvalidCursorException`.

### Counts And Duration Statistics

The contract provides:

- `countTimeEntries(Query query)` for tenant-scoped row counts.
- `sumDurationSeconds(...)` for total duration of completed entries.
- `countCompletedEntries(...)` for completed-entry counts.
- `countDistinctActiveDays(...)` for the number of calendar days represented by completed entries.
- `sumDurationSecondsByTicketIds(...)` for completed-duration totals grouped by ticket ID.

Statistics can be constrained by user IDs, organization IDs, and a half-open time interval from `startedAt`, where `from` is inclusive and `to` is exclusive. Empty user or organization lists mean that dimension is not filtered.

### Sort Metadata

`isSortableField(String field)` validates requested sorting against the implementation's allowlist. The supported fields are:

- `_id`
- `date`
- `startedAt`
- `endedAt`
- `durationSeconds`
- `createdAt`
- `updatedAt`

`getDefaultSortField()` returns `date`.

## Query And Filter Flow

```mermaid
flowchart TD
    Start["Time Entry Request"] --> Filter["Read Time Entry Query Filter"]
    Filter --> Identity["Apply User, Ticket, Organization, and Source Filters"]
    Identity --> Range["Apply Started At Range"]
    Range --> Search["Apply Notes, Title, or Ticket Number Search"]
    Search --> State["Apply Active or Completed State"]
    State --> Tenant["Combine With Tenant Criteria"]
    Tenant --> MongoQuery["Execute MongoDB Query"]
    MongoQuery --> Page["Apply Sort, Cursor Bound, and Limit"]
    Page --> Response["Return Time Entry Page"]
```

The filter builder itself creates the caller's query criteria. Tenant isolation is supplied by the repository support and tenant-aware template layer when the query is executed. This separation lets the module reuse the same filtering rules while retaining the tenant boundary at the persistence layer.

## Date Sorting And Keyset Pagination

The default `date` sort has special behavior. Instead of sorting directly by the raw `startedAt` instant, the implementation derives a UTC calendar-day key named `_workDay`. Date-sorted rows are ordered by:

1. `_workDay`.
2. `createdAt`.
3. `_id`.

This groups entries by the calendar day of `startedAt`. The cursor stores the day key and creation timestamp together with the document ID. For descending retrieval, the next page moves toward earlier days; for ascending retrieval, it moves toward later days.

Other sortable fields use a two-part ordering of the requested field followed by `_id`. Null values and duration values receive dedicated cursor handling so comparisons remain valid across pages.

```mermaid
flowchart LR
    Entry["Time Entry"] --> DateKey["UTC Started At Day Key"]
    DateKey --> Created["Created At Tie Breaker"]
    Created --> EntryId["MongoDB ID Tie Breaker"]
    EntryId --> Cursor["Keyset Cursor"]
    Cursor --> NextPage["Next Page Boundary"]
```

The implementation also accepts legacy or alternate cursor positions:

- No cursor starts at the beginning of the requested ordering.
- A `KeysetCursor` is checked against the requested sort field and direction.
- A row-ID cursor loads the referenced entry when a compound sort requires its other sort values.
- An unrecognised cursor is interpreted as an older date cursor only when the requested sort is `date`.

## Statistics And Aggregations

### Completed Duration

`sumDurationSeconds(...)` matches completed entries, optional user and organization filters, and the requested `startedAt` interval. It groups all matching documents and sums `durationSeconds`. No matching aggregate produces `0`.

### Completed Entry Count

`countCompletedEntries(...)` uses the same completed-entry and scope criteria and counts matching documents.

### Distinct Active Days

`countDistinctActiveDays(...)` derives a UTC day key from `startedAt`, groups entries by that key, and counts the resulting day groups. The method is intended to measure activity across calendar days rather than the number of rows.

### Duration By Ticket

`sumDurationSecondsByTicketIds(...)` initializes every requested ticket ID to zero, then aggregates completed entries by `ticketId`. This preserves zero-valued results for requested tickets with no completed time entries and returns positive totals for tickets with matching records.

## Data And Tenant Boundaries

The implementation extends `TenantAwareRepositorySupport` and receives a `TenantAwareMongoTemplate`. Repository operations therefore participate in the OpenFrame tenant-isolation model rather than querying the `TimeEntry` collection as a global data set.

The statistics match criteria always begin with tenant criteria and completed-entry criteria. Row queries use the caller's filter and are executed through the tenant-aware persistence infrastructure. Consumers should therefore pass only business filters and should not attempt to reproduce tenant predicates themselves.

## Error Handling And Validation

The implementation protects pagination consistency through validation at cursor boundaries:

- Invalid MongoDB object IDs produce `InvalidCursorException`.
- A keyset cursor must match the requested sort field and direction.
- Date cursors must contain a valid `YYYY-MM-DD` day key and a numeric creation timestamp.
- Duration cursor values must parse as numbers.
- A row-ID cursor for a non-ID sort loads the referenced row; a missing row is invalid.
- Unsupported sort fields can be rejected through `isSortableField(...)` before retrieval.

These checks are important because a cursor is not merely a position token. It encodes the ordering assumptions used to construct the next MongoDB predicate.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `CustomTimeEntryRepository` | Defines the stable persistence contract for filtering, paging, sorting, counting, and duration statistics. |
| `CustomTimeEntryRepositoryImpl` | Builds MongoDB criteria, applies cursor predicates, performs date-aware aggregation, and delegates execution to the tenant-aware template. |
| `TimeEntryQueryFilter` | Carries optional row-query filters and the active/completed state. |
| `CursorPosition` | Represents the starting position for a page request. |
| `KeysetCursor` | Encodes sort metadata and the last row's values for keyset pagination. |
| `TenantAwareRepositorySupport` | Supplies shared tenant-aware repository behavior and criteria support. |
| `TenantAwareMongoTemplate` | Executes tenant-aware MongoDB queries and aggregations. |

The last five types are dependencies supplied by the broader OpenFrame data and core modules; their implementation is not part of this module's two-component source set.

## Operational Considerations

- Use half-open time ranges when querying statistics: include `from` and exclude `to`.
- Validate a requested sort field with `isSortableField(...)` before constructing a page request.
- Preserve the returned cursor's sort field and direction when requesting the next page.
- Treat `date` sorting as a calendar-day ordering, not a raw timestamp ordering.
- Keep tenant isolation enabled when this implementation is expected to be active.
- Expect empty aggregate results to be represented as zero totals rather than null values.

## Dependency And Delivery Context

Timetracking Repositories is part of the `openframe-data-mongo-sync` library consumed by OpenFrame OSS Tenant. The tenant repository consumes the OpenFrame OSS Library MongoDB synchronization artifact at version `7.0.11`; the source links above point to the exact library revision represented by the provided components.

The module does not publish a separate endpoint or deployment unit. Its behavior is assembled into services that use the shared MongoDB data layer. Runtime connectivity and service-level deployment are configured by the consuming OpenFrame OSS Tenant services and manifests, not by these repository classes.
