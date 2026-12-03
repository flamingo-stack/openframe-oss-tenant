# Openframe Authorization Service Core

## Purpose

The Openframe Authorization Service Core module provides the multi-tenant authentication and authorization runtime used by the OpenFrame authorization-server application. It is delivered by the `com.openframe.oss:openframe-authorization-service-core` library at version `7.0.11` and runs in this repository's `openframe-authorization-server` service.

The module combines Spring Authorization Server, Spring Security form login, tenant-aware OpenID Connect login, invitation and registration flows, password recovery, native Sign in with Apple exchanges, and durable session and client storage. Its security boundary is tenant-aware at every stage: tenant resolution precedes security processing, issuer and signing-key material are selected for the resolved tenant, and access-token claims identify the tenant and user.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core). This document describes the library code as assembled by the Openframe authorization-server application.

## Architectural Role

The authorization server sits between browser, mobile, and service clients and the tenant-scoped OpenFrame APIs. It authenticates users through passwords, external OIDC providers, invitation flows, or native Apple credentials, then issues OAuth 2.0 access and refresh tokens. The gateway and downstream services consume the resulting tokens; the authorization service remains responsible for issuing, refreshing, revoking, and auditing them.

```mermaid
flowchart LR
    Browser["Browser Client"] --> Edge["Gateway or Ingress"]
    Mobile["Mobile Client"] --> Edge
    Edge --> Auth["Openframe Authorization Server"]
    Auth --> Identity["Password and OIDC Identity Providers"]
    Auth --> Mongo["MongoDB Authorization Data"]
    Auth --> Redis["Redis Spring Sessions"]
    Auth --> Keys["Tenant RSA Key Material"]
    Auth --> Tokens["OAuth 2.0 Access and Refresh Tokens"]
    Tokens --> APIs["OpenFrame API Services"]
    Auth --> Audit["Authentication Audit Events"]
```

### Runtime Composition

The application entry point is `OpenFrameAuthorizationServerApplication` from the `openframe-authorization-server-app` application module. The application imports this library together with shared OpenFrame data, security, Redis, mail, and core validation modules. The authorization module supplies the authentication-server-specific beans and controllers; shared services such as user management, tenant management, SSO configuration, and audit persistence are injected from the surrounding OpenFrame libraries.

The module's major responsibilities are:

- Build the ordered Spring Security filter chains for OAuth endpoints and ordinary login endpoints.
- Resolve tenant context before security, including forwarded-prefix handling and unknown-tenant responses.
- Authenticate passwords with BCrypt and failed-login throttling.
- Build tenant-specific OIDC client registrations for Google, Microsoft, and Apple.
- Support browser SSO, invitation SSO, email-less SSO registration, and native Apple flows.
- Issue tenant-keyed JWT access tokens and refresh tokens through standard and custom grants.
- Persist registered OAuth clients, authorization records, and HTTP sessions.
- Expose registration, tenant discovery, password reset, invitation, SSO discovery, and mobile policy APIs.
- Provide extension points for registration, deactivation, and email-verification post-processing.

## Security Filter Chains

`AuthorizationServerConfig` declares the authorization-server chain at order 1. It owns OAuth and OpenID Connect endpoints, including authorization, token, revocation, introspection, user-info, and JWK operations. The chain requires authentication for matched endpoints, disables CORS for this server-side flow, ignores CSRF for authorization-server endpoints, and uses a provider-aware entry point for browser requests that need interactive sign-in.

`SecurityConfig` declares the default chain at order 2. It handles the login page, password form login, OAuth2/OIDC login, registration, invitation, password reset, tenant discovery, and other public flow endpoints. Only the password form POST at `/login` requires CSRF protection on this chain. The form-login filter is explicitly given the throttled authentication manager so it does not accidentally use an unthrottled global manager.

```mermaid
flowchart TD
    Request["Incoming Request"] --> Tenant["Resolve Tenant Context"]
    Tenant --> Session["Load Redis Session"]
    Session --> Unknown["Reject Unknown Tenant as Not Found"]
    Unknown --> Prefix["Add Tenant Forwarded Prefix When Needed"]
    Prefix --> Headers["Apply Forwarded Headers"]
    Headers --> Match{{"Authorization Endpoint?"}}
    Match -->|"Yes"| AuthChain["Order 1 Authorization Server Chain"]
    Match -->|"No"| LoginChain["Order 2 Login and SSO Chain"]
    AuthChain --> OAuth["OAuth and OIDC Processing"]
    LoginChain --> Password["Password or External OIDC Login"]
    OAuth --> Claims["Tenant-Keyed Token Claims"]
    Password --> SessionPrincipal["Authenticated Session Principal"]
```

