# Rmm Software Matching

The Rmm Software Matching module identifies the package-catalog entry represented by software reported from managed devices. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by the tenant service at version `7.0.11`.

The module sits at the boundary between device inventory and software management. It accepts normalized installed-program records, selects a matcher according to the inventory source, queries the package catalog when necessary, and returns one `PackageMatch` per input program in the original order. A match may be a confirmed package, an ambiguous candidate, or an explicit no-match result.

## Purpose and Scope

Rmm Software Matching supports four inventory and adoption paths:

- Homebrew formulas and casks, where the package manager reports its own package token.
- macOS applications, where an application bundle identifier and application names must be correlated to Homebrew casks.
- Winget-installed packages, where the package identifier is authoritative.
- Programs discovered independently of a package manager, where Winget-style keys or Chocolatey catalog correlations are used for adoption.

The module does not install, update, or remove software. It produces the catalog identity and match state that downstream software projection and RMM workflows can use.

## Ownership and Source

All ten core components are supplied by the OpenFrame OSS Library, rather than defined in this tenant repository. The source files are in the `openframe-data-mongo-sync` artifact:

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

## Architecture Overview

The matchers share a small contract and return a uniform result. Catalog-backed matchers use `PackageCatalogRepository`; the application matcher builds a tenant-scoped, five-minute index to avoid rebuilding cask lookup maps for every inventory batch.

```mermaid
flowchart LR
    inventory["Installed program inventory"] --> selector["Source-specific matcher"]
    selector --> brew["Homebrew matching"]
    selector --> winget["Winget matching"]
    selector --> choco["Chocolatey adoption"]
    brew --> catalog["Package catalog repository"]
    winget --> catalog
    choco --> catalog
    brew --> result["PackageMatch"]
    winget --> result
    choco --> result
    result --> projector["Software projection and RMM workflows"]
```

### Contract and Result Semantics

`PackageMatcher` defines three responsibilities:

1. `getFleetSource()` identifies the inventory source associated with the matcher.
2. `isForAdoption()` distinguishes a package manager that should adopt an independently discovered program from a manager that reports software it already owns.
3. `match(List<InstalledProgram>)` returns exactly one result for each input program, preserving input order.

`PackageMatch` represents the outcome. The implementation uses three practical states:

- A package match, created with `PackageMatch.of(...)`.
- An ambiguous match, optionally carrying the best candidate for display or follow-up handling.
- No package, created with `PackageMatch.noPackage()`.

The explicit no-match behavior prevents missing catalog data from being confused with a successful correlation. Ambiguity is retained when multiple package identities could describe the same device software.

## Matcher Responsibilities

### Homebrew Formula Matching

`BrewPackageMatcher` handles formula inventory. It lowercases each reported program name and treats that value as the Homebrew package token. It loads catalog entries using the `BREW` manager and the requested token set, filters out entries without package IDs or versions, and groups results by normalized package ID.

The public matcher uses `BrewPackageType.FORMULA`. The package-level overload also accepts `CASK`, allowing `BrewCaskPackageMatcher` to reuse the same token lookup while preserving the type reported by the device. If formula and cask entries share a token, the reported type is preferred.

`BrewPackageMatcher` is not an adoption matcher. Homebrew already installed the reported package, so the result represents the package managed by Homebrew rather than a package that should be adopted from generic program inventory.

### Homebrew Cask Package Matching

`BrewCaskPackageMatcher` is a thin adapter over `BrewPackageMatcher`. It reports `FleetSource.HOMEBREW_CASKS`, delegates with the cask type, and is not used for adoption. This keeps token lookup, catalog filtering, and formula-versus-cask disambiguation in one implementation.

### macOS Application Matching

`BrewAppMatcher` correlates application inventory to Homebrew casks and reports `FleetSource.APPS`. It is an adoption matcher because an application discovered by the operating-system inventory may not have been installed by Homebrew.

The algorithm deliberately requires more than a display-name match:

