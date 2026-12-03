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

Each catalog hit is mapped to a `PackageSearchItem` containing:

- Package identifier and display name.
- Current catalog version.
- Description and homepage.
- Popularity.
- Homebrew package type.
- The generated installation command.
- The `BREW` manager identifier.

The client maps repository hits to `PackageSearchHit` objects without changing the repository cursor.

### Detail Lookup

The repository lookup is case-insensitive and can return multiple entries for the same package identifier. Homebrew distinguishes formulas from casks, so the requested `BrewPackageType` controls selection:

- If a type is provided, only that type is accepted.
- If no type is provided, lookup tries `FORMULA` first and then `CASK`.
- If no matching entry exists, the client throws `PackageNotFoundException`.

Details include the package metadata, popularity, package type, install command, and one known version when the catalog entry has a version. Tags are currently returned as an empty list because the catalog mapping does not provide tags in this implementation.

### Installation Commands

The command is derived from the package type:

```text
brew install <package-id>
brew install --cask <package-id>
```

The command is descriptive output. This module does not invoke it.

## Chocolatey Package Client

### Search Behavior

`ChocoPackageClient` uses a configured `RestClient` created by `PackageSearchRestClientFactory`. It queries the Chocolatey community OData feed through `Search()` with these source-side constraints:

- Latest versions only through the `IsLatestVersion` filter.
- Stable packages only through `includePrerelease=false`.
- An empty target framework.
- `$top` and `$skip` for page sizing and offset pagination.

The query is trimmed and safely quoted as an OData string literal. Embedded single quotes are doubled before the request is built.

The feed is probed with one additional row beyond the requested limit. That extra row is removed from the returned page and determines `hasMore`, avoiding a second count request. The service's router is expected to keep the requested limit below the feed's maximum page size.

Chocolatey cursors are zero-based result indexes. The cursor attached to a hit is the absolute index of that hit. On the next request, the client converts the cursor to an offset by adding one. A missing, malformed, or otherwise non-numeric cursor restarts at offset zero.

The feed page is ranked locally using this order:

1. Match score from package ID, display name, and description or summary.
2. Download count, descending.
3. Package ID, ascending, for deterministic ties.

Because the source does not provide a total count in this flow, Chocolatey search results return a `null` total while still reporting `hasMore` accurately.

### Detail Lookup and Caching

Details are cached by a lower-case package identifier using Caffeine. The cache size is limited to 2,000 entries and its expiration is configured by the Chocolatey detail cache TTL.

A cache miss performs two source operations:

1. Fetch the latest matching package through `Packages()` using a case-insensitive ID filter.
2. Fetch available versions through `FindPackagesById()`, ordered by published date descending.

If no latest record exists, the client throws `PackageNotFoundException`. If the version request returns no versions, the latest package is used as the only known version.

The detail response includes the package name, description, project URL, icon URL, download count, parsed tags, install command, and version metadata. The generated command is:

```text
choco install <package-id>
```

### Feed Parsing and Failure Handling

The Chocolatey feed is parsed by `ChocoFeedParser`. A null response body or parser failure is converted to `PackageSourceUnavailableException` with a user-facing availability message. Transport failures from `RestClient` receive the same domain exception, preserving the original exception as the cause where available.

## Winget Package Client

### Search Behavior

`WingetPackageClient` uses `PackageCatalogRepository` for search. Since winget does not publish install counts, results use `BY_NAME` ordering rather than popularity ordering. Catalog cursors, total counts, and `hasMore` are passed through in the same way as Homebrew.

Search items contain the catalog identifier, name, version, publisher, generated install command, and `WINGET` manager identifier. The `BrewPackageType` argument is not used for winget detail lookup because winget has no formula-versus-cask distinction.

### Detail Lookup and Caching

The client first finds a case-insensitive catalog entry by manager and package ID. Missing entries raise `PackageNotFoundException`. Successful entries are cached by the catalog package identifier using Caffeine, with a maximum of 5,000 entries and a configured detail cache TTL.

A cache miss enriches the catalog entry from winget CDN data:

