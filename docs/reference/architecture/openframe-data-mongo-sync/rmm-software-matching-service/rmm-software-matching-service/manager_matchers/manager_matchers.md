# Manager Matchers

The Manager Matchers sub-module adapts package-manager reporting paths to the common `PackageMatcher` contract. It is supplied by `com.openframe.oss:openframe-data-mongo-sync` version `7.0.11`.

## Contract

`PackageMatcher` exposes `getFleetSource()`, `isForAdoption()`, and `match(List<InstalledProgram>)`. Every implementation returns one result per input program in input order. The contract separates source classification and adoption semantics from matching mechanics.

```mermaid
flowchart LR
    Programs["Installed Programs"] --> Contract["PackageMatcher"]
    Contract --> Direct["Winget Installed Matcher"]
    Contract --> Winget["Winget Program Matcher"]
    Contract --> Choco["Chocolatey Adoption Matcher"]
    Direct --> Catalog["Package Catalog"]
    Winget --> Correlator["Program Package Correlator"]
    Choco --> Correlator
```

## Implementations

### Winget Installed Package Matcher

`WingetInstalledPackageMatcher` represents `FleetSource.WINGET_PACKAGES` and is not an adoption matcher. It collects and deduplicates reported Winget IDs, performs one `WINGET` catalog lookup, and maps entries back to the original programs. A program with multiple IDs is explicitly ambiguous because a shared software title could otherwise receive the wrong update identifier. Missing IDs or catalog entries produce no-package results.

### Winget Package Matcher

`WingetPackageMatcher` represents `FleetSource.PROGRAMS` and delegates to `ProgramPackageCorrelator` with `PackageManagerType.WINGET`. It is not an adoption matcher. Unlike the direct matcher, it is intended for generic program inventory where correlation requires identifiers, normalized names, and publisher data.

### Chocolatey Adoption Matcher

`ChocoAdoptionMatcher` represents `FleetSource.PROGRAMS` and delegates to `ProgramPackageCorrelator` with `PackageManagerType.CHOCO`. It is an adoption matcher. Chocolatey catalog entries carry Winget-style keys written by the platform, allowing the shared correlator to resolve them without a separate Chocolatey correlation algorithm.

## Strategy Comparison

| Matcher | Fleet source | Manager | Adoption | Strategy |
|---|---|---|---|---|
| `WingetInstalledPackageMatcher` | `WINGET_PACKAGES` | `WINGET` | No | Direct package-ID lookup |
| `WingetPackageMatcher` | `PROGRAMS` | `WINGET` | No | Program correlation |
| `ChocoAdoptionMatcher` | `PROGRAMS` | `CHOCO` | Yes | Program correlation |

## Runtime Flow

```mermaid
sequenceDiagram
    participant Consumer as "RMM Software Consumer"
    participant Matcher as "Manager Matcher"
    participant Resolver as "Catalog Resolver"
    participant Catalog as "Package Catalog"
    Consumer->>Matcher: Match installed programs
    Matcher->>Resolver: Direct lookup or correlate
    Resolver->>Catalog: Read manager-specific entries
    Catalog-->>Resolver: Candidate entries
    Resolver-->>Matcher: Ordered results
    Matcher-->>Consumer: Match, no package, or ambiguity
```

The matchers do not persist results, publish events, or perform package operations. They are deterministic translation components used by the surrounding RMM software workflow.

## Extension Guidance

A new matcher should implement `PackageMatcher`, return the correct `FleetSource`, declare adoption only when appropriate, preserve one-result-per-program ordering, and use `ProgramPackageCorrelator` unless the manager's reported identifier is authoritative. Ambiguous identifiers should remain explicit rather than being silently reduced to one package.

## Source Files

- [PackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/PackageMatcher.java)
- [ChocoAdoptionMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ChocoAdoptionMatcher.java)
- [WingetInstalledPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetInstalledPackageMatcher.java)
- [WingetPackageMatcher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetPackageMatcher.java)
