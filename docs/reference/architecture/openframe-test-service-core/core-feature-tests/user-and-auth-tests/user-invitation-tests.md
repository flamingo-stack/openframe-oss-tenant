# User Invitation Tests

## Overview

The User Invitation Tests module is an ordered JUnit 5 integration-test suite for invitation and user-lifecycle behavior. It verifies the complete invitation path from creation and persistence through acceptance, rejection of invalid transitions, revocation, deletion, reinvitation, user editing, pagination, and cleanup.

The suite is implemented by `UserInvitationsTest` in the OpenFrame OSS Library test service. In this repository, the test service runs as `openframe-test`. The implementation source is available in [UserInvitationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/UserInvitationsTest.java).

The class is tagged with `oss` and `invitations`, uses JUnit's order annotation, and maintains a small amount of state between tests so later scenarios can validate the result of earlier scenarios. It is therefore a workflow-oriented suite rather than a collection of fully isolated unit tests.

## Scope And Responsibilities

The User Invitation Tests module validates the following contracts:

- A new invitation is returned by the API and persisted in the invitations collection.
- Invitation timestamps returned by the API correspond to persisted values within one second.
- A pending invitation can be accepted and produces an active user.
- Accepted and revoked invitations cannot be accepted again.
- An existing active user cannot be invited into the current tenant.
- A deleted user can be invited again.
- An accepted user can have their first and last names updated while email, roles, and status remain unchanged.
- A first name of 128 characters is accepted, while 129 characters produces a validation error without mutating the user.
- A pending invitation appears in the paginated invitation list.
- Pagination honors the requested page size and reports navigation metadata.
- A non-expired pending invitation cannot be resent.
- A revoked invitation is removed from the invitation list.
- Cleanup removes or revokes resources created by the suite when execution finishes.

The suite does not directly implement invitation or user behavior. It drives the service through test APIs and verifies results against both API responses and database-backed collections.

## Architecture Overview

The module coordinates API clients, generators, database collections, shared pipeline state, and assertions. The production behavior is supplied by the OpenFrame services under test; the test module supplies scenario construction and verification.

```mermaid
flowchart LR
    Test["User Invitations Test"] --> InvitationApi["Invitation API"]
    Test --> UserApi["User API"]
    Test --> Generators["Invitation and User Generators"]
    Test --> Collections["Invitations and Users Collections"]
    Test --> Pipeline["Pipeline Context"]
    InvitationApi --> InvitationService["Invitation Service"]
    UserApi --> UserService["User Service"]
    InvitationService --> InvitationStore["Invitation Persistence"]
    UserService --> UserStore["User Persistence"]
    Collections --> InvitationStore
    Collections --> UserStore
```

### Core Collaborators

| Collaborator | Role in the module |
| --- | --- |
| `UserInvitationsTest` | Defines the ordered scenarios, assertions, assumptions, and cleanup. |
| `InvitationApi` | Invites users, accepts invitations, revokes invitations, lists invitations, and attempts invalid or unsupported operations while exposing HTTP outcomes where needed. |
| `UserApi` | Retrieves, updates, and deletes users. It also exposes update attempts used for validation failures. |
| `InvitationGenerator` | Creates new invitation requests, acceptance requests, and expected conflict responses. |
| `UserGenerator` | Creates user update requests, including boundary-sized first names. |
| `InvitationsCollection` | Reads invitations by email or status to verify persistence and select fixtures for subsequent scenarios. |
| `UsersCollection` | Reads users by email or status, including the deleted-user fixture used for reinvitation. |
| `PipelineContext` | Records the user created by the main acceptance flow so deletion targets only that run's user. |
| `UserConfig` | Supplies the authenticated user's email for the existing-user conflict scenario. |
| `BaseTest` | Provides the shared test foundation inherited by the suite. |

## Execution Model

`@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` makes the order part of the test design. The sequence begins with basic invitation state transitions, proceeds through user lifecycle behavior, and ends with editing and listing scenarios.

```mermaid
flowchart TD
    Start["Start"] --> Create["Create invitation"]
    Create --> Accept["Accept pending invitation"]
    Accept --> RejectAccepted["Reject second acceptance"]
    RejectAccepted --> Revoke["Create and revoke invitation"]
    Revoke --> RejectRevoked["Reject acceptance of revoked invitation"]
    RejectRevoked --> Existing["Reject invitation for existing user"]
    Existing --> Delete["Delete test-created user"]
    Delete --> Reinvite["Invite deleted user"]
    Reinvite --> EditCreate["Create invitation for editing"]
    EditCreate --> EditAccept["Accept user for editing"]
    EditAccept --> Edit["Update valid and invalid names"]
    Edit --> Listing["List and revoke pending invitation"]
    Listing --> Cleanup["Run cleanup"]
    Cleanup --> Finish["Finish"]
```

