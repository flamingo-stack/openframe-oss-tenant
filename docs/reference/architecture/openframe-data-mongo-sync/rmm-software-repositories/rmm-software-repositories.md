# Rmm Software Repositories

The Rmm Software Repositories module provides the MongoDB persistence and aggregation boundary for software inventory in OpenFrame. It is implemented by the OpenFrame OSS Library and consumed by the OpenFrame OSS Tenant through the `com.openframe.oss:openframe-data-mongo-sync` artifact, pinned to version `7.0.11`.

The module has three core components:

- `CustomSoftwareRepository` defines the paginated software-title query contract.
- `CustomSoftwareRepositoryImpl` translates tenant-scoped title filters into MongoDB criteria and returns pageable results.
- `DeviceSoftwareAggregationRepositoryImpl` derives software-title and vulnerability rollups from connected device inventory.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Purpose And Scope

Rmm Software Repositories separates software-inventory query behavior from service and API layers. It supports two complementary read patterns:

1. **Title search** — find software titles for a tenant with optional name, vulnerability, manageability, source, and automatic-update filters.
2. **Device aggregation** — summarize the devices reporting a title or vulnerability, including versions, package metadata, CVE counts, and affected machine identifiers.

The module is read-oriented. It does not install, update, adopt, or remove software. Those lifecycle operations are handled by higher-level RMM services and device-delivery workflows, while this module supplies the inventory and reporting views they need.

## Architecture Overview

```mermaid
flowchart LR
    ServiceLayer["RMM Services"] --> TitleRepository["Custom Software Repository"]
    ServiceLayer --> DeviceRepository["Device Software Aggregation Repository"]
    TitleRepository --> MongoTemplate["Spring MongoTemplate"]
    DeviceRepository --> MongoTemplate
    MongoTemplate --> SoftwareCollection["Software Collection"]
    MongoTemplate --> DeviceSoftwareCollection["Device Software Collection"]
    TitleRepository --> TitleResults["Paged Software Titles"]
    DeviceRepository --> Rollups["Title and CVE Rollups"]
```

### Component Responsibilities

| Component | Responsibility | Primary data shape |
|---|---|---|
| `CustomSoftwareRepository` | Declares the title-search extension point used by the software repository layer. | `Page<Software>` |
| `CustomSoftwareRepositoryImpl` | Builds tenant-aware MongoDB criteria, executes count and page queries, and applies software-management filters. | `Software` documents |
| `DeviceSoftwareAggregationRepositoryImpl` | Aggregates connected device inventory by software title or CVE and extracts distinct machine identifiers. | `SoftwareTitleRollup`, `CveRollup`, machine-ID collections |

## Title Search Flow

`CustomSoftwareRepositoryImpl.findTitles` accepts a `SoftwareTitleQuery` and a Spring `Pageable`. It first constructs a MongoDB `Criteria`, counts matching documents, applies the requested page, and returns a `PageImpl<Software>`.

```mermaid
flowchart TD
    QueryInput["Software Title Query"] --> TenantFilter["Restrict to Tenant"]
    TenantFilter --> DeviceFilter["Require Devices Count Greater Than Zero"]
    DeviceFilter --> OptionalFilters["Apply Optional Filters"]
    OptionalFilters --> CountQuery["Count Matching Software"]
    OptionalFilters --> PageQuery["Apply Pageable"]
    PageQuery --> SoftwarePage["Return Paged Software Titles"]
    CountQuery --> SoftwarePage
```

### Base Constraints

Every title query is scoped to the requested tenant and excludes software titles whose `devicesCount` is zero. This keeps the result set focused on software currently represented in device inventory.

If a title name is supplied, the implementation searches the normalized `nameLower` field using a quoted regular expression. Quoting the input prevents user-provided text from being interpreted as an unintended regular-expression expression.

If `vulnerableOnly` is enabled, the query requires `cveCount` to be greater than zero.

### Manageability Filtering

The `manageable` filter combines inventory source and package-match state:

- A title is considered managed when its source belongs to the selected manager sources, or when `packageMatch.state` is `MATCHED`.
- A title is considered unmanaged when its source is outside the manager sources and its package match state is not `MATCHED`.

The unmanaged branch deliberately uses a non-equality check for `packageMatch.state`. This includes titles that have not yet been evaluated by a matcher, rather than treating an absent match state as managed.

### Source Filtering

The query can narrow results by two source categories:

- **Operating-system sources** are matched directly against the `source` field.
- **Installer sources** can include directly installed sources, matched Winget packages, and explicitly selected unmanaged titles.

The installer-source branch combines these alternatives with a MongoDB `orOperator`. A matched package is recognized through `packageMatch.state = MATCHED` and `packageMatch.manager = WINGET`.

### Automatic-Update Status Filtering

Automatic-update filtering maps each requested `SoftwareAutoUpdateStatus` to a MongoDB predicate:

- **ON** selects titles whose `softwareTitleId` is enabled by a policy.
- **OFF** selects policy titles that are not enabled, plus titles without a policy that are already matched or are eligible non-package Homebrew records.
- **NO_PACKAGE** selects titles without a policy and without a package match, while excluding titles that have an adoption match.
- **NEEDS_ADOPTION** selects titles without a policy, not already package-matched, but matched by an adoption manager.

Homebrew package and cask sources receive special handling. A Brew title projected before matching has no package-match state and remains effectively off until the next synchronization cycle.

