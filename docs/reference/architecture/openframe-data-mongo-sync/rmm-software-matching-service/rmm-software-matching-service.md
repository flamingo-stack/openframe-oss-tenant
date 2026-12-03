# Rmm Software Matching Service

## Overview

The Rmm Software Matching Service is the software-correlation layer used to identify which catalog package corresponds to software reported by managed devices. It is implemented in the OpenFrame OSS Library and consumed by OpenFrame OSS Tenant through the `openframe-data-mongo-sync` artifact at version `7.0.11`.

The module converts installed-program records into ordered `PackageMatch` results. A result can identify a catalog entry, indicate that the match is ambiguous, or indicate that no catalog package was found. Matching preserves the input order so callers can associate each result with the originating installed-program row.

The module supports four operational paths:

- Homebrew formulas, matched by the reported package token.
- Homebrew casks, matched by the reported package token and cask type.
- macOS applications, matched for adoption using bundle identifiers and cask metadata.
- Winget and Chocolatey programs, correlated with catalog keys using Winget-style search rules.

## Module Location and Ownership

The implementation belongs to the `com.openframe.data.service.rmm.software.matching` package in the OpenFrame OSS Library. The tenant service assembles it through the pinned `com.openframe.oss:openframe-data-mongo-sync:7.0.11` dependency rather than redefining these matchers locally.

Source files:

- [PackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/PackageMatcher.java)
- [BrewPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewPackageMatcher.java)
- [BrewCaskPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskPackageMatcher.java)
- [BrewAppMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewAppMatcher.java)
- [BrewCaskIndex](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndex.java)
- [BrewCaskIndexCache](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndexCache.java)
- [ProgramPackageCorrelator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ProgramPackageCorrelator.java)
- [WingetPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetPackageMatcher.java)
- [WingetInstalledPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetInstalledPackageMatcher.java)
- [ChocoAdoptionMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ChocoAdoptionMatcher.java)

## Architecture Overview

```mermaid
flowchart LR
    Device["Installed Program Records"] --> Dispatcher["Package Matcher Implementations"]
    Dispatcher --> Brew["Homebrew Matching"]
    Dispatcher --> Correlator["Program Package Correlator"]
    Brew --> Catalog["Package Catalog Repository"]
    Correlator --> Catalog
    Catalog --> Results["Ordered Package Match Results"]
    Results --> Adoption["Adoption or Inventory Processing"]

    subgraph brew_path["Homebrew Path"]
        Brew --> CaskIndex["Tenant Cask Index"]
        CaskIndex --> CaskCache["Five Minute Tenant Cache"]
    end
```

## Matching Contract

`PackageMatcher` defines the common contract for all strategies:

- `getFleetSource()` identifies the source category assigned to the result, such as Homebrew packages, Homebrew casks, Winget packages, or programs.
- `isForAdoption()` distinguishes package-manager-owned observations from program observations that can be adopted into a manager-managed package.
- `match(...)` returns exactly one result per input program, in input order.

A matcher must not silently reorder records. This is important because downstream inventory and adoption processing uses positional correspondence between the osquery rows and the returned matches.

## Matching Strategies

### Homebrew Formulas and Casks

`BrewPackageMatcher` extracts each reported program name as a lower-case token and performs a package-catalog lookup for the Homebrew manager. It filters entries without a package identifier or version and prefers the catalog entry whose package type matches the type reported by the device. Formula matching is the default path.

`BrewCaskPackageMatcher` delegates to the same matcher with the cask type and reports the `HOMEBREW_CASKS` source. Both paths are manager-owned observations, so they are not adoption matches.

### macOS Application Adoption

`BrewAppMatcher` handles applications that Homebrew may manage even when the device reports the application separately from the cask. It uses a tenant-scoped cask index and combines:

1. Bundle identifier equality or bundle-identifier prefix matches.
2. Strong name evidence from application names, cask install names, and normalized tokens.
3. Weaker name evidence from removed application names and display names.
4. Variant reduction and deterministic tie-breaking by variant status, popularity, and package identifier.

Apple applications, known nested applications, applications without a usable bundle identifier, and App Store, Setapp, or iOS editions are excluded. This prevents a display-name coincidence from causing an unsafe adoption.

### Winget Program Correlation

`WingetPackageMatcher` delegates program correlation to `ProgramPackageCorrelator` for the Winget manager. The correlator searches product codes, upgrade codes, package-family names, and normalized name-plus-publisher keys. Architecture-qualified names are tried before plain names. System components are excluded.

