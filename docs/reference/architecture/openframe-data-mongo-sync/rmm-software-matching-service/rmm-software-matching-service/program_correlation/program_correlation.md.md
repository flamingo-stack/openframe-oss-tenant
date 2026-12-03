# Rmm Software Matching Service/Program Correlation/Program Correlation.Md

The Rmm Software Matching Service/Program Correlation/Program Correlation.Md module correlates software discovered on a device with package-catalog entries for a selected package manager. It is implemented by `ProgramPackageCorrelator` in the OpenFrame OSS Library and is consumed by the tenant repository through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact.

The correlator follows winget-style matching rules: it excludes system components, searches identifiers and normalized names, prefers identifier-based matches, applies candidate tie-breaking, and refuses to treat a package with a different version as a definitive match.

## Module Location And Ownership

- **Runtime Component:** `ProgramPackageCorrelator`
- **Package:** `com.openframe.data.service.rmm.software.matching`
- **Owning Artifact:** `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned Artifact Version:** `7.0.11`
- **Source Repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Source File:** [ProgramPackageCorrelator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ProgramPackageCorrelator.java)

The source file is authoritative for the implementation details described here. This module documentation does not define a separate public HTTP endpoint or persistence schema.

## Purpose And Responsibilities

The Rmm Software Matching Service/Program Correlation/Program Correlation.Md module has five primary responsibilities:

1. Convert each installed program into normalized lookup keys.
2. Aggregate lookup keys across all programs and perform one catalog query for the selected package manager.
3. Match each program against the returned catalog entries using strong identifiers first and name-plus-publisher matching second.
4. Resolve multiple candidates with the package-candidate tie-break policy and popularity-based ordering.
5. Return one `PackageMatch` per input program, preserving input order and representing no-match or ambiguity explicitly.

It does not install, update, or uninstall software. It only correlates installed-program records with package-catalog records.

## Architecture Overview

The component sits between installed-program data and the package-search catalog repository. The catalog repository supplies candidate entries; normalization and candidate selection remain inside the correlator.

```mermaid
flowchart LR
    ProgramInput["Installed Program List"] --> Correlator["ProgramPackageCorrelator"]
    Manager["Package Manager Type"] --> Correlator
    Correlator --> KeyNormalization["Program Key Normalization"]
    KeyNormalization --> CatalogRepository["PackageCatalogRepository"]
    CatalogRepository --> CatalogEntries["Package Catalog Entries"]
    CatalogEntries --> CandidateSelection["Candidate Selection"]
    CandidateSelection --> Matches["Package Match Results"]
