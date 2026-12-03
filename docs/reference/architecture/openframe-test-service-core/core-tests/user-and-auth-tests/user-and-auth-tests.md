# User And Auth Tests

## Purpose

The User And Auth Tests module is an end-to-end test suite for tenant user management, authentication tokens, invitations, password recovery, and tenant ownership. It is implemented in the OpenFrame OSS Library's `openframe-test-service-core` artifact and executed by this repository's `openframe/services/openframe-test` service.

The suite validates both successful and rejected operations through the public test APIs. Where appropriate, it cross-checks API responses against MongoDB or Redis state, and it creates temporary users and invitations so that the tests exercise realistic tenant lifecycle behavior.

The implementation is supplied by `com.openframe.oss:openframe-test-service-core` version `7.0.11`, pinned by this repository.

## Scope And Components

| Test Component | Responsibility | Source |
| --- | --- | --- |
| `AdminFixtureTest` | Creates one pipeline-scoped ADMIN fixture before functional tests and removes it during teardown. | [AdminFixtureTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AdminFixtureTest.java) |
| `AuthTokensTest` | Verifies access-token refresh and logout, both with and without an explicit tenant identifier. | [AuthTokensTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AuthTokensTest.java) |
| `ResetPasswordTest` | Verifies reset-token consumption and rejection of invalid reset tokens. | [ResetPasswordTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ResetPasswordTest.java) |
| `UserInvitationsTest` | Verifies invitation creation, acceptance, revocation, listing, resending constraints, user editing, and cleanup. | [UserInvitationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/UserInvitationsTest.java) |
| `UserTest` | Verifies user listing and retrieval, role behavior, tenant ownership transfer, authorization failures, and deleted-user constraints. | [UserTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/UserTest.java) |

## Architecture Overview

The tests run at the boundary between the test runner, tenant-facing APIs, authentication state, and persistence stores. The test classes are thin scenarios: generators create request data, API clients issue requests, and DTOs or persistence helpers provide typed assertions.

```mermaid
flowchart LR
    Runner["OpenFrame Test Runner"] --> Classes["User And Auth Test Classes"]
    Classes --> Auth["AuthApi and AuthFlow"]
    Classes --> Users["UserApi"]
    Classes --> Invitations["InvitationApi"]
    Classes --> Tenant["TenantApi"]
    Classes --> Redis["Redis Reset Token Store"]
    Classes --> Mongo["MongoDB User and Invitation Collections"]
    Auth --> Gateway["Tenant Authentication Endpoints"]
    Users --> Gateway
    Invitations --> Gateway
    Tenant --> Gateway
    Gateway --> Services["Authorization and User Services"]
    Services --> Mongo
    Services --> Redis
```

## Test Lifecycle

The suite combines independent tests with deliberately ordered scenarios. `AuthTokensTest` and `ResetPasswordTest` perform focused operations around the configured test user. `UserInvitationsTest` and `UserTest` use JUnit method ordering because later cases depend on users or invitations created by earlier cases.

```mermaid
flowchart TD
    Start["Start Test Pipeline"] --> Fixture["Create Pipeline ADMIN Fixture"]
    Fixture --> AuthCases["Run Token and Password Cases"]
    AuthCases --> InvitationCases["Run Ordered Invitation Cases"]
    InvitationCases --> UserCases["Run Ordered User and Ownership Cases"]
    UserCases --> Cleanup["Delete Temporary Users and Revoke Invitations"]
    Cleanup --> FixtureCleanup["Delete Pipeline ADMIN Fixture"]
    FixtureCleanup --> End["End Test Pipeline"]
```

The exact execution order is controlled by the pipeline and test tags rather than inferred from class discovery. `AdminFixtureTest` exposes `admin-setup` and `admin-teardown` tags, while the functional classes use tags such as `oss`, `feature`, `token`, `logout`, `invitations`, `users`, `delete`, and `negative`.

## Shared Test Contracts

### Authentication State

The authentication scenarios use `UserConfig` for the configured test identity and `AuthFlow.login` to obtain cookie-based authentication state. `AuthHelper.setCookies` installs refreshed cookies before calling `UserApi.me`, allowing the suite to verify that the new access token is usable.

