
# Security

OpenFrame OSS Tenant assembles its security posture from three layers: the deployable services in this repository (`openframe-api`, `openframe-authorization-server`, `openframe-client`, `openframe-config`, `openframe-external-api`, `openframe-gateway`, `openframe-management`, `openframe-stream`), the shared security primitives pinned from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) at version `7.0.11`, and the Kubernetes/Helm delivery configuration under `manifests/` and `configs/base/`. This document explains how those layers implement authentication, encryption, input validation, common vulnerability mitigations, security testing, and secrets management, and where to look when you need to change any of them.

> For the full inventory of published artifacts and upstream pins, see [`../../reference/architecture/ecosystem.md`](../../reference/architecture/ecosystem.md). For the end-to-end service map, see [`../../reference/architecture/README.md`](../../reference/architecture/README.md).

## Reporting A Vulnerability

Security issues in this repository, in OpenFrame SaaS, or in the Flamingo websites must be reported privately to **security@flamingo.run**, never as a public GitHub issue, pull request, or community-channel post. The full policy — scope, supported versions, disclosure timeline, and safe-harbor terms for researchers — is defined in `SECURITY.md` at the repository root. Key points repeated here because they govern how this team works day to day:

- Acknowledgement within 3 business days, an initial assessment within 10 business days, and progress updates at least every 30 days.
- Coordinated disclosure: a 90-day fix window from report to publication, by default.
- In scope: this repository's source, OpenFrame SaaS, and the Flamingo websites. Out of scope: third-party suppliers, other operators' self-hosted deployments, and upstream projects (Fleet, MeshCentral, osquery) where the issue is not caused by how OpenFrame integrates them.
- General project discussion (not security reports) happens on the [OpenMSP Slack community](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA), not GitHub Issues or Discussions.

## Architecture Of The Security Layers

Security behavior in this repository is deliberately thin at the application level. Each Spring Boot service (see [`../../reference/architecture/openframe-api-applications/openframe-api-applications.md`](../../reference/architecture/openframe-api-applications/openframe-api-applications.md), [`../../reference/architecture/openframe-authorization-server-applications/openframe-authorization-server-applications.md`](../../reference/architecture/openframe-authorization-server-applications/openframe-authorization-server-applications.md), and [`../../reference/architecture/openframe-gateway-applications/openframe-gateway-applications.md`](../../reference/architecture/openframe-gateway-applications/openframe-gateway-applications.md)) is an entry point that scans a small set of packages (`com.openframe.*`) and lets Spring compose beans contributed by the pinned OpenFrame OSS Library artifacts. The actual security logic — JWT signing, OAuth flows, tenant filtering, API-key enforcement — lives in those library modules and is documented in detail under `docs/reference/architecture/`.

```mermaid
flowchart LR
    Browser["Browser, Agent, or API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> ClientSvc["OpenFrame Client Service"]
    Auth --> Mongo["MongoDB Auth Data"]
    Auth --> Redis["Redis Session Store"]
    Gateway --> JwtCheck["JWT Issuer Resolver"]
    External --> ApiKeyCheck["API Key Filter"]
    Api --> SecurityCore["openframe-security-core (RSA JWT)"]
    Auth --> SecurityOAuth["openframe-security-oauth (OAuth BFF)"]
    Auth --> AuthzCore["openframe-authorization-service-core"]
```

The gateway is the single ingress boundary: it routes `/sas/**` to the authorization server, `/api-docs/**` to the external API documentation, `/api/**` to the API service, `/clients/**` to the client service, and everything else (`/**`) to the frontend, as declared in `configs/base/openframe-gateway.yml`. This means authentication and perimeter checks are concentrated in the gateway's filter chain rather than duplicated per service.

## Authentication And Authorization Patterns

### Token-Based Authentication (JWT)

Access tokens are tenant-scoped RSA-signed JWTs. Two library modules implement this:

