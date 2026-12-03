# Openframe Data Mongo Common Repository

## Overview

The Openframe Data Mongo Common Repository module is a small shared persistence layer from the `com.openframe.oss:openframe-data-mongo-common` artifact, consumed by OpenFrame OSS Tenant at version `7.0.11`. It provides two cross-cutting capabilities:

- A custom MongoDB repository contract and implementation for package-catalog ingestion and cursor-based search.
- A default tenant identifier provider for deployments that do not supply another `TenantIdProvider` bean.

The implementation is supplied by the OpenFrame OSS Library rather than being defined in this repository. The source files documented here are pinned to commit `7a569d782b661df3a80986fb78063b66ec1c244b`.

## Architecture Overview

The module sits between application services and the MongoDB infrastructure configured by the consuming service. Package-catalog callers use a repository abstraction; the implementation translates those calls into MongoTemplate bulk writes and aggregation pipelines. Tenant-aware components obtain an identifier through the `TenantIdProvider` abstraction, with `DefaultTenantIdProvider` acting as the fallback implementation.

```mermaid
flowchart LR
    CatalogService["Package catalog service"] --> RepositoryContract["PackageCatalogRepositoryCustom"]
    RepositoryContract --> RepositoryImpl["PackageCatalogRepositoryImpl"]
    RepositoryImpl --> MongoTemplate["Spring Data MongoTemplate"]
    MongoTemplate --> MongoDB[("MongoDB")]
    TenantAwareComponent["Tenant-aware component"] --> TenantProvider["TenantIdProvider"]
    TenantProvider --> DefaultProvider["DefaultTenantIdProvider"]
    DefaultProvider --> Environment["TENANT_ID or oss"]
```

## Sub-Module Documentation

The detailed responsibilities are split into the following generated sub-module documents:

- [Package Search Repository](package_search_repository.md)
- [Tenant ID Provider](tenant_id_provider.md)

## Component Inventory

| Component | Responsibility | Source |
| --- | --- | --- |
| `PackageCatalogRepositoryCustom` | Defines bulk catalog replacement and paginated name-search operations. | [PackageCatalogRepositoryCustom.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryCustom.java) |
| `PackageCatalogRepositoryImpl` | Implements catalog upserts and MongoDB aggregation-based search, ranking, sorting, totals, and cursors. | [PackageCatalogRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryImpl.java) |
| `DefaultTenantIdProvider` | Supplies the configured tenant identifier when no application-specific provider exists. | [DefaultTenantIdProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/service/DefaultTenantIdProvider.java) |

## Package Catalog Repository

### Repository Contract

`PackageCatalogRepositoryCustom` exposes two operations:

- `upsertAll(List<PackageCatalogEntry> entries)` replaces or inserts catalog entries using their identifiers.
- `searchByName(PackageManagerType manager, String nameQuery, PackageCatalogOrder order, String afterCursor, int limit)` searches one package-manager catalog and returns a page with matching entries, a total count, and continuation metadata.

The `afterCursor` argument is nullable for the first page. Subsequent requests pass the cursor returned by the previous page.

### Bulk Upsert Behavior

`PackageCatalogRepositoryImpl.upsertAll` uses unordered Spring Data MongoDB bulk operations. Each entry is matched by its MongoDB `_id` and written with a replacement operation configured for upsert semantics.

This behavior makes catalog synchronization suitable for batches:

1. The caller supplies the current catalog entries.
2. The repository creates one replacement operation per entry.
3. MongoDB executes the batch in unordered mode.
4. Existing documents are replaced and missing documents are inserted.

The method does not describe a deletion phase. Entries absent from a supplied batch are therefore not implicitly removed by this operation.

### Search Pipeline

`searchByName` builds a MongoDB aggregation pipeline with these stages:

1. Filter by `PackageManagerType`.
2. Add a case-insensitive name score.
3. Remove entries with no match.
4. Sort according to the requested `PackageCatalogOrder`.
5. Apply the continuation cursor and fetch one extra hit.
6. Return only the requested number of entries while calculating `hasMore` and the total match count.

The aggregation uses English collation with strength `2`, which provides case-insensitive comparisons. The implementation also lowercases both the query and catalog name before using string-position operators because `$indexOfCP` does not itself honor the configured collation.

```mermaid
flowchart TD
    Request["Search request"] --> ManagerFilter["Filter by package manager"]
    ManagerFilter --> Score["Score exact, prefix, or contains"]
    Score --> Match["Keep score greater than zero"]
    Match --> Sort["Sort by score and requested order"]
    Sort --> Cursor["Apply continuation cursor"]
    Cursor --> Facet["Fetch limit plus one and count all"]
    Facet --> Shape["Trim page and calculate hasMore"]
    Shape --> Response["PackageCatalogPage"]
```

