# Assignment Repositories

## Purpose

The Assignment Repositories module provides the MongoDB persistence boundary for item assignments in the OpenFrame data layer. It is supplied by the `openframe-data-mongo-sync` artifact from OpenFrame OSS Library and is consumed by services that need to browse, count, or reverse-resolve assignments between items and targets.

The module contains two collaborating components:

- `CustomItemAssignmentRepository` defines the assignment query contract.
- `CustomItemAssignmentRepositoryImpl` implements that contract with Spring Data MongoDB, tenant-aware query support, filtering, aggregation, and keyset pagination.

Source implementation:

- [CustomItemAssignmentRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepository.java)
- [CustomItemAssignmentRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepositoryImpl.java)

## Architectural Role

The repository sits between application services and the tenant-isolated MongoDB persistence layer. It operates on `ItemAssignment` documents and uses assignment item and target type enums to constrain relationships.

```mermaid
flowchart LR
    Caller["Application Service"] --> Contract["Custom Item Assignment Repository"]
    Contract --> Implementation["Custom Item Assignment Repository Implementation"]
    Implementation --> Support["Tenant Aware Repository Support"]
    Support --> MongoTemplate["Tenant Aware Mongo Template"]
    MongoTemplate --> MongoDB[("MongoDB Item Assignments")]
    Implementation --> Cursor["Keyset Cursor Logic"]
    Implementation --> Aggregation["Target Type Aggregation"]
```

`CustomItemAssignmentRepositoryImpl` extends `TenantAwareRepositorySupport`, receives a `TenantAwareMongoTemplate`, and is enabled only when tenant isolation is enabled:

```java
@ConditionalOnProperty(
    name = "openframe.tenant-isolation.enabled",
    havingValue = "true"
)
```

This condition makes tenant isolation part of the component activation contract. The implementation should therefore be treated as unavailable when the corresponding property is disabled or absent.

## Components

### Custom Item Assignment Repository

`CustomItemAssignmentRepository` is the public persistence contract. It exposes operations for:

- Paginated assignment retrieval.
- Cursor creation for a returned assignment row.
- Filtered assignment counts.
- Counts grouped by assignment target type.
- Reverse lookup of item identifiers for a target.
- Sort-field validation and default sort selection.

The interface keeps query behavior independent from the MongoDB implementation and gives callers a stable API for assignment browsing.

### Custom Item Assignment Repository Implementation

`CustomItemAssignmentRepositoryImpl` supplies the MongoDB behavior. Its implementation is responsible for:

- Building item and target filters.
- Applying case-insensitive display-name search.
- Performing stable keyset pagination.
- Handling forward and backward traversal.
- Validating cursor input and sort compatibility.
- Counting matching assignments.
- Grouping assignments by target type.
- Resolving item identifiers from a target relationship.
- Restricting supported sort fields.

## Data Model Assumptions

The implementation queries the following `ItemAssignment` fields:

| Field | Role |
| --- | --- |
| `itemId` | Identifier of the assigned item. |
| `itemType` | Type of assigned item used by reverse lookup. |
| `targetType` | Type of target receiving the assignment. |
| `targetId` | Identifier of the target. |
| `displayName` | Human-readable target or assignment name used for search and sorting. |
| `createdAt` | Assignment creation timestamp and default sort field. |
| `_id` | MongoDB identifier used as the deterministic tie-breaker. |

The implementation also relies on `AssignmentItemType`, `AssignmentTargetType`, and `ItemAssignment` from the data model layer.

## Query Operations

### Finding Assignments With a Cursor

`findAssignmentsWithCursor` retrieves assignments for one item and target type. The query always applies:

1. An exact `itemId` match.
2. An exact `targetType` match.
3. An optional search condition on `displayName`.
4. An optional cursor boundary.
5. A stable sort and result limit.

Search input is trimmed, treated as absent when blank, escaped with `Pattern.quote`, and matched case-insensitively. This prevents search text from being interpreted as an unintended regular expression.

The method accepts a `CursorPosition`, which can represent no cursor, a keyset cursor, or a row identifier. An unrecognized cursor raises `InvalidCursorException`.

### Counting Assignments

`countAssignments` reuses the same item, target-type, and optional display-name filters as the paginated query. This keeps the count semantics aligned with the visible result set.

### Counting by Target Type

`countByItemIdGroupedByTargetType` runs a MongoDB aggregation for one item:

1. Match the tenant criteria and `itemId`.
2. Group documents by `targetType`.
3. Count each group.
4. Project the grouped key back as `targetType`.
5. Convert known values to an `EnumMap<AssignmentTargetType, Long>`.

Unknown target type values are logged as warnings and skipped rather than causing the entire aggregation result to fail.

### Finding Items by Target

`findItemIdsByTarget` performs a reverse lookup using:

- `itemType`.
- `targetType`.
- `targetId`.

The query projects only `itemId` and returns the item identifiers from the matching assignment documents. This operation is useful when a target must be mapped back to all items assigned to it.

## Pagination And Sorting

The module uses keyset pagination rather than offset pagination. Each page is ordered by the requested sort field and `_id` as a deterministic tie-breaker.

Supported sortable fields are:

- `createdAt`.
- `displayName`.

The default sort field is `createdAt`. Any other field is rejected by `isSortableField` at the repository contract level. The implementation still supports `_id` internally as the cursor tie-breaker and as a direct cursor sort field.