- `openframe-security-core` (consumed at `7.0.11`) provides `JwtSecurityConfig`, which registers a `NimbusJwtEncoder`/`NimbusJwtDecoder` pair from a configured RSA key pair, and `KeyConfig`, which converts a PEM-formatted public key (`BEGIN PUBLIC KEY` / `END PUBLIC KEY` markers) into an `RSAPublicKey`. See [`../../reference/architecture/openframe-security-core/openframe-security-core.md`](../../reference/architecture/openframe-security-core/openframe-security-core.md).
- `openframe-authorization-service-core` resolves the active RSA key **per tenant** through `TenantKeyService`, so each tenant has its own signing key and JWK set rather than sharing one platform-wide key. See [`../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md`](../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md).

Access tokens carry `tenant_id`, `userId`, effective role names, and an audited session claim. The gateway's reactive JWT converter (in `openframe-gateway-service-core`) maps the `roles` claim to `ROLE_<value>` authorities and the `scope` claim to `SCOPE_<value>` authorities, which Spring Security's `hasRole`/`hasAuthority` matchers then enforce. Full detail is in [`../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md`](../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md).

Token lifetimes are configured centrally in `configs/base/application.yml` under `security.oauth2.token`:

```yaml
security:
  oauth2:
    token:
      access:
        expiration-seconds: 3600  # 10 minute
      refresh:
        expiration-seconds: 604800  # 1 week (7 * 24 * 60 * 60)
        max-refresh-count: 10080    # Maximum refreshes in a week (7 * 24 * 60)
```

> The inline comment says "10 minute" next to a 3600-second value; treat the numeric value (3600 seconds = 1 hour) as authoritative when reasoning about token lifetime, and raise a discrepancy like this with the service owner rather than assuming either value is wrong.

### Gateway Authorization Matrix

The gateway's main Spring Security chain (`GatewaySecurityConfig`, in `openframe-gateway-service-core`) enforces a route-based authorization matrix, summarized from [`../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md`](../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md):

| Request Pattern | Required Access |
| --- | --- |
| `OPTIONS /**` | Public |
| Client metrics, agent registration, reinstall, uninstall, release version, OAuth token paths | Public |
| `/api/**` | `ADMIN` |
| `/tools/agent/**` and agent WebSocket paths | `AGENT` |
| NATS WebSocket and NATS API WebSocket paths | `AGENT` or `ADMIN` |
| `/clients/**` | `AGENT` |
| `/tools/**` and tools WebSocket | `ADMIN` |
| Other paths | Public by the final catch-all rule |

Route order matters: the catch-all permits anything not matched by a more specific rule, so a new protected path must be added before the catch-all, not after it.

### OAuth And SSO Flows

`openframe-security-oauth` (consumed at `7.0.11`, running inside `openframe-gateway`) implements the browser/mobile/native OAuth boundary through `OAuthBffController`, mounted at `/oauth` and gated behind `openframe.gateway.oauth.enable`. It supports:

- Browser login (`/oauth/login`) and silent continuation (`/oauth/continue`).
- Authorization-code callback handling (`/oauth/callback`) with state-cookie validation.
- Refresh (`/oauth/refresh`) with careful handling of refresh-token race conditions — a losing request's `401` response does **not** clear cookies, so it cannot destroy a session a concurrent winning request already established.
- Logout (`/oauth/logout`), which clears cookies immediately and revokes the refresh token server-side.
- Native Apple sign-in (`/oauth/apple/native-exchange`, `/oauth/apple/native-register`) and mobile signup-ticket handoff, which keeps tokens out of web-view response bodies by using a short-lived, single-use, in-memory ticket (`InMemoryOAuthDevTicketStore`, default TTL 120 seconds).

Full flow detail, including the redirect allow-list (`DefaultRedirectTargetResolver`, backed by `openframe.gateway.redirect.allowed-uris`) that prevents open-redirect abuse, is in [`../../reference/architecture/openframe-security-oauth/openframe-security-oauth.md`](../../reference/architecture/openframe-security-oauth/openframe-security-oauth.md).

The authorization server itself (`openframe-authorization-service-core`) layers two independent Spring Security filter chains — one for the OAuth2/OIDC authorization endpoints, one for browser login and external OIDC (Google, Microsoft, Apple) — and resolves the tenant **before** security filters run, via `TenantContextFilter`, `UnknownTenantFilter`, and `TenantForwardedPrefixFilter`. An unknown tenant short-circuits to `404` rather than leaking a 500 or falling through to another tenant's configuration. See [`../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md`](../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md).

