# Openframe Security Oauth

## Purpose and Scope

The Openframe Security Oauth module is the OAuth boundary used by the OpenFrame gateway. It adapts browser, mobile, and native Apple sign-in flows to the gateway's session model by coordinating authorization redirects, callback processing, token refresh, logout, redirect validation, and short-lived handoffs between a web view and a native client.

The module is supplied by the `com.openframe.oss:openframe-security-oauth` library at version `7.0.11`. In this repository, the library runs in `openframe/services/openframe-gateway`. The documented source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth).

The module contains four core components:

- `OAuthBffController`: exposes the `/oauth` HTTP surface and translates OAuth service results into redirects, cookies, headers, and status codes.
- `NoopForwardedHeadersContributor`: provides a safe default implementation when a deployment does not supply forwarded-header behavior.
- `InMemoryOAuthDevTicketStore`: provides expiring, single-use tickets for mobile or development handoffs.
- `DefaultRedirectTargetResolver`: validates and normalizes post-authentication redirect destinations.

The controller delegates protocol exchanges and tenant-aware operations to `OAuthBffService`, while the surrounding gateway supplies the cookie service, request context, and any deployment-specific implementations of the extension interfaces.

## Runtime Architecture

```mermaid
flowchart LR
    Browser["Browser or WebView"] --> Gateway["OpenFrame Gateway"]
    Native["Native Mobile Client"] --> Gateway
    Gateway --> Controller["OAuthBffController"]
    Controller --> OAuthService["OAuthBffService"]
    Controller --> Cookies["CookieService"]
    Controller --> Redirects["RedirectTargetResolver"]
    Controller --> Tickets["OAuthDevTicketStore"]
    OAuthService --> Authorization["Authorization Server"]
    OAuthService --> Tokens["Token and Tenant Services"]
    Redirects --> AllowList["Configured Redirect Allow-List"]
    Tickets --> Client["Native or Development Client"]
```

`OAuthBffController` is conditionally enabled only when `openframe.gateway.oauth.enable` is `true`. This keeps the OAuth HTTP surface out of gateway deployments that do not enable the feature. The controller is reactive: all endpoint methods return Reactor `Mono` values, and token or authorization-server work remains asynchronous.

## Component Responsibilities

### OAuthBffController

`OAuthBffController` is a Spring WebFlux REST controller mapped to `/oauth`. It owns HTTP concerns rather than implementing the upstream OAuth protocol itself. Its responsibilities include:

- clearing stale or invalid authentication state before a new flow;
- creating and clearing OAuth state cookies;
- converting successful token responses into authentication cookies;
- optionally exposing tokens through response headers for mobile and development flows;
- appending one-time tickets only to approved redirect destinations;
- mapping authentication failures to the configured error page;
- preserving cookies during refresh-token races; and
- enforcing the mobile-auth feature flag for native flows.

The controller injects `OAuthBffService`, `OAuthDevTicketStore`, `CookieService`, and `RedirectTargetResolver`. The service performs the actual authorization-server interaction, the cookie service owns cookie names and attributes, the ticket store prevents tokens from being placed directly in a web-view redirect, and the redirect resolver prevents unsafe destinations.

### NoopForwardedHeadersContributor

`NoopForwardedHeadersContributor` is the default `@Primary` implementation of `ForwardedHeadersContributor`. Its `contribute` method intentionally does nothing. It is active only when another contributor has not been registered, so deployments that need proxy- or tenant-specific forwarded headers can replace it without changing the OAuth controller.

This default avoids inventing forwarded headers. The request's existing headers remain unchanged unless a deployment supplies a specialized contributor.

### InMemoryOAuthDevTicketStore

`InMemoryOAuthDevTicketStore` implements `OAuthDevTicketStore` with a `ConcurrentHashMap`. A created ticket contains a `TokenResponse` and an expiration instant:

1. `createTicket` removes entries already expired according to the injected `Clock`.
2. It generates a UUID and stores the token response until the configured TTL.
3. `consumeTicket` atomically removes the identifier from the map.
4. The removed entry is returned only if it has not expired.

