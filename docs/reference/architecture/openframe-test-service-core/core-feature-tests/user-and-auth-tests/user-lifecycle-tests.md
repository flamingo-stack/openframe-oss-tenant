# User Lifecycle Tests

The User Lifecycle Tests module is an ordered JUnit 5 integration-test suite for user retrieval, invitation-based account creation, authentication, tenant-ownership transfer, authorization boundaries, deletion state, and cleanup. It is implemented by `UserTest` in the OpenFrame OSS Library test service and runs as part of the OSS user feature tests.

The suite is tagged `oss` and `users`. Individual scenarios are additionally tagged by capability, such as `feature`, `read`, `negative`, `delete`, and `needs-registered-tenant`.

## Purpose and Scope

User Lifecycle Tests verify the behavior of the user-management API across these lifecycle stages:

- Reading the user collection and an individual user.
- Confirming that the suite identity is an active tenant owner.
- Transferring tenant ownership to another active administrator and transferring it back.
- Rejecting invalid ownership-transfer targets, including unknown, pending, and deleted users.
- Rejecting ownership transfer by an administrator who is not the owner.
- Creating an active throwaway administrator through invitation acceptance.
- Deleting the throwaway administrator and checking its resulting `DELETED` status.
- Restoring temporary state in an `AfterAll` cleanup hook.

The suite does not currently enforce the owner-deletion rule because `testDeleteOwner` is disabled until the corresponding deletion behavior is implemented.

## Module Location and Ownership

The module is the User Lifecycle Tests child of the User And Auth Tests area in `openframe-test-service-core`:

```text
openframe-test-service-core
└── core-feature-tests
    └── user-and-auth-tests
        └── user-lifecycle-tests
            └── UserTest
```

The implementation source is maintained in the OpenFrame OSS Library:

- [UserTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/UserTest.java)

The test is executed by this repository's `openframe/services/openframe-test` service through the library artifact `com.openframe.oss:openframe-test-service-core`.

## Architecture Overview

`UserTest` is a scenario layer rather than a direct HTTP implementation. It composes API helpers, authentication flow utilities, DTOs, configuration, and pipeline context checks.

```mermaid
flowchart LR
    Suite["User Lifecycle Tests"] --> UserApi["UserApi"]
    Suite --> InvitationApi["InvitationApi"]
    Suite --> AuthFlow["AuthFlow"]
    Suite --> Context["PipelineContext"]
    Suite --> Generators["InvitationGenerator"]
    Suite --> Assertions["JUnit and AssertJ"]
    UserApi --> UserService["User Management API"]
    InvitationApi --> InvitationService["Invitation API"]
    AuthFlow --> AuthService["Authentication API"]
    Context --> Pipeline["Pipeline Tenant State"]
```

### Collaborating Components

| Component | Responsibility in the suite |
| --- | --- |
| `UserTest` | Defines ordered scenarios, stores cross-test state, asserts outcomes, and performs cleanup. |
| `UserApi` | Lists users, retrieves the current user, retrieves a user by ID, deletes users, and attempts or performs ownership transfer. It also supports calls with an explicit cookie set. |
| `InvitationApi` | Creates invitations, accepts invitations, and revokes pending invitations. |
| `AuthFlow` | Logs in the throwaway administrator and returns authentication cookies, including the `access_token` cookie expected by the suite. |
| `InvitationGenerator` | Produces invitation and invitation-acceptance request data. |
| `PipelineContext` | Indicates whether the test is running against a pipeline-registered tenant. |
| `UserConfig` | Supplies the configured password and domain needed for throwaway-user login. |
| `BaseTest` | Provides the shared test foundation inherited by `UserTest`. |
| User and invitation DTOs | Represent users, roles, statuses, invitations, acceptance responses, and error responses. |

## Test State Model

The class uses static state because ordered tests build on one another. This makes the suite a scenario workflow rather than a set of fully independent tests.

