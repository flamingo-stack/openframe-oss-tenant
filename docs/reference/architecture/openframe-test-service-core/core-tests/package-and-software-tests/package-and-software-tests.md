# Package And Software Tests

The Package And Software Tests module is a SaaS-focused end-to-end test suite for package discovery, software inventory, software bundles, and software action history. It is implemented in the upstream `openframe-test-service-core` artifact and executed by this repository's `openframe/services/openframe-test` service.

The module validates the GraphQL-facing behavior exposed by the OpenFrame platform rather than implementation details. Its tests exercise read paths backed by Fleet MDM, package-manager catalog integrations, software-bundle mutation workflows, asynchronous device execution, pagination, sorting, filtering, facet counts, validation errors, and not-found behavior.

## Source Components

All four core test classes are defined in the OpenFrame OSS Library at version `7.0.11`:

- [PackageSearchTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/PackageSearchTest.java)
- [SoftwareActionHistoryTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/SoftwareActionHistoryTest.java)
- [SoftwareBundleTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/SoftwareBundleTest.java)
- [SoftwareInventoryTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/SoftwareInventoryTest.java)

## Responsibilities

The module verifies four related areas:

1. **Package Search** — Searches Homebrew and Winget catalogs, opens package details, checks manager-specific fields and install commands, verifies strict Homebrew package types, tests cursor pagination, enforces the server page cap, and confirms disabled Chocolatey behavior.
2. **Software Bundles** — Creates and edits pending bundles, assigns devices individually or by filter, validates submission rules, submits a real immediate installation, observes completion, and confirms submitted bundles are immutable history.
3. **Software Action History** — Lists completed package actions, reads an individual action, drills into per-device execution results, applies status/customer/search filters, validates facets, and checks empty-result behavior.
4. **Software Inventory** — Reads fleet-wide and device-scoped software and vulnerability data, validates source/severity/version facets, checks sorting and search behavior, and verifies CVE relationships.

## Architecture Overview

The tests use API facade classes and DTOs supplied by `openframe-test-service-core`. They run against the deployed SaaS GraphQL API, with Fleet MDM and public package catalogs providing external data. The bundle path additionally reaches an enrolled Windows device and verifies the resulting installation over SSH.

```mermaid
flowchart LR
    TestRunner["OpenFrame Test Service"] --> TestClasses["Package And Software Test Classes"]
    TestClasses --> ApiFacades["GraphQL API Facades"]
    ApiFacades --> GraphQL["OpenFrame GraphQL API"]
    GraphQL --> Fleet["Fleet MDM Software Data"]
    GraphQL --> Catalogs["Homebrew and Winget Catalogs"]
    GraphQL --> Actions["Software Action and Bundle Services"]
    Actions --> Agent["Enrolled Device Agent"]
    Agent --> Windows["Windows Test Device"]
    TestClasses --> SSH["SSH Verification"]
    SSH --> Windows
```

## Test Execution Characteristics

The classes use JUnit 5 and AssertJ. Common tags identify the expected environment and test purpose:

- `saas` marks tests that require a deployed SaaS tenant.
- `feature` marks individual behavior checks.
- `needs-device` marks tests that require an enrolled device.
- `package-search`, `software-bundles`, `software-actions`, and `software-inventory` identify the functional area.
- `post-mingo` marks action-history checks that are intended to run after the software-bundle installation flow.

Several classes use `@TestMethodOrder(OrderAnnotation.class)` because later assertions consume identifiers or records produced by earlier tests. These dependencies are deliberate within a class: assumptions skip dependent tests when setup or an earlier prerequisite is unavailable.

## Package Search

`PackageSearchTest` validates the public package catalog used by the software-install form. It calls `PackageSearchApi` and models results with package-search DTOs such as `PackageSearchConnection`, `PackageSearchItem`, `PackageDetails`, and `PackageVersion`.

### Homebrew Search And Details

The Homebrew scenarios use `wget` as a formula-only package and `wireshark` as a search term expected to return both a formula and a cask. They verify that:

- Search results identify Homebrew packages and expose either `FORMULA` or `CASK` as the package type.
- Each result has a non-empty install command.
- Formula installation uses `brew install <id>`.
- Cask installation uses `brew install --cask <id>`.
- Homebrew popularity is available, while publisher and icon URL remain absent.
- Details preserve the exact identifier and package type returned by search.
- A formula-only identifier requested as a cask returns `NOT_FOUND` rather than silently opening the formula.
- Homebrew details expose the current version and no release timestamp.

