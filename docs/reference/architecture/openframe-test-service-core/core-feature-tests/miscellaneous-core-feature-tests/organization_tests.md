# Organization Tests

The Organization Tests module is an ordered JUnit 5 integration-test suite for organization lifecycle and query behavior in the OpenFrame test service. It exercises organization creation, listing, retrieval, updates, archiving, archive eligibility, global-ID lookup, sorting, and last-activity filtering through the shared `OrganizationApi` test client.

The suite belongs to the `openframe-test-service-core` library and is executed by this repository's OpenFrame test service. Its implementation is maintained in the OpenFrame OSS Library:

- [OrganizationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OrganizationsTest.java)

## Module Scope

Organization Tests focuses on externally observable organization behavior rather than persistence implementation details. The test class is annotated with the `oss`, `saas`, and `organizations` tags, and individual methods add tags such as `feature`, `read`, `update`, `delete`, `org-create`, and `org-archive` for selective pipeline execution.

The suite uses these primary collaborators:

- `OrganizationApi` performs organization API operations.
- `AgentApi` supplies the active agent registration secret when a pipeline-created organization will later receive a device.
- `OrganizationGenerator` creates valid create and update requests and builds last-activity query parameters.
- `PipelineContext` coordinates organization and registration-key state across ordered pipeline phases.
- `RelayIds` creates a well-formed global identifier for the missing-record lookup case.
- AssertJ verifies response shape, equality, ordering, filtering, and lifecycle state.

## Architecture Overview

The test suite sits at the boundary between the test runner and the organization API. It creates request DTOs through the generator, invokes API operations, and validates organization DTOs and query results. `BaseTest` supplies the shared test foundation, while `PipelineContext` adds optional cross-phase fixture coordination.

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Suite["OrganizationsTest"]
    Suite --> Base["BaseTest"]
    Suite --> Generator["OrganizationGenerator"]
    Suite --> OrgApi["OrganizationApi"]
    Suite --> AgentApi["AgentApi"]
    Suite --> Context["PipelineContext"]
    Suite --> Relay["RelayIds"]
    OrgApi --> Service["OpenFrame Organization API"]
    Service --> Store["Organization Data Store"]
```

The test class is supplied by the `openframe-test-service-core` artifact, version `7.0.11` in the consuming service's dependency graph. The test service runs the suite against the configured OpenFrame environment and its organization API implementation.

## Test Lifecycle

`TestMethodOrderer.OrderAnnotation` makes the first five lifecycle tests deterministic. The ordered portion creates a fixture, reads it, updates an existing organization, and archives an organization. The remaining tests are independent read or lifecycle checks and do not declare an order.

```mermaid
flowchart TD
    Start["Start Organization Test Suite"] --> Create["Create organization"]
    Create --> Publish{"Publish fixture to later phase?"}
    Publish -->|"Yes"| Capture["Store organization ID and registration key"]
    Publish -->|"No"| TenantWide["Keep device lookup tenant-wide"]
    Capture --> List["List organizations"]
    TenantWide --> List
    List --> Retrieve["Retrieve listed organization"]
    Retrieve --> Update["Update an organization"]
    Update --> Archive["Archive selected organization"]
    Archive --> Queries["Run sort, range, archive, and ID checks"]
    Queries --> Finish["Finish"]
