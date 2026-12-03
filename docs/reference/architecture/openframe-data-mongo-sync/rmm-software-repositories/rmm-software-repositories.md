# Rmm Software Repositories

The Rmm Software Repositories module provides the MongoDB persistence and aggregation boundary for remote monitoring and management software inventory. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by the tenant service at version `7.0.11`.

The module has two complementary responsibilities:

- Query software-title documents with tenant, vulnerability, manageability, source, and automatic-update filters.
- Aggregate device-level software records into software-title and CVE rollups for inventory, vulnerability, and device-targeting workflows.

The implementation is intentionally repository-focused. It does not perform package matching or projection itself; those concerns are supplied by adjacent RMM software services in the library. The repository translates domain filters into MongoDB criteria and translates aggregation results into domain rollup objects.

## Module Contents

| Component | Responsibility | Source |
|---|---|---|
| `CustomSoftwareRepository` | Defines the paginated software-title query contract. | [CustomSoftwareRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/CustomSoftwareRepository.java) |
| `CustomSoftwareRepositoryImpl` | Builds MongoDB criteria for title search and returns a pageable `Page<Software>`. | [CustomSoftwareRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/CustomSoftwareRepositoryImpl.java) |
| `DeviceSoftwareAggregationRepositoryImpl` | Aggregates connected device software into title and CVE rollups and distinct machine-ID lists. | [DeviceSoftwareAggregationRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/DeviceSoftwareAggregationRepositoryImpl.java) |

## Architecture Overview

The module sits between RMM application services and MongoDB. Title searches operate on `Software` documents, while inventory and vulnerability views operate on `DeviceSoftware` documents. Both paths enforce tenant isolation in their database criteria.

```mermaid
flowchart LR
    Service["RMM application service"] --> TitleRepo["Custom software repository"]
    Service --> DeviceRepo["Device software aggregation repository"]
    TitleRepo --> Software["Software collection"]
    DeviceRepo --> DeviceSoftware["Device software collection"]
    Software --> TitleResult["Paged software titles"]
    DeviceSoftware --> Rollups["Title and CVE rollups"]
    DeviceSoftware --> MachineIds["Distinct machine IDs"]
```

The repository implementation is provided by the upstream library artifact rather than by tenant-specific source. The tenant assembles that library with the RMM API, service, and data modules listed in the repository's dependency graph.

## Query Contract

`CustomSoftwareRepository` exposes one operation:

```java
Page<Software> findTitles(SoftwareTitleQuery titles, Pageable pageable);
```

The method returns a Spring Data `Page` and therefore preserves both the requested paging metadata and the total number of matching documents. The implementation performs a count using the same criteria before applying the page's offset and limit, then executes the paged query.

### Base Constraints

Every title query begins with two constraints:

1. `tenantId` must equal the tenant ID carried by `SoftwareTitleQuery`.
2. `devicesCount` must be greater than zero, excluding titles that are not currently present on any device.

Optional filters are combined with the base constraints through an `andOperator`. When no optional filters are provided, the base criteria is used directly.

### Name Search

When `nameLower` contains text, the repository applies a quoted regular expression against `nameLower`. Quoting the input treats user-provided characters as literal search text rather than as regular-expression operators.

### Vulnerability Search

When `vulnerableOnly` is enabled, the query requires `cveCount` to be greater than zero. This selects software titles whose projected inventory contains at least one CVE.

### Manageability Search

The `manageable` filter distinguishes software that can be managed through a package manager from software that cannot.

- Managed titles match an installer source in `managerSources` or have `packageMatch.state` equal to `MATCHED`.
- Unmanaged titles have a source outside `managerSources` and do not have a matched package state.

The unmanaged query deliberately uses a not-equal match-state condition. This includes records with no match state, which is important for titles that have not yet been seen by a matcher.

### Source Search

The repository supports two source dimensions:

- `osSources` filters the stored software `source` directly.
- `installerSources` selects installed sources and can additionally include matched or unmanaged records according to the query flags.

For matched installer results, the implementation specifically recognizes a `WINGET` package match. This allows a title discovered through inventory to be associated with the supported package-management view without changing its original installed source.

### Automatic-Update Status Search

Automatic-update filtering maps each requested status to MongoDB criteria:

- `ON` selects titles whose IDs are in the enabled policy-title set.
- `OFF` selects policy titles that are not enabled, plus titles without a policy that are already matched or are Homebrew titles not explicitly marked as having no package.
- `NO_PACKAGE` selects titles without a policy and without a package, excluding titles that are adoptable.
- `NEEDS_ADOPTION` selects titles without a policy, not already package-matched, with an adoption match handled by one of the requested adoption managers.

The implementation treats a missing `packageMatch` as meaningful for some Homebrew records. A Homebrew title projected before matching has no match state and remains effectively off until a subsequent synchronization updates its state.

## Device Software Aggregations

`DeviceSoftwareAggregationRepositoryImpl` uses `MongoTemplate` aggregation pipelines over `DeviceSoftware`. Only connected devices participate in the rollups. This prevents stale inventory from affecting counts, versions, vulnerability exposure, or machine targeting.

