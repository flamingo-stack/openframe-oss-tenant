# Openframe Security Oauth

## Purpose

The Openframe Security Oauth module provides the OAuth boundary used by the OpenFrame gateway. It exposes browser and mobile authentication endpoints, translates successful upstream OAuth responses into OpenFrame access and refresh tokens, manages authentication cookies, and enforces redirect safety before returning a user agent to a web or native client.

The module is supplied by the `com.openframe.oss:openframe-security-oauth` library at version `7.0.11`. In this repository it runs in the `openframe-gateway` service rather than as a standalone application. The implementation is sourced from the [OAuth BFF controller](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/controller/OAuthBffController.java), [forwarded-header contributor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/headers/NoopForwardedHeadersContributor.java), [development ticket store](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/service/InMemoryOAuthDevTicketStore.java), and [redirect resolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-security-oauth/src/main/java/com/openframe/security/oauth/service/redirect/DefaultRedirectTargetResolver.java).

## Architecture Overview

Openframe Security Oauth is a reactive Spring WebFlux boundary. The controller delegates token and upstream-provider work to `OAuthBffService`, while the library-provided cookie service owns cookie construction and clearing. Redirect decisions are isolated behind `RedirectTargetResolver`, and an application can replace both the default redirect policy and the in-memory ticket store with a custom bean.

```mermaid
flowchart LR
    Browser["Browser"] --> Gateway["OpenFrame Gateway"]
    Mobile["Native Mobile App"] --> Gateway
    Gateway --> Controller["OAuth BFF Controller"]
    Controller --> Resolver["Redirect Target Resolver"]
    Controller --> BffService["OAuth BFF Service"]
    Controller --> Cookies["Cookie Service"]
    Controller --> Tickets["Dev Ticket Store"]
    BffService --> Identity["OAuth Identity Provider"]
    BffService --> AuthServer["OpenFrame Authorization Server"]
    Controller --> Client["Web or Native Client"]
```

### Runtime Placement

The gateway exposes the `/oauth` route group. The controller is enabled only when `openframe.gateway.oauth.enable` is `true`, so deployments can include the library without activating its HTTP surface. The authorization server remains responsible for the upstream authorization and token semantics; the gateway BFF coordinates that flow and establishes the client-facing session.

The module works with the surrounding platform as follows:

- `openframe-gateway-service-core` supplies gateway routing and request handling around this boundary.
- `openframe-security-core` supplies shared security primitives, including JWT and authentication configuration used by the wider platform.
- `openframe-authorization-service-core` provides the authorization-server side of the OAuth exchange and tenant-aware identity processing.
- `openframe-data-mongo-reactive` and `openframe-data-mongo-sync` can provide persistence used by the authorization and tenant services; the four components documented here do not directly access MongoDB.
- `openframe-client-core` consumes the resulting authentication state for agent and client operations, including refresh-token authentication.

## Request Flows

### Browser Login

`GET /oauth/login` accepts a tenant identifier and optional redirect and provider parameters. It clears stale SAS and OAuth state cookies, asks `OAuthBffService` to construct an authorization URL, signs the flow state, stores that state in a short-lived cookie, and returns an HTTP 302 response to the provider.

```mermaid
sequenceDiagram
    participant User as "Browser"
    participant Gateway as "OAuth Gateway"
    participant Service as "OAuth BFF Service"
    participant Provider as "Identity Provider"

    User->>Gateway: GET /oauth/login
    Gateway->>Gateway: Clear stale cookies
    Gateway->>Service: Build authorize redirect
    Service->>Provider: Prepare OAuth authorization URL
    Service-->>Gateway: URL, state, and flow data
    Gateway->>Gateway: Sign state and set state cookie
    Gateway-->>User: 302 redirect to provider
    User->>Provider: Authenticate and consent
    Provider-->>User: Redirect to /oauth/callback
```

`GET /oauth/continue` performs the same authorization initialization without clearing established authentication cookies. It is intended for continuation flows after an SSO finalization step. It still removes stale OAuth state cookies and can request a mobile-auth flow.

### Callback and Session Establishment

`GET /oauth/callback` receives `code` and `state`. The BFF service validates the state and completes the upstream exchange. On success, the controller:

1. Sanitizes the requested continuation target.
2. Optionally creates a short-lived development or mobile handoff ticket.
3. Adds access and refresh authentication cookies.
4. Clears the consumed OAuth state cookie.
5. Redirects the browser to the safe target.

Failures are logged, mapped to an `AuthErrorCode` when the exception is an `AuthFlowException`, and redirected to `openframe.auth.error-url` with a `ref` query parameter. Unknown failures use `SSO_LOGIN_FAILED`.

### Refresh

`POST /oauth/refresh` accepts a refresh token from the refresh cookie first, then from the refresh-token request header. A tenant identifier is optional:

- With `tenantId`, the controller calls the public tenant-specific refresh path.
- Without `tenantId`, the BFF looks up the tenant from the token.