### Name Ranking

The search score is deterministic:

| Match type | Score | Meaning |
| --- | ---: | --- |
| Exact | 3 | The lowercased package name equals the lowercased query. |
| Prefix | 2 | The query starts at character position zero in the name. |
| Contains | 1 | The query occurs later in the name. |
| No match | 0 | The query is absent. |

An empty query is treated as a prefix of every name, so the same pipeline can list the complete manager catalog.

The query is inserted as a MongoDB literal. This prevents user input such as `$name` from being interpreted as a field reference or aggregation expression.

### Ordering Modes

The implementation defines two stable ordering modes:

- **Most popular first:** score descending, popularity descending with missing popularity treated as zero, then package identifier ascending.
- **By name:** score descending, name ascending, then package identifier ascending.

The package identifier is the final tie-breaker in both modes. This is important for stable pagination: a page boundary remains unambiguous even when multiple entries have the same score, popularity, or name.

### Cursor Pagination

A cursor contains three values separated by the pipe character:

```text
score|packageId|secondary
```

The secondary value is `popularityOrZero` for most-popular ordering and `name` for name ordering. The parser treats the second separator as the boundary between the package identifier and the remainder, allowing a package name to contain a pipe character.

The implementation applies lexicographic continuation rules:

- Continue after a lower score.
- For equal scores, continue after the secondary sort value in the configured direction.
- For equal score and secondary value, continue after the package identifier.

Malformed cursors are logged and ignored, causing the request to serve the first page rather than failing the search. The aggregation fetches `limit + 1` hits; the extra hit is discarded and used to determine `hasMore`. The total count is calculated across all matches, independently of the cursor-limited hit branch.

## Tenant Identifier Provider

`DefaultTenantIdProvider` is a Spring service implementing the `TenantIdProvider` contract. It is conditional on the absence of another provider bean, so an application can replace the default with a tenant-resolution strategy appropriate to its runtime environment.

The tenant identifier is injected from the `TENANT_ID` configuration property. If the property is absent, the provider returns `oss`.

```mermaid
flowchart TD
    Application["Application component"] --> ProviderContract["TenantIdProvider"]
    ProviderContract --> CustomProvider{{"Custom provider available?"}}
    CustomProvider -->|"yes"| Custom["Application-specific provider"]
    CustomProvider -->|"no"| Default["DefaultTenantIdProvider"]
    Default --> TenantValue["TENANT_ID or oss"]
```

This fallback is particularly useful for OSS deployments with a single logical tenant. Multi-tenant or request-scoped deployments should provide their own `TenantIdProvider` so that tenant identity is not reduced to a static process configuration value.

## Runtime Integration

The module is a library artifact used by the tenant services through the OpenFrame OSS Library dependency set. The repository’s ecosystem metadata records the following relevant dependency:

- `com.openframe.oss:openframe-data-mongo-common:7.0.11`

The module does not itself configure MongoDB connections, indexes, retry policies, or tenant-isolation infrastructure. Those concerns belong to the consuming MongoDB synchronization and application configuration layers. This module supplies reusable repository behavior and the default tenant identity only.

## Operational Considerations

### Catalog Synchronization

Catalog synchronization should send batches containing stable entry identifiers. Because upserts use replacement semantics, callers should provide complete entry representations rather than partial documents.

### Pagination

Clients should treat cursors as opaque values. They should return the cursor from the last hit without parsing or modifying it, and use the same manager, query, ordering, and catalog snapshot context for the next request where possible.

### Tenant Configuration

Set `TENANT_ID` in the service environment when the default provider must identify a tenant other than `oss`. If tenant identity depends on a request, token, or other dynamic context, register a custom `TenantIdProvider` bean instead of relying on `DefaultTenantIdProvider`.

### Failure and Edge Cases

- An empty catalog batch performs no logical deletion.
- Missing popularity values are ranked as zero in popularity ordering.
- Invalid cursors do not produce a client-visible error in the implementation; they fall back to the first page and emit a warning.
- A zero-result search returns an empty hit set and a total of zero after the result-shaping stage.
- The cursor format depends on the repository’s ordering fields and should not be treated as a public serialization contract beyond opaque continuation use.

## Summary

The Openframe Data Mongo Common Repository module centralizes package-catalog persistence and search semantics while providing a safe default tenant identifier. Its repository implementation combines bulk replacement upserts with a ranked, stable, cursor-based MongoDB aggregation query. Its tenant provider remains deliberately minimal and replaceable, allowing consuming services to choose between static OSS configuration and application-specific tenant resolution.