### Authorization-Server Chain

The authorization-server configuration registers the following behavior:

- Enables OpenID Connect defaults through `OAuth2AuthorizationServerConfigurer`.
- Allows multiple issuers so a tenant can be represented in the issuer path.
- Registers custom Apple-native and signup-ticket grant converters and providers at the token endpoint.
- Wraps revocation providers with `LogoutAuditProvider` so revocation is audited.
- Enables JWT resource-server decoding for protected authorization-server requests.
- Applies ordered `AuthorizationServerChainCustomizer` implementations after library defaults and before the chain is built.

`AuthorizationServerChainCustomizer` is deliberately a narrow functional interface rather than a global `Customizer<HttpSecurity>` bean. This prevents authorization-server customizations from leaking into the separate login chain.

### Login and OIDC Chain

The default chain permits the public flow paths used by login and onboarding, while all other paths require authentication. It configures:

- `/login` form login with custom success and failure handlers.
- External OIDC login using a dynamic `ClientRegistrationRepository`.
- Provider-aware authorization requests that preserve signed SSO flow state.
- Provider-specific JWT decoder factories with issuer, audience, and strategy validators.
- Structured error responses for password, SSO, registration, and invitation failures.

The decoder cache key includes registration ID, client ID, JWK Set URI, and issuer. This prevents a registration ID such as `google` or `microsoft` from pinning the first tenant's OIDC client configuration across all tenants on a pod.

## Tenant Resolution and Request Routing

The tenant filter configuration installs servlet filters relative to the tenant-context filter and Spring Session:

1. Spring Session replaces the servlet container's in-memory session.
2. `TenantContextFilter` binds the tenant to the request context.
3. `UnknownTenantFilter` converts an `UnknownTenantException`, including one nested inside a JWK failure, into HTTP 404 when the response is not committed.
4. `TenantForwardedPrefixFilter` adds `X-Forwarded-Prefix: /{tenantId}` to direct authorization-server requests when the gateway did not add it.
5. `ForwardedHeaderFilter` consumes forwarded headers after the tenant prefix has been supplied.

The forwarded-prefix filter only changes authorization-server locations such as `/.well-known/`, `/oauth2/`, `/connect/`, and `/userinfo`. It does not overwrite an existing prefix or prefix a path already containing the tenant segment. This lets Spring Authorization Server calculate tenant-specific issuer URLs consistently whether traffic arrived through the gateway or directly at the authorization server.

## Tenant-Scoped OAuth Tokens

### Key Selection and JWK Exposure

`AuthorizationServerConfig` exposes a `JWKSource<SecurityContext>` that reads the tenant ID from `TenantContext`. It refuses to serve a JWK set when no nonblank tenant is resolved. For a valid tenant it obtains or creates the active RSA key from `TenantKeyService`, then selects that key from a `JWKSet` using its key ID.

`JwtEncoder` and `JwtDecoder` are built from this tenant-aware JWK source. `RsaAuthenticationKeyPairGenerator` generates RSA material using configurable algorithm, key size, and secure-random properties. The default settings are RSA, 2048 bits, and `NativePRNGNonBlocking`. `AuthenticationKeyPair` carries the public and private key objects, PEM encodings, and a generated `kid`. `PemUtil` converts PKCS-formatted RSA keys to and from PEM.

The key-related components are:

- `AuthenticationKeyPair`: immutable key and PEM value object.
- `AuthenticationKeyPairGenerator`: generation abstraction.
- `RsaAuthenticationKeyPairGenerator`: configurable RSA implementation.
- `KeyGeneratorProperties`: `openframe.authz.key-generator` configuration.
- `PemUtil`: RSA public/private PEM conversion and parsing.

### Token Generation and Claims

The explicit `OAuth2TokenGenerator` mirrors Spring Authorization Server's standard composition:

1. `JwtGenerator` creates access-token JWTs using the tenant-aware `JwtEncoder`.
2. `OAuth2AccessTokenGenerator` handles non-JWT access-token generation where applicable.
3. `OAuth2RefreshTokenGenerator` creates refresh tokens.
4. `DelegatingOAuth2TokenGenerator` selects the applicable generator.

