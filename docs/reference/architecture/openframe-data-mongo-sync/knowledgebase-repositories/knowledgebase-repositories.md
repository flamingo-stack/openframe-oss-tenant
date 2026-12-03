# Knowledgebase Repositories

The Knowledgebase Repositories module defines the custom persistence contract for querying knowledge-base folders and articles. It is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and is consumed by the tenant services that need ordered, filtered, and cursor-based knowledge-base access.

The module contains one documented core component:

- `CustomKnowledgeBaseItemRepository` — a repository interface for folder and article retrieval, counts, folder-tree resolution, archived-article access, and cursor-item lookup.

The available source is maintained in the OpenFrame OSS Library: [CustomKnowledgeBaseItemRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/knowledgebase/CustomKnowledgeBaseItemRepository.java).

## Module Role

Knowledge-base items are queried through two primary views:

- **Folders**, ordered for navigation and scoped by a parent filter.
- **Articles**, ordered for recency and optionally filtered by article status.

Both views support search, optional item-ID restriction, cursor-based pagination, direction control, and a caller-provided result limit. Separate count operations let an application report totals without reusing the page query. Additional operations support archived-article views, complete article retrieval, folder-tree reconstruction, and locating the item represented by a pagination cursor.

The interface does not define the MongoDB document schema, query implementation, indexes, controller endpoints, or service-layer policies. Those concerns belong to the implementation and the consumers of this contract.

## Architecture Overview

The module sits at the persistence boundary of the knowledge-base feature. Domain-level services provide filters and pagination inputs, the repository implementation translates them into MongoDB queries, and the data layer returns `KnowledgeBaseItem` values.

```mermaid
flowchart LR
    Consumer["Knowledge-Base Consumer"] --> Contract["CustomKnowledgeBaseItemRepository"]
    Contract --> Implementation["MongoDB Repository Implementation"]
    Implementation --> Items["KnowledgeBaseItem Documents"]
    Contract --> Filters["Parent Filter, Search, IDs, Statuses"]
    Contract --> Cursor["KnowledgeBaseItemCursor"]
```

The contract is part of the `com.openframe.data.repository.knowledgebase` package and imports the knowledge-base model types `KnowledgeBaseItem` and `KnowledgeBaseArticleStatus`. The parent-filter and cursor types are used as method parameters but are not defined in the supplied component, so their internal fields and serialization rules are outside this module's documented surface.

## Component Inventory

### Custom Knowledgebase Item Repository

`CustomKnowledgeBaseItemRepository` is a Java interface. It supplies specialized operations that are more specific than a basic repository abstraction:

- Folder and article queries have distinct ordering rules.
- Forward and backward traversal are explicit through the `backward` parameter.
- Counts use the same logical filters as their corresponding page queries.
- Folder links provide the minimum data needed to resolve a hierarchy.
- Archived articles have a dedicated query family.
- A cursor item can be resolved by identifier.

The interface returns `List<KnowledgeBaseItem>` for collection queries, `long` for counts, and `Optional<KnowledgeBaseItem>` when a cursor identifier may not resolve to an item.

## Query Contract

### Folder Queries

`findFolders` returns folders after the supplied cursor in the requested fetch direction. A `null` cursor starts at the relevant end of the ordered result set.

The documented forward ordering is:

1. Folder name ascending.
2. Item identifier descending as the tie-breaker.

Name comparison is case-insensitive, and digits are compared by value. Backward traversal uses the reverse ordering. The query accepts:

- `KnowledgeBaseParentFilter parent` to scope folders by location in the hierarchy.
- `String search` for a search constraint.
- `List<String> itemIds` for optional identifier restriction.
- `KnowledgeBaseItemCursor cursor` for continuation.
- `boolean backward` for traversal direction.
- `int limit` for the maximum page size.

`countFolders` accepts the parent, search, and item-ID filters and returns the matching folder count. It does not accept a cursor, direction, or limit because it reports the total matching set rather than a page.

### Article Queries

