# Miscellaneous Core Feature Tests

## Purpose

The Miscellaneous Core Feature Tests module groups end-to-end tests for cross-cutting tenant capabilities that do not belong to a single device, software, ticket, or automation domain. It verifies API-key lifecycle behavior, organization management, and owner registration in the OpenFrame test service.

The tests are implemented in the upstream OpenFrame OSS Library and executed by this repository's `openframe-test` service. The pinned upstream library version is `7.0.11`, as supplied by the repository ecosystem metadata.

## Scope

The module contains four test classes:

- **API Keys** — creates, reads, edits, disables, re-enables, regenerates, and deletes a user-scoped API key.
- **Organizations** — exercises organization creation, listing, retrieval, update, archiving, activity sorting and filtering, archive eligibility, and global-ID lookup.
- **Owner Registration** — registers a new owner, authenticates the owner, and verifies default-organization creation.
- **Owner Registration Negative** — verifies that closed registration and duplicate-email registration are rejected.

Detailed child documentation is organized by capability:

- [API Key Tests](api_keys_tests.md)
- [Organization Tests](organization_tests.md)
- [Owner Registration Tests](owner_registration_tests.md)
- [Negative Registration Tests](negative_registration_tests.md)

## Architecture Overview

The tests use a layered harness. JUnit test classes define ordered scenarios and assertions. API clients perform HTTP or GraphQL operations, generators create deterministic or randomized request data, and shared context objects pass tenant and organization fixtures to later pipeline phases.

```mermaid
flowchart LR
    Runner["OpenFrame Test Runner"] --> Suites["Miscellaneous Core Feature Tests"]
    Suites --> ApiKeys["API Key Tests"]
    Suites --> Organizations["Organization Tests"]
    Suites --> Registration["Owner Registration Tests"]
    Suites --> Negative["Negative Registration Tests"]
    ApiKeys --> ApiClient["API Client Layer"]
    Organizations --> ApiClient
    Registration --> ApiClient
    Negative --> ApiClient
    ApiClient --> Services["OpenFrame API and Registration Services"]
    Registration --> Context["Pipeline Context"]
    Organizations --> Context
    Services --> Tenant["Tenant Data and Authentication"]
```

## Test Execution Model

The classes extend the shared `BaseTest` harness from the upstream test service. JUnit ordering is used where a later case depends on state established by an earlier case:

1. `OwnerRegistrationTest` initializes randomized environment and user configuration, registers the owner, logs in, and checks the default organization.
2. `OrganizationsTest` creates and exercises organization records. During a pipeline run it publishes the created organization and registration secret through `PipelineContext` so later device-oriented phases can target the same tenant.
3. `ApiKeysTest` walks one API key through its complete lifecycle. It keeps the generated key identifier in static state and performs cleanup after the suite if the ordered deletion case is not reached.
4. `OwnerRegistrationNegativeTest` runs rejection scenarios against closed registration and an already-registered email.

The order is significant within each ordered class. The test suite uses assumptions for dependent API-key cases, allowing a useful diagnostic when an earlier setup case fails rather than masking the original failure.

## Capability Coverage

| Capability | Primary assertions | Important state or fixture behavior |
|---|---|---|
| API-key lifecycle | Identifiers, metadata, enabled state, expiry, secret rotation, deletion | The secret is checked only at creation or regeneration; cleanup is attempted in `@AfterAll`. |
| Organization management | CRUD-like behavior, archive state, activity ordering, inclusive activity filtering, global-ID lookup | Pipeline-created organizations are published only when a later phase consumes them. |
| Owner registration | Registration response, login, authentication state, default organization | Random environment and user configuration are initialized before the suite. |
| Registration rejection | Error status for closed registration and duplicate email | Existing owner data is read to build the duplicate-email case. |

## State and Isolation Considerations

The API-key suite creates a uniquely named key using a generated run identifier and operates only on that key. Regeneration replaces the identifier and invalidates the old identifier, so the test updates its cleanup target after rotation.

The organization suite uses generated organization requests and explicitly archives records created for eligibility checks. Its pipeline-aware behavior prevents a standalone run from narrowing later device lookups to an empty organization.

The registration suite publishes tenant information only after successful registration. This avoids sending later pipeline phases toward a tenant whose setup failed.

## Dependencies and Provenance

The test classes come from the `com.openframe.oss:openframe-test-service-core` artifact in the OpenFrame OSS Library. The source files are:

- [ApiKeysTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ApiKeysTest.java)
- [OrganizationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OrganizationsTest.java)
- [OwnerRegistrationTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationTest.java)
- [OwnerRegistrationNegativeTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java)

The repository consumes the upstream library at version `7.0.11`. Runtime endpoints, authentication behavior, DTO contracts, and persistence semantics are supplied by the API client and service layers used by the test harness.

## Diagnostic Guidance

When a dependent API-key test is skipped, inspect the first failed ordered case, especially creation. When organization assertions fail, check whether the selected organization is the pipeline fixture, whether archived organizations are filtered as expected, and whether activity timestamps are available. For registration failures, verify environment configuration, registration openness, user uniqueness, and authentication cookies before investigating downstream organization assertions.