```mermaid
stateDiagram-v2
    [*] --> OwnerUnknown
    OwnerUnknown --> OwnerConfirmed: suite user is owner
    OwnerConfirmed --> PendingInviteCreated: pending target scenario
    PendingInviteCreated --> OwnerConfirmed: invitation revoked
    OwnerConfirmed --> ThrowawayAdminCreated: invitation accepted and login succeeds
    ThrowawayAdminCreated --> TemporaryOwner: ownership transferred
    TemporaryOwner --> OwnerConfirmed: ownership transferred back
    OwnerConfirmed --> ThrowawayDeleted: throwaway admin deleted
    ThrowawayDeleted --> [*]: cleanup complete
```

The principal state variables are:

- `ownerId`: ID of the suite's original owner identity.
- `ownerRoles`: original role collection, used to verify that rejected operations do not mutate the owner.
- `pendingInvitation`: temporary invitation used to test a pending invitee as a transfer target.
- `throwaway`: the temporary user created from an invitation.
- `throwawayCookies`: authenticated session cookies for the temporary administrator.
- `ownershipAway`: records whether ownership is temporarily held by the throwaway administrator.

## Ordered Scenario Flow

The class uses `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)`. The order is significant because later scenarios use identifiers and authentication state established earlier.

### Read and Baseline Scenarios

1. **List users** (`Order(1)`) calls `UserApi.getUsers()` and requires every returned user to have a non-empty ID, email, first name, last name, and roles. It also requires a non-null status and update timestamp.
2. **Get user** (`Order(2)`) lists users, retrieves the first user by ID, and requires the result to equal the listed DTO.
3. **Check that Owner User cannot be deleted** (`Order(3)`) is disabled. If enabled in the future, it will expect a `409` response and an unchanged active owner.
4. **The suite's user is the tenant owner** (`Order(4)`) resolves the current identity with `UserApi.me()`, fetches the full user, and stores the owner ID and roles after confirming the user is active and has the `OWNER` role.

### Ownership Validation Scenarios

5. **Transferring ownership to yourself changes nothing** (`Order(5)`) expects a `204` no-op and verifies that the owner's roles remain unchanged.
6. **Transferring ownership to an unknown user is not found** (`Order(6)`) uses a random UUID and expects `404`, error code `USER_NOT_FOUND`, a message containing that ID, and no owner-role mutation.
7. **Transferring ownership to a pending invitee is refused** (`Order(7)`) creates an invitation without accepting it. Because the invitation ID does not identify an existing user account, the transfer must return `404` with `USER_NOT_FOUND`. The invitation is revoked immediately after the assertions.

### Temporary Administrator and Transfer Scenarios

8. **Create a throwaway admin to transfer ownership with** (`Order(8)`) invites and accepts a generated user, verifies that the resulting account is active with exactly `ADMIN`, then logs in and stores the returned cookies.
9. **An admin who is not the owner cannot transfer ownership** (`Order(9)`) uses the throwaway administrator's cookies. It expects `403`, error code `FORBIDDEN`, message `Access denied`, and unchanged administrator roles.
10. **The owner transfers ownership to an admin** (`Order(10)`) runs only when `PipelineContext.hasRegisteredTenant()` is true. It transfers ownership to the throwaway administrator and verifies that the new owner has exactly `OWNER`, the former owner has exactly `ADMIN`, and the demoted identity can no longer transfer ownership.
11. **The new owner transfers ownership back** (`Order(11)`) also requires a registered tenant and a successful prior transfer. It deliberately performs a fresh login because the earlier session token was issued while the throwaway user was only an administrator. It then transfers ownership back and verifies both role sets.

### Deletion and Invalid Target Scenarios

12. **Transferring ownership to a deleted user is refused** (`Order(12)`) deletes the throwaway administrator, confirms a `DELETED` status, and expects transfer to return `403` with error code `OPERATION_NOT_ALLOWED` and the message `Ownership can only be transferred to an active user`.

## Ownership Transfer Contract

The suite establishes the following behavioral contract for ownership transfer:

| Target or caller condition | Expected result |
| --- | --- |
| Current owner transfers to self | `204`, no role change |
| Current owner targets an unknown ID | `404`, `USER_NOT_FOUND` |
| Current owner targets a pending invitation ID | `404`, `USER_NOT_FOUND` |
| Non-owner administrator attempts transfer | `403`, `FORBIDDEN` |
| Owner transfers to an active administrator | Transfer succeeds; target becomes only `OWNER`, source becomes only `ADMIN` |
| New owner transfers back using a newly issued session | Transfer succeeds; original owner is restored |
| Owner targets a deleted user | `403`, `OPERATION_NOT_ALLOWED` |

The tests use exact role collections for transfer outcomes. This is stronger than merely checking that a user contains the expected role: it verifies that ownership transfer also removes the prior role set.

## Data Flow

```mermaid
sequenceDiagram
    participant Test as User Lifecycle Tests
    participant User as UserApi
    participant Invite as InvitationApi
    participant Auth as AuthFlow
    participant Service as User and Auth Services

    Test->>User: List or retrieve users
    User->>Service: User request
    Service-->>User: User DTOs
    User-->>Test: Users and status
    Test->>Invite: Create invitation
    Invite->>Service: Invitation request
    Service-->>Invite: Invitation
    Invite-->>Test: Pending invitation
    Test->>Invite: Accept invitation
    Invite->>Service: Acceptance request
    Service-->>Invite: Active user
    Invite-->>Test: Throwaway user
    Test->>Auth: Login throwaway user
    Auth->>Service: Credentials
    Service-->>Auth: Session cookies
    Auth-->>Test: Access token cookie
    Test->>User: Transfer ownership with session
    User->>Service: Ownership request
    Service-->>User: HTTP status and error or success
    User-->>Test: Transfer result
```

## Preconditions and Assumptions

The suite uses JUnit assumptions to avoid reporting dependent scenarios as failures when an earlier prerequisite was not established:

- `requireOwner()` skips dependent scenarios if the suite user was not confirmed as an owner.
- `requireThrowaway()` skips dependent scenarios if the temporary administrator was not created and authenticated.
- `PipelineContext.hasRegisteredTenant()` gates scenarios that demote the configured tenant owner. This prevents ownership mutation on environments where the test cannot safely restore the original state.
- `ownershipAway` gates the ownership-return scenario and records whether cleanup must use the temporary owner session.

These assumptions preserve the intended order and make prerequisite failures visible through skipped dependent tests rather than misleading authorization failures.

## Cleanup and Isolation

`cleanup()` runs after the class completes:

1. If ownership remains with the throwaway administrator, it logs in as that administrator and transfers ownership back to `ownerId`.
2. If a pending invitation remains, it attempts to revoke the invitation.
3. If a throwaway user exists, it deletes that user.

The cleanup is intentionally defensive. Each action is conditional on the corresponding static state, so a failure or skip during setup does not cause cleanup to dereference an absent object. The ownership restoration step is especially important because the suite temporarily changes tenant authority.

## Failure Diagnostics

Assertions provide descriptive messages for the main invariants, including:

- Required user fields and timestamps.
- Expected HTTP status codes.
- Expected error codes and messages.
- Role preservation after rejected operations.
- Exact role transitions during successful transfer.
- Active and deleted user statuses.

When a prerequisite is unavailable, assumption messages identify the preceding scenario that established it. For example, ownership-dependent tests identify the owner-confirmation scenario, while the ownership-return test identifies the initial transfer scenario.

## Extension Guidance

When adding scenarios to User Lifecycle Tests:

- Preserve the explicit order when a scenario consumes IDs, cookies, invitations, or role state from an earlier test.
- Use generated throwaway data and clean it up in `cleanup()`.
- Avoid transferring ownership on unregistered or shared tenants unless the scenario can restore the original owner.
- Use a fresh login when a role change invalidates or makes stale an authorization token.
- Assert both the HTTP response and the persisted user state when an operation changes lifecycle state.
- Use exact error codes and messages only where they are part of the intended API contract.
- Keep negative cases from mutating shared state, or explicitly restore that state before the next ordered test.

## Related Test Coverage

The surrounding `user-and-auth-tests` area contains separate coverage for authentication tokens, password reset, and user invitations. User Lifecycle Tests focuses on the user resource and tenant ownership transitions, while those neighboring scenarios cover authentication and invitation behavior in greater depth.
