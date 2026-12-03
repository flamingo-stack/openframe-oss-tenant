# Organization Repositories

## Purpose

The Organization Repositories module provides the MongoDB persistence boundary for organization records in OpenFrame. It is supplied by the `openframe-data-mongo-sync` library from OpenFrame OSS Library and consumed by the tenant services that need to list, search, count, or page organizations.

The module has two cooperating components:

- `CustomOrganizationRepository` defines the organization-query contract.
- `CustomOrganizationRepositoryImpl` implements filtering, search, keyset pagination, counting, and sort validation with Spring Data MongoDB's `MongoTemplate`.

The implementation keeps filtering in MongoDB rather than loading all organizations into application memory. This is important for tenant-scale organization lists and for consistent pagination across repeated requests.

## Module Location and Ownership

This module is not implemented in the tenant repository itself. It comes from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by the tenant ecosystem at version `7.0.11`.

The documented source files are:

- [CustomOrganizationRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/CustomOrganizationRepository.java)
- [CustomOrganizationRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/CustomOrganizationRepositoryImpl.java)

The repository depends on the `Organization` document and `OrganizationQueryFilter` types from the same data layer, plus Spring Data MongoDB query primitives and the shared `InvalidCursorException` type.

## Architecture Overview

The interface separates the persistence contract from MongoDB-specific query construction. The implementation receives a `MongoTemplate`, translates filter and search parameters into a single MongoDB query, and applies cursor constraints and sorting only when a paginated read is requested.

```mermaid
flowchart LR
    Consumer["Organization service or API consumer"] --> Contract["CustomOrganizationRepository"]
    Contract --> Implementation["CustomOrganizationRepositoryImpl"]
    Implementation --> Builder["Filter and search query builder"]
    Implementation --> Cursor["Keyset cursor resolver"]
    Implementation --> Mongo["Spring MongoTemplate"]
    Mongo --> Documents["Organization documents"]
    Filter["OrganizationQueryFilter"] --> Builder
    Search["Search text"] --> Builder
    Builder --> Mongo
    Cursor --> Mongo
```

## Public Contract

`CustomOrganizationRepository` exposes six operations:

| Operation | Responsibility |
| --- | --- |
| `buildOrganizationQuery(filter, search)` | Builds the base MongoDB query for filters and free-text search. |
| `findOrganizationsWithFilters(filter, search)` | Executes the base query and returns matching organization documents. |
| `findOrganizationsWithCursor(query, cursor, limit, sortField, sortDirection)` | Applies keyset pagination and deterministic sorting before reading a page. |
| `countOrganizations(query)` | Counts all records matching a base query, without pagination. |
| `isSortableField(field)` | Checks whether a requested sort field is allow-listed. |
| `getDefaultSortField()` | Returns `_id`, the default sort field. |

The contract intentionally accepts a prepared `Query` for cursor reads and counts. Callers can therefore build the base filter once, use it for both the page query and the unpaginated count, and avoid counting a query after a cursor or limit has been applied.

## Query Construction

### Default Status Behavior

When no filter is supplied, the repository restricts results to organizations whose status is `ACTIVE` or whose status field does not exist. When a filter is supplied without an explicit status, the same default is applied. An explicit status replaces this default condition.

This behavior preserves visibility of legacy documents that predate the status field while treating them as active for list queries.

### Supported Filter Criteria

`buildOrganizationQuery` combines applicable criteria with a top-level logical `AND`:

- **Status:** Exact status matching when provided; otherwise active or missing status.
- **Category:** Case-insensitive exact matching. The category is quoted before being used as a regular expression, so category text is treated literally rather than as regex syntax.
- **Employee range:** Inclusive lower and upper bounds on `numberOfEmployees` through `minEmployees` and `maxEmployees`.
- **Active contract:** When enabled, the current date must be on or between non-null `contractStartDate` and `contractEndDate`. When disabled, the organization must have a missing boundary or a contract outside the current date.
- **Last activity range:** Inclusive lower and upper bounds on `updatedAt`. The implementation treats this field as the persistence backing for the last-activity value.
- **Excluded organizations:** Organization identifiers in `excludeOrganizationIds` are removed with a `nin` criterion.

