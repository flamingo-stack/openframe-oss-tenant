# Brew Matching

## Purpose

The Brew Matching sub-module identifies Homebrew formulas, casks, and macOS applications from installed-program observations. It contains the manager-token path for formulas and casks, plus the more conservative bundle-ID and name correlation path used to adopt applications into Homebrew management.

## Components

- `BrewPackageMatcher` looks up lower-case Homebrew tokens and prefers the catalog entry whose formula or cask type matches the reported type.
- `BrewCaskPackageMatcher` selects the cask path and delegates token matching to `BrewPackageMatcher`.
- `BrewAppMatcher` correlates applications using bundle IDs, bundle-ID prefixes, normalized names, and cask variants. It rejects Apple applications, known alternate editions, and unsafe nested-app observations.
- `BrewCaskIndex` builds lookup maps for names, removed names, display names, aliases, bundle IDs, and bundle-ID prefixes.
- `BrewCaskIndexCache` loads cask catalog entries per tenant and caches the index for five minutes.

## Flow

```mermaid
flowchart TD
    Programs["Installed Programs"] --> TypeMatcher["Formula or Cask Token Matcher"]
    Programs --> AppMatcher["Application Adoption Matcher"]
    TypeMatcher --> Catalog["Package Catalog Repository"]
    AppMatcher --> Cache["Tenant Cask Index Cache"]
    Cache --> Index["Brew Cask Index"]
    Index --> AppMatcher
    Catalog --> Matches["Ordered Package Matches"]
    AppMatcher --> Matches
```

Formula and cask observations are manager-owned and are not adoption matches. Application observations are adoption candidates only when bundle and name evidence agrees strongly enough to identify a catalog cask.

## Safety Rules

The application matcher returns no match when the bundle identifier is missing, belongs to Apple, identifies a known nested app, or denotes an App Store, Setapp, or iOS edition. Candidate variants are reduced only when one base cask clearly owns all variants; otherwise the result remains ambiguous. Source implementation: [BrewAppMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/BrewAppMatcher.java).