Because later tests select records by status, the environment must contain the expected test data at each stage. The suite uses assumptions to skip dependent tests when an earlier setup step failed, rather than reporting misleading secondary failures.

## Invitation Lifecycle Scenarios

### Creation And Persistence

`testInviteUser` creates a request with `InvitationGenerator.newUserInvitationRequest()` and submits it through `InvitationApi.inviteUser`. It then finds the invitation by email in `InvitationsCollection`.

The test requires the database record to exist and compares the API object with the persisted object using recursive comparison. The three timestamp fields are excluded from the structural comparison and then checked separately:

- `createdAt` must be within one second of the database value.
- `expiresAt` must be within one second of the database value.
- `updatedAt` is excluded because it may legitimately differ during persistence.

This checks both the response contract and the write path without requiring exact timestamp equality.

### Acceptance And Accepted-State Protection

`testAcceptInvitation` selects a pending invitation, creates an acceptance request, and calls `InvitationApi.acceptInvitation`. The returned email must match the invitation email. The new user ID and email are stored in `PipelineContext` for run-specific cleanup.

`testAcceptAcceptedInvitation` selects an accepted invitation and attempts to accept it again. The response must equal the conflict object generated by `InvitationGenerator.alreadyAcceptedResponse()`. This verifies that acceptance is not idempotently reprocessed as a new user operation.

### Revocation And Revoked-State Protection

`testRevokeInvitation` creates an invitation, revokes it, and reads it back by email. The persisted status must be `REVOKED`.

`testAcceptRevokedInvitation` selects a revoked invitation and attempts acceptance. The response must equal `InvitationGenerator.invitationRevokedResponse()`. Together, these tests verify the revocation transition and the guard that prevents a revoked invitation from being consumed.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> ACCEPTED: accept invitation
    PENDING --> REVOKED: revoke invitation
    ACCEPTED --> ACCEPTED: reject second acceptance
    REVOKED --> REVOKED: reject acceptance
```

### Existing And Deleted Users

`testInviteActiveUser` targets the authenticated user obtained from `UserConfig.getEmail()`. This is intentional: the users collection is global across tenants, so selecting an arbitrary active user could return a user from another tenant who is valid to invite. Targeting the authenticated user guarantees that the user is already a member of the current tenant.

The attempted invitation must return the generated existing-user conflict response.

`testDeleteUser` deletes the user recorded in `PipelineContext`. If that state is unavailable, it creates and accepts a throwaway user with `inviteAndAcceptUser()` and deletes that user instead. The delete operation must return HTTP 204, and a subsequent lookup must show the user with status `DELETED`.

`testInviteDeletedUser` selects a deleted user and invites that email again. The new invitation must be `PENDING` and must preserve the deleted user's email. This confirms that deletion prevents active membership while allowing a later invitation.

## User Editing Scenarios

The editing flow uses static fields to carry the invitation, accepted user, and current name values between ordered tests. The flow is tagged with `feature` and `users`.

1. `testInviteUserToEdit` creates a pending invitation and stores it in `editInvitation`.
2. `testAcceptInvitationOfUserToEdit` accepts that invitation, stores the response in `editUser`, and captures the original name values. It verifies the invited email and confirms that the user is active.
3. `testUpdateUserName` sends a generated update request. The response must identify the same user, contain the new names, and preserve email, roles, and active status. A subsequent read verifies persistence.
4. `testUpdateUserNameLongest` sends only a 128-character first name. The last name must remain unchanged, demonstrating partial-update behavior and the accepted upper boundary.
5. `testUpdateUserNameTooLong` sends a 129-character first name. The response must have code `VALIDATION_ERROR` and mention `firstName`. A subsequent read confirms that neither name changed.

The `requireEditUser` helper uses `assumeTrue` to skip the dependent editing tests if the acceptance setup did not produce a user.

```mermaid
sequenceDiagram
    participant Test as User Invitations Test
    participant Invitation as Invitation API
    participant User as User API
    participant Store as User Persistence
    Test->>Invitation: Create invitation
    Invitation-->>Test: Pending invitation
    Test->>Invitation: Accept invitation
    Invitation-->>Test: Active user
    Test->>User: Update first and last names
    User->>Store: Persist editable fields
    Store-->>User: Updated user
    User-->>Test: Updated response
    Test->>User: Fetch user
    User->>Store: Read user
    Store-->>User: Current user
    User-->>Test: Verify persisted names
