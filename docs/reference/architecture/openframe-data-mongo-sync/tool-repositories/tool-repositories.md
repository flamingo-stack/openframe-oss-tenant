# Tool Repositories

## Overview

The Tool Repositories module provides the MongoDB persistence boundary for querying integrated tools. It is supplied by the OpenFrame OSS Library through the `openframe-data-mongo-sync` artifact and is consumed by the tenant services that need to browse, filter, sort, or populate tool catalogs.

The module contains two collaborating components:

- [`CustomIntegratedToolRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepository.java), the query contract.
- [`CustomIntegratedToolRepositoryImpl`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/tool/CustomIntegratedToolRepositoryImpl.java), the Spring Data MongoDB implementation.

The implementation targets the `IntegratedTool` document and accepts `ToolQueryFilter` criteria. It uses `MongoTemplate` directly so the repository can compose dynamic criteria, regular-expression search, distinct-value queries, and deterministic sorting.

## Module Position in OpenFrame

OpenFrame OSS Tenant consumes this module from `com.openframe.oss:openframe-data-mongo-sync` version `7.0.11`. The repository is part of the shared data-access layer rather than an application endpoint itself. API or management services can build on this boundary without depending on MongoDB query construction details.

```mermaid
flowchart LR
    Consumer["Tenant Service"] --> Contract["Custom Integrated Tool Repository"]
    Contract --> Implementation["Custom Integrated Tool Repository Implementation"]
    Implementation --> Template["Spring Data Mongo Template"]
    Template --> Mongo["Integrated Tool Collection"]
    Filter["Tool Query Filter"] --> Implementation
    Search["Search Text"] --> Implementation
```

The component relationship is intentionally narrow: callers provide filter and search inputs, while the implementation translates them into MongoDB queries and returns `IntegratedTool` documents or catalog metadata.

## Responsibilities

### Query Contract

`CustomIntegratedToolRepository` defines the operations available to higher-level services:

- Build a reusable MongoDB `Query` from an optional `ToolQueryFilter` and optional search string.
- Find tools using filters and search without an explicit sort request.
- Find tools using filters, search, and caller-selected sorting.
- Return distinct tool types.
- Return distinct tool categories.
- Return distinct platform categories.
- Validate whether a requested field is sortable.
- Expose the default sort field.

The contract keeps query semantics available to service code while hiding the `MongoTemplate` dependency and the document-query implementation.

### MongoDB Implementation

`CustomIntegratedToolRepositoryImpl` is a Spring `@Repository` with constructor injection provided by Lombok's `@RequiredArgsConstructor`. Its `MongoTemplate` operations are applied to `IntegratedTool.class`, allowing Spring Data to map query results to the integrated-tool domain document.

The implementation also centralizes sorting rules and the default ordering policy:

| Setting | Value | Purpose |
| --- | --- | --- |
| Sortable fields | `_id`, `name`, `type`, `category`, `enabled` | Allow-list for accepted sort fields |
| Default sort field | `_id` | Stable fallback ordering |
| Descending marker | `DESC` | Case-insensitive request value for descending order |
| Tie-breaker | `_id` | Makes non-ID sorting deterministic |

## Query Construction

The `buildToolQuery` operation starts with an empty `Query` and adds criteria only for values supplied by the caller. This makes the filter optional and supports combinations of zero or more constraints.

### Structured Filters

The following `ToolQueryFilter` properties map directly to MongoDB fields:

| Filter property | MongoDB field | Match behavior |
| --- | --- | --- |
| `enabled` | `enabled` | Exact equality |
| `type` | `type` | Exact equality |
| `category` | `category` | Exact equality |
| `platformCategory` | `platformCategory` | Exact equality |

A null filter produces no structured criteria. A non-null filter contributes only non-null properties, so callers can request, for example, all enabled tools in one category without supplying unrelated values.

### Text Search

When the search string is non-null and contains non-whitespace characters, the implementation:

1. Quotes the value with `Pattern.quote`.
2. Builds an `orOperator` over `name` and `description`.
3. Applies a case-insensitive regular expression to both fields.
4. Adds the resulting expression to the query.

Quoting the search value treats user input as literal text rather than allowing it to become an unintended regular expression. Whitespace-only search values are ignored.

```mermaid
flowchart TD
    Start["Receive Filter and Search"] --> FilterCheck{"Filter Present?"}
    FilterCheck -->|"Yes"| AddFilter["Add Non-Null Equality Criteria"]
    FilterCheck -->|"No"| SearchCheck{"Search Has Text?"}
    AddFilter --> SearchCheck
    SearchCheck -->|"Yes"| Quote["Quote Search as Literal Pattern"]
    Quote --> TextCriteria["Match Name or Description"]
    SearchCheck -->|"No"| QueryReady["Query Ready"]
    TextCriteria --> QueryReady
```

## Retrieval Operations

### Unsorted Retrieval

`findToolsWithFilters` builds the query and delegates to `mongoTemplate.find(query, IntegratedTool.class)`. The method returns all matching `IntegratedTool` documents and leaves ordering to the underlying query behavior when no explicit sort is requested.

### Sorted Retrieval

`findToolsWithFiltersAndSort` reuses `buildToolQuery`, then applies a direction and sort order:

- A direction equal to `DESC`, ignoring case, produces descending order.
- Any other direction produces ascending order.
- Sorting by `_id` applies only the ID order.
- Sorting by any other requested field applies the requested field first and `_id` second in the same direction.

The repository contract exposes `isSortableField` so an upstream service can validate user-controlled sort input before invoking the sorted retrieval operation. The implementation itself does not call that validation method inside `findToolsWithFiltersAndSort`; callers should therefore use the allow-list as part of request validation.

```mermaid
flowchart LR
    Request["Tool List Request"] --> Validate["Validate Sort Field"]
    Validate --> Build["Build Filter and Search Query"]
    Build --> Direction["Resolve Sort Direction"]
    Direction --> Primary["Apply Requested Field"]
    Primary --> Tie["Apply ID Tie-Breaker"]
    Tie --> Execute["Execute Mongo Query"]
    Execute --> Result["Return Integrated Tools"]
```

## Distinct Metadata Operations

The implementation provides three catalog-discovery operations:

- `findDistinctTypes` reads distinct values from `type`.
- `findDistinctCategories` reads distinct values from `category`.
- `findDistinctPlatformCategories` reads distinct values from `platformCategory`.

Each operation uses an empty query, removes null values, sorts the remaining strings naturally, and returns a list. The result is therefore suitable for building stable filter options in an API or administrative interface.

## Data and Dependency Flow

```mermaid
flowchart TD
    Service["Application Service"] --> Repository["Repository Contract"]
    Repository --> QueryBuilder["Query Builder"]
    QueryBuilder --> Criteria["Mongo Criteria"]
    Criteria --> MongoTemplate["Mongo Template"]
    MongoTemplate --> Documents["Integrated Tool Documents"]
    Documents --> Service
    Repository --> Distinct["Distinct Metadata Queries"]
    Distinct --> MongoTemplate
```

The module does not define the `IntegratedTool` document or `ToolQueryFilter` in the supplied source. Those types are dependencies of the shared OpenFrame OSS Library data model. Their use here establishes the repository's input and output boundary without duplicating their definitions.

## Operational Behavior and Edge Cases

- A null `ToolQueryFilter` is valid and results in no structured filter criteria.
- Null properties inside a non-null filter are ignored.
- Null, empty, and whitespace-only search values do not add text criteria.
- Search is case-insensitive across both `name` and `description`.
- Search text is quoted before it is used as a regular expression.
- Null values are excluded from all distinct metadata results.
- Distinct metadata results are sorted lexicographically before return.
- Only `_id`, `name`, `type`, `category`, and `enabled` are recognized as sortable fields.
- A null sort field is not sortable.
- A direction other than case-insensitive `DESC` is interpreted as ascending by the implementation.
- `_id` is the default sort field and is used as a tie-breaker for non-ID sorts.

## Integration Guidance

Higher-level services should treat this module as a persistence adapter:

1. Translate an incoming request into a `ToolQueryFilter` and search value.
2. Validate user-selected sort fields with `isSortableField`.
3. Use `getDefaultSortField` when no sort field is supplied.
4. Call the filtered or sorted retrieval method.
5. Use the distinct methods to populate type, category, and platform-category filter options.
6. Map `IntegratedTool` documents into the service or API response model outside the repository.

This separation keeps HTTP, GraphQL, authorization, and presentation concerns out of the MongoDB repository while preserving a single implementation of tool-query behavior.

## Source and Version

The documented components come from the OpenFrame OSS Library repository at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. OpenFrame OSS Tenant consumes the containing `openframe-data-mongo-sync` artifact at version `7.0.11`.