The token customizer resolves the active user from the authenticated principal and current tenant. Access tokens receive:

- `tenant_id`: the resolved tenant identifier.
- `userId`: the authenticated user's identifier.
- `roles`: effective role names after role normalization.
- The audit session claim when an authorization record is available.

Refresh-token grants also update the user's last-login timestamp on a best-effort basis. A failed timestamp update does not invalidate an otherwise valid refresh operation.

### Custom Grant Processing

`AppleNativeGrantAuthenticationToken` represents a BFF-authenticated native Apple exchange containing an Apple identity token, single-use authorization code, nonce, and optional native names. `SignupTicketGrantAuthenticationToken` represents a mobile session-less exchange for a server-side signup ticket.

`AbstractTokenMintingGrantProvider` provides the common secure tail for custom grants:

- Starts and closes an authentication audit session.
- Verifies that the OAuth client is authenticated.
- Builds a user principal with OpenFrame authorities.
- Generates access and optional refresh tokens with the same generator used by standard grants.
- Persists the `OAuth2Authorization` record.
- Returns the standard OAuth access-token authentication response.

Keeping this tail shared ensures custom grants use the same claims, token lifetimes, refresh behavior, and authorization persistence as password and standard OAuth flows. Concrete grant providers are constructed inline in `AuthorizationServerConfig`; they are intentionally not exposed as Spring beans because an authentication-provider bean could replace the global password provider wiring.

## Password Authentication

The password path is configured by `AuthorizationServerConfig`:

- `UserDetailsService` first checks that the tenant is active and that OpenFrame password login is enabled.
- User lookup is case-normalized and restricted to active users in the current tenant.
- Users without a usable password hash cannot authenticate through password login.
- `BCryptPasswordEncoder` validates password hashes.
- A `DaoAuthenticationProvider` is wrapped by `ThrottlingAuthenticationManager` and `LoginAttemptLimiter`.
- `SecurityConfig` injects this manager directly into `UsernamePasswordAuthenticationFilter`.

The login controller renders the `login` view, primes the CSRF token in the session, reports generic invalid-credential feedback, and optionally exposes password-reset and reCAPTCHA configuration. The root endpoint returns a minimal authorization-service landing view.

`CoreUserRequest` and `PasswordResetDtos` enforce the input rules used by user creation and password recovery. Passwords must be at least eight characters and include uppercase, lowercase, numeric, and special characters. Names are constrained to Unicode letters, combining marks, apostrophes, spaces, and hyphens.

## External OIDC Providers

Dynamic OIDC registration is implemented by `DynamicClientRegistrationRepository`. It first reads the tenant from `TenantContext`; if no context is available, it falls back to the tenant stored in the HTTP session. It then asks `DynamicClientRegistrationService` to construct the provider registration for that tenant. Missing tenant context or invalid provider configuration returns `null`, allowing Spring Security to fail the flow without accidentally using another tenant's registration.

`BaseOidcClientRegistrationStrategy` builds authorization-code registrations from effective tenant configuration. It supplies the client ID, decrypted secret, redirect URI, scopes, authorization URI, token URI, user-info URI, JWK Set URI, and subject claim. Provider strategies add provider-specific behavior:

| Provider | Tenant behavior | Provider-specific validation or protocol behavior |
| --- | --- | --- |
| Google | Uses effective tenant or default SSO configuration. | Pins the configured Google issuer when present and uses the standard OIDC validator stack. |
| Microsoft | Supports tenant-specific configuration and multi-tenant Microsoft applications. | Accepts issuers matching the Microsoft v2.0 directory pattern; optional verified-email gating prevents untrusted email routing. |
| Apple | Uses tenant SSO configuration and generated client secrets. | Mints an ES256 client secret per request, uses `client_secret_post`, requires `form_post`, and pins Apple's issuer. |

`MicrosoftLoginEmailGate` protects email-based routing for generic Microsoft applications. Tenant-specific applications are treated as authoritative, as are previously linked identities that match the claimed email. Otherwise the configured email-trust policy must provide a positive signal.

`SsoIdentityCapture` records a provider subject-to-user link only after a positive trust signal. This prevents an SSO login accepted while a provider trust gate is disabled from creating a durable identity link that would bypass a later gate.

## Browser SSO, Invitations, and Registration

### Email-Based Tenant Discovery

`TenantDiscoveryController` supports the first step of multi-tenant login and registration:

