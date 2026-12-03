# Package Search Tests

## Overview

The Package Search Tests module is an end-to-end feature-test slice for the public package catalog used by the Software install form. It verifies the read-only package search and package-details GraphQL behavior exposed through the OpenFrame test service.

The tests run in the `openframe-test` service of OpenFrame OSS Tenant, while the test class itself is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core`. The source file is [PackageSearchTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/PackageSearchTest.java).

Package Search Tests cover:

- Homebrew formula search and details retrieval.
- Homebrew formula-versus-cask type fidelity.
- WinGet search, details retrieval, and version ordering.
- Cursor-based forward pagination.
- The server-side page-size cap.
- `NOT_FOUND` and `VALIDATION_ERROR` behavior.
- Disabled Chocolatey behavior under the current deployment configuration.

The suite is tagged `saas`, `package-search`, and, for each executable case, `feature`.

## Module Position

Within the supplied module tree, Package Search Tests is the child test module under the assignment and package feature tests:

```text
openframe-test-service-core
└── core-feature-tests
    └── assignment-and-package-tests
        └── package-search-tests
            └── PackageSearchTest
```

The class extends `BaseTest` and delegates API operations to `PackageSearchApi`. Response values are represented by package-search DTOs, while GraphQL failures are inspected through `GraphqlError`.

## Architecture Overview

Package Search Tests exercises the boundary between the test client, the GraphQL package-search API, package-manager catalog providers, and the deployment feature flags that enable or disable catalog sources.

```mermaid
flowchart LR
    TestClass["PackageSearchTest"] --> TestApi["PackageSearchApi"]
    TestApi --> GraphQL["Package Search GraphQL API"]
    GraphQL --> Catalog["Package Catalog Providers"]
    Catalog --> Brew["Homebrew"]
    Catalog --> Winget["WinGet CDN"]
    GraphQL --> Errors["GraphQL Error Mapping"]
    GraphQL --> Config["Package Manager Configuration"]
    Config --> Choco["Chocolatey Enabled Flag"]
```

The class does not install software or mutate a package catalog. It validates catalog reads, response shape, pagination metadata, provider-specific fields, and error contracts.

## Core Components

### Package Search Test Class

`PackageSearchTest` is the sole core component in this module. It contains the scenario tests, stable provider constants, test data, and two local assertion helpers.

The class defines these provider and package-type values:

| Constant | Meaning |
| --- | --- |
| `BREW` | Homebrew package manager identifier. |
| `CHOCO` | Chocolatey package manager identifier. |
| `WINGET` | WinGet package manager identifier. |
| `FORMULA` | Homebrew formula package type. |
| `CASK` | Homebrew cask package type. |

The fixture values are chosen to test distinct contracts:

| Fixture | Purpose |
| --- | --- |
| `wget` | Homebrew formula-only lookup and strict wrong-type handling. |
| `wireshark` | Search results containing both a formula and a cask. |
| `7zip.7zip` | WinGet package with multiple published versions. |
| `python` | Broad Homebrew search used for pagination and page-cap assertions. |
| `no-such-package-<run id>` | Per-run unknown identifier that avoids collisions with real catalog entries. |

## API And Data Model Boundary

The test class uses `PackageSearchApi` for four operations:

1. Search packages by manager, search term, page size, and cursor.
2. Read package details by manager, package identifier, and optional package type.
3. Execute a search while capturing GraphQL errors.
4. Execute a details lookup while capturing GraphQL errors.

The successful response types establish the contract under test:

- `PackageSearchConnection` contains nodes, edges, filtered count, and page information.
- `PackageSearchItem` represents a search result and its provider-specific fields.
- `PackageDetails` represents the expanded package record.
- `PackageVersion` represents a published version and optional release timestamp.
- `GraphqlError` exposes error extensions and messages for negative cases.

```mermaid
classDiagram
    class PackageSearchTest
    class PackageSearchApi
    class PackageSearchConnection
    class PackageSearchItem
    class PackageDetails
    class PackageVersion
    class GraphqlError
    PackageSearchTest --> PackageSearchApi : calls
    PackageSearchApi --> PackageSearchConnection : returns
    PackageSearchConnection "1" --> "many" PackageSearchItem : nodes
    PackageSearchApi --> PackageDetails : returns
    PackageDetails "1" --> "many" PackageVersion : versions
    PackageSearchApi --> GraphqlError : captures
