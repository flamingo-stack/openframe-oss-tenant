# Openframe Security Oauth

## Overview

The Openframe Security Oauth module is the OAuth 2.0 browser and mobile authentication boundary used by the OpenFrame Gateway. It is supplied by the `com.openframe.oss:openframe-security-oauth` library at version `7.0.11` and is assembled into the tenant service at runtime.

The module exposes reactive `/oauth` endpoints that coordinate authorization redirects, callback handling, token refresh, logout, native Apple authentication, mobile signup handoffs, and short-lived development or mobile token exchange tickets. It does not implement the authorization server itself. Instead, it delegates token and authorization-code operations to `OAuthBffService`, while this module owns HTTP behavior, cookies, redirect policy, error mapping, and client-facing response conventions.

The module runs in `openframe/services/openframe-gateway`, alongside the gateway's authentication and routing infrastructure. Its controller is enabled only when `openframe.gateway.oauth.enable` is `true`.

## Module Responsibilities

- Start OAuth authorization-code flows with state and state-cookie protection.
- Preserve or clear authentication cookies according to the operation being performed.
- Complete OAuth callbacks and redirect the browser to a sanitized destination.
- Refresh access and refresh tokens from either cookies or mobile request headers.
- Revoke refresh tokens and clear authentication cookies during logout.
- Support native Sign in with Apple exchange and registration flows for mobile clients.
- Transfer tokens to mobile or development clients through single-use, expiring tickets.
- Enforce exact allow-list checks before forwarding signup tickets, cancellation signals, or development tickets to a client-controlled redirect.
- Provide an extension point for deployment-specific forwarded-header behavior.

## Architecture Overview

```mermaid
flowchart LR
    Client["Browser or Mobile Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Controller["OAuth BFF Controller"]
    Controller --> Service["OAuth BFF Service"]
    Controller --> Cookies["Cookie Service"]
    Controller --> Redirects["Redirect Target Resolver"]
    Controller --> Tickets["OAuth Dev Ticket Store"]
    Service --> Authorization["Authorization Server"]
    Service --> Identity["Identity and Tenant Resolution"]
    Controller --> Client
    Tickets --> Client
```

### Runtime Composition

| Component | Responsibility | Runtime role |
| --- | --- | --- |
| `OAuthBffController` | HTTP endpoints, response construction, cookie and redirect coordination | Gateway web boundary |
| `OAuthBffService` | Authorization URL construction, callback processing, token refresh, revocation, Apple operations, and signup completion | Delegated OAuth workflow service |
| `CookieService` | Adds and clears authentication, state, and SAS cookies | Browser session transport |
| `RedirectTargetResolver` | Sanitizes redirect targets and determines whether a target may receive a ticket | Open redirect protection |
| `InMemoryOAuthDevTicketStore` | Default single-use token handoff store | Development and mobile handoff fallback |
| `NoopForwardedHeadersContributor` | Default no-op forwarded-header strategy | Deployment extension point |

The latter three implementations are conditional defaults. A deployment can provide another bean for the corresponding interface without changing the controller contract.

## Request and Response Model

The controller uses Spring WebFlux and returns Reactor `Mono` values. Successful browser transitions generally return HTTP `302 Found` with a `Location` header. Token-setting operations generally return HTTP `204 No Content` and set authentication cookies. Mobile and development flows may additionally return access and refresh tokens in response headers or a short-lived ticket.

The controller uses these transport mechanisms:

- **Authentication cookies:** Set after successful callback, refresh, native Apple exchange, and native Apple registration.
- **OAuth state cookie:** Set when an authorization redirect is started and cleared after callback success or failure.
- **Refresh-token header:** Accepted when a refresh cookie is unavailable, primarily for mobile clients.
- **Access and refresh response headers:** Added for development-ticket and mobile-auth flows so existing native token-storage paths can consume them.
- **Redirect query parameters:** Used only after the redirect target has passed the resolver's policy checks.

## OAuth Browser Flow

