# Organization Repositories

## Purpose

The Organization Repositories module provides the MongoDB persistence boundary for querying `Organization` documents. It is supplied by the **OpenFrame OSS Library** through the `com.openframe.oss:openframe-data-mongo-sync` artifact and consumed by the OpenFrame tenant service.

The module has two collaborating components:

- [`CustomOrganizationRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/CustomOrganizationRepository.java) defines the custom query contract.
- [`CustomOrganizationRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/CustomOrganizationRepositoryImpl.java) implements filtering, search, counting, sorting, and cursor-based pagination with Spring Data MongoDB.

The tenant consumes the OpenFrame OSS Library's MongoDB synchronization artifact at version `7.0.11`. The source links above identify the exact library source supplied with the component snapshot.

## Architectural Role

Organization Repositories sits between application services and the MongoDB data layer. Callers provide an optional organization filter, free-text search, pagination settings, and sort settings. The implementation translates those inputs into MongoDB `Query`, `Criteria`, and `Sort` objects, then delegates execution to `MongoTemplate`.

```mermaid
flowchart LR
    Caller["Organization Service or Data Access Caller"] --> Contract["Custom Organization Repository"]
    Contract --> Implementation["Custom Organization Repository Implementation"]
    Implementation --> QueryBuilder["Filter and Search Query Builder"]
    Implementation --> CursorPaging["Keyset Cursor Pagination"]
    QueryBuilder --> MongoTemplate["Spring Data Mongo Template"]
    CursorPaging --> MongoTemplate
    MongoTemplate --> MongoDB[("MongoDB Organization Collection")]
```

### Component Responsibilities

| Component | Responsibility | Supplied By |
| --- | --- | --- |
| `CustomOrganizationRepository` | Declares query construction, filtered retrieval, cursor retrieval, counting, sortable-field validation, and default-sort behavior. | OpenFrame OSS Library, `openframe-data-mongo-sync` |
| `CustomOrganizationRepositoryImpl` | Applies the organization query rules and executes them through `MongoTemplate`. | OpenFrame OSS Library, `openframe-data-mongo-sync` |
| `OrganizationQueryFilter` | Provides optional status, category, employee-count, contract, activity, and exclusion criteria. | OpenFrame data model dependency |
| `OrganizationKeysetCursor` | Encodes and parses cursor anchors used for stable pagination. | OpenFrame data repository dependency |
| `MongoTemplate` | Executes queries and counts against MongoDB. | Spring Data MongoDB |

## Query Construction

`buildOrganizationQuery` creates one base query from the supplied filter and search text. Criteria are collected and combined with a single `$and` expression so independent filters remain conjunctive while individual multi-value rules use `$or` where appropriate.

### Default Status Behavior

The repository defaults to organizations whose status is `ACTIVE` when:

- no filter is supplied, or
- a filter is supplied without an explicit status.

The default also includes documents where the `status` field does not exist. This preserves compatibility with older organization documents that predate the status field.

When a status is explicitly supplied, the query uses that value instead of the active-or-missing default.

### Supported Filters

| Filter | MongoDB behavior |
| --- | --- |
| Status | Exact match when supplied; otherwise `ACTIVE` or missing. |
| Category | Case-insensitive exact match using an anchored, quoted regular expression. |
| Minimum employees | `numberOfEmployees >= minEmployees`. |
| Maximum employees | `numberOfEmployees <= maxEmployees`. |
| Active contract | Requires non-null start and end dates with the current date inside the inclusive interval. |
| Inactive contract | Matches missing dates or contracts that start in the future or ended in the past. |
| Last activity from | Inclusive lower bound on `updatedAt`. This field backs the last-activity value. |
| Last activity to | Inclusive upper bound on `updatedAt`. |
| Excluded organizations | Excludes listed values from `organizationId`. |

The active-contract and inactive-contract checks evaluate against `LocalDate.now()`. Consequently, the same filter can produce different results as the current date changes, without changing the stored organization document.

### Search Behavior

Non-blank search text is applied case-insensitively to any of these fields:

- `name`
- `organizationId`
- `category`

The search value is passed through `Pattern.quote`, making it a literal search term rather than an unrestricted regular expression. Search criteria are combined with the other filters using `$and`, while the three searchable fields are alternatives within an `$or` expression.

```mermaid
flowchart TD
    Start["Build Organization Query"] --> FilterCheck{"Filter Supplied?"}
    FilterCheck -->|"No"| DefaultStatus["Add Active or Missing Status"]
    FilterCheck -->|"Yes"| FilterCriteria["Add Requested Filter Criteria"]
    DefaultStatus --> SearchCheck{"Search Text Present?"}
    FilterCriteria --> SearchCheck
    SearchCheck -->|"No"| Combine["Combine Criteria with AND"]
    SearchCheck -->|"Yes"| SearchCriteria["Search Name, ID, or Category"]
    SearchCriteria --> Combine
    Combine --> Query["Return Mongo Query"]
```

## Retrieval Operations

### Filtered Retrieval

`findOrganizationsWithFilters` builds the base query and executes it with `mongoTemplate.find(query, Organization.class)`. This path does not apply a limit, cursor, or explicit sort. Callers that need deterministic pages should use the cursor-aware operation.

### Cursor-Based Retrieval

`findOrganizationsWithCursor` applies keyset pagination before setting the page limit and sort order. The operation follows this sequence:

1. Determine ascending or descending direction. Any direction other than `DESC` is treated as ascending.
2. Resolve a supplied cursor into an `OrganizationKeysetCursor`.
3. Add a keyset predicate for rows after the cursor in the active direction.
4. Apply the requested limit.
5. Sort by the requested field and use `_id` as a tie-breaker for value-based sorts.
6. Execute the query through `MongoTemplate`.

The default sort field is `_id`. Supported sortable fields are:

- `_id`
- `name`
- `organizationId`
- `createdAt`
- `updatedAt`

The `isSortableField` method provides a whitelist check. Callers should validate user-provided sort fields with this method before invoking cursor retrieval.

### Keyset Semantics

For ascending pages, the next page contains values greater than the cursor value. For descending pages, it contains values less than the cursor value. When multiple organizations share the same value in the selected sort field, `_id` resolves the tie:

```mermaid
flowchart LR
    Base["Base Filter Query"] --> Cursor["Decode Cursor"]
    Cursor --> Direction{"Ascending?"}
    Direction -->|"Yes"| Greater["Sort Value Greater Than Cursor"]
    Direction -->|"No"| Less["Sort Value Less Than Cursor"]
    Greater --> Tie["Equal Value Uses _id Greater Than Cursor"]
    Less --> TieDesc["Equal Value Uses _id Less Than Cursor"]
    Tie --> LimitSort["Apply Limit and Sort"]
    TieDesc --> LimitSort
    LimitSort --> Results["Organization Page"]
```

A cursor containing only a row identifier is supported for compatibility when sorting by a value field. The implementation loads the anchor organization by `_id`, obtains the selected sort value, and converts the legacy cursor into the compound format required for keyset comparison. An unknown cursor anchor raises `InvalidCursorException`.

## Counting and Pagination Contracts

`countOrganizations` counts all documents matching the supplied base query by calling `mongoTemplate.count`. The query is expected to be the filter and search query before cursor criteria and pagination limits are added. This makes the count suitable for total-result metadata and avoids counting only the current page.

The intended caller contract is therefore:

1. Build or retain the unpaginated filter query.
2. Use that query for `countOrganizations`.
3. Apply cursor and limit through `findOrganizationsWithCursor` for page retrieval.

## Data and Infrastructure Flow

```mermaid
sequenceDiagram
    participant Service as "Organization Service"
    participant Repo as "Custom Organization Repository"
    participant Impl as "Repository Implementation"
    participant Mongo as "MongoTemplate"
    participant Store as "MongoDB"

    Service->>Repo: Build filter and search query
    Repo->>Impl: Delegate custom repository operation
    Impl->>Impl: Combine status, filter, and search criteria
    Impl->>Mongo: Execute query or count
    Mongo->>Store: Read organization documents
    Store-->>Mongo: Return matching documents
    Mongo-->>Impl: Return organizations or count
    Impl-->>Service: Return page, list, or total
```

## Correctness and Performance Characteristics

- **Database-side filtering:** Criteria are executed by MongoDB rather than filtering a fully loaded list in application memory.
- **Literal search terms:** Search input is quoted before regex construction, preventing callers from injecting regex operators into the search expression.
- **Stable pagination:** Value sorting adds `_id` as a deterministic tie-breaker, preventing duplicate or skipped rows when sort values are equal.
- **Efficient page traversal:** Keyset pagination avoids offset scanning for subsequent pages.
- **Explicit sort validation:** The sortable-field whitelist limits sort expressions to known organization fields.
- **Compatibility with older data:** Missing status fields are treated as active by default, and legacy ID-only cursors can be upgraded when the selected sort is not `_id`.
- **Query-shape safety:** The implementation uses a keyed `$or` criterion for compound keyset predicates so it does not conflict with the keyless `$and` used by the base filter query.

## Operational Considerations

### Filter and Search Inputs

Callers should pass blank search text as `null` or an empty value when no search is intended. Search is case-insensitive but otherwise literal. Category filtering is case-insensitive and exact, whereas name, organization ID, and category search are substring-style regular-expression matches.

### Cursor Lifecycle

A cursor is tied to the selected sort field and direction. Consumers should preserve those settings while requesting the next page. Cursors should not be treated as interchangeable across different sort fields because value-based cursors contain the anchor value for the original field.

### Date Boundaries

Employee and contract predicates use inclusive comparisons. Last-activity bounds are also inclusive. Contract status is evaluated using the application date at query time, so tests and scheduled consumers should control or account for date changes around midnight.

### MongoDB Indexing

The implementation is designed for database-side filtering and pagination. Production deployments should ensure indexes support the most common combinations of status, organization identity, activity timestamps, and requested sort fields. Exact index selection belongs to the deployment's MongoDB workload and is not declared by the two repository components documented here.

## Dependency and Ownership Summary

- **Runtime role:** MongoDB organization persistence and query support.
- **Library:** OpenFrame OSS Library, `com.openframe.oss:openframe-data-mongo-sync`.
- **Tenant pin:** Version `7.0.11`, as recorded in the repository ecosystem metadata.
- **Primary storage API:** Spring Data MongoDB `MongoTemplate`.
- **Primary document:** `Organization`.
- **Primary filter type:** `OrganizationQueryFilter`.
- **Source ownership:** The implementation is maintained in the OpenFrame OSS Library rather than duplicated in this tenant repository.

## Source References

- [`CustomOrganizationRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/CustomOrganizationRepository.java)
- [`CustomOrganizationRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/CustomOrganizationRepositoryImpl.java)
