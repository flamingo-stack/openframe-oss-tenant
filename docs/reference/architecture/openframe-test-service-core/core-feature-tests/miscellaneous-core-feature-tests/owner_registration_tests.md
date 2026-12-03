# Owner Registration Tests

## Overview

The Owner Registration Tests module verifies the first-user onboarding path for an OpenFrame tenant. It is implemented by `OwnerRegistrationTest`, a JUnit 5 test class in the OpenFrame Test Service Core library and executed by this repository's OpenFrame test service.

The test class establishes the state required by later end-to-end tests:

1. It creates a new owner account through the registration API.
2. It publishes the registered tenant to the shared pipeline context after successful registration.
3. It authenticates the owner and verifies the authenticated-session response.
4. It confirms that registration creates at least one default organization.

The implementation is intentionally ordered. Registration runs first, login runs second, and organization verification runs third.

## Source And Ownership

The implementation is supplied by the `com.openframe.oss:openframe-test-service-core` library. The source file is:

[OwnerRegistrationTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OwnerRegistrationTest.java)

The class belongs to the `com.openframe.test.tests` package and extends `BaseTest`. The module tree identifies it as a child of the miscellaneous core feature tests within the OpenFrame Test Service Core test suite.

## Role In The Test Suite

Owner Registration Tests are a bootstrap test group rather than an isolated feature test. The class is tagged with `registration`, and the login test additionally carries the `login` tag. The class-level display name is `Owner registration`.

The comment in the implementation states that this class is executed before the other tests. Its successful registration also provides a tenant value through `PipelineContext`, allowing the broader all-tests pipeline to exercise its lifecycle against the newly registered tenant. If registration fails, that value is not published and the pipeline can use its request tenant fallback.

```mermaid
flowchart TD
    Start["Test suite starts"] --> Setup["Generate random environment and user configuration"]
    Setup --> Register["Register owner user"]
    Register -->|"Success"| Publish["Publish registered tenant to pipeline context"]
    Register -->|"Failure"| Stop["Registration test fails and tenant is not published"]
    Publish --> Login["Log in as owner"]
    Login --> Organization["Verify default organization"]
    Organization --> Ready["Registration state is ready for later tests"]
```

## Test Class Configuration

`OwnerRegistrationTest` uses the following JUnit 5 configuration:

| Configuration | Effect |
|---|---|
| `@Tag("registration")` | Groups the class with registration tests. |
| `@DisplayName("Owner registration")` | Provides the human-readable class name in test reports. |
| `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` | Makes the `@Order` annotations determine method execution order. |
| `@BeforeAll` | Initializes randomized environment and user configuration once before the test methods. |
| `extends BaseTest` | Reuses the common test foundation supplied by the test suite. |

The class uses static setup because `@BeforeAll` initializes shared configuration for all three test methods.

## Initialization Flow

Before any test method runs, `setup()` calls:

- `EnvironmentConfig.random()` to create the test environment configuration.
- `UserConfig.random()` to create the user configuration used by registration and authentication.

The code does not expose the generated values in the test class. They are consumed through the configuration APIs, including `UserConfig.getUser()`, `UserConfig.getEmail()`, and `EnvironmentConfig.getTestUserDomain()`.

```mermaid
sequenceDiagram
    participant JUnit
    participant Config
    participant RegistrationTest
    JUnit->>RegistrationTest: Run @BeforeAll setup
    RegistrationTest->>Config: Randomize environment configuration
    RegistrationTest->>Config: Randomize user configuration
    Config-->>RegistrationTest: Shared test values available
```

## Registration Test

### Purpose

`testRegisterNewUser()` validates the owner-registration response and records the resulting tenant only after all registration assertions pass.

### Procedure

The method performs these steps:

1. Calls `RegistrationGenerator.newUserRegistrationRequest()` to build a registration request.
2. Calls `RegistrationGenerator.newUserRegistrationResponse(userRegistrationRequest)` to build the expected response representation.
3. Sends the request with `RegistrationApi.registerUser(userRegistrationRequest)`.
4. Verifies required response identifiers and timestamps.
5. Compares the actual response with the generated expected response using AssertJ recursive comparison.
6. Calls `PipelineContext.setRegisteredTenant(...)` only after the response checks succeed.

### Assertions

The response must satisfy the following conditions:

| Field or comparison | Expected result |
|---|---|
| `id` | Not null. |
| `ownerId` | Not null. |
| `updatedAt` | Not null. |
| Recursive response comparison | Equal to the generated expected response after configured fields are ignored. |

The `createdAt` assertion is currently commented out. It is therefore not an active requirement of this test.

The recursive comparison ignores these fields:

- `id`
- `ownerId`
- `hubspotId`
- `createdAt`
- `updatedAt`
- `plan`

This allows server-generated identifiers, timestamps, optional external-system metadata, and plan data to vary while the remaining response structure and values are compared.

### Tenant Publication

After successful registration, the test executes:

`PipelineContext.setRegisteredTenant(UserConfig.getEmail(), EnvironmentConfig.getTestUserDomain())`

This makes the newly registered tenant available to the all-tests pipeline. The placement of this call is significant: an assertion failure prevents publication, so a partially validated registration cannot be treated as the pipeline's registered tenant.

```mermaid
flowchart LR
    Request["Generated registration request"] --> Api["RegistrationApi.registerUser"]
    Api --> Response["Registration response"]
    Response --> Required["Check identifiers and timestamp"]
    Required --> Compare["Recursive comparison with expected response"]
    Compare -->|"All checks pass"| Context["Set registered tenant in PipelineContext"]
    Compare -->|"Any check fails"| Failure["Fail registration test"]
```

## Owner Login Test

### Purpose

`testLoginNewUser()` verifies that the owner created by the registration step can authenticate and that the authenticated session is recognized by the user API.

