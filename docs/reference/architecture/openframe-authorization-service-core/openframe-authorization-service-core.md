# Openframe Authorization Service Core

## Purpose

The Openframe Authorization Service Core module is the reusable authorization-server runtime used by the tenant's `openframe-authorization-server` application. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-authorization-service-core` at version `7.0.11` and assembled by the tenant application `com.openframe:openframe-authorization-server:1.0.0-SNAPSHOT`.

The module combines Spring Authorization Server, Spring Security form login, tenant-aware OIDC login, session-backed onboarding, password reset, invitation registration, native Sign in with Apple, and tenant-scoped JWT issuance. The implementation lives in the OpenFrame OSS Library; the tenant application supplies the Spring Boot entry point and deployment configuration.

The source files documented here are from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core).

## Runtime Context

The authorization server is reached through the tenant gateway at the `/sas/**` route. The gateway forwards requests to `openframe-authorization-server`, while the authorization service resolves the tenant before security filters, session access, JWK lookup, and OIDC client construction occur.

```mermaid
flowchart LR
    Browser["Browser or Mobile BFF"] --> Gateway["OpenFrame Gateway"]
    Gateway --> AuthServer["Authorization Server"]
    AuthServer --> Redis["Redis Session Store"]
    AuthServer --> Mongo["MongoDB Auth Data"]
    AuthServer --> Providers["Google, Microsoft, or Apple"]
    AuthServer --> Clients["OpenFrame API and Client Services"]
    AuthServer --> Tokens["Tenant Scoped JWTs"]
```

The tenant repository's gateway configuration records the authorization-server route as `Path=/sas/**`; the service itself remains responsible for tenant-aware issuer construction and token signing.

## Architecture Overview

The module is organized around six collaborating areas:

1. **Security chains** configure the OAuth authorization endpoints separately from browser login and external OIDC login.
2. **Tenant filters** establish tenant context, add tenant forwarding metadata, and convert unknown tenants into a 404 response.
3. **Registration and login controllers** expose onboarding, invitation, password, SSO, tenant discovery, and mobile policy flows.
4. **Token and client infrastructure** persists OAuth clients in MongoDB and generates tenant-keyed JWT access tokens and refresh tokens.
5. **SSO strategies and flow handlers** build provider-specific registrations, validate ID tokens, preserve flow state, and complete account linking or provisioning.
6. **Extension processors and scheduled compliance work** provide overridable lifecycle hooks and Apple token revocation.

```mermaid
flowchart TD
    Request["Incoming Request"] --> Session["Spring Session Filter"]
    Session --> Tenant["Tenant Context Filter"]
    Tenant --> Unknown["Unknown Tenant Filter"]
    Unknown --> Prefix["Tenant Forwarded Prefix Filter"]
    Prefix --> Forwarded["Forwarded Header Filter"]
    Forwarded --> Chains["Spring Security Filter Chains"]
    Chains --> AuthChain["Authorization Server Chain"]
    Chains --> LoginChain["Browser and OIDC Login Chain"]
    AuthChain --> ClientRepo["Mongo Registered Client Repository"]
    AuthChain --> TokenGen["Tenant Keyed Token Generator"]
    LoginChain --> SsoRepo["Dynamic OIDC Client Registration"]
    LoginChain --> Controllers["Registration and Login Controllers"]
    TokenGen --> Jwks["Tenant JWK Source"]
    ClientRepo --> Mongo["MongoDB"]
    SsoRepo --> Mongo
    Controllers --> Mongo
    Controllers --> Redis["Redis Sessions and Flow State"]
```

## Security Chains

### Authorization Server Chain

[`AuthorizationServerConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/AuthorizationServerConfig.java) declares the order-one chain for Spring Authorization Server endpoints. It:

- enables OpenID Connect;
- permits multiple issuers so each tenant can have a tenant-prefixed issuer;
- installs native Apple and signup-ticket grant converters and providers;
- wraps token revocation providers with logout auditing;
- requires authentication for authorization-server endpoints;
- disables CORS for this server-side flow and ignores CSRF for OAuth endpoints;
- uses a provider-aware entry point only for browser HTML requests;
- exposes a tenant-aware JWK source, JWT encoder, JWT decoder, and token generator;
- adds `tenant_id`, `userId`, effective role names, and the audited session claim to access-token claims;
- updates last-login metadata when an access token is refreshed; and
- wraps password authentication in `ThrottlingAuthenticationManager` to enforce failed-login limits.

`AuthorizationServerChainCustomizer` is a deliberately narrow extension point. Applications can customize this chain after the library's defaults without registering a second chain or accidentally applying authorization-server settings to the login chain.

### Browser and OIDC Login Chain

[`SecurityConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SecurityConfig.java) declares the order-two chain for `/login`, form authentication, and OAuth2/OIDC login. Public routes include login, OAuth endpoints, registration and invitation flows, password reset, tenant discovery, mobile version policy, SSO provider discovery, management endpoints, and well-known metadata. Other requests require an authenticated session.

