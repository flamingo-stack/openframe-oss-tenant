# Api Packagesearch Services

## Scope

The Api Packagesearch Services module is the provider-adapter layer in `com.openframe.oss:openframe-api-service-core`. It exposes one package-search contract while integrating Homebrew, Chocolatey, and WinGet catalogs. The implementation is consumed by the OpenFrame API service and is sourced from the OpenFrame OSS Library.

## Common Contract

`PackageManagerClient` defines three operations:

- `getPackageManagerType()` identifies the provider.
- `search(String query, String afterCursor, int limit)` returns normalized results and provider-owned continuation cursors.
- `findPackage(String packageId, BrewPackageType packageType)` returns normalized details. The package type disambiguates Homebrew formula and cask records and is ignored by other providers.

All adapters produce `PackageSearchResult`, `PackageSearchHit`, `PackageSearchItem`, `PackageDetails`, and `PackageVersion` values. Missing records use `PackageNotFoundException`; remote-source failures are translated to `PackageSourceUnavailableException` where applicable.

## Provider Implementations

### Brew Package Client

`BrewPackageClient` queries `PackageCatalogRepository` for the `BREW` manager, ordering search results by popularity. It maps catalog entries to search items and details, reports the catalog total, and preserves repository cursors.

Detail lookup is case-insensitive and applies a requested `BrewPackageType`. With no type, the lookup order is `FORMULA`, then `CASK`. Formula installation uses `brew install <id>`, while cask installation uses `brew install --cask <id>`. A catalog version becomes the sole known `PackageVersion`; a missing version produces an empty version list.

### Choco Package Client

`ChocoPackageClient` uses a configured `RestClient` and `ChocoFeedParser` to call the Chocolatey community OData feed. Search calls `Search()` with the latest-version filter, excludes prereleases, and requests one extra row so `hasMore` can be calculated without a count request. Cursors are zero-based result indexes. Missing or invalid cursors restart at offset zero.

Results are ranked by query relevance, download count, and package ID. Detail lookup finds the latest package case-insensitively, then loads published versions through `FindPackagesById()`. Search descriptions prefer summaries and truncate fallback descriptions to 300 characters. Details are cached by lower-case package ID with a configured TTL and a maximum of 2,000 entries.

Network errors, null responses, and feed parsing errors become `PackageSourceUnavailableException` with a stable user-facing message. A missing latest entry becomes `PackageNotFoundException`. Chocolatey installation commands use `choco install <id>`.

### Winget Package Client

`WingetPackageClient` searches the `WINGET` catalog through `PackageCatalogRepository`, ordering results by name because WinGet does not publish install counts. Catalog results include the package ID, name, version, publisher, and `winget install -e --id <id>` command.

For details, the client combines the catalog entry with compressed version data and the latest manifest downloaded from the configured catalog CDN. Version metadata is parsed line by line to preserve exact strings, including versions that could be misread as floating-point numbers. Manifest fields enrich name, description, publisher, homepage, license, icon, and tags, with catalog values used as fallbacks. If version data is unavailable but the catalog has a version, that version is retained as the only known version.

WinGet details are cached by package ID with a configured TTL and a maximum of 5,000 entries. Missing catalog records produce `PackageNotFoundException`; download, decompression, and manifest parsing failures produce `PackageSourceUnavailableException`.

## Interaction Model

```mermaid
flowchart TD
    Caller["API caller"] --> Contract["PackageManagerClient"]
    Contract --> Brew["BrewPackageClient"]
    Contract --> Choco["ChocoPackageClient"]
    Contract --> Winget["WingetPackageClient"]
    Brew --> Repo["PackageCatalogRepository"]
    Winget --> Repo
    Choco --> Feed["Chocolatey OData feed"]
    Winget --> Cdn["WinGet catalog CDN"]
    Brew --> Result["Normalized package DTOs"]
    Choco --> Result
    Winget --> Result
```

## Provider Comparison

| Provider | Search source | Ordering | Total count | Detail source | Cache limit |
| --- | --- | --- | --- | --- | --- |
| Homebrew | Package catalog repository | Most popular first | Available | Catalog entry | Not configured in this client |
| Chocolatey | Community OData feed | Relevance, downloads, ID | Not returned | Latest entry and published versions | 2,000 entries |
| WinGet | Package catalog repository | Package name | Available | Catalog entry, version data, and manifest | 5,000 entries |

## Source Files

- [BrewPackageClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/BrewPackageClient.java)
- [ChocoPackageClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/ChocoPackageClient.java)
- [PackageManagerClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/PackageManagerClient.java)
- [WingetPackageClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/service/packagesearch/WingetPackageClient.java)
