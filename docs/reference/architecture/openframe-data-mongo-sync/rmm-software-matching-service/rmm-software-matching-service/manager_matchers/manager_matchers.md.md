# Rmm Software Matching Service/Manager Matchers/Manager Matchers.Md

The Rmm Software Matching Service/Manager Matchers/Manager Matchers.Md module provides the package-matching strategies used to associate reported software with catalog packages. It is implemented in the `openframe-data-mongo-sync` library and is consumed by the RMM software-management flow in the OpenFrame OSS Tenant runtime.

The module handles two distinct matching cases:

- **Direct Winget matching:** resolves a reported Winget identifier against the package catalog.
- **Program correlation:** delegates matching to `ProgramPackageCorrelator` when the reported program must be correlated with a package-manager record.

The module also marks whether a matcher is used for adoption. Adoption is relevant when a package manager updates only software that it installed itself.

## Module Context

Rmm Software Matching Service/Manager Matchers/Manager Matchers.Md belongs to the RMM software matching area of `openframe-data-mongo-sync`. Its matchers implement the `PackageMatcher` contract and return one `PackageMatch` result for each input `InstalledProgram`, preserving input order.

The source implementation is supplied by the OpenFrame OSS Library version `7.0.11`, consumed by this repository through the `com.openframe.oss:openframe-data-mongo-sync` artifact.

### Architecture Overview

```mermaid
flowchart LR
    ReportedPrograms["Reported Installed Programs"] --> MatcherContract["PackageMatcher Contract"]
    MatcherContract --> WingetInstalled["Winget Installed Package Matcher"]
    MatcherContract --> Winget["Winget Package Matcher"]
    MatcherContract --> Choco["Choco Adoption Matcher"]
    WingetInstalled --> CatalogRepository["Package Catalog Repository"]
    Winget --> Correlator["Program Package Correlator"]
    Choco --> Correlator
    CatalogRepository --> Catalog["Package Catalog Entries"]
    Correlator --> Matches["Package Match Results"]
    Catalog --> Matches
```

## Package Matcher Contract

`PackageMatcher` is the extension point for package-manager-specific matching behavior.

Source: [PackageMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/PackageMatcher.java)

The contract exposes three operations:

| Operation | Purpose |
| --- | --- |
| `getFleetSource()` | Identifies the Fleet software source represented by the matcher. |
| `isForAdoption()` | Indicates whether the matcher supports adoption of software into a package-manager representation. |
| `match(List<InstalledProgram>)` | Produces one `PackageMatch` per reported program, in input order. |

The contract deliberately separates source classification from matching mechanics. Consumers can select or group matchers by Fleet source and adoption behavior without depending on the implementation class.

## Matcher Components

### Winget Installed Package Matcher

`WingetInstalledPackageMatcher` resolves packages from identifiers reported by Winget for installed software.

Source: [WingetInstalledPackageMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetInstalledPackageMatcher.java)

#### Classification

- Fleet source: `FleetSource.WINGET_PACKAGES`
- Adoption matcher: `false`
- Spring component: yes
- Required dependency: `PackageCatalogRepository`

#### Matching Algorithm

1. Read all Winget identifiers from every `InstalledProgram`.
2. Flatten the identifiers into a set, removing duplicate lookup values.
3. Return `PackageMatch.noPackage()` for every program when no identifiers are present.
4. Query the catalog repository for entries whose manager is `PackageManagerType.WINGET` and whose package ID is in the collected identifier set.
5. Index returned catalog entries by package ID.
6. Match each program against its own identifier list.
7. Return an ambiguous result when a program has more than one Winget identifier.
8. Return a package match when exactly one identifier resolves to a catalog entry; otherwise return `PackageMatch.noPackage()`.

The ambiguity rule prevents a Fleet software group with multiple identifiers from producing an update order that contains the wrong identifier for some devices. This is especially important when devices are grouped under a shared software title while reporting different package IDs.