### Authorization Start

`GET /oauth/login` accepts `tenantId` and optional `redirectTo`, `provider`, and `authMobile` parameters. The controller clears stale SAS and OAuth state cookies, asks `OAuthBffService` to build an authorization redirect, signs or encodes the resulting state through `buildStateJwt`, and stores the state token in an OAuth state cookie. It then returns `302 Found` to the authorization URL.

The `authMobile` request flag is honored only when `openframe.gateway.oauth.mobile-auth-enabled` is enabled. This prevents a caller from activating mobile behavior when the deployment has disabled it.

### Continue Flow

`GET /oauth/continue` starts the same PKCE/state authorization setup without clearing the current authentication session. This is intended for continuation flows after an SSO finalization where an authenticated principal already exists. Stale OAuth state cookies are still removed before a new state cookie is issued.

### Callback Completion

`GET /oauth/callback` accepts the authorization `code` and `state`. The service validates and exchanges the code, then the controller:

1. Sanitizes the returned redirect target.
2. Optionally creates a development or mobile handoff ticket when the target is eligible.
3. Sets access and refresh cookies.
4. Clears the OAuth state cookie.
5. Redirects the browser to the final target.

Failures are logged and redirected to the configured `openframe.auth.error-url` with a `ref` value derived from `AuthFlowException`. Unknown failures use `SSO_LOGIN_FAILED`. The state cookie is also cleared on this error redirect.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Gateway as "Gateway"
    participant Auth as "Authorization Server"
    participant OAuth as "OAuth Service"

    Client->>Gateway: GET /oauth/login
    Gateway->>OAuth: Build authorization redirect
    OAuth-->>Gateway: URL and state data
    Gateway-->>Client: 302 to authorization URL and state cookie
    Client->>Auth: Authorize with state and PKCE
    Auth-->>Client: Redirect with code and state
    Client->>Gateway: GET /oauth/callback
    Gateway->>OAuth: Exchange code and validate state
    OAuth-->>Gateway: Tokens and redirect target
    Gateway-->>Client: 302 target with auth cookies