The suite intentionally tests both API forms that accept a tenant identifier and forms that infer tenant context from the authenticated session. A successful refresh must return cookies different from the original cookies and must leave the session authenticated. A successful logout must return cleared cookies, and attempting to refresh with the old cookies must return HTTP `401`.

### Temporary Data And Pipeline Context

`PipelineContext` records resources created for the current run. The admin fixture stores its user identifier and email there, and `UserInvitationsTest` stores the accepted invitation user there. This prevents cleanup from deleting an unrelated administrator or a pre-existing tenant member.

The tests also use class-level state for ordered scenarios. For example, `UserInvitationsTest` retains the invitation and accepted user used by its edit cases, while `UserTest` retains the original owner, a temporary administrator, and ownership-transfer state. Assumptions stop dependent cases cleanly when prerequisite setup fails.

### Response And Persistence Verification

Assertions cover more than HTTP status codes:

- User responses must contain stable identifiers, contact data, roles, status, and update timestamps.
- Invitation API responses are compared with `InvitationsCollection`, including timestamp proximity checks.
- User state is read through `UsersCollection` or `UserApi` after mutations.
- Password reset tokens are obtained from Redis and then consumed through the confirmation API.
- Error payloads are checked for both machine-readable codes and explanatory messages.

## Authentication And Password Coverage

### Access-Token Refresh

`AuthTokensTest` logs in the configured user, discovers the tenant when required, and calls the refresh endpoint. It covers these contracts:

1. Refresh with an explicit tenant identifier returns a new cookie set.
2. Refresh without a tenant identifier also returns a new cookie set.
3. The refreshed cookies authenticate a subsequent `UserApi.me` request.
4. Logout with or without a tenant identifier clears the access-token cookies.
5. Reusing the pre-logout cookies for refresh is rejected with HTTP `401`.

### Password Reset

`ResetPasswordTest` starts a reset for the configured user's email, reads the generated token from Redis, builds a confirmation request, and verifies that the resulting session remains authenticated after the password change. The negative case submits the literal invalid token and compares the returned `ErrorResponse` to the expected invalid-token contract.

The test mutates the in-memory configured user password after confirmation so subsequent login-oriented operations can use the new credential within the scenario.

## Invitation And User Lifecycle Coverage

`UserInvitationsTest` is ordered from `1` through `18` and covers the invitation state machine as well as user editing:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Accepted: accept invitation
    Pending --> Revoked: revoke invitation
    Pending --> Pending: list invitation
    Pending --> Rejected: resend before expiry
    Accepted --> Rejected: accept again
    Revoked --> Rejected: accept again
    Accepted --> Deleted: delete user
    Deleted --> Pending: invite deleted user
