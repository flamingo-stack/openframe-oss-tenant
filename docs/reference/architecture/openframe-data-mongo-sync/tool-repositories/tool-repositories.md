# Tool Repositories

## Overview

The Tool Repositories module is the MongoDB persistence boundary for integrated-tool catalog queries. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact and is used by the OpenFrame tenant at version `7.0.11`.

The module contains a custom repository contract and its Spring Data MongoDB implementation. Together, they provide filtered and searchable reads of `IntegratedTool` documents, controlled sorting, and distinct-value lookups for tool metadata. The module does not define the integrated-tool document itself; that model is provided by the library's shared MongoDB document model.

Source files:

- [CustomIntegratedToolRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepository.java)
- [CustomIntegratedToolRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepositoryImpl.java)

## Responsibilities

The module is responsible for four related concerns:

1. **Query construction** — Converts a `ToolQueryFilter` and optional search text into a MongoDB `Query`.
2. **Tool retrieval** — Loads matching `IntegratedTool` documents with or without sorting.
3. **Metadata discovery** — Returns sorted, non-null distinct values for type, category, and platform category.
4. **Sort validation support** — Exposes the allowed sort fields and the default sort field to callers that validate request parameters.

The implementation is deliberately focused on read-side catalog behavior. Creation, updates, agent installation, and tool execution are handled by other OpenFrame services and are outside this repository fragment.

## Architecture Overview

The module follows a small adapter pattern: application services depend on the custom repository interface, while the implementation translates that interface into `MongoTemplate` operations.

```mermaid
flowchart LR
    Consumer["Tool catalog consumer"] --> Contract["CustomIntegratedToolRepository"]
    Contract --> Implementation["CustomIntegratedToolRepositoryImpl"]
    Implementation --> Query["MongoDB Query"]
    Query --> Mongo["MongoTemplate"]
    Mongo --> Documents["IntegratedTool documents"]
    Filter["ToolQueryFilter and search text"] --> Implementation
    Sort["Sort field and direction"] --> Implementation
```

The broader library exposes integrated-tool data through higher-level API and management services. For example, the library's API data-fetching layer defines an `integratedTools` operation that accepts a tool filter, search text, and sort input. The Tool Repositories module supplies the persistence operation beneath that service layer; it does not own the API contract.

## Components

### Custom Integrated Tool Repository

`CustomIntegratedToolRepository` is the repository extension contract. It declares operations for:

- Building a reusable MongoDB query from filters and search text.
- Finding tools with filters.
- Finding tools with filters and an explicit sort.
- Listing distinct tool types.
- Listing distinct tool categories.
- Listing distinct platform categories.
- Checking whether a requested field is sortable.
- Returning the default sort field.

The contract keeps query semantics separate from callers such as API services, management services, and tests. This allows those callers to request catalog behavior without depending directly on `MongoTemplate` or MongoDB criteria construction.

### Custom Integrated Tool Repository Implementation

`CustomIntegratedToolRepositoryImpl` is a Spring `@Repository` backed by a required `MongoTemplate`. It implements all query and metadata operations declared by the contract.

The implementation defines these sorting policies:

- Sortable fields are `_id`, `name`, `type`, `category`, and `enabled`.
- The default sort field is `_id`.
- Any direction equal to `DESC`, ignoring case, is descending.
- Every other direction is treated as ascending.
- When sorting by a field other than `_id`, `_id` is added as a secondary sort key in the same direction.

The secondary `_id` ordering provides deterministic ordering when multiple tools have the same value in the requested primary field.

## Query Behavior

### Structured Filters

When a `ToolQueryFilter` is present, the implementation adds equality criteria for each non-null filter value:

| Filter property | MongoDB field | Match behavior |
|---|---|---|
| `enabled` | `enabled` | Exact equality |
| `type` | `type` | Exact equality |
| `category` | `category` | Exact equality |
| `platformCategory` | `platformCategory` | Exact equality |

A null filter is valid and produces no structured criteria.

### Text Search

When search text is non-null and not blank, the implementation searches both `name` and `description` using a case-insensitive regular expression. The user-provided value is passed through `Pattern.quote`, so it is treated as literal search text rather than executable regular-expression syntax.

