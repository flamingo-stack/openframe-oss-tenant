# Rmm Software Service

## Overview

The Rmm Software Service module provides the software-inventory and vulnerability projection layer for OpenFrame’s remote monitoring and management (RMM) capabilities. It is implemented in the OpenFrame OSS Library and consumed at runtime by this repository through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact, version `7.0.11`.

The module has two complementary responsibilities:

- Translate package-management actions into platform-specific script instructions for Homebrew and WinGet.
- Project device-level software and CVE rollups into tenant-scoped MongoDB read models used by RMM features.

The source code documented here comes from the OpenFrame OSS Library rather than this repository:

- [BrewPackageManagerHandler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/BrewPackageManagerHandler.java)
- [SoftwareProjector](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/SoftwareProjector.java)
- [VulnerabilityProjector](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/VulnerabilityProjector.java)
- [WingetPackageManagerHandler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/WingetPackageManagerHandler.java)

## Architecture Overview

The module sits between incoming device/software aggregation data, package-matching services, and tenant-scoped persistence. Package-manager handlers operate on commands, while projectors operate on already aggregated state.

```mermaid
flowchart LR
    Events["Device Software and CVE Events"] --> Aggregation["Device Software Aggregation Repository"]
    Aggregation --> SoftwareProjector["Software Projector"]
    Aggregation --> VulnerabilityProjector["Vulnerability Projector"]
    SoftwareProjector --> Matcher["Software Package Matcher"]
    SoftwareProjector --> SoftwareRepo["Software Repository"]
    VulnerabilityProjector --> VulnerabilityRepo["Vulnerability Repository"]
    SoftwareRepo --> SoftwareReadModel["Tenant Software Read Model"]
    VulnerabilityRepo --> VulnerabilityReadModel["Tenant Vulnerability Read Model"]
    PackageAction["Package Action Request"] --> BrewHandler["Brew Package Manager Handler"]
    PackageAction --> WingetHandler["WinGet Package Manager Handler"]
    BrewHandler --> ScriptOrder["Software Script Order"]
    WingetHandler --> ScriptOrder
```

## Runtime Boundaries

The module is conditionally enabled for package-manager handlers when `openframe.rmm.software.enabled` is `true`. The projectors are Spring services and use constructor injection through Lombok’s `@RequiredArgsConstructor`.

Persistence is tenant-aware. Both projectors reject incomplete identity input before accessing repositories, and both remove stale read-model records when an aggregation no longer exists.

## Component Responsibilities

### Brew Package Manager Handler

`BrewPackageManagerHandler` implements the package-manager abstraction for Homebrew. Its manager type is `BREW`.

Supported actions are translated as follows:

| Action | Script code | Behavior |
|---|---|---|
| Install | `BREW_INSTALL` | Generates an installation instruction |
| Update | `BREW_UPDATE` | Generates an update instruction |
| Adopt | Not supported | Throws a bad-request error because adoption is an order, not a script |

Argument construction validates both the package name and the Homebrew package type. Formula packages produce a single package-name argument. Cask packages produce `--cask` followed by the package name.

```mermaid
flowchart TD
    Request["Homebrew Package Action"] --> Validate["Validate Package Name and Type"]
    Validate --> Decision{{"Cask Package?"}}
    Decision -->|"Yes"| Cask["Build --cask and Package Name"]
    Decision -->|"No"| Formula["Build Package Name"]
    Cask --> Script["Return Homebrew Script Code and Arguments"]
    Formula --> Script
```

### WinGet Package Manager Handler

`WingetPackageManagerHandler` implements the package-manager abstraction for Windows WinGet. Its manager type is `WINGET`.

Supported actions are translated as follows:

| Action | Script code | Behavior |
|---|---|---|
| Install | `WINGET_INSTALL` | Generates an installation instruction |
| Update | `WINGET_UPDATE` | Generates an update instruction |
| Adopt | Not supported | Throws a bad-request error because adoption is an order, not a script |

Argument construction requires a non-blank package identifier and returns `--id`, the identifier, and `-e` for exact matching. The handler receives the shared package-type parameter but does not use it because WinGet identifies packages by ID rather than Homebrew formula or cask type.

### Software Projector

`SoftwareProjector` materializes a tenant-scoped software read model from a software-title rollup.

Its `project` operation follows this sequence:

1. Return `0` when the tenant ID or software-title ID is missing.
2. Ask `DeviceSoftwareAggregationRepository` to roll up the title for the tenant.
3. Delete the existing software projection when no rollup exists.
4. Load or create the `Software` document.
5. Convert the rollup into an `InstalledProgram` representation.
6. Update display name, vendor, installer identifiers, package-family identifiers, WinGet IDs, bundle identifiers, application file names, and system-component state.
7. Re-run package and adoption matching when identifying keys changed or both stored matches are older than one day.
8. Calculate latest version, current version, older-version count, device count, and CVE count.
9. Save the projection and return the number of affected devices.