Strong code or package-family matches take precedence over name-and-publisher matches. When multiple candidates remain, the package tie-break rules and catalog popularity determine whether the result is a unique or ambiguous match. A catalog entry with a different version is never accepted as a definitive match.

### Winget-Installed Packages

`WingetInstalledPackageMatcher` is used when the device reports Winget package identifiers directly. It looks up those identifiers in the Winget catalog. A program with multiple identifiers is marked ambiguous because devices grouped under a common title can report different package IDs, and using one ID for a shared update order could target the wrong device.

### Chocolatey Adoption

`ChocoAdoptionMatcher` reuses `ProgramPackageCorrelator` with the Chocolatey manager. Chocolatey does not provide an independent correlation mechanism in this module; its catalog entries carry Winget-compatible keys. The matcher therefore treats the result as an adoption candidate and reports it under the generic `PROGRAMS` source.

## Data Flow

```mermaid
sequenceDiagram
    participant Device as "Managed Device"
    participant Matcher as "Matcher Strategy"
    participant Repo as "Package Catalog Repository"
    participant Index as "Tenant Cask Index Cache"
    participant Consumer as "RMM Software Consumer"

    Device->>Matcher: Report installed program rows
    alt Homebrew application adoption
        Matcher->>Index: Get tenant cask index
        Index->>Repo: Load Brew cask entries on cache miss
        Repo-->>Index: Return catalog entries
        Index-->>Matcher: Return indexed cask metadata
    else Token or key correlation
        Matcher->>Repo: Query manager and matching keys
        Repo-->>Matcher: Return catalog candidates
    end
    Matcher-->>Consumer: Ordered package matches
```

## Tenant-Scoped Caching

`BrewCaskIndexCache` stores one `BrewCaskIndex` per tenant ID using Caffeine. Entries expire five minutes after writing. A cache miss loads only catalog entries classified as Homebrew casks, then builds indexes for application names, removed names, display names, current and historical tokens, exact bundle IDs, and bundle-ID prefixes.

The tenant key prevents cask metadata from one tenant from being reused for another tenant. The cache is an optimization only; repository data remains the source of truth.

## Candidate Safety and Ambiguity

The matching code favors conservative outcomes:

- No catalog key or insufficient evidence yields `noPackage`.
- Multiple plausible candidates yield an ambiguous result rather than an arbitrary adoption.
- Exact identifiers and package-family names outrank names alone.
- Version mismatches are rejected by program correlation.
- Homebrew variants are collapsed only when a clear base package owns all variants.
- Deterministic popularity and identifier ordering makes repeated decisions stable.

These rules are especially important for adoption, where a false positive can cause a package manager to claim software it did not install.

## Integration Notes

The module depends on the OpenFrame OSS Library's package-catalog documents, repository abstraction, tenant-ID provider, and RMM software model. The tenant service supplies the runtime wiring and surrounding RMM workflows through its pinned library dependencies. This module itself does not define HTTP endpoints, scheduled jobs, or deployment manifests.

For repository-level deployment and service composition, consult the OpenFrame OSS Tenant configuration and manifests. The matching implementation source remains in the linked OpenFrame OSS Library files above.

## Operational Summary

| Matcher | Fleet source | Adoption candidate | Primary evidence |
|---|---|---:|---|
| `BrewPackageMatcher` | Homebrew packages | No | Homebrew package token and package type |
| `BrewCaskPackageMatcher` | Homebrew casks | No | Homebrew cask token and package type |
| `BrewAppMatcher` | Apps | Yes | Bundle ID plus cask names and variants |
| `WingetPackageMatcher` | Programs | No | Winget-style catalog correlation |
| `WingetInstalledPackageMatcher` | Winget packages | No | Reported Winget package ID |
| `ChocoAdoptionMatcher` | Programs | Yes | Winget-compatible catalog keys under Chocolatey |

## Maintenance Considerations

When changing matching behavior, preserve result ordering and the distinction between `noPackage`, unique, and ambiguous matches. Changes to cask keys should be evaluated together with cache invalidation and tenant isolation. Changes to catalog lookup keys should retain the strong-key-before-name fallback ordering, because that ordering is the primary guard against accidental cross-package adoption.


## Detailed Sub-Modules

- [Brew Matching](brew_matching/brew_matching.md) covers Homebrew formula, cask, and application adoption matching.
- [Program Correlation](program_correlation/program_correlation.md) covers identifier normalization, catalog lookup, candidate selection, and version safety.
- [Package Matchers](package_matchers/package_matchers.md) documents the common matcher contract and manager-specific adapters.
