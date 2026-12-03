# External Api Tests

The External Api Tests module is the contract and regression suite for the tenant-facing External API. It is implemented in the OpenFrame OSS Library's `openframe-test-service-core` artifact and executed by this repository's `openframe-test` service. The suite exercises API-key authentication, resource lifecycles, filtering, pagination, validation, error handling, and cleanup behavior across the `/external-api/**` gateway surface.

The source implementation is in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalApiBaseTest.java). The repository consumes `com.openframe.oss:openframe-test-service-core` at version `7.0.11`.

## Purpose and Scope

The suite validates the externally authenticated API rather than the administrator OAuth API used by most other integration tests. It verifies that:

- A valid `X-API-Key` can access the External API and invalid, missing, empty, or unknown keys cannot.
- Gateway-derived identity headers cannot be spoofed by callers.
- Rate-limit headers are present and internally consistent.
- Customers, devices, knowledge-base items, logs, tickets, and integrated tools honor their response and lifecycle contracts.
- Paginated endpoints enforce the `limit` bounds and cursor behavior.
- Negative requests return structured external errors with appropriate HTTP status codes.
- Tests remain safe on a shared QA tenant by creating their own records where possible, restoring the one permitted live-device mutation, and cleaning up in `@AfterAll` hooks.

## Architecture Overview

The module is a collection of ordered JUnit 5 test classes. Each class extends `ExternalApiBaseTest`, uses an API-specific client facade, and asserts DTO responses with AssertJ. The test classes are library code, but they run as part of this repository's `openframe-test` service.

```mermaid
flowchart TD
    Runner["OpenFrame Test Service"] --> Suite["External Api Tests"]
    Suite --> Base["External API Base Test"]
    Base --> Key["API Key Configuration and Cleanup Extension"]
    Suite --> Auth["Authentication Tests"]
    Suite --> Resources["Resource Lifecycle Tests"]
    Suite --> Pagination["Pagination Tests"]
    Resources --> Customers["Customers"]
    Resources --> Devices["Devices"]
    Resources --> Knowledge["Knowledge Base"]
    Resources --> Logs["Logs"]
    Resources --> Tickets["Tickets"]
    Resources --> Tools["Tools"]
    Auth --> Gateway["Gateway API Key Filter"]
    Customers --> ExternalApi["External API /external-api/**"]
    Devices --> ExternalApi
    Knowledge --> ExternalApi
    Logs --> Pinot["Pinot-backed Log Queries"]
    Tickets --> ExternalApi
    Tools --> ExternalApi
```

## Test Execution Model

Every concrete test class is tagged `external-api` and is conditionally enabled with `ExternalApiConfig#canObtainApiKey`. The condition prevents a credentials-incomplete environment from producing a wall of unrelated assertion failures. The condition is repeated on every concrete class because JUnit's `@EnabledIf` is not inherited.

`ExternalApiBaseTest` contributes the `ExternalApiKeyExtension`. If no explicit key is supplied, the extension provisions a key through the administrative API and removes it at the end of the run. An explicitly supplied runner key or `TEST_EXTERNAL_API_KEY` is used as-is and is not deleted. The base class also supplies shared status constants, masked actor logging, and customer cleanup tracking.

Within a resource class, `@TestMethodOrder(OrderAnnotation.class)` creates a deterministic lifecycle. Later cases use fixtures created by earlier cases. Dependent cases use assumptions so a failed fixture-creation step causes meaningful skips rather than cascades of null-pointer failures.

```mermaid
sequenceDiagram
    participant Runner as "Test Runner"
    participant Config as "External API Configuration"
    participant Admin as "Administrative API"
    participant Gateway as "API Gateway"
    participant Resource as "External API Resource"
    Runner->>Config: Determine whether an API key is available
    Config->>Admin: Mint a key when no explicit key exists
    Runner->>Gateway: Send X-API-Key request
    Gateway->>Resource: Forward validated request and derived identity
    Resource-->>Runner: Return DTO or structured error
    Runner->>Admin: Remove provisioned key after the run
```

## Sub-Module Guide

The implementation is organized by test concern. The generated child pages below are the complete detailed documentation for this module:

- [Authentication and Base Setup](external-api-tests/authentication-and-base/authentication-and-base.md) covers the shared fixture model, key lifecycle, gateway authentication cases, identity-header safety, and rate-limit assertions.
- [Customer and Device Tests](external-api-tests/customer-and-device/customer-and-device.md) covers customer lifecycle behavior and safe device reads and nickname restoration.
- [Knowledge Base Tests](external-api-tests/knowledge-base/knowledge-base.md) covers folders, articles, tags, attachments, publishing, archiving, and cleanup.
- [Logs, Tickets, and Tools Tests](external-api-tests/logs-tickets-and-tools/logs-tickets-and-tools.md) covers Pinot-backed logs, ticket workflows, and the read-only integrated-tool registry.
- [Pagination Tests](external-api-tests/pagination/pagination.md) covers shared cursor and limit contracts across customers, devices, tickets, and logs.

