# External Api Tests

## Purpose

The External Api Tests module is the end-to-end contract suite for the External API exposed under `/external-api/**` and exercised through the `/api/v1/**` resource paths. It runs from the repository's `openframe-test` service and consumes the shared `com.openframe.oss:openframe-test-service-core` library at version `7.0.11`.

The suite verifies the API-key boundary, resource behavior, pagination, validation, filtering, lifecycle transitions, and cleanup behavior against a shared QA tenant. Its test classes are implemented in the OpenFrame OSS Library and are assembled and run by this repository.

The source files documented here are:

- [ExternalApiBaseTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalApiBaseTest.java)
- [ExternalApiAuthTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalApiAuthTest.java)
- [ExternalCustomersTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalCustomersTest.java)
- [ExternalDevicesTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalDevicesTest.java)
- [ExternalKnowledgeBaseTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalKnowledgeBaseTest.java)
- [ExternalLogsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalLogsTest.java)
- [ExternalPaginationTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalPaginationTest.java)
- [ExternalTicketsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalTicketsTest.java)
- [ExternalToolsTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalToolsTest.java)

## Architecture Overview

The module is a consumer-side integration suite rather than an API implementation. Test classes call typed client helpers, deserialize response DTOs, and assert observable HTTP behavior. The gateway supplies authentication and identity headers before the API controllers process each request.

```mermaid
flowchart LR
    Runner["OpenFrame Test Service"] --> Suite["External Api Tests"]
    Suite --> Base["External Api Base Test"]
    Base --> Key["External API Key Configuration"]
    Base --> Clients["External API Client Helpers"]
    Clients --> Gateway["OpenFrame Gateway"]
    Gateway --> Resources["External API Resources"]
    Resources --> Mongo["Mongo-backed Resources"]
    Resources --> Pinot["Pinot-backed Logs"]
    Suite --> Cleanup["Ordered Teardown"]
    Cleanup --> Resources
```

The implementation is supplied by `com.openframe.oss:openframe-test-service-core`. This repository's `openframe-test` service provides the runtime in which the library tests execute; the test source itself remains in the library repository.

## Test Classes and Responsibilities

### External Api Base Test

`ExternalApiBaseTest` is the shared fixture and policy layer. It:

- Extends the common `BaseTest` setup.
- Installs `ExternalApiKeyExtension` for credential provisioning and cleanup.
- Gates concrete test classes with `ExternalApiConfig#canObtainApiKey` through `@EnabledIf`.
- Obtains an API key through the admin API when no explicit key is supplied.
- Supports explicitly supplied keys from the runner or `TEST_EXTERNAL_API_KEY`, which are not deleted.
- Tracks customers created by tests and archives them during teardown.
- Defines the shared `ACTIVE` and `ARCHIVED` status values.
- Logs a masked key identity without exposing the secret.

The condition is repeated on every concrete class because JUnit's `@EnabledIf` is not inherited. The extension itself is inherited from the base class, so credential cleanup remains centralized.

### External Api Auth Test

`ExternalApiAuthTest` validates the gateway's API-key gate using `/api/v1/tools` as a cheap probe. It covers:

- Acceptance of a valid `X-API-Key`.
- Rejection of missing, empty, malformed, and well-formed-but-unknown keys with HTTP 401.
- Rejection of spoofed `X-User-Id` and `X-API-Key-Id` headers without a valid key.
- Presence and consistency of minute, hour, and day rate-limit headers.

This class specifically protects the boundary where `/external-api/**` is permitted by general Spring Security routing and authentication is therefore enforced by the API-key filter.

### External Customers Test

`ExternalCustomersTest` covers the customer lifecycle at `/api/v1/customers`. It creates its own customer and orders subsequent cases around that fixture. Coverage includes:

- Creating a customer and validating echoed contact information, default status, and generated fields.
- Reading the customer by the returned ID.
- Finding the created customer through the paginated list endpoint.
- Updating customer fields without changing its ID.
- Checking whether a customer can be archived.
- Archiving, listing active customers, and restoring the customer to `ACTIVE`.
- Returning structured errors for an unknown customer and a request missing `name`.

The suite compares timestamps at millisecond precision because create responses can contain nanoseconds while Mongo-backed reads are serialized at millisecond precision. Cleanup archives tracked records, which is the strongest reversible cleanup operation available for customers.

### External Devices Test

`ExternalDevicesTest` covers `/api/v1/devices`. Devices cannot be created by this API, so the suite uses tenant data and avoids destructive mutations by default. It verifies:

