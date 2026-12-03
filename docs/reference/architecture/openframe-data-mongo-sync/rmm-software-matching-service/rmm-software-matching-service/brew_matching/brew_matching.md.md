# Rmm Software Matching Service/Brew Matching/Brew Matching.Md

The Rmm Software Matching Service/Brew Matching/Brew Matching.Md module identifies Homebrew-managed software reported by Fleet and resolves each installed program to a package-catalog entry. It supports both Homebrew formulae and casks, and it separately matches macOS applications for adoption by using bundle identifiers, application names, and the tenant's cached cask catalog.

The implementation is provided by the OpenFrame OSS Library `openframe-data-mongo-sync` artifact, consumed by OpenFrame OSS Tenant at version `7.0.11`. The source files are maintained in the library repository:

- [BrewAppMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewAppMatcher.java)
- [BrewCaskIndex](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndex.java)
- [BrewCaskIndexCache](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndexCache.java)
- [BrewCaskPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskPackageMatcher.java)
- [BrewPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewPackageMatcher.java)

## Purpose and Scope

Rmm Software Matching Service/Brew Matching/Brew Matching.Md covers three related resolution paths:

1. **Formula matching** maps a reported Homebrew package token to a catalog entry of type `FORMULA`.
2. **Cask matching** maps a reported Homebrew cask token to a catalog entry of type `CASK`.
3. **Application matching** maps a discovered macOS application to a cask for adoption when the application was not necessarily installed by Homebrew.

The first two paths trust the package name reported by Homebrew. The application path is deliberately more conservative: an application name alone is insufficient, so the matcher requires bundle-identifier evidence or a bundle identifier and name agreement.

## Architecture Overview

The module is composed of two matcher families. `BrewPackageMatcher` performs token lookups against the package catalog. `BrewCaskPackageMatcher` supplies the cask-specific Fleet source while delegating the lookup to `BrewPackageMatcher`. `BrewAppMatcher` uses a tenant-scoped `BrewCaskIndex` obtained through `BrewCaskIndexCache`.

```mermaid
flowchart LR
    Programs["Installed Programs"] --> PackageMatcher["BrewPackageMatcher"]
    Programs --> AppMatcher["BrewAppMatcher"]
    CaskMatcher["BrewCaskPackageMatcher"] --> PackageMatcher
    PackageMatcher --> Catalog["PackageCatalogRepository"]
    AppMatcher --> Cache["BrewCaskIndexCache"]
    Cache --> Index["BrewCaskIndex"]
    Cache --> Catalog
    Catalog --> Matches["Package Matches"]
    Index --> Matches
```

All five components are Spring-managed where appropriate. Lombok constructor injection supplies repository and cache dependencies. The matcher contracts return a result for every input program, using a no-package result when resolution is not safe.

## Component Responsibilities

### BrewPackageMatcher

`BrewPackageMatcher` resolves programs reported by Homebrew itself.

- Its default Fleet source is `HOMEBREW_PACKAGES`.
- It is not an adoption matcher.
- It extracts a lower-case token from each program name.
- It ignores programs with a missing name.
- It queries `PackageCatalogRepository` only for the distinct reported tokens.
- It excludes catalog entries without a package identifier or version.
- It groups entries by lower-case package identifier.
- When a formula and cask share a token, it prefers the entry whose `BrewPackageType` equals the reported type.

The public matching operation treats reports as formulae. The package-level operation also accepts an explicit type, which allows the cask adapter to reuse the same lookup logic.

### BrewCaskPackageMatcher

`BrewCaskPackageMatcher` adapts the shared package matcher for casks.

- Its Fleet source is `HOMEBREW_CASKS`.
- It is not an adoption matcher because the source report explicitly says Homebrew installed the cask.
- It delegates to `BrewPackageMatcher` with `BrewPackageType.CASK`.

This separation preserves the reported package type when a formula and cask have the same token.

### BrewAppMatcher

`BrewAppMatcher` matches installed applications to casks for adoption.