The remove-before-return behavior makes tickets single-use, including when two consumers attempt to redeem the same ticket. The default TTL is 120 seconds and can be changed with `openframe.gateway.oauth.dev-ticket-ttl-seconds`.

Because this store is process-local, tickets are not shared between gateway replicas and are lost on restart. A distributed or persistent implementation can replace it through the `OAuthDevTicketStore` interface; the component is guarded by `@ConditionalOnMissingBean` for that purpose.

### DefaultRedirectTargetResolver

`DefaultRedirectTargetResolver` applies the default redirect policy for deployments without a tenant-aware resolver. It selects the requested `redirectTo` value when present, otherwise the request `Referer`, and then sanitizes the candidate.

A target is accepted as supplied only when it is one of the following:

- a safe relative path;
- an exact entry in `openframe.gateway.redirect.allowed-uris`; or
- a localhost origin while `openframe.gateway.oauth.dev-ticket-enabled` is enabled.

An absolute URL on the gateway's own origin is reduced to its path and query string. An absolute URL with a different origin, an invalid URI, or a value that fails relative-path validation becomes `/`. Exact allow-list matching is intentionally strict: entries are comma-separated and compared after trimming configuration entries, without broad host or prefix matching.

The resolver also decides whether a redirect may receive a development ticket. Only an exact allow-listed URI or an approved development localhost target can receive one.

## Authentication Flows

### Browser Login

`GET /oauth/login` starts a browser-oriented authorization flow. It accepts `tenantId`, optional `redirectTo`, optional `provider`, and optional `authMobile`. The controller:

1. clears SAS cookies and stale OAuth state cookies;
2. asks `OAuthBffService` to build an authorization redirect;
3. signs the returned state data into a state JWT;
4. stores the state in an OAuth state cookie with the configured TTL; and
5. returns HTTP `302 Found` with the authorization URL in `Location`.

The `authMobile` request flag is honored only when `openframe.gateway.oauth.mobile-auth-enabled` is enabled. The default state-cookie TTL is 180 seconds and is configured by `openframe.gateway.oauth.state-cookie-ttl-seconds`.

### Continue Flow

`GET /oauth/continue` creates a new authorization redirect without clearing established session or authentication cookies. It still removes stale OAuth state cookies, creates fresh state data, and redirects to the authorization server. This supports continuation pages that already have an authenticated principal but need to resume an OAuth handoff.

Unlike `/oauth/login`, this endpoint does not accept a provider override; the provider is passed as `null` to the OAuth service.

### Callback

`GET /oauth/callback` accepts `code` and `state`. The controller delegates validation and code exchange to `OAuthBffService.handleCallback`.

On success it:

- resolves the returned redirect through the redirect policy;
- optionally creates a development ticket when development-ticket mode or mobile authentication applies;
- appends that ticket only when the target is permitted to receive it;
- sets access and refresh authentication cookies;
- clears the consumed OAuth state cookie; and
- redirects with HTTP `302 Found`.

On failure, the controller logs the exception, derives an `AuthErrorCode` from `AuthFlowException` when available, and redirects to `openframe.auth.error-url` with a `ref` query parameter. Failures that do not carry an authentication-flow code use `SSO_LOGIN_FAILED`. The state cookie is cleared on this error redirect when a state value is available.

### Refresh

`POST /oauth/refresh` accepts an optional `tenantId`. It first prefers the refresh-token cookie. If the cookie is absent, it reads the `Refresh-Token` request header represented by the module's `REFRESH_TOKEN_HEADER` constant.

The refresh operation uses one of two service paths:

- `refreshTokensPublic` when a tenant ID is supplied;
- `refreshTokensByLookup` when the tenant ID is omitted and the service must resolve it from the token.

A successful refresh returns HTTP `204 No Content`, sets replacement authentication cookies, and may include token headers for development or mobile header-based flows. Missing tokens return HTTP `401` and clear authentication cookies.