```

## Test Scenarios

### Homebrew Search And Formula Details

`testBrewSearchAndDetails` searches Homebrew for `wget` with a page size of 10. It verifies that:

- The search is non-empty.
- `filteredCount` is at least the number of returned nodes.
- Every result identifies itself as a Homebrew package.
- Every result has package type `FORMULA` or `CASK`.
- Every result has a non-blank install command.
- `publisher` is absent from Homebrew search results.
- `iconUrl` is absent from Homebrew search results.
- The exact `wget` result is present and is a formula.
- Its install command is `brew install wget`.
- Homebrew popularity is present and positive.

The test then opens details using the identifier and package type returned by search. It requires the details response to preserve the identifier, manager, name, package type, install command, and popularity. It also verifies that Homebrew returns a non-null empty tag list, exposes only the current version, and leaves `releasedAt` unset.

### Homebrew Package-Type Fidelity

`testBrewPackageTypeIsHonoured` searches for `wireshark`, which is expected to produce both a formula and a cask result. For each type, it verifies that details open exactly the returned identifier and type.

The expected installation commands are provider-specific:

```text
Formula: brew install <package id>
Cask:    brew install --cask <package id>
```

The test also performs the negative lookup using the opposite type. That lookup must return `NOT_FOUND`, demonstrating that the API does not silently substitute a formula for a cask or a cask for a formula.

### WinGet Search And Version Details

`testWingetSearchAndDetails` searches for `7zip.7zip` and verifies the exact identifier is returned. WinGet-specific expectations are deliberately different from Homebrew expectations:

- `publisher` is present.
- `iconUrl` is absent.
- `popularity` is absent.
- `packageType` is absent.
- The install command uses exact identifier matching: `winget install -e --id <package id>`.

The details call must preserve the identifier, manager, publisher, and install command. Its version list must be non-empty, contain no duplicates, and be ordered newest first, with the first version matching the version advertised by search. WinGet release timestamps are not asserted as populated; the test expects `releasedAt` to be null for all returned versions.

### Forward Cursor Pagination

`testForwardPagination` validates that a cursor can be passed from one page to the next:

1. Request the first five Homebrew results for `python`.
2. Assert that the page is full and has a next page.
3. Capture `pageInfo.endCursor` and confirm it is the last edge cursor.
4. Request the next five results using that cursor as `after`.
5. Confirm that the second page has a previous page.
6. Confirm that `filteredCount` is stable across pages.
7. Compare the two pages with a single ten-result request.

Results are compared by the composite key `id/packageType`, not identifier alone. This reflects the schema rule that a name may occur as both a formula and a cask. The comparison detects skipped or repeated results while preserving server ordering.

```mermaid
sequenceDiagram
    participant Test as PackageSearchTest
    participant Api as PackageSearchApi
    participant Service as Package Search Service
    Test->>Api: Search python, page 5, no cursor
    Api->>Service: Execute first page request
    Service-->>Api: Connection with endCursor
    Api-->>Test: First page
    Test->>Api: Search python, page 5, after endCursor
    Api->>Service: Execute cursor request
    Service-->>Api: Connection with next page
    Api-->>Test: Second page
    Test->>Api: Search python, page 10, no cursor
    Api->>Service: Execute comparison request
    Service-->>Api: First ten results
    Api-->>Test: Combined-page comparison
