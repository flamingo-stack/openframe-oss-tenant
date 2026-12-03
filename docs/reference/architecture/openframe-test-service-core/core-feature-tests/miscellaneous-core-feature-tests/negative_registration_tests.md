# Negative Registration Tests

## Overview

The Negative Registration Tests module verifies that owner-user registration is rejected in two invalid conditions:

1. Registration is closed.
2. The submitted email address already belongs to a registered owner user.

The module is implemented by `OwnerRegistrationNegativeTest` in the OpenFrame OSS Library's `openframe-test-service-core` artifact. In this tenant repository, the test service runs the library-provided test class. The test class is tagged with `oss` and `registration-negative`, which allows the test suite to select it as part of the negative registration coverage.

[View the source implementation in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java).

## Purpose and Scope

The module protects the registration boundary by checking rejection behavior rather than successful account creation. It does not assert a particular error payload, message, or exact HTTP status. Instead, both scenarios require a status code in the client-or-server-error range, represented by a value greater than or equal to `400`.

This scope makes the tests suitable as contract-level negative checks:

- The registration endpoint must not accept a request when registration is closed.
- The registration endpoint must not accept a duplicate owner registration.
- The registration API must communicate rejection through an HTTP error status.
- The tests must obtain their request data through the shared registration generator and APIs rather than embedding account data in the test class.

## Module Position in the Test Service

The module belongs to the miscellaneous core feature tests beneath `openframe-test-service-core`. It is a consumer of the shared test APIs, DTOs, generators, and base-test lifecycle supplied by the library.

```mermaid
flowchart TD
    TenantTestService["OpenFrame Test Service"] --> TestArtifact["openframe-test-service-core"]
    TestArtifact --> NegativeSuite["Negative Registration Tests"]
    NegativeSuite --> BaseTest["BaseTest"]
    NegativeSuite --> RegistrationApi["RegistrationApi"]
    NegativeSuite --> UserApi["UserApi"]
    NegativeSuite --> RegistrationGenerator["RegistrationGenerator"]
    RegistrationApi --> RegistrationBoundary["Registration Boundary"]
    UserApi --> UserStore["Existing Owner Users"]
```

The test class is external to the tenant repository's application code. Its source is assembled from the OpenFrame OSS Library dependency at version `7.0.11`, as recorded for the consumed test-service components.

## Core Component

### OwnerRegistrationNegativeTest

`OwnerRegistrationNegativeTest` extends `BaseTest` and contains the two executable scenarios. Its class-level metadata is:

| Element | Value | Role |
| --- | --- | --- |
| Package | `com.openframe.test.tests` | Groups the test with the test-service classes |
| Base class | `BaseTest` | Supplies the shared test setup and lifecycle |
| JUnit tags | `oss`, `registration-negative` | Classifies the test for suite selection |
| Display name | `Owner User registration - negative` | Describes the test group in JUnit output |

The class imports the following collaborators:

| Collaborator | Use in this module |
| --- | --- |
| `RegistrationApi` | Attempts registration and returns the HTTP status code |
| `UserApi` | Reads existing users for the duplicate-registration scenario |
| `AuthUser` | Represents an existing authenticated user |
| `UserRegistrationRequest` | Carries the registration request submitted to the API |
| `UserRole` | Restricts the existing-user lookup to owner users |
| `RegistrationGenerator` | Creates a normal registration request or a request based on an existing user |
| AssertJ `assertThat` | Expresses preconditions and rejection assertions |
| JUnit 5 annotations | Declares test methods, tags, and display names |

## Test Scenarios

### Registration Closed

`testRegistrationClosed` creates a standard registration request with `RegistrationGenerator.userRegistrationRequest()`. It sends the request through `RegistrationApi.attemptRegistration` and asserts that the returned status code is at least `400`.

The scenario verifies the externally visible behavior of a closed-registration policy. It does not configure the policy in this class, so the environment under test must already represent a state in which registration is closed.

```mermaid
sequenceDiagram
    participant Test as Negative Registration Test
    participant Generator as Registration Generator
    participant API as Registration API
    participant Boundary as Registration Boundary

    Test->>Generator: Create a registration request
    Generator-->>Test: UserRegistrationRequest
    Test->>API: Attempt registration
    API->>Boundary: Submit registration request
    Boundary-->>API: Rejection status
    API-->>Test: HTTP status code
    Test->>Test: Assert status is at least 400
```

### Existing Owner User

`testRegisterExistingUser` first calls `UserApi.getUsers(UserRole.OWNER)` to obtain registered owner users. It asserts that the result is not empty because the duplicate-registration scenario requires an existing account.

The test then passes the last returned user to `RegistrationGenerator.existingUserRequest(users.getLast())`. The generated request is submitted with `RegistrationApi.attemptRegistration`, and the returned status code must be at least `400`.

```mermaid
flowchart TD
    Start["Start duplicate-registration test"] --> Query["Query users with OWNER role"]
    Query --> HasUser{{"Existing owner available?"}}
    HasUser -->|"No"| PreconditionFailure["Fail test precondition"]
    HasUser -->|"Yes"| Generate["Generate request from existing user"]
    Generate --> Attempt["Attempt registration"]
    Attempt --> Status["Read HTTP status code"]
    Status --> Rejected{{"Status is at least 400?"}}
    Rejected -->|"Yes"| Pass["Pass test"]
    Rejected -->|"No"| AssertionFailure["Fail rejection assertion"]
```

