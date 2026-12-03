# Knowledgebase Repositories

The Knowledgebase Repositories module defines the persistence contract for querying knowledge-base folders and articles in MongoDB. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact, pinned by OpenFrame OSS Tenant at version `7.0.11`.

The module contains one core component: `CustomKnowledgeBaseItemRepository`. The interface centralizes list, count, hierarchy, archive, and cursor-resolution operations for knowledge-base items. It does not implement storage directly; a MongoDB repository adapter supplies the implementation at runtime.

## Module Scope

Knowledge-base items are handled in two primary categories:

- **Folders**, which are listed using a name-based order and can be resolved as a hierarchy.
- **Articles**, which are listed using an update-time order, filtered by publication status, and optionally separated from archived content.

The repository also exposes cursor-based pagination in both directions. This allows callers to request stable pages without relying on offset pagination, while preserving the ordering rules defined by the data layer.

The source interface is available in the OpenFrame OSS Library:

[CustomKnowledgeBaseItemRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/knowledgebase/CustomKnowledgeBaseItemRepository.java)

## Architecture Overview

The module sits between knowledge-base application services and the MongoDB persistence layer. The application supplies parent, search, item-identifier, status, cursor, direction, and page-size criteria. The repository implementation translates those criteria into MongoDB queries and returns `KnowledgeBaseItem` records or counts.

```mermaid
flowchart LR
    Application["Knowledgebase application services"] --> Contract["CustomKnowledgeBaseItemRepository"]
    Contract --> Adapter["MongoDB repository implementation"]
    Adapter --> Documents["KnowledgeBaseItem documents"]
    Adapter --> MongoDB["MongoDB"]
    Contract --> QueryTypes["Parent filters, cursors, and article statuses"]
```

The interface belongs to the `openframe-data-mongo-sync` library rather than to an application service. This separation keeps persistence-specific query behavior reusable by the API, management, and test-service layers that consume the library’s data contracts.

## Component Inventory

| Component | Type | Responsibility |
| --- | --- | --- |
| `CustomKnowledgeBaseItemRepository` | Java interface | Defines custom knowledge-base queries that extend the standard repository capabilities. |
| `KnowledgeBaseItem` | Domain document type | Represents a folder or article returned by the repository. |
| `KnowledgeBaseParentFilter` | Query value type | Describes the parent or root scope in which folders and articles are searched. |
| `KnowledgeBaseItemCursor` | Pagination value type | Identifies the position from which a page is read. |
| `KnowledgeBaseArticleStatus` | Article status type | Restricts article queries to selected lifecycle states. |

Only the repository interface is part of this module’s supplied component set. The supporting types are referenced by its method signatures and are owned by the library’s knowledge-base data model.

## Repository Contract

### Folder Queries

`findFolders` returns folders in a parent scope. Its behavior is controlled by:

- `parent`, which limits the query to a parent or root location.
- `search`, which supplies the folder search text.
- `itemIds`, which optionally restricts results to selected item identifiers.
- `cursor`, which marks the page boundary. A null cursor starts at the relevant end of the ordered result set.
- `backward`, which reverses the fetch direction.
- `limit`, which caps the number of returned folders.

Forward folder ordering is:

1. Folder name ascending.
2. Item identifier descending as a tie-breaker.

The name comparison is case-insensitive and treats digits by value. Backward traversal uses the reverse of this ordering. The identifier tie-breaker is important because it makes pages deterministic when folders have equal or equivalent names.

`countFolders` accepts the same filtering dimensions that affect folder membership, except for pagination. It returns the total number of matching folders.

### Article Queries

`findArticles` returns articles in a parent scope. It supports the same parent, search, item-identifier, cursor, direction, and limit concepts as folder listing, with an additional `statuses` filter.

Forward article ordering is:

1. `updatedAt` descending.
2. Item identifier descending as a tie-breaker.

Backward traversal uses the reverse ordering. When `statuses` is not supplied, the query excludes archived articles. This default prevents archived content from appearing in ordinary article browsing while still allowing explicit lifecycle filtering when required.

`countArticles` returns the number of articles matching the supplied parent, search, identifier, and status filters. It does not apply cursor or limit pagination.

### Archived Article Queries

`findArchivedArticles` is the dedicated archived-content listing operation. It supports search, item-identifier filtering, cursor pagination, direction, and a result limit.

