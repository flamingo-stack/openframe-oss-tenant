# Auth Flow

## Overview

The Auth Flow module is a reusable authentication test abstraction from the OpenFrame OSS Library. It models the browser-style OAuth login sequence used by the OpenFrame test service and exposes the sequence through a common, fluent contract.

This repository runs the library's test service through the `openframe-test` service. The implementation is supplied by the pinned `com.openframe.oss:openframe-test-service-core` dependency at version `7.0.11`; the source files documented here are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth).

The module supports two deployment-oriented variants:

- **OSS authentication** uses the tenant discovery endpoint and shared API helpers to carry OAuth state, cookies, the authorization code, and tokens.
- **SaaS authentication** follows redirect locations directly, maintains a shared session cookie map, and handles the authorization service's optional login-page CSRF token.

Both variants return access and refresh tokens as a map while preserving the same six-step lifecycle.

## Architecture Overview

`IAuthFlow` defines the lifecycle. `AuthFlowOSS` and `AuthFlowSAAS` implement the lifecycle for different authorization topologies. Tenant discovery is performed before the authorization request so the flow can bind login to the correct tenant.

```mermaid
flowchart LR
    Test["Authentication Test"] --> Contract["IAuthFlow"]
    Contract --> Oss["AuthFlowOSS"]
    Contract --> Saas["AuthFlowSAAS"]
    Oss --> Tenant["TenantApi"]
    Saas --> Tenant
    Oss --> OssApi["OSS Auth API Helpers"]
    Saas --> AuthServer["SaaS Authorization Server"]
    OssApi --> State["OAuth State and Cookies"]
    AuthServer --> State
    State --> Code["Authorization Code"]
    Code --> Tokens["Access and Refresh Tokens"]
```

### Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `IAuthFlow` | Defines the shared authentication lifecycle and token extraction contract. |
| `AuthFlowOSS` | Executes the OSS tenant discovery and OAuth operations through `TenantApi` and static `AuthApi` helpers. |
| `AuthFlowSAAS` | Executes redirect-based SaaS authentication against the configured authorization URL. |
| Tenant discovery | Resolves the tenant identifier associated with the test user. |
| Cookie and redirect state | Carries session continuity, OAuth state, code challenge, and redirect locations between steps. |
| Token extraction | Selects `access_token` and `refresh_token` cookies from the final response. |

## Authentication Lifecycle

The public lifecycle is intentionally ordered. Each method prepares state consumed by the next method, so callers should not skip steps.

```mermaid
sequenceDiagram
    participant Test as "Test"
    participant Flow as "Auth Flow"
    participant Tenant as "Tenant API"
    participant Provider as "Authorization Service"
    participant Result as "Token Result"

    Test->>Flow: discoverTenant()
    Flow->>Tenant: Resolve tenant for user
    Tenant-->>Flow: tenant identifier
    Test->>Flow: startFlow()
    Flow->>Provider: Start OAuth request
    Provider-->>Flow: 302 redirect plus cookies and state
    Test->>Flow: initAuth()
    Flow->>Provider: Follow authorization redirect
    Provider-->>Flow: 302 redirect plus session cookies
    Test->>Flow: postCredentials()
    Flow->>Provider: Submit credentials
    Provider-->>Flow: 302 redirect
    Test->>Flow: getAuthCode()
    Flow->>Provider: Continue authorization redirect
    Provider-->>Flow: 302 redirect plus authorization code
    Test->>Flow: extractTokens()
    Flow->>Provider: Exchange code or complete token redirect
    Provider-->>Result: access_token and refresh_token cookies
```

## Shared Contract

The [IAuthFlow interface](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/IAuthFlow.java) declares:

1. `discoverTenant()` to resolve the user's tenant.
2. `startFlow()` to begin OAuth authorization.
3. `initAuth()` to initialize the authorization session.
4. `postCredentials()` to submit the user's credentials.
5. `getAuthCode()` to obtain the authorization code.
6. `extractTokens()` to return the resulting token cookies.

The first five operations return the flow instance in each concrete implementation, enabling a fluent call chain. The final operation returns `Map<String, String>` because it produces credentials rather than another intermediate flow state.

## OSS Flow

The [AuthFlowOSS implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowOSS.java) stores the user and an `AuthParts` object.

### State Preparation

`discoverTenant()` calls `TenantApi.discoverTenant(user)`, then creates the OAuth request state with `generateAuthParts(user, tenantId)`. This establishes the tenant-bound inputs used by the subsequent `AuthApi` operations.

`startFlow()` calls `startOAuthFlow(authParts)` and requires an HTTP 302 response. It reads the `Location` header, extracts `state` and `code_challenge` query parameters, and stores the response cookies in a new mutable map. These values are written back into `AuthParts` for later requests.

### Credential and Code Stages

`initAuth()` calls `initiateAuthorization(authParts)` and merges returned cookies into the existing cookie map.