The strict type assertions protect the caller from accidentally installing a package from the wrong Homebrew namespace.

### Winget Search And Details

The Winget scenario opens `7zip.7zip` through the public Winget CDN. It verifies that search and details agree on the identifier, publisher, version, and exact install command:

```text
winget install -e --id <package-id>
```

Winget-specific expectations are also pinned: publisher is populated, while Homebrew package type, catalog popularity, and Chocolatey-style icon data are absent. Versions are unique and ordered newest first.

### Pagination, Limits, And Errors

The search tests pass the first connection's `pageInfo.endCursor` as the next request's `after` cursor. They compare the concatenated first and second pages with a larger unpaged result, using the compound key `(id, packageType)` so a formula and cask with the same display name remain distinct.

The suite also verifies:

- `filteredCount` is independent of page size.
- A requested page size of `100` is clamped to the server cap of `39`.
- Unknown identifiers return `NOT_FOUND`.
- Blank identifiers return `VALIDATION_ERROR`.
- Chocolatey search and details return `VALIDATION_ERROR` while the deployment feature flag remains disabled, and the error message names the disabled manager.

## Software Bundles

`SoftwareBundleTest` exercises the complete bundle lifecycle through `SoftwareBundleApi`, `DeviceApi`, and `SoftwareActionApi`. It targets the enrolled Windows device `vm115982` when that device is available, preferring an online record over stale copies.

### Draft Lifecycle

The draft flow creates an empty bundle and verifies its initial state:

- Status is `PENDING`.
- No devices or packages are assigned.
- Action, mode, completion time, schedule, and execution identifiers are unset.
- Creator and creation timestamps are recorded.
- The bundle can be fetched by its Relay global identifier.

The test then assigns and removes devices both individually and through filter-plus-search operations. Repeated assignments are idempotent, and the available-device picker reports whether each edge is assigned. A no-op search does not remove existing assignments, while an unfiltered remove-all clears the draft.

### Submission Validation

Before a package is dispatched, the suite checks that invalid requests are rejected without mutating the draft:

- A bundle with no devices returns `BAD_REQUEST` and explains that no devices are assigned.
- An empty package list returns `VALIDATION_ERROR`.
- A Brew package without `brewPackageType` returns `BAD_REQUEST`.
- An unknown bundle identifier returns `NOT_FOUND`.
- A rejected submission leaves the bundle `PENDING`, with no action, packages, or completion timestamp.

### Immediate Installation And Cleanup

The successful path submits a Winget installation in `NOW` mode. Preconditions ensure that the target device is online, its package manager is usable, the test machine is configured for SSH, and the target program is not already installed.

The response is checked for a completed bundle, the requested action, package metadata, one target device, one execution identifier, and no schedule. `FleetWait` then polls software action history until the execution is `COMPLETED` or `FAILED`. The test confirms that the action row references the bundle execution, package, engine, and target count, and uses SSH to verify that the Windows program is installed.

The final ordered test uninstalls the program over SSH. `@AfterAll` cleanup also attempts to delete leftover drafts and removes the program if a failed run left it installed. Submitted bundles are intentionally retained as history: resubmission is a no-op, reassignment is rejected, and deletion returns `false`.

```mermaid
flowchart TD
    Create["Create PENDING bundle"] --> Assign["Assign devices"]
    Assign --> Validate["Validate packages and targets"]
    Validate -->|"invalid"| Pending["Remain PENDING"]
    Validate -->|"valid"| Submit["Submit NOW action"]
    Submit --> Dispatch["Dispatch to device agent"]
    Dispatch --> Finished["Record COMPLETED or FAILED action"]
    Finished --> Verify["Verify device and action history"]
    Verify --> Cleanup["Uninstall test package and clean drafts"]
```

## Software Action History

`SoftwareActionHistoryTest` reads the action records produced by a completed software-bundle installation. It uses `SoftwareActionApi` and software-action DTOs for runs, devices, filters, and facet options.

### Action List And Detail

The primary filter selects completed Winget installs. Results must be newest first and contain identifiers, execution identifiers, package names, dispatch timestamps, and valid response counts. A bundle-created immediate action has no schedule identifier or scheduled timestamp.

The test reads the selected action by ID and compares it recursively with the listed row. It then retrieves target-device executions and verifies:

- Each row has a machine ID and hostname.
- Status is one of `SCHEDULED`, `IN_PROGRESS`, `COMPLETED`, or `FAILED`.
- Completed devices have exit code `0`, dispatch timestamps, and finish timestamps.
- Status filtering returns only matching devices.
- Hostname matching is case-insensitive.
- Machine ID and organization filters identify the expected device.
- A search or organization identifier with no match returns an empty list.

### Facets And Empty Results

Action facets expose counts by status, action, and engine. The test checks that facet values are schema values, labels match values, and counts reconcile with `filteredCount` under both restricted and unfiltered queries.

A generated no-match token validates the empty state: list count is zero, pagination has neither next nor previous pages, facets are empty, unknown action lookup returns `null`, and unknown action execution lookup returns no devices.

## Software Inventory And Vulnerabilities

`SoftwareInventoryTest` validates read-only Fleet MDM projections through `SoftwareInventoryApi`. It covers both fleet-wide records and device-scoped records for `vm115982`.

### Fleet Software

The fleet software list must contain installed titles with unique identifiers, non-empty names, supported sources (`WINGET`, `CHOCOLATEY`, `BREW`, or `UNMANAGED`), and positive device counts. Titles with vulnerability summaries must have positive CVE counts.

The suite verifies cursor pagination, case-insensitive name sorting, device-count sorting, CVE-count sorting, minimum-severity filtering, and an explicit `BAD_REQUEST` for an unknown sort field. The software detail query must reproduce the listed title and return `null` for an unknown ID.

### Software On Devices

For a selected vulnerable title, the device tab validates per-device version and status. Each row contains a device, installed version, and either `UP_TO_DATE` or `OUTDATED` status. Status facets must reconcile exactly with the returned rows, and hostname search must operate within the selected title.

The test also checks the relationship between `software.devicesCount` and the distinct devices returned by the device tab, ensuring the count is not merely a duplicate or page count.

### Vulnerabilities

The vulnerability scenarios cover:

- CVEs attached to an individual software title.
- Fleet-wide CVE listing and severity facets.
- CVE detail with affected software and affected devices.
- Device-scoped CVEs and affected software.
- Severity and discovery-time sorting.
- CVE search and minimum-severity filtering.
- Empty results for unknown CVEs.
- `NOT_FOUND` for all device-scoped reads using an unknown machine ID.

List rows intentionally leave detail-only fields such as description, resolved version, and affected software unset. Detail queries populate the relationships. The tests also ensure that a device's CVE set corresponds exactly to the vulnerable software installed on that device, while `devicesCount` remains fleet-wide where the API contract specifies it.

## Data And Dependency Flow

```mermaid
flowchart LR
    PackageCatalog["Package Catalog"] --> PackageApi["Package Search API"]
    PackageApi --> PackageTests["Package Search Assertions"]
    DeviceData["Fleet MDM Device and Software Data"] --> InventoryApi["Software Inventory API"]
    InventoryApi --> InventoryTests["Inventory and Vulnerability Assertions"]
    BundleApi["Software Bundle API"] --> ActionApi["Software Action API"]
    BundleApi --> BundleTests["Bundle Assertions"]
    ActionApi --> ActionTests["Action History Assertions"]
    BundleTests --> Agent["Device Agent"]
    Agent --> SSH["SSH Verification"]
```

## Environment Requirements

The module has two classes of requirements:

- **Read-only catalog and inventory tests:** a reachable SaaS GraphQL deployment, populated Fleet MDM data, and public Homebrew or Winget catalog availability where required.
- **Device and mutation tests:** an enrolled Windows device named `vm115982`, an online and usable package manager, a configured SSH target, and permission to dispatch and later remove the test package.

The tests use JUnit assumptions rather than treating unavailable infrastructure as a product assertion. This keeps failures meaningful: a missing device or unavailable external catalog causes dependent cases to be skipped, while contract violations such as incorrect error codes, pagination, sorting, or state transitions fail explicitly.

## Maintenance Notes

When changing package-manager behavior, preserve manager-specific field expectations and install-command semantics. When changing bundle state transitions, update both mutation assertions and the downstream action-history expectations. Changes to pagination or facet implementations should be reviewed across package search, software inventory, and action history because each area asserts cursor behavior or count reconciliation.

The source classes belong to the OpenFrame OSS Library artifact consumed by this repository. The repository's published Maven test artifact is `com.openframe:openframe-test:1.0.0-SNAPSHOT`, while the upstream test implementation is pinned through `com.openframe.oss:openframe-test-service-core:7.0.11`.
