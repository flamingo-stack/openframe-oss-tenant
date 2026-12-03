# Knowledgebase Repositories

## Overview

The Knowledgebase Repositories module defines the persistence contract for browsing and retrieving knowledge-base items. It is provided by the `openframe-data-mongo-sync` library in OpenFrame OSS Library and is consumed at runtime by this tenant through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact, version `7.0.11`.

The module exposes one repository interface, `CustomKnowledgeBaseItemRepository`. Its operations support folder navigation, article listing, archived-article retrieval, subtree resolution, counting, cursor lookup, and full-article retrieval. The contract is deliberately focused on query behavior and ordering; database configuration and document implementation are supplied by the library.

## Module Scope

The module contains one core component:

| Component | Responsibility |
| --- | --- |
| `CustomKnowledgeBaseItemRepository` | Defines read operations for folders and articles, including filtering, cursor pagination, deterministic ordering, and count queries. |

The interface is declared in the upstream library at [`CustomKnowledgeBaseItemRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/knowledgebase/CustomKnowledgeBaseItemRepository.java).

## Architectural Context

The repository sits below knowledge-base application services and above the MongoDB-backed data layer. The tenant assembles the implementation through its dependency on OpenFrame OSS Library rather than defining a tenant-local repository implementation in the supplied component set.

```mermaid
flowchart TD
    Caller["Knowledge-base application caller"] --> Contract["CustomKnowledgeBaseItemRepository"]
    Contract --> Query["Knowledge-base query implementation"]
    Query --> Documents["KnowledgeBaseItem documents"]
    Documents --> Mongo["MongoDB persistence"]
    Contract --> Types["Filters, cursors, and article statuses"]
```

### Dependency and Ownership

| Concern | Owner | Role in this module |
| --- | --- | --- |
| Repository contract | OpenFrame OSS Library | Defines the method signatures and query semantics. |
| Knowledge-base item model | OpenFrame OSS Library | Supplies `KnowledgeBaseItem` and related document types. |
| Article lifecycle filtering | OpenFrame OSS Library | Supplies `KnowledgeBaseArticleStatus`. |
| Parent and pagination constraints | OpenFrame OSS Library | Supplies `KnowledgeBaseParentFilter` and `KnowledgeBaseItemCursor`. |
| Runtime assembly | OpenFrame OSS Tenant | Consumes the library artifact at version `7.0.11`. |
| Persistence backend | Tenant deployment configuration and library data layer | Stores and queries knowledge-base documents. |

## Repository Contract

The interface returns `KnowledgeBaseItem` documents, counts matching records, resolves folder relationships, and retrieves a single cursor item. The methods can be grouped into four capabilities.

### Folder Navigation

`findFolders` returns folders under a requested parent. Its behavior includes:

- Parent filtering through `KnowledgeBaseParentFilter`.
- Optional text search through `search`.
- Optional restriction to specific identifiers through `itemIds`.
- Cursor-based pagination through `KnowledgeBaseItemCursor`.
- Forward or backward traversal through `backward`.
- Caller-selected page size through `limit`.
- Forward ordering by name ascending and `_id` descending.
- Case-insensitive name comparison with numeric digit-aware ordering.
- Reverse ordering when traversing backward.

`countFolders` applies the same parent, search, and identifier constraints without pagination and returns the matching folder count.

### Article Browsing

`findArticles` returns non-archived articles by default. Callers can optionally provide `statuses` to select specific article states. It supports the same parent, search, identifier, cursor, direction, and limit controls as folder retrieval.

Forward article ordering is:

1. `updatedAt` descending, so recently changed articles appear first.
2. `_id` descending as a deterministic tie-breaker.

Backward retrieval uses the reverse of that ordering. When `statuses` is absent, archived articles are excluded by contract.

`countArticles` counts articles using the parent, search, identifier, and optional status constraints. It does not accept a cursor or limit because it represents the full matching result set.

### Archived Article Retrieval

`findArchivedArticles` provides a dedicated archived-article query. It accepts search and identifier filters, cursor pagination, direction, and a page limit. Unlike `findArticles`, it does not accept a parent filter or status list in the exposed signature.

`countArchivedArticles` returns the total number of archived articles matching the supplied search and identifier filters.

### Tree Resolution and Cursor Support

`findFolderLinks` returns every folder with only its identifier and parent identifier loaded. This reduced projection is intended for resolving a folder subtree without loading complete folder documents.

`findAllArticles` returns all articles without pagination parameters. It is suitable for workflows that need the complete article set, but the supplied contract does not specify an ordering guarantee for this method.

`findCursorItem` resolves a single `KnowledgeBaseItem` by identifier and returns `Optional.empty()` when no matching item exists. Cursor-aware callers can use this operation to validate or recover the item represented by a cursor.

## Method Matrix

| Method | Result | Filters and controls | Ordering or projection |
| --- | --- | --- | --- |
| `findFolders` | `List<KnowledgeBaseItem>` | Parent, search, IDs, cursor, direction, limit | Name ascending and `_id` descending forward; reversed backward. |
| `countFolders` | `long` | Parent, search, IDs | Count only. |
| `findArticles` | `List<KnowledgeBaseItem>` | Parent, search, IDs, statuses, cursor, direction, limit | `updatedAt` descending and `_id` descending forward; reversed backward; archived articles excluded when statuses are absent. |
| `countArticles` | `long` | Parent, search, IDs, statuses | Count only. |
| `findFolderLinks` | `List<KnowledgeBaseItem>` | None | Only folder ID and parent ID are loaded. |
| `findArchivedArticles` | `List<KnowledgeBaseItem>` | Search, IDs, cursor, direction, limit | Cursor-based archived-article retrieval; exact ordering follows the implementation contract. |
| `countArchivedArticles` | `long` | Search, IDs | Count only. |
| `findAllArticles` | `List<KnowledgeBaseItem>` | None | Complete article set; no ordering guarantee is stated in the interface. |
| `findCursorItem` | `Optional<KnowledgeBaseItem>` | Item ID | Single-item lookup. |

## Query and Pagination Flow

The repository uses cursor-based pagination rather than offset-based pagination for the paged folder and article operations. A caller supplies a cursor, a direction, and a limit. A null cursor means traversal begins at the corresponding end of the ordered result set.

```mermaid
flowchart LR
    Request["Knowledge-base list request"] --> Filter["Parent, search, ID, and status filters"]
    Filter --> Cursor["Cursor and direction"]
    Cursor --> Query["Repository query"]
    Query --> Page["Ordered page of KnowledgeBaseItem"]
    Page --> Next["Next cursor or end of results"]
    Query --> Count["Optional count query"]
```

### Cursor Semantics

For `findFolders` and `findArticles`:

- A null cursor starts at the beginning or end implied by the requested direction.
- The cursor identifies the position after which the next page is selected.
- The `backward` flag reverses the fetch direction and ordering.
- Stable secondary ordering by `_id` prevents ambiguous positioning when primary sort values match.
- `limit` controls the maximum number of returned items.

The interface does not define cursor serialization, validation, or token transport. Those concerns belong to the caller and the associated library types.

## Folder Tree Resolution

Folder navigation can be implemented as a two-stage process. First, a caller obtains the lightweight folder links. Next, it uses parent identifiers to determine descendants and requests detailed folder pages through `findFolders`.

```mermaid
sequenceDiagram
    participant Caller as Knowledge-base caller
    participant Repo as Repository contract
    participant Store as MongoDB data layer
    Caller->>Repo: findFolderLinks()
    Repo->>Store: Load folder IDs and parent IDs
    Store-->>Repo: Folder links
    Repo-->>Caller: Folder relationship graph
    Caller->>Repo: findFolders(parent, search, IDs, cursor, direction, limit)
    Repo->>Store: Query detailed folder page
    Store-->>Repo: Ordered folders
    Repo-->>Caller: Folder page
```

The reduced folder projection limits data transfer for subtree discovery. Full item retrieval remains available through the paged folder query when the caller needs display or editing data.

## Article Lifecycle Retrieval

The article methods separate active browsing from archive browsing. The normal article query excludes archived articles when no explicit status list is supplied. Archived articles have dedicated retrieval and count methods, allowing archive views to remain separate from the default knowledge-base experience.

```mermaid
flowchart TD
    Start["Article query"] --> StatusCheck{"Status filter supplied?"}
    StatusCheck -->|"No"| Active["Find non-archived articles"]
    StatusCheck -->|"Yes"| Statuses["Find articles matching statuses"]
    Start --> Archive["Dedicated archived-article query"]
    Active --> Sort["Sort by updatedAt and _id"]
    Statuses --> Sort
    Archive --> ArchivePage["Return archived page"]
    Sort --> Result["Return article page"]
```

## Search, Filtering, and Determinism

The contract exposes several independent filtering dimensions:

- `KnowledgeBaseParentFilter` scopes folders and articles to a location in the knowledge-base hierarchy.
- `search` narrows folder or article results by the implementation's knowledge-base search behavior.
- `itemIds` restricts results to a supplied set of item identifiers.
- `KnowledgeBaseArticleStatus` selects article lifecycle states when status filtering is needed.

The interface documents deterministic ordering for paged folders and articles. Folder names are compared case-insensitively and with digit-aware value comparison. Article pages use update time followed by descending identifier. These tie-breakers are important for repeatable cursor traversal.

## Integration Considerations

### Runtime Dependency

The tenant consumes the repository through the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, pinned at version `7.0.11`. The implementation, MongoDB mapping, and supporting knowledge-base document types therefore evolve with the library version selected by the tenant.

### Data Access Expectations

Callers should:

- Use the count methods when a total is needed instead of counting a retrieved page.
- Preserve the requested ordering and cursor direction between page requests.
- Treat `Optional.empty()` from `findCursorItem` as a missing or stale cursor target.
- Use `findFolderLinks` for hierarchy discovery when complete folder documents are unnecessary.
- Use the dedicated archived methods for archive views rather than relying on an implicit status convention.

### Boundary of This Module

The supplied component defines no HTTP endpoint, message consumer, command handler, write operation, or business workflow. It is a read-oriented persistence contract. API controllers, data fetchers, services, and other application modules are responsible for translating external requests into repository filters and shaping repository results for clients.

## Operational Notes

- Query performance depends on the MongoDB indexes and implementation supplied by the upstream data library; index definitions are not present in this component.
- Large result sets should use the paged methods instead of `findAllArticles` unless a complete snapshot is explicitly required.
- Cursor-based traversal should use the same filter set for all pages. Changing filters while reusing a cursor can produce missing or duplicated results.
- Counts may be more expensive than page retrieval because they evaluate the complete matching set.
- Archived and active article views should be treated as separate query paths because their contracts differ.

## Summary

Knowledgebase Repositories provides a focused read contract for the knowledge-base data model. `CustomKnowledgeBaseItemRepository` combines hierarchical folder navigation, deterministic cursor pagination, article status filtering, archive-specific retrieval, lightweight folder-link projection, and cursor-item lookup. OpenFrame OSS Tenant receives this capability from OpenFrame OSS Library through the `openframe-data-mongo-sync` dependency rather than implementing the repository locally.