## Resource Coverage

### Authentication

`ExternalApiAuthTest` probes `/api/v1/tools` as a cheap, unpaginated endpoint. It accepts a valid key, rejects missing, malformed, unknown, and empty keys with `401 UNAUTHORIZED`, and checks that a caller-supplied `X-User-Id` or `X-API-Key-Id` cannot authenticate independently. Successful responses must expose coherent minute, hour, and day rate limits.

### Customers

`ExternalCustomersTest` creates a customer, reads it by ID, finds it through search, updates it, checks archive eligibility, archives and restores it, verifies exclusion from the active list, and exercises unknown-ID and missing-name errors. Created customers are tracked and archived during teardown because the External API exposes no customer delete operation.

### Devices

`ExternalDevicesTest` validates list projections, optional tag materialization, filter options, machine-ID reads, unknown-machine errors, and status filtering. Devices cannot be created by this suite. The nickname test therefore captures the original value, updates it, verifies persistence, and restores it in a `finally` block. Status mutation is explicitly destructive and opt-in; it only operates on an already archived device.

### Knowledge Base

`ExternalKnowledgeBaseTest` builds a root folder, child folder, and article, then exercises item listing, moving, tagging, article updates, publish and unpublish transitions, archive and restore behavior, attachment upload and byte-for-byte download, and folder deletion rules. It also verifies invalid descendant moves, unknown items or tags, invalid unarchive operations, and non-empty-folder deletion without a child action.

### Logs

`ExternalLogsTest` validates list and filter responses, severity filtering, composite-key detail lookup, missing detail parameters, and unknown events. Log reads are Pinot-backed and may be empty on a tenant; the suite tolerates an empty dataset while still requiring structurally valid responses.

### Tickets

`ExternalTicketsTest` covers the largest resource surface: ticket creation, reads, search, updates, statuses, tags, filters, statistics, tagging, assignment, internal notes, note updates and deletion, transitions, unlinking, unknown IDs, and title validation. Ticket endpoints resolve a principal from the gateway-derived `X-User-Id`, which is specifically verified through note authorship. Because tickets have no delete operation, teardown transitions a created ticket through `RESOLVED` and then `ARCHIVED`.

### Tools

`ExternalToolsTest` verifies the read-only integrated-tool registry, filter metadata, enabled filtering, and category filtering using values advertised by the filter endpoint.

### Pagination

`ExternalPaginationTest` applies the shared cursor contract independently to customers, devices, tickets, and logs. It checks that limits below `1` and above `100` fail, both boundaries succeed, returned page sizes are bounded, malformed cursors fail with `400`, and a valid cursor beyond the end returns an empty page with previous-page metadata. The cursor-advance test is currently disabled pending a known exactly-full-page behavior fix.

## Data Safety and Cleanup Rules

The suite is designed for a shared tenant:

1. Prefer records created by the current test class for lifecycle assertions.
2. Never mutate a record the suite did not create, except for the device nickname round-trip, which restores the captured value.
3. Track every created customer and archive it after the class.
4. Remove or archive knowledge-base artifacts, attachments, tags, and articles in best-effort cleanup.
5. Transition created tickets through valid status kinds before archiving.
6. Keep destructive device status coverage out of the default run.
7. Treat cleanup failures as warnings so they do not hide the primary test failure.

## Dependencies and Runtime Context

The test classes come from the `openframe-test-service-core` library, while this repository supplies the service runtime that executes them. The suite uses library-provided API facades such as `ExternalCustomerApi`, `ExternalDeviceApi`, `ExternalKnowledgeBaseApi`, `ExternalLogApi`, `ExternalTicketApi`, and `ExternalToolApi`, plus DTOs, generators, request specifications, and retry helpers from the same artifact.

At runtime, requests pass through the tenant gateway. The gateway validates the API key, derives identity headers, applies rate limits, and routes the request to the External API. Log queries additionally depend on Pinot. Attachment cases use the attachment service's upload and download URLs.

## Source Components

The nine core test components documented by this module are:

- `ExternalApiBaseTest`
- `ExternalApiAuthTest`
- `ExternalCustomersTest`
- `ExternalDevicesTest`
- `ExternalKnowledgeBaseTest`
- `ExternalLogsTest`
- `ExternalPaginationTest`
- `ExternalTicketsTest`
- `ExternalToolsTest`

Their source files are maintained in the [OpenFrame OSS Library external test package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external).

## Operational Notes

- A skipped class generally indicates that an API key could not be obtained or that a tenant fixture required by the class was absent.
- Empty devices, logs, or filter collections can be valid tenant states; tests distinguish empty data from malformed response structure.
- API errors are decoded as `ExternalErrorResponse`, allowing assertions on stable error codes and field errors rather than brittle message text.
- Ordered tests should be run as a class when possible because several cases intentionally share fixtures.
- The disabled cursor-advance test should be revisited after the API fixes the exactly-full-page `hasNextPage` behavior.
