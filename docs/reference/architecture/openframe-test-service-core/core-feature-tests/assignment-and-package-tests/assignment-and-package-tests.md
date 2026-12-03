# Assignment And Package Tests

## Overview

The Assignment And Package Tests module is an end-to-end test slice of the OpenFrame test service. It validates two read and write surfaces exposed through the tenant deployment:

- item assignments, including creation, listing, filtering, pagination, counting, and removal of links between knowledge articles and supported targets;
- public package-catalog search, including manager-specific result fields, package details, version ordering, pagination, validation failures, and disabled-manager behavior.

The executable implementations are supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact at version `7.0.11` and run by this repository's `openframe/services/openframe-test` service. The module contains two JUnit 5 test classes and uses the shared test-service APIs, DTOs, fixtures, GraphQL relay identifiers, and base test lifecycle.

## Module Boundaries

The module is intentionally API-facing rather than implementation-facing. It does not create assignment or package-search repositories. Instead, it drives the deployed GraphQL/API contract and verifies the observable behavior returned by the service.

| Test area | Core component | Primary responsibility |
| --- | --- | --- |
| Assignments | `AssignmentsTest::AssignmentsTest` | Exercises the complete lifecycle of article assignments to tickets, articles, and an optional Windows device. |
| Package search | `PackageSearchTest::PackageSearchTest` | Exercises Homebrew and winget search/details behavior, pagination, limits, errors, and Chocolatey feature gating. |

The source files are maintained in the upstream library:

- [AssignmentsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AssignmentsTest.java)
- [PackageSearchTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/PackageSearchTest.java)

## Architecture Overview

```mermaid
flowchart LR
    Runner["JUnit 5 test runner"] --> Assignments["AssignmentsTest"]
    Runner --> Packages["PackageSearchTest"]
    Assignments --> Shared["Shared test APIs and DTOs"]
    Packages --> Shared
    Shared --> GraphQL["OpenFrame GraphQL and service endpoints"]
    GraphQL --> Tenant["OpenFrame tenant deployment"]
    Tenant --> Data["Knowledge base, tickets, devices, and package providers"]
```

`AssignmentsTest` is stateful within one test class because ordered tests build on fixtures created in `@BeforeAll`. `PackageSearchTest` is read-only and each test independently queries the package-search surface. Both classes are tagged for the SaaS test suite, while feature-specific and negative cases receive additional tags.

## Test Execution Model

```mermaid
flowchart TD
    Start["Start test class"] --> Fixtures["Create fixtures or select external catalog data"]
    Fixtures --> Exercise["Call shared test API"]
    Exercise --> Assert["Assert response data and contract behavior"]
    Assert --> Continue["Run next ordered or independent case"]
    Continue --> Cleanup["Cleanup created state when applicable"]
    Cleanup --> Finish["Finish"]
```

### Assignment Lifecycle

The assignment suite creates a folder and three draft knowledge articles, creates a ticket, resolves ticket status identifiers, and attempts to locate the QA Windows machine `vm115982`. It then performs the following contract checks:

1. A new article returns no assignment counts and an empty ticket connection.
2. A ticket can be assigned to an article and resolves as a `Ticket` target with relay identity, title, number, and lifecycle metadata.
3. Two knowledge articles can be assigned independently, each receiving a distinct assignment identifier.
4. A matching Windows device can be assigned when the QA device is available; the case is skipped otherwise.
5. Assignments can be listed by target type, with empty organization results proving type isolation.
6. Assignment search, ascending and descending sort, cursor pagination, filtered counts, and page navigation behave consistently.
7. Per-type counts match each type-specific connection's `filteredCount`.
8. A ticket can be removed, repeated removal is idempotent, and all articles of a target type can be removed at once.
9. Removing an assignment does not delete the target article.