`countArchivedArticles` returns the matching archived-article count without pagination. Keeping archived operations separate from ordinary article operations makes the default active-article behavior explicit and gives administrative or maintenance flows a direct way to inspect archived content.

### Hierarchy Resolution

`findFolderLinks` returns every folder with only its identifier and parent identifier loaded. This is a deliberately narrow projection intended for subtree resolution. A caller can use the folder-link set to construct or traverse a hierarchy without loading full folder documents.

The reduced projection has two benefits:

- It minimizes the amount of data read when only ancestry or descendants are needed.
- It separates hierarchy construction from full folder rendering and article retrieval.

### Cursor Resolution

`findCursorItem` resolves a single knowledge-base item by identifier and returns an `Optional<KnowledgeBaseItem>`.

This operation supports cursor handling and boundary validation. A caller can resolve the item associated with a cursor before constructing the next or previous page, and the empty result communicates that the referenced item is no longer available.

## Query and Pagination Flow

The repository uses keyset-style pagination. The cursor represents a position in the ordered result set rather than a numeric offset. The implementation can therefore compare the cursor against the query’s sort keys and retrieve the next or previous slice.

```mermaid
flowchart TD
    Request["List request"] --> Filters["Build parent, search, ID, and status filters"]
    Filters --> CursorCheck{{"Cursor supplied?"}}
    CursorCheck -->|"No"| Boundary["Select the beginning of the requested direction"]
    CursorCheck -->|"Yes"| Resolve["Resolve cursor item"]
    Resolve --> Compare["Compare ordered fields and item ID"]
    Boundary --> Sort["Apply folder or article ordering"]
    Compare --> Sort
    Sort --> Direction{{"Backward fetch?"}}
    Direction -->|"No"| Forward["Read forward page"]
    Direction -->|"Yes"| Backward["Read reverse page"]
    Forward --> Limit["Apply limit"]
    Backward --> Limit
    Limit --> Result["Return knowledge-base items"]
```

The documented sort keys provide stable ordering:

| Query family | Primary key | Tie-breaker | Default archive behavior |
| --- | --- | --- | --- |
| Folders | Name ascending in forward mode | Item identifier descending | Not applicable |
| Articles | `updatedAt` descending in forward mode | Item identifier descending | Excludes archived articles when statuses are absent |
| Archived articles | Article ordering used by the archived query | Item identifier where applicable | Includes archived content by definition |

## Component Interaction

The interface groups related operations into a consistent repository API. Listing methods return records, count methods return cardinality, and hierarchy or cursor methods return narrowly focused data needed by higher-level workflows.

```mermaid
sequenceDiagram
    participant Service as Knowledgebase service
    participant Repo as CustomKnowledgeBaseItemRepository
    participant Store as MongoDB adapter

    Service->>Repo: findFolders(parent, search, IDs, cursor, direction, limit)
    Repo->>Store: Execute folder query with stable ordering
    Store-->>Repo: Folder page
    Repo-->>Service: List of folders

    Service->>Repo: countArticles(parent, search, IDs, statuses)
    Repo->>Store: Execute article count query
    Store-->>Repo: Matching count
    Repo-->>Service: Article count

    Service->>Repo: findFolderLinks()
    Repo->>Store: Read folder ID and parent ID projection
    Store-->>Repo: Folder links
    Repo-->>Service: Hierarchy links
```

## Data Flow by Use Case

### Browse Folders

1. A caller supplies the parent scope and optional search or identifier filters.
2. The repository applies the name-based ordering.
3. If a cursor is present, the repository starts past the cursor in the requested direction.
4. The repository returns at most `limit` folders.
5. A separate count operation can provide the total matching folder count.

### Browse Active Articles

1. A caller supplies a parent scope and optional search or identifier filters.
2. The repository applies the requested article statuses, or excludes archived articles when no statuses are supplied.
3. The repository orders results by most recently updated first in forward mode.
4. Cursor comparison selects the next or previous page.
5. The repository returns a bounded article page and can separately provide its count.

### Browse Archived Articles

1. A caller uses the archived-specific query.
2. Search and identifier filters narrow the archived set.
3. Cursor and direction determine the page boundary.
4. The repository returns the requested archived page or count.

