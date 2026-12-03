# Openframe Authorization Service Core

## Purpose

The Openframe Authorization Service Core module is the reusable authorization-server implementation used by the tenant repository's `openframe-authorization-server` service. It is delivered by the OpenFrame OSS Library as `com.openframe.oss:openframe-authorization-service-core` version `7.0.11` and is bootstrapped by `OpenFrameAuthorizationServerApplication` in the tenant repository.

The module combines Spring Authorization Server, Spring Security form authentication, tenant-aware OAuth2 and OIDC flows, Redis-backed HTTP sessions, MongoDB-backed registered clients, and tenant-scoped RSA signing keys. It also exposes the browser and mobile onboarding endpoints needed to register tenants, accept invitations, reset passwords, discover SSO providers, and complete native Sign in with Apple flows.

The implementation is library code assembled into the tenant service. Source definitions are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core).

## Runtime Role

The tenant repository runs this module as the authorization-server process. The gateway routes `/sas/**` traffic to that process, while the authorization server itself owns the security chains and controllers described here. The module is therefore the authentication boundary for:

- Browser password login and external OIDC login.
- OAuth2 authorization-server endpoints, including token, authorization, OIDC, JWK, and revocation behavior supplied by Spring Authorization Server.
- Tenant discovery, tenant registration, invitation acceptance, and SSO onboarding.
- Password reset and mobile version-policy reads.
- Native Apple identity discovery and custom OAuth grants.

The tenant service supplies the application entry point; the library supplies the authorization behavior. The module relies on shared OpenFrame data and service components for users, tenants, SSO configuration, authorization records, Redis keys, and audit events.

## Architecture Overview

```mermaid
flowchart LR
    Client["Browser or Mobile Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> AuthServer["Authorization Server"]
    AuthServer --> TenantFilters["Tenant Filters"]
    TenantFilters --> SecurityChains["Security Filter Chains"]
    SecurityChains --> Controllers["Auth and Onboarding Controllers"]
    SecurityChains --> OAuth["Spring Authorization Server"]
    OAuth --> TokenPipeline["JWT and Refresh Token Pipeline"]
    Controllers --> Sso["OIDC and SSO Services"]
    Controllers --> Registration["Tenant and User Registration"]
    OAuth --> ClientRepository["Mongo Registered Client Repository"]
    OAuth --> AuthorizationStore["OAuth Authorization Store"]
    TokenPipeline --> TenantKeys["Tenant RSA Key Service"]
    SecurityChains --> Session["Redis Spring Session"]
    Sso --> ExternalIdP["Google, Microsoft, or Apple"]
    Registration --> Mongo["OpenFrame Mongo Data Layer"]
```

### Main Components

| Area | Responsibility | Primary library components |
| --- | --- | --- |
| Authorization-server chain | Configures OAuth2/OIDC endpoints, custom grants, JWT support, revocation auditing, and browser-versus-API authentication behavior. | `AuthorizationServerConfig`, `AuthorizationServerChainCustomizer` |
| Login and SSO chain | Secures non-authorization-server requests, configures form login and OIDC login, validates provider ID tokens, and applies login failure handling. | `SecurityConfig`, `DynamicClientRegistrationRepository` |
| Tenant request boundary | Resolves tenant context, normalizes forwarded prefixes, and converts unknown tenants to HTTP 404 responses. | `TenantFilterConfig`, `TenantForwardedPrefixFilter`, `UnknownTenantFilter` |
| Session persistence | Stores authentication state in Redis, preserves the `JSESSIONID` contract, namespaces keys, and tolerates stale serialized attributes. | `SessionConfig` |
| HTTP controllers | Implements login pages, registration, invitations, password reset, tenant discovery, SSO discovery, SSO join, and mobile policy endpoints. | Controllers under `com.openframe.authz.controller` |
| Token and key material | Generates tenant-keyed JWTs, exposes tenant JWKs, adds tenant and user claims, and supports configurable RSA key generation. | `AuthorizationServerConfig`, `AuthenticationKeyPair`, `RsaAuthenticationKeyPairGenerator`, `PemUtil` |
| Client persistence | Converts Spring `RegisteredClient` objects to and from MongoDB documents. | `MongoRegisteredClientRepository` |
| Provider strategies | Builds tenant-specific Google, Microsoft, and Apple OIDC registrations and applies provider-specific validation. | `BaseOidcClientRegistrationStrategy`, provider strategy classes |
| Extension hooks and compliance | Allows application-specific registration/deactivation/email-verification processors and periodically revokes Apple tokens for deleted users. | Default processor classes, `AppleTokenRevocationScheduler` |

## Request Processing and Tenant Isolation