Rejected refresh tokens return HTTP `401` without clearing cookies. This is deliberate: with refresh-token rotation, concurrent requests can race. A losing request may contain an older token after a winning request has already installed a newer cookie. Clearing cookies in the losing response would destroy the valid session established by the winner.

Upstream refresh failures are mapped as follows:

- `InvalidRefreshTokenException`: `401 Unauthorized`, with existing cookies preserved;
- `RefreshUpstreamException`: the exception's HTTP status, with no response body;
- any other unexpected failure: `502 Bad Gateway`.

### Logout

`GET /oauth/logout` clears authentication cookies immediately and asks the OAuth service to revoke the refresh token. The refresh token is read from the cookie first and then from the refresh-token header. With a tenant ID, revocation uses the tenant-specific service method; without one, it uses lookup-based revocation. The endpoint completes with HTTP `204 No Content` and the cookie-clearing headers even when the revocation call is asynchronous.

## Native Mobile Flows

Native endpoints are controlled by `openframe.gateway.oauth.mobile-auth-enabled`. When disabled, the native endpoints return `404 Not Found` rather than partially executing a flow.

### Native Apple Exchange

`POST /oauth/apple/native-exchange` accepts an `AppleNativeExchangeRequest` containing an identity token, authorization code, optional tenant ID, nonce, and optional first and last names.

The request must include both the identity token and authorization code. If `tenantId` is absent, the controller asks the OAuth service to discover the tenant from the verified Apple identity token. This supports relay addresses from Apple's Hide My Email feature, where email-based tenant discovery is not reliable.

On success the endpoint returns `204 No Content`, authentication cookies, and access- and refresh-token headers. If the identity has no account, the endpoint returns `409 Conflict` with `{"error":"registration_required"}` so the client can transition to signup. Other failures return `401 Unauthorized`.

### Native Apple Registration

`POST /oauth/apple/native-register` accepts an identity token, authorization code, nonce, optional names, and required tenant name and tenant domain. It registers the tenant using the verified identity and then performs the regular native Apple exchange using the same authorization code.

Reusing the same authorization code preserves the authorization server's replay protection while allowing signup and sign-in to complete as one client operation. Invalid registration arguments return `400 Bad Request` with an error message. Other failures return `401 Unauthorized`.

### Signup Handoff

`GET /oauth/signup-continue` receives an opaque `signupTicket` and a requested `redirectTo`. The controller appends the ticket only if the redirect is exactly allow-listed. Otherwise it redirects to `openframe.gateway.oauth.signup-continue-page`, whose default is `/auth/sso-continue`.

`POST /oauth/login/sso/complete` completes a mobile signup using a server-side signup ticket, tenant name, tenant domain, and optional attribution data. The resulting tokens are placed in the dev-ticket store, and the endpoint returns the opaque ticket as JSON. The native shell can then redeem it through `/oauth/dev-exchange`, keeping access and refresh tokens out of the web-view response body.

### Join Return

`GET /oauth/join-return` is the return path for the mobile consent or join page. If `redirectTo` is exactly allow-listed, the optional `reason` is encoded as an `error` query parameter and appended to the target. If the target is not allow-listed, the controller redirects to `openframe.gateway.oauth.join-cancel-page`, whose default is `/auth/login`.

The authorization server carries the requested destination through the flow, but the gateway controller remains the enforcement point for the final native redirect.

### Development Ticket Exchange

`GET /oauth/dev-exchange` consumes a one-time ticket and returns `204 No Content` with access and refresh tokens in response headers. It is available when either development tickets or mobile authentication is enabled. Unknown, expired, or already-consumed tickets return `404 Not Found`.

The ticket is never returned twice because `InMemoryOAuthDevTicketStore.consumeTicket` removes it before checking expiration and returning its token response.

## Request and Response Flow