Sort direction is interpreted as descending only when the supplied value equals `DESC`, ignoring case. Every other value defaults to ascending behavior.

```mermaid
flowchart TD
    Start["Receive Page Request"] --> Validate["Validate Sort And Cursor"]
    Validate --> Anchor["Resolve Cursor Anchor"]
    Anchor --> Filter["Build Item And Target Filters"]
    Filter --> Boundary["Apply Keyset Boundary"]
    Boundary --> Order["Sort By Field And Mongo ID"]
    Order --> Limit["Apply Page Limit"]
    Limit --> Results["Return Assignment Rows"]
    Results --> NextCursor["Create Cursor From Last Row"]
```

### Stable Tie-Breaking

When sorting by a field other than `_id`, the implementation appends `_id` using the same fetch direction. This prevents duplicate or skipped rows when multiple assignments share the same sort value.

For example, a page sorted ascending by `displayName` is effectively ordered by:

1. `displayName` ascending.
2. `_id` ascending.

### Forward And Backward Traversal

The `backward` parameter determines whether the query fetches rows before or after the cursor in the requested logical ordering. The implementation derives a fetch direction by comparing the requested sort direction with the traversal direction, then applies the appropriate less-than or greater-than criteria.

For a non-ID sort field, the keyset boundary handles:

- Rows with a value before the cursor.
- Rows with the same sort value and an earlier or later `_id`.
- Null sort values when descending traversal requires them.

This preserves a complete ordering even when `displayName` is null or duplicated.

### Cursor Validation

Cursor handling includes several safeguards:

- A keyset cursor must use the requested sort field and direction.
- A row identifier must be a valid MongoDB `ObjectId`.
- An existing row is read to reconstruct the sort value when a row-ID cursor is used with a non-ID sort field.
- A missing row can fall back to an ID anchor for `createdAt` sorting.
- Unsupported missing-row anchors raise `InvalidCursorException`.

These checks prevent a cursor generated for one ordering from silently being reused with another ordering.

## Tenant Isolation

The implementation is tenant-aware in two ways:

- It extends `TenantAwareRepositorySupport`.
- It receives `TenantAwareMongoTemplate` rather than a plain Mongo template.

The grouped target-type aggregation explicitly starts with `tenantCriteria()`. The implementation is also conditionally registered only when `openframe.tenant-isolation.enabled` is `true`.

Consequently, callers should not bypass this repository with an unscoped MongoDB query. Tenant context and repository configuration are part of the persistence boundary's correctness and security model.

## Error Handling And Edge Cases

| Situation | Behavior |
| --- | --- |
| Blank search string | Search filtering is omitted. |
| Search containing regular-expression characters | Characters are quoted and treated literally. |
| Sort direction other than `DESC` | Treated as ascending. |
| Unsupported sort field | `isSortableField` returns `false`; callers should reject it before querying. |
| Invalid cursor identifier | `InvalidCursorException` is thrown. |
| Cursor sort mismatch | `InvalidCursorException` is thrown by cursor validation. |
| Unrecognized cursor position | `InvalidCursorException` is thrown. |
| Unknown aggregated target type | Warning is logged and the value is skipped. |
| Null display name in keyset traversal | Null-group criteria are used to preserve ordering. |
| Missing row for a `createdAt` row-ID cursor | An ID-based fallback anchor is used. |
| Missing row for another non-ID sort | `InvalidCursorException` is thrown. |

## Integration With OpenFrame OSS Library

Assignment persistence is provided by the `openframe-data-mongo-sync` module in OpenFrame OSS Library. In this repository's ecosystem, that library artifact is consumed at version `7.0.11`.

The Assignment Repositories module therefore supplies persistence behavior to the tenant service without duplicating the repository implementation locally. Runtime behavior depends on the library's related Mongo configuration, tenant isolation support, assignment document model, cursor types, and repository support classes.

## Operational Considerations

### Indexing

The query patterns imply that MongoDB performance depends on indexes covering the most common combinations of:

- `itemId` and `targetType` for assignment browsing and counting.
- `itemId` and `targetType` with `displayName` for filtered browsing.
- `itemType`, `targetType`, and `targetId` for reverse lookup.
- `itemId` and `targetType` with `createdAt` and `_id` for keyset pagination.

The exact index definitions are outside the two components documented here and should be verified in the data-layer configuration before making deployment changes.

### Page Limits

The repository applies the caller-provided `limit` directly to the Mongo query. Upstream callers should validate that the limit is positive and bounded to prevent oversized result pages.

### Sort Compatibility

Clients that expose sorting should use `isSortableField` and `getDefaultSortField` rather than accepting arbitrary MongoDB field names. This limits the query surface and keeps cursor generation compatible with the implementation's supported keyset values.

## Summary

The Assignment Repositories module is a tenant-aware MongoDB repository boundary for `ItemAssignment` data. Its primary design features are:

- A small interface separating callers from persistence details.
- Tenant-aware activation and MongoDB access.
- Consistent filtering for browsing and counting.
- Stable keyset pagination using a field plus `_id`.
- Defensive cursor validation.
- Aggregated counts by target type.
- Reverse lookup from targets to assigned items.

Together, these behaviors support scalable assignment browsing while preserving deterministic pagination and tenant isolation.