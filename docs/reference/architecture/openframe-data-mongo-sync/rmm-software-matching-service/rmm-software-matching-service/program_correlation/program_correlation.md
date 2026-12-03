# Program Correlation

The Program Correlation sub-module implements Winget-style correlation between installed-program records and package-catalog entries. `ProgramPackageCorrelator` is supplied by `com.openframe.oss:openframe-data-mongo-sync` version `7.0.11` and is reused by manager-specific matchers.

## Responsibilities

The correlator normalizes program keys, performs one aggregated catalog query for a selected `PackageManagerType`, evaluates candidates in memory, and returns one `PackageMatch` per input program in input order. It does not install, update, or persist software.

```mermaid
flowchart LR
    Programs["Installed Programs"] --> Keys["Normalized Program Keys"]
    Manager["Package Manager Type"] --> Query["Catalog Query"]
    Keys --> Query
    Query --> Candidates["Candidate Evaluation"]
    Candidates --> Results["Ordered Package Matches"]
```

## Key Normalization

Product codes, upgrade codes, and package family names are filtered for text and lowercased with `Locale.ROOT`. Program names and publishers are normalized through `WingetNameNormalizer`. A program contributes name keys only when it has a usable publisher. System components are excluded from aggregation and immediately produce `PackageMatch.noPackage()`.

When a normalized name contains an architecture-qualified form, that form is searched first. The plain name is searched only when the qualified search finds no candidates.

## Catalog Lookup

Keys from all non-system programs are combined into sets. If no product code, upgrade code, package family name, or name key exists, the repository is not called. Otherwise, `PackageCatalogRepository.findByManagerAndAnyMatchingKey` is called once for the selected manager. The returned entries are retained for per-program in-memory evaluation.

```mermaid
flowchart TD
    Input["Program List"] --> Filter["Exclude System Components"]
    Filter --> Product["Product Codes"]
    Filter --> Upgrade["Upgrade Codes"]
    Filter --> Family["Package Family Names"]
    Filter --> Names["Name Keys"]
    Product --> Any{{"Any keys?"}}
    Upgrade --> Any
    Family --> Any
    Names --> Any
    Any -->|"No"| Empty["Empty lookup"]
    Any -->|"Yes"| Repository["Query catalog once"]
```

## Candidate Selection

For each program, candidates are found by strong identifiers first: product code, upgrade code, or package family name. Name-plus-publisher matches are weaker and are used only when no strong candidate exists. `PackageCandidateTieBreak` narrows candidates using the installed display name and identifies incompatible versions.

Remaining candidates are ordered by highest popularity, shortest package ID, and then package ID. A different-version sole candidate becomes no match; a different-version candidate among alternatives remains ambiguous. This prevents a plausible but incorrect package version from being accepted silently.

## Result Invariants

- One result is returned for every input program.
- Results preserve input order.
- Empty or null identifier lists are safe.
- Name matching never operates without a publisher.
- System components never become package matches.
- Strong identifier evidence dominates name evidence.
- Ambiguous candidates are represented explicitly.

## Source

[ProgramPackageCorrelator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ProgramPackageCorrelator.java)