```

Email, roles, and status are explicitly treated as non-editable by the test. The boundary test also documents that omitted fields are left unchanged rather than overwritten with null.

## Invitation Listing And Resend Scenarios

`testListPendingInvitation` creates and stores a pending invitation in `listedInvitation`. It requests page zero with a size of 20 and verifies that:

- The response page is zero.
- The response size is 20.
- The total element count is positive.
- The created invitation appears when all pages are traversed.
- Its status, email, roles, and expiry match the creation response.

The private `listAllInvitations` helper repeatedly requests pages of 100 items, increments the page index, and stops when `hasNext` is false. This avoids assuming that the shared tenant has only one page of pending invitations.

`testListInvitationsPageSize` requests page zero with size one. It verifies that exactly one item is returned, that the requested size is echoed, and that `totalPages` equals `totalElements` when there is one item per page. `hasNext` is expected to be true only when more than one invitation exists.

`testResendUnexpiredInvitationRefused` attempts to resend the newly created, non-expired invitation. The expected result is HTTP 409. The test captures the contract that only expired pending invitations can be resent; the end-to-end suite does not artificially age an invitation.

`testRevokedInvitationNotListed` revokes the stored listing fixture and confirms that its ID is absent from the complete invitation list. The tested listing behavior excludes revoked and accepted invitations rather than displaying them with those statuses.

## Cleanup And Failure Recovery

The `@AfterAll` method is designed to remove resources even when a later assertion fails:

- If the editing user was accepted, it is deleted.
- Otherwise, if an editing invitation exists, the suite attempts to revoke it.
- If the listing invitation exists and was not already revoked, the suite attempts to revoke it.

Cleanup calls use the attempt-style API methods where appropriate because cleanup should continue when a resource is already absent or already transitioned. The main acceptance flow additionally records its own user in `PipelineContext`, preventing the delete phase from selecting and removing a pre-existing administrator account.

The suite's cleanup is intentionally conservative. It deletes users created by the current run and revokes invitations created by the current run, while leaving shared administrators and unrelated tenant data available to other tests.

## State And Isolation Considerations

Although the class is organized as one ordered workflow, it contains several safeguards for shared environments:

- Generated invitation requests create unique scenario data.
- The authenticated user's email is used for the existing-user conflict, avoiding an ambiguous global user lookup.
- The accepted user's identity is published to `PipelineContext` before deletion.
- Static scenario fields identify resources created by the editing and listing sections.
- Assumptions stop dependent assertions when their prerequisite resource was not created.
- Database reads verify server state rather than relying only on in-memory API responses.

The suite still relies on a tenant with usable invitation and user configuration, and on the preceding ordered tests having produced the statuses selected by later tests. Parallel execution of methods in this class would violate those assumptions and should not be enabled.

## Failure Diagnosis

| Failure area | Likely indication |
| --- | --- |
| Creation or persistence | API response and database invitation differ, or no invitation is found by email. |
| Timestamp handling | `createdAt` or `expiresAt` differs by more than one second. |
| Acceptance | No pending invitation exists, or the accepted email does not match. |
| State guards | An accepted or revoked invitation is accepted instead of returning the expected conflict. |
| Existing-user protection | The authenticated user is absent, or the conflict payload does not match. |
| User deletion | Delete does not return 204, or the user is not marked `DELETED`. |
| User editing | Editable names are not persisted, non-editable fields change, or partial updates clear the other name. |
| Validation boundary | The 128-character name is rejected, or the 129-character name mutates the user. |
| Listing | The created invitation is missing, pagination metadata is inconsistent, or a revoked invitation remains visible. |
| Resend behavior | A fresh pending invitation is resent instead of returning 409. |

## Summary

The User Invitation Tests module is an end-to-end contract suite for invitation-driven user management. It combines API-level actions with persistence-level checks and deliberately exercises both successful and rejected transitions. Its ordered design models the lifecycle of a user invitation, while its generated fixtures, assumptions, pipeline-scoped cleanup, and explicit boundary assertions make failures more actionable in a shared test tenant.