`findArticles` returns articles after the supplied cursor in the requested fetch direction. The documented forward ordering is:

1. `updatedAt` descending.
2. Item identifier descending as the tie-breaker.

Backward traversal reverses that ordering. The optional status list controls article-state filtering. When statuses are not supplied, the contract specifies that archived articles are excluded.

The method accepts the same parent, search, item-ID, cursor, direction, and limit inputs as `findFolders`, plus `List<KnowledgeBaseArticleStatus> statuses`.

`countArticles` applies the parent, search, item-ID, and status filters and returns the number of matching articles. Like `countFolders`, it is not a paginated operation.

### Archived Articles

`findArchivedArticles` provides a dedicated paginated query for archived articles. It supports search, item-ID restriction, cursor traversal, direction, and a page limit. `countArchivedArticles` returns the matching archived-article count for the search and item-ID filters.

The separate archived operations make the default article behavior explicit: ordinary article queries omit archived articles unless a caller uses the archived-specific operations or supplies a status selection that includes them.

### Hierarchy and Cursor Support

`findFolderLinks` returns every folder with only its identifier and parent identifier loaded. This is an intentionally narrow projection intended for resolving a folder subtree without loading complete folder records.

`findAllArticles` returns all articles without pagination parameters. It is suitable for workflows that explicitly need the complete article set, but callers should consider the potential cost of an unbounded result before using it in request paths.

`findCursorItem` resolves a cursor item by its string identifier and returns an `Optional`. An empty result represents an identifier that does not resolve to a knowledge-base item; the interface does not specify whether that is caused by deletion, visibility rules, or an invalid identifier.

## Query Flow

The typical paginated flow is a continuation-token style interaction: a consumer supplies filters and an optional cursor, receives a page of items, and uses a subsequent cursor to request the next or previous page.

```mermaid
sequenceDiagram
    participant Consumer as Knowledge-Base Consumer
    participant Repository as Repository Contract
    participant Store as MongoDB Store
    Consumer->>Repository: Request folders or articles with filters
    Repository->>Store: Execute ordered cursor query
    Store-->>Repository: Matching item page
    Repository-->>Consumer: List of KnowledgeBaseItem values
    Consumer->>Repository: Request count with the same logical filters
    Repository->>Store: Execute count query
    Store-->>Repository: Matching item count
    Repository-->>Consumer: long count
```

A `null` cursor begins traversal from the end implied by the requested direction. A non-null cursor identifies the continuation position. The stable identifier tie-breaker in both primary ordering schemes makes records with equal names or timestamps deterministically traversable.

## Data and Filtering Model

The repository contract combines several independent filtering dimensions:

| Dimension | Used by | Purpose |
| --- | --- | --- |
| Parent filter | Folder and article page/count queries | Restricts items to a knowledge-base location or parent scope. |
| Search text | Folder and article page/count queries, archived-article queries | Narrows matching items by caller-provided search criteria. |
| Item IDs | Folder and article page/count queries, archived-article queries | Restricts results to a supplied identifier set. |
| Article statuses | Article page/count queries | Selects article lifecycle states. |
| Cursor | Paginated queries | Selects the continuation position. |
| Direction | Paginated queries | Chooses forward or backward traversal. |
| Limit | Paginated queries | Bounds the returned page. |

The interface deliberately keeps filtering inputs separate from pagination inputs. This allows count methods to share the logical scope of a page query without inheriting page-specific cursor and limit semantics.

## Ordering and Pagination Guarantees

The documented ordering rules are central to correct pagination:

- **Folders:** forward order is name ascending, then item identifier descending.
- **Articles:** forward order is update time descending, then item identifier descending.
- **Backward traversal:** reverses the corresponding forward order.
- **Starting position:** a `null` cursor starts at the direction's relevant boundary.
- **Deterministic ties:** the identifier tie-breaker prevents ambiguous ordering when primary sort values match.

Consumers should preserve the cursor and direction semantics supplied by the repository layer. Replacing the ordering with client-side sorting can produce duplicate or missing items between pages.

## Process Flows