Date comparisons use the current local date at query construction time. The active-contract result can therefore change as the calendar advances without a document update.

### Search Behavior

Non-blank search text is matched case-insensitively against three fields:

- `name`
- `organizationId`
- `category`

The search expression is quoted with `Pattern.quote`, which makes the input literal and prevents callers from injecting regular-expression operators. Search conditions are grouped with `OR`, then combined with the other filters through the surrounding `AND`.

Blank or whitespace-only search text contributes no search criterion.

### Query Assembly

The implementation collects criteria first and adds one combined `AND` expression to the `Query`. This structure avoids conflicting keyless criteria when the base query later receives cursor criteria. It also keeps the semantics clear: every requested filter must match, while the fields within a search or status alternative are evaluated with `OR`.

## Cursor Pagination

The repository uses keyset pagination rather than offset pagination. A page request can include:

- an optional cursor identifying the last row from the previous page,
- a positive page limit supplied by the caller,
- a sort field, and
- a sort direction.

The implementation treats every direction other than case-insensitive `DESC` as ascending. The caller-facing layer should validate and normalize these values before invoking the repository when stricter API behavior is required.

### Sort Allow-List

The accepted sortable fields are:

- `_id`
- `name`
- `organizationId`
- `createdAt`
- `updatedAt`

The default sort field is `_id`. The allow-list method is a guard for higher layers and should be used before passing user-controlled sort fields to the pagination method.

### Stable Ordering

For `_id`, the query sorts only by `_id`. For every other supported field, the query sorts first by the requested field and then by `_id` in the same direction. The identifier is the tie-breaker, ensuring that records with equal values in the primary sort field do not repeat or disappear between pages.

The cursor criterion follows the same ordering:

- ascending pages select rows after the cursor with a greater key,
- descending pages select rows before the cursor with a lesser key,
- equal primary sort values are disambiguated by comparing `_id`.

```mermaid
flowchart TD
    Start["Receive base query and page parameters"] --> HasCursor{"Cursor supplied?"}
    HasCursor -->|"No"| Limit["Apply page limit"]
    HasCursor -->|"Yes"| Resolve["Resolve cursor for requested sort field"]
    Resolve --> Valid{"Cursor valid?"}
    Valid -->|"No"| Error["Throw InvalidCursorException"]
    Valid -->|"Yes"| Keyset["Apply direction-aware keyset criteria"]
    Keyset --> Limit
    Limit --> Sort["Apply primary sort and _id tie-breaker"]
    Sort --> Read["Read Organization documents"]
    Read --> Finish["Return page"]
```

### Cursor Compatibility

A cursor may contain only a row identifier when it was issued under an older format and the current sort field is not `_id`. In that case, the implementation loads the anchor organization by `_id`, derives the missing sort value, encodes a compound cursor, and parses it again for normal keyset processing.

If the anchor row cannot be found, or if parsing fails, the implementation raises `InvalidCursorException`. Callers should treat this as an invalid or stale pagination token and restart from the first page rather than retrying the same cursor indefinitely.

## Counting Semantics

`countOrganizations` delegates to `MongoTemplate.count` for the supplied query. The method does not apply a cursor or limit itself. The documented contract requires callers to provide the base filter and search query, before pagination has been added, so the count represents the complete result set rather than the current page.

A typical list response can therefore be assembled as follows:

1. Build a base query with `buildOrganizationQuery`.
2. Count that base query with `countOrganizations`.
3. Pass the same query, or an equivalent copy, to `findOrganizationsWithCursor`.
4. Return the page and the total count together with the next cursor generated by the surrounding service.

## Component Responsibilities

### Custom Organization Repository

The interface is the stable integration point for service code. It describes query construction, execution, counting, pagination, and sort metadata without exposing the concrete `MongoTemplate` dependency.

This makes it possible for higher-level services to depend on a focused organization repository contract and for tests to substitute an implementation or mock without reproducing MongoDB details.

### Custom Organization Repository Implementation