### Procedure

The method:

1. Calls `AuthFlow.login(UserConfig.getUser())`.
2. Stores the returned cookie map through `AuthHelper.setCookies(cookies)`.
3. Calls `UserApi.me()` using the configured authentication state.
4. Asserts that `MeResponse.isAuthenticated()` is `true`.

The test is ordered second and tagged with `login`. It independently performs the login operation rather than relying on cookies left by the registration request.

```mermaid
sequenceDiagram
    participant Test as Owner Registration Tests
    participant Auth as AuthFlow
    participant Helper as AuthHelper
    participant User as UserApi
    Test->>Auth: Login with configured owner
    Auth-->>Test: Return session cookies
    Test->>Helper: Store session cookies
    Test->>User: Request current user with me
    User-->>Test: Return MeResponse
    Test->>Test: Assert authenticated is true
```

## Default Organization Test

### Purpose

`testDefaultOrganizationCreated()` verifies the initial organization state associated with the registered owner.

### Procedure

The method:

1. Logs in with `AuthFlow.login(UserConfig.getUser())`.
2. Installs the returned cookies with `AuthHelper.setCookies(cookies)`.
3. Calls `OrganizationApi.getOrganizations(true)`.
4. Asserts that the returned organization list is not empty.

The boolean argument passed to `getOrganizations` is part of the API call contract used by the test, but its meaning is not defined in the provided component. This documentation therefore treats it as an API option without assigning additional semantics.

The assertion verifies that registration resulted in at least one organization. It does not assert a particular organization name, identifier, count, or ownership field.

## Ordered Execution

The class relies on explicit order annotations:

| Order | Method | Display name | Main outcome |
|---:|---|---|---|
| 1 | `testRegisterNewUser()` | Register Owner user | Validates registration and publishes the registered tenant. |
| 2 | `testLoginNewUser()` | Login Owner user | Validates owner authentication. |
| 3 | `testDefaultOrganizationCreated()` | Check that default organization is created | Validates that at least one organization exists. |

The ordering expresses a lifecycle dependency: authentication and organization checks are meaningful only after the owner-registration scenario has been exercised. Each later method still performs its own login and cookie setup.

## Component Relationships

The test class coordinates test APIs, generated data, configuration, authentication state, and pipeline state. The provided source does not include the implementations of these collaborators, so the relationships below describe only how `OwnerRegistrationTest` invokes them.

```mermaid
flowchart TD
    Test["OwnerRegistrationTest"] --> Config["EnvironmentConfig and UserConfig"]
    Test --> Generator["RegistrationGenerator"]
    Test --> Registration["RegistrationApi"]
    Test --> AuthFlow["AuthFlow"]
    Test --> AuthHelper["AuthHelper"]
    Test --> User["UserApi"]
    Test --> Organization["OrganizationApi"]
    Test --> Pipeline["PipelineContext"]
    Registration --> Response["UserRegistrationResponse"]
    User --> Me["MeResponse"]
    Organization --> Org["Organization list"]
```

## State And Data Flow

The test uses two distinct kinds of state:

- **Configuration state:** randomized environment and user values initialized before the test methods.
- **Runtime authentication state:** cookies returned from each login and installed through `AuthHelper`.
- **Pipeline state:** the registered tenant published after successful registration.

The registration response itself is validated locally. The pipeline context receives the configured email and test-user domain rather than the response object.

```mermaid
flowchart LR
    Environment["Random environment configuration"] --> Domain["Test user domain"]
    UserConfig["Random user configuration"] --> Credentials["Owner credentials"]
    Credentials --> RegistrationRequest["Registration request"]
    RegistrationRequest --> RegistrationResponse["Registration response"]
    RegistrationResponse --> Validation["Response validation"]
    Validation --> TenantContext["Registered tenant context"]
    Credentials --> LoginRequest["Login request"]
    LoginRequest --> Cookies["Authentication cookies"]
    Cookies --> Session["Authenticated API session"]
    Session --> OrganizationCheck["Organization lookup"]
```

## Failure Behavior

The assertions provide focused failure messages:

- `Registration response id should not be null`
- `Registration response ownerId should not be null`
- `Registration response updatedAt should not be null`
- `Registration response should match expected`
- `Could not login`
- `No Default organization created`

A failed registration assertion occurs before `PipelineContext.setRegisteredTenant(...)`. Consequently, the registered-tenant state is not published when registration does not meet the test's requirements. A login failure prevents the authenticated-session assertion from passing, and an empty organization response fails the final test.

The class does not contain cleanup logic, retries, explicit deletion, or rollback behavior. Any cleanup or test-environment reset is therefore outside the provided component.

## Maintenance Considerations

When changing this module, preserve the following invariants unless the test lifecycle is intentionally redesigned:

1. Keep environment and user configuration initialization before all test methods.
2. Keep registration before login and organization verification.
3. Publish the registered tenant only after registration validation succeeds.
4. Update ignored comparison fields deliberately, because adding a field can weaken response verification.
5. Keep cookie installation immediately after each login if the subsequent API call depends on that session.
6. Treat the commented `createdAt` assertion as inactive unless timestamp validation is explicitly restored.
7. Keep failure messages aligned with the behavior being diagnosed.

## Scope And Limitations

This module verifies the owner-registration bootstrap path from the perspective of the test service. Based on the provided component, it does not directly verify:

- Duplicate-registration handling.
- Invalid registration payloads.
- Registration authorization boundaries.
- Exact organization contents or organization count.
- Token expiration or refresh behavior.
- Tenant cleanup after the test run.
- The internal implementation of the registration, authentication, organization, generator, or pipeline APIs.

Those behaviors should be documented and tested by their respective modules when their implementations are available.
