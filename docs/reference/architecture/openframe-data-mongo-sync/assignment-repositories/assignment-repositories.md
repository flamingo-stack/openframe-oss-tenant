# Assignment Repositories

## Purpose

The Assignment Repositories module provides tenant-aware MongoDB persistence operations for item assignments. An assignment associates an item, such as a managed object or operational resource, with a target identified by an `AssignmentTargetType` and target identifier.

This module is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync` and is consumed by OpenFrame OSS Tenant at version `7.0.11`. It contains a repository contract and its MongoDB implementation:

- [`CustomItemAssignmentRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepository.java) defines assignment queries and pagination operations.
- [`CustomItemAssignmentRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepositoryImpl.java) implements those operations with Spring Data MongoDB, tenant-aware repository support, and keyset pagination.

The module does not define HTTP endpoints, message consumers, or assignment domain objects. It supplies the data-access boundary used by higher-level services.

## Architectural Position

The repository sits between assignment-oriented application services and the tenant-aware MongoDB infrastructure provided by the OpenFrame OSS Library. The implementation is activated only when tenant isolation is enabled.

```mermaid
flowchart LR
    Service["Assignment Application Service"] --> Contract["Custom Item Assignment Repository"]
    Contract --> Implementation["Custom Item Assignment Repository Implementation"]
    Implementation --> Support["Tenant Aware Repository Support"]
    Support --> Template["Tenant Aware Mongo Template"]
    Template --> Mongo["MongoDB Item Assignment Documents"]
    Implementation --> Cursor["Cursor Position and Keyset Cursor"]
    Implementation --> Domain["Assignment Item and Target Types"]
```

### Runtime Dependency

The implementation is part of the `openframe-data-mongo-sync` library rather than a tenant-specific source file. Its source and versioned implementation are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). The tenant application assembles this library with other OpenFrame services and data modules.

`CustomItemAssignmentRepositoryImpl` extends `TenantAwareRepositorySupport` and receives a `TenantAwareMongoTemplate` through constructor injection. Consequently, normal repository operations are executed through the tenant-aware MongoDB access layer.

The class is guarded by the following Spring Boot condition:

```java
@ConditionalOnProperty(
    name = "openframe.tenant-isolation.enabled",
    havingValue = "true"
)
```

When the property is not enabled, this concrete implementation is not registered by Spring.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `CustomItemAssignmentRepository` | Defines the assignment query contract, cursor creation, counting, reverse lookup, sort validation, and default sort behavior. |
| `CustomItemAssignmentRepositoryImpl` | Builds MongoDB queries, applies tenant criteria, performs aggregation, validates cursors, and executes stable keyset pagination. |
| `TenantAwareRepositorySupport` | Supplies common tenant-aware repository behavior and access to the configured MongoDB template. |
| `TenantAwareMongoTemplate` | Executes MongoDB reads, counts, and aggregations within the tenant-aware data-access configuration. |
| `ItemAssignment` | Represents the persisted assignment row returned by repository queries. |
| `AssignmentItemType` | Identifies the type of item being assigned when reverse lookups are performed. |
| `AssignmentTargetType` | Identifies the target category used to filter and group assignments. |
| `CursorPosition` and `KeysetCursor` | Represent pagination anchors and preserve sort direction and row identity between requests. |

## Repository Contract

The repository exposes the following operations.

### Find Assignments With a Cursor

`findAssignmentsWithCursor` returns a page of `ItemAssignment` records for an item and target type. It accepts:

- `itemId`, the item whose assignments are requested.
- `targetType`, the target category to match.
- `search`, an optional display-name filter.
- `sortField` and `sortDirection`, which control ordering.
- `position`, the current cursor position.
- `backward`, which reverses the fetch direction for backward traversal.
- `limit`, the maximum number of records returned.

The query always matches the requested `itemId` and `targetType`. If `search` contains text, leading and trailing whitespace is removed and the remaining value is matched case-insensitively against `displayName` using a quoted regular expression. Quoting the search value prevents regular-expression metacharacters from changing the intended search semantics.

### Create a Keyset Cursor

`keysetCursor` converts an `ItemAssignment` row into a `KeysetCursor`. The cursor carries the selected sort field, sort direction, the row's sort value where applicable, and the MongoDB identifier used as a tie-breaker.

The implementation supports cursor values for:

- `displayName`, represented as a string value.
- `createdAt`, represented as an instant value.
- `_id`, represented by the row identifier.

Unknown sort fields receive a cursor with no additional sort value, although callers should validate sort fields with `isSortableField` before issuing a paginated query.

### Count Assignments

`countAssignments` applies the same item, target-type, and optional display-name filters as the page query and returns the matching count. It does not return assignment records.

### Count by Target Type

`countByItemIdGroupedByTargetType` runs a MongoDB aggregation for one item:

1. Match the tenant criteria and the `itemId`.
2. Group records by `targetType`.
3. Count each group.
4. Project the grouped type and count into a result document.
5. Convert recognized string values to `AssignmentTargetType` keys in an `EnumMap`.

Unknown target type values are ignored and logged as warnings rather than causing the entire aggregation to fail.

### Find Item IDs by Target

`findItemIdsByTarget` performs the reverse lookup. It matches `targetType`, `targetId`, and `itemType`, projects only `itemId`, and returns the item identifiers from matching assignments.

### Validate Sorting

`isSortableField` accepts only non-null values whose trimmed form is one of the supported sortable fields:

- `createdAt`
- `displayName`

`getDefaultSortField` returns `createdAt`.

## Data Access Flow

```mermaid
sequenceDiagram
    participant Caller as "Assignment Service"
    participant Repository as "Assignment Repository"
    participant Query as "Mongo Query Builder"
    participant Mongo as "Tenant Aware MongoDB"

    Caller->>Repository: Request assignment page
    Repository->>Query: Build item and target filters
    Query->>Query: Add optional display name search
    Query->>Query: Resolve cursor anchor and fetch direction
    Query->>Query: Add stable sort with identifier tie break
    Query->>Mongo: Execute limited tenant aware query
    Mongo-->>Repository: Return assignment rows
    Repository-->>Caller: Return assignment page
    Caller->>Repository: Create cursor from final row
    Repository-->>Caller: Return keyset cursor
```

## Keyset Pagination

The implementation uses keyset pagination instead of offset pagination. Each page is ordered by the requested sort field and then `_id` in the same direction. The identifier tie-breaker makes ordering deterministic when multiple assignments have the same display name or creation time.

### Direction Handling

The requested direction is `DESC` only when the supplied sort direction equals `DESC`, ignoring case. Every other value resolves to ascending order. The implementation then calculates the actual fetch direction by comparing the requested direction with the `backward` flag.

This allows a caller to request the previous page without relying on database offsets. For a descending fetch, values before the cursor use less-than comparisons; for an ascending fetch, values after the cursor use greater-than comparisons.

### Cursor Types

The cursor anchor can be one of the following:

- `CursorPosition.None`, meaning that no anchor criterion is added.
- `KeysetCursor`, which must match the requested sort field and direction.
- `CursorPosition.RowId`, which is converted into a keyset anchor by loading the referenced assignment when necessary.
- `CursorPosition.Unrecognised`, which causes `InvalidCursorException`.

A row identifier must be a valid MongoDB `ObjectId`. Invalid identifiers cause `InvalidCursorException` rather than producing an unsafe query.

### Null Sort Values

The keyset criteria account for null values in the selected sort field. When a cursor has a null sort value, the implementation restricts comparison to the null group and its identifier ordering. For descending traversal, null-valued records are also included after the non-null value range according to the repository's ordering rules.

If a row referenced by a row-id cursor cannot be found, the implementation can fall back to an identifier anchor for `createdAt`. For other missing-row sort fields, it rejects the cursor with `InvalidCursorException`.

## MongoDB Query Model

The implementation uses the following persisted field names:

| Field | Usage |
| --- | --- |
| `itemId` | Filters assignments belonging to an item and is returned by reverse lookups. |
| `itemType` | Filters reverse lookups by assignment item category. |
| `targetType` | Filters pages and groups count results. |
| `targetId` | Identifies the target in reverse lookups. |
| `displayName` | Supports case-insensitive search and optional sorting. |
| `createdAt` | Default sort field and supported cursor value. |
| `_id` | MongoDB row identifier and deterministic sort tie-breaker. |

The page query applies a limit after adding filters, cursor criteria, and sort order. The count query uses the same base filters but does not apply pagination. The grouped count uses an aggregation pipeline rather than a normal count query.

## Error And Compatibility Behavior

The module deliberately treats malformed pagination state as an invalid request at the repository boundary:

- An unrecognized cursor position throws `InvalidCursorException`.
- A cursor whose sort field or direction does not match the request is rejected by `KeysetCursor.requireSort`.
- A cursor or row identifier that is not a valid MongoDB `ObjectId` throws `InvalidCursorException`.
- A missing cursor row can only use the documented `createdAt` fallback; other unsupported cases are rejected.
- Unknown grouped target type values are logged and skipped.

The implementation also normalizes sort direction by treating only `DESC` as descending. Callers should use `isSortableField` and `getDefaultSortField` to keep API-level pagination validation aligned with repository behavior.

## Tenant Isolation Considerations

Tenant isolation is a runtime prerequisite for the implementation. The concrete class is conditional on `openframe.tenant-isolation.enabled=true`, extends tenant-aware repository support, and uses `TenantAwareMongoTemplate` for database operations.

The grouped count explicitly adds `tenantCriteria()` to its aggregation match stage. The regular query methods rely on the tenant-aware repository infrastructure and template to apply the active tenant boundary. Consumers should therefore invoke the repository inside the correctly initialized tenant context and should not bypass the tenant-aware template with a separate MongoDB client.

## Operational Summary

At runtime, Assignment Repositories supports three principal access patterns:

1. **Paginated item assignments**: filter by item and target type, optionally search by display name, then traverse stable pages with keyset cursors.
2. **Assignment summaries**: count all matching assignments or group an item's assignments by target type.
3. **Reverse target lookup**: find item identifiers associated with a specific typed target.

The module is intentionally narrow. It owns persistence query construction and cursor semantics, while assignment orchestration, authorization, transport concerns, and domain-specific workflows remain in higher-level OpenFrame services.

## Source And Version

- Artifact: `com.openframe.oss:openframe-data-mongo-sync`
- Consumed version: `7.0.11`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- Contract source: [CustomItemAssignmentRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepository.java)
- Implementation source: [CustomItemAssignmentRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/assignment/CustomItemAssignmentRepositoryImpl.java)