1. Read and normalize the bundle identifier.
2. Reject empty identifiers, Apple-owned bundle IDs, known nested applications, and identifiers that indicate App Store, Setapp, or iOS editions.
3. Build a set of names from application file names, or from the display name when file names are unavailable.
4. Find strong cask candidates from casks that install or are named as the application.
5. Find weaker candidates from casks that remove or display as the application.
6. Intersect those candidates with exact or prefix bundle-ID matches.
7. Prefer candidates supported by both identity and name evidence.
8. Collapse a cask base and its variants when the base explains all candidates.
9. Select the best candidate by non-variant preference, popularity, and package ID.
10. Return an ambiguous result when more than one candidate remains.

A bundle identifier by itself is intentionally insufficient in the fallback path. If only exact bundle-ID candidates remain, the matcher also requires a shared meaningful word between the application names and cask metadata. This avoids treating cleanup relationships or unrelated applications as positive matches.

### Brew Cask Index

`BrewCaskIndex` precomputes lookup maps over valid catalog entries. It indexes:

- Application names that a cask installs.
- Application names that a cask removes.
- Cask display names.
- Current package IDs and historical aliases.
- Exact application bundle IDs.
- Bundle-ID prefixes.

Entries without a package ID or application-name metadata are excluded because fonts and command-line tools do not establish an application identity. The index returns package IDs, while the matcher resolves those IDs back to `PackageCatalogEntry` objects.

`BrewCaskIndexCache` stores one index per tenant using Caffeine. Entries expire five minutes after write. On a cache miss, it obtains the current tenant ID, loads catalog entries for manager `BREW` and package type `CASK`, and constructs a new index. Tenant partitioning prevents one tenant's cask catalog from being reused for another tenant.

### Winget Installed-Package Matching

`WingetInstalledPackageMatcher` handles packages that Winget itself reports as installed. It extracts Winget IDs from every program, performs one catalog query for the distinct IDs, and maps each program back to its catalog entry.

A program with no ID or an ID absent from the catalog produces no match. A program with multiple IDs produces an ambiguous result because devices can report different IDs for software grouped under one Fleet title; selecting one ID could cause a later update order to target the wrong device package.

This matcher reports `FleetSource.WINGET_PACKAGES` and is not an adoption matcher.

### Winget-Style Program Correlation

`ProgramPackageCorrelator` applies a Winget-like search strategy to programs that do not arrive as authoritative Winget package rows. `WingetPackageMatcher` uses it for `PackageManagerType.WINGET`, while `ChocoAdoptionMatcher` reuses it for `PackageManagerType.CHOCO` because Chocolatey catalog entries carry Winget-compatible keys.

For each program, the correlator normalizes:

- Product codes.
- Upgrade codes.
- Package family names.
- Search names, including architecture-aware and plain forms.
- Publisher names.

System components are excluded from catalog lookup. Strong keys are product codes, upgrade codes, and package family names. Name matching is allowed only when a publisher is present, and it requires normalized name and publisher agreement.

When architecture-specific names produce candidates, they are preferred over the plain name. Strong-key candidates are preferred over name-and-publisher candidates. Remaining candidates are narrowed by `PackageCandidateTieBreak`, then selected by popularity, package ID length, and package ID. A package with a different version from the reported program is not accepted as a definitive match; the result becomes no-match or ambiguous depending on whether alternatives exist.

`WingetPackageMatcher` is not an adoption matcher. `ChocoAdoptionMatcher` reports `FleetSource.PROGRAMS` and is an adoption matcher because Chocolatey needs catalog correlation to adopt generic program inventory.

## End-to-End Data Flow

```mermaid
sequenceDiagram
    participant Device as "Device inventory"
    participant Matcher as "Rmm Software Matching"
    participant Cache as "Brew cask index cache"
    participant Catalog as "Package catalog repository"
    participant Result as "Software projection"

    Device->>Matcher: InstalledProgram list
    Matcher->>Matcher: Select source-specific strategy
    alt Homebrew application inventory
        Matcher->>Cache: Get tenant-scoped cask index
        Cache->>Catalog: Load BREW cask entries on cache miss
        Catalog-->>Cache: PackageCatalogEntry list
        Cache-->>Matcher: BrewCaskIndex
        Matcher->>Matcher: Correlate bundle ID and names
    else Token or package ID inventory
        Matcher->>Catalog: Query manager and package IDs
        Catalog-->>Matcher: PackageCatalogEntry list
    else Generic program inventory
        Matcher->>Catalog: Query correlation keys
        Catalog-->>Matcher: Candidate entries
        Matcher->>Matcher: Apply strong-key and tie-break rules
    end
    Matcher-->>Result: Ordered PackageMatch list
```

