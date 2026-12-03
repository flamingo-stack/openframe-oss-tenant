# Password Reset Tests

The Password Reset Tests module verifies the password-recovery flow exposed by the OpenFrame user APIs. It is implemented by `ResetPasswordTest`, an integration-style JUnit test in the upstream `openframe-test-service-core` library and executed as part of the OpenFrame test service.

The module covers two security-critical behaviors:

- A user can request a password reset, obtain the resulting reset token, confirm a new password, and remain authenticated.
- A password reset confirmation with an invalid token is rejected with the expected error response.

The implementation is maintained in the [upstream `ResetPasswordTest.java` source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ResetPasswordTest.java).

## Module Context

Password Reset Tests belongs to the user and authentication test area of `openframe-test-service-core`. The test class extends `BaseTest`, so the test runtime and inherited setup are provided by the shared test framework rather than by this module itself.

The test interacts with four functional boundaries:

| Boundary | Role in the test |
| --- | --- |
| `UserConfig` | Supplies the test user used by the successful reset scenario. |
| `UserApi` | Initiates a reset, confirms a reset, attempts an invalid confirmation, and retrieves the current user session. |
| `Redis` | Reads the reset token associated with the user's email. |
| `AuthGenerator` | Builds the reset-confirmation request and the expected invalid-token response. |

The test also uses DTOs to keep request and response handling explicit: `User`, `ResetConfirmRequest`, `MeResponse`, and `ErrorResponse`.

## Architecture Overview

```mermaid
flowchart LR
    TestRunner["JUnit Test Runner"] --> ResetTest["ResetPasswordTest"]
    ResetTest --> UserConfig["UserConfig"]
    ResetTest --> UserApi["UserApi"]
    ResetTest --> RedisStore["Redis"]
    ResetTest --> AuthGenerator["AuthGenerator"]
    UserApi --> UserService["User Authentication API"]
    RedisStore --> ResetTokenStore["Reset Token Storage"]
    AuthGenerator --> RequestDtos["Reset Request and Error DTOs"]
```

`ResetPasswordTest` is the orchestration point. It does not implement password-reset business logic, token generation, persistence, or authentication. Instead, it composes the test API client, Redis access, configuration, and request generators to validate externally observable behavior.

## Test Cases

### Successful Password Reset

`testResetPassword` validates the complete reset path:

1. Load a configured test user with `UserConfig.getUser()`.
2. Request a password reset through `UserApi.resetPassword(user)`.
3. Read the reset token from Redis using the user's email address.
4. Assert that the token exists.
5. Build a confirmation request with `AuthGenerator.resetConfirmRequest(token)`.
6. Confirm the password reset through `UserApi.confirmReset(confirmRequest)`.
7. Copy the new password into the in-memory user object.
8. Retrieve the current session through `UserApi.me()`.
9. Assert that the response reports the user as authenticated.

The authentication assertion is the end-to-end success criterion. It verifies more than token issuance: the reset confirmation must be accepted, the password must be updated, and the resulting authentication state must be usable by the test client.

```mermaid
sequenceDiagram
    participant Test as ResetPasswordTest
    participant Config as UserConfig
    participant API as UserApi
    participant Redis as Redis
    participant Generator as AuthGenerator
    participant Auth as Authentication Service

    Test->>Config: Load configured user
    Config-->>Test: User
    Test->>API: Request password reset
    API->>Auth: Create reset request
    Auth-->>Redis: Store reset token by email
    Test->>Redis: Read reset token by email
    Redis-->>Test: Reset token
    Test->>Generator: Build confirmation request
    Generator-->>Test: ResetConfirmRequest
    Test->>API: Confirm reset
    API->>Auth: Validate token and change password
    Auth-->>API: Confirmation succeeds
    Test->>API: Read current user session
    API-->>Test: MeResponse
    Test->>Test: Assert authenticated
```

### Invalid Token Rejection

`testResetPasswordWithInvalidToken` isolates the negative path:

1. Use the literal token value `invalid`.
2. Build a reset confirmation request with that token.
3. Submit the request through `UserApi.attemptConfirmReset(confirmRequest)`.
4. Compare the returned `ErrorResponse` with `AuthGenerator.invalidTokenResponse()`.

This test ensures that an unrecognized token is rejected consistently and that the response contract matches the expected invalid-token error. The use of the non-throwing `attemptConfirmReset` operation indicates that an error response is an expected result for this scenario.

```mermaid
flowchart TD
    Start["Invalid token supplied"] --> Build["Build reset confirmation request"]
    Build --> Submit["Attempt password reset confirmation"]
    Submit --> Validate{"Token valid?"}
    Validate -->|"No"| Error["Return invalid-token ErrorResponse"]
    Error --> Compare["Compare with expected error"]
    Compare --> Pass["Test passes"]
    Validate -->|"Yes"| Unexpected["Unexpected successful confirmation"]
```

## Component Responsibilities

### `ResetPasswordTest`