### API-Key Authentication (External API)

`openframe-external-api` traffic under `/external-api/` is authenticated by `ApiKeyAuthenticationFilter` (in `openframe-gateway-service-core`), a global gateway filter at order `-100`:

1. Requires a nonblank `X-API-Key` header (API docs paths are exempt).
2. Validates the key through `ApiKeyValidationService` and checks its rate limit through `RateLimitService`.
3. On success, **replaces** the inbound `X-API-Key` header with trusted `X-API-Key-Id` / `X-User-Id` headers before forwarding — the raw key never reaches the upstream service.
4. On failure, returns `401` (invalid key) or `429` (rate-limited, with `Retry-After: 60`); an unexpected filter error returns `500`.

Never trust an `X-API-Key-Id` or `X-User-Id` header arriving directly from outside the gateway — these are gateway-injected trust boundaries, not client-supplied identity. See [`../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md`](../../reference/architecture/openframe-gateway-service-core/security-and-gateway-filters.md).

### Agent Authentication (OpenFrame Client)

The Rust `openframe_client` agent (published as `openframe_client` 0.1.0, built on `openframe_agent_lib` v0.0.5) authenticates with `client_credentials` on first run and `refresh_token` thereafter, implemented by `AgentAuthService`:

- Initial auth uses the configured client ID/secret against `/clients/oauth/token`.
- Reauthentication tries the persisted refresh token first; only an HTTP `401`/`403` from that attempt triggers fallback to client credentials. Other failures (network, parsing) are returned as errors rather than silently retried with credentials.
- Both the access and refresh tokens are persisted to agent configuration, and the access token is additionally encrypted and atomically written to a local shared-token store for other local client components to read.

See [`../../reference/architecture/openframe-client-core/agent-auth-service/agent-auth-service.md`](../../reference/architecture/openframe-client-core/agent-auth-service/agent-auth-service.md). The process-local correlation identifier used for agent session tracking is a lazily generated UUID v4 (`session_id()`), not a credential — see [`../../reference/architecture/openframe-client-core/agent-session/agent-session.md`](../../reference/architecture/openframe-client-core/agent-session/agent-session.md). Do not treat it as an authentication secret or persist it across restarts; it is intentionally process-scoped.

### NATS WebSocket Subject Isolation

Beyond HTTP authentication, the gateway also authorizes individual NATS commands relayed over WebSocket, through `NatsSubjectFilteringWebSocketSessionDecorator` and its ordered validators (`SubscribeSubjectValidator`, `PublishSubjectValidator`, `JetStreamConsumerCreateValidator`, `JetStreamConsumerAccessValidator`). This prevents one client from publishing to, subscribing to, or draining another machine's or tenant's NATS subjects and JetStream consumers, and supports an "observe" mode (log only) versus "enforce" mode (reject/close) via `NatsSubjectFilterProperties`. Details, including the state diagram for session transitions between inspecting, unfiltered, and rejected, are in [`../../reference/architecture/openframe-gateway-service-core/nats-websocket-policy.md`](../../reference/architecture/openframe-gateway-service-core/nats-websocket-policy.md).

## Data Encryption And Secure Storage

### In Transit

- The gateway terminates and routes all external HTTP/WebSocket traffic; internal service-to-service calls flow through Kubernetes service DNS (for example `openframe-authorization-server.tenant.svc.cluster.local`, `kafka.datasources.svc.cluster.local`) as declared in `configs/base/openframe-gateway.yml` and related `configs/base/*.yml` files.
- OIDC/JWKS discovery in the gateway's JWT issuer resolver uses a bounded, non-blocking `WebClient` with configurable connection and response timeouts (`openframe.security.jwt.discovery.*`), and caches issuer managers with Caffeine to avoid repeated outbound discovery calls per request.

### At Rest / Application-Level Encryption

- Shared service configuration (`configs/base/application.yml`) defines a symmetric encryption password and salt under `security.encryption`:

```yaml
security:
  encryption:
    password: ${ENCRYPTION_PASSWORD:kdCJxik7VWRlG5L8jKHBeJQK5unssi7u1uHOd01b75ilr8n}
    salt: ${ENCRYPTION_SALT:74f62c51327175b05abe1ad78030565c}
```