Successful refresh returns HTTP 204 and replaces authentication cookies. Development or mobile flows can also receive access and refresh tokens in response headers. Missing credentials return 401 and clear cookies. A rejected refresh token returns 401 without clearing cookies, which protects a newer cookie established by a concurrent rotated-token refresh. Upstream refresh failures preserve the upstream HTTP status, while unexpected failures return 502.

### Logout

`GET /oauth/logout` obtains the refresh token from the cookie or request header, asks the BFF service to revoke it using either the explicit tenant or token lookup, and returns HTTP 204 with cleared authentication cookies. Explicit logout is the operation that clears an established session after a refresh rejection.

### Native Apple Authentication

When mobile authentication is enabled, the controller supports two native Apple paths:

- `POST /oauth/apple/native-exchange` validates an identity token and authorization code, optionally discovers the tenant from the verified identity, and exchanges the credentials for OpenFrame tokens. An unknown identity returns HTTP 409 with `registration_required`, allowing the app to switch to signup.
- `POST /oauth/apple/native-register` creates a tenant from the verified identity and supplied organization name and domain, then exchanges the same authorization code. Validation errors return HTTP 400 with an error description; other failures return HTTP 401.

Both successful paths return HTTP 204 with authentication cookies and access and refresh token headers so existing mobile token-storage behavior can be reused. When `mobile-auth-enabled` is false, both endpoints return 404.

### Mobile Signup Handoffs

The mobile signup flow uses opaque, server-side tickets rather than placing tokens in a WebView redirect:

1. The authorization side parks pending identity information behind a signup ticket.
2. `GET /oauth/signup-continue` checks the requested native redirect against the exact allow-list and forwards the ticket only to an approved target. Otherwise it falls back to `signup-continue-page`.
3. `POST /oauth/login/sso/complete` completes tenant registration for the ticket, creates a development ticket containing the resulting tokens, and returns the opaque ticket.
4. `GET /oauth/dev-exchange` consumes the ticket once and returns tokens in response headers.
5. `GET /oauth/join-return` applies the same allow-list policy when a mobile consent page is canceled or expires. An optional reason is forwarded as an `error` query parameter to an approved native target; unsafe targets fall back to `join-cancel-page`.

## Endpoint Surface

| Endpoint | Method | Purpose | Main outcomes |
|---|---:|---|---|
| `/oauth/login` | GET | Start browser or mobile OAuth login | 302 to provider |
| `/oauth/continue` | GET | Start OAuth without clearing the active session | 302 to provider |
| `/oauth/callback` | GET | Complete authorization-code exchange | 302 with cookies, or 302 to the configured error URL |
| `/oauth/refresh` | POST | Rotate or refresh tokens | 204, 401, 502, or upstream status |
| `/oauth/logout` | GET | Revoke refresh token and clear session | 204 |
| `/oauth/apple/native-exchange` | POST | Exchange native Apple credentials | 204, 400, 401, 404, or 409 |
| `/oauth/apple/native-register` | POST | Register a tenant and exchange native Apple credentials | 204, 400, 401, or 404 |
| `/oauth/signup-continue` | GET | Allow-list a signup handoff target | 302 |
| `/oauth/join-return` | GET | Allow-list a mobile consent return target | 302 |
| `/oauth/login/sso/complete` | POST | Complete ticket-backed mobile signup | 200, 400, 401, or 404 |
| `/oauth/dev-exchange` | GET | Exchange a one-time development or mobile ticket | 204, 404 |

## Redirect Safety

`DefaultRedirectTargetResolver` treats redirect destinations conservatively:

- Empty targets resolve to `/`.
- Safe relative paths are accepted.
- Exact entries in `openframe.gateway.redirect.allowed-uris` are accepted, including native callback URIs.
- Absolute URLs on the gateway's own origin are reduced to a path and query when the result remains a safe relative path.
- Other external URLs are rejected and resolve to `/`.
- Localhost origins are accepted only when development tickets are enabled.
- A target may receive a development ticket only when it is allow-listed or is an allowed development localhost target.

This policy is applied both to callback continuation and to the explicit signup and join-return hops. The authorization server carries redirect information through the flow, but the gateway is the component that decides whether the final client-supplied target is trusted.

## Development Ticket Lifecycle

`InMemoryOAuthDevTicketStore` is the default implementation when no custom `OAuthDevTicketStore` bean exists. It stores a randomly generated UUID mapped to token data and an expiration instant in a concurrent map.

- The default lifetime is 120 seconds and is configured with `openframe.gateway.oauth.dev-ticket-ttl-seconds`.
- Ticket creation evicts entries already expired at the current UTC clock instant.
- Consumption removes the entry before checking expiration, making tickets single-use even when an expired or repeated request is received.
- The store is process-local. A multi-instance gateway that needs ticket sharing must provide a replacement implementation.