```

The component is part of the broader RMM software-matching area. The sibling [Brew Matching](../brew_matching/brew_matching.md) module covers Homebrew-oriented matching, while [Manager Matchers](../manager_matchers/manager_matchers.md) contains package-manager-specific matcher components. The Program Correlation implementation shown here is distinct: it correlates an installed program with a catalog entry rather than adopting or updating a package.

## Main Component

### ProgramPackageCorrelator

`ProgramPackageCorrelator` is a Spring `Component` with constructor-injected access to `PackageCatalogRepository`.

Its central operation is conceptually:

- Input: a `PackageManagerType` and an ordered list of `InstalledProgram` values.
- Processing: normalize keys, query the catalog, evaluate candidates, and select a result for every program.
- Output: an ordered list of `PackageMatch` values.

The implementation first creates an internal `ProgramKeys` object for every input program. It then creates a single `CatalogLookup` from the combined keys. Finally, it maps each `ProgramKeys` object through that lookup. This design avoids one repository query per installed program while retaining per-program result ordering.

## Data And Key Normalization

`ProgramKeys` is an internal representation of the identifiers winget-style search uses for an installed program.

| Input Field | Normalized Representation | Matching Role |
|---|---|---|
| Product codes | Nonblank values lowercased with `Locale.ROOT` | Strong identifier match |
| Upgrade code | A nonblank singleton value lowercased with `Locale.ROOT` | Strong identifier match |
| Package family names | Nonblank values lowercased with `Locale.ROOT` | Strong identifier match |
| Program name | Search names returned by `WingetNameNormalizer` | Name search, optionally with architecture |
| Publisher | Search publisher returned by `WingetNameNormalizer` | Required with name matching |
| System-component flag | Preserved as a boolean | Excludes the program from catalog matching |

Product codes, upgrade codes, and package family names are filtered for text and lowercased. A null list becomes an empty list. A null upgrade code is represented as an empty value and is therefore not searched.

Name matching is deliberately publisher-dependent. If the publisher is absent or normalizes to an empty value, the program contributes no name keys to the catalog query. The original name is retained as the display name used by tie-breaking and version checks.

When the normalized name list contains more than one value, the first value is treated as the architecture-qualified name and the last value as the plain name. The correlator tries the architecture-qualified name first and falls back to the plain name only when the first search produces no candidates.

## Catalog Lookup Strategy

The lookup phase combines keys from all non-system-component programs:

- Product codes
- Upgrade codes
- Package family names
- Search names

If all four combined sets are empty, the correlator returns an empty `CatalogLookup` without calling the repository. Otherwise, it calls `PackageCatalogRepository.findByManagerAndAnyMatchingKey` once with the selected `PackageManagerType` and the aggregated key sets.

```mermaid
flowchart TD
    Programs["Installed Programs"] --> Filter["Remove System Components"]
    Filter --> ProductCodes["Collect Product Codes"]
    Filter --> UpgradeCodes["Collect Upgrade Codes"]
    Filter --> FamilyNames["Collect Package Family Names"]
    Filter --> SearchNames["Collect Name Keys"]
    ProductCodes --> AnyKeys{{"Any Lookup Keys?"}}
    UpgradeCodes --> AnyKeys
    FamilyNames --> AnyKeys
    SearchNames --> AnyKeys
    AnyKeys -->|"No"| EmptyLookup["Use Empty Catalog Lookup"]
    AnyKeys -->|"Yes"| RepositoryQuery["Query Catalog Once"]
    RepositoryQuery --> CatalogLookup["Build Catalog Lookup"]
```

The repository result is retained as a list in `CatalogLookup`. Matching is then performed in memory for each program.

## Candidate Evaluation

For each non-system program, the lookup evaluates candidates in this order:

1. If the program has an architecture-qualified name, search using that name.
2. If that search returns no candidates, search using the plain name.
3. Within a search, identify entries matching any product code, upgrade code, or package family name.
4. Also identify entries whose normalized name and normalized publisher both match.
5. If any strong candidates exist, discard candidates found only through name and publisher.
6. Apply `PackageCandidateTieBreak.narrow` using the installed program display name.
7. Resolve any remaining candidates with the popularity and package-ID ordering policy.
8. Reject a sole candidate when the tie-break policy identifies it as another version.

A candidate is **strong** when it matched by product code, upgrade code, or package family name. A name-plus-publisher candidate is weaker because names can be shared or vary between package versions and variants.

```mermaid
flowchart TD
    Program["Program Keys"] --> Architecture{{"Has Architecture Name?"}}
    Architecture -->|"Yes"| QualifiedSearch["Search Qualified Name"]
    Architecture -->|"No"| PlainSearch["Search Plain Name"]
    QualifiedSearch --> HasQualified{{"Candidates Found?"}}
    HasQualified -->|"Yes"| Strength["Prefer Strong Candidates"]
    HasQualified -->|"No"| PlainSearch
    PlainSearch --> Strength
    Strength --> TieBreak["Apply Candidate Tie-Break"]
    TieBreak --> VersionCheck["Check Candidate Version"]
    VersionCheck --> Result["Package Match, No Package, Or Ambiguous Match"]
