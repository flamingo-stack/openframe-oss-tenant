# Package Catalog And Tenancy

The Package Catalog And Tenancy module provides two shared persistence concerns for OpenFrame services:

- A MongoDB-backed package catalog repository that upserts package metadata and searches it with ranked, cursor-based pagination.
- A default tenant identity provider that supplies the tenant identifier used by multi-tenant components when no application-specific provider is configured.

The module is supplied by the `com.openframe.oss:openframe-data-mongo-common` library at version `7.0.11`. The OpenFrame OSS Tenant service consumes that library and assembles these capabilities into its API, client, and management services.

## Module Position In The System

The module sits at the shared data layer. Package search services call the repository abstraction, while MongoDB stores catalog entries. Tenant-aware services obtain the active tenant through `TenantIdProvider`; the default implementation reads the deployment environment when an override is absent.

```mermaid
flowchart LR
    Services["OpenFrame Services"] --> PackageSearch["Package Search Services"]
    PackageSearch --> Repository["Package Catalog Repository"]
    Repository --> MongoDB["MongoDB Catalog"]
    Services --> TenantProvider["Tenant ID Provider"]
    TenantProvider --> Environment["TENANT_ID Environment Value"]
    Library["openframe-data-mongo-common"] --> Repository
    Library --> TenantProvider
```

The repository and provider are library components rather than tenant-specific implementations. Their source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common).

## Responsibilities

### Package Catalog Persistence

`PackageCatalogRepositoryCustom` defines the package catalog operations exposed beyond the standard Spring Data repository contract:

- `upsertAll(List<PackageCatalogEntry> entries)` inserts or replaces a batch of catalog entries.
- `searchByName(PackageManagerType manager, String nameQuery, PackageCatalogOrder order, String afterCursor, int limit)` returns a ranked page of entries for one package manager.

`PackageCatalogRepositoryImpl` implements those operations with `MongoTemplate` aggregation pipelines and unordered bulk writes.

### Tenant Identity Resolution

`DefaultTenantIdProvider` implements `TenantIdProvider` as a fallback Spring service. It reads `TENANT_ID`, defaulting to `oss` when the variable is absent. The bean is conditional: an application-provided `TenantIdProvider` takes precedence.

This allows the same library code to run in a single-tenant OpenFrame OSS deployment while preserving an extension point for hosted or tenant-specific deployments.

## Package Catalog Architecture

```mermaid
flowchart TD
    Caller["Package Search Caller"] --> Contract["PackageCatalogRepositoryCustom"]
    Contract --> Implementation["PackageCatalogRepositoryImpl"]
    Implementation --> Bulk["Unordered Bulk Replace"]
    Bulk --> Catalog["PackageCatalogEntry Documents"]
    Implementation --> Pipeline["MongoDB Aggregation Pipeline"]
    Pipeline --> Filter["Manager Filter"]
    Filter --> Score["Name Scoring"]
    Score --> Rank["Deterministic Ranking"]
    Rank --> Page["Cursor Page And Total"]
    Page --> Result["Package Catalog Page"]
    Catalog --> Pipeline
```

The implementation works with package catalog documents identified by their document ID. It does not maintain a separate write model for the bulk operation: each incoming `PackageCatalogEntry` replaces the document with the same identifier, and missing documents are created through upsert semantics.

See the [package catalog repository contract](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryCustom.java) and [repository implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryImpl.java).

## Catalog Write Flow

`upsertAll` uses `MongoTemplate.bulkOps` in unordered mode. Each entry is matched by `_id` and replaced with `FindAndReplaceOptions.options().upsert()`. Unordered execution allows MongoDB to process operations without preserving input order, which is appropriate because entries are independent by identifier.

```mermaid
sequenceDiagram
    participant Publisher as Catalog Publisher
    participant Repository as Package Catalog Repository
    participant Mongo as MongoDB
    Publisher->>Repository: upsertAll(entries)
    Repository->>Repository: Build unordered replacement operations
    Repository->>Mongo: Bulk replace by entry ID with upsert
    Mongo-->>Repository: Bulk operation result
    Repository-->>Publisher: Completion
```

The method does not expose per-entry results in its interface. Callers should treat completion as the outcome of the batch operation and use the service's normal logging or error handling for failures.

## Catalog Search Flow

`searchByName` builds one aggregation pipeline with these stages:

1. Match the requested `PackageManagerType`.
2. Add a numeric name score.
3. Remove entries with no name match.
4. Sort according to the requested `PackageCatalogOrder`.
5. Use a facet to produce both page hits and the total matching count.
6. Return at most `limit` entries and indicate whether another page exists.

```mermaid
flowchart LR
    Request["Manager, Name Query, Order, Cursor, Limit"] --> ManagerFilter["Filter By Package Manager"]
    ManagerFilter --> NameScore["Compute Match Score"]
    NameScore --> Matched["Keep Score Greater Than Zero"]
    Matched --> Ordering["Apply Requested Ordering"]
    Ordering --> CursorFilter["Apply Cursor To Hits"]
    Ordering --> Total["Count All Matches"]
    CursorFilter --> LimitPlusOne["Read Limit Plus One"]
    LimitPlusOne --> Shape["Trim Page And Set Has More"]
    Total --> Shape
    Shape --> Response["PackageCatalogPage"]
```

MongoDB collation is configured as English, strength 2, for case-insensitive comparisons. The scoring expression also lowercases both operands because `$indexOfCP` does not apply collation by itself. The user query is inserted as a literal, so text such as `$name` remains a search string rather than being interpreted as a MongoDB field expression.