1. Download `versionData.mszyml` under the package's ID and hash-prefix path.
2. Decompress the body with `Mszip`.
3. Parse version and relative-manifest-path pairs.
4. Download the latest manifest identified by the first version record.
5. Parse manifest metadata from YAML.

The version-data parser intentionally reads the relevant YAML lines directly. This preserves version strings such as `154.0` and `4.280` without a general YAML parser converting them to numeric values. When no version data is available, the catalog version becomes the only known version.

Manifest fields are mapped as follows:

| Manifest data | Detail field | Fallback |
|---|---|---|
| `PackageName` | Name | Catalog name |
| `Description` | Description | `ShortDescription` |
| `Publisher` | Publisher | Catalog publisher |
| `PackageUrl` | Homepage | `PublisherUrl` |
| `License` | License | None |
| First `Icons[].IconUrl` | Icon URL | None |
| `Tags` | Tags | Empty list |

The generated command is:

```text
winget install -e --id <package-id>
```

### CDN and Manifest Failure Handling

HTTP failures, null response bodies, decompression failures, malformed version data, and malformed manifest data are translated into `PackageSourceUnavailableException`. This keeps source-specific implementation details out of API responses and gives callers a consistent unavailable-source behavior.

## Search Data Flow

The following flow shows the principal difference between repository-backed search and the remote Chocolatey feed.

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

## Detail Data Flow

```mermaid
flowchart TD
    Request["Package detail request"] --> Manager["Manager-specific client"]
    Manager --> BrewDetail["Lookup Brew catalog entry"]
    Manager --> ChocoDetail["Fetch Chocolatey latest entry"]
    Manager --> WingetDetail["Lookup winget catalog entry"]
    BrewDetail --> BrewVersions["Build known Brew version"]
    ChocoDetail --> ChocoVersions["Fetch published versions"]
    WingetDetail --> VersionData["Fetch and decompress version data"]
    VersionData --> Manifest["Fetch latest YAML manifest"]
    BrewVersions --> Details["PackageDetails"]
    ChocoVersions --> Details
    Manifest --> Details
```

## Error Semantics

| Condition | Result |
|---|---|
| No matching package | `PackageNotFoundException` |
| Chocolatey transport or feed parsing failure | `PackageSourceUnavailableException` |
| winget transport, decompression, or manifest parsing failure | `PackageSourceUnavailableException` |
| Missing Chocolatey versions | Details contain the latest package as the only known version |
| Missing winget version data | Details contain the catalog version as the only known version |
| Invalid Chocolatey cursor | Search restarts from offset zero |
| Missing optional metadata | The corresponding field is null, empty, or populated from the documented fallback |

The clients intentionally distinguish a package that does not exist from a package source that cannot currently be reached. This distinction allows the API layer to report a stable not-found response without masking upstream availability problems.

## Configuration and Operational Considerations

The provided client implementations obtain remote-source settings from `PackageSearchProperties`:

- Chocolatey uses a configured base URL, request timeout, and detail cache TTL.
- winget uses a configured base URL, request timeout, and detail cache TTL.
- Homebrew uses the shared package catalog repository and therefore does not create a remote `RestClient` in this class.

`PackageSearchRestClientFactory` centralizes construction of the Chocolatey and winget HTTP clients. Caffeine caches reduce repeated detail and manifest requests, but cache expiration remains configuration-driven and source data can change after an entry is cached.

## Extension Points

To add another package manager, an implementation should:

1. Implement `PackageManagerClient`.
2. Return a new `PackageManagerType` from `getPackageManagerType()`.
3. Map source records to the shared package-search DTOs.
4. Define a cursor format that can be passed back through `afterCursor`.
5. Preserve the distinction between `PackageNotFoundException` and source-unavailable failures.
6. Generate an install command as data rather than executing it.
7. Register any required source configuration and ensure the API-layer client selection can discover the Spring service.

The existing clients demonstrate three useful integration patterns: repository-backed catalog search, remote OData search with offset cursors, and catalog-plus-CDN enrichment for detailed manifests.
