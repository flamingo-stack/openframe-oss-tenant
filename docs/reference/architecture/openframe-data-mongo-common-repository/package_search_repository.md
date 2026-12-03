# Package Search Repository

The Package Search Repository module provides MongoDB persistence and search behavior for the package catalog. It is implemented in the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-common` and is consumed at runtime by this repository through the pinned library version `7.0.11`.

The module has two core components:

- `PackageCatalogRepositoryCustom`, which defines bulk catalog upserts and cursor-based name searches.
- `PackageCatalogRepositoryImpl`, which implements those operations with Spring Data MongoDB and `MongoTemplate`.

The source components are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Module Scope

Package Search Repository is a data-access module rather than an HTTP endpoint or user-interface feature. Its responsibility is to store package catalog entries and return ranked, paginated search results for a selected package manager.

The implementation supports:

- Unordered bulk replacement with upsert semantics.
- Case-insensitive package-name matching.
- Exact, prefix, and contains matching scores.
- Sorting by popularity or package name.
- Stable cursor-based pagination.
- A total count for all matching records.
- A `hasMore` indicator without fetching an unbounded result set.
- Graceful fallback to the first page when a cursor is invalid.

## Architecture Overview

The public repository contract is deliberately small. Callers provide the package manager, search text, ordering mode, cursor, and page size. The implementation translates that request into a MongoDB aggregation pipeline.

```mermaid
flowchart LR
    Caller["Package Catalog Caller"] --> Contract["PackageCatalogRepositoryCustom"]
    Contract --> Implementation["PackageCatalogRepositoryImpl"]
    Implementation --> Template["Spring Data MongoTemplate"]
    Template --> Mongo["MongoDB Package Catalog"]
    Implementation --> Result["PackageCatalogPage"]
```

The implementation depends on package-search document and value types supplied by the same data layer, including `PackageCatalogEntry`, `PackageManagerType`, `PackageCatalogOrder`, and `PackageCatalogPage`.

## Components

### PackageCatalogRepositoryCustom

`PackageCatalogRepositoryCustom` declares the operations that package-catalog persistence needs:

```java
void upsertAll(List<PackageCatalogEntry> entries);

PackageCatalogPage searchByName(
    PackageManagerType manager,
    String nameQuery,
    PackageCatalogOrder order,
    String afterCursor,
    int limit
);
```

The contract documents that `afterCursor` is the cursor of the last result from the previous page and is `null` for the first page. This makes pagination state explicit at the repository boundary and avoids exposing MongoDB-specific query objects to callers.

### PackageCatalogRepositoryImpl

`PackageCatalogRepositoryImpl` is a Spring-managed implementation with a required `MongoTemplate` dependency. It contains the persistence algorithm, ranking rules, ordering definitions, cursor parsing, and result shaping.

The class uses two fixed orderings:

| Ordering | Primary sort | Secondary sort | Tie breaker |
|---|---|---|---|
| Most popular first | Score descending | Popularity descending, treating missing popularity as zero | Package ID ascending |
| By name | Score descending | Name ascending | Package ID ascending |

The package ID tie breaker is important because it gives the cursor a deterministic final key when multiple records share the same score and secondary sort value.

## Data Flow

A name search is executed as one aggregation pipeline. The pipeline first restricts records to the requested package manager, calculates a relevance score, removes non-matches, applies the selected ordering, produces page and total-count facets, and finally shapes the response.

```mermaid
flowchart TD
    Request["Search request"] --> ManagerFilter["Filter by package manager"]
    ManagerFilter --> Score["Calculate name score"]
    Score --> Match["Keep scores greater than zero"]
    Match --> Order["Apply selected ordering"]
    Order --> Cursor["Apply cursor boundary"]
    Cursor --> Facet["Build hits and total facets"]
    Facet --> Shape["Trim page and calculate hasMore"]
    Shape --> Page["PackageCatalogPage"]
