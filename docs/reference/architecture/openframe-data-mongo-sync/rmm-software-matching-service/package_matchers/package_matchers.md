# Package Matchers

## Purpose

The Package Matchers sub-module defines the common `PackageMatcher` contract and the concrete manager-specific adapters. Every matcher returns one `PackageMatch` per input row in the original order.

## Implementations

| Matcher | Source | Adoption | Strategy |
|---|---|---:|---|
| `BrewPackageMatcher` | Homebrew packages | No | Lower-case package token lookup |
| `BrewCaskPackageMatcher` | Homebrew casks | No | Homebrew token lookup constrained to casks |
| `BrewAppMatcher` | Apps | Yes | Bundle ID and cask-name correlation |
| `WingetPackageMatcher` | Programs | No | Winget catalog correlation |
| `WingetInstalledPackageMatcher` | Winget packages | No | Direct reported package-ID lookup |
| `ChocoAdoptionMatcher` | Programs | Yes | Chocolatey catalog correlation using Winget-compatible keys |

```mermaid
flowchart LR
    Rows["Installed Program Rows"] --> Strategies["Manager-Specific Matchers"]
    Strategies --> Catalog["Package Catalog"]
    Strategies --> Correlator["Program Package Correlator"]
    Strategies --> Results["Ordered Package Matches"]
    Catalog --> Results
    Correlator --> Results
```

## Match Outcomes

A matcher can return a unique package, an ambiguous candidate, or no package. Ambiguity is intentional: it prevents an update or adoption workflow from claiming a package when identifiers do not uniquely identify it. Source contract: [PackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/PackageMatcher.java).
