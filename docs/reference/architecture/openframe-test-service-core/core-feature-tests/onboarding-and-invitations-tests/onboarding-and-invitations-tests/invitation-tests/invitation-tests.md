# Invitation Tests

## Responsibility

The Invitation Tests class validates tenant invitation and user-management behavior through generated API requests, database-backed checks, and self-cleaning lifecycle operations. It is implemented by `UserInvitationsTest` in the OpenFrame OSS Library.

Source: [UserInvitationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/UserInvitationsTest.java)

## Invitation Lifecycle

```mermaid
flowchart LR
    New["New Invitation"] --> Pending["PENDING"]
    Pending --> Accepted["ACCEPTED"]
    Pending --> Revoked["REVOKED"]
    Accepted --> Conflict["Accept Refused"]
    Revoked --> Conflict
    Deleted["DELETED User"] --> Pending
    Pending --> Listed["Active Listing"]
    Revoked --> Hidden["Excluded From Listing"]
```

The test class verifies both API behavior and persistence. Newly created invitations are looked up by email and compared recursively with the API response, allowing server-generated timestamps to be checked separately with a one-second tolerance.

## Ordered Scenarios

### Creation And Acceptance

A generated invitation request must create a database record. The API and stored invitation must agree on business fields, while creation and expiry timestamps remain close. A pending invitation is then accepted, and the resulting user's ID and email are stored in `PipelineContext` for precise cleanup.

An already accepted invitation must return the generated conflict response rather than creating another user. A newly invited record can also be revoked, after which attempting acceptance must return the revoked-invitation conflict response.

### Existing And Deleted Users

The authenticated user's email is used for the active-user conflict case. This avoids an ambiguity in the global users collection, where a user from another tenant may legitimately be invited. The test then deletes only the user created by this run and verifies a `204` response and `DELETED` status. A deleted user can subsequently be invited again, producing a pending invitation for the same email.

### User Editing

A separate invitation creates the user used by the editing cases. After acceptance, the tests verify that:

- the returned email matches the invitation
- the user is active
- first and last names can be updated
- email and roles remain unchanged
- status remains active
- a `GET` reflects the updated names

A first name of 128 characters is accepted. A first name of 129 characters returns `VALIDATION_ERROR`, identifies `firstName` in the message, and leaves both names unchanged. When only the first name is sent, the service must preserve the last name.

### Listing And Resending

A newly created invitation must appear in the paginated invitation list as pending, with its email, roles, and expiry. The requested page number and size are echoed. A page size of one returns one item and uses total-element count to determine total pages and `hasNext`.

The class deliberately verifies that resending a fresh pending invitation returns HTTP `409`: only expired pending invitations are eligible for resend, and this end-to-end suite does not artificially age records.

Revoking the listed invitation must remove it from active results. The helper `listAllInvitations` follows every page using `hasNext`, preventing a false result when the tenant has more than one page of invitations.

## Cleanup And Isolation

The class uses ordered static fields to track the invitation and user created by each scenario. Its cleanup behavior is:

1. delete the accepted edit user when acceptance succeeded
2. otherwise revoke the edit invitation if only invitation creation succeeded
3. revoke the listed invitation if it was not already revoked

The initial acceptance path publishes its user identity to `PipelineContext`, so the delete test targets exactly the user created by this run instead of a shared administrator. The fallback helper creates and accepts a throwaway user only when no tracked user is available, then the caller deletes it.

## Data And API Collaborators

- `InvitationApi` drives invite, accept, revoke, list, and resend operations, including non-throwing attempts for negative cases and cleanup.
- `UserApi` retrieves, updates, and deletes users.
- `InvitationsCollection` verifies invitation persistence and status.
- `UsersCollection` locates active and deleted users.
- `InvitationGenerator` creates invitation requests and expected conflict responses.
- `UserGenerator` creates valid, partial, and boundary-length update requests.
- `UserConfig` supplies the authenticated user's email for the active-user conflict case.
- `PipelineContext` carries the run-owned accepted-user identity between ordered tests.

## Failure Interpretation

Check the earliest failed order in the class. Later cases may be skipped when their tracked invitation or user was not created. A persistence mismatch should be investigated in the invitation collection and timestamp precision first. A cleanup failure may leave a pending invitation or deleted user that affects a later run, so inspect records created by the generated test email before rerunning.