```

## Token Refresh and Logout

### Refresh

`POST /oauth/refresh` accepts an optional `tenantId`. The refresh token is read from the refresh cookie first. If no cookie is present, the controller reads the `REFRESH_TOKEN_HEADER` request header, which supports native clients.

The service uses one of two lookup modes:

- `refreshTokensPublic(tenantId, token, request)` when a tenant is supplied.
- `refreshTokensByLookup(token, request)` when the tenant must be resolved from the token.

A successful refresh returns `204 No Content`, replaces authentication cookies, and may include token headers for development or mobile requests. Missing credentials return `401` with cleared cookies. A rejected refresh token returns a plain `401` without clearing cookies. This distinction is deliberate: with refresh-token rotation, a concurrent stale request must not erase a newer cookie established by the winning refresh request.

Upstream refresh failures preserve the upstream HTTP status. Unexpected failures return `502 Bad Gateway`.

### Logout

`GET /oauth/logout` clears authentication cookies immediately and asks the service to revoke the refresh token. The refresh token is selected from the cookie or, for mobile clients, the refresh-token header. Tenant-specific revocation is used when `tenantId` is present; otherwise the service performs lookup-based revocation. The endpoint returns `204 No Content` with cookie-clearing headers.

## Native Apple Authentication

Native Apple support is available only when mobile authentication is enabled. Both endpoints validate required request fields before invoking the service.

### Native Exchange

`POST /oauth/apple/native-exchange` accepts an identity token, authorization code, optional nonce, optional tenant ID, and optional user-name fields.

- If a tenant ID is supplied, the service exchanges directly against that tenant.
- If no tenant ID is supplied, the service discovers the tenant from the verified Apple identity token. This supports Hide My Email identities whose relay address may not be available for email discovery.
- If the identity has no account, the endpoint returns `409` with `{"error":"registration_required"}`.
- On success, the endpoint returns `204 No Content`, authentication cookies, and mobile token headers.
- Disabled mobile authentication returns `404`; malformed input returns `400`; other exchange failures return `401`.

### Native Registration

`POST /oauth/apple/native-register` creates a tenant from the verified Apple identity and the supplied tenant name and domain, then immediately exchanges the same authorization code. Discovery does not consume the authorization code, preserving replay protection while allowing signup and sign-in to complete in one request.

Domain conflicts, existing-account conditions, and other argument failures are returned as `400` with an `error` value. Authentication or upstream failures return `401`.

## Mobile Signup and Handoff Flows

### Signup Continuation

`GET /oauth/signup-continue` receives an opaque `signupTicket` and a requested `redirectTo`. The controller forwards the ticket only when the redirect is an exact allow-listed URI. Otherwise it falls back to `openframe.gateway.oauth.signup-continue-page`, whose default is `/auth/sso-continue`.

This endpoint is the final redirect-policy hop. The authorization server carries the requested destination but does not decide whether a native or external target may receive the ticket.

### Join Return

`GET /oauth/join-return` handles cancellation or expiration from the mobile consent page. An exact allow-listed redirect receives an optional `error` query parameter containing the supplied reason. Non-allow-listed targets fall back to `openframe.gateway.oauth.join-cancel-page`, whose default is `/auth/login`.

### Signup Completion

`POST /oauth/login/sso/complete` completes a mobile signup using a server-side ticket, tenant name, tenant domain, and optional attribution data. The service registers the tenant and returns a token handoff ticket created by `OAuthDevTicketStore`. The response is an object containing `devTicket`; tokens are not placed in the WebView response body.

## Development and Mobile Tickets

`GET /oauth/dev-exchange` consumes a ticket and returns `204 No Content` with access and refresh token headers. It returns `404` when the ticket is missing, expired, already consumed, or when both development tickets and mobile authentication are disabled.

The default `InMemoryOAuthDevTicketStore` has these properties:

- Uses a concurrent map for thread-safe access within one gateway instance.
- Generates opaque UUID ticket identifiers.
- Stores tokens only until the configured TTL, defaulting to 120 seconds.
- Removes expired entries whenever a new ticket is created.
- Removes a ticket before returning its value, making consumption single-use.
- Uses UTC system time by default, while exposing a clock-based constructor for deterministic tests.

This default store is process-local. Deployments that require ticket sharing across multiple gateway instances should provide another `OAuthDevTicketStore` implementation.

```mermaid
flowchart TD
    Callback["OAuth callback or signup completion"] --> Eligibility{"Allowed ticket target?"}
    Eligibility -->|"Yes"| Create["Create single-use ticket"]
    Eligibility -->|"No"| Browser["Use safe browser target"]
    Create --> Redirect["Redirect with devTicket"]
    Redirect --> Exchange["GET /oauth/dev-exchange"]
    Exchange --> Consume["Atomically remove ticket"]
    Consume --> Tokens["Return token headers"]
    Consume --> Expired["404 when absent or expired"]
