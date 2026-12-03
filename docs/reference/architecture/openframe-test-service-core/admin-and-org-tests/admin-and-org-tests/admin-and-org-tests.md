# Admin And Org Tests

## Overview

This detailed view groups the four integration-test classes that validate tenant registration, administrator fixtures, and organization management. The classes are provided by `com.openframe.oss:openframe-test-service-core` and run through the OpenFrame test service.

```mermaid
flowchart TD
    Owner["Owner Registration"] --> Session["Authenticated Tenant Session"]
    Session --> Admin["Administrator Fixture"]
    Session --> Organization["Organization Lifecycle"]
    Owner --> Rejection["Registration Rejection Cases"]
    Admin --> Pipeline["Pipeline Context"]
    Organization --> Pipeline
```

## Owner Registration Test

`OwnerRegistrationTest` is the bootstrap suite. Its `@BeforeAll` method randomizes `EnvironmentConfig` and `UserConfig`, ensuring that the test creates an isolated owner identity and tenant domain.

The ordered tests perform these actions:

1. Generate and submit a new owner registration request.
2. Assert that the response contains owner and tenant identifiers and matches the generated expected response apart from server-managed fields.
3. Publish the registered tenant in `PipelineContext`.
4. Log in through `AuthFlow`, store cookies with `AuthHelper`, and verify the authenticated user with `UserApi.me()`.
5. Confirm that the new tenant has a default organization.

Publishing happens only after registration succeeds. A failed registration therefore does not advertise an invalid tenant to later pipeline phases.

## Owner Registration Negative Test

`OwnerRegistrationNegativeTest` covers invalid registration paths without creating new state. It verifies that:

- A registration attempt is rejected when registration is closed.
- A registration attempt using an already registered owner's email is rejected.

For the duplicate case, the test obtains an existing `OWNER` using `UserApi.getUsers(UserRole.OWNER)` and builds the request with `RegistrationGenerator.existingUserRequest`. The assertions require an HTTP status of at least 400, intentionally leaving the precise error payload to the registration API contract.

## Admin Fixture Test

`AdminFixtureTest` supplies an `ADMIN` member for the rest of a pipeline. A newly registered tenant has an `OWNER`, but not necessarily an administrator member. The fixture therefore:

1. Generates an invitation request.
2. Invites the user through `InvitationApi.inviteUser`.
3. Builds an acceptance request from the invitation.
4. Accepts the invitation through `InvitationApi.acceptInvitation`.
5. Requires a non-null accepted-user ID.
6. Stores the ID and email in `PipelineContext`.

The setup method is tagged `admin-setup`, allowing the pipeline to select it before functional tests. The teardown method is tagged `admin-teardown`; it checks whether a fixture exists before calling `UserApi.deleteUser`. This makes teardown safe when setup did not complete.

## Organizations Test

`OrganizationsTest` uses JUnit method ordering to express the organization lifecycle while also exposing independent read and query checks.

### Creation And Pipeline Publication

The create case submits a generated request and checks IDs, timestamps, non-default status, contact information, and address normalization. It compares the response recursively with the request while ignoring generated fields and server-maintained status fields.

When a later pipeline phase will install a device, the test publishes the organization ID. It also attempts to obtain the active agent-registration secret through `AgentApi`. Failure to obtain that secret is logged as a warning because installation can fall back to its default. During a flat standalone run, the organization is intentionally not published so later device lookups remain tenant-wide.

### Read And Update Behavior

The read cases verify that organization listing returns populated records and that retrieval by `organizationId` matches the listed record. The update case selects a non-archived organization, applies a generated update request, and compares the resulting record while ignoring server-owned values.

### Archive Behavior

The ordered archive case selects the pipeline-created organization when one is published, otherwise it selects the first available organization. It archives the selected record and verifies that it no longer appears in the active organization list.

The separate archive-eligibility case creates an empty organization, checks that `canArchiveOrganization` returns `true`, archives it in a `finally` block, and then confirms that its status is `ARCHIVED`.

### Sorting, Filtering, And Global IDs

The query cases validate ascending last-activity sorting and an inclusive last-activity range. Global-ID cases verify both successful lookup and missing-record behavior. A missing, well-formed global ID must resolve to `null`, while a known global ID must identify the same organization returned by tenant organization ID lookup.

## Shared State And Ordering

```mermaid
sequenceDiagram
    participant Runner as "Test Runner"
    participant Registration as "Owner Registration"
    participant Context as "Pipeline Context"
    participant Admin as "Admin Fixture"
    participant Org as "Organizations"

    Runner->>Registration: Register owner and authenticate
    Registration->>Context: Publish registered tenant
    Runner->>Admin: Run admin setup phase
    Admin->>Context: Publish fixture admin
    Runner->>Org: Create or query organizations
    Org->>Context: Publish organization when later phases need it
    Runner->>Org: Archive pipeline organization
    Runner->>Admin: Run admin teardown phase
    Admin->>Context: Read fixture and delete user
```

The key ordering assumptions are explicit in source annotations and test tags rather than being inferred from class names alone. Any runner configuration that changes phase selection must preserve owner registration, administrator setup, functional execution, organization cleanup, and administrator teardown.

## External Source

The implementation is maintained in the OpenFrame OSS Library:

- [AdminFixtureTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AdminFixtureTest.java)
- [OrganizationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OrganizationsTest.java)
- [OwnerRegistrationNegativeTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java)
- [OwnerRegistrationTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationTest.java)