```

### Pipeline Fixture Handling

The create test always validates the newly created organization. It only stores the organization ID in `PipelineContext` when a later pipeline phase will consume the fixture. This prevents a standalone run from narrowing subsequent device lookups to an empty organization.

When the fixture is published, the test also attempts to capture the active agent registration secret through `AgentApi`. Failure to retrieve that secret is logged as a warning and does not fail the organization creation assertion because the downstream installation step has a fallback key.

## Test Cases

### Create Organization

`testCreateOrganization` creates an organization using `OrganizationGenerator.createOrganizationRequest(true)` and calls `OrganizationApi.createOrganization`.

The assertions verify that:

- The global `id` and organization-scoped `organizationId` are present.
- The organization is not marked as default.
- Creation and update timestamps are present.
- Contact information exists.
- Mailing and physical addresses initially match.
- The response matches the request through recursive comparison, excluding server-managed identifiers, timestamps, activity, status fields, and the derived mailing address.

The method then performs the optional pipeline publication described above.

### List Organizations

`testListOrganizations` calls `OrganizationApi.listOrganizations` and requires a non-empty result. Every returned organization must contain IDs, a non-empty name, and both creation and update timestamps.

This test establishes the minimum response contract for collection reads without requiring a particular organization count or ordering.

### Get Organization

`testRetrieveOrganization` lists organizations, selects the first result, and retrieves it by `organizationId`. It verifies that the retrieved object matches the listed object, ignoring only `isDefault`, which may be resolved differently by the read path.

### Update Organization

`testUpdateOrganization` obtains non-default organizations through `OrganizationApi.getOrganizations(false)`, generates an update request, and updates the first available organization.

The response must retain its identifiers, timestamps, and non-default state. Recursive comparison confirms that the mutable response fields match the update request while excluding server-managed fields such as IDs, timestamps, activity, status, and status-change time.

The test fails explicitly when no organization is available to update.

### Archive Organization

`testArchiveOrganization` obtains organizations that are not archived and chooses the pipeline fixture when `PipelineContext` contains an organization ID. In a non-pipeline run, it archives the first available organization.

After calling `OrganizationApi.archiveOrganization`, it reads the active organization list again and verifies that the archived organization is absent. Selecting the exact pipeline fixture prevents the cleanup phase from archiving an unrelated organization.

### Sort by Last Activity

`testSortOrganizationsByLastActivityAscending` creates an ascending query with `OrganizationGenerator.lastActivitySort("ASC")`. It requires at least one timestamp and verifies AssertJ's sorted-order contract, proving that the API returns organizations from oldest to newest activity.

### Filter by Last Activity Range

`testFilterOrganizationsByLastActivityRange` first obtains ascending activity timestamps. It uses the first and last timestamps as inclusive bounds, then queries with `OrganizationGenerator.lastActivityRangeFilter`.

The result must be non-empty, and every returned timestamp must fall between the selected bounds. This verifies both range acceptance and inclusive response filtering.

### Check Archive Eligibility

`testCanArchiveOrganization` creates a temporary organization and checks `OrganizationApi.canArchiveOrganization`. An organization with no devices must be archiveable.

The test uses a `finally` block to archive the temporary organization even when the eligibility assertion fails. It then retrieves the organization and confirms that its status is `ARCHIVED`.

### Retrieve by Global ID

`testRetrieveOrganizationByGlobalId` obtains a listed organization and calls `OrganizationApi.retrieveOrganization` with its global `id`. It verifies that the returned ID is the requested ID and that global-ID lookup returns the same organization as `organizationId` lookup.

### Missing Global ID

`testRetrieveOrganizationByMissingGlobalId` creates a valid but nonexistent global ID with `RelayIds.toGlobalId("Organization", UUID.randomUUID().toString())`. The API must return `null` for a missing record rather than raising an error.

## Data and Assertion Contracts

The suite distinguishes between client-supplied fields and server-managed fields. Request-to-response comparisons intentionally ignore values that the service owns, including:

- Global and organization-scoped identifiers.
- Creation and update timestamps.
- Last-activity timestamps.
- Archive status and status-change timestamps.
- Default-organization state where the read path may derive it.
- The mailing address when it is initialized from the physical address.

This comparison strategy checks the business payload without making the test brittle to generated identifiers, persistence timing, or lifecycle metadata.

```mermaid
flowchart TD
    Request["Generated organization request"] --> CreateCall["OrganizationApi create or update"]
    CreateCall --> Response["Organization response"]
    Response --> Managed["Validate server-managed fields"]
    Response --> Payload["Recursive comparison of business fields"]
    Payload --> Address["Validate address initialization"]
    Managed --> Status["Validate lifecycle status and timestamps"]
```

## Query and Lifecycle Coverage

| Capability | API operation | Expected behavior |
|---|---|---|
| Creation | `createOrganization` | Returns a populated, non-default organization matching the request payload |
| Collection read | `listOrganizations` | Returns at least one organization with required identity and timestamp fields |
| Lookup by organization ID | `retrieveOrganizationByOrganizationId` | Returns the listed organization |
| Update | `updateOrganization` | Preserves identity and applies mutable request fields |
| Archive | `archiveOrganization` | Removes the organization from the active list |
| Archive eligibility | `canArchiveOrganization` | An organization with no devices can be archived |
| Activity sort | `getOrganizationsLastActivity` with ascending sort | Returns timestamps in oldest-first order |
| Activity range | `getOrganizationsLastActivity` with range filter | Returns timestamps within the inclusive range |
| Lookup by global ID | `retrieveOrganization` | Resolves the same record as organization-scoped lookup |
| Missing global ID | `retrieveOrganization` with generated ID | Returns `null` when no record exists |

## Failure Isolation and Cleanup

The suite uses explicit precondition assertions for operations that require existing organizations. This produces a meaningful failure such as `No Organization to update` or `No Organization to archive` instead of an index error.

Temporary data is cleaned up in the archive-eligibility test with `try` and `finally`. The ordered lifecycle also archives the selected organization at the end of its sequence. Together, these behaviors reduce test-environment contamination while preserving useful failure diagnostics.

## Execution and Filtering

The available tags support several execution strategies:

- `oss`, `saas`, and `organizations` identify the suite's broad scope.
- `feature` selects read, update, query, and archive-eligibility checks.
- `read` selects collection, lookup, sorting, and filtering cases.
- `update` selects the update case.
- `delete` and `org-archive` select archive behavior.
- `org-create` selects the creation case without colliding with generic `create` tags used by other suites.

The ordered lifecycle should be run as a coordinated pipeline when later phases depend on the created organization. Standalone execution is supported because the creation test deliberately avoids publishing an empty organization into `PipelineContext` when no later phase consumes it.

## Relationship to the Test Service

Organization Tests is one leaf module under the test service's core-feature test hierarchy. It shares test infrastructure with neighboring organization and registration cases, but its assertions are limited to organization API behavior. Device installation, owner registration, and API-key behavior belong to their respective test modules and are not duplicated here.

At runtime, the suite validates the deployed service through the test service's API client layer. The implementation source comes from `openframe-test-service-core`; this repository supplies the service environment and delivery configuration that runs the test artifact.

## Maintenance Considerations

When changing organization API contracts, update the request generator, DTO expectations, and this suite together. Pay particular attention to:

- Whether `id` and `organizationId` remain distinct identifiers.
- Which fields are server-managed and therefore excluded from recursive comparisons.
- Whether address initialization still copies the physical address into the mailing address.
- Whether archive eligibility depends on device membership or other resources.
- Whether global-ID lookup returns `null` or an error for an absent record.
- Whether pipeline fixture publication still matches the phases that install devices.
- Whether activity sorting and range bounds remain inclusive and timestamp-based.

The authoritative implementation and annotations are in the linked `OrganizationsTest.java` source file.
