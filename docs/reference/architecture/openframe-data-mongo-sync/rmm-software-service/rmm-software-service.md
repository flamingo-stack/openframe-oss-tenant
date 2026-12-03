# Rmm Software Service

## Overview

The Rmm Software Service is the software-management and vulnerability-projection portion of the OpenFrame data layer. It is supplied at runtime by the `com.openframe.oss:openframe-data-mongo-sync` artifact from the OpenFrame OSS Library, pinned by this repository to version `7.0.11`.

The service has two complementary responsibilities:

- Translate software-management actions into platform-specific package-manager scripts and arguments.
- Project tenant-scoped software and vulnerability rollups into persisted read models used by RMM features.

The module is implemented by four Spring-managed components:

- `BrewPackageManagerHandler`
- `WingetPackageManagerHandler`
- `SoftwareProjector`
- `VulnerabilityProjector`

The source files are maintained in the OpenFrame OSS Library:

- [`BrewPackageManagerHandler.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/BrewPackageManagerHandler.java)
- [`WingetPackageManagerHandler.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/WingetPackageManagerHandler.java)
- [`SoftwareProjector.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/SoftwareProjector.java)
- [`VulnerabilityProjector.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/VulnerabilityProjector.java)

## Architectural Role

The Rmm Software Service sits between aggregated device/software data and the persisted software and vulnerability views. It also provides the package-manager strategy used when software actions are turned into agent-deliverable scripts.

```mermaid
flowchart LR
    DeviceEvents["Device Software Data"] --> Aggregation["Software Aggregation Repository"]
    Aggregation --> SoftwareProjector["Software Projector"]
    Aggregation --> VulnerabilityProjector["Vulnerability Projector"]
    SoftwareProjector --> SoftwareRepository["Software Repository"]
    VulnerabilityProjector --> VulnerabilityRepository["Vulnerability Repository"]
    SoftwareProjector --> Matcher["Software Package Matcher"]
    PackageAction["Software Action"] --> Handler["Package Manager Handler"]
    Handler --> Script["Script Code and Arguments"]
    Script --> Agent["Agent Delivery or Execution"]
```

The projection path is tenant-scoped. A projection request without a valid tenant identifier, or without the identifying software title or CVE value, is treated as a no-op and returns `0`.

## Component Responsibilities

### Brew Package Manager Handler

`BrewPackageManagerHandler` is the Homebrew implementation of the `PackageManagerHandler` strategy.

Its behavior is:

- Reports `PackageManagerType.BREW` from `manager()`.
- Maps `INSTALL` to `SoftwareScriptCode.BREW_INSTALL`.
- Maps `UPDATE` to `SoftwareScriptCode.BREW_UPDATE`.
- Rejects `ADOPT`, because adoption is represented as an order rather than an executable software script.
- Validates that the package name is non-null and non-blank.
- Validates that the Homebrew package type is present.
- Emits `["--cask", packageName]` for a cask.
- Emits `[packageName]` for a formula.

The handler is enabled only when the Spring property `openframe.rmm.software.enabled` is set to `true`.

#### Brew Argument Construction

```mermaid
flowchart TD
    BrewRequest["Brew Package Request"] --> NameCheck{{"Package Name Present?"}}
    NameCheck -->|"No"| BadName["Bad Request"]
    NameCheck -->|"Yes"| TypeCheck{{"Package Type Present?"}}
    TypeCheck -->|"No"| BadType["Bad Request"]
    TypeCheck -->|"Yes"| CaskCheck{{"Package Type Is Cask?"}}
    CaskCheck -->|"Yes"| CaskArgs["--cask and Package Name"]
    CaskCheck -->|"No"| FormulaArgs["Package Name"]
```

### Winget Package Manager Handler

`WingetPackageManagerHandler` is the Windows `winget` implementation of the same package-manager strategy.

Its behavior is:

- Reports `PackageManagerType.WINGET` from `manager()`.
- Maps `INSTALL` to `SoftwareScriptCode.WINGET_INSTALL`.
- Maps `UPDATE` to `SoftwareScriptCode.WINGET_UPDATE`.
- Rejects `ADOPT` for the same reason as the Brew handler.
- Validates that the package name is non-null and non-blank.
- Emits `["--id", packageName, "-e"]`, selecting an exact package identifier match.

This handler is also conditional on `openframe.rmm.software.enabled=true`.

### Software Projector

`SoftwareProjector` maintains the tenant-scoped software read model from a title-level aggregation.

Its public operation is:

```text
project(String tenantId, Long softwareTitleId) -> int
```

The returned integer is the number of devices represented by the saved rollup. It returns `0` when the request is invalid or when the title no longer has an aggregation.

The projector performs the following sequence:

1. Validate `tenantId` and `softwareTitleId`.
2. Ask `DeviceSoftwareAggregationRepository` to roll up the title for the tenant.
3. Delete the persisted software record if no rollup exists.
4. Load or create the tenant/title `Software` document.
5. Convert the rollup to an `InstalledProgram` containing identity keys such as name, vendor, upgrade code, ARP keys, package-family names, Winget IDs, bundle identifier, and application file names.
6. Update display and searchable names, source, installer types, program identity, versions, device count, and CVE count.
7. Re-run package and adoption matching when identity keys change or the existing matches are older than one day.
8. Persist the software document and return its device count.

#### Projection and Match Freshness

The match time-to-live is `MATCH_TTL = 1 day`. A match is refreshed when both stored package and adoption matches are stale, missing, or older than the TTL. If either match remains fresh, the projector avoids repeating matching on every host-software event.

This permits catalog changes to reach a title within one day while avoiding unnecessary matching work for every event.

#### Version Selection

The projector stores two different version concepts:

- `latestVersion`: the numerically greatest non-null version in the rollup.
- `currentVersion`: the version installed on the greatest number of devices. When device counts tie, numeric version comparison selects the newer version.

The projector also stores the number of older version entries as the number of distinct device-version groups minus one, bounded at zero.

#### Software Projection Flow

```mermaid
sequenceDiagram
    participant Caller as "Projection Caller"
    participant Projector as "Software Projector"
    participant Aggregation as "Device Software Aggregation"
    participant Matcher as "Software Package Matcher"
    participant Repository as "Software Repository"

    Caller->>Projector: Project tenant and software title
    Projector->>Aggregation: Roll up title
    alt Rollup exists
        Aggregation-->>Projector: Software title rollup
        Projector->>Projector: Build installed program
        Projector->>Projector: Check identity keys and match freshness
        opt Keys changed or matches stale
            Projector->>Matcher: Match package and adoption candidates
            Matcher-->>Projector: Stored match results
        end
        Projector->>Repository: Save software read model
        Projector-->>Caller: Device count
    else Rollup missing
        Aggregation-->>Projector: No rollup
        Projector->>Repository: Delete software read model
        Projector-->>Caller: Zero
    end
```

### Vulnerability Projector

`VulnerabilityProjector` maintains the tenant-scoped vulnerability read model from a CVE aggregation.

Its public operation is:

```text
project(String tenantId, String cveId) -> int
```

The operation returns the number of affected devices represented by the rollup. It returns `0` when the tenant is absent, the CVE identifier is blank, or the aggregation no longer exists.

For an existing rollup, the projector:

1. Loads the tenant/CVE vulnerability document or creates one.
2. Converts each affected title into `Vulnerability.AffectedSoftware`.
3. Stores the software title identifier, name, source, installed version, and affected-device count for each title.
4. Stores the total affected-device count.
5. Preserves the original `discoveredAt` timestamp for an existing vulnerability.
6. Updates `updatedAt` on every successful projection.
7. Saves the vulnerability document.

When a CVE rollup disappears, the corresponding vulnerability document is deleted.

```mermaid
flowchart TD
    CveEvent["CVE or Software Change"] --> CveProjector["Vulnerability Projector"]
    CveProjector --> CveRollup["Roll Up Tenant and CVE"]
    CveRollup -->|"Exists"| Affected["Build Affected Software Entries"]
    Affected --> Vulnerability["Save Vulnerability Read Model"]
    CveRollup -->|"Missing"| Delete["Delete Vulnerability Read Model"]
```