> The literal values shown after the `:` are **fallback defaults baked into shared configuration**, not production secrets. Every real deployment must override `ENCRYPTION_PASSWORD` and `ENCRYPTION_SALT` as environment variables or Kubernetes secrets; never rely on the in-repo fallback outside local development. Treat any value currently committed in `configs/base/application.yml` as compromised and rotate it before using this repository as a basis for a production deployment.
- JWT signing/verification uses asymmetric RSA key pairs per tenant (see above), not a shared symmetric secret — the private key must stay confined to the authorization server's key-generation and signing path (`AuthenticationKeyPairGenerator`, `RsaAuthenticationKeyPairGenerator`, `PemUtil`) and must never be logged, exposed through diagnostic endpoints, or committed to source control, per [`../../reference/architecture/openframe-security-core/openframe-security-core.md`](../../reference/architecture/openframe-security-core/openframe-security-core.md).
- The agent's shared-token store (`SharedTokenService`, Rust client) encrypts the access token before an atomic file write, so partial or plaintext token files are not expected on disk.

### Datastores

Infrastructure credentials and connection strings are centralized in `configs/base/application.yml` (MongoDB URI with `authSource=admin`, Redis cluster nodes, Cassandra contact points) and in `configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, and `configs/base/openframe-management.yml` for Kafka and NATS bootstrap servers. All of these are environment-variable-driven (`${VAR:default}` syntax), which is the mechanism to override at deploy time — see [Environment Variables And Secrets Management](#environment-variables-and-secrets-management) below.

## Input Validation And Sanitization

### Jakarta Bean Validation

`openframe-core`'s validation primitives provide the building blocks used across request DTOs:

- `ValidEmailValidator` implements a `ConstraintValidator<ValidEmail, String>` that compiles the regex from the `ValidEmail` annotation once at initialization and requires a **full match** (`Pattern.matches`), not a substring match. A `null` value is always invalid. See [`../../reference/architecture/openframe-core/validation_primitives.md`](../../reference/architecture/openframe-core/validation_primitives.md).
- `ToolArgumentValuePatterns` evaluates text predicates (`HAS_TEXT`, `NOT_TRIM_EMPTY`, `NOT_TRIM_BLANK`, `PATTERN`) against tool-argument values, rejecting non-`String` input outright and caching compiled `Pattern` instances in a process-local `ConcurrentHashMap`. Because that cache is **unbounded**, any code path that accepts caller-supplied regular expressions (rather than a fixed, developer-authored set) risks unbounded cache growth and should constrain or pre-validate the expressions before calling this utility.
- `ToolArgumentNormalizationPatterns` generates locale-stable (`Locale.ROOT`), case- and whitespace-normalizing regular expressions for enum-like values, so that validation does not silently diverge by platform locale.

### Domain-Specific Validation Examples

- `DeviceLogArgumentContract` (in `openframe-api-lib`) enforces hard bounds on device-log queries: at most 50 distinct machine/organization IDs, at most 5 include/exclude search terms, each term capped at 256 UTF-16 code units, time ranges capped at 30 days and rejected if reversed, and positive-only cursor values. See [`../../reference/architecture/openframe-api-lib/openframe-api-lib.md`](../../reference/architecture/openframe-api-lib/openframe-api-lib.md).
- `CreateSoftwareBundleInput`/`UpdateSoftwareBundleInput` require machine identifiers to match `^[A-Za-z0-9_-]+$` specifically so they remain safe for subject-based NATS delivery — this is validation enforced for a downstream security property (safe message-bus addressing), not just input hygiene.
- `ScriptPrivilegeValidator` and `ScriptTimeoutValidator` enforce that elevated script privileges are only permitted on an exact Windows-only platform list and that script timeouts are positive and below a configured maximum.
- `Email Domain Policy` (`openframe-core`, package `com.openframe.core.email`) validates registration/invitation email domains against a built-in blocklist, a deployment-specific allowlist, and an optional external disposable-domain lookup (Kickbox). The external check is **deliberately fail-open**: any exception, timeout, or malformed response is logged as a warning and treated as "not disposable," so a third-party outage never blocks registration. See [`../../reference/architecture/openframe-core/email_domain_policy.md`](../../reference/architecture/openframe-core/email_domain_policy.md). Disable the external check explicitly (`openframe.email-domain-policy.disposable-check.enabled: false`) rather than relying on it as a hard control if your deployment needs deterministic blocking.
- `DomainExistenceValidator` (in `openframe-api-service-core`) is a replaceable Spring extension point whose **default implementation always returns `false`** (nothing is blocked) via `@ConditionalOnMissingBean`. If your deployment needs to enforce domain-existence checks, you must supply your own `DomainExistenceValidator` bean — do not assume the library default enforces anything. See [`../../reference/architecture/openframe-api-service-core/api-domain-validation/api-domain-validation.md`](../../reference/architecture/openframe-api-service-core/api-domain-validation/api-domain-validation.md).

### GraphQL And REST Contract Boundaries

OAuth-related DTOs (`AuthorizationResponse`, `GoogleTokenRequest`, `SocialAuthRequest`, `TokenResponse` in `openframe-api-service-core`) are plain data carriers with no validation annotations of their own — authorization codes, PKCE verifiers, and tokens must never be written to logs, exception messages, metrics labels, or tracing attributes. See [`../../reference/architecture/openframe-api-service-core/api-dto-and-contracts/oauth-contracts.md`](../../reference/architecture/openframe-api-service-core/api-dto-and-contracts/oauth-contracts.md). When adding new DTOs with sensitive fields, review generated `toString()`/logging behavior explicitly.

## Common Security Vulnerabilities And Mitigations

| Vulnerability Class | Mitigation In This Repository |
| --- | --- |
| Open redirect after OAuth login | `DefaultRedirectTargetResolver` only accepts a safe relative path, an **exact** entry in `openframe.gateway.redirect.allowed-uris`, or a localhost origin while dev-ticket mode is enabled; any other absolute URL collapses to `/`. |
| Token leakage through a web view | Mobile/native OAuth completion uses opaque, single-use, server-side tickets (`InMemoryOAuthDevTicketStore`) redeemed via headers, instead of returning tokens in a redirect URL or page body. |
| Cross-tenant data or key leakage | Tenant context is resolved by dedicated filters (`TenantContextFilter`, `UnknownTenantFilter`) **before** security and business logic run; JWT signing keys are resolved per tenant (`TenantKeyService`); an unresolvable tenant returns `404` instead of falling through. |
| NATS subject / JetStream consumer hijacking | `NatsSubjectFilteringWebSocketSessionDecorator` and its validators enforce per-client subject ownership and session-bound consumer registries; see the NATS WebSocket policy doc above. |
| Credential-stuffing / brute force on password login | The authorization-server chain wraps password authentication in `ThrottlingAuthenticationManager` to enforce failed-login limits. |
| Refresh-token race destroying a valid session | `/oauth/refresh` deliberately does **not** clear cookies on a losing concurrent request's `401`; only a definitively invalid refresh token clears cookies via the success path. |
| SSRF / unbounded regex DoS via caller-controlled patterns | `ToolArgumentValuePatterns`' pattern cache is unbounded — constrain which code paths may pass caller-supplied regular expressions to it. |
| Disposable/throwaway email abuse | `Email Domain Policy`'s blocklist/allowlist plus optional Kickbox lookup, fail-open by design (see Input Validation above) — pair with other anti-abuse controls if your deployment needs a hard block. |
| Known CVEs in transitive dependencies | `pom.xml` pins several libraries **above** the versions the Spring Boot 4.1 BOM would otherwise select, specifically to clear HIGH/CRITICAL CVEs: `plexus-utils` (`3.6.2`), `bcprov-lts8on` (`2.73.13`), `libthrift` (`0.25.0`), `async-http-client` (`3.0.14`), `org.lz4:lz4-java` (`1.8.1`), and the Kafka LZ4 fork `at.yawk.lz4:lz4-java` (`1.12.0`, replacing a vulnerable `1.10.1`). Jackson is split into `jackson-bom.version` (`3.1.7`) and `jackson-2-bom.version` (`2.21.7`) overrides for the same reason, with a comment noting Jackson stays on the 3.2-minor line because 3.2 rejects a chat message type-id/type overlap. |
| Dependency drift silently reintroducing a CVE | `renovate.json` restricts automated dependency PRs to `com.openframe.oss` Maven artifacts, the `@flamingo-stack/openframe-frontend-core` npm package, the `fleet` and `meshcentral` Helm charts, and `clients/openframe-client` cargo dependencies — every other dependency update is disabled by `packageRules` entries with `"enabled": false`. Security-motivated version overrides in `pom.xml` must therefore be reviewed manually; Renovate will not touch them. |

## Security Testing And Code Review Guidelines

### Automated Testing Infrastructure

The pinned `openframe-test-service-core` (`7.0.11`) supplies shared integration, API, UI, AI, external-API, and end-to-end test infrastructure consumed by `openframe-test` (`com.openframe:openframe-test:1.0.0-SNAPSHOT`, entry point documented at [`../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md`](../../reference/architecture/openframe-test-service-core/openframe-test-service-core.md)). The parent `pom.xml` also wires `spring-security-test` (test scope) and Mockito (`mockito-core`, `mockito-junit-jupiter`) into every module via `dependencyManagement`, so security-relevant unit and slice tests (mock authentication, mock authorization) are available without per-module configuration.

`openframe/services/openframe-api/src/test/java/com/openframe/api/util/TestAuthenticationManager.java` is a concrete example: it is an `AuthenticationManager` that always throws `BadCredentialsException`, used to exercise authentication-failure paths in API tests without depending on a real credential store.

`openframe/services/openframe-api/src/test/resources/application-test.yml` shows the pattern for isolating tests from real infrastructure and secrets — it disables Mongo auto-configuration, Redis, Cassandra, Kafka, and Pinot, and substitutes an explicit test-only JWT secret:

```yaml
jwt:
  secret: test-secret-key
  expiration: 3600000
