# Organization And Onboarding Tests

## Purpose

The Organization And Onboarding Tests module is an end-to-end test suite for tenant ownership, organization lifecycle, owner registration, and signed-in user onboarding. It runs in the OpenFrame test service and exercises the public APIs used by the SaaS experience.

The module is implemented by four test classes from the pinned `com.openframe.oss:openframe-test-service-core` library, version `7.0.11`:

- [`OnboardingTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OnboardingTest.java)
- [`OrganizationsTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OrganizationsTest.java)
- [`OwnerRegistrationTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationTest.java)
- [`OwnerRegistrationNegativeTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java)

The repository consumes these tests through the `openframe-test` service. The test classes inherit shared setup, API access, authentication, assumptions, and cleanup behavior from `BaseTest` and the test-service support library.

## Scope

The module verifies four related areas:

1. **Owner registration** — creation of a new owner, authentication, and automatic default-organization creation.
2. **Registration rejection** — registration is refused when registration is closed or the email already exists.
3. **Organization lifecycle** — organization creation, retrieval, listing, update, archive eligibility, archiving, sorting, and filtering.
4. **User onboarding** — reading, resetting, completing, finishing, skipping, starting a tour dialog, idempotency, invalid-step handling, and restoration of the original state.

The classes use JUnit 5 ordering and tags. Some tests are intentionally stateful because they validate transitions across a lifecycle rather than isolated responses.

## Architecture Overview

```mermaid
flowchart LR
    Runner["OpenFrame test runner"] --> Registration["Owner registration tests"]
    Runner --> Organizations["Organization lifecycle tests"]
    Runner --> Onboarding["User onboarding tests"]
    Registration --> RegistrationApi["RegistrationApi and AuthFlow"]
    Registration --> UserApi["UserApi"]
    Registration --> OrganizationApi["OrganizationApi"]
    Organizations --> OrganizationApi
    Organizations --> AgentApi["AgentApi"]
    Onboarding --> OnboardingApi["OnboardingApi"]
    RegistrationApi --> GraphQL["OpenFrame API and GraphQL layer"]
    UserApi --> GraphQL
    OrganizationApi --> GraphQL
    OnboardingApi --> GraphQL
    GraphQL --> TenantData["Tenant, organization, user, and onboarding data"]
    Registration --> Pipeline["PipelineContext"]
    Organizations --> Pipeline
```

### Library Boundary

The test classes are supplied by OpenFrame OSS Library, while this repository provides the service runtime and deployment configuration that executes them. The library supplies the API clients, DTOs, generators, authentication flow, test base class, and assertions visible in the source files. The target OpenFrame APIs and tenant data stores provide the system under test.

The pinned upstream library artifacts are consumed at version `7.0.11`. This distinction matters when diagnosing failures: a failure can originate in test fixtures or client serialization in the library, or in the deployed OpenFrame API behavior.

## Test Execution Model

The classes are not all independent:

- `OwnerRegistrationTest` is intended to run before the other tests. Its ordered methods create and authenticate the owner and verify the default organization.
- `OnboardingTest` records the initial progress before mutating it, uses ordered stages for the state machine, and restores the original progress at the end.
- `OrganizationsTest` uses `PipelineContext` when a broader pipeline will consume the created organization. In a standalone run it deliberately avoids publishing the organization as a device-scope fixture.
- `OwnerRegistrationNegativeTest` is designed for rejection paths and uses existing tenant data for the duplicate-email case.

```mermaid
flowchart TD
    Start["Start test run"] --> Register["Register owner"]
    Register --> Login["Log in owner"]
    Login --> DefaultOrg["Verify default organization"]
    DefaultOrg --> OrgLifecycle["Exercise organization lifecycle"]
    OrgLifecycle --> OnboardingRead["Read original onboarding progress"]
    OnboardingRead --> OnboardingMutations["Reset, complete, finish, skip, and start tour"]
    OnboardingMutations --> Restore["Restore original onboarding progress"]
    Restore --> Negative["Run registration rejection checks"]
    Negative --> End["End"]
```

The exact suite order is controlled by the surrounding test runner and pipeline configuration. JUnit `@Order` values control methods within the ordered classes; they do not by themselves guarantee ordering across classes.

## Component Responsibilities

### OwnerRegistrationTest

`OwnerRegistrationTest` covers the successful owner bootstrap path.

#### Environment Initialization

The `@BeforeAll` method calls `EnvironmentConfig.random()` and `UserConfig.random()`. This creates a fresh test environment and user configuration before registration begins, reducing collisions with previous runs.

#### Owner Creation

`testRegisterNewUser` creates a request with `RegistrationGenerator.newUserRegistrationRequest()`, invokes `RegistrationApi.registerUser`, and compares the response with the generated expectation. Server-owned identifiers and timestamps are ignored where appropriate, while identifiers that must exist, such as `id`, `ownerId`, and `updatedAt`, are asserted.

