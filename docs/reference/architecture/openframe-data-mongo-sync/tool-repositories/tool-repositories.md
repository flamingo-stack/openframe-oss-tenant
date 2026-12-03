# Tool Repositories

## Overview

The Tool Repositories module provides the MongoDB-backed persistence boundary for integrated tool catalog queries. It is implemented by the OpenFrame OSS Library and consumed by the OpenFrame tenant through the `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11`.

The module has two complementary components:

- `CustomIntegratedToolRepository` defines the query and catalog-discovery contract.
- `CustomIntegratedToolRepositoryImpl` implements that contract with Spring Data MongoDB's `MongoTemplate`.

The repository operates on `IntegratedTool` documents and accepts `ToolQueryFilter` values for structured filtering. It also supports case-insensitive text search, validated sorting support, and distinct-value discovery for tool metadata.

## Module Context

Tool Repositories is a focused child module of the OpenFrame OSS Library's MongoDB synchronization layer. It does not expose an HTTP endpoint by itself. Higher-level API, management, or service components can use the repository contract to retrieve integrated tools while keeping MongoDB query construction in the data layer.

```mermaid
flowchart LR
    Consumer["Higher-level OpenFrame service"] --> Contract["CustomIntegratedToolRepository"]
    Contract --> Implementation["CustomIntegratedToolRepositoryImpl"]
    Implementation --> Template["Spring Data MongoTemplate"]
    Template --> Mongo["MongoDB IntegratedTool documents"]
    Filter["ToolQueryFilter and search text"] --> Implementation
```

The implementation comes from the OpenFrame OSS Library source:

- [CustomIntegratedToolRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepository.java)
- [CustomIntegratedToolRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepositoryImpl.java)

## Architecture Overview

The module separates the public repository contract from the MongoDB-specific implementation. This allows callers to depend on query capabilities rather than on `MongoTemplate`, while the implementation retains responsibility for translating filters, search terms, and sorting into MongoDB queries.

```mermaid
flowchart TD
    Request["Tool catalog request"] --> FilterInput["Enabled, type, category, platform category"]
    Request --> SearchInput["Optional search text"]
    Request --> SortInput["Optional sort field and direction"]
    FilterInput --> QueryBuilder["buildToolQuery"]
    SearchInput --> QueryBuilder
    QueryBuilder --> Query["MongoDB Query"]
    SortInput --> SortValidation["Sortable-field validation by caller"]
    SortValidation --> SortedQuery["Query with deterministic sort"]
    Query --> Find["MongoTemplate find"]
    SortedQuery --> Find
    Find --> Results["List of IntegratedTool"]
    Query --> Distinct["Distinct metadata queries"]
    Distinct --> Metadata["Types, categories, platform categories"]
```

## Repository Contract

`CustomIntegratedToolRepository` defines the following capabilities:

| Method | Responsibility |
| --- | --- |
| `buildToolQuery(filter, search)` | Converts structured filters and search text into a MongoDB `Query`. |
| `findToolsWithFilters(filter, search)` | Returns matching `IntegratedTool` documents without adding an explicit sort. |
| `findToolsWithFiltersAndSort(filter, search, sortField, sortDirection)` | Returns matching documents with the requested sort and an `_id` tie-breaker where applicable. |
| `findDistinctTypes()` | Returns sorted, non-null values from the `type` field. |
| `findDistinctCategories()` | Returns sorted, non-null values from the `category` field. |
| `findDistinctPlatformCategories()` | Returns sorted, non-null values from the `platformCategory` field. |
| `isSortableField(field)` | Checks whether a requested field is in the repository's allowed sortable-field list. |
| `getDefaultSortField()` | Returns `_id` as the default sort field. |

The contract uses `ToolQueryFilter` for structured criteria and `IntegratedTool` as the result document type. Both types are imported from the OpenFrame data model supplied by the library.

## Query Construction

### Structured Filters

`buildToolQuery` starts with an empty MongoDB `Query`. When a filter is present, each non-null filter property adds an equality criterion:

- `enabled` maps to the `enabled` document field.
- `type` maps to the `type` document field.
- `category` maps to the `category` document field.
- `platformCategory` maps to the `platformCategory` document field.

A null filter is valid and produces a query with no structured criteria.

### Text Search

When `search` is non-null and contains non-whitespace text, the implementation:

1. Preserves the supplied text as a literal search expression by applying `Pattern.quote`.
2. Searches the `name` field with a case-insensitive regular expression.
3. Searches the `description` field with the same case-insensitive regular expression.
4. Combines the two field predicates with an OR condition.

The search is therefore a literal substring-style regular-expression match across the tool name or description. Empty and whitespace-only search values do not add a search criterion.

```mermaid
flowchart TD
    Start["Build tool query"] --> HasFilter{{"Filter present?"}}
    HasFilter -->|"yes"| AddEnabled["Add enabled criterion when non-null"]
    AddEnabled --> AddType["Add type criterion when non-null"]
    AddType --> AddCategory["Add category criterion when non-null"]
    AddCategory --> AddPlatform["Add platform category criterion when non-null"]
    HasFilter -->|"no"| SearchCheck{{"Search contains non-whitespace text?"}}
    AddPlatform --> SearchCheck
    SearchCheck -->|"yes"| AddText["Match name or description, case-insensitively"]
    SearchCheck -->|"no"| ReturnQuery["Return query"]
    AddText --> ReturnQuery
```

## Retrieval Operations

### Unsorted Retrieval

`findToolsWithFilters` delegates query construction to `buildToolQuery` and passes the resulting query to `MongoTemplate.find`, requesting `IntegratedTool` results. The method does not add an explicit sort, so callers should not rely on an ordering unless the underlying MongoDB behavior or a higher-level layer provides one.