```

The manager filter is applied before scoring. The total branch counts every matching record, while the hits branch applies the cursor and retrieves only one record beyond the requested limit. That extra record is used to determine `hasMore`.

## Name Matching And Ranking

`scoreByName` normalizes the query and package name to lowercase using `Locale.ROOT`. It then assigns one of four scores:

| Match type | Score | Meaning |
|---|---:|---|
| Exact | 3 | The complete package name equals the query. |
| Prefix | 2 | The package name starts with the query. |
| Contains | 1 | The query occurs after the beginning of the package name. |
| No match | 0 | The query does not occur in the package name. |

The query is inserted as a MongoDB literal. This prevents a user-provided value such as `$name` from being interpreted as a MongoDB field reference. The implementation uses `indexOfCP` against the lowercased name because that operation does not itself apply MongoDB collation.

An empty query is treated as a prefix of every name. As a result, the same aggregation pipeline can list the complete catalog while retaining the normal ordering and pagination behavior.

```mermaid
flowchart TD
    Query["Name query"] --> LowerQuery["Lowercase with Locale.ROOT"]
    LowerQuery --> Exact{{"Exact match?"}}
    Exact -->|"yes"| ExactScore["Score 3"]
    Exact -->|"no"| Prefix{{"Prefix match?"}}
    Prefix -->|"yes"| PrefixScore["Score 2"]
    Prefix -->|"no"| Contains{{"Contains query?"}}
    Contains -->|"yes"| ContainsScore["Score 1"]
    Contains -->|"no"| NoScore["Score 0"]
```

MongoDB collation is configured as English, strength 2. This provides case-insensitive comparison behavior for the aggregation while the explicit lowercase expressions keep substring detection consistent.

## Bulk Upsert Behavior

`upsertAll` uses `MongoTemplate.bulkOps` with `UNORDERED` mode for `PackageCatalogEntry` documents. Each entry is matched by its `_id` and written with `replaceOne` plus `FindAndReplaceOptions.options().upsert()`.

The operation therefore has these semantics:

1. An existing entry with the same identifier is fully replaced.
2. An entry with no existing identifier is inserted.
3. Entries are submitted as one unordered bulk operation.
4. The bulk request is executed after all replacements have been added.

Unordered execution allows MongoDB to process bulk operations without preserving input order. The method does not expose per-entry results in its `void` contract.

## Cursor-Based Pagination

The repository uses a compound cursor with this logical format:

```text
score|packageId|secondary
```

The secondary value is the ordering-specific field:

- Popularity, serialized as an integer, for most-popular-first ordering.
- Name, preserved as a string, for name ordering.

The package ID is the middle component because package IDs are assumed not to contain the `|` separator. The secondary value is read as the tail of the cursor, so a package name may contain the separator without truncating the parsed value.

For a cursor, the implementation returns records that are later than the cursor in the selected sort order. It compares keys lexicographically:

1. A lower score comes later than the cursor.
2. When scores are equal, the secondary key is compared in its configured direction.
3. When both score and secondary key are equal, a greater package ID comes later.

```mermaid
flowchart TD
    PageRequest["Page request with afterCursor"] --> CursorPresent{{"Cursor present?"}}
    CursorPresent -->|"no"| FirstPage["Start at first matching record"]
    CursorPresent -->|"yes"| Parse["Parse score, package ID, and secondary"]
    Parse --> Valid{{"Cursor valid?"}}
    Valid -->|"no"| FirstPage
    Valid -->|"yes"| Boundary["Add compound after-key filter"]
    Boundary --> NextPage["Read next page"]
    FirstPage --> NextPage
