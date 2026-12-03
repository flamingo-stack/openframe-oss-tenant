# Rmm Software Service

## Overview

The Rmm Software Service module provides the persistence and projection layer for remote monitoring and management software inventory and vulnerability data. It consumes aggregated device observations, normalizes them into tenant-scoped software and vulnerability records, and supplies package-manager-specific command details for software actions.

The module is implemented by the OpenFrame OSS Library and consumed by this repository through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact, version `7.0.11`. The source files documented here are:

- [BrewPackageManagerHandler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/BrewPackageManagerHandler.java)
- [SoftwareProjector](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/SoftwareProjector.java)
- [VulnerabilityProjector](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/VulnerabilityProjector.java)
- [WingetPackageManagerHandler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/WingetPackageManagerHandler.java)

## Responsibilities

The Rmm Software Service has four primary responsibilities:

1. **Project software inventory**: Roll up device-level observations for a software title and persist a tenant-level software record.
2. **Project vulnerabilities**: Roll up affected devices and software titles for a CVE and persist a tenant-level vulnerability record.
3. **Build package-manager actions**: Translate install and update actions into Brew or Winget scripts and command arguments.
4. **Maintain derived state**: Recalculate versions, device counts, matching metadata, vulnerability counts, and timestamps while removing records that no longer have source observations.

## Architecture Overview

The module sits between device/software aggregation repositories, matching services, and MongoDB-backed repositories. The projectors are data services, while package-manager handlers are conditional Spring components selected by package-manager type.

```mermaid
flowchart LR
    DeviceEvents["Device Software Observations"] --> Aggregation["Device Software Aggregation Repository"]
    Aggregation --> SoftwareProjector["Software Projector"]
    Aggregation --> VulnerabilityProjector["Vulnerability Projector"]
    SoftwareProjector --> Matching["Software Package Matcher"]
    SoftwareProjector --> SoftwareRepository["Software Repository"]
    VulnerabilityProjector --> VulnerabilityRepository["Vulnerability Repository"]
    SoftwareRepository --> SoftwareRecords["Tenant Software Records"]
    VulnerabilityRepository --> VulnerabilityRecords["Tenant Vulnerability Records"]
    PackageAction["Package Action Request"] --> Handlers["Package Manager Handlers"]
    Handlers --> ScriptSelection["Script Code and Arguments"]
```

### Module Documentation

The implementation is divided into two focused areas:

- [Package Manager Handlers](package_manager_handlers.md): Brew and Winget action-to-command translation, validation, and feature gating.
- [Projection Services](projection_services.md): Software and vulnerability rollups, derived fields, matching refresh, persistence, and deletion behavior.

## Software Inventory Projection

`SoftwareProjector.project(tenantId, softwareTitleId)` is the entry point for rebuilding one tenant-scoped software title.

The projection flow is:

1. Reject an absent tenant identifier or software title identifier by returning `0`.
2. Ask `DeviceSoftwareAggregationRepository` for a `SoftwareTitleRollup`.
3. If no rollup exists, delete the tenant/title record and return `0`.
4. Otherwise, load or create the `Software` document.
5. Convert the rollup into an `InstalledProgram` representation.
6. Update identity, source, vendor, installer, platform, and package metadata.
7. Recalculate package and adoption matches when identity keys change or the existing matches are older than one day.
8. Calculate the latest known version, the most common current version, the number of older versions, device count, CVE count, and update timestamp.
9. Save the document and return the number of devices represented by the rollup.

```mermaid
flowchart TD
    Start["Project Software Title"] --> Validate["Validate Tenant and Title"]
    Validate --> Rollup["Load Software Title Rollup"]
    Rollup --> Exists{"Rollup Exists?"}
    Exists -->|"No"| Delete["Delete Tenant Software Record"]
    Exists -->|"Yes"| Build["Build Installed Program"]
    Build --> Identity["Apply Identity and Inventory Fields"]
    Identity --> Refresh{"Keys Changed or Match Stale?"}
    Refresh -->|"Yes"| Match["Refresh Package and Adoption Matches"]
    Refresh -->|"No"| Derive["Derive Versions and Counts"]
    Match --> Derive
    Derive --> Save["Save Software Record"]
    Delete --> Complete["Return Device Count"]
    Save --> Complete
```

### Software Identity And Matching

A software title can have multiple installation keys across devices. The projector therefore treats the title identity as a union of rollup values, including ARP keys, package family names, Winget identifiers, bundle identifiers, application file names, upgrade codes, and system-component state.

