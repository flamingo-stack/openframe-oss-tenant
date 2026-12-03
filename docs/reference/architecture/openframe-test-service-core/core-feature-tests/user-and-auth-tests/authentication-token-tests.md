# Authentication Token Tests

The Authentication Token Tests module verifies the access-token lifecycle exposed by the OpenFrame authentication API. It is a focused test module in the `openframe-test-service-core` test suite and covers refresh and logout behavior both when a tenant identifier is supplied and when it is omitted.

The module is implemented by `AuthTokensTest`, which extends the shared `BaseTest` test fixture. The implementation is maintained in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame test service.

Source: [AuthTokensTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AuthTokensTest.java)

## Module Position

Authentication Token Tests is a child of User And Auth Tests within Core Feature Tests. The neighboring user-focused modules cover password reset, invitations, and general user lifecycle behavior; this module concentrates on authenticated session continuity and invalidation.

- Parent: [User And Auth Tests](user-and-auth-tests.md)
- Siblings: [Password Reset Tests](password-reset-tests.md), [User Invitation Tests](user-invitation-tests.md), and [User Lifecycle Tests](user-lifecycle-tests.md)

The test artifact is `com.openframe.oss:openframe-test-service-core`, pinned by this repository to version `7.0.11`.

## Responsibilities

Authentication Token Tests validates four externally observable behaviors:

1. A logged-in user's access tokens can be refreshed when a tenant identifier is explicitly provided.
2. A logged-in user's access tokens can be refreshed without explicitly providing a tenant identifier.
3. Logout clears the authentication cookies and makes a subsequent refresh unauthorized when a tenant identifier is provided.
4. Logout clears the authentication cookies and makes a subsequent refresh unauthorized without explicitly providing a tenant identifier.

The tests intentionally validate both the returned cookie state and the follow-up authentication result. A changed cookie map alone is not sufficient for refresh success, and cleared cookies alone are not sufficient for logout success.

## Architecture Overview

The module is a thin integration-test layer. It obtains configured credentials, drives authentication through the test API clients, installs returned cookies into the shared authentication context, and verifies the server's response through the user endpoint.

```mermaid
flowchart LR
    TestSuite["AuthTokensTest"] --> UserConfig["UserConfig"]
    TestSuite --> TenantApi["TenantApi"]
    TestSuite --> AuthFlow["AuthFlow"]
    TestSuite --> AuthApi["AuthApi"]
    TestSuite --> AuthHelper["AuthHelper"]
    TestSuite --> UserApi["UserApi"]
    TestSuite --> AuthGenerator["AuthGenerator"]
    AuthFlow --> AuthApi
    AuthApi --> AuthService["Authentication Service"]
    UserApi --> AuthService
    TenantApi --> TenantService["Tenant Service"]
    AuthHelper --> SharedContext["Shared Cookie Context"]
```

### Component Responsibilities

| Component | Role in the module |
| --- | --- |
| `AuthTokensTest` | Defines the four JUnit tests, their tags, display names, and assertions. |
| `BaseTest` | Supplies the common test fixture inherited by the test class. Its implementation is outside the provided component. |
| `UserConfig` | Supplies the configured test user used to establish an authenticated session. |
| `TenantApi` | Discovers the user's tenant for test variants that explicitly pass `tenantId`. |
| `AuthFlow` | Performs the login flow and returns the initial authentication cookie map. |
| `AuthApi` | Performs refresh, logout, and the negative refresh attempt used after logout. |
| `AuthHelper` | Installs refreshed cookies so a subsequent API call uses the new session state. |
| `UserApi` | Provides the `me` call used to verify that the refreshed session remains authenticated. |
| `AuthGenerator` | Supplies the expected cleared-cookie map for logout assertions. |
| `MeResponse` | Represents the user-profile response and exposes the `isAuthenticated()` result used by the tests. |
| `Response` | Represents the raw response from the post-logout refresh attempt, including its HTTP status code. |

## Authentication Lifecycle

The refresh tests share the same lifecycle: obtain the configured user, log in, refresh the session, install the new cookies, and verify the authenticated identity endpoint.

```mermaid
sequenceDiagram
    participant Test as AuthTokensTest
    participant Config as UserConfig
    participant Login as AuthFlow
    participant Auth as AuthApi
    participant Helper as AuthHelper
    participant User as UserApi

    Test->>Config: Get configured user
    Test->>Login: Login user
    Login-->>Test: Original cookie map
    Test->>Auth: Refresh with or without tenantId
    Auth-->>Test: Refreshed cookie map
    Test->>Test: Compare cookie maps
    Test->>Helper: Install refreshed cookies
    Test->>User: Request current user
    User-->>Test: MeResponse
    Test->>Test: Assert authenticated
```

The two refresh variants differ only in how the refresh operation is invoked:

- `testRefreshTokens()` calls `TenantApi.discoverTenant(user)` and invokes `AuthApi.refresh(tenantId, oldCookies)`.
- `testRefreshTokensWithoutTenantId()` skips tenant discovery and invokes `AuthApi.refresh(oldCookies)`.

Both variants require the returned map to differ from the original cookie map and require `MeResponse.isAuthenticated()` to return `true` after the new cookies are installed.

## Refresh Token Tests

### Refresh With Tenant Identifier

`testRefreshTokens()` verifies the tenant-aware refresh path.

1. `UserConfig.getUser()` loads the test user.
2. `TenantApi.discoverTenant(user)` resolves the user's tenant identifier.
3. `AuthFlow.login(user)` establishes the original authenticated session.
4. `AuthApi.refresh(tenantId, oldCookies)` requests refreshed authentication cookies.
5. AssertJ verifies that the new cookie map is not equal to the old map.
6. `AuthHelper.setCookies(newCookies)` makes the refreshed session available to subsequent API calls.
7. `UserApi.me()` confirms that the refreshed session is still authenticated.

