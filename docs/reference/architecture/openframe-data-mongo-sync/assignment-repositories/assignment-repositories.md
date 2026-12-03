# Assignment Repositories

## Purpose

The Assignment Repositories module provides tenant-aware MongoDB persistence for item-to-target assignments in OpenFrame. It is delivered by the `com.openframe.oss:openframe-data-mongo-sync` library from OpenFrame OSS Library, pinned by this repository to version `7.0.11`.

The module contains a repository contract and its MongoDB implementation:

- `CustomItemAssignmentRepository` defines the query, counting, cursor, and validation operations used by assignment-oriented services.
- `CustomItemAssignmentRepositoryImpl` implements those operations with Spring Data MongoDB, tenant isolation, filtered queries, aggregation, and keyset pagination.

Source files:

- [`CustomItemAssignmentRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepository.java)
- [`CustomItemAssignmentRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepositoryImpl.java)

## Architectural Role

Assignment records associate an item with a target. The repository supports both directions of that relationship:

- Starting with an item, retrieve or count its assignments by target type.
- Starting with a target, find the item identifiers assigned to it.
- Group an item's assignments by target type for summary views.

The implementation extends `TenantAwareRepositorySupport` and receives a `TenantAwareMongoTemplate`. This places tenant criteria and tenant-aware data access at the repository boundary rather than relying on every caller to add isolation predicates manually.

```mermaid
flowchart LR
    Caller["Assignment Service or API Caller"] --> Contract["CustomItemAssignmentRepository"]
    Contract --> Implementation["CustomItemAssignmentRepositoryImpl"]
    Implementation --> TenantSupport["TenantAwareRepositorySupport"]
    TenantSupport --> MongoTemplate["TenantAwareMongoTemplate"]
    MongoTemplate --> MongoDB[("MongoDB Assignment Documents")]
    Implementation --> Cursor["Keyset Cursor Logic"]
    Implementation --> Aggregation["Target Type Aggregation"]
```

The implementation is conditional on `openframe.tenant-isolation.enabled=true`. When that property is not enabled, Spring does not activate this implementation, preventing it from being used outside the expected tenant-isolated configuration.

## Repository Contract

`CustomItemAssignmentRepository` exposes the following operations:

| Operation | Responsibility |
| --- | --- |
| `findAssignmentsWithCursor` | Retrieves a page of assignments for an item and target type, optionally filtered by display name and ordered with a cursor. |
| `keysetCursor` | Builds a cursor from an assignment row for the requested sort field and direction. |
| `countAssignments` | Counts assignments using the same item, target type, and search filters as the page query. |
| `countByItemIdGroupedByTargetType` | Returns counts for an item grouped by `AssignmentTargetType`. |
| `findItemIdsByTarget` | Finds item identifiers assigned to a specified target and item type. |
| `isSortableField` | Validates whether a requested sort field is supported. |
| `getDefaultSortField` | Returns the default sort field, `createdAt`. |

The contract uses domain types rather than raw strings for assignment categories:

- `AssignmentItemType` identifies the kind of item being assigned.
- `AssignmentTargetType` identifies the kind of target receiving the item.
- `ItemAssignment` represents the persisted assignment.
- `CursorPosition` and `KeysetCursor` represent pagination state.

## Query Operations

### Assignment Listing

`findAssignmentsWithCursor` builds a query constrained by `itemId` and `targetType`. When a search value is present, it trims the value and performs a case-insensitive regular-expression match against `displayName`. The search text is wrapped with `Pattern.quote`, so user-provided characters are treated as literal text rather than regular-expression syntax.

Results are ordered by the requested sort field and then by MongoDB `_id`. The `_id` tie-breaker makes ordering deterministic when multiple assignments have the same `createdAt` or `displayName`. The query applies the requested limit after adding its criteria and sort.

Supported sortable fields are:

- `createdAt`
- `displayName`

The default sort field is `createdAt`. Any other field is rejected by `isSortableField` at the repository validation boundary.

### Counting Assignments

`countAssignments` reuses the item, target type, and search criteria used by assignment listing. This keeps a page's total count semantically aligned with the rows returned by the listing query.

### Grouped Counts

`countByItemIdGroupedByTargetType` uses a MongoDB aggregation pipeline:

1. Apply the active tenant criteria and match the requested `itemId`.
2. Group records by `targetType`.
3. Count each group.
4. Project the group key into the `targetType` field and retain the count.
5. Convert recognized string values into `AssignmentTargetType` keys in an `EnumMap`.

Unknown target type values are logged as warnings and skipped rather than causing the complete aggregation result to fail. This gives the caller a valid result for known enum values while making data drift observable.

### Reverse Lookup

`findItemIdsByTarget` filters by `targetType`, `targetId`, and `itemType`. It projects only `itemId`, then maps the result documents to a list of item identifiers. This projection avoids loading unrelated assignment fields for a reverse lookup.

## Keyset Pagination

The listing query uses keyset pagination instead of offset pagination. A cursor contains the sort field, sort direction, sort value, and the assignment identifier used as a tie-breaker.