`postCredentials()` calls `submitCredentials(authParts)` and again merges response cookies. Cookie merging is important because each redirect may add or replace session state.

`getAuthCode()` calls `getAuthorizationCode(authParts)`, reads the `code` query parameter from the redirect location, and stores it as the authorization code.

### Token Extraction

`extractTokens()` calls `exchangeCodeForTokens(authParts)`. It requires a 302 response and copies only `access_token` and `refresh_token` from the response cookies into a new result map. Other cookies are deliberately not exposed as authentication results.

## SaaS Flow

The [AuthFlowSAAS implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowSAAS.java) follows the configured authorization server directly. It stores the user, tenant identifier, current redirect location, and an aggregate cookie map.

### Redirect State

`discoverTenant()` resolves and stores the tenant identifier. `startFlow()` sends a request to `oauth/login` with `tenantId`, disables automatic redirect following, requires 302, stores the `Location` header in `nextLocation`, and adds response cookies to `allCookies`.

`initAuth()` requests `nextLocation` without automatically following the redirect. The next location and any returned cookies replace or extend the current flow state.

### CSRF-Aware Credential Submission

`postCredentials()` first performs a GET of the current login location. The GET is required because deployments that enforce CSRF protection provide the `_csrf` value in a hidden login-page input and bind it to the session cookie returned with that page.

The implementation extracts `_csrf` with a regular expression that accepts either common HTML attribute order. If the field exists, it is included with `username` and `password` in the form submission. If it does not exist, credentials are submitted without it so the same flow remains compatible with deployments whose authorization service predates the CSRF-protected login page.

The credential POST uses the current `JSESSIONID`, enables form encoding, disables automatic redirect following, requires 302, updates `nextLocation`, and merges returned cookies.

### Code and Token Stages

`getAuthCode()` performs a GET of `nextLocation` with the current `JSESSIONID`, requires 302, and advances `nextLocation` to the next redirect. Unlike the OSS implementation, the authorization code is not copied into a separate field; it remains encoded in the redirect chain and is consumed by the next request.

`extractTokens()` performs the final GET with all accumulated cookies and returns only `access_token` and `refresh_token` when present.

## Request and State Invariants

The implementations share several invariants that make the flow deterministic:

- Redirects are not followed automatically. Each 302 response is inspected so the next authentication stage can be controlled explicitly.
- Every expected redirect response is asserted with HTTP status 302. The SaaS login-page fetch is the exception and is expected to return 200.
- Cookies are accumulated across responses rather than replaced wholesale.
- The final result contains only access and refresh token cookies, and either entry may be absent if the authorization service did not return it.
- The flow is stateful and intended for one user authentication attempt at a time. A flow instance should not be shared concurrently between unrelated tests.
- Requests use relaxed HTTPS validation, matching the test-service environment rather than production-grade certificate verification.

## Failure Points and Diagnostics

| Stage | Observable failure | Likely area to inspect |
| --- | --- | --- |
| Tenant discovery | Tenant lookup fails or returns no tenant | User identity, tenant mapping, and tenant service availability |
| Start flow | Response is not 302 or lacks a usable `Location` header | Authorization route, tenant parameter, and gateway configuration |
| Initialization | Redirect chain or session cookies are missing | Redirect target and cookie propagation |
| Credential submission | SaaS login page is not 200 or credential POST is not 302 | User credentials, `JSESSIONID`, login-page CSRF field, and authorization-service version |
| Authorization code | Redirect does not contain the expected code or next location | OAuth callback configuration and state continuity |
| Token extraction | Token map is empty or incomplete | Final redirect, response cookies, token issuance, and cookie scope |

When diagnosing a failure, preserve the response status, `Location` header, and cookie names without logging secret cookie values. The implementation intentionally keeps redirect handling visible because a redirect can carry the state needed by the next operation.

## Integration With This Repository

The module is part of the `openframe-test-service-core` artifact consumed by this repository's `openframe-test` service. The repository ecosystem pins the OpenFrame OSS Library dependency to version `7.0.11`. The service is delivered as the `openframe-test` test component in the OpenFrame deployment, while the authentication flow itself remains library code.

The Auth Flow module does not define application endpoints or persistence. It is a test-support integration layer over tenant discovery, the authorization service, OAuth redirects, and response cookies.

## Security Considerations

- Treat the returned token map as secret material and avoid printing it in test logs.
- Do not log passwords, CSRF values, authorization codes, or complete cookie headers.
- Preserve the per-flow cookie jar and avoid sharing it across users or parallel test cases.
- Keep redirect following disabled when extending the flow so intermediate authorization state remains inspectable.
- Retain the conditional CSRF behavior unless all supported authorization-service deployments enforce the same login contract.

## Source References

- [AuthFlowOSS.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowOSS.java)
- [AuthFlowSAAS.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowSAAS.java)
- [IAuthFlow.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/IAuthFlow.java)