The implementation owns all persistence-specific behavior:

- translating `OrganizationQueryFilter` into MongoDB `Criteria`,
- protecting category and search input from regex interpretation,
- applying active-contract and activity-date rules,
- resolving legacy and compound cursors,
- applying keyset criteria and stable sorting,
- enforcing the page limit, and
- executing reads and counts through `MongoTemplate`.

It is registered as a Spring `@Repository`, receives its dependency through generated constructor injection, and emits debug logs containing the constructed query for operational diagnosis.

## Request Lifecycle

```mermaid
sequenceDiagram
    participant Service as "Organization service"
    participant Repo as "CustomOrganizationRepository"
    participant Mongo as "MongoTemplate"
    participant Store as "MongoDB organization collection"

    Service->>Repo: Build base query with filters and search
    Repo->>Service: Return Query
    Service->>Repo: Count base query
    Repo->>Mongo: Count Organization documents
    Mongo->>Store: Execute unpaged count
    Store-->>Mongo: Return total
    Mongo-->>Repo: Return total
    Service->>Repo: Read page with cursor and sort
    Repo->>Repo: Resolve cursor and apply keyset criteria
    Repo->>Mongo: Find with limit and stable sort
    Mongo->>Store: Execute paged query
    Store-->>Mongo: Return page
    Mongo-->>Repo: Return organizations
    Repo-->>Service: Return page
```

## Operational Considerations

- **Database-side filtering:** Filters and search are executed by MongoDB, reducing application memory use and avoiding full-collection scans in application code.
- **Index alignment:** Production indexes should support the status, organization identity, activity, and primary sort fields used by common queries. The exact index strategy is part of the deployment's MongoDB configuration and is not defined by these two repository classes.
- **Cursor stability:** Consumers must preserve the sort field and direction associated with a cursor. Reusing a cursor with a different value-based sort can make the cursor semantically invalid even if its text is syntactically parseable.
- **Mutable sort values:** Sorting by `updatedAt` or another mutable field can change page boundaries when records are updated between requests. Keyset pagination prevents offset drift, but it cannot provide a historical snapshot of a changing collection.
- **Date boundary behavior:** Employee and activity ranges are inclusive. Contract checks use the current date and require both contract boundaries for an active contract.
- **Logging:** Debug query logs are useful for troubleshooting but should be reviewed alongside the deployment's data-handling policy because queries can contain user-supplied search values.

## Testing Guidance

Tests for this module should cover both the contract and MongoDB query semantics:

1. No filter defaults to active or status-less organizations.
2. Explicit status replaces the default status condition.
3. Category matching is case-insensitive and treats regex metacharacters literally.
4. Employee and activity bounds are inclusive and independently optional.
5. Active and inactive contract predicates handle null, future, and expired dates.
6. Search matches name, organization identifier, or category and ignores blank input.
7. Excluded organization identifiers are removed from the result.
8. Each supported sort field is accepted, while unknown and null fields are rejected by `isSortableField`.
9. Ascending and descending keyset pagination use the correct comparison operators.
10. Equal primary sort values use `_id` as a deterministic tie-breaker.
11. Bare legacy cursors are upgraded correctly for value-based sorts.
12. Missing anchors and malformed cursors produce `InvalidCursorException`.
13. Counting uses the unpaginated base query.

## Boundaries and Related Responsibilities

This module stores and queries organization documents; it does not define organization HTTP endpoints, authorization policy, DTO mapping, event publication, or tenant-facing response formatting. Those responsibilities belong to the services and API layers that consume this repository contract.

It also does not create cursor response objects or decide which sort field a particular API endpoint exposes. It provides the low-level primitives and allow-list that those higher layers use to implement their endpoint policies.

## Summary

The Organization Repositories module is a focused MongoDB access layer for organization discovery. Its central design choices are database-side filtering, literal case-insensitive search, active-status defaults, explicit sort allow-listing, and deterministic keyset pagination with `_id` tie-breaking. Together, these choices provide a reusable persistence contract for organization list and count operations while keeping MongoDB-specific behavior isolated in the OpenFrame OSS Library implementation.