The chain protects only the form `POST /login` with CSRF. It injects the throttled authentication manager into Spring's username/password filter, routes password failures through an error responder, and routes OIDC failures through a provider-aware SSO error path.

OIDC decoders are cached by registration ID, client ID, JWK URI, and issuer. This prevents a registration built for one tenant from pinning another tenant's client configuration while retaining process-wide JWKS caching.

## Tenant Resolution and Request Ordering

[`TenantFilterConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantFilterConfig.java) registers filters after Spring Session and in this order:

1. `TenantContextFilter`, which is referenced by the configuration and binds the tenant context.
2. `UnknownTenantFilter`, at `TenantContextFilter.ORDER + 1`.
3. `TenantForwardedPrefixFilter`, at `TenantContextFilter.ORDER + 5`.
4. `ForwardedHeaderFilter`, at `TenantContextFilter.ORDER + 10`.

[`TenantForwardedPrefixFilter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantForwardedPrefixFilter.java) adds `X-Forwarded-Prefix: /{tenantId}` for Authorization Server metadata, OAuth2, Connect, and UserInfo paths when no prefix already exists. This makes issuer and redirect URL calculations tenant-aware for direct service access as well as gateway access.

[`UnknownTenantFilter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/UnknownTenantFilter.java) searches the complete cause chain for `UnknownTenantException` and returns 404 unless the response is already committed. This also handles JWK failures that would otherwise be wrapped and returned as 500 responses.

```mermaid
sequenceDiagram
    participant Client
    participant Filters as "Tenant Filters"
    participant Security as "Spring Security"
    participant Auth as "Authorization Server"
    participant Keys as "Tenant Key Service"

    Client->>Filters: Request tenant-prefixed OAuth endpoint
    Filters->>Filters: Resolve tenant and bind context
    Filters->>Filters: Add forwarded tenant prefix when needed
    Filters->>Security: Continue request
    Security->>Auth: Authorize or serve metadata
    Auth->>Keys: Resolve active tenant key
    Keys-->>Auth: Return RSA key and kid
    Auth-->>Client: Tenant-scoped response or token
```

## Session and State Management

[`SessionConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SessionConfig.java) stores HTTP sessions in Redis through Spring Session. Sessions carry OAuth authorization requests, saved authorization requests, security context, CSRF tokens, tenant ID, and invitation state. Redis storage allows login flows to survive restarts and work across replicas.

The configuration keeps the `JSESSIONID` cookie name and context path stable, namespaces Redis keys using the OpenFrame tenant key builder, and uses a lenient JDK serializer. If a session attribute cannot be deserialized after a dependency upgrade, that attribute is discarded and the user can start a fresh login instead of receiving a server error.

SSO flow cookies are signed payloads implementing `SsoCookiePayload`. They carry the OAuth state and expiry, while specialized invite and login payloads carry redirect, provider, mobile, invitation, or signup-ticket context. Completion endpoints validate both the signed payload and, where applicable, the current authenticated session.

## Authentication and Token Flows

### Password Login

1. The client requests `/login`.
2. `LoginController` eagerly initializes the CSRF token so the session cookie exists before the form is submitted.
3. The form posts to `/login`.
4. `UserDetailsService` resolves the tenant, refuses inactive tenants or disabled OpenFrame login, and loads an active user by normalized email.
5. Users without a usable password hash are rejected, preventing SSO-only accounts from acquiring password login through an empty or noop password.
6. BCrypt verifies the password through the throttled authentication manager.
7. The success handler establishes the authenticated session and continues the saved authorization request.

### External OIDC Login

`DynamicClientRegistrationRepository` resolves the tenant from `TenantContext` first and from the HTTP session as a fallback. It asks `DynamicClientRegistrationService` to construct a provider registration for that tenant. A missing tenant or invalid provider configuration returns no registration, allowing the normal OAuth failure path instead of silently using another tenant's credentials.

Provider strategies share `BaseOidcClientRegistrationStrategy` and differ only where provider behavior requires it:

- **Google** uses a tenant's client configuration and optionally pins Google's issuer.
- **Microsoft** accepts the directory-specific v2 issuer only when it matches `https://login.microsoftonline.com/{directory}/v2.0` and can enforce a verified-email gate for generic multi-tenant login.
- **Apple** creates a per-request ES256 client secret, uses `client_secret_post`, requests `form_post`, and requires Apple's fixed issuer.

After OIDC authentication, `SsoIdentityCapture` records a provider identity link only when a positive trust signal exists. The Microsoft gate separately blocks unverified email routing unless the tenant's own provider configuration or a previously trusted identity link authorizes it.

### Tenant Registration and Invitation Registration