After successful registration, the test publishes the registered tenant through `PipelineContext.setRegisteredTenant`. This publication is deliberately delayed until registration succeeds. If registration fails, later pipeline stages do not accidentally use a tenant that was never created.

#### Authentication

`testLoginNewUser` logs in through `AuthFlow.login`, stores the returned cookies with `AuthHelper.setCookies`, and calls `UserApi.me`. Authentication must be established before tests that depend on signed-in user or tenant state.

#### Default Organization

`testDefaultOrganizationCreated` authenticates again and requests organizations with the default-inclusive option. It verifies that registration provisions at least one organization for the new owner.

### OwnerRegistrationNegativeTest

`OwnerRegistrationNegativeTest` validates that registration rejects invalid or disallowed requests.

- `testRegistrationClosed` creates a normal registration request and calls `RegistrationApi.attemptRegistration`. The test requires an HTTP-style client or server error status of at least `400`.
- `testRegisterExistingUser` obtains an existing owner through `UserApi.getUsers(UserRole.OWNER)`, creates a duplicate-user request with `RegistrationGenerator.existingUserRequest`, and verifies that registration is rejected.

These tests intentionally assert the rejection boundary rather than a particular error payload. This keeps the contract focused on preventing invalid account creation while allowing implementation-specific error details to evolve.

### OrganizationsTest

`OrganizationsTest` validates the organization resource and its tenant-aware behavior.

#### Create

`testCreateOrganization` sends a generated request through `OrganizationApi.createOrganization`. It checks server-generated identifiers, timestamps, non-default status, contact information, and request-to-response field equality. Mailing and physical addresses are expected to match for this generated request.

When a later pipeline phase will consume the organization, the test stores its organization identifier in `PipelineContext`. It also attempts to obtain the active agent registration secret through `AgentApi.getActiveRegistrationSecret`, storing it as the pipeline initial key when available. Failure to obtain the secret is logged as a warning because the installation step has a fallback.

In a standalone run, the organization is not published to the pipeline context. This prevents later device lookups from being narrowed to an empty organization when no installation phase will populate it.

#### Read and Retrieval

The list test verifies that every returned organization has identifiers, a non-empty name, and creation and update timestamps. The retrieval test resolves the first listed organization by its tenant-facing `organizationId` and compares it with the listed record.

The suite also verifies the global Relay-style identifier path. A valid global identifier resolves to the same organization as the tenant-facing identifier, while a well-formed identifier for a missing record returns `null` rather than an error.

#### Update

`testUpdateOrganization` selects a non-default organization and applies a generated update request. It verifies that identity and lifecycle fields remain valid and that mutable fields match the request. Server-managed fields such as identifiers, timestamps, status, and activity metadata are excluded from the recursive comparison.

#### Archive and Archive Eligibility

`testArchiveOrganization` archives the pipeline-created organization when one is published; otherwise it archives the first non-default organization. It then confirms that the archived organization is absent from the active organization list.

`testCanArchiveOrganization` creates an empty organization, verifies that it can be archived, and archives it in a `finally` block. The final retrieval checks that its status is `ARCHIVED`. This cleanup is important because the test creates data even when the eligibility assertion fails.

#### Activity Ordering and Filtering

The activity tests use `OrganizationGenerator.lastActivitySort("ASC")` and `lastActivityRangeFilter(...)` to validate:

- ascending last-activity ordering, and
- inclusive filtering between the earliest and latest values returned by the sorted query.

The test derives the range from returned data rather than hard-coding timestamps, making it resilient to fixture age and execution time.

### OnboardingTest

`OnboardingTest` validates the signed-in owner's personal Get Started progress. It is tagged `saas` and `onboarding`, and its ordered methods form a controlled state machine.

#### Progress Model

The progress object contains:

- `completedSteps`, restricted to the eight supported user steps;
- `completed` and `completedAt`;
- `skipped` and `skippedAt`; and
- `tourDialogId`.

The supported user steps are `MEET_MINGO`, `DEVICES`, `TICKETS`, `SCRIPTING`, `MONITORING`, `LOGGING`, `INCIDENTS`, and `KNOWLEDGE_MANAGEMENT`. `MSP_SETUP` is deliberately treated as a tenant-only setup step and must not be accepted as a user onboarding step.

#### State Transitions

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> OriginalCaptured: read progress
    OriginalCaptured --> Clean: reset
    Clean --> Partial: complete one or more steps
    Partial --> AllSteps: complete every user step
    AllSteps --> Finished: finish onboarding
    Finished --> Clean: reset
    Clean --> Skipped: skip onboarding after partial progress
    Skipped --> Clean: reset
    Clean --> TourStarted: set tour dialog
    TourStarted --> Clean: reset
    Clean --> Restored: restore original progress
    Skipped --> Restored: restore original progress
    Finished --> Restored: restore original progress
    Restored --> [*]