```mermaid
flowchart TD
    Start["Listing Request"] --> Position{"Cursor Position"}
    Position --> None["No Cursor"]
    Position --> Keyset["Keyset Cursor"]
    Position --> RowId["Row Identifier"]
    Position --> Invalid["Unrecognised Cursor"]
    None --> Query["Build Base Query"]
    Keyset --> Validate["Require Matching Sort"]
    Validate --> Anchor["Build Keyset Anchor"]
    RowId --> LoadRow["Load Anchor Row"]
    LoadRow --> Anchor
    Invalid --> Error["Throw InvalidCursorException"]
    Anchor --> Query
    Query --> Sort["Sort With Identifier Tie-Breaker"]
    Sort --> Limit["Apply Limit"]
    Limit --> Results["Return Assignment Page"]
```

### Cursor Types

The implementation handles cursor positions as follows:

- `CursorPosition.None` starts from the beginning of the ordered result set.
- `KeysetCursor` is validated with `requireSort`, ensuring that a cursor cannot be reused with a different sort field or direction.
- `CursorPosition.RowId` is converted into a keyset anchor by loading the referenced assignment. If the row is missing, a fallback anchor is available for `createdAt`; unsupported missing-row cases raise `InvalidCursorException`.
- `CursorPosition.Unrecognised` immediately raises `InvalidCursorException`.

Cursor identifiers must be valid MongoDB `ObjectId` values. Invalid identifiers are rejected before they are used in a query.

### Sort Direction and Backward Paging

The requested direction is `DESC` when the caller supplies `DESC`, and `ASC` for all other values. The implementation combines that direction with the `backward` flag to determine the fetch direction. It then applies the corresponding comparison operators:

- Ascending fetches use greater-than comparisons for values and identifiers.
- Descending fetches use less-than comparisons.
- Rows with equal sort values are ordered by `_id`.

For non-identifier sorts, the implementation also handles null sort values. Descending traversal includes the null group as the final portion of the ordered result, while ascending traversal accounts for rows outside the current null group.

## Tenant Isolation

The implementation is enabled only when tenant isolation is active. Query paths that aggregate across assignments explicitly start from `tenantCriteria()`, and all access is routed through `TenantAwareMongoTemplate` inherited through `TenantAwareRepositorySupport`.

This design is important for grouped counts because an aggregation pipeline must include tenant constraints before grouping. Without that constraint, counts could combine assignments belonging to different tenants.

## Error Handling and Data Quality

The repository uses `InvalidCursorException` for invalid pagination state, including:

- Malformed MongoDB identifiers.
- Cursors whose sort metadata does not match the current request.
- Unsupported cursor anchors when the referenced row cannot be found.
- Unrecognised cursor position variants.

Grouped target counts handle unknown persisted enum values separately. The implementation logs the unknown value and continues processing recognized values, avoiding a hard failure for an individual unexpected group.

## Data Flow Example

The following flow describes a typical assignment page request:

```mermaid
sequenceDiagram
    participant Caller as "Assignment Caller"
    participant Repository as "Custom Item Assignment Repository"
    participant Mongo as "Tenant Aware Mongo Template"
    participant Database as "MongoDB"

    Caller->>Repository: Request page for item and target type
    Repository->>Repository: Validate sort and cursor metadata
    Repository->>Repository: Build tenant, item, target, and search criteria
    Repository->>Mongo: Execute sorted keyset query
    Mongo->>Database: Find matching assignment documents
    Database-->>Mongo: Return bounded result page
    Mongo-->>Repository: Return assignment rows
    Repository-->>Caller: Return page and cursor-ready rows
```

## Operational Considerations

- Keep `openframe.tenant-isolation.enabled` enabled wherever this repository is used in a multi-tenant deployment.
- Use `createdAt` or `displayName` for sorting. Callers should validate fields with `isSortableField` before requesting a page.
- Preserve the cursor's sort field and direction between page requests.
- Treat `InvalidCursorException` as a client-side pagination reset condition where appropriate, because a stale or malformed cursor cannot safely identify a continuation point.
- Monitor warnings for unknown assignment target types because they indicate persisted values that are not represented by the current enum.
- Use the grouped count operation for summary data and the paged query for assignment details; they serve different access patterns even though both are tenant-aware.

## Component Summary

| Component | Type | Responsibility |
| --- | --- | --- |
| `CustomItemAssignmentRepository` | Interface | Defines assignment query, count, reverse lookup, cursor, and sort-validation capabilities. |
| `CustomItemAssignmentRepositoryImpl` | Spring repository implementation | Executes tenant-aware MongoDB queries, aggregation, deterministic sorting, and keyset pagination. |
| `TenantAwareRepositorySupport` | Base repository support | Supplies shared tenant-aware repository behavior and criteria support. |
| `TenantAwareMongoTemplate` | Data access dependency | Executes tenant-aware MongoDB queries and aggregations. |
| `KeysetCursor` | Pagination model | Captures sort metadata and the row anchor needed for continuation queries. |
| `InvalidCursorException` | Domain exception | Signals malformed or incompatible pagination state. |

## Dependency Context

The Assignment Repositories module is part of the OpenFrame OSS Library's MongoDB synchronization data layer. In this tenant repository, it is consumed through the pinned `openframe-data-mongo-sync` artifact rather than reimplemented locally. The surrounding data layer supplies tenant configuration, assignment document types, cursor models, and MongoDB infrastructure.

For the broader service deployment, assignment persistence is one part of the tenant platform's data services. It complements API and service modules that expose assignment workflows, while this repository remains focused on persistence queries and pagination semantics.