```mermaid
flowchart TD
    Start["Start with installed programs"] --> Collect["Collect Winget identifiers"]
    Collect --> HasIds{{"Any identifiers?"}}
    HasIds -->|"No"| NoIds["Return no-package result for each program"]
    HasIds -->|"Yes"| Query["Query Winget catalog entries"]
    Query --> PerProgram["Evaluate each program"]
    PerProgram --> Count{{"More than one identifier?"}}
    Count -->|"Yes"| Ambiguous["Return ambiguous match"]
    Count -->|"No"| Resolve["Resolve the single identifier"]
    Resolve --> Found{{"Catalog entry found?"}}
    Found -->|"Yes"| Matched["Return package match"]
    Found -->|"No"| Missing["Return no-package match"]
```

#### Result Semantics

| Input condition | Result |
| --- | --- |
| No programs have Winget IDs | One `noPackage` result per program. |
| A program has multiple Winget IDs | `ambiguous`. |
| A program has one ID found in the catalog | A `PackageMatch` containing the catalog entry. |
| A program has no ID or its ID is absent from the catalog | `noPackage`. |

The implementation preserves the original program order by mapping results over the original list after the catalog query completes.

### Winget Package Matcher

`WingetPackageMatcher` handles program-to-package correlation for Winget.

Source: [WingetPackageMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetPackageMatcher.java)

#### Classification

- Fleet source: `FleetSource.PROGRAMS`
- Adoption matcher: `false`
- Spring component: yes
- Required dependency: `ProgramPackageCorrelator`

#### Behavior

The matcher delegates the complete operation to:

```java
programPackageCorrelator.correlate(PackageManagerType.WINGET, programs)
```

This keeps manager-specific selection in the matcher while centralizing program-to-package correlation in `ProgramPackageCorrelator`. The matcher does not query the catalog directly and does not apply the identifier ambiguity rule used by `WingetInstalledPackageMatcher`.

### Choco Adoption Matcher

`ChocoAdoptionMatcher` handles Chocolatey adoption by correlating reported programs with Chocolatey package records.

Source: [ChocoAdoptionMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ChocoAdoptionMatcher.java)

#### Classification

- Fleet source: `FleetSource.PROGRAMS`
- Adoption matcher: `true`
- Spring component: yes
- Required dependency: `ProgramPackageCorrelator`

#### Behavior

The matcher delegates to:

```java
programPackageCorrelator.correlate(PackageManagerType.CHOCO, programs)
```

Chocolatey does not provide its own correlation in this design. Its catalog entries carry Winget keys written by the platform for each package, so the shared correlator can identify the appropriate package representation. The `isForAdoption()` value distinguishes this matcher from normal package-management matching.

## Shared Correlation Flow

The two manager matchers that use correlation differ only in their manager type and adoption classification. Their common flow is shown below.

```mermaid
sequenceDiagram
    participant Consumer as "RMM Software Consumer"
    participant Matcher as "Manager Matcher"
    participant Correlator as "Program Package Correlator"
    participant Catalog as "Package Catalog"
    Consumer->>Matcher: "match(installed programs)"
    Matcher->>Correlator: "correlate(manager type, programs)"
    Correlator->>Catalog: "Resolve manager-specific package data"
    Catalog-->>Correlator: "Catalog candidates"
    Correlator-->>Matcher: "Ordered package matches"
    Matcher-->>Consumer: "One result per program"
```

## Direct Lookup Flow

`WingetInstalledPackageMatcher` uses a bulk lookup followed by in-memory association. The bulk query avoids one catalog request per program and the map enables constant-time lookup for each reported identifier after the repository response is received.

```mermaid
sequenceDiagram
    participant Consumer as "RMM Software Consumer"
    participant Matcher as "Winget Installed Package Matcher"
    participant Repository as "Package Catalog Repository"
    participant Mongo as "Package Catalog Store"
    Consumer->>Matcher: "match(installed programs)"
    Matcher->>Matcher: "Flatten and deduplicate Winget IDs"
    Matcher->>Repository: "find by Winget manager and package IDs"
    Repository->>Mongo: "Bulk catalog query"
    Mongo-->>Repository: "Catalog entries"
    Repository-->>Matcher: "Entries indexed by package ID"
    Matcher->>Matcher: "Resolve each program in input order"
    Matcher-->>Consumer: "Matched, ambiguous, or no-package results"
```