- Its Fleet source is `APPS`.
- It is an adoption matcher.
- It obtains the current tenant's cask index once per batch.
- It normalizes bundle identifiers and candidate names to lower case.
- It combines bundle-identifier and name evidence before selecting a package.
- It returns an ambiguous result when multiple candidates remain, while still exposing the best candidate selected by the deterministic comparator.

The matcher rejects missing bundle identifiers, Apple-owned bundle identifiers, known nested applications, and bundle identifiers associated with App Store, Setapp, or iOS editions.

### BrewCaskIndex

`BrewCaskIndex` transforms a list of catalog entries into lookup maps. It indexes only entries with both a package identifier and application names, because entries such as fonts or command-line tools do not establish an installed macOS application.

The index contains these lookup dimensions:

| Index | Evidence |
| --- | --- |
| Application name | Cask declares that it installs the application |
| Removed application name | Cask declares that it removes or replaces the application |
| Display name | Catalog display name matches a discovered name |
| Current or old token | Current package identifier or catalog alias matches a normalized name token |
| Exact bundle identifier | Cask declares the exact application bundle identifier |
| Bundle-identifier prefix | Cask declares a prefix of the discovered bundle identifier |

`withBundleIdPrefixOf` performs a prefix scan over the prefix index. All other dimensions resolve keys through precomputed maps.

### BrewCaskIndexCache

`BrewCaskIndexCache` provides a tenant-isolated, five-minute Caffeine cache.

1. `TenantIdProvider` supplies the current tenant identifier.
2. The tenant identifier is used as the cache key.
3. On a miss, `PackageCatalogRepository` loads entries filtered to manager `BREW` and type `CASK`.
4. The entries are converted into a `BrewCaskIndex`.
5. The index is reused until its five-minute time-to-live expires.

The cache avoids rebuilding all lookup maps for every application report while preventing one tenant's cask catalog from being reused for another tenant.

## Formula and Cask Matching Flow

```mermaid
flowchart TD
    Start["Reported Homebrew Program"] --> Token["Normalize Program Name"]
    Token --> HasToken{"Token present?"}
    HasToken -->|"No"| NoMatch["Return no package"]
    HasToken -->|"Yes"| Query["Query catalog by package identifiers"]
    Query --> Valid["Keep entries with identifier and version"]
    Valid --> Type["Prefer reported Brew package type"]
    Type --> Result["Return package match"]
```

For a formula report, the default type is `FORMULA`. For a cask report, `BrewCaskPackageMatcher` passes `CASK`. The catalog query is case-insensitive at the grouping stage because both reported tokens and catalog identifiers are normalized to lower case.

If no token is available, the implementation returns one no-package result per input program. If a token is available but no catalog entry exists, that program also receives a no-package result.

## Application Matching Flow

```mermaid
flowchart TD
    App["Discovered macOS Application"] --> Bundle["Normalize Bundle Identifier"]
    Bundle --> Reject{"Safe bundle evidence?"}
    Reject -->|"No"| NoApp["Return no package"]
    Reject -->|"Yes"| Names["Build normalized app names"]
    Names --> Strong["Find strong name casks"]
    Names --> Weak["Find weak name casks"]
    Bundle --> Ids["Find exact and prefix ID casks"]
    Strong --> Agree["Intersect ID and strong names"]
    Weak --> AgreeWeak["Intersect ID and weak names"]
    Ids --> Agree
    Ids --> AgreeWeak
    Agree --> Choose["Collapse variants and rank"]
    AgreeWeak --> Choose
    Choose --> Result["Return package or ambiguous match"]
```

### Input Rejection Rules

An application is rejected before catalog matching when any of these conditions is true:

- The bundle identifier is absent or blank.
- The identifier begins with `com.apple.`.
- Fleet marks the application as a known nested application by setting `topLevelApp` to `false`.
- The bundle identifier ends with an App Store, Setapp, or iOS edition marker, including forms such as `mas`, `appstore`, `setapp`, or `ios`.

When Fleet did not provide a path, `topLevelApp` may be unknown. Unknown is allowed; a known nested application is refused.

### Name Normalization

The application matcher uses Fleet's application file names when available. Otherwise it uses the display name. Names are trimmed, lower-cased, and empty values are removed. A trailing `.app` is stripped from the display name. For index lookups, punctuation and plus signs are normalized into token separators, so names such as `Example+App` can align with package tokens such as `example-app`.

