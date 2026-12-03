# Package Search Tenancy

Package Search Tenancy is the package-catalog persistence slice of the OpenFrame data layer. It combines a MongoDB-backed package catalog search repository with the tenant-identity default used by the shared data services. The implementation is supplied by the `com.openframe.oss:openframe-data-mongo-common` library at version `7.0.11` and is consumed by this service at runtime.

The module is focused on three concerns:

- Defining the custom package-catalog repository operations used by package search.
- Implementing ranked, case-insensitive, cursor-based catalog search with MongoDB aggregation.
- Providing a default tenant identifier when an application does not supply its own tenant provider.

The module tree also places the shared notification retention constant in this area. That constant belongs to the notification domain rather than the package-search query path, but it is documented below because it is one of the supplied core components.

## Architecture Overview

Package Search Tenancy is library code assembled into the tenant service rather than an application endpoint by itself. The repository implementation receives a Spring Data `MongoTemplate`, builds an aggregation pipeline, and maps the result to a package-catalog page. The tenant provider is a Spring service that supplies the `TENANT_ID` configuration value or the default `oss` value.

```mermaid
flowchart LR
    Client["Package Search Consumer"] --> Repository["Package Catalog Repository"]
    Repository --> Custom["PackageCatalogRepositoryCustom"]
    Custom --> Impl["PackageCatalogRepositoryImpl"]
    Impl --> Mongo["MongoTemplate"]
    Mongo --> Catalog["Package Catalog Collection"]
    Tenant["DefaultTenantIdProvider"] --> TenantContext["Tenant Identity Provider"]
    TenantContext --> Services["Tenant-Aware Data Services"]
    Retention["NotificationRetention"] -.-> Notification["Notification History TTL"]
```

The package-search implementation is defined in the OpenFrame OSS Library, not in this repository. Its verified source files are:

- [PackageCatalogRepositoryCustom](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryCustom.java)
- [PackageCatalogRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryImpl.java)
- [DefaultTenantIdProvider](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/service/DefaultTenantIdProvider.java)
- [NotificationRetention](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/notification/NotificationRetention.java)

## Repository Contract

`PackageCatalogRepositoryCustom` exposes the two operations required by the package catalog:

- `upsertAll(List<PackageCatalogEntry> entries)` inserts or replaces a batch of catalog entries.
- `searchByName(PackageManagerType manager, String nameQuery, PackageCatalogOrder order, String afterCursor, int limit)` searches one package-manager catalog and returns a page.

The contract deliberately accepts a manager, query text, ordering mode, continuation cursor, and page size. This keeps pagination and ranking in the persistence layer, where MongoDB can calculate scores and apply the same ordering consistently across requests.

The contract refers to the package-search domain types `PackageCatalogEntry`, `PackageManagerType`, `PackageCatalogOrder`, and `PackageCatalogPage`. Their definitions were not included in the supplied component set, so this document describes their observed repository usage without assigning additional fields or public API behavior to them.

## Catalog Ingestion

`upsertAll` uses Spring Data MongoDB bulk operations in unordered mode. Each entry is addressed by its MongoDB `_id`, then replaced with upsert enabled.

```mermaid
flowchart TD
    Entries["Package Catalog Entries"] --> Bulk["Unordered Bulk Operation"]
    Bulk --> Key["Match by Entry ID"]
    Key --> Replace["Replace Existing Document"]
    Key --> Insert["Insert When Missing"]
    Replace --> Stored["Catalog Collection"]
    Insert --> Stored
```

Unordered execution allows MongoDB to process independent replacements as a batch rather than requiring the operation sequence to be preserved. The implementation does not expose a partial-result model in the supplied contract; callers should therefore treat the bulk operation as the repository boundary and rely on the MongoDB operation result and application logging for failure handling.

## Search Pipeline

`searchByName` builds one aggregation pipeline for every request. The stages are applied in this order:

1. Match the requested `PackageManagerType`.
2. Calculate a name-match score and a null-safe popularity value.
3. Remove entries with no name match.
4. Sort using the selected ordering mode.
5. Apply the continuation cursor and fetch one extra hit.
6. Use a facet to calculate total matches independently from the cursor-filtered hits.
7. Return only the requested number of hits, together with `total` and `hasMore`.

```mermaid
flowchart TD
    Start["Search Request"] --> Manager["Filter by Package Manager"]
    Manager --> Score["Calculate Name Score"]
    Score --> Matched["Keep Positive Scores"]
    Matched --> Ranked["Apply Selected Sort"]
    Ranked --> Cursor["Apply Continuation Cursor"]
    Cursor --> Facet["Fetch Limit Plus One and Count Total"]
    Facet --> Shape["Trim Page and Set hasMore"]
    Shape --> Result["Package Catalog Page"]
```

The aggregation uses English collation with strength 2. Matching is made explicitly case-insensitive by lowercasing both the query and catalog name before calculating positions. The query is inserted as a MongoDB literal, so text such as `$name` is treated as user input rather than as a field reference.

### Name Ranking

The score is deterministic and has four levels:

| Match | Score | Meaning |
| --- | ---: | --- |
| Exact | 3 | The lowercased catalog name equals the lowercased query. |
| Prefix | 2 | The query begins at code-point position zero in the name. |
| Contains | 1 | The query occurs later in the name. |
| No match | 0 | The query does not occur in the name. |

An empty query is considered a prefix of every name, so the same pipeline can list the complete catalog for a manager. Entries with score `0` are removed before sorting.

### Ordering Modes

