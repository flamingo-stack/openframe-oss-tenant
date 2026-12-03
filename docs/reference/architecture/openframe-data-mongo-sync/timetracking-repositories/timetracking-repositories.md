# Timetracking Repositories

## Purpose

The Timetracking Repositories module provides the tenant-aware MongoDB persistence boundary for time entries. It is delivered by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by higher-level time-tracking services in the same library. The module contains two core components:

- `CustomTimeEntryRepository`: the repository contract for filtering, cursor pagination, sorting, counting, and time-entry statistics.
- `CustomTimeEntryRepositoryImpl`: the MongoDB implementation that applies tenant isolation, builds queries, executes keyset pagination, and calculates aggregate metrics.

The artifact is consumed by this repository at version `7.0.11` through the Maven dependency `com.openframe.oss:openframe-data-mongo-sync`.

## Architecture Overview

Timetracking Repositories sits between time-entry application services and the tenant-aware MongoDB infrastructure. The repository interface keeps query and metric operations explicit, while the implementation translates those operations into Spring Data MongoDB queries and aggregations.

```mermaid
flowchart LR
    Service["Time Entry Service"] --> Contract["Custom Time Entry Repository"]
    Contract --> Implementation["Custom Time Entry Repository Implementation"]
    Implementation --> TenantSupport["Tenant Aware Repository Support"]
    Implementation --> MongoTemplate["Tenant Aware Mongo Template"]
    MongoTemplate --> MongoDB[("Tenant Scoped MongoDB")]
    Implementation --> TimeEntry["Time Entry Document"]
    Implementation --> Cursor["Keyset Cursor"]
```

The implementation is enabled only when `openframe.tenant-isolation.enabled` is set to `true`. This prevents the custom repository from being active in deployments that do not enable the tenant-isolation data path.

## Core Components

### Custom Time Entry Repository

The `CustomTimeEntryRepository` interface defines the persistence capabilities exposed to time-tracking services:

- Builds a `Query` from a `TimeEntryQueryFilter`.
- Retrieves a page of `TimeEntry` records using cursor-based pagination.
- Creates a `KeysetCursor` from a returned entry.
- Counts entries matching a query.
- Aggregates completed duration by optional users, organizations, and time range.
- Counts completed entries and distinct active days.
- Aggregates completed duration by ticket ID.
- Validates sortable fields and exposes the default sort field.

Source: [CustomTimeEntryRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepository.java)

### Custom Time Entry Repository Implementation

`CustomTimeEntryRepositoryImpl` extends `TenantAwareRepositorySupport` and receives a `TenantAwareMongoTemplate`. It is responsible for preserving tenant boundaries while implementing the repository contract.

Source: [CustomTimeEntryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/timetracking/CustomTimeEntryRepositoryImpl.java)

## Query Construction

`buildTimeEntryQuery` converts a `TimeEntryQueryFilter` into MongoDB criteria. A null filter returns an unconstrained `Query`; tenant scoping is applied later by the tenant-aware persistence layer.

Supported filters include:

| Filter | MongoDB behavior |
| --- | --- |
| User IDs | Matches `userId` values with an `in` criterion. |
| Ticket IDs | Matches `ticketId` values with an `in` criterion. |
| Organization IDs | Matches `organizationId` values with an `in` criterion. |
| Sources | Matches `source` values with an `in` criterion. |
| Started-at range | Applies an inclusive lower bound and exclusive upper bound to `startedAt`. |
| Active state | Requires `endedAt` to be null. |
| Completed state | Requires `endedAt` to be non-null. |
| Search text | Case-insensitively searches notes and ticket title, and treats numeric input as a ticket number. |

Empty collections are ignored rather than producing an empty result set. Search text is trimmed and quoted before it is used as a regular expression, which prevents user-provided search characters from changing the intended pattern.

## Cursor Pagination

The module uses keyset pagination instead of skip-based pagination. A page request can begin with no cursor, a previously generated keyset cursor, a row-ID cursor, or a legacy or unrecognized cursor representation.

```mermaid
flowchart TD
    Start["Page Request"] --> Position["Resolve Cursor Position"]
    Position --> Sort["Resolve Sort Direction"]
    Sort --> Anchor["Build Keyset Anchor"]
    Anchor --> DateCheck{{"Sort By Date?"}}
    DateCheck -->|"Yes"| DateAggregation["Aggregate By Work Day, Created At, And ID"]
    DateCheck -->|"No"| StandardQuery["Apply Sort Field And ID Tie Breaker"]
    DateAggregation --> Limit["Apply Page Limit"]
    StandardQuery --> Limit
    Limit --> Result["Return Time Entries"]
```

### Sort Fields

The implementation accepts the following sortable fields:

- `_id`
- `date`
- `startedAt`
- `endedAt`
- `durationSeconds`
- `createdAt`
- `updatedAt`