Tenant context must be established before security processing. The configured servlet filter order is Spring Session, tenant context resolution, unknown-tenant handling, forwarded-prefix normalization, and forwarded-header processing. This ordering ensures that security endpoints, including the JWK endpoint, see the same tenant identity as application endpoints.

`TenantForwardedPrefixFilter` adds `X-Forwarded-Prefix` for tenant-sensitive Authorization Server paths when a gateway has not already supplied one. This allows issuer and redirect URL calculation to retain the tenant segment. Existing prefixes and already-prefixed paths are preserved.

`UnknownTenantFilter` searches exception causes for `UnknownTenantException` and returns 404 when the response is still writable. This is especially important for JWK resolution, where a lower-level tenant failure can otherwise be wrapped and returned as a 500.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Filter as "Tenant and Session Filters"
    participant Security as "Spring Security"
    participant Auth as "Authorization Server"
    participant Store as "Redis and Mongo Stores"

    Client->>Filter: Request with tenant host or path
    Filter->>Filter: Restore session and bind tenant context
    Filter->>Filter: Add tenant forwarded prefix when required
    Filter->>Security: Continue with tenant-aware request
    Security->>Auth: Authenticate or process OAuth request
    Auth->>Store: Read users, clients, authorizations, or session state
    Store-->>Auth: Tenant-scoped state
    Auth-->>Client: Token, redirect, JSON, HTML, or error
