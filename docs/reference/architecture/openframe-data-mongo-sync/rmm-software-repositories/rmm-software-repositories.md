# Rmm Software Repositories

## Purpose

The Rmm Software Repositories module provides the MongoDB persistence and aggregation boundary for remote monitoring and management software data. It is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module has two complementary responsibilities:

- Search software-title documents using tenant, vulnerability, operating-system source, installer source, manageability, and automatic-update filters.
- Aggregate device-level software observations into software-title and CVE rollups that can be used by RMM views, vulnerability workflows, and device targeting.

The implementation is repository-focused: it translates domain queries into Spring Data MongoDB queries and aggregation pipelines, while returning domain rollup types rather than exposing raw MongoDB documents to callers.

## Module Contents

| Component | Responsibility |
| --- | --- |
| `CustomSoftwareRepository` | Declares the paginated software-title search contract. |
| `CustomSoftwareRepositoryImpl` | Builds dynamic MongoDB criteria, counts matching titles, and returns a `Page<Software>`. |
| `DeviceSoftwareAggregationRepositoryImpl` | Computes title and CVE rollups and retrieves affected device identifiers from `DeviceSoftware` observations. |

The source implementation is maintained in the OpenFrame OSS Library:

- [`CustomSoftwareRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/CustomSoftwareRepository.java)
- [`CustomSoftwareRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/CustomSoftwareRepositoryImpl.java)
- [`DeviceSoftwareAggregationRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/software/DeviceSoftwareAggregationRepositoryImpl.java)

## Architecture Overview

The repository separates title-level search from device-observation aggregation. Both paths are tenant-scoped and use `MongoTemplate`, allowing the implementation to express conditions and aggregation stages that are more specific than a derived Spring Data method name.

```mermaid
flowchart LR
    Caller["RMM service or API caller"] --> Search["Custom software title search"]
    Caller --> Rollup["Software and CVE rollups"]
    Search --> Criteria["Tenant and filter criteria"]
    Criteria --> SoftwareCollection[("Software collection")]
    Rollup --> Pipeline["MongoDB aggregation pipeline"]
    Pipeline --> DeviceCollection[("DeviceSoftware collection")]
    SoftwareCollection --> Page["Page of software titles"]
    DeviceCollection --> TitleRollup["SoftwareTitleRollup"]
    DeviceCollection --> CveRollup["CveRollup"]
    DeviceCollection --> DeviceIds["Distinct machine IDs"]
```

## Search Responsibilities

### Search Contract

`CustomSoftwareRepository` exposes one operation:

```java
Page<Software> findTitles(SoftwareTitleQuery titles, Pageable pageable);
```

The contract accepts a `SoftwareTitleQuery` and a Spring `Pageable`. The result contains matching `Software` title documents, the requested page metadata, and the total number of matching documents.

### Base Constraints

Every title search begins with two mandatory constraints:

1. The document belongs to the requested tenant through `tenantId`.
2. The title is present on at least one device through `devicesCount > 0`.

Optional name filtering uses a quoted regular expression against `nameLower`. Quoting the supplied value prevents the search text from being interpreted as an arbitrary regular-expression expression.

When `vulnerableOnly` is enabled, the query additionally requires `cveCount > 0`.

### Manageability Filtering

The `manageable` filter is resolved using both inventory source and package-match state:

- A managed title comes from one of the requested manager sources or has `packageMatch.state = MATCHED`.
- An unmanaged title is absent from the requested manager sources and does not have a matched package state.

The unmanaged branch deliberately uses a non-equality match for package state. This includes titles that have never been examined by a matcher, rather than treating only an explicit `UNMATCHED` state as unmanaged.

### Source Filtering

The implementation can narrow results by two distinct source concepts:

- `osSources` matches the document's operating-system source directly.
- `installerSources` creates an OR expression that can include directly installed sources, matched Winget packages, and unmanaged titles, depending on the query flags.

A matched installer-source result is specifically constrained to `packageMatch.state = MATCHED` and `packageMatch.manager = WINGET`. This prevents an unrelated package manager match from being included in a Winget-oriented filter.

### Automatic-Update Status Filtering

Automatic-update status is derived from policy membership and package/adoption matching. The implementation supports four states:

- **ON**: the title is in the set of policy title IDs enabled for automatic updates.
- **OFF**: the title has a policy but is not enabled, or it has no policy and is already matched or is a Homebrew title that is not explicitly in a no-package state.
- **NO_PACKAGE**: the title has no policy, has no package match, and is not adoptable by the configured adoption managers.
- **NEEDS_ADOPTION**: the title has no policy, is not package-matched, and has an adoption match handled by one of the configured adoption managers.

Homebrew titles receive special treatment. A title projected before Homebrew matching may not yet have a package-match state, so the OFF predicate keeps it disabled until a later synchronization supplies matching information.

### Pagination Behavior

`CustomSoftwareRepositoryImpl` executes the query in two forms:

1. A count query calculates the total number of matching `Software` documents.
2. The same criteria are applied to a query with the supplied `Pageable` before fetching page content.

The result is assembled as `PageImpl`, preserving page size, page number, sort, content, and total count.

## Device Software Aggregations

`DeviceSoftwareAggregationRepositoryImpl` reads connected device observations from the `DeviceSoftware` collection. Aggregations consistently scope records by `tenantId` and, where appropriate, require `machineConnected = true` so disconnected inventory does not affect current software or vulnerability results.

### Software-Title Rollup

`rollUpTitle(String tenantId, Long softwareTitleId)` returns an optional `SoftwareTitleRollup` for a title. Its pipeline:

1. Matches the tenant, title ID, and connected machines.
2. Sorts by `machineId` to make first-value selection deterministic for the grouped input.
3. Runs a facet with a summary branch and a version-count branch.
4. Maps the resulting MongoDB document into a domain rollup.

The summary collects or derives:

- Number of devices reporting the title.
- A displayable title name selected from non-blank names.
- Source, vendor, and upgrade code.
- Distinct versions.
- Vulnerability count based on distinct non-null CVEs.
- ARP keys, package-family names, installer types, Winget IDs, bundle identifier, and application file names.
- Whether the title is a top-level application.
- Whether the system-component flag was consistently reported as true across observations.
- Device counts grouped by installed version.

The aggregation uses set-union reduction to flatten arrays collected from multiple observations. Blank strings are removed before collection, and null values are excluded from distinct result lists.

If no connected observation matches, the method returns `Optional.empty()` rather than a rollup containing zero-valued fields.

### CVE Rollup

`rollUpCve(String tenantId, String cveId)` finds connected observations containing a specific vulnerability identifier. It groups observations first by software title, then produces a global rollup containing:

- The total number of distinct affected devices.
- A title entry for each affected software title.
- Each title's ID, representative name, source, representative installed version, and affected-device count.

The two-level grouping retains both per-title impact and the overall device impact. Device sets are unioned before the global distinct count is calculated, preventing a device with multiple affected titles from being counted more than once in the total.

If no matching observation exists, the method returns `Optional.empty()`.

### Affected Device Queries

The repository also provides targeted device lookups:

- `machineIdsWithCve` returns distinct connected machine IDs reporting a CVE.
- `machineIdsByTitleWithCve` returns a map from software-title ID to distinct machine IDs for a CVE.
- `machineIdsWithTitle` returns distinct connected machine IDs reporting a software title.

Null machine identifiers are filtered from all returned collections. The title-to-machine mapping also ignores aggregation rows whose grouped title ID is not numeric.

## Data Flow

```mermaid
flowchart TD
    Request["Tenant-scoped RMM request"] --> Decision{"Search or aggregate?"}
    Decision -->|"Search"| Query["Build MongoDB Criteria"]
    Query --> Count["Count matching Software documents"]
    Query --> Fetch["Fetch requested page"]
    Count --> PageResult["Return Page of Software"]
    Fetch --> PageResult
    Decision -->|"Title rollup"| TitleMatch["Match connected DeviceSoftware rows"]
    TitleMatch --> TitleFacet["Facet summary and version counts"]
    TitleFacet --> TitleResult["Return SoftwareTitleRollup"]
    Decision -->|"CVE rollup"| CveMatch["Match connected rows with CVE"]
    CveMatch --> CveGroup["Group by title and union machine sets"]
    CveGroup --> CveResult["Return CveRollup"]
    Decision -->|"Device lookup"| Distinct["Distinct machine IDs"]
    Distinct --> IdResult["Return device identifiers"]
```

## Consistency And Edge Cases

### Tenant Isolation

Tenant ID is part of every title search and device aggregation predicate. This is the primary repository-level boundary preventing software inventory from being combined across tenants.

### Connected-Machine Semantics

Rollups and device lookups use `machineConnected = true`. Historical observations from disconnected machines therefore do not inflate current inventory counts, vulnerability counts, or affected-device lists.

### Null And Blank Values

The aggregation deliberately distinguishes absent, null, and blank values:

- Blank names and strings are removed before representative values or arrays are produced.
- Null array members are excluded from vulnerability and metadata sets.
- Missing machine IDs are filtered from device results.
- Missing aggregation summaries produce empty optionals rather than synthetic records.

### Representative Values

For fields such as source, vendor, upgrade code, and installed version, the pipeline selects a representative value from the grouped observations. The surrounding aggregation still preserves multi-valued fields such as versions, package families, and application file names as distinct collections.

### System-Component Derivation

The `systemComponent` result is true only when at least one observation reports the field as a Boolean and every such reported value is true. If the field is absent from all observations, the result is false; mixed true and false observations also produce false.

## Dependencies And Runtime Placement

The module is implemented in Java with Spring Data MongoDB and MongoDB aggregation documents. Its primary runtime dependency is `com.openframe.oss:openframe-data-mongo-sync:7.0.11`, published by OpenFrame OSS Library. The implementation also relies on shared OpenFrame domain documents and value types, including `Software`, `DeviceSoftware`, package-manager enums, package-match states, and rollup types.

Within OpenFrame OSS Tenant, the repository is part of the service data-access layer. Higher-level RMM APIs and services can use the repository contracts without constructing MongoDB criteria or aggregation stages themselves.

## Operational Considerations

- Ensure MongoDB indexes support tenant, title, connectivity, vulnerability, and machine fields used by the predicates.
- Treat title and CVE rollups as current connected-device views rather than complete historical audit records.
- Preserve the query flags that distinguish managed, unmanaged, matched, and adoptable software; collapsing them changes automatic-update semantics.
- Keep pagination applied after the count query so total counts remain independent of page size and offset.
- When changing aggregation fields, update both the MongoDB projection and the corresponding rollup conversion logic.

## Summary

Rmm Software Repositories provides the persistence primitives for software inventory and vulnerability workflows. `CustomSoftwareRepositoryImpl` offers precise, paginated title filtering, while `DeviceSoftwareAggregationRepositoryImpl` converts connected device observations into title-level, CVE-level, and device-targeting views. Together, the components centralize tenant-safe MongoDB access and preserve the package matching, adoption, automatic-update, and vulnerability semantics required by the RMM domain.
