# Api Packagesearch Services

## Purpose

The Api Packagesearch Services module provides a common server-side abstraction for searching software packages and retrieving package details across Homebrew, Chocolatey, and Windows Package Manager (winget). It is implemented by the OpenFrame OSS Library and runs in this repository's `openframe/services/openframe-api` service.

The module exposes one provider-neutral contract, `PackageManagerClient`, and three Spring services that adapt provider-specific catalogs or feeds into shared package-search DTOs. The implementation is consumed at runtime through the `com.openframe.oss:openframe-api-service-core` artifact, pinned by this repository to version `7.0.11`.

Detailed implementation notes for the four provider clients are organized in [Package Manager Clients](api_packagesearch_services/package_manager_clients/package_manager_clients.md).

## Architecture Overview

The module separates provider selection and result modeling from provider-specific retrieval:

```mermaid
flowchart LR
    api["API Package Search Data Fetcher"] --> contract["Package Manager Client"]
    contract --> brew["Brew Package Client"]
    contract --> choco["Choco Package Client"]
    contract --> winget["Winget Package Client"]
    brew --> catalog["Package Catalog Repository"]
    winget --> catalog
    choco --> feed["Chocolatey Community Feed"]
    winget --> cdn["winget Catalog CDN"]
    brew --> dto["Shared Package Search DTOs"]
    choco --> dto
    winget --> dto
```

`PackageManagerClient` defines the stable boundary. Each implementation identifies its `PackageManagerType`, supports cursor-based search, and returns package details. The `packageType` argument is meaningful for Homebrew, where a package identifier can refer to either a formula or a cask; other implementations ignore it.

## Provider Responsibilities

### Homebrew

`BrewPackageClient` searches the persisted package catalog using the `BREW` manager type and orders results by popularity. It converts catalog hits into shared search items, preserves repository cursors, and reports the catalog total and continuation state.

For details, it resolves a package by identifier and, when supplied, by `BrewPackageType`. If no type is supplied, formula entries are preferred over casks. The client generates either `brew install <id>` or `brew install --cask <id>` and exposes the catalog version as the only known version when available.

### Chocolatey

`ChocoPackageClient` integrates with the Chocolatey OData community feed through a configured `RestClient`. It searches only latest-version entries, requests one extra record to determine `hasMore`, and uses zero-based item indexes as cursors for `$skip` pagination.

Search results are ranked locally by query relevance, download count, and package identifier. Detail requests retrieve the latest package and available versions, parse feed metadata, tokenize tags, and cache details for the configured TTL. Network, empty-body, and feed parsing failures are translated into `PackageSourceUnavailableException`; an absent package becomes `PackageNotFoundException`.

### Windows Package Manager

`WingetPackageClient` uses the persisted package catalog for searchable entries and orders results alphabetically because winget does not publish install counts. Detail requests use catalog metadata to locate compressed version data and manifests from the configured CDN.

The client decompresses and line-parses version data to preserve version strings exactly, then reads the latest YAML manifest for description, publisher, URLs, license, icon, and tags. Detail results are cached with a bounded Caffeine cache. Missing catalog entries produce `PackageNotFoundException`; transport or decoding failures are normalized to `PackageSourceUnavailableException`.

## Search And Detail Flow

```mermaid
sequenceDiagram
    participant Caller as "API Caller"
    participant Fetcher as "Package Search Data Fetcher"
    participant Client as "Selected Package Manager Client"
    participant Source as "Catalog or External Source"
    participant Result as "Shared Package DTOs"

    Caller->>Fetcher: Search or request package details
    Fetcher->>Client: search or findPackage
    Client->>Source: Query provider-specific source
    Source-->>Client: Page, package entry, or provider metadata
    Client->>Result: Map to shared result model
    Result-->>Fetcher: Return normalized result
    Fetcher-->>Caller: Return package data
```

Search uses the raw cursor returned by the previous `PackageSearchHit`. Catalog-backed clients pass that cursor to the repository. Chocolatey interprets it as an item index and converts it into the feed's `$skip` offset. This keeps cursor semantics behind the provider contract while allowing each source to use its native pagination strategy.

## Shared Behavior And Error Handling

- All clients are Spring `@Service` components and implement the same `PackageManagerClient` interface.
- Search results use shared `PackageSearchResult`, `PackageSearchHit`, and `PackageSearchItem` models.
- Detail results use shared `PackageDetails` and `PackageVersion` models.
- Unknown package identifiers raise `PackageNotFoundException`.
- Provider outages and malformed provider responses are represented as `PackageSourceUnavailableException` where the provider is remote.
- Install commands are generated from provider-specific package identifiers rather than accepted as caller input.
- Caching is applied to Chocolatey and winget detail retrieval, while Homebrew reads the package catalog directly.

## Dependencies

The module relies on components from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core:7.0.11`, including package-search DTOs, package catalog documents and repositories, package-manager enums, provider exceptions, REST client construction, and winget decompression support.

The implementation source is maintained in the OpenFrame OSS Library:

- [BrewPackageClient](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/BrewPackageClient.java)
- [ChocoPackageClient](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/ChocoPackageClient.java)
- [PackageManagerClient](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/PackageManagerClient.java)
- [WingetPackageClient](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/WingetPackageClient.java)

## Operational Considerations

Provider URLs, timeouts, and cache TTLs are supplied through `PackageSearchProperties`. Chocolatey and winget must therefore be configured with reachable provider endpoints. A provider outage does not silently become an empty result: remote failures are surfaced through the module's source-unavailable exception path.

The module does not define public HTTP routes in the provided components. API exposure and provider selection are performed by surrounding API data-fetcher and application layers.
