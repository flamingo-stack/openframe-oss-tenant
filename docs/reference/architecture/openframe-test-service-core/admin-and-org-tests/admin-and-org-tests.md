# Admin And Org Tests

## Purpose

The Admin And Org Tests module is the tenant-level integration-test suite for administrator fixtures, organization lifecycle behavior, and owner-registration boundaries. It is implemented by the `openframe-test-service-core` artifact from the OpenFrame OSS Library and is executed by this repository's `openframe-test` service.

The suite validates both the initial tenant bootstrap path and the organization-management contract exposed to authenticated users. It also establishes and removes a pipeline-scoped administrator so later tests can exercise operations that require an `ADMIN` member rather than the tenant `OWNER`.

Source files:

- [AdminFixtureTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AdminFixtureTest.java)
- [OrganizationsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OrganizationsTest.java)
- [OwnerRegistrationNegativeTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java)
- [OwnerRegistrationTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationTest.java)

## Scope And Responsibilities

The module covers four related responsibilities:

1. **Tenant bootstrap** — registers an owner, authenticates that owner, and verifies that a default organization is created.
2. **Registration rejection** — verifies that closed registration and duplicate-owner registration are rejected with an HTTP client or server error.
3. **Organization lifecycle** — creates, lists, retrieves, updates, and archives organizations, including archive eligibility and global-ID lookup behavior.
4. **Pipeline administration** — creates one invited-and-accepted administrator before the functional phase and deletes it during teardown.

The tests inherit from `BaseTest`, use the service's test APIs and data generators, and publish selected identifiers through `PipelineContext` when subsequent pipeline phases need them.

## Architecture Overview

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Registration["Owner Registration Tests"]
    Runner --> Admin["Admin Fixture Tests"]
    Runner --> Organizations["Organization Tests"]
    Runner --> Negative["Negative Registration Tests"]
    Registration --> Auth["Registration and Auth APIs"]
    Admin --> Invitation["Invitation and User APIs"]
    Organizations --> OrgApi["Organization API"]
    Negative --> RegistrationApi["Registration API"]
    Auth --> Tenant["Tenant and Default Organization"]
    Invitation --> Tenant
    OrgApi --> Tenant
    RegistrationApi --> Tenant
    Registration --> Context["Pipeline Context"]
    Admin --> Context
    Organizations --> Context
```

The API classes are supplied by `openframe-test-service-core`. The module itself does not implement production endpoints; it drives those endpoints through reusable test clients and checks their DTO responses with AssertJ.

## Test Lifecycle

The pipeline-oriented lifecycle is intentionally stateful:

```mermaid
flowchart TD
    Start["Start Test Pipeline"] --> Configure["Randomize Environment and User Configuration"]
    Configure --> Register["Register Owner"]
    Register --> Login["Authenticate Owner"]
    Login --> DefaultOrg["Verify Default Organization"]
    DefaultOrg --> AdminSetup["Invite and Accept Admin"]
    AdminSetup --> PublishAdmin["Publish Admin in Pipeline Context"]
    PublishAdmin --> OrgCreate["Create and Publish Organization When Needed"]
    OrgCreate --> Functional["Run Organization and Feature Tests"]
    Functional --> OrgArchive["Archive Pipeline Organization"]
    OrgArchive --> AdminTeardown["Delete Pipeline Admin"]
    AdminTeardown --> Finish["Finish Test Pipeline"]