The name and description conditions are combined with an OR expression, then added to the query alongside any structured filters. Consequently, structured filters and text search are combined with AND semantics, while name versus description matching uses OR semantics.

```mermaid
flowchart TD
    Start["Build tool query"] --> FilterCheck{"Structured filter present?"}
    FilterCheck -->|"yes"| AddFilters["Add non-null equality criteria"]
    FilterCheck -->|"no"| SearchCheck{"Search text non-blank?"}
    AddFilters --> SearchCheck
    SearchCheck -->|"yes"| Quote["Quote search text"]
    SearchCheck -->|"no"| Ready["Return query"]
    Quote --> TextCriteria["Match name OR description, case-insensitively"]
    TextCriteria --> Ready
```

### Retrieval Without Explicit Sorting

`findToolsWithFilters` builds the query and calls `MongoTemplate.find` for `IntegratedTool.class`. It does not add a sort clause. The resulting order is therefore the order returned by MongoDB for that query and should not be treated as a stable presentation order unless a caller requests sorting.

### Retrieval With Sorting

`findToolsWithFiltersAndSort` reuses the same query construction logic and adds a sort clause. Sorting by `_id` uses only `_id`. Sorting by another field uses the requested field followed by `_id` as a tie-breaker.

The repository exposes `isSortableField` so an upstream service can reject unsupported fields before invoking a sorted query. The implementation itself does not silently map arbitrary input to a permitted field; callers should use the validation method as part of request handling.

### Distinct Metadata

The three distinct-value methods query MongoDB using `findDistinct`:

- `findDistinctTypes` reads `type`.
- `findDistinctCategories` reads `category`.
- `findDistinctPlatformCategories` reads `platformCategory`.

Each method removes null values and sorts the result lexicographically before returning it. These methods are suitable for building filter-choice lists in catalog or administration interfaces.

## Request-to-Database Flow

```mermaid
sequenceDiagram
    participant Caller as "Catalog service"
    participant Repo as "Custom repository"
    participant Mongo as "MongoTemplate"
    participant DB as "MongoDB"

    Caller->>Repo: Request tools with filter, search, and sort
    Repo->>Repo: Build equality and text criteria
    Repo->>Repo: Apply direction and deterministic tie-breaker
    Repo->>Mongo: Execute find with IntegratedTool mapping
    Mongo->>DB: Run query
    DB-->>Mongo: Matching documents
    Mongo-->>Repo: IntegratedTool list
    Repo-->>Caller: Return catalog results
```

## Data and Dependency Boundaries

The module depends on the following library-provided types:

- `IntegratedTool`, the MongoDB document mapped by the repository.
- `ToolQueryFilter`, the structured filter input.
- Spring Data MongoDB's `MongoTemplate`, `Query`, `Criteria`, and `Sort` types.

The repository implementation is a library component rather than tenant-specific business logic. In this tenant, it is consumed transitively through the pinned `openframe-data-mongo-sync` library artifact. The source implementation and its document model therefore remain in the OpenFrame OSS Library repository.

The tenant's ecosystem graph records the following relevant dependency:

- `com.openframe.oss:openframe-data-mongo-sync:7.0.11`

## Operational Considerations

- **Literal search:** Quoting search text prevents regular-expression metacharacters from changing the intended search pattern.
- **Case-insensitive search:** Name and description matching uses the MongoDB regex `i` option.
- **Null metadata:** Distinct-value methods intentionally exclude nulls.
- **Stable sorted pages:** Callers should provide a permitted sort field when a stable display order is required. The `_id` tie-breaker reduces nondeterministic ordering for equal primary values.
- **Input validation:** `isSortableField` recognizes only the five configured fields. The default field is `_id`.
- **Query scope:** The implementation only reads `IntegratedTool` documents and does not mutate data.

## Limitations and Non-Responsibilities

The module does not document or implement:

- Integrated-tool schema ownership.
- API authorization or tenant authorization.
- Pagination or cursor management.
- Tool installation, update, connection, or execution workflows.
- MongoDB connection configuration, indexes, or deployment lifecycle.

Those concerns belong to surrounding OpenFrame library services and infrastructure configuration. This module should remain a focused repository extension for integrated-tool querying.
