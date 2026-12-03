# Projection Services

The Projection Services module contains the persistence-side projectors that turn aggregated software and vulnerability observations into tenant-scoped read models. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module has two Spring services:

- `SoftwareProjector`, which materializes one software-title projection from device-level software observations.
- `VulnerabilityProjector`, which materializes one CVE projection from the software titles and devices affected by that CVE.

Both projectors follow the same high-level pattern: validate an event key, recompute an aggregate for the tenant, upsert the projection when the aggregate exists, and delete the projection when the aggregate is empty.

## Source Files

The implementations are maintained in the upstream OpenFrame OSS Library:

- [`SoftwareProjector.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/SoftwareProjector.java)
- [`VulnerabilityProjector.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/service/rmm/software/VulnerabilityProjector.java)

## Purpose and Responsibilities

Projection Services keeps query-oriented software and vulnerability documents synchronized with the underlying device observations.

### Software Projection

`SoftwareProjector.project(tenantId, softwareTitleId)` projects a single software title for one tenant. It:

1. Rejects a missing tenant identifier or software-title identifier.
2. Requests a `SoftwareTitleRollup` from `DeviceSoftwareAggregationRepository`.
3. Deletes the existing software document when no rollup exists.
4. Creates or updates a `Software` document when a rollup exists.
5. Recomputes package and adoption matches only when identifying program keys changed or both stored matches are older than one day.
6. Derives version summaries, device counts, CVE counts, and update timestamps.
7. Saves the projection and returns the number of devices represented by the rollup.

### Vulnerability Projection

`VulnerabilityProjector.project(tenantId, cveId)` projects one CVE for one tenant. It:

1. Rejects a missing tenant identifier or blank CVE identifier.
2. Requests a `CveRollup` from `DeviceSoftwareAggregationRepository`.
3. Deletes the existing vulnerability document when no rollup exists.
4. Converts every affected software title in the rollup into a `Vulnerability.AffectedSoftware` value.
5. Creates or updates the vulnerability document, preserving its original discovery timestamp.
6. Updates the affected-device count and modification timestamp.
7. Saves the projection and returns the number of affected devices.

## Architecture Overview

The projectors sit between aggregation repositories, optional software matching, and MongoDB-backed projection repositories. They do not calculate device-level observations themselves. Instead, they rebuild the requested tenant-scoped read model from the current aggregate state.

```mermaid
flowchart TD
    DeviceObservations["Device Software Observations"] --> Aggregation["Device Software Aggregation Repository"]
    Aggregation --> SoftwareRollup["Software Title Rollup"]
    Aggregation --> CveRollup["CVE Rollup"]
    SoftwareRollup --> SoftwareProjector["Software Projector"]
    CveRollup --> VulnerabilityProjector["Vulnerability Projector"]
    SoftwareProjector --> Matcher["Software Package Matcher"]
    SoftwareProjector --> SoftwareRepository["Software Repository"]
    VulnerabilityProjector --> VulnerabilityRepository["Vulnerability Repository"]
    SoftwareRepository --> SoftwareReadModel["Software Read Model"]
    VulnerabilityRepository --> VulnerabilityReadModel["Vulnerability Read Model"]
```

### Component Roles

| Component | Role in Projection Services |
| --- | --- |
| `DeviceSoftwareAggregationRepository` | Recomputes a software-title or CVE aggregate for a tenant. |
| `SoftwareProjector` | Maps a software-title aggregate to a `Software` document. |
| `VulnerabilityProjector` | Maps a CVE aggregate to a `Vulnerability` document. |
| `SoftwareRepository` | Finds, saves, and deletes software projections. |
| `VulnerabilityRepository` | Finds, saves, and deletes vulnerability projections. |
| `SoftwarePackageMatcher` | Produces package and adoption matches for an installed program. |
| `SoftwareNames` | Normalizes the displayable software name used to construct an installed program. |
| `SoftwareVersions` | Compares version strings using numeric version-segment ordering. |

## Projection Lifecycle

Both services implement an aggregate-driven upsert-or-delete lifecycle. A missing rollup means that no current source records contribute to the requested key, so the corresponding projection is removed rather than retained as stale data.