```

`OwnerRegistrationTest` is designed to run before other tests. `OrganizationsTest` uses explicit ordering for its lifecycle cases, while the setup and teardown methods in `AdminFixtureTest` are selected by the `admin-setup` and `admin-teardown` tags. The comments in the source indicate that the surrounding pipeline controls phase selection and ordering across test classes.

## Test Class Responsibilities

### Owner Registration

`OwnerRegistrationTest` randomizes the environment and user configuration in `@BeforeAll`, registers a new owner, and compares the response with a generated expectation while ignoring server-generated fields. After successful registration it publishes the registered tenant to `PipelineContext`.

The login case authenticates through `AuthFlow`, stores cookies through `AuthHelper`, and verifies `UserApi.me()` reports an authenticated session. The final case confirms that the new tenant has a default organization.

### Negative Owner Registration

`OwnerRegistrationNegativeTest` checks two rejection paths:

- Registration is rejected when registration is closed.
- Registration is rejected when the requested email belongs to an existing owner.

The tests first obtain an existing owner through `UserApi.getUsers(UserRole.OWNER)` for the duplicate-email case. Both assertions intentionally validate the error class broadly by requiring a status code of at least 400.

### Administrator Fixture

`AdminFixtureTest` creates a pipeline-scoped administrator by generating an invitation, sending it through `InvitationApi.inviteUser`, accepting it through `InvitationApi.acceptInvitation`, and storing the returned ID and email in `PipelineContext`. This distinguishes an invited `ADMIN` member from the initially registered `OWNER`.

Teardown is idempotent: it exits when no fixture is published, otherwise deletes the stored user through `UserApi.deleteUser`. This prevents an absent or failed setup from causing an unrelated teardown failure.

### Organization Lifecycle

`OrganizationsTest` validates organization creation, listing, retrieval by organization ID, update, and archive. It also verifies:

- Created organizations are non-default and contain server timestamps and contact information.
- Mailing and physical addresses are initially equivalent.
- List and retrieval return consistent organization data.
- Last-activity sorting is ascending when requested.
- Last-activity range filtering is inclusive.
- An empty organization can be archived and subsequently reports `ARCHIVED` status.
- Retrieval by global ID returns the same record as retrieval by tenant organization ID.
- A well-formed but missing global ID returns `null` rather than an error.

When a later pipeline phase will consume the created organization, the test publishes its organization ID and attempts to publish the active agent-registration secret. In a standalone run it deliberately avoids publishing the organization so later device lookups remain tenant-wide.

## Data And State Contracts

| State or value | Producer | Consumer | Purpose |
|---|---|---|---|
| Registered tenant | `OwnerRegistrationTest` | Pipeline setup | Selects the tenant created by the current run |
| Owner session cookies | `OwnerRegistrationTest` | Authenticated API calls | Maintains the logged-in test session |
| Fixture administrator ID and email | `AdminFixtureTest` | Later admin-dependent tests and teardown | Supplies one stable `ADMIN` member |
| Pipeline organization ID | `OrganizationsTest` | Device installation and archive phases | Scopes later device activity to the created organization |
| Initial registration key | `OrganizationsTest` | Device installation phase | Best-effort registration credential for installation |

`PipelineContext` is the coordination boundary. The tests only publish identifiers after the relevant operation succeeds, reducing the risk that later phases consume incomplete state.

## Verification Strategy

The suite combines contract and behavior assertions:

- **Contract shape:** IDs, timestamps, status fields, and nested contact information must be present.
- **Request-to-response equality:** Recursive comparisons ignore only server-generated or intentionally normalized fields.
- **Lifecycle behavior:** Create and archive operations are checked through subsequent reads.
- **Query behavior:** Sorting, filtering, and global-ID lookup are validated against returned records.
- **Failure behavior:** Registration rejection is asserted at the HTTP status boundary.
- **Cleanup:** Temporary organizations are archived in `finally` blocks, and the pipeline administrator is deleted by a dedicated teardown phase.

## Dependencies And Execution Context

The tests consume `com.openframe.oss:openframe-test-service-core` version `7.0.11` through this repository's OpenFrame test service. They rely on the library's registration, authentication, invitation, user, organization, agent, and relay helper APIs, as well as DTO generators and shared pipeline context. Runtime behavior therefore depends on the tenant services and data stores configured for the test environment.

This module publishes no production API. Its observable output is the pass or fail result of the integration-test pipeline and the temporary fixture state it creates and removes.

## Maintenance Notes

When changing these tests, preserve the following invariants:

- Keep owner registration before tests that require an authenticated tenant.
- Keep administrator setup and teardown isolated by their existing tags.
- Do not publish an organization to `PipelineContext` unless a later phase will install or query devices in it.
- Keep archive assertions paired with cleanup so standalone runs do not leave temporary organizations behind.
- Treat generated IDs, timestamps, status transitions, and global IDs as server-owned values rather than hard-coding them.