## Component Interaction

The test module separates scenario construction from API invocation:

1. The generator creates the request object.
2. The API facade submits the request.
3. The test receives a status code rather than a domain response.
4. AssertJ evaluates the expected rejection boundary.

```mermaid
flowchart LR
    Scenario["JUnit Test Method"] --> Generator["RegistrationGenerator"]
    Generator --> Request["UserRegistrationRequest"]
    Request --> RegistrationApi["RegistrationApi.attemptRegistration"]
    RegistrationApi --> Status["Integer Status Code"]
    Status --> Assertion["AssertJ Assertion"]
    ExistingLookup["UserApi.getUsers OWNER"] --> ExistingUser["AuthUser"]
    ExistingUser --> Generator
```

The existing-user path has an additional dependency on test data already present in the environment. The closed-registration path has no lookup precondition in the test body, but it still depends on the deployment's registration policy being closed.

## Assertions and Failure Semantics

The module uses two types of assertions:

| Assertion | Scenario | Meaning when it fails |
| --- | --- | --- |
| `users` is not empty | Existing owner user | The environment cannot support a duplicate-user test because no owner user was found |
| `statusCode` is greater than or equal to `400` | Both scenarios | The registration attempt was not rejected with an HTTP error status |

The assertion descriptions are intentionally operational:

- `No existing user` identifies an unavailable prerequisite.
- `Registration should be rejected with a client/server error` identifies a registration boundary violation.

Because the status assertion accepts every value from `400` upward, the test does not distinguish between a client-side rejection and a server-side rejection. Diagnosing the precise status or response body requires additional API-level or service-level tests.

## Data and State Requirements

The scenarios require the following test-state assumptions:

| Requirement | Used by | Consequence if absent |
| --- | --- | --- |
| Registration is closed | `testRegistrationClosed` | A successful registration would fail the test |
| At least one owner user exists | `testRegisterExistingUser` | The explicit non-empty precondition fails |
| The selected owner user's identifying registration data can be reused | `testRegisterExistingUser` | The request may not represent a duplicate, weakening or invalidating the scenario |
| The registration API is reachable | Both tests | The API call fails before the expected status assertion can be evaluated |

The source does not create or clean up an owner user. Environment provisioning and test ordering therefore belong outside this module, in the surrounding test-service setup.

## Execution Flow

At suite execution time, JUnit discovers the class through its test annotations. The `oss` tag identifies the broader OpenFrame OSS test set, while `registration-negative` identifies this specific category.

```mermaid
flowchart TD
    Discover["JUnit 5 Discovery"] --> Select["Select tagged test class"]
    Select --> Closed["Run closed-registration scenario"]
    Select --> Duplicate["Run duplicate-owner scenario"]
    Closed --> ClosedResult["Record rejection assertion result"]
    Duplicate --> DuplicateResult["Record precondition and rejection results"]
    ClosedResult --> Report["Publish test report"]
    DuplicateResult --> Report
```

The class contains no explicit ordering annotation, no retries, and no conditional skip. Each method is independently executable, subject to the environment state described above.

## Dependency Boundaries

The module's direct code dependencies are narrow:

- **Test framework:** JUnit 5 supplies discovery and test execution annotations.
- **Assertions:** AssertJ supplies fluent collection and numeric assertions.
- **Test-service abstractions:** `BaseTest`, `RegistrationApi`, and `UserApi` hide environment and transport details from the scenario.
- **Test data model:** `AuthUser`, `UserRegistrationRequest`, and `UserRole` define the inputs used by the scenarios.
- **Request generation:** `RegistrationGenerator` creates valid-shaped requests for both normal and duplicate cases.

The module does not directly access persistence, authentication internals, controllers, or configuration. This keeps the tests focused on observable registration behavior and allows the underlying implementation to change without requiring changes to the scenarios, provided the API and rejection contract remain compatible.

## Maintenance Guidance

When changing this module, preserve the following behaviors unless the registration contract intentionally changes:

1. Keep the closed-registration scenario independent from an existing-user lookup.
2. Keep the explicit owner-user precondition in the duplicate-registration scenario.
3. Continue deriving duplicate request data from an actual existing owner user.
4. Keep both scenarios routed through `RegistrationApi.attemptRegistration`.
5. Retain rejection assertions at the HTTP error boundary unless the test contract is deliberately narrowed to a specific status or response body.
6. Preserve the `oss` and `registration-negative` tags so existing suite selection continues to work.

If registration begins returning structured error responses that are part of the supported contract, additional assertions can be added without removing the broad rejection check. Such assertions should distinguish policy rejection from duplicate-identity rejection and should remain aligned with the API contract used by the test service.

## Limitations

The implementation intentionally leaves several details unspecified:

- It does not verify the exact HTTP status code.
- It does not inspect an error response body or error code.
- It does not verify that no user was created after rejection.
- It does not establish or restore the closed-registration configuration.
- It does not create the prerequisite owner user for the duplicate scenario.
- It selects the last owner returned by `UserApi.getUsers`, relying on the API's returned collection order.

These are boundaries of this module, not evidence that the wider test service lacks those checks elsewhere.

## Source Reference

The authoritative implementation is maintained in the OpenFrame OSS Library:

- `openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationNegativeTest.java`
- Artifact: `com.openframe.oss:openframe-test-service-core`
- Consumed version: `7.0.11`
- Source commit: `7a569d782b661df3a80986fb78063b66ec1c244b`