- `/tenant/discover` resolves the tenant and available providers for a normalized email address.
- `/tenant/email-available` combines global active-user uniqueness with the email-domain policy.
- `/tenant/email-domain-allowed` evaluates the domain policy without checking account existence.

The response DTOs distinguish available addresses from `TAKEN`, `BLOCKED_ADDRESS`, and `BLOCKED_DOMAIN`. The local active-user lookup happens before any external disposable-domain check, avoiding unnecessary remote calls for addresses that are already unavailable.

### Tenant Registration

`TenantRegistrationController` delegates validated registration to `TenantRegistrationService`. After creation, it signs the new owner into the authorization-server session through `RegistrationSessionLogin`, allowing the client to continue without a second login or waiting for an email-verification message.

`DefaultRegistrationProcessor` supplies no-op extension hooks for pre-registration, post-registration, invitation registration, and auto-provisioning. Applications can replace it with a custom processor. Similar conditional defaults exist for user deactivation and email verification through `DefaultUserDeactivationProcessor` and `DefaultUserEmailVerifiedProcessor`.

`NoopGlobalDomainPolicyLookup` is the safe default when no global-domain policy implementation is supplied: it returns no auto-provisioning tenant rather than making assumptions about domain ownership.

### Invitation Flows

`InvitationRegistrationController` supports:

- JSON password-based invitation acceptance at `/invitations/accept`.
- SSO invitation initiation at `/invitations/accept/sso`.

The SSO path clears stale authentication state, validates the invitation, writes a signed flow cookie, and redirects to the provider. `InviteSsoHandler` validates the signed cookie and authenticated OIDC principal, then either sends a new member to the consent gate or creates the invited user immediately. It binds the invitation to the HTTP session before consent so a stolen or stale flow cookie cannot complete a different invitation.

`SsoJoinController` is the consent gate for new invitation members and email-less first-time SSO users. Its pending endpoint displays identity and tenant information from the authenticated server-side OIDC session. Its completion endpoint requires explicit Terms acceptance, creates or provisions the user, binds the authenticated session to the created account, records the audit event, and redirects into the selected tenant.

### Email-Less SSO Registration

`SsoLoginController` starts an SSO login without requiring the user to enter an email. The provider callback stores the pending flow in a signed cookie and the authenticated server-side session. The pending endpoint returns the provider-asserted identity for the UI.

There are two completion modes:

- Browser completion uses the authenticated OIDC session and the `of_sso_login` flow cookie. Identity data comes from the provider; the client supplies only tenant name, tenant domain, and optional attribution.
- Mobile completion uses an opaque server-side signup ticket. The ticket identifies the provider identity and is bound to the newly created user and tenant. Repeated completion for an already-bound ticket returns the same tenant, while token minting remains single-use.

`AppleNativeDiscoveryController` provides a native Apple-specific discovery and registration path. It verifies the identity token and nonce before resolving a tenant, requires a verified email for discovery, links by stable Apple subject before falling back to email, and creates a tenant only for a verified identity that is not already registered. The Apple authorization code is intentionally redeemed later by the native token exchange, preserving single-use replay protection at the token endpoint.

## Session Persistence and Flow State

`SessionConfig` stores HTTP sessions in Redis through Spring Session. Sessions preserve OAuth authorization requests, saved authorization targets, the Spring Security context, CSRF tokens, tenant ID, and invitation state across requests and replicas.

The configuration provides three important safeguards:

- The session cookie remains named `JSESSIONID` and uses the servlet context path rather than a rewritten forwarded prefix.
- Redis keys use the OpenFrame namespace and a tenant hash tag, keeping old and new session keys in the same cluster slot during session-fixation protection.
- A lenient JDK serializer treats an attribute that cannot be deserialized after a framework upgrade as absent, allowing the user to start a fresh login instead of returning a server error.

Signed SSO flow cookies share the `SsoCookiePayload` shape: OAuth state plus expiry. Provider-specific payloads carry redirect, mobile, invitation, or signup context without trusting client-modifiable identity fields. Cookie and session state are cleared at flow boundaries to prevent replay or cross-flow confusion.

## OAuth Client Persistence

`MongoRegisteredClientRepository` adapts Spring Authorization Server's `RegisteredClientRepository` to the OpenFrame Mongo repository. It persists:

- Client ID and secret.
- Client authentication methods and grant types.
- Redirect URIs and scopes.
- Proof-key and consent requirements.
- Access-token and refresh-token lifetimes.
- Refresh-token reuse policy.

