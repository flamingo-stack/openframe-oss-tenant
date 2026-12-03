# Package Manager Clients

## Introduction

The Package Manager Clients module provides the package-search integration used by the OpenFrame API service. It presents a common client contract for searching package catalogs and loading package details while hiding the differences between Homebrew, Chocolatey, and winget data sources.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's `openframe/services/openframe-api` service through `com.openframe.oss:openframe-api-service-core` version `7.0.11`.

The implementation is composed of:

- `PackageManagerClient`, the common service contract.
- `BrewPackageClient`, backed by the OpenFrame package catalog repository.
- `ChocoPackageClient`, backed by the Chocolatey community OData feed.
- `WingetPackageClient`, backed by the OpenFrame package catalog plus winget CDN manifests.

Source files:

- [`PackageManagerClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/PackageManagerClient.java)
- [`BrewPackageClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/BrewPackageClient.java)
- [`ChocoPackageClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/ChocoPackageClient.java)
- [`WingetPackageClient.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/WingetPackageClient.java)

## Responsibilities

The module has four primary responsibilities:

1. Select a package-manager-specific implementation through `PackageManagerType`.
2. Search packages using manager-appropriate ordering and pagination.
3. Normalize catalog or feed records into shared `PackageSearchResult`, `PackageSearchHit`, `PackageSearchItem`, `PackageDetails`, and `PackageVersion` DTOs.
4. Convert source failures and missing packages into API-domain exceptions instead of exposing transport, parsing, or decoder internals.

It does not execute installation commands. Each implementation returns a platform-specific command such as `brew install`, `choco install`, or `winget install -e --id`; a caller is responsible for deciding whether and how that command is executed.

## Architecture Overview

All implementations are Spring services and implement the same interface. The API layer can therefore depend on the abstraction while the selected client handles source-specific behavior.

```mermaid
flowchart LR
    ApiService["OpenFrame API Service"] --> ClientContract["PackageManagerClient"]
    ClientContract --> Brew["BrewPackageClient"]
    ClientContract --> Choco["ChocoPackageClient"]
    ClientContract --> Winget["WingetPackageClient"]
    Brew --> Catalog["PackageCatalogRepository"]
    Winget --> Catalog
    Choco --> Chocolatey["Chocolatey Community Feed"]
    Winget --> WingetCdn["winget CDN Manifests"]
    Brew --> SharedDtos["Shared Package DTOs"]
    Choco --> SharedDtos
    Winget --> SharedDtos
```

The clients are part of the `openframe-api-service-core` library, while the running service is assembled by this repository's OpenFrame API application. The library source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).

## Common Client Contract

`PackageManagerClient` defines two operations and one identity method:

| Operation | Purpose |
|---|---|
| `getPackageManagerType()` | Identifies the implementation as `BREW`, `CHOCO`, or `WINGET`. |
| `search(query, afterCursor, limit)` | Returns a page of normalized search hits and pagination metadata. |
| `findPackage(packageId, packageType)` | Returns normalized details for one package. `packageType` is meaningful for Homebrew and ignored by other managers. |

The `afterCursor` value is deliberately opaque to the caller. Each client owns its cursor format. This allows repository-backed clients and remote-feed clients to use different pagination strategies without changing the API contract.

```mermaid
sequenceDiagram
    participant Api as API Service
    participant Client as PackageManagerClient
    participant Source as Package Source
    Api->>Client: search(query, afterCursor, limit)
    Client->>Source: manager-specific lookup
    Source-->>Client: source records
    Client-->>Api: PackageSearchResult
    Api->>Client: findPackage(packageId, packageType)
    Client->>Source: manager-specific detail lookup
    Source-->>Client: detail records
    Client-->>Api: PackageDetails
```

## Brew Package Client

### Search Behavior

`BrewPackageClient` searches `PackageCatalogRepository` for entries whose manager is `BREW`. Results are ordered by `MOST_POPULAR_FIRST`, and the repository supplies the cursor, total count, and `hasMore` value.

Each catalog hit is mapped to a `PackageSearchItem` containing the package identifier, display name, current catalog version, description, homepage, popularity, Homebrew package type, generated installation command, and manager identifier. Repository cursors are preserved.