The default sort field is `date`. Every non-ID sort adds `_id` as a deterministic tie breaker. Sort direction is interpreted as descending only when the supplied direction equals `DESC`, ignoring case; all other values resolve to ascending.

### Date Sorting

Date sorting is intentionally implemented as a MongoDB aggregation. Entries are grouped by the UTC calendar day derived from `startedAt`, then ordered by:

1. The derived work-day key.
2. `createdAt`.
3. `_id`.

This keeps manually entered and backdated entries within their calendar-day group while retaining stable ordering inside that group. The cursor value for this mode contains the day key and creation timestamp, followed by the entry ID.

### Cursor Validation

Cursor IDs must be valid MongoDB `ObjectId` values. A row-ID cursor is resolved to its source entry when the requested sort field is not `_id`. Invalid IDs, missing cursor rows, incompatible sort fields, malformed date cursor values, and invalid numeric duration values raise `InvalidCursorException`.

The cursor also records the sort field and direction. A keyset cursor must match the requested ordering before it can be used, preventing pages from being continued with an incompatible sort.

## Statistics And Aggregations

The implementation exposes completed-entry metrics that are always tenant-scoped:

### Total Duration

`sumDurationSeconds` sums `durationSeconds` for completed entries. Optional user and organization filters are applied. When no user IDs or organization IDs are supplied, the corresponding dimension is not restricted.

### Completed Entry Count

`countCompletedEntries` counts entries with a non-null `endedAt`, optionally constrained by user IDs, organization IDs, and a started-at range.

### Distinct Active Days

`countDistinctActiveDays` converts `startedAt` to a UTC `YYYY-MM-DD` key, groups entries by that key, and counts the resulting groups. This reports the number of calendar days on which completed time was recorded.

### Duration By Ticket

`sumDurationSecondsByTicketIds` initializes every requested ticket ID to zero, then sums completed durations grouped by `ticketId`. This preserves zero-valued results for tickets without matching completed entries.

```mermaid
flowchart LR
    Entries["Completed Time Entries"] --> Match["Tenant And Optional Scope Criteria"]
    Match --> Duration["Sum Duration Seconds"]
    Match --> Count["Count Completed Entries"]
    Match --> Days["Group Started At By UTC Day"]
    Match --> Tickets["Group Duration By Ticket ID"]
    Duration --> Metrics["Time Tracking Metrics"]
    Count --> Metrics
    Days --> Metrics
    Tickets --> Metrics
```

## Tenant Isolation

Tenant isolation is enforced through the inherited tenant-aware repository support and template. The implementation explicitly adds tenant criteria to aggregation pipelines used for date-sorted retrieval and statistics. This is important because aggregation pipelines do not automatically inherit criteria from ordinary `Query` objects.

The implementation is conditional on the `openframe.tenant-isolation.enabled` property. When enabled, all time-entry reads and aggregate operations are executed through the tenant-aware MongoDB infrastructure.

## Data And Domain Relationships

A time entry can be associated with a user, ticket, and organization. The repository itself stores and aggregates IDs and denormalized ticket fields used for searching, including ticket number and title. Higher-level services can resolve related user, ticket, and organization data through their respective application or data modules.

The repository operates on the `TimeEntry` document and accepts `TimeEntryQueryFilter` and `TimeEntryStateFilter` types from the shared data model. The surrounding OpenFrame OSS Library also exposes time-entry API services and data fetchers, which provide application-facing access to these persistence operations.

## Operational Considerations

- Prefer keyset cursors for large result sets because pagination remains tied to indexed ordering values rather than an offset.
- Preserve the sort field and direction when returning cursors to clients.
- Treat cursor values as opaque. Date cursors encode a day key and creation timestamp, while other cursors encode the relevant sort value and entry ID.
- Use UTC when interpreting date-based metrics and date sorting.
- Keep tenant isolation enabled for multi-tenant deployments.
- Validate requested sort fields with `isSortableField` before constructing a page query.
- Expect aggregate methods to return zero when no matching entries exist.

## Testing And Consumers

The repository's cursor behavior is covered by `CustomTimeEntryRepositoryImplCursorTest.java`, and projection integration behavior is covered by `TimeEntryProjectionRepositoryIT.java` in the OpenFrame OSS Library. The API service pagination test also exercises the custom repository contract through `TimeEntryServicePaginationTest.java`.

Because the code graph has partial coverage, the listed consumers document known relationships rather than proving that no additional consumers exist.

## Module Summary

Timetracking Repositories is a focused persistence module with two components and no internal sub-modules. Its primary responsibilities are tenant-safe time-entry querying, stable cursor pagination, and completed-time aggregation. It does not define API routes or application workflows; instead, it supplies the reusable MongoDB repository behavior used by higher-level OpenFrame time-tracking services.
