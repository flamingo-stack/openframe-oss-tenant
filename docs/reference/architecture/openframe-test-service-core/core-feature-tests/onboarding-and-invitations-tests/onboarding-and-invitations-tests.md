# Onboarding And Invitations Tests

## Purpose

The Onboarding And Invitations Tests module is an end-to-end test slice in the `openframe-test-service-core` library. It validates two related SaaS workflows exposed through the OpenFrame test service:

- the signed-in administrator's Personal Get Started onboarding progress
- the invitation lifecycle for tenant users, including acceptance, revocation, deletion, re-invitation, listing, resend rules, and user editing

The tests are supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core` at version `7.0.11` and are run by this repository's `openframe-test` service.

## Scope And Test Files

| Area | Test file | Main responsibility |
| --- | --- | --- |
| Onboarding | [Onboarding Tests](onboarding-and-invitations-tests/onboarding-tests/onboarding-tests.md) | Verifies read, reset, step completion, finish, skip, tour-dialog, timestamp, idempotency, validation, and state restoration behavior. |
| Invitations and users | [Invitation Tests](onboarding-and-invitations-tests/invitation-tests/invitation-tests.md) | Verifies invitation persistence and status transitions, acceptance conflicts, user lifecycle, user editing validation, pagination, resend behavior, and cleanup. |

## Architecture Overview

The module is an integration boundary rather than a standalone domain service. Each test drives an API facade, then checks the returned contract against either a subsequent API read or a database collection. Shared test context preserves identities created during a run so cleanup can remove only test-owned data.

```mermaid
flowchart LR
    Runner["JUnit Test Runner"] --> Onboarding["Onboarding Tests"]
    Runner --> Invitations["Invitation Tests"]
    Onboarding --> OnboardingApi["OnboardingApi"]
    Invitations --> InvitationApi["InvitationApi"]
    Invitations --> UserApi["UserApi"]
    OnboardingApi --> GraphQL["Onboarding GraphQL API"]
    InvitationApi --> UserApi
    InvitationApi --> InvitationService["Invitation API"]
    UserApi --> UserService["User API"]
    InvitationService --> InvitationStore["Invitations Collection"]
    UserService --> UserStore["Users Collection"]
    Invitations --> Pipeline["Pipeline Context"]
    Pipeline --> Cleanup["After-All Cleanup"]
```

## Execution Model

Both test classes extend `BaseTest` and use JUnit 5 ordered execution. The order is intentional: later cases depend on state established by earlier cases, while assumptions prevent cascading failures when a prerequisite was not created.

### Onboarding Execution

1. Read and retain the user's original progress.
2. Reset to a clean state.
3. Complete all supported user steps individually and verify idempotency.
4. Reject a tenant-only setup step.
5. Finish the flow and verify completion timestamp stability.
6. Reset the finished state.
7. Skip midway and verify skipped timestamp stability.
8. Reset the skipped state.
9. Set and overwrite the tour-dialog identifier.
10. Restore the original progress, including flags, timestamps' presence, steps, and dialog identifier.

An `@AfterAll` fallback repeats restoration through non-throwing API methods if execution stops before the explicit restoration test.

### Invitation Execution

1. Create and persist an invitation, then compare API and database representations.
2. Accept it and publish the created user identity into `PipelineContext`.
3. Verify already-accepted and revoked invitation conflicts.
4. Verify active-user conflict, deletion, and re-invitation of a deleted user.
5. Create a user specifically for edit tests and verify mutable and immutable fields.
6. Validate the 128-character first-name boundary and reject 129 characters without mutation.
7. List a pending invitation, verify pagination, and reject resend of an unexpired invitation.
8. Revoke the listed invitation and verify it is excluded from listing.
9. Remove accepted users or revoke pending invitations in `@AfterAll` cleanup.

## State And Isolation Guarantees

- Onboarding stores the initial `UserOnboardingProgress` and does not mutate anything until that state has been read successfully.
- Onboarding stage guards (`CLEAN`, `ALL_STEPS`, `FINISHED`, and `SKIPPED`) make ordering assumptions explicit.
- Timestamp assertions allow two minutes of local/server clock skew and compare persisted values at millisecond precision when checking API-read consistency.
- Invitation tests use generated email addresses and generated request payloads.
- The accepted user ID is recorded in `PipelineContext`, preventing cleanup from deleting unrelated shared administrators.
- Invitation listing is paged until `hasNext` is false, so assertions work when the tenant contains multiple pages.
- Cleanup methods use non-throwing attempts where possible, allowing teardown to recover from partial failures.

## Contract Coverage

### Onboarding Contracts

The onboarding tests cover the distinction between:

- completing an individual step and finishing the entire flow
- user onboarding steps and tenant initial-setup steps
- `completed` or `skipped` flags and their corresponding timestamps
- a mutation response and a fresh read of persisted progress
- first-write timestamps and idempotent repeated mutations
- reset behavior for clean, finished, skipped, and tour-started states

### Invitation And User Contracts

The invitation tests cover:

- pending invitation creation and persistence
- acceptance and conflict responses for accepted or revoked invitations
- active-user conflict and deleted-user re-invitation
- invitation revocation and exclusion from active invitation listings
- pagination metadata and page-size behavior
- resend restrictions for unexpired invitations
- accepted-user editing, immutable email and role fields, and active status preservation
- validation at the 128-character first-name boundary

## Dependencies And Provenance

The test implementations and their API, DTO, generator, collection, and context dependencies come from the OpenFrame OSS Library source:

- [OnboardingTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OnboardingTest.java)
- [UserInvitationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/UserInvitationsTest.java)

The module consumes the test-service runtime and shared test infrastructure rather than publishing a separate API. Its assertions document externally observable behavior of onboarding, invitation, and user-management endpoints.

## Diagnostic Guidance

When a test fails, inspect the first failed ordered case in its class. Later cases may be skipped deliberately because their prerequisite state was not established. For onboarding failures, compare the mutation response with the immediately following read and inspect timestamp precision or clock skew. For invitation failures, inspect the invitation status in the database, the identity stored in `PipelineContext`, and whether cleanup from a prior interrupted run left pending or deleted records.

For detailed behavior and test-by-test assertions, see [Onboarding Tests](onboarding-and-invitations-tests/onboarding-tests/onboarding-tests.md) and [Invitation Tests](onboarding-and-invitations-tests/invitation-tests/invitation-tests.md). These are the complete generated child documents for the module.
