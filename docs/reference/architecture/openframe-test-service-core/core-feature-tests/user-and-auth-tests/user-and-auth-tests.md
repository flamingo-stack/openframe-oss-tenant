# User And Auth Tests

## Purpose

The User And Auth Tests module is an end-to-end regression suite for tenant identity, authentication sessions, password recovery, user lifecycle, tenant ownership, and invitation workflows. It runs in the OpenFrame test service and exercises the public APIs while validating selected persistence state in Redis and MongoDB.

The module is implemented by four JUnit 5 test classes from the pinned OpenFrame OSS Library test artifact `com.openframe.oss:openframe-test-service-core:7.0.11`:

- `AuthTokensTest` validates access-token refresh and logout behavior.
- `ResetPasswordTest` validates password-reset tokens, confirmation, and invalid-token handling.
- `UserInvitationsTest` validates invitation creation, acceptance, revocation, listing, resend rules, user editing, and cleanup.
- `UserTest` validates user reads, owner-only tenant ownership transfer, authorization failures, and deleted-user behavior.

Source files are maintained in the library repository and are linked from each sub-module page.

## Architectural Context

The suite sits at the boundary between the OpenFrame test runner, API clients, authentication helpers, and tenant persistence. Tests generally arrange a user or invitation, invoke an API operation, and assert both the response contract and the resulting authenticated or stored state.

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Tests["User And Auth Tests"]
    Tests --> Auth["Auth API and Auth Flow"]
    Tests --> Users["User API"]
    Tests --> Invitations["Invitation API"]
    Tests --> Redis["Redis Reset-Token Store"]
    Tests --> Mongo["MongoDB User and Invitation Collections"]
    Auth --> Tenant["Tenant Discovery"]
    Users --> Tenant
    Invitations --> Tenant
    Tests --> Assertions["AssertJ Assertions and JUnit Assumptions"]
```

The test classes inherit from `BaseTest`, which supplies the common test-service setup. API clients and generators create protocol requests and translate responses into DTOs. `UserConfig` supplies the configured test identity, while `PipelineContext` carries run-local state needed for safe cleanup and pipeline-specific ownership scenarios.

## Test Boundaries and Dependencies

| Concern | Primary collaborators | What is verified |
| --- | --- | --- |
| Session authentication | `AuthFlow`, `AuthApi`, `UserApi`, `AuthHelper` | Cookies change on refresh, authenticated state remains valid, and logout invalidates refresh attempts |
| Password recovery | `UserApi`, `Redis`, `AuthGenerator` | Reset tokens are issued and consumed, and invalid tokens return the expected error |
| Invitations | `InvitationApi`, `InvitationGenerator`, `InvitationsCollection`, `UsersCollection` | Invitation state transitions, pagination, expiry rules, conflicts, and tenant-scoped user effects |
| User lifecycle | `UserApi`, `InvitationApi`, `AuthFlow` | User reads, edits, deletion, status transitions, and invitation of deleted users |
| Ownership | `UserApi`, `AuthFlow`, `PipelineContext` | Only the owner transfers ownership, active admins can become owners, and ownership can be restored |
| Assertions | AssertJ, JUnit tags, ordered tests, assumptions | Stable contracts, conditional execution, and dependency-aware test sequencing |

## Test Data and State Management

The suite uses deliberately created throwaway users and invitations for mutating scenarios. Ordered tests in `UserInvitationsTest` and `UserTest` pass state through static fields and use assumptions when an earlier prerequisite failed. This prevents follow-on tests from producing misleading failures.

Cleanup is part of the module's design:

- `UserInvitationsTest.cleanup()` revokes unfinished invitations and deletes an accepted throwaway user.
- `UserTest.cleanup()` restores tenant ownership, revokes pending invitations, and deletes the temporary admin.
- Tests use `PipelineContext` to identify the user created by the current run rather than deleting a pre-existing administrator.

Because some ownership tests demote the configured owner, they run only when `PipelineContext.hasRegisteredTenant()` is true. The disabled owner-deletion test documents a pending product rule and is not an active assertion.

## Sub-Module Documentation

The detailed test responsibilities are split into the following pages:

- [Authentication Token Tests](authentication-token-tests.md)
- [Password Reset Tests](password-reset-tests.md)
- [User Invitation Tests](user-invitation-tests.md)
- [User Lifecycle Tests](user-lifecycle-tests.md)

## Execution Model

Tests are selected with JUnit tags such as `oss`, `feature`, `token`, `logout`, `reset`, `invitations`, `users`, `read`, `delete`, `negative`, and `needs-registered-tenant`. `UserInvitationsTest` and `UserTest` use `@TestMethodOrder(OrderAnnotation.class)` because later cases depend on entities created by earlier cases.

A typical authentication path is:

```mermaid
sequenceDiagram
    participant Test as "Test Case"
    participant Flow as "Auth Flow"
    participant API as "Auth API"
    participant User as "User API"

    Test->>Flow: Login configured user
    Flow-->>Test: Existing auth cookies
    Test->>API: Refresh or logout cookies
    API-->>Test: New or cleared cookies
    Test->>User: Request current user
    User-->>Test: Authentication state
    Test->>Test: Assert token or status contract
```

## Source and Versioning

The four test classes are supplied by the OpenFrame OSS Library at version `7.0.11`. Their source links are preserved in the detailed pages because this repository runs the library-provided tests through the OpenFrame test service.

## Operational Considerations

The suite assumes a configured tenant, test user credentials, reachable OpenFrame APIs, and the backing Redis and MongoDB services used by the test helpers. Tests that inspect database state are intentionally stronger than API-only checks, but they also require test data isolation and permission to read the relevant collections.

When diagnosing failures, start with the ordered prerequisite test named in an assumption message, then inspect whether cleanup from a previous run left pending invitations, deleted users, or changed ownership behind. Avoid running destructive ownership and deletion cases against a shared production tenant.