### Software-Title Rollup

`rollUpTitle(tenantId, softwareTitleId)` performs a faceted aggregation:

1. Match the tenant, software-title ID, and `machineConnected: true`.
2. Sort by machine ID for stable first-value selection.
3. Build a summary containing device count, displayable names, source, vendor, upgrade code, versions, CVEs, package metadata, bundle identifiers, application filenames, and system-component indicators.
4. Build a second facet containing device counts by installed version.
5. Convert the summary into a `SoftwareTitleRollup`.

Set-like fields are normalized by combining arrays with MongoDB set-union operations. Blank strings are removed before selecting representative values. The display name is chosen through `SoftwareNames.firstDisplayable`, and the system-component flag is true only when every record that reports the field reports it as true.

The method returns an empty `Optional` when no connected device software record matches the tenant and title.

### CVE Rollup

`rollUpCve(tenantId, cveId)` finds connected device software records containing the requested vulnerability and groups them by software title. For each title, it returns the title ID, representative name, source, installed version, and distinct device count. It also returns the distinct device count across all affected titles.

This two-level grouping prevents a device with the same CVE across multiple software titles from being counted repeatedly in the overall device count.

### Machine-ID Lookups

The repository exposes two direct targeting operations:

- `machineIdsWithCve(tenantId, cveId)` returns distinct connected machine IDs affected by a CVE.
- `machineIdsWithTitle(tenantId, softwareTitleId)` returns distinct connected machine IDs that report a software title.

It also exposes `machineIdsByTitleWithCve(tenantId, cveId)`, which groups affected machine IDs by software-title ID. Null machine IDs are filtered out before returning results.

## Data Flow

```mermaid
flowchart TD
    Request["RMM inventory or software request"] --> Criteria["Build tenant and filter criteria"]
    Criteria --> Query["Query Software documents"]
    Query --> Page["Return paged software titles"]
    Request --> DeviceFilter["Match connected DeviceSoftware records"]
    DeviceFilter --> Facets["Run title or CVE aggregation"]
    Facets --> Normalize["Normalize sets, names, versions, and counts"]
    Normalize --> Rollup["Return domain rollup"]
    DeviceFilter --> Target["Find distinct machine IDs"]
```

## Persistence Semantics

### Tenant Isolation

All public operations that read inventory include the tenant ID in their MongoDB criteria. This is the primary repository-level isolation boundary for multi-tenant software data.

### Connected-Device Semantics

Aggregation and machine-targeting operations require `machineConnected` to be true. A disconnected device may remain in MongoDB for historical purposes, but it does not contribute to current software inventory or vulnerability exposure.

### Null and Blank Handling

The aggregation code uses explicit null-safe expressions:

- Missing arrays become empty arrays before union operations.
- Null machine IDs and non-string values are excluded from distinct counts.
- Blank names, vendors, and upgrade codes are removed before representative values are selected.
- CVE counts exclude null entries.
- Version counts include only string versions.

These rules keep incomplete agent reports from inflating counts or producing unusable display values.

## Relationships With Adjacent RMM Capabilities

The module is a persistence boundary for several related workflows:

- Software projection and vulnerability projection populate or update the `Software` and `DeviceSoftware` inventory represented here.
- Package matching determines `packageMatch` and `adoptionMatch` state used by manageability and automatic-update filters.
- Policy repositories and package-management services consume title and device rollups when determining update scope.
- API data fetchers can use title, CVE, and machine-ID results to expose inventory and vulnerability views.

Those services are outside the current module's three provided components. This module should remain focused on query composition, aggregation, and conversion to repository result types rather than embedding package-manager or policy business rules.

## Operational Considerations

- Preserve the tenant predicate when adding a query or aggregation stage.
- Preserve `machineConnected: true` for current-inventory and vulnerability operations unless a historical-reporting use case explicitly requires otherwise.
- Keep count and page queries aligned so `Page.getTotalElements()` describes the same result set as the returned content.
- Treat missing match states deliberately. In particular, do not replace not-equal criteria with existence checks without reviewing the behavior for never-matched and pre-matching Homebrew records.
- When adding an aggregated field, update both the MongoDB projection and the domain conversion method so the field is not silently discarded.
- Keep distinct-device calculations based on sets rather than raw record counts to avoid duplicate inventory rows.

## Dependency and Delivery Context

The tenant publishes and assembles multiple OpenFrame services, including API, client, management, gateway, and stream artifacts. The Rmm Software Repositories module itself comes from the pinned OpenFrame OSS Library dependency:

```text
com.openframe.oss:openframe-data-mongo-sync:7.0.11
```

At runtime, the repositories require the tenant's MongoDB deployment and the service configuration that points OpenFrame data access to that deployment. The repository logic does not open connections directly; Spring Data's `MongoTemplate` supplies the database interaction.

## Source Traceability

The implementation documented here is maintained in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. The three source files are linked in the module contents table so changes to query criteria, aggregation stages, or conversion rules can be reviewed against the exact upstream implementation used for this documentation.