```mermaid
sequenceDiagram
    participant Client as "Browser or Mobile Client"
    participant Gateway as "OpenFrame Gateway"
    participant Auth as "Authorization Server"
    participant Store as "Dev Ticket Store"

    Client->>Gateway: Start OAuth flow
    Gateway->>Auth: Redirect with state and PKCE data
    Auth-->>Gateway: Callback with code and state
    Gateway->>Auth: Exchange code for tokens
    Auth-->>Gateway: Token response
    Gateway->>Store: Create optional one-time ticket
    Gateway-->>Client: Set cookies and redirect
    Client->>Gateway: Refresh or exchange ticket
    Gateway->>Store: Consume ticket when requested
    Store-->>Gateway: Token response or empty result
    Gateway-->>Client: Cookies, headers, or status
```

## Configuration Surface

The following properties are read directly by the documented components:

| Property | Default | Purpose |
|---|---:|---|
| `openframe.gateway.oauth.enable` | disabled unless `true` | Enables `OAuthBffController`. |
| `openframe.gateway.oauth.state-cookie-ttl-seconds` | `180` | Lifetime of OAuth state cookies. |
| `openframe.gateway.oauth.dev-ticket-enabled` | `false` | Enables development-ticket behavior and localhost ticket redirects. |
| `openframe.gateway.oauth.dev-ticket-ttl-seconds` | `120` | Lifetime of in-memory development tickets. |
| `openframe.gateway.oauth.mobile-auth-enabled` | `true` | Enables native mobile authentication endpoints and mobile flags. |
| `openframe.gateway.oauth.signup-continue-page` | `/auth/sso-continue` | Fallback for an unapproved signup handoff target. |
| `openframe.gateway.oauth.join-cancel-page` | `/auth/login` | Fallback for an unapproved or canceled mobile join return. |
| `openframe.gateway.redirect.allowed-uris` | empty | Comma-separated exact redirect URIs permitted for native handoffs. |
| `openframe.auth.error-url` | required by deployment | Destination for browser callback failures, with an error reference appended. |

The controller also relies on the authentication cookie and header names supplied by `SecurityConstants`, and on cookie behavior supplied by `CookieService`. Those names and cookie attributes are therefore not duplicated here.

## Security Invariants

- OAuth state is stored in a short-lived cookie and is cleared during login initialization, callback completion, and callback failure.
- Redirect destinations are sanitized before use. Exact allow-list matching is required for native callback URIs.
- Development and mobile token handoffs use opaque, single-use tickets rather than putting tokens in redirect query parameters.
- Refresh-token rejection does not clear cookies, preventing a stale concurrent refresh from deleting a newer valid session.
- Native Apple exchange can discover a tenant from a verified identity token, which avoids relying on a relay email address supplied by the client.
- The controller rejects malformed native requests before invoking the OAuth service.
- The default forwarded-header contributor does not add client-controlled headers.

## Extension Points and Deployment Considerations

The module is designed for replacement at integration boundaries:

- Provide a custom `ForwardedHeadersContributor` when the deployment needs proxy-aware or tenant-aware forwarded headers.
- Provide a custom `OAuthDevTicketStore` when gateway replicas require shared ticket state or tickets must survive restarts.
- Provide a custom `RedirectTargetResolver` when redirect rules depend on tenant configuration or a deployment-specific policy.
- Provide the service and cookie implementations expected by the OAuth library's surrounding security modules.

The default ticket store should be treated as suitable for a single gateway process or development deployment. In a horizontally scaled production deployment, a shared implementation is needed if a ticket can be created on one gateway instance and redeemed on another.

## Upstream Source References

The four documented components come from the following verified source files in the OpenFrame OSS Library:

- [`OAuthBffController.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/controller/OAuthBffController.java)
- [`NoopForwardedHeadersContributor.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/headers/NoopForwardedHeadersContributor.java)
- [`InMemoryOAuthDevTicketStore.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/service/InMemoryOAuthDevTicketStore.java)
- [`DefaultRedirectTargetResolver.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/service/redirect/DefaultRedirectTargetResolver.java)