```

### Page-Size Cap

`testPageSizeIsCapped` requests 100 Homebrew results for `python`. The server-side cap is represented by `MAX_PAGE = 39`, described in the test as the service limit after look-ahead behavior. The test verifies that:

- More than 39 results match.
- The response contains exactly 39 edges rather than 100.
- `hasNextPage` remains true.

This protects both the configured upper bound and the continuation contract for large client requests.

### Not-Found And Validation Errors

`testPackageDetailsNotFound` checks distinct invalid-input cases:

| Request | Expected error code |
| --- | --- |
| Unknown Homebrew identifier | `NOT_FOUND` |
| Unknown WinGet identifier | `NOT_FOUND` |
| Homebrew formula requested as a cask | `NOT_FOUND` |
| Blank package identifier | `VALIDATION_ERROR` |

The unknown identifier includes a generated run ID, making the test independent of the current contents of public catalogs. The wrong-type case confirms that `packageType` participates in lookup identity rather than being treated as a display hint.

### Disabled Chocolatey

`testChocolateyDisabled` verifies the current deployment state in which Chocolatey is disabled. It submits both a search and a details request for Chocolatey and expects `VALIDATION_ERROR` in each case.

The search error must also contain the message `package manager CHOCO is currently disabled`. The test comments document the intended maintenance behavior: if Chocolatey becomes enabled, this case should be replaced or extended with positive Chocolatey assertions rather than left as a stale disabled-provider check.

## Provider Field Matrix

The tests encode intentional field differences between package managers:

| Field or behavior | Homebrew | WinGet | Chocolatey in this deployment |
| --- | --- | --- | --- |
| `packageType` | `FORMULA` or `CASK` | Null | Not available because provider is disabled |
| `publisher` | Null | Non-blank | Not available |
| `iconUrl` | Null | Null in these assertions | Not available |
| `popularity` | Present and positive for the formula case | Null | Not available |
| `installCommand` | `brew install` or `brew install --cask` | `winget install -e --id` | Not available |
| `releasedAt` | Null | Null in these assertions | Not available |
| `tags` | Non-null and empty for the tested formula | Non-null | Not available |
| Details version behavior | Current version only | Multiple versions, newest first | Not available |

The matrix is not a universal provider specification. It records only the behavior intentionally pinned by Package Search Tests.

## Error Extraction Helper

The local `codes` helper converts a list of `GraphqlError` objects into the non-null values found at `extensions.code`. Errors without an extension code are filtered out because `graphql-java` can emit code-less `NullValueInNonNullableField` errors. This keeps assertions focused on the application-level codes that the package-search contract controls.

The helper is used for both provider rejection and lookup validation, including the strict Homebrew package-type negative case.

## Runtime Dependencies And Preconditions

Package Search Tests depend on live or externally maintained catalog data:

- Homebrew search data must contain the selected formula and mixed formula/cask term.
- The public WinGet CDN must be reachable and must expose `7zip.7zip` with version history.
- The package-search service must be available through `PackageSearchApi`.
- The deployment must retain the expected provider configuration, especially the disabled Chocolatey flag.
- Pagination ordering and page metadata must be deterministic for the selected search term.

Because the tests are read-only, they do not require package installation privileges on the test runner. They do, however, rely on network availability for external catalog providers, as noted by the source comments.

## Execution And Maintenance Guidance

Use the `saas`, `package-search`, and `feature` tags to select this module in the broader test suite. When changing package-search response contracts, review the provider field matrix and the cursor comparison together; changing only one can leave provider-specific or pagination regressions undetected.

When catalog data changes, prefer replacing fixtures with similarly stable public identifiers rather than weakening assertions. In particular:

- Preserve the formula-only fixture for wrong-type `NOT_FOUND` coverage.
- Preserve a mixed Homebrew search term for formula/cask coverage.
- Preserve a WinGet package with multiple versions for ordering coverage.
- Preserve a broad search term for cursor and page-cap coverage.
- Update the Chocolatey case when deployment configuration changes from disabled to enabled.

## Traceability

The implementation documented here is the `PackageSearchTest` class in the OpenFrame OSS Library's `openframe-test-service-core` module. The source is maintained outside this repository and is executed by this repository's `openframe/services/openframe-test` service, as identified by the supplied component metadata.