```

#### Ordered Scenarios

1. **Read original progress** — validates list uniqueness and allowed values, flag/timestamp consistency, and stores the original object.
2. **Reset to clean** — verifies no steps, no completion, no skip, no timestamps, and no tour dialog.
3. **Complete steps individually** — verifies incremental membership and confirms that completing all steps does not automatically finish onboarding.
4. **Repeat a completed step** — verifies idempotency and prevents duplicate step values.
5. **Reject a tenant-only step** — expects a top-level GraphQL error and confirms that progress remains unchanged.
6. **Finish onboarding** — verifies `completed`, a current `completedAt`, retained steps, and idempotent timestamp behavior on a second finish.
7. **Reset finished progress** — confirms that reset clears completion state.
8. **Skip midway** — completes `TICKETS`, skips the flow, verifies `skippedAt`, and confirms the partial step remains.
9. **Reset skipped progress** — confirms that reset clears skip state.
10. **Start the tour dialog** — verifies that a dialog identifier is stored, overwritten by a later start, and cleared by reset.
11. **Restore original progress** — reconstructs the initial state and compares flags, step membership, timestamp presence, and dialog identifier.

#### Clock and Precision Handling

`assertStampedNow` accepts a two-minute clock-skew window around the mutation call. Comparisons between mutation responses and fresh reads truncate timestamps to milliseconds, matching the stored precision while avoiding false failures from finer-grained `Instant` values.

#### Failure-Safe Restoration

The test records whether progress changed and uses `@AfterAll` to restore the original state if the ordered restore test is not reached. Cleanup uses the non-throwing `attempt...` API methods so that a failed scenario does not mask the original failure with a cleanup exception.

The restoration logic replays steps first, then completion or skip, and finally the tour dialog. It is guarded by the presence of the original read and by `progressChanged`, so the suite does not mutate state when its initial read was never successful.

## Data and API Interaction

The test clients translate test operations into calls against the OpenFrame API surface:

| Concern | Client used | Main operations |
|---|---|---|
| Owner registration | `RegistrationApi` | Register and attempt registration |
| Authentication | `AuthFlow`, `AuthHelper`, `UserApi` | Login, persist cookies, query current user |
| Users | `UserApi` | Find existing owner users |
| Organizations | `OrganizationApi` | Create, list, retrieve, update, archive, activity queries |
| Agent registration | `AgentApi` | Read the active registration secret for pipeline setup |
| Onboarding | `OnboardingApi` | Read, reset, complete step, finish, skip, and set tour dialog |
| Pipeline coordination | `PipelineContext` | Publish tenant, organization, and initial-key fixtures |

The DTOs provide the comparison boundary: generated request objects represent caller intent, while response DTOs include server-assigned identity, status, timestamps, and derived fields.

## Tags and Test Selection

The tags expose focused execution groups to the test runner:

- `registration` — successful owner registration flow.
- `registration-negative` and `oss` — rejected registration cases.
- `organizations`, `org-create`, and `org-archive` — organization lifecycle phases.
- `feature` and `read` — read-oriented or feature-level checks.
- `feature` and `update` — organization update behavior.
- `delete` — archive behavior represented as a destructive lifecycle operation.
- `saas` — SaaS tenant behavior, including onboarding and organization capabilities.
- `onboarding` — personal onboarding progress behavior.

The namespaced `org-create` and `org-archive` tags avoid collision with generic creation and deletion tags used by other suites. Pipeline bootstrap logic can therefore select organization phases without unintentionally selecting unrelated tests.

## Invariants and Failure Signals

A failure in this module usually indicates one of the following contract changes:

- registration no longer provisions an owner or default organization;
- duplicate or closed registration is accepted;
- organization identifiers, timestamps, status, or address mapping are inconsistent;
- archive eligibility does not reflect organization contents;
- activity sort or range filtering is incorrect;
- global and tenant-facing organization identifiers resolve differently;
- onboarding mutations return a stale object compared with a subsequent read;
- completion or skip timestamps are rewritten on idempotent calls;
- a tenant-only setup step is accepted as a user step; or
- a test leaves tenant or onboarding state behind after a failed run.

When investigating a failure, first determine whether the test ran as part of the full pipeline or standalone. `PipelineContext` changes fixture publication behavior, and authentication or tenant selection can affect every subsequent API call.

## Operational Considerations

These tests mutate live tenant-scoped state and should run against an isolated test environment. The successful registration flow creates a tenant and owner, the organization suite creates and archives organizations, and the onboarding suite temporarily changes the signed-in user's progress.

The suite includes cleanup for the most important mutations, but external termination can prevent JUnit cleanup from running. If a process is forcibly stopped, inspect the test tenant for archived organizations and onboarding progress before reusing it.

The source implementation and its upstream version are the authoritative references for exact assertions and fixture behavior:

- [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- [`OnboardingTest` source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OnboardingTest.java)
- [`OrganizationsTest` source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OrganizationsTest.java)
- [`OwnerRegistrationTest` source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationTest.java)
- [`OwnerRegistrationNegativeTest` source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java)