- Device listing, page limits, required identifiers, and status fields.
- Optional tag materialization through `includeTags=true`.
- Filter metadata and filtering by an advertised status.
- Read-by-machine-ID consistency between list and detail projections.
- 404 behavior for an unknown machine ID.
- A nickname update followed by restoration of the original value.

The device status test is explicitly tagged `destructive` and is opt-in. The endpoint accepts terminal states such as `ARCHIVED` and does not provide a path back to `ACTIVE`, so the default suite only runs the case against an already archived device.

### External Knowledge Base Test

`ExternalKnowledgeBaseTest` covers folders, articles, tags, and attachments under `/api/v1/knowledge-base`. Its ordered fixture builds a small hierarchy and exercises:

- Root-folder and child-folder creation, rename, listing, and deletion.
- Draft article creation, item listing, item reads, and movement between folders.
- Article tagging and untagging, including tags discovered through the GraphQL tag API.
- Draft, published, unpublished, and archived article states.
- Archived-article listing and restoration into a folder.
- Attachment upload URL creation, byte-for-byte upload and download validation, and deletion.
- Negative cases for unknown items, invalid folder moves, unknown tags, invalid unarchive operations, and deleting non-empty folders without a children action.

The class uses raw cleanup calls after partial failures. Folder deletion with `ARCHIVE` archives child articles and detaches them to the root, while tags are removed through the shared tag API. Dependent tests use assumptions so one failed fixture-creation step produces meaningful skips rather than cascading null-reference failures.

### External Logs Test

`ExternalLogsTest` covers `/api/v1/logs`, which is backed by Pinot rather than Mongo. It verifies:

- Paginated log listing and required event fields.
- Event-type, tool-type, severity, and customer filter metadata.
- Filtering by an advertised severity.
- Detail retrieval using the five-field composite key returned by the list operation.
- HTTP 400 for a missing detail parameter.
- HTTP 404 for a well-formed key identifying an unknown event.

An empty tenant is valid for these tests. The suite distinguishes an empty result from a malformed response and documents that Pinot-backed reads may legitimately expose a `503 PINOT_QUERY_ERROR` condition at the API boundary.

### External Pagination Test

`ExternalPaginationTest` centralizes the shared cursor contract for customers, devices, tickets, and logs. It verifies:

- `limit=0` is rejected.
- Values above the maximum of 100 are rejected.
- Limits of 1 and 100 are accepted.
- Returned collections honor the requested page size.
- Malformed cursors are rejected instead of silently restarting pagination.
- A well-formed cursor past the end returns an empty page with previous-page metadata.

The cursor-advance test is currently disabled pending an upstream fix for exactly full pages incorrectly reporting a usable next cursor. This preserves the known defect as visible documentation without making the default run unreliable.

### External Tickets Test

`ExternalTicketsTest` covers the largest External API surface at `/api/v1/tickets`. It validates:

- Ticket creation, reads, list visibility, and updates.
- Status definitions, tags, filter options, and statistics.
- Tag assignment and removal.
- Assignment and unassignment when the tenant exposes an assignable user.
- Internal note creation, update, visibility, and deletion.
- Legal status transitions advertised by the ticket response.
- Device and customer unlinking.
- 404 behavior for unknown tickets.
- Validation failures for missing and over-long titles.

Tickets are special because the controller resolves a principal from the gateway-derived `X-User-Id`. Note assertions verify that the author is resolved from the API key's user rather than accepted from request input. There is no ticket delete operation, so teardown transitions the created ticket through `RESOLVED` and then `ARCHIVED`, when those status kinds are available.

### External Tools Test

`ExternalToolsTest` covers the read-only integrated-tool registry at `/api/v1/tools`. It verifies:

- The tenant returns integrated tools with IDs, names, and enabled flags.
- Filter metadata contains usable type, category, and platform-category values.
- Filtering by `enabled=true` excludes disabled tools.
- An advertised category can be round-tripped through the list endpoint.

This class is also the authentication probe target because it is inexpensive and unpaginated.

## Authentication and Request Flow

The suite supports both runner-provided and self-provisioned credentials. A self-provisioned key is minted through the admin API and removed by `ExternalApiKeyExtension` after the run. Concrete test classes are skipped when no key can be obtained.