```mermaid
flowchart TD
    Request["Projection Request"] --> Validate{"Valid Tenant And Key?"}
    Validate -->|"No"| NoOp["Return Zero"]
    Validate -->|"Yes"| Rollup["Load Tenant-Scoped Rollup"]
    Rollup --> Exists{"Rollup Exists?"}
    Exists -->|"No"| Delete["Delete Existing Projection"]
    Exists -->|"Yes"| Map["Map Aggregate To Read Model"]
    Map --> Save["Save Projection"]
    Delete --> Result["Return Device Count Or Zero"]
    Save --> Result
    NoOp --> Result
```

The methods are tenant-scoped at every repository operation. This prevents a projection for one tenant from being read, updated, or deleted while processing another tenant's event.

## Software Projector

### Input And Output

The public operation is `project(String tenantId, Long softwareTitleId)`. It returns an integer:

- `0` for invalid input or a deleted projection.
- The rollup's device count after a successful save.

The operation is synchronous and uses constructor injection supplied by Lombok's `@RequiredArgsConstructor`. The class is registered as a Spring `@Service`.

### Building The Installed Program

The projector converts a `SoftwareTitleRollup` into one `InstalledProgram`. The constructed value contains the title's identifying and descriptive fields, including:

- Fleet source
- Display name
- Vendor
- Upgrade code
- ARP or product keys
- Package-family names
- System-component status
- Winget identifiers
- Bundle identifier
- Application file names
- Top-level application status

The display name is normalized through `SoftwareNames.displayable`. If the rollup does not provide a direct program name, the projector falls back to the first nonblank value from winget identifiers, application file names, or package-family names.

### Updating The Software Document

A new `Software` document is created when the repository cannot find the tenant and software-title pair. Existing documents are updated in place. The projector writes the following groups of fields:

- Tenant and software-title identity
- Normalized name and lowercase search name
- Source and vendor information
- Installer and platform identifiers
- System-component and application metadata
- Package and adoption matches
- Latest and current versions
- Older-version count
- Device count
- CVE count
- Modification timestamp

The software document therefore acts as a denormalized summary of the title across all contributing devices.

### Match Refresh Policy

Software matching is deliberately throttled. `MATCH_TTL` is one day. Matching is rerun when either of these conditions is true:

- The identifying program keys changed, including source, name, vendor, upgrade code, ARP keys, package-family names, Winget identifiers, bundle identifier, application file names, top-level application status, or system-component status.
- Both the stored package match and stored adoption match are absent or older than the one-day TTL.

When a refresh is required, the projector invokes both `match` and `matchForAdoption` with the current installed program. Each result is stored with the same match timestamp. A missing matcher result is stored as `null`.

This policy balances correctness and event throughput: changes to program identity trigger immediate rematching, while unchanged titles are periodically refreshed so catalog changes become visible within one day.

### Version Summary Rules

The projector stores two related version summaries:

- `latestVersion` is the numerically greatest non-null version in the rollup's version list.
- `currentVersion` is selected from the device-by-version map by highest device count, with the newer version winning ties.

Version comparison is delegated to `SoftwareVersions.compare`, so numeric segments are compared numerically. For example, version `10.0` sorts after version `9.0`.

`olderVersionsCount` is the number of distinct version entries minus one, never below zero. This represents the number of versions other than the selected current version.

### Software Projection Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Projector as Software Projector
    participant Aggregator as Aggregation Repository
    participant Matcher as Software Package Matcher
    participant Store as Software Repository
    Caller->>Projector: project tenant and software title
    Projector->>Aggregator: roll up title for tenant
    Aggregator-->>Projector: title rollup or empty
    alt no rollup
        Projector->>Store: delete tenant and software title
        Store-->>Projector: deletion complete
    else rollup exists
        Projector->>Store: find existing software projection
        Store-->>Projector: existing document or empty
        Projector->>Projector: build program and apply summary fields
        opt keys changed or matches stale
            Projector->>Matcher: match installed program
            Matcher-->>Projector: package and adoption matches
        end
        Projector->>Store: save software projection
        Store-->>Projector: save complete
    end
    Projector-->>Caller: device count or zero
