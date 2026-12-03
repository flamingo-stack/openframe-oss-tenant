# Rmm Software Matching Service

The Rmm Software Matching Service module correlates software reported by managed devices with package-catalog entries used by OpenFrame RMM workflows. It is implemented in the OpenFrame OSS Library and consumed by this repository through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11`.

The module covers three matching strategies:

- **Manager-native identifiers:** Winget package IDs and Homebrew formula or cask tokens are looked up directly.
- **Adoption correlation:** Programs reported by Windows inventory or Chocolatey are correlated with catalog entries using package family names, product codes, upgrade codes, normalized names, and publishers.
- **macOS application correlation:** Installed applications are matched to Homebrew casks using bundle identifiers, bundle-ID prefixes, application names, aliases, and cask metadata.

All matchers return one `PackageMatch` per input program in input order. A match can be positive, absent, or ambiguous; ambiguity is preserved rather than silently converted into an unsafe package association.

## Module Position

The module belongs to the MongoDB synchronization and RMM software service area of the OpenFrame OSS Library. Its catalog data is read through `PackageCatalogRepository`, while tenant scoping is supplied by `TenantIdProvider` for the cached Homebrew cask index.

```mermaid
flowchart LR
    Inventory["Installed program inventory"] --> Matcher["Rmm Software Matching Service"]
    Catalog["Package catalog repository"] --> Matcher
    Matcher --> Match["PackageMatch results"]
    Match --> Adoption["Adoption and software state workflows"]
    Match --> Delivery["RMM package operations"]
    Tenant["Tenant identity"] --> Cache["Tenant scoped cask index cache"]
    Cache --> Matcher
```

## Matching Architecture

The common `PackageMatcher` contract identifies the Fleet source, declares whether the result is intended for adoption, and matches an ordered list of installed programs. Concrete implementations select a manager-specific strategy.

```mermaid
flowchart TD
    Contract["PackageMatcher contract"] --> WingetInstalled["Winget installed package matcher"]
    Contract --> BrewPackage["Brew package matcher"]
    Contract --> BrewCaskPackage["Brew cask package matcher"]
    Contract --> WingetAdoption["Winget program adoption matcher"]
    Contract --> ChocoAdoption["Chocolatey adoption matcher"]
    WingetAdoption --> Correlator["Program package correlator"]
    ChocoAdoption --> Correlator
    Correlator --> CatalogRepository["Package catalog repository"]
    WingetInstalled --> CatalogRepository
    BrewPackage --> CatalogRepository
    BrewCaskPackage --> BrewPackage
    BrewPackage --> FormulaOrCask["Formula or cask catalog entries"]
    BrewApp["Brew app matcher"] --> CaskCache["Brew cask index cache"]
    CaskCache --> CaskIndex["Brew cask index"]
    BrewApp --> CaskIndex
```

## Sub-Modules

### [Brew Matching](rmm-software-matching-service/brew_matching/brew_matching.md)

Builds and caches a tenant-specific Homebrew cask index, matches macOS applications using conservative bundle-ID and name rules, and handles Homebrew formula and cask tokens. It distinguishes adoption of an application from software already managed by Homebrew.

### [Program Correlation](rmm-software-matching-service/program_correlation/program_correlation.md)

Implements Winget-style correlation for program inventory. It prioritizes strong identifiers, uses architecture-aware name searches before plain names, applies publisher constraints, and preserves ambiguity when multiple catalog candidates remain.

### [Manager Matchers](rmm-software-matching-service/manager_matchers/manager_matchers.md)

Documents the manager-facing adapters that expose the common contract for Winget, Homebrew, and Chocolatey, including their Fleet sources and adoption semantics.

The detailed child documents above are the complete documentation set generated for this module.

## End-to-End Processing

```mermaid
sequenceDiagram
    participant Inventory as Inventory source
    participant Adapter as Manager matcher
    participant Catalog as Package catalog
    participant Correlator as Correlation strategy
    participant Result as RMM software workflow

    Inventory->>Adapter: Ordered installed programs
    Adapter->>Catalog: Lookup manager-specific keys
    Adapter->>Correlator: Correlate when adoption is required
    Correlator-->>Adapter: Match, no match, or ambiguity
    Adapter-->>Result: One result per input program
    Result->>Result: Persist or evaluate software state
```

## Result Semantics

- **Positive match:** The catalog entry is sufficiently identified for the manager and reported program.
- **No package:** Required identifiers are absent, the record is excluded by safety rules, or no catalog entry satisfies the strategy.
- **Ambiguous match:** Multiple plausible packages remain, or a device can report more than one identifier for the same software title. Callers should not treat this as a unique package association.
- **Ordering:** Results retain the order of the supplied program list, allowing callers to associate each result with its source row.

## Safety And Data-Quality Rules

The matching logic deliberately favors false negatives over unsafe associations:

- System components are excluded from program adoption correlation.
- Name-only correlation requires a publisher and is weaker than product, upgrade, or package-family identifiers.
- A candidate with a different installed version is not accepted as a definitive match.
- Homebrew apps without bundle identifiers are not matched by display name alone.
- Apple-owned apps, nested applications, and known App Store, Setapp, or iOS editions are excluded from cask adoption matching.
- Cask variants are reduced to a base package only when the candidate set proves that relationship.
- Formula and cask entries sharing a token are disambiguated by the reported Homebrew type.

## Caching And Tenant Isolation

`BrewCaskIndexCache` keeps one `BrewCaskIndex` per tenant and expires entries five minutes after write. A cache miss loads only catalog entries classified as Homebrew casks. The tenant ID is part of the cache key, preventing one tenant's cask metadata from being reused for another tenant.

## Dependencies And Delivery

The module is supplied at runtime by the OpenFrame OSS Library dependency:

- Artifact: `com.openframe.oss:openframe-data-mongo-sync`
- Version: `7.0.11`
- Source package: `com.openframe.data.service.rmm.software.matching`

Source implementation files are maintained in the library repository:

- [BrewAppMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewAppMatcher.java)
- [BrewCaskIndex](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndex.java)
- [BrewCaskIndexCache](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndexCache.java)
- [BrewCaskPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskPackageMatcher.java)
- [BrewPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewPackageMatcher.java)
- [ChocoAdoptionMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ChocoAdoptionMatcher.java)
- [PackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/PackageMatcher.java)
- [ProgramPackageCorrelator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ProgramPackageCorrelator.java)
- [WingetInstalledPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetInstalledPackageMatcher.java)
- [WingetPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetPackageMatcher.java)

## Maintenance Guidance

When changing a matcher, preserve the ordered-result contract and add coverage for positive, absent, and ambiguous outcomes. Changes to catalog keys or normalization should be evaluated across all managers because adoption correlation and manager-native matching intentionally use different evidence thresholds.