```

Invalid or blank cursors do not fail the search. A blank cursor is ignored. A malformed cursor, or one whose score cannot be parsed, is logged at warning level and causes the repository to serve the first page.

## Page And Total Construction

The aggregation uses a facet with two branches:

- The `hits` branch optionally applies the cursor, limits results to `limit + 1`, and projects each result into an entry plus a new cursor.
- The `total` branch counts every record that passed the manager and name-match stages.

The final shaping stage keeps only the first `limit` hits. If the hits branch returned more than `limit` records, `hasMore` is set to `true`. A missing total count is normalized to zero.

```mermaid
flowchart LR
    Matched["Matched records"] --> Hits["Hits facet"]
    Matched --> Total["Total facet"]
    Hits --> Extra["Fetch limit plus one"]
    Extra --> Trim["Keep requested limit"]
    Extra --> More["Derive hasMore"]
    Total --> Count["Count all matches"]
    Trim --> Page["Page result"]
    More --> Page
    Count --> Page
```

This design avoids a separate count query while ensuring that `total` is not reduced by the cursor. A caller can therefore distinguish the total catalog size for the current manager and query from the number of records remaining after the cursor.

## Ordering Details

### Most Popular First

The most-popular ordering sorts by relevance score descending, then by `popularity` descending, then by package ID ascending. Missing popularity values are converted to zero through `ifNull`, ensuring that documents without popularity data remain sortable.

### By Name

The name ordering sorts by relevance score descending, then by package name ascending, then by package ID ascending. Relevance therefore takes precedence over alphabetical order: exact matches appear before prefix matches, and prefix matches appear before contains matches.

Both modes use the same cursor structure and the same final package ID tie breaker.

## Error And Edge-Case Behavior

| Condition | Behavior |
|---|---|
| Empty name query | Lists all entries for the selected manager, subject to ordering and pagination. |
| Blank cursor | Starts from the first page. |
| Malformed cursor | Logs a warning and starts from the first page. |
| Missing popularity | Treats popularity as zero for popular-first ordering. |
| No matching entries | Returns a page with no hits, a zero total, and no additional page. |
| Query containing a MongoDB-looking field reference | Treats the query as literal text. |
| Name containing `|` | Preserves the name as the cursor's trailing secondary value. |

The provided implementation does not define validation for a negative or otherwise unsuitable `limit`; callers should supply a valid page size consistent with the surrounding package-search contract.

## Dependencies And Integration Boundaries

The module's direct implementation boundary is Spring Data MongoDB through `MongoTemplate`. The repository operates on package-search domain types and does not define transport-layer routes, authentication, or package-manager discovery itself.

At the artifact level, the implementation comes from the OpenFrame OSS Library's `openframe-data-mongo-common` module, consumed by OpenFrame OSS Tenant at version `7.0.11`. The source files are:

- [PackageCatalogRepositoryCustom.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryCustom.java)
- [PackageCatalogRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryImpl.java)

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"Consumes 7.0.11"| Library["OpenFrame OSS Library"]
    Library --> DataModule["openframe-data-mongo-common"]
    DataModule --> Repository["Package Search Repository"]
    Repository --> Mongo["MongoDB"]
```

## Maintenance Considerations

Changes to this module should preserve the relationship between sorting and cursor construction. If a sort field, direction, or tie breaker changes, the cursor parser, cursor projection, and `after` criteria must change together.

When changing ranking behavior, update all of the following consistently:

- The score constants and score expression.
- The match condition that removes score-zero records.
- The ordering definitions.
- The cursor's score and secondary values.
- Any consumers that interpret `PackageCatalogPage` results.

When changing pagination, retain the extra-hit strategy unless the response contract changes. Removing the extra record would make `hasMore` unreliable at page boundaries.

When changing MongoDB expressions, verify that literal query handling remains intact. User input must continue to be treated as a string rather than as an aggregation field expression.

## Summary

Package Search Repository centralizes package-catalog persistence and search semantics in a MongoDB-backed Spring repository. Its aggregation pipeline combines manager filtering, relevance scoring, deterministic ordering, cursor pagination, total counting, and response shaping in one operation. The result is a stable repository contract suitable for package search flows while keeping MongoDB-specific behavior inside the data-access implementation.