```

## Vulnerability Projector

### Input And Output

The public operation is `project(String tenantId, String cveId)`. It returns `0` for invalid input or deletion, and otherwise returns the CVE rollup's affected-device count.

A CVE identifier is considered invalid when it is null or blank. The implementation uses Apache Commons Lang's blank-string check, so whitespace-only identifiers are rejected.

### Building The Vulnerability Document

For each title in the `CveRollup`, the projector creates an `AffectedSoftware` value containing:

- Software-title identifier
- Software name
- Source
- Installed version
- Number of affected devices

The resulting list is assigned to the vulnerability document along with the CVE identifier and total device count.

If the document is new, `discoveredAt` is set to the current time. If it already exists, the original discovery timestamp is preserved. `updatedAt` is refreshed on every successful projection.

### Vulnerability Projection Flow

```mermaid
flowchart TD
    CveRequest["Tenant And CVE Identifier"] --> CveValidation{"Input Valid?"}
    CveValidation -->|"No"| CveNoOp["Return Zero"]
    CveValidation -->|"Yes"| CveAggregation["Roll Up CVE"]
    CveAggregation --> CveExists{"Rollup Exists?"}
    CveExists -->|"No"| CveDelete["Delete Vulnerability Projection"]
    CveExists -->|"Yes"| Affected["Map Affected Software Titles"]
    Affected --> Preserve["Preserve Discovery Timestamp"]
    Preserve --> CveSave["Save Vulnerability Projection"]
    CveDelete --> CveResult["Return Device Count Or Zero"]
    CveSave --> CveResult
    CveNoOp --> CveResult
```

## Data Consistency And Idempotency

Projection requests are safe to repeat for the same tenant and key because each request derives the document from the current aggregate and uses a find-or-create save path. Replaying a request therefore converges on the same read-model state, subject to the current aggregate and matching catalog.

Important consistency behaviors include:

- Invalid keys cause no repository mutation.
- An absent aggregate removes stale projection data.
- Existing software and vulnerability documents are updated rather than duplicated.
- Vulnerability discovery time is stable after first creation.
- Software match timestamps are refreshed only when matching is necessary.
- Projection timestamps use the current instant at save time.
- All lookups and deletes include the tenant identifier.

The code does not show a transaction boundary, retry policy, or event-consumer implementation. Those concerns belong to the caller and surrounding data or messaging modules; this module's contract is the deterministic projection operation for one aggregate key.

## Dependencies And Runtime Placement

Projection Services is part of the `openframe-data-mongo-sync` library supplied by OpenFrame OSS Library. OpenFrame OSS Tenant consumes that library at Maven version `7.0.11`.

At runtime, the services require the following capabilities from the surrounding data layer:

1. Device-level software data must be available to `DeviceSoftwareAggregationRepository`.
2. The software and vulnerability repositories must provide tenant-scoped lookup, save, and delete operations.
3. The software matching implementation must be available when a software projection needs a match refresh.
4. The Spring application must scan and instantiate the service classes.

The module does not expose HTTP endpoints and does not own a scheduler. It is an application-service boundary invoked by the event or orchestration layer responsible for deciding which tenant key needs to be reprojected.

## Operational Considerations

### Reprojection Cost

Software projection always recomputes the title rollup and writes the summary document when a rollup exists. Matching is the comparatively expensive optional step and is limited by key-change detection and the one-day freshness window.

Vulnerability projection rebuilds the affected-software list for the CVE on each successful request. Its cost is proportional to the number of software titles in the CVE rollup.

### Deletion Semantics

A missing rollup is treated as authoritative absence. Operators should therefore verify the aggregation source before replaying a deletion-producing projection request. The projector intentionally does not retain tombstone metadata in the shown implementation.

### Return Value

The integer return value is a processing summary, not a database write count:

- Software projection returns the number of devices represented by the software rollup.
- Vulnerability projection returns the number of devices affected by the CVE rollup.
- Deletion and validation return zero.

## Extension Guidance

Changes to projection behavior should preserve these boundaries:

- Keep aggregation concerns in `DeviceSoftwareAggregationRepository`.
- Keep persistence concerns in the corresponding repository.
- Keep package and adoption matching behind `SoftwarePackageMatcher`.
- Preserve tenant scoping on every read and write.
- Preserve the distinction between a missing aggregate and an aggregate with zero-valued fields.
- Update version-selection logic carefully because current version and latest version intentionally answer different questions.
- Preserve `discoveredAt` when updating an existing vulnerability projection.

When adding fields to either read model, update the aggregate-to-document mapping and verify whether the field participates in software identity comparison or match invalidation.