```

## Redirect Security

`DefaultRedirectTargetResolver` applies the default OSS redirect policy:

1. Prefer the requested `redirectTo`; otherwise use the request `Referer`.
2. Accept safe relative paths.
3. Accept exact entries in `openframe.gateway.redirect.allowed-uris`.
4. When development tickets are enabled, accept localhost origins for development handoffs.
5. Convert an absolute URL on the gateway's own origin into a relative path and query string.
6. Send all other values to `/`.

The resolver compares scheme, host, and effective port when determining same-origin URLs. Default ports are normalized to `443` for HTTPS and `80` for HTTP. Exact allow-list matching is string-based and uses comma-separated configuration values.

The controller separately checks `canReceiveDevTicket` before appending a ticket to a callback target. This prevents access and refresh tokens represented by a ticket from being sent to arbitrary origins. The signup and join-return endpoints use `isAllowedRedirectUri` directly because those flows intentionally require an exact native callback allow-list.

## Configuration

| Property | Default | Purpose |
| --- | --- | --- |
| `openframe.gateway.oauth.enable` | disabled unless set to `true` | Enables the OAuth BFF controller |
| `openframe.gateway.oauth.state-cookie-ttl-seconds` | `180` | Lifetime of the OAuth state cookie |
| `openframe.gateway.oauth.dev-ticket-enabled` | `false` | Enables development ticket behavior and token headers where applicable |
| `openframe.gateway.oauth.dev-ticket-ttl-seconds` | `120` | Lifetime of an in-memory ticket |
| `openframe.gateway.oauth.mobile-auth-enabled` | `true` | Enables mobile authentication endpoints and mobile flow behavior |
| `openframe.gateway.oauth.signup-continue-page` | `/auth/sso-continue` | Fallback for an unsafe signup continuation target |
| `openframe.gateway.oauth.join-cancel-page` | `/auth/login` | Fallback for an unsafe join-return target |
| `openframe.gateway.redirect.allowed-uris` | empty | Comma-separated exact redirect URI allow-list |
| `openframe.auth.error-url` | deployment-specific | Destination for browser authentication errors |

The OAuth service also receives request context and forwarded-header contributions through its service interfaces. The default `NoopForwardedHeadersContributor` adds no headers; a deployment-specific bean can replace it when an upstream identity provider requires forwarded host, scheme, or prefix information.

## Extension Points and Conditional Beans

The module is designed to provide safe defaults without preventing tenant deployments from supplying infrastructure-specific implementations:

- `RedirectTargetResolver`: replace the default resolver for tenant-aware or deployment-specific redirect rules.
- `OAuthDevTicketStore`: replace the in-memory store with a shared or durable implementation.
- `ForwardedHeadersContributor`: replace the no-op contributor when proxy metadata must be forwarded upstream.

Each default is guarded by `@ConditionalOnMissingBean`, and the default header contributor is also marked `@Primary`. Overrides should preserve the security invariants: ticket values must remain opaque and single-use, redirect targets must remain constrained, and forwarded headers must not be derived from untrusted input without proxy policy.

## Error Handling and Security Invariants

- OAuth callback failures are converted into redirects to the configured error URL rather than exposing internal exceptions to the browser.
- Refresh-token rejection does not clear cookies, protecting a potentially newer session from a concurrent stale request.
- Explicit logout is the operation that clears an established authentication session after revocation is attempted.
- Native Apple registration requires both identity credentials and tenant metadata before any registration work begins.
- Mobile endpoints are disabled with `404` when the mobile feature is off, reducing feature exposure.
- State cookies are created for authorization starts and cleared after callback success or failure.
- Redirect targets are sanitized before use, and development tickets are appended only to eligible targets.
- In-memory tickets expire and are removed on consumption, preventing replay within the configured process.

## Source Components

The implementation is provided by the OpenFrame OSS Library. The source files used by this module are:

- [`OAuthBffController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/controller/OAuthBffController.java) — reactive OAuth endpoints and response policy.
- [`NoopForwardedHeadersContributor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/headers/NoopForwardedHeadersContributor.java) — default forwarded-header extension point.
- [`InMemoryOAuthDevTicketStore`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/service/InMemoryOAuthDevTicketStore.java) — expiring, single-use ticket fallback.
- [`DefaultRedirectTargetResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/service/redirect/DefaultRedirectTargetResolver.java) — default redirect sanitization and allow-list policy.

## Operational Notes

The module's default ticket store and default redirect resolver are appropriate for an OSS gateway deployment with one process and explicit redirect configuration. Multi-instance deployments should evaluate whether ticket exchange must be shared across instances and should provide a corresponding store implementation when required. Operators should keep `openframe.gateway.redirect.allowed-uris` narrowly scoped, use HTTPS native callback URIs where possible, and keep OAuth state and dev-ticket TTLs short enough to limit replay windows.