## Name Matching And Ranking

The name score has four levels:

| Score | Match type | Meaning |
| ---: | --- | --- |
| 3 | Exact | The lowercased package name equals the lowercased query. |
| 2 | Prefix | The package name begins with the query. |
| 1 | Contains | The query occurs after the beginning of the package name. |
| 0 | No match | The query does not occur in the package name. |

An empty query is treated as a prefix of every name. Consequently, the same search pipeline can list the complete catalog while still applying the selected ordering and pagination rules.

After scoring, entries with score `0` are excluded. The score is the primary sort key, so exact matches precede prefixes and prefixes precede contains matches.

## Ordering Modes

The repository defines two deterministic orderings:

### Most Popular First

The sort keys are:

1. Score descending.
2. Popularity descending, treating a missing popularity value as zero.
3. Package ID ascending.

This keeps equally relevant entries stable and ensures that a cursor identifies a unique position even when popularity values are equal.

### By Name

The sort keys are:

1. Score descending.
2. Name ascending.
3. Package ID ascending.

The configured case-insensitive collation governs name comparison, while the package ID remains the final tie-breaker.

## Cursor Pagination

The cursor is an opaque string with three components:

```text
score|packageId|secondary
```

The `secondary` value is the ordering-specific field: popularity for the popular-first ordering or name for the name ordering. The parser treats everything after the second separator as the secondary value, which permits a package name to contain the separator.

For every ordering, the cursor contains all sort keys. The next-page predicate selects rows that are:

- Lower in score, or
- At the same score and later in the secondary ordering, or
- At the same score and secondary value but later by package ID.

The implementation requests `limit + 1` hits. It returns only the first `limit` and sets `hasMore` when the extra hit exists. The total count is calculated independently of the cursor, so it represents all entries matching the manager and name query rather than only the remaining rows.

Invalid or blank cursors do not fail the request. A blank cursor starts from the first page. An invalid cursor is logged and treated as if the first page had been requested.

## Tenant Identity Resolution

```mermaid
flowchart TD
    Application["Application Starts"] --> Existing["TenantIdProvider Already Defined?"]
    Existing -->|"Yes"| Custom["Use Application Provider"]
    Existing -->|"No"| Default["Create DefaultTenantIdProvider"]
    Default --> Variable["Read TENANT_ID"]
    Variable --> Present["Value Present?"]
    Present -->|"Yes"| Configured["Return Configured Tenant ID"]
    Present -->|"No"| Oss["Return oss"]
```

`DefaultTenantIdProvider` is annotated with `@Service` and `@ConditionalOnMissingBean`. Its injected value uses the Spring expression `${TENANT_ID:oss}`. Therefore:

- `TENANT_ID` explicitly selects the tenant identity for the process.
- An absent `TENANT_ID` selects `oss`.
- A different `TenantIdProvider` prevents the default bean from being used.

The provider returns the configured value directly through `getTenantId()`. Tenant validation, request authentication, and tenant-specific authorization remain responsibilities of the consuming service layers.

See the [default tenant ID provider source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/service/DefaultTenantIdProvider.java).

## Runtime Configuration

| Setting | Default | Used by | Effect |
| --- | --- | --- | --- |
| `TENANT_ID` | `oss` | `DefaultTenantIdProvider` | Supplies the fallback tenant identifier. |
| MongoDB connection and database settings | Application configuration | `MongoTemplate` | Selects the MongoDB deployment used for catalog persistence. |
| MongoDB collation support | English, strength 2 in the search pipeline | `PackageCatalogRepositoryImpl` | Makes catalog name matching and name ordering case-insensitive. |

The module itself does not define a MongoDB connection. The consuming Spring application must configure `MongoTemplate` and the relevant MongoDB infrastructure.

## Operational Considerations

- **Catalog isolation:** Search always filters by `PackageManagerType`; callers must provide the manager appropriate for the requested package ecosystem.
- **Stable pagination:** Package ID is always the final ordering key, preventing ambiguous page boundaries for equal scores and secondary values.
- **Popularity defaults:** Missing popularity values behave as zero only for the popular-first ordering.
- **Batch behavior:** Bulk upserts are unordered and replace whole catalog documents by ID. Producers should send complete entries rather than partial patches.
- **Cursor handling:** Cursors should be treated as opaque values by API layers. They encode implementation sort keys and should not be edited by clients.
- **Tenant fallback:** `oss` is a safe default for the OSS deployment model, but multi-tenant deployments should set `TENANT_ID` or provide a deliberate tenant provider.
- **Result shape:** The search response includes hits, a total count, and a `hasMore` indicator. Total counting is independent of the page cursor and may be more expensive than retrieving the page alone for large catalogs.

## Module Boundaries

This module does not implement package-manager discovery, package installation, package updates, API authorization, or tenant provisioning. It supplies the persistence and identity primitives that those higher-level services can compose:

- Package search services define how catalog data is requested and presented.
- MongoDB infrastructure supplies the `MongoTemplate` used for reads and writes.
- Application security and tenant services decide which tenant is active and whether a caller may access it.
- Package catalog producers provide complete `PackageCatalogEntry` values for upsert.

Keeping these responsibilities separate lets the repository provide consistent ranking and pagination without coupling it to a particular API transport or package-manager workflow.

## Source And Version

The components documented here come from `com.openframe.oss:openframe-data-mongo-common`, pinned by OpenFrame OSS Tenant to version `7.0.11`. The source links above identify the exact library revision represented by the supplied components.