```

### Strong Identifier Matching

An entry is considered a strong match if any of its product codes, upgrade codes, or package family names intersects with the corresponding program keys. The implementation checks each catalog list defensively, so a null catalog list cannot produce a match by itself.

Strong candidates take precedence over name-plus-publisher candidates. If at least one strong candidate exists, weaker candidates are not used for final selection.

### Name And Publisher Matching

Name matching requires both of the following:

- The catalog entry contains the requested normalized name.
- The catalog entry contains the requested normalized publisher.

A name match without a publisher match is not sufficient. This mirrors the source comment that winget searches a name together with a publisher.

### Tie-Breaking And Popularity

`PackageCandidateTieBreak.narrow` first reduces the candidate set using the installed program's display name. If multiple entries remain, the correlator orders them with `BEST_FIRST`:

1. Highest popularity first, with null popularity values last.
2. Shortest package ID first.
3. Lexicographically smallest package ID as the final deterministic order.

The shortest package ID preference favors the package itself over a longer package variant when popularity is equal.

## Match Outcomes

The correlator can produce the following semantic outcomes through `PackageMatch`:

| Situation | Outcome |
|---|---|
| Program is a system component | No package |
| No candidate matches | No package |
| One candidate remains and its version is compatible | Match to that package |
| Several candidates remain after tie-breaking | Ambiguous result, with the best candidate retained when applicable |
| One candidate is identified as another version and it was the only candidate | No package |
| A different-version candidate remains among multiple candidates | Ambiguous result |

The implementation always returns one result for each input program and preserves the input order. Empty input therefore produces an empty output list.

## End-To-End Processing Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Correlator as ProgramPackageCorrelator
    participant Repository as PackageCatalogRepository
    participant Policy as CandidateTieBreak

    Caller->>Correlator: correlate(manager, programs)
    Correlator->>Correlator: Build normalized ProgramKeys
    Correlator->>Repository: Query all aggregated keys for manager
    Repository-->>Correlator: Return catalog entries
    loop For each program in input order
        Correlator->>Correlator: Exclude system component or build candidates
        Correlator->>Policy: Narrow candidates using display name
        Policy-->>Correlator: Return narrowed candidates
        Correlator->>Correlator: Apply popularity and version rules
    end
    Correlator-->>Caller: Return ordered PackageMatch list
```

## Edge Cases And Invariants

- **System components are never queried as program keys.** They immediately produce `PackageMatch.noPackage()`.
- **Null identifiers are safe.** Null lists become empty lists, and a null upgrade code is ignored.
- **Blank identifiers are ignored.** Only values with text contribute to folded identifier lists.
- **Publisher is required for name search.** A program with no usable publisher cannot match by name alone.
- **Architecture search is preferred.** Plain-name search occurs only if the architecture-qualified search finds nothing.
- **Strong matches dominate weak matches.** Identifier or package-family matches suppress name-plus-publisher alternatives.
- **The catalog is queried in batch.** All keys for the selected manager are sent through one repository lookup when there is anything to search.
- **Results are deterministic.** The final fallback ordering uses package ID after popularity and ID length.
- **Version mismatch is not silently accepted.** A candidate known to represent another version becomes either no match or ambiguity, depending on whether alternatives exist.

## Dependencies And Adjacent Modules

The implementation directly depends on these domain contracts:

- `PackageCatalogEntry`, which supplies package identifiers, normalized names and publishers, popularity, and matching keys.
- `PackageManagerType`, which scopes the catalog query to a package manager.
- `PackageCatalogRepository`, which retrieves catalog entries for the combined search keys.
- `InstalledProgram`, which supplies the discovered program's identifiers, name, publisher, architecture-derived names, and system-component state.
- `PackageMatch`, which represents the correlation result.
- `WingetNameNormalizer`, which supplies winget-style search names and publisher normalization.
- `PackageCandidateTieBreak`, which narrows candidates and evaluates version compatibility.

The module tree places this component beside the Brew Matching and Manager Matchers modules under the RMM software-matching service. Those modules should be consulted for manager-specific matching behavior; this document intentionally limits its claims to the `ProgramPackageCorrelator` implementation provided by the source component.

## Operational Considerations

The correlator's cost is dominated by the repository query and the size of the returned catalog-entry list. Aggregating keys before querying reduces repeated repository access for a batch of programs. Candidate evaluation then scans the returned entries for each program, so unusually large catalog responses may increase in-memory processing time.

Because the component depends on normalized catalog fields, catalog ingestion must produce compatible folded identifiers, names, and publisher values. A missing publisher or stale package version can turn an otherwise plausible name match into no match or ambiguity by design.

## Maintenance Guidance

When changing this component, preserve the following behavioral contracts unless the surrounding package-search policy changes deliberately:

- Keep system-component exclusion before key aggregation.
- Keep one result per input program and preserve ordering.
- Keep strong identifier matches ahead of name-plus-publisher matches.
- Keep architecture-qualified name search ahead of plain-name search.
- Keep deterministic final ordering for multiple candidates.
- Treat version mismatch as a safety condition rather than accepting a different package version automatically.

For source-level details and the exact implementation, consult [ProgramPackageCorrelator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ProgramPackageCorrelator.java).
