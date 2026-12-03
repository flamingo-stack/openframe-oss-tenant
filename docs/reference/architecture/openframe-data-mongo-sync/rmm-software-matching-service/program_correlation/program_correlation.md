# Program Correlation

## Purpose

The Program Correlation sub-module applies Winget-style catalog search to installed programs. It is shared by the Winget and Chocolatey adoption paths through `ProgramPackageCorrelator`.

## Correlation Order

For each non-system component, the correlator normalizes product codes, upgrade codes, package-family names, display names, and publisher values. Catalog candidates are searched by strong identifiers first, then by normalized name plus publisher. Architecture-qualified names are tried before the plain name.

```mermaid
flowchart TD
    Program["Installed Program"] --> Normalize["Normalize Program Keys"]
    Normalize --> Lookup["Query Manager Catalog"]
    Lookup --> Strong["Product Code, Upgrade Code, or PFN"]
    Lookup --> Name["Normalized Name and Publisher"]
    Strong --> Choose["Choose Candidate"]
    Name --> Choose
    Choose --> Version["Reject Different Version"]
    Version --> Result["Unique, Ambiguous, or No Match"]
```

System components are excluded. Strong identifier matches outrank name matches. Remaining candidates are narrowed by package tie-break rules and popularity, while a different-version candidate is rejected rather than accepted as definitive.

## Consumers

- `WingetPackageMatcher` correlates against the Winget manager and reports non-adoption program results.
- `ChocoAdoptionMatcher` correlates against the Chocolatey manager and reports adoption candidates.

Source implementation: [ProgramPackageCorrelator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/matching/ProgramPackageCorrelator.java).