The class tracks assignments created during the run. `@AfterAll` removes any surviving links, deletes the fixture folder using the raw cleanup mutation, and transitions the fixture ticket through resolved and archived states. This cleanup is designed to recover from a failed intermediate assertion.

### Package Search Lifecycle

The package-search suite is read-only against external or deployment-provided catalogs. It verifies:

- Homebrew formula and cask results preserve `packageType`, produce the correct install command, and expose manager-specific optional fields;
- Homebrew details honor the exact `(package id, package type)` pair rather than silently opening the other type;
- winget results and details expose publisher information, omit Homebrew-only fields, and return unique versions newest first;
- cursor pagination returns consecutive, non-repeated results and preserves the overall filtered count;
- requests larger than the server cap are clamped to 39 rows while still reporting more results;
- unknown identifiers and invalid package types return `NOT_FOUND`, while blank identifiers return `VALIDATION_ERROR`;
- Chocolatey search and details are rejected with `VALIDATION_ERROR` while the manager remains disabled by configuration.

## Contract Invariants

### Assignment Invariants

- Assignment identifiers decode with the `ItemAssignment` relay type.
- The stored item type and target type are preserved on mutation and query.
- Target polymorphism resolves to `Ticket`, `KnowledgeBaseItem`, or `Machine` as appropriate.
- Display names are derived from target-specific fields: ticket number and title, article name, or device hostname.
- Counts contain only target types with assignments, and each count equals the corresponding filtered connection size.
- Unassignment is safe to repeat and does not remove the target entity.

### Package Invariants

- Search results carry only the fields supported by their package manager; absent fields are asserted as null rather than ignored.
- Homebrew install commands distinguish formulas from casks.
- Details requests are strict about package type and return `NOT_FOUND` for a mismatched Homebrew type.
- `filteredCount` is independent of page size, while `pageInfo` describes cursor navigation.
- The package service enforces a maximum page size of 39 in the tested deployment.
- Disabled Chocolatey access is reported as a validation failure with an explanatory message.

## Dependencies and Runtime Assumptions

The tests rely on the following shared facilities from `openframe-test-service-core`:

- `BaseTest` for common test configuration and service access;
- `AssignmentApi`, `PackageSearchApi`, `KnowledgeBaseApi`, `TicketApi`, and `DeviceApi` for contract calls;
- assignment, package-search, ticket, device, and GraphQL error DTOs for typed assertions;
- `RelayIds` for converting and inspecting global identifiers;
- `RunId` for collision-resistant fixture names;
- AssertJ for fluent assertions and JUnit assumptions for environment-dependent skips.

The package cases also depend on public catalog availability. Winget details require access to Microsoft's public CDN. Homebrew data must contain the stable fixture names used by the tests. Chocolatey behavior depends on the deployment keeping its feature flag disabled.

## Test Organization

The upstream classes are grouped with the `saas` tag. Assignment cases additionally use `feature`, `read`, and `negative` tags; package-search cases use `package-search`, `feature`, and the base `saas` tag. The assignment class uses `@Order` because later assertions depend on earlier mutations. Package-search tests have no ordering requirement.

## Child Documentation

Detailed behavior is split into the following generated documents:

- [Assignment Tests](assignment-tests.md) — ordered end-to-end coverage for assignment creation, querying, pagination, counting, idempotent removal, and cleanup.
- [Package Search Tests](package-search-tests.md) — read-only coverage for Homebrew and winget catalogs, pagination, provider-specific fields, validation errors, and disabled Chocolatey behavior.

## Maintenance Notes

When changing these tests, preserve the distinction between deployment behavior and test-fixture behavior. Assignment cleanup should remain resilient to partial failures, and package assertions should continue to encode documented manager-specific field gaps rather than weakening them with broad null-tolerant assertions. If a catalog changes, update stable fixture identifiers only after confirming the corresponding API contract and provider behavior.

For deployment configuration and service wiring, refer to the platform documentation and the repository manifests rather than inferring routes from these tests.