### Resolve a Subtree

1. A caller loads the lightweight folder-link projection.
2. The caller maps each folder identifier to its parent identifier.
3. The resulting graph is traversed to identify descendants or ancestors.
4. Full item queries can then load the records needed for presentation or processing.

## Integration Boundaries

### Upstream Library

The implementation contract is provided by the OpenFrame OSS Library’s `openframe-data-mongo-sync` module. OpenFrame OSS Tenant consumes the library artifact rather than redefining this repository interface locally.

The repository therefore inherits the library’s data-model and MongoDB conventions, including the `KnowledgeBaseItem` document type and the cursor and parent-filter value types. Changes to those types can affect every method in this interface.

### MongoDB Persistence

The method names and projections indicate a MongoDB-oriented persistence boundary:

- Full item queries return `KnowledgeBaseItem` documents.
- Folder hierarchy resolution uses a reduced field projection.
- Count operations avoid returning item documents.
- Cursor queries depend on database-side ordering and comparison of the documented sort keys.

The interface does not expose collection names, indexes, aggregation stages, or transaction behavior. Those details belong to the repository implementation and its MongoDB configuration.

### Application Services

Application services should use the repository methods according to their query intent rather than reconstructing equivalent filters independently. In particular:

- Use the dedicated archived methods for archived content.
- Preserve the supplied cursor and direction when fetching adjacent pages.
- Use count methods only for counts, not to infer page contents.
- Use `findFolderLinks` when building a hierarchy instead of loading complete folder documents solely to obtain parent relationships.

## Operational Considerations

### Stable Ordering

The tie-breaker on the item identifier is part of the pagination contract. Implementations must preserve it when changing query construction; ordering only by folder name or update time can cause duplicate or skipped records between pages.

### Direction Reversal

Backward queries are not simply a request for the same forward page in reverse. They use the reverse of the documented ordering and must interpret the cursor consistently with that direction. Callers should treat the returned page as an ordered result from the requested traversal direction.

### Missing Cursor Items

`findCursorItem` can return an empty `Optional`. This can occur when a previously visible item has been removed or is no longer readable. Cursor-consuming workflows should handle that condition explicitly rather than assuming that every cursor remains resolvable indefinitely.

### Archived Content

The absence of a status filter has defined behavior: archived articles are excluded from ordinary article queries. Code that needs all lifecycle states should pass explicit statuses or use the archived-specific operations as appropriate.

### Query Limits

The interface accepts a caller-provided `limit`; validation and maximum-page policies are not visible in the supplied component. Such policies should be enforced by the service or repository implementation rather than assumed from the interface alone.

## Testing Guidance

Tests for integrations using this module should cover:

- Folder ordering by case-insensitive name.
- Numeric behavior in folder names.
- Identifier tie-breaking for equal folder names or equal article update times.
- Forward and backward cursor traversal.
- Empty and missing cursor-item behavior.
- Default exclusion of archived articles.
- Explicit article-status filtering.
- Archived article listing and counting.
- Folder-link projection and subtree reconstruction.
- Count results matching the corresponding non-paginated filters.

Because the supplied component is an interface and no implementation or test component was provided here, storage-specific details such as indexes and exact MongoDB query shapes should be verified in the library implementation before documenting or changing them.

## Change Impact

Changes to `CustomKnowledgeBaseItemRepository` can affect:

- Knowledge-base list endpoints and their pagination contracts.
- Article and folder count displays.
- Archived-content administration flows.
- Hierarchy and subtree resolution.
- MongoDB repository implementations supplied by the OpenFrame OSS Library.
- Consumers compiled against `com.openframe.oss:openframe-data-mongo-sync`.

The code-graph snapshot identifies the interface in the OpenFrame OSS Library, but its repository coverage is partial. An empty caller list must therefore not be interpreted as proof that no application consumes the contract.

## Summary

Knowledgebase Repositories is a focused persistence contract for knowledge-base navigation and retrieval. Its key responsibilities are stable folder and article ordering, bidirectional cursor pagination, explicit active-versus-archived article behavior, efficient folder hierarchy loading, and cursor-item resolution. The module remains intentionally storage-facing: it defines what the data layer can query while leaving application orchestration and MongoDB implementation details to the surrounding OpenFrame services and library infrastructure.