On reads, it reconstructs Spring `RegisteredClient`, `ClientSettings`, and `TokenSettings` objects. This makes client registration durable across authorization-server restarts and allows OAuth clients to be managed using the shared Mongo data layer.

## Public HTTP Surface

The following endpoints are implemented or explicitly permitted by the module. Exact authorization-server endpoint behavior is supplied by Spring Authorization Server configuration.

| Area | Paths | Purpose |
| --- | --- | --- |
| Login | `/login`, `/` | Render the login page and service landing page. |
| Password recovery | `/password-reset/request`, `/password-reset/confirm` | Create a reset token and apply a validated replacement password. |
| Tenant discovery | `/tenant/discover`, `/tenant/email-available`, `/tenant/email-domain-allowed` | Resolve tenant/provider choices and validate registration email policy. |
| Registration | `/oauth/register` | Create a tenant and sign in its owner session. |
| SSO start | `/oauth/login/sso` | Begin email-less provider login. |
| SSO completion | `/oauth/login/sso/pending`, `/oauth/login/sso/complete` | Inspect and complete browser or mobile SSO registration. |
| SSO discovery | `/sso/providers/invite`, `/sso/providers/registration` | List providers for invitation acceptance or new registration. |
| Invitation | `/invitations/accept`, `/invitations/accept/sso` | Accept invitations with a password or external provider. |
| SSO join | `/oauth/join/pending`, `/oauth/join/complete` | Confirm identity, accept Terms, and complete a new SSO membership. |
| Native Apple | `/oauth/apple/native/discover`, `/oauth/apple/native/register` | Discover or register a tenant from a verified native Apple identity. |
| Mobile policy | `/mobile/version-policy` | Publish the configured mobile minimum version and store URLs. |
| Authorization server | Spring Authorization Server endpoints and `/.well-known/` metadata | Authorize clients, issue and revoke tokens, expose OIDC metadata, and serve tenant JWKs. |

`MobileVersionPolicyController` returns a cacheable JSON policy for enabled mobile deployments. It includes the minimum bundle version and platform-specific latest versions and store URLs. When disabled, the endpoint returns 404.

## Audit, Revocation, and Operational Controls

Authentication flows create structured audit records for password sign-in, SSO sign-in, signup, invitation completion, token minting, failures, and revocation. The custom grant base class ensures custom token exchanges participate in the same audit lifecycle as standard flows.

`AppleTokenRevocationScheduler` periodically scans stored Apple user tokens. When the associated user is deleted or absent, it calls Apple revocation through `AppleTokenService` and forgets successful tokens. Failed revocations remain available for a later sweep. Scheduling and the sweep interval are controlled by `openframe.sso.apple.revocation.*` properties.

Important defensive controls include:

- Tenant context is mandatory for tenant-keyed JWK requests.
- Unknown tenants become 404 responses rather than leaking server errors.
- Password login is refused for inactive tenants and disabled password-login configurations.
- SSO identity links require a trusted provider signal before capture.
- Microsoft generic-app logins can require a verified provider email.
- Native Apple discovery verifies the token and nonce before account lookup.
- Invitation completion binds the flow to the session and invitation ID.
- Password reset and registration inputs are validated before service invocation.
- Failed password attempts are throttled.
- OAuth clients and authorization records are durable in MongoDB.
- Sessions are durable in Redis and safe across replicas.

## Configuration and Extension Points

Configuration is split between application properties and shared OpenFrame services. The most relevant properties and extension contracts are:

| Configuration or contract | Function |
| --- | --- |
| `openframe.authz.key-generator.*` | RSA algorithm, key size, and secure-random implementation. |
| `openframe.password-reset.page-url` | Optional password-reset UI URL exposed by the login page. |
| `openframe.recaptcha.*` | Optional reCAPTCHA site keys for reset flows. |
| `openframe.sso.join-confirm-url` | Enables the SSO consent gate for new members. |
| `openframe.sso.microsoft.require-verified-email` | Enables the Microsoft generic-app verified-email gate. |
| `openframe.sso.apple.revocation.*` | Enables Apple token cleanup and controls sweep timing. |
| `AuthorizationServerChainCustomizer` | Adds configuration to the authorization-server chain only. |
| `RegistrationProcessor` | Adds tenant, invitation, and auto-provisioning hooks. |
| `UserDeactivationProcessor` | Reacts after a user is deactivated. |
| `UserEmailVerifiedProcessor` | Reacts after a user's email is verified. |
| `GlobalDomainPolicyLookup` | Supplies domain-to-tenant auto-provisioning decisions. |