### Browse Folders

```mermaid
flowchart TD
    Start["Start folder browse"] --> Build["Build parent, search, and ID filters"]
    Build --> Page["Call findFolders"]
    Page --> Results["Receive ordered folder page"]
    Results --> More{{"More pages?"}}
    More -->|"Yes"| Cursor["Create or reuse next cursor"]
    Cursor --> Page
    More -->|"No"| Complete["Complete folder browse"]
```

### Browse Articles

```mermaid
flowchart TD
    Start["Start article browse"] --> Scope["Build parent, search, IDs, and statuses"]
    Scope --> Archived{{"Archived view?"}}
    Archived -->|"No"| Active["Call findArticles"]
    Archived -->|"Yes"| ArchivedPage["Call findArchivedArticles"]
    Active --> Page["Receive ordered article page"]
    ArchivedPage --> Page
    Page --> Count["Optionally call matching count method"]
    Count --> Complete["Return page and total"]
```

### Resolve a Folder Subtree

`findFolderLinks` supports a lightweight hierarchy workflow:

1. Load folder identifiers and parent identifiers.
2. Build the parent-child relationship in the consuming service.
3. Select the subtree relevant to the requested parent.
4. Fetch detailed folder or article pages using the resulting scope.

The repository contract only guarantees the projection needed for this workflow; it does not prescribe the in-memory tree algorithm.

## Integration Boundaries

### Upstream Library

This module is supplied by the `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11`, according to the repository's dependency facts. The source file belongs to the OpenFrame OSS Library rather than the tenant repository. The tenant packages the library as part of its service ecosystem; this module's behavior therefore follows the library contract and the concrete repository configuration present at runtime.

### Persistence Layer

The interface is designed for a MongoDB-backed synchronous data layer, as indicated by its containing artifact. It exposes repository-level operations but does not specify connection settings, collection names, indexes, transaction boundaries, retry behavior, or tenant-isolation configuration. Those settings must be obtained from the surrounding data configuration and concrete implementation.

### Consumer Layer

Consumers should provide validated filter and pagination values, use the matching count method when a total is required, and handle an empty `Optional` from `findCursorItem`. They should also distinguish ordinary article browsing from archived-article browsing rather than assuming that an unqualified article query includes archived content.

## Operational Considerations

- **Page bounds:** Use a reasonable `limit`, especially for user-facing requests.
- **Stable cursors:** Keep the cursor tied to the ordering and direction used to create it.
- **Count cost:** Counts may scan a large logical result set; invoke them only when the response requires a total.
- **Unbounded retrieval:** Treat `findAllArticles` as a batch-oriented operation unless the surrounding implementation provides a safe bound.
- **Archived content:** Use the archived-specific methods when presenting or managing archived articles.
- **Hierarchy loading:** Prefer `findFolderLinks` when only parent-child relationships are needed.
- **Missing cursor items:** Treat an empty `Optional` as a normal resolution outcome and define the consumer's stale-cursor behavior explicitly.

## Extension and Maintenance Guidance

Changes to this contract can affect pagination correctness and every consumer that depends on the library artifact. In particular:

- Changing a primary sort field or tie-breaker can invalidate existing cursors.
- Changing the default article status behavior can alter the visible knowledge-base population.
- Adding a filter to a page query without adding it to the corresponding count query can make totals inconsistent.
- Expanding `findFolderLinks` beyond its minimal projection can increase hierarchy-resolution cost.
- Replacing `Optional` with a mandatory result would change stale-cursor handling for consumers.

When modifying the interface, update the concrete MongoDB implementation and verify page queries, count queries, archived views, and hierarchy resolution together.

## Summary

The Knowledgebase Repositories module is a focused persistence contract for knowledge-base navigation and article retrieval. Its most important responsibilities are deterministic folder and article ordering, bidirectional cursor pagination, matching count operations, explicit archived-article access, and lightweight folder-tree resolution. The supplied component is an interface from the OpenFrame OSS Library; implementation-specific database behavior remains outside the available source contract.