### Evidence Strength

The matcher distinguishes stronger and weaker name evidence:

- **Strong evidence:** the cask lists the application under its installed application names, or the cask token or alias matches the normalized application token.
- **Weak evidence:** the cask lists the application as removed, or its catalog display name matches the discovered name.

The selection order is:

1. Bundle identifier combined with strong name evidence.
2. Bundle identifier combined with weak name evidence.
3. Exact bundle identifier plus a shared word between the application name and cask metadata.
4. No match when exact bundle evidence exists but no meaningful name relationship remains.

This prevents a cask that merely cleans up another application from being adopted as the installed application.

## Candidate Selection and Ambiguity

Candidate variants are collapsed only when a base cask is present with its variants. For example, a base token and tokens using the base followed by `@` are represented by the base candidate. Unrelated candidates are not merged.

The best candidate is selected with this ordering:

1. Prefer a non-variant package identifier.
2. Prefer higher popularity, treating missing popularity as last.
3. Break remaining ties by package identifier.

A single candidate produces a normal package match. Multiple candidates produce an ambiguous match whose best candidate is the deterministic winner. This lets downstream adoption workflows distinguish confidence from ranking.

## Data and Dependency Boundaries

```mermaid
flowchart LR
    Tenant["Tenant Context"] --> Provider["TenantIdProvider"]
    Provider --> Cache["Tenant Cask Cache"]
    CatalogRepo["PackageCatalogRepository"] --> CatalogData["Package Catalog Entries"]
    CatalogData --> BrewIndex["BrewCaskIndex"]
    Cache --> BrewIndex
    Report["Fleet Software Report"] --> Matchers["Brew Matchers"]
    BrewIndex --> Matchers
    Matchers --> Outcome["PackageMatch"]
```

The module does not write package records. Its persistence boundary is read-only through `PackageCatalogRepository`. The returned `PackageMatch` values are consumed by the surrounding RMM software-management flow, which decides how matched software is stored, adopted, or reported.

The key catalog fields used by this module are:

- Package manager, filtered to `BREW`.
- Brew package type, distinguishing `FORMULA` from `CASK`.
- Package identifier and version.
- Current package name and aliases.
- Application names, weak application names, and display name.
- Exact bundle identifiers and bundle-identifier prefixes.
- Popularity used for deterministic ranking.

## Operational Characteristics

### Performance

Formula and cask package matching deduplicates tokens before querying the repository, then performs in-memory grouping for the result set. Application matching builds the cask index once per cache population and uses set operations for exact, prefix, name, and bundle evidence.

The bundle-prefix lookup is a scan across registered prefixes. Its cost depends on the number of prefixes in the tenant's cask catalog rather than the number of reported applications.

### Cache Freshness

The cask index expires five minutes after being written. Catalog changes may therefore take up to the cache TTL to affect application adoption matching. Formula and direct cask package matching query the repository for each batch and do not use this cask-index cache.

### Failure and No-Match Behavior

The matchers favor safe non-adoption over speculative adoption:

- Missing identifiers, names, or catalog entries result in no-package matches.
- Application evidence that cannot distinguish an app from a related or alternate edition is rejected.
- Multiple valid candidates remain explicitly ambiguous.
- Catalog entries lacking required identifiers, application names, or versions are excluded from the relevant lookup path.

## Extension and Maintenance Guidance

When changing this module, preserve the distinction between these Fleet sources:

- `HOMEBREW_PACKAGES` means a formula reported by Homebrew.
- `HOMEBREW_CASKS` means a cask reported by Homebrew.
- `APPS` means an application discovered independently and eligible for adoption.

Changes to application matching should be evaluated against false-adoption risks, especially Apple applications, nested applications, alternate distribution editions, cask cleanup metadata, aliases, and cask variants. Changes to catalog lookup should preserve lower-case normalization and the reported Brew package type preference.

The implementation source is versioned with the OpenFrame OSS Library dependency used by this service. The source links above point to the exact library revision represented by the supplied components.