The class is tagged with `@Tag("reset")` and displayed as `Reset Password` in JUnit output. It contains two independent test methods and inherits common behavior from `BaseTest`.

The class uses AssertJ assertions with descriptive failure messages:

- `Reset token should not be null` identifies token creation or retrieval failures.
- `User should be authenticated after password reset` identifies failures after confirmation.
- `Response should match invalid token error` identifies an error-contract mismatch.

### `UserConfig`

`UserConfig.getUser()` provides the user fixture for the successful scenario. The test relies on the fixture having a usable email address and credentials appropriate for the configured test environment.

### `UserApi`

`UserApi` is the API-facing boundary used by both scenarios:

- `resetPassword(user)` starts the recovery flow.
- `confirmReset(confirmRequest)` submits a valid confirmation.
- `attemptConfirmReset(confirmRequest)` submits a confirmation while treating an error response as expected.
- `me()` verifies the post-reset authenticated session.

### `Redis`

`Redis.getResetToken(user.getEmail())` exposes the reset token created by the reset request. This makes the test deterministic in an integration environment by retrieving the token from the test system's token store instead of depending on an external email delivery step.

### `AuthGenerator`

`AuthGenerator` creates the protocol objects required by the test:

- `resetConfirmRequest(token)` packages a token and generated new password into a `ResetConfirmRequest`.
- `invalidTokenResponse()` supplies the canonical expected `ErrorResponse` for an invalid token.

## Data Flow

```mermaid
flowchart TD
    UserFixture["Configured User"] --> ResetRequest["Password Reset Request"]
    ResetRequest --> TokenStore["Redis Reset Token"]
    TokenStore --> Token["Reset Token"]
    Token --> ConfirmRequest["ResetConfirmRequest"]
    ConfirmRequest --> Confirmation["Password Reset Confirmation"]
    Confirmation --> Session["Authenticated Session"]
    Session --> AuthenticationAssertion["Authenticated Assertion"]

    InvalidToken["Invalid Token"] --> InvalidRequest["Invalid ResetConfirmRequest"]
    InvalidRequest --> Rejected["Rejected Confirmation"]
    Rejected --> ErrorContract["Expected ErrorResponse"]
```

The successful flow crosses the reset-request, token-storage, confirmation, and session boundaries. The negative flow intentionally bypasses token creation and verifies the rejection contract directly.

## Preconditions and Environment

The source code does not define environment setup itself. Running the tests therefore depends on the shared test-service configuration and inherited `BaseTest` behavior. In a configured environment, the following capabilities are required:

- A test user fixture accessible through `UserConfig`.
- A reachable user API for reset, confirmation, and session operations.
- Redis access to the reset-token store.
- Authentication state that can be observed by `UserApi.me()` after confirmation.

The successful test assumes that the reset request creates a Redis entry keyed by the user's email before the test reads it. If the token is delivered asynchronously, the surrounding test infrastructure must provide the timing or synchronization needed for `Redis.getResetToken` to observe it.

## Assertions and Failure Interpretation

| Assertion | What it proves | Likely failure area |
| --- | --- | --- |
| Reset token is not null | The reset request produced a retrievable token for the configured user. | Reset request handling, token persistence, Redis connectivity, or fixture email. |
| `MeResponse.isAuthenticated()` is true | The confirmed reset resulted in a valid authenticated state. | Token validation, password update, session creation, or API client state. |
| Returned error equals `invalidTokenResponse()` | Invalid tokens produce the expected error contract. | Token validation or error serialization. |

The tests compare the invalid-token response as a value rather than checking only an HTTP status. This protects the client-facing error contract, including the fields represented by `ErrorResponse`.

## Execution and Reporting

The JUnit tag `reset` allows the test suite to select password-reset coverage independently from other test groups. The class and methods also define display names so reports describe the feature in domain terms rather than exposing Java method names.

A failure should be investigated in this order:

1. Confirm that the configured user and email are valid.
2. Confirm that the reset request reaches the authentication API.
3. Confirm that Redis contains the token under the expected email key.
4. Confirm that the generated confirmation request contains the intended token and new password.
5. Confirm that the confirmation response establishes the session observed by `UserApi.me()`.
6. For the negative test, compare the actual error fields with the canonical response from `AuthGenerator.invalidTokenResponse()`.

## Security Coverage

Password Reset Tests provide focused coverage for two security properties:

- A reset can be completed only with a token issued for the reset flow.
- An arbitrary token is not accepted as proof of authorization to change a password.

The test does not itself verify token expiration, token reuse prevention, rate limiting, email delivery, password-policy rules, or authorization behavior for a different user. Those concerns require separate test coverage in the surrounding authentication and user test modules.

## Source and Ownership

The implementation belongs to the `com.openframe.oss:openframe-test-service-core` artifact, consumed at version `7.0.11` by this repository's OpenFrame test service. The authoritative implementation is the versioned upstream source linked below:

- [ResetPasswordTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ResetPasswordTest.java)