```

Never reuse a test secret like this in any non-test configuration file; it exists specifically so tests do not depend on the real signing key material.

### What To Check In Review

When reviewing a change that touches authentication, authorization, or data handling in this repository, confirm:

1. **No new package escapes the component scan without review.** Each application entry point (`ApiApplication`, `OpenFrameAuthorizationServerApplication`, `ClientApplication`, `GatewayApplication`, `ExternalApiApplication`, `ManagementApplication`, `StreamApplication`) declares an explicit `@ComponentScan` package list. A security-relevant bean placed outside those packages silently will not be picked up — or, if scan boundaries are loosened carelessly, unrelated beans may be exposed that should not be.
2. **Tenant resolution still runs before authorization.** Any new filter must be registered at the correct relative order versus `TenantContextFilter` and `UnknownTenantFilter`; inserting a filter before tenant resolution risks leaking cross-tenant behavior.
3. **Secrets are environment-variable-driven, not hardcoded.** New configuration keys for credentials or keys must follow the `${VAR:default}` pattern already used throughout `configs/base/*.yml`, and any default must be clearly a local-dev fallback.
4. **Redirect and callback URLs are validated against an allow-list**, not accepted as free-form client input.
5. **Sensitive fields (tokens, codes, verifiers, private keys) are excluded from logs and generated `toString()`/equality output.**
6. **Dependency version overrides in `pom.xml`'s `<properties>` and `dependencyManagement` are preserved** when bumping the parent Spring Boot BOM version — these are CVE mitigations, not incidental pins, and Renovate (per `renovate.json`) will not update them automatically.
7. **New external HTTP calls use bounded timeouts** (connect and read), mirroring the pattern in the email-domain disposable-check client and the gateway's JWT issuer discovery client, so a slow or unavailable third party cannot stall a request indefinitely.

This repository does not define a bespoke automated code-review rule set beyond the organization's general catalog; use the general [Contributing Guidelines](../contributing/guidelines.md) alongside the checklist above when authoring or reviewing security-relevant pull requests.

## Environment Variables And Secrets Management

### Pattern

Configuration in `configs/base/application.yml` and the per-service files (`configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, `configs/base/openframe-gateway.yml`, `configs/base/openframe-management.yml`, `configs/base/openframe-stream.yml`) consistently uses Spring's `${VAR_NAME:default-value}` placeholder syntax. This means every secret-bearing property has a documented environment-variable override point, even when a fallback default is present for local development.

Known secret-bearing variables surfaced in shared configuration:

| Variable | Used By | Purpose |
| --- | --- | --- |
| `ENCRYPTION_PASSWORD` | `security.encryption.password` (all services via shared `application.yml`) | Symmetric encryption passphrase for the configured encryption mechanism. |
| `ENCRYPTION_SALT` | `security.encryption.salt` | Salt paired with the encryption passphrase. |
| `REDIS_CLUSTER_NODES` | `spring.data.redis.cluster.nodes` | Overrides the default in-cluster Redis node list. |
| `OPENFRAME_CLUSTER_ID` | `openframe.cluster-id` | Cluster identity used in delivery/presence bookkeeping. |
| `SPRING_CONFIG_URL` | `spring.config.import` in each service's `application.yml` (for example `openframe/services/openframe-api/src/main/resources/application.yml`) | Points each service at the shared `openframe-config` server. |
| `RELEASE_VERSION` | `management.endpoints.web.base-path` | Selects the management/actuator path version segment. |

> The MongoDB connection string in `configs/base/application.yml` embeds a literal username and password (`mongodb://openframe:password123456789@...`) as the YAML anchor default. As with the encryption password/salt above, this is a shared, non-secret default meant only for local/dev bootstrapping of this open-source tenant stack — any real deployment must override the Mongo credentials (and ideally the whole URI) through its own secret management rather than deploying with the committed default.

### Where Secrets Actually Live At Deploy Time

This repository's manifests do not themselves define a secrets backend (no Vault, SOPS, or sealed-secrets configuration is present in the indexed files). Deployment-time values are expected to be supplied as Kubernetes `Secret`/`ConfigMap` objects or equivalent environment injection consumed by the `${VAR:default}` placeholders above; the shared `application.yml` only documents the variable names and safe fallbacks. When deploying this stack, supply `ENCRYPTION_PASSWORD`, `ENCRYPTION_SALT`, the Mongo credentials, and any OAuth client secrets or RSA key material (consumed by `openframe-authorization-service-core`'s `KeyGeneratorProperties`, prefix `openframe.authz.key-generator`) through your cluster's secret mechanism rather than the repository's own files.

### Dependency And Renovate Boundaries

`renovate.json` intentionally limits automatic dependency bumps to:

- `com.openframe.oss:*` Maven artifacts (grouped as `openframe-libs`), explicitly excluding `com.openframe:openframe-parent` to avoid lookup errors.
- The `@flamingo-stack/openframe-frontend-core` npm package.
- The `fleet` and `meshcentral` Helm charts, each pinned from their own OCI registries (`ghcr.io/flamingo-stack/fleetmdm/helm-charts`, `ghcr.io/flamingo-stack/meshcentral/helm-charts`).
- Every dependency under `clients/openframe-client/**` (the Rust agent), grouped into one PR per update cycle.

Every other Maven, npm, and Helm dependency has automatic updates explicitly disabled via `matchPackageNames: ["!..."]` rules with `"enabled": false`. This means **security patches to anything outside those four groups require a manual, deliberate version bump** in `pom.xml` or the relevant `Chart.yaml` — they will not arrive automatically. Combined with the hand-maintained CVE-driven overrides already in `pom.xml` (see the vulnerability mitigation table above), this makes periodic manual dependency review a required part of this repository's security practice, not an optional one.

## Related Reading

For how these security components fit into the broader request/event flow, see [`../../reference/architecture/README.md`](../../reference/architecture/README.md) and [`../../reference/architecture/ecosystem.md`](../../reference/architecture/ecosystem.md). For local setup that exercises the authentication and gateway paths, see [`../setup/environment.md`](../setup/environment.md) and [`../setup/local-development.md`](../setup/local-development.md). For the testing infrastructure referenced above, see [`../testing/README.md`](../testing/README.md). For how to propose a change to any of the components described here, see [`../contributing/guidelines.md`](../contributing/guidelines.md).