### Detail Lookup

The repository lookup is case-insensitive and can return multiple entries for the same package identifier. Homebrew distinguishes formulas from casks:

- A provided `BrewPackageType` selects only that type.
- Without a type, lookup tries `FORMULA` first and then `CASK`.
- No matching entry raises `PackageNotFoundException`.

Details include package metadata, popularity, package type, install command, and one known version when the catalog entry has a version. Tags are returned as an empty list by this implementation.

### Installation Commands

```text
brew install <package-id>
brew install --cask <package-id>
```

The command is descriptive output. This module does not invoke it.

## Chocolatey Package Client

### Search Behavior

`ChocoPackageClient` uses a configured `RestClient` created by `PackageSearchRestClientFactory`. It queries the Chocolatey community OData feed through `Search()` with latest-version, stable-package, target-framework, `$top`, and `$skip` constraints.

The query is trimmed and safely quoted as an OData string literal. Embedded single quotes are doubled before the request is built. One additional row is requested to determine `hasMore`, avoiding a second count request.

Chocolatey cursors are zero-based result indexes. The client ranks each page by query match score, download count, and package identifier. Because the source does not provide a total count in this flow, Chocolatey results return a null total while still reporting `hasMore`.

### Detail Lookup and Caching

Details are cached by a lower-case package identifier using Caffeine. The cache is limited to 2,000 entries and uses the configured Chocolatey detail cache TTL.

A cache miss fetches the latest matching package through `Packages()` and available versions through `FindPackagesById()`, ordered by published date descending. If no latest record exists, the client throws `PackageNotFoundException`. If no versions are returned, the latest package is the only known version.

```text
choco install <package-id>
```

### Failure Handling

Transport failures, null response bodies, and feed parser failures are converted to `PackageSourceUnavailableException`. The original transport or parsing cause is preserved where available.

## Winget Package Client

### Search Behavior

`WingetPackageClient` uses `PackageCatalogRepository` for search. Since winget does not publish install counts, results use `BY_NAME` ordering. Catalog cursors, totals, and `hasMore` are passed through like Homebrew.

Search items contain the catalog identifier, name, version, publisher, generated install command, and `WINGET` manager identifier. The Homebrew package-type argument is ignored.

### Detail Lookup and Caching

The client finds a case-insensitive catalog entry by manager and package ID. Missing entries raise `PackageNotFoundException`. Successful entries are cached by catalog package identifier using a maximum of 5,000 entries and a configured detail cache TTL.

A cache miss downloads compressed version data, decompresses it with `Mszip`, parses version and relative-manifest-path pairs, downloads the latest manifest, and parses its YAML metadata. Version data is parsed line by line so values such as `154.0` and `4.280` retain their original representation.

Manifest values provide name, description, publisher, homepage, license, icon, and tags, with catalog metadata used as documented fallbacks. When version data is absent, the catalog version is the only known version.

```text
winget install -e --id <package-id>
```

### Failure Handling

HTTP failures, null response bodies, decompression failures, malformed version data, and malformed manifests become `PackageSourceUnavailableException`.

## Search Data Flow

```mermaid
flowchart TD
    Query["Search query and cursor"] --> Select["Select package manager client"]
    Select --> BrewSearch["Homebrew catalog search"]
    Select --> ChocoSearch["Chocolatey OData search"]
    Select --> WingetSearch["winget catalog search"]
    BrewSearch --> BrewPage["Catalog page with popularity order"]
    ChocoSearch --> ChocoPage["Feed page with offset and probe row"]
    WingetSearch --> WingetPage["Catalog page with name order"]
    BrewPage --> Normalize["Normalize DTOs and cursors"]
    ChocoPage --> Rank["Rank feed entries"]
    Rank --> Normalize
    WingetPage --> Normalize
    Normalize --> Result["PackageSearchResult"]
```

## Extension Points

A new package manager should implement `PackageManagerClient`, return a distinct `PackageManagerType`, map source records to shared DTOs, define its cursor format, preserve not-found versus unavailable-source semantics, generate an install command as data, and register its configuration and Spring service for API-layer selection.