## Device Software Aggregation

`DeviceSoftwareAggregationRepositoryImpl` reads `DeviceSoftware` documents for connected machines and returns domain-specific rollups. Aggregation stages are assembled with Spring Data MongoDB and expressed as MongoDB pipeline documents where the required grouping behavior is more specific than a simple repository query.

### Software-Title Rollup

`rollUpTitle` matches a tenant, software-title identifier, and `machineConnected = true`. It then uses a facet pipeline to produce two related outputs:

1. A title summary containing device count, display name, source, vendor, upgrade code, versions, vulnerability count, package metadata, application metadata, and system-component information.
2. A version distribution containing the number of devices reporting each version.

The implementation merges nested arrays with set-union operations so that version, CVE, ARP-key, package-family, installer-type, and application-file data are de-duplicated. Blank names and metadata are removed before projection. The final display name is selected with `SoftwareNames.firstDisplayable`.

The `systemComponent` result is conservative: it is true only when at least one device reported a boolean value and every reported boolean value was true. Missing or non-boolean reports do not establish that a title is a system component.

```mermaid
flowchart TD
    TitleRequest["Tenant and Software Title ID"] --> ConnectedMatch["Match Connected Device Software"]
    ConnectedMatch --> SummaryFacet["Build Title Summary"]
    ConnectedMatch --> VersionFacet["Count Devices by Version"]
    SummaryFacet --> Normalize["Normalize and De-duplicate Metadata"]
    VersionFacet --> TitleRollup["Software Title Rollup"]
    Normalize --> TitleRollup
```

If no connected device reports the requested title, `rollUpTitle` returns an empty `Optional` rather than an empty rollup object.

### CVE Rollup

`rollUpCve` finds connected devices in a tenant that report a specified CVE. It groups records by `softwareTitleId`, captures representative title information and installed versions, counts distinct machines per title, and then computes a tenant-wide distinct device count.

The result is a `CveRollup` containing:

- The total number of affected devices.
- The affected software titles.
- Each title's identifier, name, source, representative installed version, and affected-device count.

If no device reports the CVE, the method returns an empty `Optional`.

### Machine-Id Lookups

The repository also exposes focused lookup operations for downstream workflows:

- `machineIdsWithCve` returns distinct connected machine identifiers reporting a CVE.
- `machineIdsByTitleWithCve` groups affected machine identifiers by software-title identifier.
- `machineIdsWithTitle` returns distinct connected machine identifiers reporting a title.

Null machine identifiers are filtered from all returned collections. These methods use either `findDistinct` or a compact grouping aggregation instead of materializing complete device records.

## Data And Query Semantics

### Tenant Isolation

Both title search and device aggregation include `tenantId` in their database predicates. This is the primary boundary that prevents software inventory from one tenant from appearing in another tenant's result set.

### Connected Devices Only

Device-based rollups and machine-ID lookups require `machineConnected = true`. Historical or disconnected device records therefore do not contribute to current software counts, vulnerability counts, or affected-machine lists.

### Distinctness And Representative Values

The aggregation code uses different operators according to the meaning of each field:

- `$addToSet` removes duplicates for versions, CVEs, package identifiers, and related arrays.
- `$push` preserves the available values so a displayable or representative value can be selected later.
- `$first` supplies a representative source, vendor, or upgrade code after a stable machine sort.
- `$min` and `$max` select deterministic values for bundle identifiers and top-level application flags.
- `$setDifference` removes null placeholders before counting distinct values.

The source code intentionally filters and normalizes values in the projection and conversion steps rather than relying on every device payload being complete.

## Dependencies And Integration Boundary

The module is part of the OpenFrame OSS Library's MongoDB synchronization artifact:

- **Artifact:** `com.openframe.oss:openframe-data-mongo-sync`
- **Version consumed by OpenFrame OSS Tenant:** `7.0.11`
- **Persistence technology:** Spring Data MongoDB through `MongoTemplate`
- **Primary collections:** `Software` and `DeviceSoftware`
- **Domain results:** `Software`, `SoftwareTitleRollup`, and `CveRollup`

The implementation depends on shared domain types such as `Software`, `DeviceSoftware`, package-manager enums, package-match states, automatic-update states, and software-name normalization utilities. Those types are supplied by neighboring OpenFrame OSS Library modules and are not redefined here.

## Operational Considerations

### Pagination

Title search performs a count query and a separate paged content query. Callers should provide a bounded `Pageable`, especially when name or source filters are broad.

### Aggregation Cost

Title and CVE rollups scan connected device-software records and perform grouping, array union, and distinct-count operations. Appropriate MongoDB indexes on tenant, connectivity, title, vulnerability, and machine fields are important for predictable performance.

### Data Freshness

The module reports the latest persisted inventory state. It does not trigger a device synchronization or package scan. A title may therefore temporarily lack package-match or adoption-match data until the relevant inventory and matching processes complete.

### Empty Results

The repository uses empty optionals for rollups with no matching connected records and empty lists for machine-ID queries with no matches. Consumers should treat these outcomes as valid inventory states rather than persistence failures.

## Source Components

- [`CustomSoftwareRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/CustomSoftwareRepository.java)
- [`CustomSoftwareRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/CustomSoftwareRepositoryImpl.java)
- [`DeviceSoftwareAggregationRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/DeviceSoftwareAggregationRepositoryImpl.java)