The controller exposes development exchange only when either development tickets or mobile authentication is enabled. A ticket is never appended to an arbitrary redirect: `canReceiveDevTicket` must approve the destination first.

## Header Forwarding Extension Point

`NoopForwardedHeadersContributor` is the primary fallback implementation of `ForwardedHeadersContributor`. Its `contribute` method intentionally does nothing. It is active only when a deployment has not provided another contributor, so an environment-specific bean can add trusted forwarded headers without modifying the OAuth controller.

This default is deliberately conservative: the module does not infer proxy or gateway headers on its own. Deployments that require forwarded scheme, host, or prefix information should supply a validated replacement bean and ensure that only trusted proxy headers are accepted.

## Configuration

The following properties are read directly by the documented components or control their activation:

| Property | Default | Effect |
|---|---:|---|
| `openframe.gateway.oauth.enable` | not enabled by the controller | Activates the `/oauth` controller when set to `true` |
| `openframe.gateway.oauth.state-cookie-ttl-seconds` | `180` | Lifetime of the signed OAuth state cookie |
| `openframe.gateway.oauth.dev-ticket-enabled` | `false` | Enables development ticket redirects and development exchange behavior |
| `openframe.gateway.oauth.dev-ticket-ttl-seconds` | `120` | Lifetime of in-memory development tickets |
| `openframe.gateway.oauth.mobile-auth-enabled` | `true` | Enables mobile flows, including native Apple endpoints |
| `openframe.gateway.oauth.signup-continue-page` | `/auth/sso-continue` | Fallback for unsafe signup handoff targets |
| `openframe.gateway.oauth.join-cancel-page` | `/auth/login` | Fallback for unsafe or canceled mobile consent returns |
| `openframe.gateway.redirect.allowed-uris` | empty | Comma-separated exact redirect allow-list |
| `openframe.auth.error-url` | deployment-specific | Browser destination for callback failures |

The BFF service and cookie service also have configuration outside the four core components documented here. Consult the service configuration for provider endpoints, cookie attributes, signing keys, and tenant lookup settings.

## Security and Operational Considerations

- Keep `openframe.gateway.oauth.dev-ticket-enabled` disabled in environments that do not require mobile or development handoffs.
- Treat `openframe.gateway.redirect.allowed-uris` as an exact allow-list. Avoid broad patterns and include only callback destinations controlled by the deployment.
- Use a shared, expiring ticket store when running multiple gateway replicas; the default map does not replicate between instances.
- Preserve the distinction between an invalid refresh token and an upstream refresh failure. The controller intentionally avoids clearing cookies for the former to prevent a stale concurrent refresh from destroying a valid session.
- Protect the state-signing and authentication-cookie configuration supplied by the surrounding security services.
- Configure trusted forwarded-header handling explicitly at proxy boundaries rather than relying on the no-op fallback.
- Monitor callback failures, refresh upstream errors, repeated ticket misses, and redirect fallbacks. These events identify provider outages, token races, expired handoffs, or misconfigured native callback URIs.

## Component Responsibilities

### OAuth BFF Controller

`OAuthBffController` is the HTTP orchestration layer. It validates required request fields, selects browser versus mobile behavior, delegates provider and token work, applies redirect policy, writes and clears cookies, maps failures to HTTP responses, and exposes the endpoint surface described above.

### Default Redirect Target Resolver

`DefaultRedirectTargetResolver` supplies the OSS-safe redirect policy. It uses the requested redirect first and the request `Referer` as a fallback, then accepts only safe relative paths, exact allow-listed URIs, permitted localhost targets, or same-origin absolute URLs that can be reduced to a safe path.

### In-Memory OAuth Development Ticket Store

`InMemoryOAuthDevTicketStore` provides a replaceable, single-use, expiring token handoff. It is suitable for a single gateway process or development environment, not for durable or cross-replica session storage.

### No-Op Forwarded Headers Contributor

`NoopForwardedHeadersContributor` is a safe default extension point. It contributes no headers and yields to a deployment-specific implementation when one is registered.

## Integration Boundaries

Openframe Security Oauth does not publish a separate executable. It is consumed as part of the tenant repository's Maven service set and is embedded in the gateway image produced by the release workflow. Its upstream library dependency is pinned to `com.openframe.oss:openframe-security-oauth:7.0.11`.

At runtime, the module sits between client applications and the authorization server:

```mermaid
flowchart TD
    Client["Web or Mobile Client"] --> Gateway["openframe-gateway"]
    Gateway --> Oauth["Openframe Security Oauth"]
    Oauth --> Provider["External OAuth Provider"]
    Oauth --> Authorization["OpenFrame Authorization Server"]
    Oauth --> Session["Authentication Cookies and Token Headers"]
    Session --> Client
```

The module's public behavior is therefore defined by three contracts: the gateway's `/oauth` HTTP contract, the authorization service's token and tenant contract, and the client contract for cookies, token headers, redirect URIs, and mobile handoff tickets.