The assertion message `Access token not refreshed` identifies either a missing cookie change or a failed authenticated follow-up request.

### Refresh Without Tenant Identifier

`testRefreshTokensWithoutTenantId()` exercises the overload that derives or resolves tenant context without receiving `tenantId` from the test.

The test performs the same login, cookie comparison, cookie installation, and `UserApi.me()` verification as the tenant-aware test. This keeps the expected behavior consistent across both API entry points while specifically protecting the no-tenant-identifier contract.

## Logout Tests

Logout tests verify both local token cleanup and server-side invalidation.

```mermaid
flowchart TD
    Start["Logged-in user"] --> Logout["Call AuthApi.logout"]
    Logout --> Cleared["Compare with cleared cookies"]
    Cleared --> Retry["Attempt refresh with original cookies"]
    Retry --> Unauthorized{{"HTTP 401?"}}
    Unauthorized -->|"Yes"| Pass["Logout behavior verified"]
    Unauthorized -->|"No"| Fail["Test failure"]
```

### Logout With Tenant Identifier

`testLogout()` performs the following steps:

1. Loads the configured user.
2. Discovers the tenant identifier.
3. Logs in and saves the original cookies.
4. Calls `AuthApi.logout(tenantId, oldCookies)`.
5. Compares the result with `AuthGenerator.clearedCookies()`.
6. Calls `AuthApi.attemptRefresh(user, oldCookies)` using the pre-logout cookies.
7. Requires the refresh attempt to return HTTP `401`.

The test therefore checks that logout returns a cleared authentication state and that the original credentials cannot be used to refresh a session afterward.

### Logout Without Tenant Identifier

`testLogoutWithoutTenantId()` uses the overload `AuthApi.logout(oldCookies)` and repeats the same cleared-cookie and HTTP `401` assertions. This protects the logout path that does not receive an explicit tenant identifier.

## Assertions and Expected Outcomes

| Test method | Required cookie result | Required follow-up result |
| --- | --- | --- |
| `testRefreshTokens()` | Refreshed cookies differ from the original cookies. | `UserApi.me()` reports `authenticated = true`. |
| `testRefreshTokensWithoutTenantId()` | Refreshed cookies differ from the original cookies. | `UserApi.me()` reports `authenticated = true`. |
| `testLogout()` | Returned cookies equal `AuthGenerator.clearedCookies()`. | Refresh with the original cookies returns `401`. |
| `testLogoutWithoutTenantId()` | Returned cookies equal `AuthGenerator.clearedCookies()`. | Refresh with the original cookies returns `401`. |

The assertions use AssertJ. Refresh tests use `isNotEqualTo` for cookie rotation and `isTrue` for authenticated identity confirmation. Logout tests use `isEqualTo` for deterministic cookie clearing and compare the raw response status with `401` for server-side invalidation.

## Test Metadata and Selection

The class carries the `oss` tag, so all four tests are categorized as OpenFrame OSS coverage. Each test also carries the `feature` tag. Refresh tests carry the `token` tag, while logout tests carry the `logout` tag.

The metadata supports focused execution by behavior:

- `oss`: select OpenFrame OSS tests.
- `feature`: select feature-level tests.
- `token`: select both refresh tests.
- `logout`: select both logout tests.

JUnit display names are intended to make reports readable: `Test Access tokens`, `Verify refresh of access tokens`, `Verify refresh of access tokens without tenantId`, `Verify logout`, and `Verify logout without tenantId`.

## Failure Interpretation

- **Cookie maps are equal after refresh:** the refresh endpoint did not rotate or return a new access-token cookie set as expected.
- **Cookies change but `isAuthenticated()` is false:** the returned cookies are unusable, incomplete, scoped incorrectly, or were not installed into the shared authentication context.
- **Logout does not return cleared cookies:** the client-facing logout response did not remove the expected authentication cookies.
- **Post-logout refresh is not `401`:** the server may still accept the pre-logout session, or the negative test may not be exercising the intended session state.
- **Tenant-aware and tenant-free variants diverge:** one of the API overloads may have inconsistent tenant resolution or authentication invalidation behavior.

## Dependencies and Boundaries

The module depends on the test-service authentication and user APIs rather than directly constructing HTTP requests. That keeps endpoint details inside `AuthApi`, `AuthFlow`, and `UserApi`, while this module owns the behavioral contract and assertions.

The provided source component does not include the implementations of those helper APIs, `BaseTest`, or the authentication backend. Consequently, this module documents their observable contracts from their call sites:

- Login must return a usable cookie map.
- Refresh must return a new usable cookie map.
- Logout must return the canonical cleared-cookie map.
- A refresh attempt after logout must expose HTTP `401`.
- The `me` endpoint must expose authentication state through `MeResponse`.

For implementation details of the shared test infrastructure, refer to the OpenFrame OSS Library source associated with the imported classes.

## Scope and Non-Goals

Authentication Token Tests does not verify password validity, password reset, invitation workflows, user creation, or general user lifecycle transitions. Those concerns belong to the sibling user-focused test modules. It also does not assert token internals, cryptographic claims, expiration timestamps, or cookie attributes directly; it validates the externally visible session behavior through API results.

## Maintenance Guidance

When changing authentication behavior, preserve coverage for both overload families: the methods that receive `tenantId` and the methods that resolve without it. Changes to cookie names, refresh semantics, logout responses, or the `me` response contract should be reflected in the assertions and helper APIs together.

When adding a new token scenario, retain the existing pattern of checking both state representation and behavior. For refresh, verify that cookies changed and that the authenticated user remains recognized. For logout, verify that cookies were cleared and that the old session is rejected.
