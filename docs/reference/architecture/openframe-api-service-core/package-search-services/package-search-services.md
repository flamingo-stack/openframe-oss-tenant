# Package Search Services

## Purpose

The Package Search Services module provides the package-manager-specific service layer for package discovery in the OpenFrame API. It presents a common search and package-details contract while hiding differences between Homebrew, Chocolatey, and WinGet catalogs.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's `openframe-api` service through `com.openframe.oss:openframe-api-service-core`. The pinned library version recorded for this repository is `7.0.11`.

The module contains four core components:

- `PackageManagerClient`: the strategy interface shared by all package-manager clients.
- `BrewPackageClient`: searches the local package catalog for Homebrew formulas and casks.
- `ChocoPackageClient`: searches the Chocolatey community feed and loads Chocolatey package metadata.
- `WingetPackageClient`: searches the local WinGet catalog and enriches package details from the WinGet CDN.

## Architectural Role

Package Search Services sits between API-facing package-search data fetchers and package metadata sources. The API layer can select a client by `PackageManagerType` without knowing whether a request is served from catalog data or an external repository.

```mermaid
flowchart LR
    Api["Package Search API Layer"] --> Contract["PackageManagerClient"]
    Contract --> Brew["BrewPackageClient"]
    Contract --> Choco["ChocoPackageClient"]
    Contract --> Winget["WingetPackageClient"]
    Brew --> Catalog["Package Catalog Repository"]
    Winget --> Catalog
    Choco --> ChocoFeed["Chocolatey Community Feed"]
    Winget --> WingetCdn["WinGet CDN"]
```

## Common Contract

`PackageManagerClient` defines two operations:

- `getPackageManagerType()` identifies the manager implemented by a client.
- `search(String query, String afterCursor, int limit)` returns a `PackageSearchResult` containing hits, pagination metadata, and manager-specific cursors.
- `findPackage(String packageId, BrewPackageType packageType)` returns `PackageDetails`. The `packageType` parameter disambiguates Homebrew formulas and casks; other managers ignore it.

The result model is intentionally manager-neutral. Search items and details can include an identifier, name, description, version, homepage, publisher, icon, license, popularity, tags, install command, and version history when the source provides those values.

## Homebrew Search

`BrewPackageClient` is a Spring service backed by `PackageCatalogRepository`.

### Search Behavior

The client calls `searchByName` with:

- `PackageManagerType.BREW` as the manager filter.
- The caller's query, cursor, and limit.
- `PackageCatalogOrder.MOST_POPULAR_FIRST` for ordering.

Each repository hit is converted to a `PackageSearchHit` containing a manager-neutral `PackageSearchItem` and the repository-provided cursor. The total count and `hasMore` flag are copied from the catalog page.

### Details Behavior

Package lookup is case-insensitive by package identifier. When no type is supplied, the client checks `FORMULA` first and then `CASK`. When a type is supplied, only that type is accepted. An absent match raises `PackageNotFoundException`.

The install command is derived from the catalog entry:

- Formula: `brew install <id>`
- Cask: `brew install --cask <id>`

Homebrew exposes the catalog entry's current version as a single `PackageVersion` when present. The client also carries through description, homepage, license, popularity, and package type.

## Chocolatey Search

`ChocoPackageClient` uses a configured Spring `RestClient` created by `PackageSearchRestClientFactory`. It parses Chocolatey OData XML through `ChocoFeedParser` and caches package details with Caffeine.

### Search Behavior

Chocolatey pagination uses `$skip`, so the client represents a hit cursor as its zero-based result index. A missing, invalid, or tampered cursor restarts from offset zero. The client requests one additional record beyond the requested limit, allowing it to calculate `hasMore` without a separate count request. The upstream feed is capped at 40 records, so the surrounding routing configuration must keep the effective limit below that cap.

The feed results are ranked within the returned page using `PackageMatcher`. Ranking considers match score, download count, and package identifier as a deterministic tie-breaker. Search descriptions prefer the summary and otherwise truncate long descriptions to 300 characters.

The search result does not provide a total count because the community feed does not supply one through this flow.

### Details Behavior

Details lookup retrieves the latest package entry by case-insensitive identifier, then requests package versions ordered by publication date. Missing packages raise `PackageNotFoundException`.

The client maps Chocolatey metadata into the neutral details model, including project URL, icon URL, download count, tags, summary or description, and version publication data. The install command is `choco install <id>`.

Details are cached by lower-cased package identifier. The cache uses the configured TTL and a maximum of 2,000 entries.

### Failure Handling

Transport failures, null response bodies, and feed parsing failures are normalized to `PackageSourceUnavailableException` with a user-facing temporary-unavailability message. OData search terms and identifiers are quoted and embedded single quotes are doubled before being sent to the feed.