The implementation defines two ordering strategies:

- **Most Popular First** sorts by score descending, popularity descending with missing popularity treated as zero, and package ID ascending.
- **By Name** sorts by score descending, name ascending, and package ID ascending.

Package ID is the final tie-breaker in both modes. This gives every result a stable position, which is required for reliable cursor pagination.

## Cursor Pagination

The cursor represents the last result returned by the previous page. Its serialized shape is:

```text
score|packageId|secondary
```

The secondary value is popularity for most-popular ordering and name for name ordering. A package ID is assumed not to contain the pipe separator. A name may contain the separator, so the parser treats the remainder after the second separator as the secondary value.

For a valid cursor, the repository returns entries that are later in the selected sort order by applying this lexicographic rule:

1. A lower score is later.
2. At the same score, a later secondary value is selected according to the secondary sort direction.
3. When score and secondary value are equal, a greater package ID is later.

The repository requests `limit + 1` hits. The extra hit is not returned, but its presence sets `hasMore` to true. The total count is calculated in a separate facet branch before the cursor is applied to the hits branch, so `total` represents all matching catalog entries rather than only the remaining entries after the cursor.

Malformed or blank cursors do not fail the search. A blank cursor starts at the first page. A malformed nonblank cursor is logged as a warning and is treated as a first-page request. This is a recovery behavior, not a validation guarantee; callers should still preserve and return the cursor supplied by a successful page when requesting the next page.

## Tenant Identity

`DefaultTenantIdProvider` is a Spring `@Service` implementing `TenantIdProvider`. It reads the `TENANT_ID` property and defaults to `oss` when the property is absent:

```yaml
TENANT_ID: oss
```

The bean is conditional: it is registered only when another `TenantIdProvider` is not already available, while explicitly ignoring the default provider itself. Applications can therefore replace the default with a tenant-specific implementation without changing the package-search repository contract.

The supplied `PackageCatalogRepositoryImpl` does not inject `TenantIdProvider` and does not add a tenant criterion to its visible aggregation. Consequently, this component set verifies tenant identity provisioning, but it does not establish that `searchByName` or `upsertAll` independently filter documents by tenant. Tenant isolation must be supplied by the surrounding data model, repository composition, database routing, or a custom provider-aware implementation.

```mermaid
flowchart TD
    Config["TENANT_ID Configuration"] --> Provider["DefaultTenantIdProvider"]
    Override["Custom TenantIdProvider"] --> Selection["Conditional Bean Selection"]
    Provider --> Selection
    Selection --> Identity["Resolved Tenant Identity"]
    Identity --> Consumer["Tenant-Aware Application Service"]
```

## Notification Retention Constant

`NotificationRetention` is a small shared policy class colocated in the supplied module boundary. It defines `HISTORY_TTL_SECONDS` as `2,592,000` seconds, equivalent to 30 days. The constant is intended for the MongoDB TTL index on notification `createdAt` and applies to notification history and read states.

It is not used by the package catalog aggregation shown here. Keeping the value in a named shared constant prevents notification repositories and index configuration from drifting to different retention periods.

## Data And Failure Characteristics

### Data Characteristics

- Catalog writes are keyed by the entry ID and use replacement semantics.
- Search is restricted to one package manager per request.
- Search matching is case-insensitive and based on exact, prefix, or contained name matches.
- Missing popularity is treated as zero for popularity ordering.
- Search results are returned as a shaped page containing hits, total, and a continuation indicator.

### Failure Characteristics

- Invalid cursor text is logged and falls back to the first page.
- Cursor secondary values are parsed according to the selected ordering mode; popularity must be numeric for the popularity ordering path.
- The implementation relies on MongoDB aggregation and Spring Data mapping, so database or mapping failures propagate from the repository operation.
- The supplied implementation does not define retry, circuit-breaker, or tenant-filter behavior.

## Operational Considerations

For predictable search behavior, catalog writers should maintain a consistent package ID and name representation for each manager. Because ranking is calculated during aggregation, query latency depends on the number of documents for the selected manager and on the MongoDB query plan. The manager match occurs before scoring, which limits scoring to one catalog partition. Cursor pagination avoids offset-based scans for subsequent pages and remains stable when the final sort keys are unchanged.

When diagnosing a search result, inspect these values in order:

1. The requested package manager.
2. The lowercased query and its expected match category.
3. The selected ordering mode.
4. The cursor components: score, package ID, and secondary value.
5. Whether an extra hit caused `hasMore` to be true.
6. Whether the catalog entry has a missing popularity value or a changed name.

## Module Boundaries And Dependencies

Package Search Tenancy is part of the `openframe-data-mongo-common` library dependency pinned by this repository to version `7.0.11`. It provides persistence primitives that can be assembled by higher-level API, management, client, or test services. It does not itself define an HTTP route, GraphQL resolver, scheduler, package-manager command, or user-interface flow in the supplied components.

The principal runtime boundary is:

```mermaid
flowchart LR
    Application["OpenFrame Application"] --> DataLibrary["openframe-data-mongo-common 7.0.11"]
    DataLibrary --> RepositoryContract["Package Catalog Repository Contract"]
    RepositoryContract --> MongoPersistence["MongoDB Persistence"]
    Application --> TenantProvider["Tenant ID Provider"]
    TenantProvider --> TenantServices["Tenant-Aware Services"]
```

For implementation details and updates, use the pinned source links in the architecture section. Those links identify the library files that supply this module's behavior; this repository supplies the deployment and application context in which the library runs.
