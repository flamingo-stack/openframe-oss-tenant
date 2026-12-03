# Auth Flow

## Overview

The Auth Flow module provides a fluent, test-oriented abstraction for obtaining OpenFrame authentication tokens through either the OSS tenant flow or the SaaS authorization flow. It is supplied by the `com.openframe.oss:openframe-test-service-core` library at version `7.0.11` and runs as part of this repository's OpenFrame test service.

The module exposes one common lifecycle through [`IAuthFlow`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/IAuthFlow.java), while the concrete implementations adapt the HTTP choreography and state required by each deployment model:

- [`AuthFlowOSS`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowOSS.java) delegates request construction to shared test APIs and stores OAuth state in an `AuthParts` object.
- [`AuthFlowSAAS`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowSAAS.java) performs the authorization requests directly, carries redirect locations between steps, and supports deployments with or without login-page CSRF protection.

## Architecture Overview

Both implementations follow the same six-stage contract. The interface deliberately hides the transport-specific state machine from callers, allowing tests to select the environment-specific implementation without changing the login sequence.

```mermaid
flowchart LR
    Caller["Test Caller"] --> Contract["IAuthFlow Contract"]
    Contract --> OSS["AuthFlowOSS"]
    Contract --> SAAS["AuthFlowSAAS"]
    OSS --> Tenant["Tenant Discovery"]
    SAAS --> Tenant
    OSS --> OAuthOSS["Shared OSS Auth API"]
    SAAS --> AuthServer["SaaS Authorization Server"]
    OAuthOSS --> Tokens["Access And Refresh Tokens"]
    AuthServer --> Tokens
```

The implementations are not application controllers. They are reusable integration-test clients. Every redirect is intentionally inspected rather than automatically followed so that each intermediate authorization value can be captured and supplied to the next request.

## Common Flow Contract

`IAuthFlow` defines the following ordered operations:

1. `discoverTenant()` resolves the tenant associated with the supplied `User`.
2. `startFlow()` begins the OAuth or login redirect sequence.
3. `initAuth()` follows the authorization initialization redirect.
4. `postCredentials()` submits the user's credentials.
5. `getAuthCode()` follows the authorization result and captures the authorization code where applicable.
6. `extractTokens()` completes the exchange and returns the available token cookies.

The first five operations return the concrete flow instance, enabling a fluent call chain. The final operation returns a `Map<String, String>` containing only the `access_token` and `refresh_token` cookies when those cookies are present.

```mermaid
sequenceDiagram
    participant Test as "Test Case"
    participant Flow as "Auth Flow"
    participant Tenant as "Tenant API"
    participant Auth as "Authorization Service"

    Test->>Flow: discoverTenant()
    Flow->>Tenant: Resolve tenant for User
    Tenant-->>Flow: Tenant identity
    Test->>Flow: startFlow()
    Flow->>Auth: Begin authorization redirect
    Auth-->>Flow: 302 redirect and session state
    Test->>Flow: initAuth()
    Flow->>Auth: Follow initialization redirect
    Auth-->>Flow: 302 redirect and cookies
    Test->>Flow: postCredentials()
    Flow->>Auth: Submit credentials
    Auth-->>Flow: 302 redirect
    Test->>Flow: getAuthCode()
    Flow->>Auth: Follow authorization result
    Auth-->>Flow: 302 redirect with code or next location
    Test->>Flow: extractTokens()
    Flow->>Auth: Exchange or complete token flow
    Auth-->>Flow: 302 response with token cookies
    Flow-->>Test: Token map
```

## OSS Authentication Flow

The OSS implementation is defined in [`AuthFlowOSS.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowOSS.java).

### State Management

`AuthFlowOSS` stores two pieces of state:

- The `User` supplied to its constructor.
- An `AuthParts` object created after tenant discovery. The object holds the tenant-derived authorization inputs, OAuth state, code challenge, authorization code, and accumulated cookies.

`discoverTenant()` calls `TenantApi.discoverTenant(user)` and passes the resulting tenant identifier to `generateAuthParts(user, tenantId)`. The implementation therefore does not begin the OAuth sequence until tenant-specific authorization data has been prepared.

### Redirect And Cookie Handling

`startFlow()` calls the shared `startOAuthFlow(authParts)` API and requires an HTTP `302` response. It parses `state` and `code_challenge` from the response `Location` header, then stores them in `AuthParts` together with the initial response cookies.

`initAuth()` and `postCredentials()` call the corresponding shared authorization APIs. Both require `302` responses and merge newly returned cookies into the existing cookie map rather than replacing earlier session cookies.

`getAuthCode()` calls `getAuthorizationCode(authParts)`, requires a `302`, extracts the `code` query parameter from the redirect location, and stores it in `AuthParts`.

Finally, `extractTokens()` calls `exchangeCodeForTokens(authParts)`, requires a `302`, and copies only `access_token` and `refresh_token` from the response cookies into a new result map. Other response cookies are intentionally excluded from the public result.

```mermaid
flowchart TD
    Start["OSS Flow Starts"] --> Discover["Discover Tenant"]
    Discover --> Build["Build AuthParts"]
    Build --> Begin["Start OAuth Flow"]
    Begin --> Capture["Capture State, Code Challenge, And Cookies"]
    Capture --> Init["Initialize Authorization"]
    Init --> Credentials["Post Credentials"]
    Credentials --> Code["Get Authorization Code"]
    Code --> Exchange["Exchange Code For Tokens"]
    Exchange --> Result["Return Access And Refresh Token Cookies"]
```

## SaaS Authentication Flow

The SaaS implementation is defined in [`AuthFlowSAAS.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/api/auth/AuthFlowSAAS.java).

### Redirect State