```mermaid
sequenceDiagram
    participant Runner as "Test Runner"
    participant Config as "External API Config"
    participant Admin as "Admin API"
    participant Gateway as "OpenFrame Gateway"
    participant API as "External API"
    participant Cleanup as "Cleanup Extension"

    Runner->>Config: Request API key
    alt Explicit key configured
        Config-->>Runner: Use supplied key
    else No explicit key
        Config->>Admin: Create temporary API key
        Admin-->>Config: Return key and ownership
        Config-->>Runner: Use temporary key
    end
    Runner->>Gateway: Send X-API-Key request
    Gateway->>Gateway: Validate key and derive identity
    Gateway->>API: Forward authenticated request
    API-->>Gateway: Return resource response
    Gateway-->>Runner: Return HTTP response
    Runner->>Cleanup: End test run
    Cleanup->>Admin: Delete temporary key when owned
```

A caller-supplied identity header is never treated as authentication. The gateway must validate the key and derive the identity headers itself; the authentication tests protect this invariant.

## Fixture, Ordering, and Cleanup Model

Most resource classes use JUnit's order annotations because later assertions depend on records created earlier in the same class. The common pattern is:

1. Create a uniquely generated fixture.
2. Read and list it through independent endpoint paths.
3. Update or transition it through the supported lifecycle.
4. Exercise negative cases with stable unknown identifiers.
5. Restore or archive the fixture in `@AfterAll`.

```mermaid
flowchart TD
    Start["Start Test Class"] --> Gate{{"API Key Available?"}}
    Gate -->|"No"| Skip["Skip Class"]
    Gate -->|"Yes"| Fixture["Create or Select Fixture"]
    Fixture --> Read["Read and List"]
    Read --> Mutate["Update or Transition"]
    Mutate --> Negative["Run Negative Assertions"]
    Negative --> Restore["Restore Shared Records"]
    Restore --> Archive["Archive or Delete Created Records"]
    Archive --> End["End Test Class"]
```

The suite follows two shared-tenant rules:

- It does not mutate a record it did not create, except for the device nickname round-trip, which restores the original value in a `finally` block.
- It cleans up every record it creates using the strongest reversible or terminal operation available.

## Assertions and Response Contracts

The tests favor contract-level assertions over exact fixture snapshots. Common assertions include:

- HTTP status and structured `ExternalErrorResponse` codes for negative cases.
- Non-null IDs, timestamps, status values, and pagination metadata.
- Echoed request fields on create and update.
- Stable identity across list, detail, and update operations.
- Filter values that can be used successfully in a subsequent request.
- Lifecycle transitions that update status while preserving identifiers.
- Detail endpoints that agree with the identifying fields returned by list endpoints.

The tests intentionally tolerate tenant-dependent data where appropriate. For example, an empty logs collection or no advertised device status is a valid environment condition, while a missing response collection or malformed item is not.

## Execution Characteristics

All concrete classes carry the `external-api` tag and the shared API-key condition. Additional tags describe the operation, including `feature`, `read`, `create`, `update`, `delete`, `negative`, `injection`, `safety`, and `destructive`.

The module is suitable for a shared QA tenant because it uses generated names, ordered fixtures, best-effort teardown, and explicit opt-in handling for irreversible device operations. Tests that depend on tenant data either select an advertised option, skip when no suitable data exists, or assert only structural properties that remain valid for an empty collection.

## Dependencies and Runtime Boundaries

The module depends on the following library-side layers supplied by `openframe-test-service-core`:

- External API client helpers such as `ExternalCustomerApi`, `ExternalDeviceApi`, `ExternalLogApi`, `ExternalTicketApi`, `ExternalToolApi`, and `ExternalKnowledgeBaseApi`.
- External request and response DTOs, including pagination and structured error models.
- External test data generators for unique customers, tickets, knowledge-base records, attachments, and names.
- Shared authentication, attachment, tag, Relay-ID, and request-spec helpers.
- JUnit 5, Rest Assured, AssertJ, and logging infrastructure.

At runtime, the requests pass through the OpenFrame Gateway and reach the External API controllers. Mongo-backed resources include customers, devices, tickets, tools, and knowledge-base records; logs use Pinot. The test module does not own those persistence implementations and should report their observable contract rather than duplicate their internals.

## Maintenance Guidance

When changing an External API endpoint, update the corresponding resource test and the centralized pagination or authentication tests when the shared contract changes. Preserve the following invariants while extending the suite:

- Add `@EnabledIf(ExternalApiBaseTest.EXTERNAL_API_KEY_CONDITION)` to every new concrete class.
- Keep dependent tests ordered and convert missing prerequisites into assumptions with a clear reason.
- Never log an API secret; use the masked-key helper.
- Use raw request helpers for negative assertions when the typed helper would throw before the response can be inspected.
- Add cleanup immediately when introducing a new created fixture.
- Keep destructive cases opt-in and require an already expendable fixture.
- Link implementation details to the OpenFrame OSS Library source rather than presenting library code as if it were part of this repository.