The display name is normalized through the shared software-name utility. If no explicit name is available, the projector falls back to the first non-blank value from Winget identifiers, application file names, or package family names.

Matching is deliberately bounded by a one-day time-to-live. A match is refreshed when either the identifying keys change or both the package match and adoption match are stale. This avoids repeating catalog work on every host software event while allowing catalog changes to reach stored records within one day.

### Version Derivation

The projector uses numeric, segment-aware version comparison supplied by the shared software-version utility. The latest version is the maximum non-null version in the rollup. The current version is selected by device prevalence first and version recency second. The number of older versions is the number of distinct versions minus one, never below zero.

## Vulnerability Projection

`VulnerabilityProjector.project(tenantId, cveId)` rebuilds one tenant-scoped CVE record.

The flow is:

1. Return `0` when the tenant identifier is absent or the CVE identifier is blank.
2. Request a `CveRollup` from `DeviceSoftwareAggregationRepository`.
3. Delete the existing tenant/CVE record when no rollup remains.
4. Convert each affected software title into a vulnerability affected-software entry.
5. Load or create the vulnerability document.
6. Preserve the original discovery timestamp when the document already exists.
7. Update affected software, device count, and modification timestamp.
8. Save the document and return the affected device count.

Each affected-software entry retains the software title identifier, display name, source, installed version, and device count. This gives callers both the CVE-level impact and the software-level breakdown.

## Package Manager Integration

Package-manager handlers are enabled only when `openframe.rmm.software.enabled` is `true`. Each handler implements the shared package-manager contract and provides:

- Its package-manager type.
- Script codes for install and update actions.
- Validation and argument construction for package names.

Brew supports formula and cask packages. Formula arguments contain the package name, while cask arguments contain `--cask` followed by the package name. Winget arguments use the exact package identifier form: `--id`, the package name, and `-e`.

Adoption is intentionally not represented as a local install script. Both handlers reject an `ADOPT` script request because adoption is an order handled by the broader RMM workflow.

## Configuration And Runtime Conditions

The package-manager handlers are Spring components guarded by the `openframe.rmm.software.enabled` property. When the property is not set to `true`, these handlers are not registered.

The projectors themselves are Spring services with constructor-injected repositories and matching dependencies. They require the surrounding data layer to provide:

- Tenant-aware software and vulnerability repositories.
- Device/software and CVE aggregation operations.
- Package and adoption matching implementations.
- MongoDB persistence for derived RMM documents.

The module does not define an HTTP endpoint. API exposure and request orchestration belong to higher-level OpenFrame API and service modules.

## Data Consistency And Removal Semantics

Projection is reconciliation-oriented rather than append-only. A missing rollup means that the source observations no longer support the derived record, so the corresponding software or vulnerability document is deleted. Existing records are updated in place when possible, preserving stable fields such as vulnerability discovery time.

All projections are tenant-scoped. The tenant identifier is passed into both aggregation and repository operations, preventing a title or CVE from being projected across tenant boundaries.

## Failure And Validation Behavior

Invalid projection identifiers are treated as no-op requests and return `0`. Package-manager requests fail fast with `BadRequestException` when required package information is missing. Brew additionally requires a package type, while Winget always uses identifier-based exact matching.

The handlers reject unsupported adoption script generation explicitly rather than silently producing an install or update command. This protects the distinction between package installation and an adoption order.

## Integration With The OpenFrame Tenant

The tenant service consumes the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact at version `7.0.11`. The Rmm Software Service is therefore assembled into the tenant runtime through the library dependency rather than duplicated in this repository.

At runtime, the module contributes derived software and vulnerability data to the tenant's RMM capabilities. Higher-level API data fetchers, RMM services, and persistence configuration can use the records produced here; their endpoint and orchestration behavior is outside the four core components documented in this module.

## Operational Summary

| Concern | Implementation | Result |
|---|---|---|
| Software inventory | `SoftwareProjector` | Tenant-scoped software records with versions, counts, metadata, and matches |
| Vulnerability inventory | `VulnerabilityProjector` | Tenant-scoped CVE records with affected software and device impact |
| macOS and Linux package actions | `BrewPackageManagerHandler` | Brew install/update script selection and formula/cask arguments |
| Windows package actions | `WingetPackageManagerHandler` | Winget install/update script selection and exact identifier arguments |
| Stale derived data | Rollup absence handling | Existing software or vulnerability record is removed |
| Match freshness | One-day match TTL | Catalog changes are eventually re-evaluated without matching every event |