```

The primary scenarios are:

- A new invitation is persisted with matching API and database data, including close creation and expiry timestamps.
- A pending invitation can be accepted, while an accepted invitation cannot be accepted again.
- A pending invitation can be revoked, and a revoked invitation cannot be accepted.
- An active user cannot be invited again in the current tenant.
- The accepted user can be deleted and transitions to `DELETED`.
- A deleted user can be invited again.
- A newly accepted user can be edited without changing email, roles, or status.
- A 128-character first name is accepted, while a 129-character first name returns `VALIDATION_ERROR` and leaves stored data unchanged.
- Pending invitations can be paged and listed, while revoked invitations are excluded from the listing.
- Resending a non-expired pending invitation is refused with HTTP `409`, because only expired invitations are eligible for renewal.

The `@AfterAll` cleanup removes the temporary edit user or revokes its invitation, and also revokes any listing invitation left behind by a failed case.

## User Roles And Ownership Coverage

`UserTest` verifies read operations first, then exercises ownership transfer with a temporary administrator:

- Listing users returns complete user records.
- Fetching a user by identifier returns the same record as listing.
- The configured suite user has the `OWNER` role and is active.
- Transferring ownership to the current owner is an accepted no-op with HTTP `204`.
- An unknown target returns `USER_NOT_FOUND` with HTTP `404`.
- A pending invitation identifier is not treated as a user and returns `USER_NOT_FOUND`.
- A newly accepted temporary user receives exactly the `ADMIN` role and can authenticate.
- An administrator without `OWNER` authority receives `FORBIDDEN` with HTTP `403` when attempting a transfer.
- On a pipeline-registered tenant, ownership can move to the temporary administrator and then back to the original owner. The former owner becomes `ADMIN`, and the new owner holds only `OWNER`.
- Ownership cannot be transferred to a deleted user; the service returns `OPERATION_NOT_ALLOWED` with HTTP `403`.

The owner-transfer cases are guarded by `PipelineContext.hasRegisteredTenant()` because they intentionally demote and restore the tenant owner. Cleanup restores ownership if a failure leaves the transfer in progress, revokes pending invitations, and deletes the temporary user.

The owner-deletion test is currently disabled with `@Disabled("Until new logic for delete user implemented")`; it documents an expected future contract rather than an active assertion.

## Pipeline Admin Fixture

`AdminFixtureTest` addresses a cross-test prerequisite: a freshly registered tenant has an `OWNER`, but does not necessarily have an `ADMIN`. The setup test invites and accepts one administrator, asserts that the returned identifier is non-null, and publishes the identifier and email to `PipelineContext`. The teardown test deletes only that recorded fixture and safely does nothing when setup did not create one.

This fixture is separate from the throwaway administrators used by `UserTest`. The separation ensures that ownership tests and other cases can use their own lifecycle while the pipeline-wide administrator remains available for cases that query administrators.

## Failure Isolation And Cleanup

The module is designed for repeatable pipeline execution, but several scenarios intentionally share state within a test class. When a prerequisite is missing, `assumeTrue` skips dependent cases rather than issuing requests with incomplete identifiers. Cleanup methods use non-throwing API variants where available so that a failed assertion does not prevent later cleanup actions.

A failed run may still leave state if the process terminates before `@AfterAll` or pipeline teardown executes. Operators should therefore inspect temporary users, pending invitations, and ownership state before rerunning against a shared tenant.

## Runtime Dependencies

The tests depend on the following logical services and helpers:

| Dependency | Use |
| --- | --- |
| `UserApi` | User lookup, listing, editing, deletion, current-user access, and ownership transfer. |
| `InvitationApi` | Invitation creation, acceptance, revocation, listing, and resend attempts. |
| `AuthApi` and `AuthFlow` | Login, refresh, logout, and authentication-cookie management. |
| `TenantApi` | Tenant discovery for authentication operations that require tenant context. |
| `UserConfig` | Configured test identity and credentials. |
| `PipelineContext` | Run-scoped fixture and registration state. |
| `InvitationsCollection` and `UsersCollection` | Direct persistence checks and lifecycle lookup. |
| `Redis` | Retrieval of password-reset tokens. |
| Request generators and DTOs | Stable request construction and typed response assertions. |

These helpers and the five test classes come from the OpenFrame OSS Library source linked above. This repository supplies the service runtime that executes the tests; it does not redefine the test implementations in the current module.

## Traceability

The module's five core components are:

- `openframe-oss-lib.openframe-test-service-core.src.main.java.com.openframe.test.tests.AdminFixtureTest::AdminFixtureTest`
- `openframe-oss-lib.openframe-test-service-core.src.main.java.com.openframe.test.tests.AuthTokensTest::AuthTokensTest`
- `openframe-oss-lib.openframe-test-service-core.src.main.java.com.openframe.test.tests.ResetPasswordTest::ResetPasswordTest`
- `openframe-oss-lib.openframe-test-service-core.src.main.java.com.openframe.test.tests.UserInvitationsTest::UserInvitationsTest`
- `openframe-oss-lib.openframe-test-service-core.src.main.java.com.openframe.test.tests.UserTest::UserTest`

All source files are pinned to the OpenFrame OSS Library revision shown in the source links. No additional child documentation files are generated because the requested module is a focused five-class test slice rather than a separately modeled child hierarchy.