`TenantRegistrationController` accepts validated tenant and owner data, invokes `TenantRegistrationService`, and signs the new owner into the session so the client can continue without a second login. `InvitationRegistrationController` supports password-based invitation acceptance and starts the SSO invitation flow.

`SsoJoinController` is the consent gate for SSO-created users. It reads identity only from the authenticated OIDC session, validates the signed flow cookie, binds invitation completion to the session-stamped invitation ID, requires terms acceptance, creates or provisions the user, and redirects into `/oauth/continue` with the selected tenant.

`InviteSsoHandler` performs the corresponding callback work. It either redirects a new member to the configured consent page or creates the invited user immediately, binds the authenticated session to the invited account, records the login, clears the flow cookie, and continues into the target tenant.

### Native Apple Login

`AppleNativeDiscoveryController` verifies the Apple identity token before resolving a tenant. It prefers a durable provider-subject link over email, rejects missing or unverified email claims, and returns `registration_required` when no active account exists. Its registration endpoint creates a tenant from verified Apple identity plus the organization name and domain supplied by the client.

The token endpoint supports the custom grant `urn:openframe:params:oauth:grant-type:apple-native`. The request carries an Apple identity token, a single-use authorization code, nonce, and optional native names. `AbstractTokenMintingGrantProvider` supplies the common tail: create a user principal, generate access and refresh tokens, persist the authorization, audit the sign-in, and return the OAuth response.

The Apple authorization code is intentionally redeemed during the token exchange rather than during discovery or registration. This keeps replay protection at the minting boundary.

### Mobile Signup Tickets

Email-less mobile SSO uses a server-side signup ticket because the mobile process cannot reliably receive the browser authentication cookies. `SsoLoginController` exposes pending identity information and completes registration using the opaque ticket's server-side identity. Once a tenant is registered, the ticket is bound to the new owner and tenant. The BFF then redeems `urn:openframe:params:oauth:grant-type:signup-ticket` to mint tokens through the same standard token generator used by other grants.

```mermaid
flowchart TD
    Start["Start SSO or Apple Flow"] --> Provider["Authenticate with Provider"]
    Provider --> Verify["Verify ID Token and Trust Signals"]
    Verify --> Existing{{"Existing Account?"}}
    Existing -->|"Yes"| Resolve["Resolve Tenant and User"]
    Existing -->|"No"| Consent["Collect Signup or Invitation Consent"]
    Consent --> Register["Register Tenant or Invited User"]
    Register --> Bind["Bind Session or Signup Ticket"]
    Resolve --> Grant["OAuth Authorization or Custom Grant"]
    Bind --> Grant
    Grant --> Mint["Mint Access and Refresh Tokens"]
    Mint --> Continue["Continue into Tenant"]
```

## Tenant-Keyed JWT Infrastructure

`TenantKeyService` supplies the active RSA key for the current tenant. `AuthorizationServerConfig.jwkSource` refuses requests without a resolved tenant, obtains the active key, and serves a JWK set containing that key. `NimbusJwtEncoder` signs tokens from the source, while the standard decoder validates them.

The key package provides:

- `AuthenticationKeyPair`, a value object containing RSA key objects, PEM encodings, and a key ID;
- `AuthenticationKeyPairGenerator`, the generation abstraction;
- `RsaAuthenticationKeyPairGenerator`, which uses configurable RSA algorithm, key size, and secure-random algorithm and creates a `kid-` UUID identifier;
- `KeyGeneratorProperties`, configured under `openframe.authz.key-generator`; and
- `PemUtil`, which converts PKCS#8 private keys and X.509 public keys to and from PEM.

Access-token claims are tenant-specific and include the tenant identifier, user identifier, effective roles, and audited session identifier. Custom grants use the same `OAuth2TokenGenerator` and customizer as standard grants, preventing differences in refresh behavior or claims.

## OAuth Client Persistence

[`MongoRegisteredClientRepository`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/repository/MongoRegisteredClientRepository.java) adapts Spring Authorization Server's `RegisteredClientRepository` to the OpenFrame Mongo repository. It persists client ID and secret, client authentication methods, grant types, redirect URIs, scopes, proof-key and consent settings, token lifetimes, and refresh-token reuse behavior. Reads reconstruct the Spring `RegisteredClient` with equivalent client and token settings.

## Public HTTP Surface

The following routes are implemented by the controllers in this module. Exact authentication and error behavior is supplied by the configured security chain and service layer.

