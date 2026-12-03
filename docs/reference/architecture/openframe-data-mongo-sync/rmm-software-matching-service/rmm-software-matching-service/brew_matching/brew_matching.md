# Brew Matching

The Brew Matching sub-module resolves Homebrew formulae, casks, and macOS applications against package-catalog entries. It is provided by `com.openframe.oss:openframe-data-mongo-sync` version `7.0.11`.

## Architecture Overview

```mermaid
flowchart LR
    Programs["Installed Programs"] --> Formula["BrewPackageMatcher"]
    Programs --> Apps["BrewAppMatcher"]
    Casks["BrewCaskPackageMatcher"] --> Formula
    Formula --> Catalog["Package Catalog Repository"]
    Apps --> Cache["Brew Cask Index Cache"]
    Cache --> Index["Brew Cask Index"]
    Index --> Apps
```

## Package Matchers

`BrewPackageMatcher` handles Homebrew formula reports. It lowercases each program name, removes null tokens, queries the catalog once for distinct tokens, and returns one result per input program. Entries without a package ID or version are excluded. When formula and cask entries share a token, the reported `BrewPackageType` is preferred.

`BrewCaskPackageMatcher` exposes the same lookup for `FleetSource.HOMEBREW_CASKS`. It delegates to `BrewPackageMatcher` with `BrewPackageType.CASK` and is not an adoption matcher because Homebrew explicitly reported the installed cask.

## Cask Application Adoption

`BrewAppMatcher` exposes `FleetSource.APPS` and is an adoption matcher. It requires bundle-identifier evidence because an application name alone cannot safely distinguish related applications. It rejects blank identifiers, Apple-owned identifiers, known nested applications, and App Store, Setapp, or iOS edition suffixes.

Application names are trimmed and lowercased. A trailing `.app` is removed from display names. Strong evidence comes from casks that install an application or whose token matches the normalized name. Weak evidence comes from cleanup metadata or display names. Bundle IDs and names must agree before a candidate is selected.

```mermaid
flowchart TD
    App["Discovered Application"] --> Bundle["Normalize Bundle ID"]
    Bundle --> Safe{{"Safe application?"}}
    Safe -->|"No"| None["No package"]
    Safe -->|"Yes"| Evidence["Combine ID and name evidence"]
    Evidence --> Variants["Collapse base and variant casks"]
    Variants --> Rank["Rank candidates"]
    Rank --> Result["Match or ambiguous result"]
```

## Cask Index And Cache

`BrewCaskIndex` precomputes maps for application names, removed application names, display names, current and old tokens, exact bundle IDs, and bundle-ID prefixes. Entries without both a package ID and application names are excluded because they do not prove that a cask installs an application.

`BrewCaskIndexCache` stores one index per tenant using `TenantIdProvider` as the key. A cache miss loads catalog entries filtered to manager `BREW` and type `CASK`; entries expire five minutes after write. This avoids rebuilding indexes for every report while preserving tenant isolation.

Candidates prefer non-variant IDs, higher popularity, and then lexicographically ordered package IDs. A single candidate is a normal match; multiple candidates remain explicitly ambiguous.

## Source Files

- [BrewAppMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewAppMatcher.java)
- [BrewCaskIndex](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndex.java)
- [BrewCaskIndexCache](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskIndexCache.java)
- [BrewCaskPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewCaskPackageMatcher.java)
- [BrewPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewPackageMatcher.java)