### Sorted Retrieval

`findToolsWithFiltersAndSort` reuses the same filtering and search behavior, then applies a MongoDB sort:

- `DESC`, case-insensitively, selects descending order.
- Any other direction selects ascending order.
- Sorting by `_id` applies only the `_id` order.
- Sorting by another field applies the requested field first and `_id` second, using the same direction for both fields.

The `_id` secondary sort makes ordering deterministic when multiple tools have the same value for the requested primary sort field.

The implementation declares these sortable fields:

- `_id`
- `name`
- `type`
- `category`
- `enabled`

`isSortableField` trims the input before checking membership, but the method that applies sorting does not itself call `isSortableField`. Higher-level callers should validate or normalize a requested field before invoking `findToolsWithFiltersAndSort`; otherwise, MongoDB may receive an unintended field name.

## Distinct Metadata Queries

The three metadata methods issue unfiltered `findDistinct` queries against `IntegratedTool` documents:

1. `findDistinctTypes` reads `type`.
2. `findDistinctCategories` reads `category`.
3. `findDistinctPlatformCategories` reads `platformCategory`.

Each method removes null values, sorts the remaining strings lexicographically, and returns a `List<String>`. These methods are suitable for populating filter options or catalog facets. They do not restrict results to enabled tools or to a supplied tenant, filter, or search term.

## Component Responsibilities

### Custom Integrated Tool Repository

`CustomIntegratedToolRepository` is the abstraction boundary. It communicates the supported catalog operations without exposing the `MongoTemplate` dependency to consumers. Its method set covers both result retrieval and metadata discovery, while also publishing sort-policy helpers through `isSortableField` and `getDefaultSortField`.

### Custom Integrated Tool Repository Implementation

`CustomIntegratedToolRepositoryImpl` is a Spring `@Repository` with constructor injection generated by Lombok's `@RequiredArgsConstructor`. Its responsibilities are to:

- Translate `ToolQueryFilter` values into MongoDB equality criteria.
- Add safe, case-insensitive literal search criteria for names and descriptions.
- Execute `IntegratedTool` reads through `MongoTemplate`.
- Apply ascending or descending sorts and `_id` tie-breaking.
- Read and normalize distinct catalog metadata.
- Define the supported sortable-field allowlist and default sort field.

The implementation is also annotated with Lombok's `@Slf4j`, although the shown operations do not require logging for their normal execution path.

## Data Flow

```mermaid
sequenceDiagram
    participant Caller as "Catalog consumer"
    participant Repo as "Repository contract"
    participant Impl as "Repository implementation"
    participant Mongo as "MongoTemplate"
    participant Store as "MongoDB"

    Caller->>Repo: Provide filter, search, and optional sort
    Repo->>Impl: Invoke repository operation
    Impl->>Impl: Build criteria for filter and search
    Impl->>Mongo: Execute Query for IntegratedTool
    Mongo->>Store: Read integrated tool documents
    Store-->>Mongo: Matching documents
    Mongo-->>Impl: List of IntegratedTool
    Impl-->>Caller: Return catalog results
```

## Operational Considerations

- **Literal search behavior:** Search input is quoted before being used as a regular expression, preventing callers from injecting regex operators into the search pattern.
- **Case-insensitive search:** Name and description matching uses the MongoDB regex option `i`.
- **Null handling:** Null filters are accepted, null filter properties are ignored, and null values from distinct queries are removed.
- **Sort direction fallback:** Only `DESC` selects descending order. Null, empty, or any other direction value results in ascending order.
- **Sort-field responsibility:** The implementation exposes an allowlist, but sorted retrieval does not enforce it internally. Callers should invoke `isSortableField` and fall back to `getDefaultSortField` when necessary.
- **Distinct-query scope:** Metadata discovery is global to the `IntegratedTool` collection as queried by this repository; it does not inherit a filter from another method call.
- **Result ordering:** Unsorted retrieval has no explicit order. Use the sorted method when stable presentation order is required.

## Dependency and Delivery Context

The Tool Repositories module is packaged inside `com.openframe.oss:openframe-data-mongo-sync:7.0.11`, which the OpenFrame OSS Tenant consumes from the OpenFrame OSS Library. At runtime, the module relies on Spring Data MongoDB's `MongoTemplate` and the library's `IntegratedTool` and `ToolQueryFilter` data types.

The tenant's broader service topology uses MongoDB as a shared data source. This module is specifically responsible for integrated-tool catalog reads; it does not define datasource deployment, gateway routing, authentication, or tool execution workflows.

## Extension Guidance

Changes to this module should preserve the repository contract and keep MongoDB-specific behavior inside the implementation. When adding a new filter:

1. Add the corresponding property to `ToolQueryFilter` in the owning data model.
2. Add a non-null equality criterion in `buildToolQuery`.
3. Verify how the new field interacts with higher-level API filtering and tenant isolation.
4. Add or update tests for null values, combined filters, and search behavior.

When adding a sortable field:

1. Add it to `SORTABLE_FIELDS`.
2. Confirm that the field exists on `IntegratedTool` documents and has acceptable index or query characteristics.
3. Ensure higher-level callers expose and validate the field consistently.
4. Preserve `_id` as a deterministic tie-breaker for non-`_id` sorts.

When changing distinct metadata behavior, document whether the result should remain global or inherit filter criteria, because the current contract explicitly performs unfiltered distinct queries.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library at the following pinned revision:

- [CustomIntegratedToolRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepository.java)
- [CustomIntegratedToolRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepositoryImpl.java)