| Area | Routes | Responsibility |
|---|---|---|
| Login page | `GET /login`, `GET /` | Render the login and authorization landing pages. |
| Tenant discovery | `GET /tenant/discover` | Resolve the tenant and providers associated with an email. |
| Email checks | `GET /tenant/email-available`, `GET /tenant/email-domain-allowed` | Report global email availability and domain-policy results. |
| Registration | `POST /oauth/register` | Create a tenant and sign in its owner. |
| Password reset | `POST /password-reset/request`, `POST /password-reset/confirm` | Request and confirm a validated password reset. |
| Invitations | `POST /invitations/accept`, `GET /invitations/accept/sso` | Accept invitations with a password or SSO. |
| SSO provider discovery | `GET /sso/providers/invite`, `GET /sso/providers/registration` | List effective providers for an invitation or new registration. |
| SSO login | `GET /oauth/login/sso`, `GET /oauth/login/sso/pending`, `GET /oauth/login/sso/complete` | Start, inspect, and complete email-less SSO onboarding. |
| SSO join consent | `GET /oauth/join/pending`, `GET /oauth/join/complete` | Confirm identity and terms before creating an SSO user. |
| Native Apple | `POST /oauth/apple/native/discover`, `POST /oauth/apple/native/register` | Resolve or create a tenant from verified Apple identity. |
| Mobile policy | `GET /mobile/version-policy` | Return cached iOS and Android minimum-version policy when enabled. |
| Authorization | Spring Authorization Server endpoints under `/oauth2/**`, plus OIDC metadata and UserInfo endpoints | Authorize clients, issue tokens, expose tenant-scoped keys, and support OIDC. |

## Validation and Data Contracts

`CoreUserRequest` centralizes first-name, last-name, and password constraints. Names must begin with a Unicode letter and remain within 50 characters. Passwords require at least eight characters, including uppercase, lowercase, a digit, and a special character.

`PasswordResetDtos` applies the shared email validator and the same password policy to reset requests. `EmailRefusalReason` maps the core email-domain policy to API-friendly values: `TAKEN`, `BLOCKED_ADDRESS`, or `BLOCKED_DOMAIN`; allowed addresses omit a refusal reason.

`AdClickDto` and `LatestClicks` preserve marketing attribution identifiers for Meta, Google, Reddit, and LinkedIn. `TenantAvailabilityResponse` represents tenant-domain availability and optional URL suggestions. These DTOs are transport contracts; registration and policy services remain responsible for persistence and business decisions.

## Extension Points and Background Work

The module is intentionally customizable without replacing its core flows:

- `AuthorizationServerChainCustomizer` adds authorization-chain settings in order.
- `DefaultRegistrationProcessor` supplies conditional no-op hooks before and after tenant registration, invitation registration, and auto-provisioning.
- `DefaultUserDeactivationProcessor` supplies a conditional post-deactivation hook.
- `DefaultUserEmailVerifiedProcessor` supplies a conditional post-email-verification hook.
- `GlobalDomainPolicyLookup` can replace `NoopGlobalDomainPolicyLookup` to enable automatic tenant routing by domain.

`AppleTokenRevocationScheduler` runs when Apple revocation is enabled, scans stored Apple tokens, detects deleted or missing users, revokes their tokens with Apple's service, and removes successfully revoked records. Failed revocations remain available for a later sweep. Its interval and initial delay are configurable under `openframe.sso.apple.revocation`.

## Configuration and Operational Considerations

- Keep the authorization server behind the tenant-aware gateway route while preserving tenant context for direct service requests.
- Use Redis for Spring Session in every replica; in-memory sessions break OAuth redirects during restarts or load balancing.
- Ensure the tenant is resolved before JWK requests. Requests without tenant context are rejected rather than signed with a shared key.
- Configure `openframe.authz.key-generator` consistently across environments when generating RSA material.
- Store provider secrets and Apple key material through the configured SSO and key services; do not place them in client-visible DTOs.
- Retain the throttled authentication manager wiring in the form filter. Allowing Spring Boot to select a global provider can bypass failed-login limits.
- Treat SSO flow cookies and signup tickets as short-lived state. Completion must validate state, expiry, provider identity, and invitation/session binding.
- Monitor audit events for password failures, SSO failures, registration refusals, Apple discovery failures, and Apple revocation failures.

## Component Source Index

The primary source files supplied for this module are grouped below for maintainers:

- [Authorization server configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/AuthorizationServerConfig.java)
- [Browser and OIDC security configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SecurityConfig.java)
- [Session configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SessionConfig.java)
- [Tenant filter configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantFilterConfig.java)
- [Tenant forwarded-prefix filter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantForwardedPrefixFilter.java)
- [Unknown tenant filter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/UnknownTenantFilter.java)
- [Native Apple discovery controller](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/AppleNativeDiscoveryController.java)
- [SSO login controller](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/SsoLoginController.java)
- [SSO join controller](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/SsoJoinController.java)
- [OAuth client repository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/repository/MongoRegisteredClientRepository.java)
- [RSA key-pair generator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/keys/RsaAuthenticationKeyPairGenerator.java)
- [Apple token revocation scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/service/sso/apple/AppleTokenRevocationScheduler.java)