The one-day `MATCH_TTL` prevents matching on every host-software event while ensuring catalog changes eventually reach existing records. Matching is refreshed when either the identifying keys change or both package and adoption matches are stale.

```mermaid
sequenceDiagram
    participant Aggregation as "Aggregation Repository"
    participant Projector as "Software Projector"
    participant Matcher as "Package Matcher"
    participant Repository as "Software Repository"

    Aggregation->>Projector: Roll up tenant and software title
    alt Rollup is absent
        Projector->>Repository: Delete tenant software projection
        Projector-->>Aggregation: Return zero affected devices
    else Rollup is present
        Projector->>Projector: Build installed program
        Projector->>Matcher: Match package and adoption candidates when stale
        Matcher-->>Projector: Return package matches
        Projector->>Repository: Save tenant software projection
        Projector-->>Aggregation: Return device count
    end
```

#### Software Identity and Naming

The projector normalizes the rollup name with `SoftwareNames.displayable`. If the primary name is absent, it selects the first non-blank value from WinGet IDs, application file names, or package-family names. The normalized name is stored in both original and lower-case forms.

The identifying key set includes source, name, vendor, upgrade code, ARP keys, package-family names, WinGet IDs, bundle identifier, application file names, top-level-application state, and system-component state. This protects matching results from unnecessary recomputation while still responding to meaningful inventory changes.

#### Version Selection

`latestVersion` uses `SoftwareVersions.compare`, which compares numeric version segments rather than lexical text. `currentVersion` selects the version installed on the most devices and uses the same version comparator to break ties in favor of the newer version.

### Vulnerability Projector

`VulnerabilityProjector` materializes a tenant-scoped vulnerability document from a CVE rollup.

Its `project` operation:

1. Returns `0` when the tenant ID is missing or the CVE ID is blank.
2. Requests a CVE rollup from `DeviceSoftwareAggregationRepository`.
3. Deletes the existing vulnerability projection when no rollup exists.
4. Converts each affected software title into a vulnerability affected-software entry.
5. Preserves the original discovery timestamp for existing records.
6. Updates the affected software list, device count, and update timestamp.
7. Saves the document and returns the affected device count.

```mermaid
flowchart TD
    CveEvent["CVE Inventory Change"] --> Rollup["Roll Up CVE by Tenant"]
    Rollup --> Exists{{"Rollup Exists?"}}
    Exists -->|"No"| Delete["Delete Vulnerability Projection"]
    Exists -->|"Yes"| Convert["Convert Affected Software Titles"]
    Convert --> Preserve["Preserve Discovery Timestamp"]
    Preserve --> Save["Save Device Count and Updated Timestamp"]
```

## Data and Consistency Model

The module uses aggregation repositories as the source of truth for current device-level state and projection repositories as query-oriented tenant read models. Projection is idempotent for the same rollup: the existing document is loaded, fields are recalculated, and the document is saved.

Deletion is explicit. A missing rollup means that the corresponding software title or CVE no longer has represented device data, so the projector removes its tenant projection rather than retaining stale information.

The projectors return device counts for successful saves and `0` for invalid input or deletion. This return value can be used by callers for operational accounting without exposing persistence details.

## Error Handling and Validation

The package-manager handlers use `BadRequestException` for invalid command inputs:

- Homebrew requires a non-blank package name and a non-null `BrewPackageType`.
- WinGet requires a non-blank package name.
- Neither handler accepts `ADOPT` as a script action.

The projectors do not throw for missing tenant or entity identifiers. They treat those inputs as non-projectable and return `0`. Repository and matcher failures are not swallowed by the shown implementation and therefore remain visible to the surrounding Spring service and operational error handling.

## Dependencies

The module depends on the following OpenFrame OSS Library capabilities:

- RMM software and vulnerability document models.
- Software and vulnerability repositories.
- Device software aggregation and rollup queries.
- Package and adoption matching services.
- Shared software-name and software-version utilities.
- Package-manager and software-script enums.

In this repository, these capabilities arrive through `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. The repository also consumes the broader OpenFrame OSS Library release `7.0.11`, including the related RMM, API, security, configuration, and data modules.

## Operational Considerations

- Enable `openframe.rmm.software.enabled` before expecting Homebrew and WinGet handlers to be registered.
- Ensure tenant-aware aggregation and projection repositories use the same tenant identifier supplied to `project`.
- Treat the one-day match TTL as a consistency bound for catalog-driven rematching, not as a real-time guarantee.
- Monitor projection failures separately from package command validation failures because they occur at different processing boundaries.
- Keep version values parseable by the shared `SoftwareVersions` comparator so latest and current-version calculations remain deterministic.

## Source and Ownership

The documented implementation is maintained in the OpenFrame OSS Library. This repository runs that library code as part of its service distribution and publishes the tenant service artifacts separately. No downstream consumers are recorded in the available repository graph, and the graph coverage is partial, so that absence should not be interpreted as proof that no external consumer exists.