## Dependencies and Integration Points

The module depends on shared library types and services:

- `InstalledProgram` is the normalized input model for operating-system inventory.
- `PackageMatch` is the output model used to communicate confirmed, ambiguous, and absent matches.
- `PackageCatalogEntry` supplies package IDs, manager metadata, versions, popularity, aliases, application names, bundle IDs, and correlation keys.
- `PackageManagerType` distinguishes Homebrew, Winget, and Chocolatey catalog partitions.
- `BrewPackageType` distinguishes Homebrew formulas from casks.
- `FleetSource` records whether the result came from applications, Homebrew packages, Homebrew casks, Winget packages, or generic programs.
- `PackageCatalogRepository` performs manager- and key-based catalog searches.
- `TenantIdProvider` supplies the tenant key used by `BrewCaskIndexCache`.
- `SoftwareProjector` is the adjacent projection component that consumes software-related results in the broader RMM software pipeline.

The tenant's pinned dependency set identifies `com.openframe.oss:openframe-data-mongo-sync:7.0.11` as the provider of these components. The source links above point to the indexed library commit used for the component definitions.

## Operational Characteristics

### Ordering and Cardinality

Every matcher preserves the order of the input list and returns one result per input program. Callers can therefore associate a result with its source inventory row by position without reconstructing a join.

### Tenant Isolation

Catalog queries are performed through tenant-aware repository infrastructure. The cask index cache explicitly keys entries by tenant ID, and a cache miss loads only the current tenant's cask catalog.

### Conservative Matching

The implementation favors false negatives over unsafe package ownership:

- Missing identifiers do not become name-only matches for applications.
- System components are excluded from generic correlation.
- Version mismatches are rejected or marked ambiguous.
- Multiple authoritative IDs remain ambiguous.
- Casks without application keys cannot answer application matching.
- Variant and cleanup relationships are collapsed only under explicit base or shared-word rules.

### Performance

Homebrew formula, cask, and Winget package matchers batch catalog queries over distinct tokens or IDs. Application matching avoids repeated catalog queries through the five-minute tenant-scoped cask index. Generic program correlation batches all relevant product codes, upgrade codes, package family names, and normalized names into one repository lookup.

## Failure and Ambiguity Handling

The module does not throw for ordinary correlation failures represented by missing data. Typical outcomes are:

- `noPackage`: no usable key, no catalog entry, an excluded system component, or insufficient evidence.
- `of(entry)`: one catalog entry is supported by the applicable matching rules.
- `ambiguous(...)`: multiple entries remain plausible, or the input carries multiple identities that cannot safely be reduced to one package.

Repository or infrastructure failures are outside the matching result model and are expected to be handled by the surrounding service and persistence layers.

## Maintenance Guidance

Changes to matching rules should preserve the following invariants:

1. Keep one output per input and preserve ordering.
2. Keep manager and package-type constraints explicit in repository queries.
3. Do not use display names alone to adopt macOS applications.
4. Preserve ambiguity when a device can legitimately report multiple package identities.
5. Treat catalog aliases and variants as evidence, not as automatic equivalence.
6. Retain tenant scoping for cached indexes.
7. Add regression coverage for negative matches as well as successful correlations, especially for Apple applications, nested bundles, App Store editions, system components, version mismatches, and shared formula/cask tokens.

## Summary

Rmm Software Matching is a conservative, source-aware correlation layer. Homebrew and Winget use authoritative package identifiers where available; macOS application adoption combines bundle-ID and name evidence; generic program adoption uses normalized Winget-style keys and deterministic candidate tie-breaking. The common `PackageMatcher` contract makes these strategies interchangeable while preserving source metadata, tenant isolation, ordering, and explicit ambiguity for downstream RMM software management.