## Comparison of Matching Strategies

| Matcher | Fleet source | Manager type | Adoption | Resolution strategy | Catalog repository used directly |
| --- | --- | --- | --- | --- | --- |
| `WingetInstalledPackageMatcher` | `WINGET_PACKAGES` | `WINGET` | No | Direct ID lookup | Yes |
| `WingetPackageMatcher` | `PROGRAMS` | `WINGET` | No | Program correlation | No |
| `ChocoAdoptionMatcher` | `PROGRAMS` | `CHOCO` | Yes | Program correlation | No |

The two `PROGRAMS` matchers are not interchangeable with the `WINGET_PACKAGES` matcher. They represent different software-reporting paths: direct Winget package reports versus generic program reports requiring correlation.

## Dependency Relationships

```mermaid
flowchart TD
    PackageMatcher["Package Matcher Interface"] --> ChocoMatcher["Choco Adoption Matcher"]
    PackageMatcher --> WingetMatcher["Winget Package Matcher"]
    PackageMatcher --> InstalledMatcher["Winget Installed Package Matcher"]
    ChocoMatcher --> Correlator["Program Package Correlator"]
    WingetMatcher --> Correlator
    InstalledMatcher --> Repository["Package Catalog Repository"]
    Repository --> Entry["Package Catalog Entry"]
    Correlator --> PackageType["Package Manager Type"]
    ChocoMatcher --> ChocoType["CHOCO"]
    WingetMatcher --> WingetType["WINGET"]
    InstalledMatcher --> WingetType
```

## Runtime Integration

The matchers are Spring-managed components. Constructor injection is generated through Lombok's `@RequiredArgsConstructor`, making each dependency explicit and allowing the application context to select the implementations alongside other RMM software services.

At runtime, the surrounding RMM software-management flow supplies `InstalledProgram` values and consumes the resulting `PackageMatch` values. The matchers themselves do not persist matches, publish events, or perform package updates. Those responsibilities remain outside this module, allowing matching to remain a deterministic translation step.

## Invariants and Edge Cases

- Every matcher returns results in the same order as the input programs.
- The result list represents the input cardinality: one result is expected for each program.
- Empty Winget identifier input is handled without a catalog query.
- Duplicate identifiers across programs are deduplicated before the direct catalog query.
- Duplicate catalog rows for one package ID are reduced to the first indexed entry by the direct matcher.
- Multiple IDs on one program are treated as ambiguous by `WingetInstalledPackageMatcher`, even if one of those IDs could be resolved.
- A missing catalog entry is represented as `noPackage`, not as an exception.
- Adoption is expressed as matcher metadata rather than as a separate matching API.

## Maintenance Guidance

When adding a package-manager matcher:

1. Implement `PackageMatcher`.
2. Return the correct `FleetSource` for the reporting path.
3. Return `true` from `isForAdoption()` only when the manager should adopt software into its managed package representation.
4. Preserve one-result-per-program and input-order guarantees.
5. Prefer the shared `ProgramPackageCorrelator` when the manager requires program-level correlation.
6. Use direct catalog lookup only when the reported package identifier is authoritative for that manager.
7. Add explicit handling for ambiguous identifiers when one software title may represent multiple package IDs.

## Source Files

All implementation details documented here come from the OpenFrame OSS Library source at the pinned revision used by the module:

- [PackageMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/PackageMatcher.java)
- [ChocoAdoptionMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ChocoAdoptionMatcher.java)
- [WingetInstalledPackageMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetInstalledPackageMatcher.java)
- [WingetPackageMatcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/WingetPackageMatcher.java)