## WinGet Search

`WingetPackageClient` combines the local `PackageCatalogRepository` with a configured WinGet CDN `RestClient`. It uses Caffeine to cache enriched package details with a maximum of 5,000 entries and the configured detail-cache TTL.

### Search Behavior

The client searches catalog entries with `PackageManagerType.WINGET` and `PackageCatalogOrder.BY_NAME`. Because WinGet publishes no install counts, the unfiltered catalog order is alphabetical. Repository cursors, total counts, and `hasMore` are passed through after mapping each entry to a search item.

WinGet search items include the package identifier, name, version, publisher, package manager, and the command `winget install -e --id <id>`.

### Details Behavior

The client first resolves the package identifier against the catalog, ignoring case. If no entry exists, it raises `PackageNotFoundException`. A successful lookup is cached by the catalog entry's package identifier.

For enrichment, the client:

1. Downloads compressed `versionData.mszyml` data from the CDN.
2. Decompresses the payload and parses version and relative-manifest-path pairs.
3. Loads the latest manifest as YAML.
4. Maps manifest fields such as package name, description, publisher, URLs, license, icon, and tags.
5. Produces package versions from the version data, falling back to the catalog's known version when the CDN has no version data.

Version data is parsed by the expected line prefixes rather than by treating the payload as generic YAML. This preserves version strings that could otherwise be interpreted as numeric values.

### Failure Handling

HTTP failures, empty response bodies, decompression failures, and malformed version or manifest payloads are normalized to `PackageSourceUnavailableException`. Decoder and parser implementation details are not exposed to API callers.

## Request And Data Flows

### Search Flow

```mermaid
sequenceDiagram
    participant Api as "API Layer"
    participant Client as "Package Manager Client"
    participant Source as "Catalog or Feed"
    Api->>Client: Search query, cursor, and limit
    Client->>Source: Request manager-specific page
    Source-->>Client: Entries and pagination data
    Client->>Client: Map entries to neutral search hits
    Client-->>Api: PackageSearchResult
```

### Details Flow

```mermaid
flowchart TD
    Start["Find package"] --> Manager{"Manager selected"}
    Manager -->|"Brew"| BrewLookup["Lookup catalog entry and package type"]
    Manager -->|"Chocolatey"| ChocoLookup["Fetch latest feed entry and versions"]
    Manager -->|"WinGet"| WingetLookup["Lookup catalog entry and fetch CDN metadata"]
    BrewLookup --> Details["Build PackageDetails"]
    ChocoLookup --> Details
    WingetLookup --> Details
    Details --> Result["Return details or source error"]
```

## Error Semantics

The module distinguishes two primary failure classes:

- `PackageNotFoundException`: the requested identifier cannot be resolved by the selected manager.
- `PackageSourceUnavailableException`: an external source cannot be reached, returns no usable body, or returns malformed data.

This separation lets API consumers distinguish an invalid or unknown package from a temporary catalog outage.

## Configuration And Runtime Dependencies

The clients rely on dependencies supplied by the OpenFrame OSS Library and the tenant's service runtime:

- Spring service discovery and `RestClient` for dependency injection and HTTP access.
- `PackageSearchRestClientFactory` for configured base URLs and timeouts.
- `PackageSearchProperties` for Chocolatey and WinGet source settings and cache TTLs.
- `PackageCatalogRepository` for catalog-backed Homebrew and WinGet lookups.
- Caffeine for Chocolatey and WinGet details caching.
- `ChocoFeedParser` for Chocolatey XML feeds.
- WinGet decompression and YAML parsing support for CDN metadata.

The module does not define HTTP routes itself. API-facing schema and resolver behavior are supplied by the surrounding API service, including the package-search data-fetching layer.

## Source Components

The four implementation files are maintained in the OpenFrame OSS Library:

- [`PackageManagerClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/PackageManagerClient.java)
- [`BrewPackageClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/BrewPackageClient.java)
- [`ChocoPackageClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/ChocoPackageClient.java)
- [`WingetPackageClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/WingetPackageClient.java)

## Operational Summary

Package Search Services provides a consistent API-facing abstraction over three different catalog strategies:

- Homebrew uses a repository-backed catalog with popularity ordering and formula/cask disambiguation.
- Chocolatey uses a live OData feed with index cursors, local relevance ranking, bounded probing, and cached details.
- WinGet uses an alphabetical repository-backed catalog and enriches details from compressed CDN version data and YAML manifests.

Together, these strategies let the OpenFrame API expose package discovery and installation metadata without coupling callers to manager-specific protocols, pagination formats, or source failure behavior.