```

## Security Filter Chains

### Authorization-Server Chain

`AuthorizationServerConfig.authorizationServerSecurityFilterChain` is ordered first and is matched against Spring Authorization Server endpoints. It:

- Enables OIDC and allows multiple issuers so the tenant can be represented in the issuer context.
- Registers the Apple-native and signup-ticket grant converters and providers at the token endpoint.
- Wraps token-revocation providers with `LogoutAuditProvider`.
- Requires authentication for matched authorization-server requests and ignores CSRF for those endpoints.
- Uses a provider-aware entry point for browser HTML requests while returning an ordinary unauthorized response to API-like requests that do not ask for HTML.
- Enables JWT resource-server processing for the authorization-server chain.
- Applies ordered `AuthorizationServerChainCustomizer` instances immediately before the chain is built, without applying a global `Customizer<HttpSecurity>` to unrelated chains.

### Default Login Chain

`SecurityConfig.defaultSecurityFilterChain` is ordered second and handles the login page, password login, external OIDC login, and permitted onboarding resources. CSRF protection is deliberately restricted to the form `POST /login`; CORS is disabled. The chain permits the module's public authentication and onboarding routes, while other requests require authentication.

Password form login is explicitly wired to the throttling `AuthenticationManager`, ensuring failed-login limits are not bypassed by Spring Security's default manager selection. OIDC login uses the dynamic client repository, a signed SSO flow cookie codec, provider-aware authorization request resolution, and an ID-token decoder factory with issuer, audience, and provider-specific validation.

## Authentication and Token Lifecycle

### Password Authentication

`AuthorizationServerConfig` supplies a `UserDetailsService` that:

1. Reads the tenant from `TenantContext`.
2. Rejects login when the tenant is inactive or OpenFrame password login is disabled.
3. Looks up an active user by normalized email and tenant.
4. Rejects users without a usable password hash, preventing an empty password from becoming valid for SSO-provisioned accounts.
5. Converts the user to Spring Security details.

Passwords are checked with `BCryptPasswordEncoder`. The exposed `AuthenticationManager` wraps a DAO-based manager in `ThrottlingAuthenticationManager`, which applies failed-login limits. Password failures are audited and either translated into an authorization-flow error or redirected to `/login?error` for invalid credentials.

### External SSO

`DynamicClientRegistrationRepository` resolves the current tenant first from `TenantContext`, then from the HTTP session. It asks `DynamicClientRegistrationService` to build the provider registration for that tenant. A missing tenant or invalid provider configuration returns no registration rather than accidentally reusing another tenant's client.

The provider strategies share the following behavior:

- `BaseOidcClientRegistrationStrategy` loads effective tenant or default SSO configuration and constructs an authorization-code client registration.
- `GoogleClientRegistrationStrategy` can pin Google's issuer.
- `MicrosoftClientRegistrationStrategy` validates the variable directory issuer against the Microsoft multi-tenant issuer pattern.
- `AppleClientRegistrationStrategy` creates a per-request client secret, uses `client_secret_post`, requests `form_post`, and validates Apple's fixed issuer.

The SSO decoder cache key includes registration ID, client ID, JWK set URI, and issuer. This avoids pinning the first tenant's OIDC client to a shared registration ID while still reusing JWKS decoders for equivalent configurations.

`MicrosoftLoginEmailGate` can require a trusted provider email for generic Microsoft login, while allowing tenant-owned provider applications and previously linked identities. `SsoIdentityCapture` records an identity link only after a positive trust signal, and treats capture as best effort so it cannot fail an otherwise successful login.

### OAuth2 and JWT Tokens

The authorization-server configuration creates a `DelegatingOAuth2TokenGenerator` containing:

- `JwtGenerator` backed by the tenant-aware `JwtEncoder`.
- The standard access-token generator.
- The standard refresh-token generator.

The token customizer adds `tenant_id`, the user ID, effective role names, and an audit session claim to access-token JWTs. Refresh-token issuance also attempts to update the user's last-login timestamp without failing token issuance when that auxiliary update fails.

JWK selection requires a resolved tenant. The tenant key service supplies or creates the active RSA key for that tenant, and the selected key is exposed through the JWK source. `JwtDecoder` is built from the same source, so resource-server verification follows tenant-keyed JWKS resolution.

## Custom Mobile Grants

The module extends the standard token endpoint with two grant types. Both use the shared `AbstractTokenMintingGrantProvider` tail, which ensures that custom grants produce the same authorization persistence, access-token claims, refresh-token behavior, and audit lifecycle as built-in grants.

### Apple Native Grant

`AppleNativeGrantAuthenticationToken` carries an iOS identity token, a single-use Apple authorization code, a nonce, and optional native names. The corresponding provider verifies the Apple identity and code, resolves the OpenFrame user, and calls the shared minting path. `AppleNativeDiscoveryController` supports the preceding tenant lookup and registration flow:

- `POST /oauth/apple/native/discover` verifies a fresh Apple identity token and resolves the active user's tenant.
- `POST /oauth/apple/native/register` verifies the identity, prevents duplicate identity links and active email accounts, and creates a tenant for a new user.

The flow is link-first, so a stable Apple subject remains usable when an email or private relay address changes.

### Signup-Ticket Grant

`SignupTicketGrantAuthenticationToken` carries an opaque server-side signup ticket. `SsoLoginController` binds a completed mobile SSO registration to a ticket, and the token endpoint later redeems that ticket through the shared minting provider. The ticket keeps identity server-side, is retry-safe after binding, and enforces single-use behavior at token minting.

## Browser, Invitation, and Registration Flows

### Login Page and Password Reset

`LoginController` renders `/login` and initializes the CSRF token in the session before rendering. It can expose configured password-reset and reCAPTCHA values to the view. The same controller renders the root informational page.

`PasswordResetController` exposes:

- `POST /password-reset/request`, which normalizes the email and creates a reset token, returning 202.
- `POST /password-reset/confirm`, which validates the token and password policy, then resets the password, returning 204.

`CoreUserRequest` and `PasswordResetDtos` enforce nonblank names, minimum password length, and a mixed-character password policy. `DefaultRegistrationProcessor`, `DefaultUserDeactivationProcessor`, and `DefaultUserEmailVerifiedProcessor` provide conditional no-op extension points that an application can replace.

### Tenant Discovery and Registration

`TenantDiscoveryController` provides:

- `GET /tenant/discover` for email-based tenant and provider discovery.
- `GET /tenant/email-available` for the combined active-user and email-domain policy decision.
- `GET /tenant/email-domain-allowed` for domain policy feedback independent of account existence.

Email addresses are normalized to lowercase before user lookups. The availability response distinguishes a taken address from blocked addresses and blocked domains through the email refusal model.

`TenantRegistrationController` accepts `POST /oauth/register`, delegates validation and creation to `TenantRegistrationService`, and signs the new owner into the authorization-server session so the client can continue directly into the new tenant.

### Invitations and SSO Join

`InvitationRegistrationController` accepts password-based invitation registration at `POST /invitations/accept` and starts SSO invitation acceptance at `GET /invitations/accept/sso`.

`SsoDiscoveryController` reports effective providers for an invitation's tenant or default providers for registration. `InviteSsoHandler` validates the signed invitation flow cookie, authenticates the OIDC identity, and either creates the invited member or routes a new member through a consent page.

`SsoJoinController` is the consent gate for new SSO members. It reads identity only from the authenticated OIDC session, binds invitation completion to the session-stamped invitation ID, requires terms acceptance, creates or provisions the user, binds the session principal, records the login, and redirects into the selected tenant.

`SsoLoginController` implements email-less SSO onboarding. It starts the provider flow, exposes the pending identity, completes browser registration from the authenticated OIDC session, and supports mobile completion through a server-side signup ticket.

## Session and Persistence Design

### Redis Sessions

`SessionConfig` stores Spring sessions in Redis so OAuth state, saved requests, security context, CSRF tokens, tenant ID, and invitation state survive restarts and work across replicas. It keeps the `JSESSIONID` name and servlet-context cookie path, namespaces Redis keys with the OpenFrame key builder, and uses a lenient JDK serializer that treats an attribute that cannot be deserialized as absent rather than failing the request.

The session namespace uses a shared fallback when no Redis tenant ID is configured. The hash-tagged key layout keeps related session keys in one Redis Cluster slot, which supports session-fixation renames during login.

### Registered OAuth Clients

`MongoRegisteredClientRepository` maps Spring `RegisteredClient` values to MongoDB documents and back. It persists client authentication methods, grant types, redirect URIs, scopes, proof-key and consent settings, access and refresh lifetimes, and refresh-token reuse behavior. Missing database IDs are generated when a client is saved.

## Key Management

The key layer separates generation, representation, and configuration:

- `AuthenticationKeyPair` holds RSA public and private keys, PEM encodings, and a key ID.
- `AuthenticationKeyPairGenerator` defines the generation contract.
- `RsaAuthenticationKeyPairGenerator` uses configurable algorithm, key size, and secure-random algorithm values, then assigns a UUID-based `kid`.
- `PemUtil` parses X.509 public and PKCS#8 private PEM values and emits wrapped PEM output.
- `KeyGeneratorProperties` reads `openframe.authz.key-generator.*`, defaulting to RSA, 2048 bits, and `NativePRNGNonBlocking`.

The active-key lookup itself is tenant-aware through `TenantKeyService`, which is consumed by the authorization-server JWK source and JWT encoder.

## Mobile Version Policy

`MobileVersionPolicyController` exposes `GET /mobile/version-policy` when the policy is enabled. The response includes the minimum bundle version and separate iOS and Android latest-version and store URL values. Responses are publicly cacheable for five minutes. Disabled policy returns 404, allowing deployments that do not publish mobile policy to make the endpoint absent rather than misleading clients.

## Apple Token Compliance

`AppleTokenRevocationScheduler` runs when Apple revocation is enabled, which is the default. It scans stored Apple user tokens, checks whether the associated user is missing or marked deleted, and asks `AppleTokenService` to revoke and forget each token. Failed revocations remain available for the next sweep. The default sweep delay is one hour with a five-minute initial delay, and scheduling is enabled by the nested configuration class.

This keeps Apple key material and revocation responsibility in the authorization server, while user deletion may originate in another service.

## Configuration and Integration Notes

The tenant repository supplies the executable service and deployment configuration; this module supplies the reusable security and endpoint implementation. At runtime it integrates with:

- The OpenFrame data Mongo modules for users, tenants, SSO configuration, OAuth clients, authorizations, and Apple tokens.
- The OpenFrame Redis module for session storage and key naming.
- The OpenFrame core module for email policy, validation, and shared exception behavior.
- The OpenFrame security modules for shared JWT and OAuth support.
- The gateway service, which routes authorization traffic to the authorization-server workload.

Configuration values should be reviewed together with the consuming service's environment and secret management. In particular, operators should provide tenant key storage, Redis session connectivity, Mongo repositories, SSO provider configuration, Apple credentials where native Apple flows are enabled, password-reset settings, and mobile policy settings where applicable.

## Source Component Index

The following links point to the verified library definitions represented by this module's core components:

- [Authorization server configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/AuthorizationServerConfig.java)
- [Login security configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SecurityConfig.java)
- [Session configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/SessionConfig.java)
- [Tenant filter configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantFilterConfig.java)
- [Tenant forwarded-prefix filter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/tenant/TenantForwardedPrefixFilter.java)
- [Dynamic client registration repository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/config/DynamicClientRegistrationRepository.java)
- [Apple native discovery controller](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/AppleNativeDiscoveryController.java)
- [SSO login controller](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/controller/SsoLoginController.java)
- [Mongo registered-client repository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/repository/MongoRegisteredClientRepository.java)
- [RSA key-pair generator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/keys/RsaAuthenticationKeyPairGenerator.java)
- [Shared custom-grant minting provider](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/security/grant/AbstractTokenMintingGrantProvider.java)
- [Apple token revocation scheduler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-authorization-service-core/src/main/java/com/openframe/authz/service/sso/apple/AppleTokenRevocationScheduler.java)

## Operational Summary

For a healthy deployment, verify that the authorization-server workload can resolve a tenant before handling security requests, access Redis for shared sessions, access MongoDB for users and OAuth state, load active tenant signing keys, and reach configured OIDC providers. When diagnosing authentication failures, inspect the tenant filter order first, then session continuity, dynamic provider configuration, ID-token validation, and the authorization audit trail. Custom grant failures should be traced through credential verification and the shared token-minting tail so that access-token generation, refresh-token generation, and authorization persistence remain consistent.