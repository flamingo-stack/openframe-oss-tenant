# Api Packagesearch Services

## Purpose

The Api Packagesearch Services module provides the package-manager integration layer used by the OpenFrame API. It presents a common search and package-detail contract while adapting provider-specific catalogs and remote feeds into OpenFrame package-search DTOs.

The module is implemented in the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11`, consumed by the OpenFrame API service in this repository. The four supplied service components are provider adapters for Homebrew, Chocolatey, and WinGet, plus the shared client contract.

## Architecture Overview

The module follows a provider-adapter design. API-facing orchestration can select a `PackageManagerClient` by `PackageManagerType`, then call the same `search` and `findPackage` operations regardless of the backing catalog.

```mermaid
flowchart LR
    Api["OpenFrame API"] --> Contract["PackageManagerClient"]
    Contract --> Brew["BrewPackageClient"]
    Contract --> Choco["ChocoPackageClient"]
    Contract --> Winget["WingetPackageClient"]
    Brew --> Catalog["PackageCatalogRepository"]
    Winget --> Catalog
    Choco --> ChocoFeed["Chocolatey OData feed"]
    Winget --> WingetCdn["WinGet catalog CDN"]
    Brew --> Dto["Package-search DTOs"]
    Choco --> Dto
    Winget --> Dto
```

## Responsibilities

- Normalize provider-specific search results into `PackageSearchResult` and `PackageSearchHit` values.
- Normalize package details into `PackageDetails`, including installation commands, metadata, tags, and known versions.
- Preserve provider-specific pagination through opaque or provider-derived cursors.
- Distinguish Homebrew formulas from casks when a package identifier is ambiguous.
- Translate remote-source failures into `PackageSourceUnavailableException` and missing packages into `PackageNotFoundException`.
- Cache expensive Chocolatey and WinGet detail lookups according to provider configuration.

## Provider Components

The module contains one shared contract and three provider adapters. Each adapter maps provider-specific records into the same package-search DTOs while retaining provider-specific pagination and failure behavior.

| Component | Role |
| --- | --- |
| `PackageManagerClient` | Common search and detail contract. |
| `BrewPackageClient` | Popularity-ordered catalog search with formula and cask disambiguation. |
| `ChocoPackageClient` | Chocolatey OData search, relevance ranking, version retrieval, and detail caching. |
| `WingetPackageClient` | Alphabetical catalog search plus CDN-backed manifest and version enrichment. |

For implementation details, provider behavior, source references, and operational considerations, see [Api Packagesearch Services](api-packagesearch-services/api-packagesearch-services.md).

## Search Flow

```mermaid
flowchart TD
    Start["Search request"] --> Select["Select package manager"]
    Select --> Adapter["Invoke provider adapter"]
    Adapter --> Source["Query catalog or remote feed"]
    Source --> Normalize["Map provider data to DTOs"]
    Normalize --> Cursor["Attach continuation cursor"]
    Cursor --> Result["Return PackageSearchResult"]
```

Catalog-backed providers return repository totals and cursors. Chocolatey uses an extra probe row and index cursors because its remote feed is offset-based.

## Detail Resolution Flow

```mermaid
flowchart TD
    Request["Package detail request"] --> Provider["Provider client"]
    Provider --> Cache{"Cached details?"}
    Cache -->|"yes"| Return["Return PackageDetails"]
    Cache -->|"no"| Lookup["Resolve catalog or remote metadata"]
    Lookup --> Versions["Resolve known versions"]
    Versions --> Command["Build install command"]
    Command --> Store["Cache assembled details when configured"]
    Store --> Return
```

A missing package produces `PackageNotFoundException`. Provider timeouts, malformed feeds, null bodies, or invalid downloaded manifests produce `PackageSourceUnavailableException` where the provider supports remote-source error translation.

## Data and Configuration Boundaries

The module depends on package-search DTOs and package-catalog types supplied by the OpenFrame library ecosystem. Catalog access, remote base URLs, timeouts, and cache lifetimes are supplied by the surrounding API service configuration rather than hard-coded deployment routes.