## Data and Repository Collaborations

The module depends on the following abstractions supplied by the OpenFrame OSS Library:

| Collaborator | Used by | Responsibility |
| --- | --- | --- |
| `DeviceSoftwareAggregationRepository` | Both projectors | Produces title and CVE rollups for a tenant. |
| `SoftwareRepository` | `SoftwareProjector` | Loads, saves, and deletes software read models. |
| `VulnerabilityRepository` | `VulnerabilityProjector` | Loads, saves, and deletes vulnerability read models. |
| `SoftwarePackageMatcher` | `SoftwareProjector` | Resolves package-catalog and adoption matches. |
| `SoftwareNames` | `SoftwareProjector` | Produces a displayable software name. |
| `SoftwareVersions` | `SoftwareProjector` | Compares versions numerically by segment. |
| `PackageManagerHandler` | Both package handlers | Defines the package-manager strategy contract. |

The repository layer is intentionally behind interfaces. The projectors therefore focus on rollup-to-document transformation, freshness decisions, and lifecycle behavior rather than direct MongoDB query construction.

## Error and Lifecycle Behavior

### Invalid Projection Requests

Invalid projection identifiers do not throw an exception in the projector classes. They return `0`:

- `SoftwareProjector`: null tenant or null software title identifier.
- `VulnerabilityProjector`: null tenant or blank CVE identifier.

### Invalid Package Requests

Package-manager handlers reject malformed requests with `BadRequestException`:

- Missing or blank package names are invalid for both managers.
- Missing Brew package type is invalid.
- Adoption is not mapped to a script for either manager.

### Deletion by Absence

A missing rollup means the source state no longer supports the read model. Both projectors remove the previously persisted document instead of retaining stale data.

### Conditional Activation

The Brew and Winget handlers are registered only when `openframe.rmm.software.enabled` is `true`. This allows deployments to disable software-management handlers without changing the source code or removing the surrounding data model.

## Integration with the Repository

This repository consumes the Rmm Software Service through the pinned OpenFrame OSS Library dependency:

- Artifact: `com.openframe.oss:openframe-data-mongo-sync`
- Version: `7.0.11`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

The service complements the tenant's RMM APIs, client software-management flows, MongoDB repositories, and agent-delivery pipeline. The handlers produce script metadata consumed by the broader software-action workflow, while the projectors create query-oriented views for software inventory and vulnerability reporting.

```mermaid
flowchart LR
    Api["RMM API and Operations"] --> Action["Software Action"]
    Action --> Handler["Brew or Winget Handler"]
    Handler --> Delivery["Agent Delivery Workflow"]
    Agent["Agent Software Inventory"] --> Rollup["Tenant Aggregation"]
    Rollup --> Software["Software Projector"]
    Rollup --> Vulnerability["Vulnerability Projector"]
    Software --> Inventory["Software Inventory View"]
    Vulnerability --> Security["Vulnerability View"]
```

## Operational Considerations

- Keep `openframe.rmm.software.enabled` enabled wherever software actions must be generated for Brew or Winget.
- Treat package-manager arguments as structured lists, not shell-concatenated strings; the handlers deliberately preserve argument boundaries.
- Expect projection counts to represent affected or represented devices, not the number of database writes.
- Monitor projection freshness when package catalogs or matching rules change. The one-day match TTL bounds how long an unchanged identity can retain an older match.
- Preserve tenant identifiers throughout aggregation and persistence operations to prevent cross-tenant read-model contamination.

## Summary

The Rmm Software Service provides the software-management boundary for OpenFrame's RMM data capabilities. Its package handlers normalize Brew and Winget actions into validated script requests. Its projectors turn tenant-scoped software and CVE rollups into durable, query-friendly documents, refresh matching data on a bounded schedule, select meaningful version summaries, and remove views when their source rollups disappear.