When replacing a conditional default, applications should provide a bean of the corresponding interface rather than modifying the library default. The default implementations intentionally preserve safe no-op or no-match behavior.

## Component Reference

### Configuration Components

- `AuthorizationServerConfig`: OAuth server chain, token generators, JWT encoder and decoder, user details, password encoding, and throttled authentication.
- `SecurityConfig`: login and OIDC chain, CSRF scope, failure handlers, and tenant-safe OIDC decoder caching.
- `AuthorizationServerChainCustomizer`: ordered extension point for the OAuth chain.
- `DynamicClientRegistrationRepository`: tenant-aware external OIDC registration lookup.
- `SessionConfig`: Redis-backed sessions, cookie naming, key namespace, and lenient serialization.
- `TenantFilterConfig`: servlet filter ordering for tenant and forwarded-header processing.
- `TenantForwardedPrefixFilter`: tenant issuer prefix injection for direct SAS requests.
- `UnknownTenantFilter`: 404 conversion for unknown-tenant failures.

### Controller Components

- `LoginController`: login and landing-page views.
- `TenantDiscoveryController`: email-to-tenant discovery and email policy checks.
- `TenantRegistrationController`: validated tenant creation and owner session login.
- `PasswordResetController`: password reset request and confirmation endpoints.
- `InvitationRegistrationController`: password and SSO invitation acceptance.
- `SsoDiscoveryController`: provider discovery for invitation and registration flows.
- `SsoLoginController`: browser and mobile email-less SSO registration.
- `SsoJoinController`: session-bound consent and account completion.
- `AppleNativeDiscoveryController`: verified native Apple tenant discovery and registration.
- `MobileVersionPolicyController`: mobile compatibility policy delivery.

### Security, Grant, and Persistence Components

- `MicrosoftLoginEmailGate`: optional verified-email enforcement for generic Microsoft login.
- `SsoIdentityCapture`: trusted identity-link persistence.
- `SsoCookiePayload`: common signed-flow-cookie contract.
- `InviteSsoHandler`: invitation SSO callback and consent routing.
- `AbstractTokenMintingGrantProvider`: common custom-grant token-minting tail.
- `AppleNativeGrantAuthenticationToken`: native Apple grant request token.
- `SignupTicketGrantAuthenticationToken`: mobile signup-ticket grant request token.
- `MongoRegisteredClientRepository`: Mongo-backed OAuth client repository.
- `AppleTokenRevocationScheduler`: scheduled cleanup of deleted users' Apple tokens.

### Supporting DTOs and Key Components

- `CoreUserRequest`: validated names, password, and internally captured profile picture.
- `PasswordResetDtos`: validated reset request and confirmation payloads.
- `AdClickDto` and `LatestClicks`: attribution metadata structures.
- `EmailRefusalReason`: maps email policy verdicts to API-safe refusal reasons.
- `TenantAvailabilityResponse`: tenant-domain availability response.
- `AuthenticationKeyPair`: generated RSA material and PEM representations.
- `AuthenticationKeyPairGenerator` and `RsaAuthenticationKeyPairGenerator`: key-generation abstraction and implementation.
- `KeyGeneratorProperties`: key-generation settings.
- `PemUtil`: RSA PEM parsing and serialization.

## Source Traceability

The primary implementation files documented here come from the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b` and are consumed by the tenant service at pinned library version `7.0.11`. The source links below are the verified file references supplied with the module components:

- [AuthorizationServerConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/AuthorizationServerConfig.java)
- [SecurityConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SecurityConfig.java)
- [SessionConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SessionConfig.java)
- [TenantForwardedPrefixFilter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantForwardedPrefixFilter.java)
- [AppleNativeDiscoveryController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/AppleNativeDiscoveryController.java)
- [SsoLoginController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/SsoLoginController.java)
- [SsoJoinController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/SsoJoinController.java)
- [MongoRegisteredClientRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/repository/MongoRegisteredClientRepository.java)
- [AbstractTokenMintingGrantProvider](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/security/grant/AbstractTokenMintingGrantProvider.java)
- [RsaAuthenticationKeyPairGenerator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/keys/RsaAuthenticationKeyPairGenerator.java)