`AuthFlowSAAS` keeps the following state independently of `AuthParts`:

- The constructor-supplied `User`.
- `tenantId`, populated by tenant discovery.
- `nextLocation`, the redirect target for the next authorization request.
- `allCookies`, a cumulative cookie map shared across the flow.

`startFlow()` sends a `GET` request to `oauth/login` at the configured authentication URL with the discovered `tenantId` query parameter. Redirect following is disabled. The method requires `302`, stores the `Location` header in `nextLocation`, and accumulates response cookies.

`initAuth()` follows `nextLocation` with redirect following disabled, requires another `302`, replaces `nextLocation` with the next redirect target, and merges any returned cookies.

### Credential Submission And CSRF Compatibility

`postCredentials()` first performs a `GET` of the current `nextLocation` to retrieve the login page. This request is required because some authorization-service deployments protect `POST /login` with Spring Security CSRF and provide the token only as a hidden `_csrf` form field. The login-page response must be `200` and its cookies are merged into `allCookies`.

The implementation extracts `_csrf` with a regular expression that accepts either attribute order:

- `name="_csrf"` followed by `value="..."`
- `value="..."` followed by `name="_csrf"`

If the field exists, it is added to the form alongside the user's email and password. If it does not exist, credentials are submitted without it. This optional behavior supports environments that have not yet enabled CSRF on the login endpoint.

The credentials are posted to `nextLocation` with URL encoding enabled for the form body, redirects disabled, and the current `JSESSIONID` cookie. A `302` response is required; its location becomes the next flow target and its cookies are accumulated.

### Authorization Code And Tokens

`getAuthCode()` performs a `GET` on `nextLocation` with the current `JSESSIONID`, requires `302`, and advances to the next redirect. Unlike the OSS implementation, it does not parse or store an authorization code locally because the SaaS flow carries the continuation through the redirect location.

`extractTokens()` performs the final `GET` using all accumulated cookies, requires `302`, and returns only the `access_token` and `refresh_token` cookies that appear in the response.

```mermaid
flowchart TD
    Start["SaaS Flow Starts"] --> Discover["Discover Tenant"]
    Discover --> Login["GET oauth/login With tenantId"]
    Login --> Init["Follow Redirect"]
    Init --> Page["GET Login Page"]
    Page --> Csrf{{"CSRF Field Present?"}}
    Csrf -->|"Yes"| PostToken["POST Credentials And CSRF Token"]
    Csrf -->|"No"| PostPlain["POST Credentials"]
    PostToken --> Code["Follow Authorization Redirect"]
    PostPlain --> Code
    Code --> Final["GET Final Redirect With Cookies"]
    Final --> Result["Return Access And Refresh Token Cookies"]
```

## HTTP And Security Invariants

The flows enforce the following invariants through Rest Assured response assertions:

- Authorization redirects must return HTTP `302`.
- The SaaS login page must return HTTP `200` before credentials are posted.
- Redirects are not followed automatically, because `Location` headers and intermediate cookies are part of the protocol state.
- HTTPS certificate validation is relaxed for these test requests through Rest Assured. This is appropriate to the test-client context but should not be treated as a production transport-security recommendation.
- The SaaS flow preserves the session through `JSESSIONID`; the OSS flow preserves the full accumulated cookie map in `AuthParts`.
- Token extraction exposes only access and refresh token cookies, limiting the result surface to credentials expected by downstream tests.
- Missing SaaS CSRF input is tolerated for compatibility with older authorization-service deployments, while a present token is always submitted.

## Failure Behavior And Diagnostics

Failures are surfaced immediately by `response.then().statusCode(...)`. A non-redirect response stops the flow at the step that received it, making authentication failures visible at the protocol boundary rather than allowing a later request to fail with incomplete state.

The SaaS implementation logs an informational message when the login page has no CSRF field. Neither implementation logs credentials or token values in the shown code. Callers should treat the returned token map as sensitive and avoid writing it to test reports or general application logs.

## Usage Model

A caller selects the implementation appropriate to its deployment and executes the shared lifecycle in order. The concrete return types make the normal sequence fluent, while the interface allows callers that depend only on the common contract to remain implementation-neutral.

```java
Map<String, String> tokens = new AuthFlowOSS(user)
        .discoverTenant()
        .startFlow()
        .initAuth()
        .postCredentials()
        .getAuthCode()
        .extractTokens();
```

The SaaS implementation follows the same conceptual sequence:

```java
Map<String, String> tokens = new AuthFlowSAAS(user)
        .discoverTenant()
        .startFlow()
        .initAuth()
        .postCredentials()
        .getAuthCode()
        .extractTokens();
```

## Component Responsibilities

| Component | Responsibility |
|---|---|
| `IAuthFlow` | Defines the deployment-independent authentication lifecycle and token result contract. |
| `AuthFlowOSS` | Implements OSS tenant discovery, shared OAuth API calls, OAuth parameter capture, authorization-code storage, and token-cookie extraction. |
| `AuthFlowSAAS` | Implements direct SaaS authorization-server requests, redirect chaining, cumulative cookie handling, and optional CSRF form submission. |
| `TenantApi` | Resolves the tenant identifier used to initialize either concrete flow. It is called by both implementations. |
| Shared OSS auth APIs | Construct the OSS requests for starting authorization, initialization, credential submission, authorization-code retrieval, and token exchange. |
| Rest Assured | Executes HTTP requests, controls redirect behavior, reads response headers and cookies, and performs status assertions. |

## Source And Dependency Context

The Auth Flow source is part of the OpenFrame OSS Library rather than a source file in this repository. This repository consumes it through `com.openframe.oss:openframe-test-service-core` version `7.0.11`. The source links above point to the exact library revision represented by the provided components.
