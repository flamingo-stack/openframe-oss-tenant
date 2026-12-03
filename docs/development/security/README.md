# Security

This document describes the security model of OpenFrame OSS Tenant: how services authenticate and authorize requests, how secrets and sensitive data are handled, how input is validated, the common vulnerability classes the platform guards against, and how security is enforced through code review and testing. It is written for engineers working inside `flamingo-stack/openframe-oss-tenant`, the deployable tenant service repository that assembles the OpenFrame Spring Boot applications, Kubernetes manifests, and tenant configuration.

> Most of the actual security *implementation* (JWT signing, OAuth flows, tenant isolation, password hashing) lives upstream in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) and is pinned here at version `7.0.11`. This repository is the composition and deployment layer: it wires those libraries together, supplies tenant configuration (`configs/base/`), and ships Kubernetes/Helm manifests (`manifests/`). Treat the library-side documents linked below as the source of truth for exact behavior; this document explains how that behavior shows up in this repository's configuration and deployment surface.

For how to report a vulnerability you find in this project, see the project-wide Security Policy (`SECURITY.md` at the repository root), which defines scope, disclosure timelines, and the `security@flamingo.run` contact. Do not open a public GitHub issue for a security report.

## Architecture Overview

OpenFrame OSS Tenant runs nine Spring Boot / Cargo services behind a single gateway. Security-relevant modules are pulled in as Maven dependencies from OpenFrame OSS Library:

| Concern | Library artifact | Runs in |
| --- | --- | --- |
| JWT encode/decode, RSA key conversion, access-denied hook | `openframe-security-core` | all services needing JWT |
| OAuth2 BFF endpoints, cookies, redirect safety | `openframe-security-oauth` | `openframe-gateway` |
| Tenant-aware OAuth2/OIDC authorization server | `openframe-authorization-service-core` | `openframe-authorization-server` |
| Gateway routing, OAuth2 resource-server security, API keys | `openframe-gateway-service-core` | `openframe-gateway` |
| Email-domain policy, validation primitives | `openframe-core` | API, authorization server |
| Tenant-aware MongoDB persistence | `openframe-data-mongo-common`, `-sync`, `-reactive` | all data-backed services |

```mermaid
flowchart LR
    Users["Users and API Clients"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> Client["OpenFrame Client"]
    Auth --> Mongo["MongoDB (openframe-authz data)"]
    Auth --> Redis["Redis (sessions)"]
    Api --> Mongo
    Api --> Redis
    Gateway --> JWK["Tenant RSA Keys / JWKS"]
```

This repository's gateway routes are declared in `configs/base/openframe-gateway.yml`: `/sas/**` to the authorization server, `/api-docs/**` to the external API, `/api/**` to the API service, `/clients/**` to the client service, and `/**` to the frontend. All north-south traffic therefore passes through the gateway before reaching a backend service.

The architecture, runtime flow, and module inventory are documented in detail in [OpenFrame OSS Tenant](../../reference/architecture/README.md), [Openframe Security Core](../../reference/architecture/openframe-security-core/openframe-security-core.md), [Openframe Security Oauth](../../reference/architecture/openframe-security-oauth/openframe-security-oauth.md), and [Openframe Authorization Service Core](../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md).

## Authentication And Authorization Patterns

### OAuth2 / OIDC At The Authorization Server

`openframe-authorization-server` (entry point `OpenFrameAuthorizationServerApplication`, source at `openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java`) hosts the tenant-aware OAuth2 authorization server supplied by `openframe-authorization-service-core`. Key patterns, as implemented upstream and consumed here:

- **Two ordered security filter chains.** The authorization-server chain (order 1) owns `/oauth2/**`, `/connect/**`, `/.well-known/**`, and related OIDC endpoints. The login chain (order 2) owns `/login`, registration, invitation, password reset, and tenant-discovery endpoints. Keeping these separate prevents a chain-wide customization meant for login from leaking into token-issuing endpoints, and vice versa.
- **Tenant resolution before security.** `TenantContextFilter` binds the tenant to the request before Spring Security evaluates it; `UnknownTenantFilter` converts an unresolved tenant into HTTP 404 rather than letting it fall through into generic authentication failures.
- **Password authentication** uses `BCryptPasswordEncoder` with a `DaoAuthenticationProvider` wrapped in throttling (`ThrottlingAuthenticationManager`, `LoginAttemptLimiter`) to resist credential-stuffing and brute-force attempts.
- **Tenant-scoped JWT signing.** Each tenant gets its own RSA key pair (`TenantKeyService`, `RsaAuthenticationKeyPairGenerator`). JWKS exposure explicitly refuses to serve a key set when no tenant is resolved — there is no "default tenant" key leak.
- **External identity providers** (Google, Microsoft, Apple) are registered per tenant via `DynamicClientRegistrationRepository`, which returns `null` rather than falling back to another tenant's registration when context is missing.
- **Custom OAuth2 grants** (native Apple exchange, signup-ticket grant) share the same token-minting tail as standard grants (`AbstractTokenMintingGrantProvider`), so custom flows get identical claims, audit, and persistence behavior as password or refresh-token flows.

> ⚠️ **Rule `OPENFRAM-002-12` (enforced on this repository):** Custom `AuthenticationProvider` implementations must **not** be registered as Spring `@Bean`s. Doing so replaces the global `AuthenticationManager`'s only provider and silently breaks all password logins with `ProviderNotFoundException`. Custom providers (including the Apple-native and signup-ticket grant providers) must be constructed inline inside the `SecurityFilterChain` bean and wired directly through the DSL, for example `tokenEndpoint(...).authenticationProvider(...)`. Apply this rule to any file matching `**/*Config.java`, `**/*SecurityConfig.java`, or `**/*AuthenticationProvider.java`.

### Tokens Issued To Access OpenFrame Services

JWT access tokens carry `tenant_id`, `userId`, `roles`, and an audit session claim (see [Openframe Authorization Service Core](../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md)). Downstream services validate these tokens as OAuth2 resource servers; `JwtSecurityConfig` (from `openframe-security-core`) builds the `JwtEncoder`/`JwtDecoder` beans from the tenant's RSA key material (see [Openframe Security Core](../../reference/architecture/openframe-security-core/openframe-security-core.md)).

Shared token lifetime configuration lives in `configs/base/application.yml`:

```yaml
security:
  oauth2:
    token:
      access:
        expiration-seconds: 3600  # access token lifetime
      refresh:
        expiration-seconds: 604800  # 1 week
        max-refresh-count: 10080    # max refreshes allowed in that week
```

Keep these values in sync with the client-side expectations described in [Auth Services](../../reference/architecture/openframe-client-core-java/auth-services/auth-services.md): access and refresh token claims (`iss`, `sub`, `machine_id`, `grant_type`, `roles`) are generated with these exact expiration windows by `AccessTokenGenerator`/`RefreshTokenGenerator`.

### Agent/Client Authentication

Client agents (Rust, `clients/openframe-client/src/main.rs`, which delegates everything to the `openframe_agent_lib` crate from OpenFrame OSS Library) authenticate with the gateway's `/clients/oauth/token` endpoint using OAuth2 client-credentials, then prefer refresh-token reauthentication, falling back to client-credentials when refresh fails. See [Agent Auth Service](../../reference/architecture/openframe-client-core/agent-auth-service/agent-auth-service.md) and [Auth Client](../../reference/architecture/openframe-client-core/auth-client/auth-client.md) for the exact flow and error-handling contract.

On the Java side, `MachineTokenGuard` (in `openframe-client-core`, see [Auth Services](../../reference/architecture/openframe-client-core-java/auth-services/auth-services.md)) refuses to issue tokens to machines with status `DELETED` or belonging to a tenant with status `BLOCKED`, when `openframe.client.token.reject-deleted-machines` is enabled. Deleted machines map to HTTP 410, blocked tenants to HTTP 403 — this distinction lets clients know which failures are terminal versus recoverable.

### Tenant Isolation

Every MongoDB document holding tenant-specific data must implement the `TenantScoped` marker interface so that `TenantAwareMongoTemplate` can enforce isolation at the repository layer:

> ⚠️ **Rule `OPENFRAM-002-6` (enforced on this repository, applies to `**/document/**/*.java`):** All MongoDB `@Document` classes that hold tenant-specific data must implement `TenantScoped`. A document that stores a `tenantId` field but does not implement this interface will bypass tenant-isolation checks.

The shared configuration in `configs/base/application.yml` turns tenant isolation on explicitly:

```yaml
openframe:
  tenant-isolation:
    enabled: true
  redis:
    tenant-id: default
```

The comment in that file explains why this flag is mandatory for OSS single-tenant deployments: library versions `>= 6.16` register beans (notifications, tickets, knowledge base) that constructor-require `@TenantAwareRepository` implementations. Those beans only exist when `TenantAwareSyncConfig` is active, which requires `tenant-isolation.enabled: true`. Turning this flag off causes every Java service to crash-loop at startup because the required beans are unsatisfiable — it is not an optional hardening toggle.

### OAuth BFF And Redirect Safety At The Gateway

`openframe-security-oauth` runs inside `openframe-gateway` and implements the browser-facing OAuth Backend-for-Frontend: `/oauth/login`, `/oauth/callback`, `/oauth/refresh`, `/oauth/logout`, native Apple exchange, and mobile signup handoffs. Two patterns are worth calling out for anyone extending this surface (full detail in [Openframe Security Oauth](../../reference/architecture/openframe-security-oauth/openframe-security-oauth.md)):

- **Exact-match redirect allow-listing.** `DefaultRedirectTargetResolver` only accepts safe relative paths, exact entries in `openframe.gateway.redirect.allowed-uris`, or same-origin absolute URLs reduced to a relative path. Everything else resolves to `/`. Localhost targets are accepted only when development tickets are explicitly enabled.
- **Refresh-failure vs. revocation distinction.** A rejected refresh token returns 401 **without** clearing cookies, to avoid destroying a session established by a concurrent, successful token rotation. Explicit logout is the only path that clears the session after revocation. Do not "fix" the refresh-failure path to clear cookies without understanding this race-safety property.

### Authorization Failure Observability

`openframe-security-core` exposes `AccessDeniedObserver`, a functional contract invoked on `AccessDeniedException`. Implement it per-service to route denied-access events into structured logging, metrics, or audit trails, rather than letting Spring Security's default handling swallow them silently.

## Data Encryption And Secure Storage

### Encryption At Rest For Application Secrets

`configs/base/application.yml` defines a shared symmetric-encryption key used by the OpenFrame services for encrypting sensitive values stored in the database (for example, SSO client secrets):

```yaml
security:
  encryption:
    password: ${ENCRYPTION_PASSWORD:kdCJxik7VWRlG5L8jKHBeJQK5unssi7u1uHOd01b75ilr8n}
    salt: ${ENCRYPTION_SALT:74f62c51327175b05abe1ad78030565c}
```

> The literal values shown above are the checked-in defaults in `configs/base/application.yml`. **Do not deploy OpenFrame to any environment reachable from the internet, or any shared/staging environment, with these default values.** Override `ENCRYPTION_PASSWORD` and `ENCRYPTION_SALT` with environment-specific secrets injected at deploy time (see the Secrets Management section below). Treat the defaults as development-only placeholders, not as a production-acceptable fallback.

### JWT Signing Keys

RSA key pairs for JWT signing are tenant-scoped and generated by `RsaAuthenticationKeyPairGenerator` (default: RSA, 2048-bit, `NativePRNGNonBlocking` secure random — see [Openframe Authorization Service Core](../../reference/architecture/openframe-authorization-service-core/openframe-authorization-service-core.md)). `KeyConfig` in `openframe-security-core` converts PEM-encoded public keys into `RSAPublicKey` objects for JWT verification ([Openframe Security Core](../../reference/architecture/openframe-security-core/openframe-security-core.md)). Never commit private key material to this repository; key material should be generated and stored by the authorization server's persistence layer, not checked into `configs/`.

### Datastore Connections

Datastore URIs in `configs/base/application.yml` currently embed credentials inline for local/dev convenience, for example:

```yaml
spring:
  mongodb:
    uri: &mongo-uri mongodb://openframe:password123456789@mongodb-0.mongodb.datasources.svc.cluster.local:27017/openframe?authSource=admin&...
```

This is the shared base configuration consumed across environments through Spring Cloud Config (`spring.config.import: "optional:configserver:..."` in each service's `application.yml`, e.g. `openframe/services/openframe-api/src/main/resources/application.yml`). For any non-local environment, override the MongoDB, Redis, Cassandra, and Pinot connection strings through the config server or environment variables rather than editing the checked-in base file, and rotate the embedded development credential before using this configuration outside a local sandbox.

### Transport Security

TLS termination for tenant deployments is handled at the ingress layer (`manifests/platform/ingress-nginx`). Internal service-to-service traffic travels over Kubernetes cluster networking (`*.svc.cluster.local` hostnames throughout `configs/base/*.yml`). Kubernetes workload hardening — required for every Deployment, Job, and init container in `manifests/` — is enforced by review rules described in the next section.

## Input Validation And Sanitization

### Shared Validation Primitives

The `openframe-core` library (`com.openframe.core.validation` and `com.openframe.core.validation.tool` packages) supplies reusable validators consumed across services — see [Validation](../../reference/architecture/openframe-core/validation.md):

- `ValidEmailValidator`: a Jakarta `ConstraintValidator` that rejects `null` and matches the complete input against a regex supplied by the `@ValidEmail` annotation. It intentionally does not hard-code an email pattern, letting each consumer choose its own policy.
- `ToolArgumentValueKind` / `ToolArgumentValuePatterns`: a portable predicate vocabulary (`HAS_TEXT`, `NOT_TRIM_EMPTY`, `NOT_TRIM_BLANK`, `PATTERN`) for validating RMM tool arguments without coupling to a specific tool SDK. Non-`String` candidates — including `null` — are rejected before any predicate runs.
- `ToolArgumentNormalizationPatterns`: generates regular expressions that accept case-insensitive, whitespace-padded variants of enum values and character classes, without mutating the original input. Useful when building a validation layer that must tolerate user-entered casing without silently accepting malformed input.

### API-Level DTO Validation

`openframe-api-lib` validates request DTOs before they reach service logic. For example, `CreateSoftwareBundleInput`/`UpdateSoftwareBundleInput` require machine IDs to match `^[A-Za-z0-9_-]+$` (rejecting anything that is not a subject-safe token), validate nested package inputs recursively, and require a nonblank bundle `id` for updates (see [Openframe Api Lib](../../reference/architecture/openframe-api-lib/openframe-api-lib.md)). `DeviceLogArgumentContract` bounds device-log queries: at most 50 distinct IDs per resource, at most five include/exclude terms of 256 UTF-16 code units each, and a time range no longer than 30 days — these limits exist specifically to prevent unbounded or resource-exhausting log queries.

### Domain-Existence And Extension Points

`DomainExistenceValidator` (in `openframe-api-service-core`, see [Api Domain Validation](../../reference/architecture/openframe-api-service-core/api-domain-validation/api-domain-validation.md)) is a Spring extension point for checking whether a domain already exists. The default implementation (`DefaultDomainExistenceValidator`) always returns `false` and is only active `@ConditionalOnMissingBean` — meaning the OSS build ships a permissive default, and any deployment requiring domain-uniqueness enforcement must register its own `DomainExistenceValidator` bean. Do not assume uniqueness is enforced unless you have verified a custom bean is present.

### Email-Domain Policy (Disposable Domain Filtering)

`openframe-core`'s email policy (see [Email Policy](../../reference/architecture/openframe-core/email-policy.md)) blocks disposable email domains at registration/invitation time. It is deliberately **fail-open**: a timeout, malformed response, or unreachable external disposable-domain checker returns `false` ("not disposable") rather than blocking the request. Configuration:

```yaml
openframe:
  email-domain-policy:
    enabled: true
    blocked-domains: []
    allowed-domains: []
    disposable-check:
      enabled: true
      url: https://open.kickbox.com/v1/disposable/
      timeout-ms: 1500
```

Keep `disposable-check.timeout-ms` short — this check runs inline in user-facing registration/invitation flows, and a slow or hanging external dependency should never block a legitimate signup.

## Common Security Vulnerabilities And Mitigations

| Vulnerability class | Where it is mitigated in this stack |
| --- | --- |
| Cross-tenant data leakage | `TenantScoped` marker interface + `TenantAwareMongoTemplate` (rule `OPENFRAM-002-6`); tenant-scoped JWT signing keys and JWKS; `UnknownTenantFilter` rejecting unresolved tenants |
| Open redirect | `DefaultRedirectTargetResolver`'s exact-match allow-list for every OAuth/signup/join-return redirect target |
| Credential stuffing / brute force | `ThrottlingAuthenticationManager` and `LoginAttemptLimiter` wrapping the password `DaoAuthenticationProvider` |
| Session fixation / cookie confusion across refreshes | Refresh-failure (401, cookies preserved) vs. logout (204, cookies cleared) distinction in the OAuth BFF |
| Authentication bypass via misconfigured provider beans | Rule `OPENFRAM-002-12`: custom `AuthenticationProvider`s must not be registered as Spring beans |
| Privilege escalation via container breakout | Kubernetes `securityContext`/`podSecurityContext` hardening rules (below) |
| Disposable/throwaway account abuse | Email-domain policy with blocklist + optional Kickbox-backed disposable-domain check |
| Unbounded/DoS-style queries | `DeviceLogArgumentContract` bounds on ID count, term count, term length, and date range |
| Leaking CI push credentials to untrusted PR code | Rule `REGISTRY-008-2`: `persist-credentials: false` on checkout steps in review/mine/sweep jobs |
| Regex/OAuth client ID collisions across tenants | OIDC decoder cache keyed on registration ID, client ID, JWKS URI, **and** issuer — preventing one tenant's Google/Microsoft client config from pinning a shared `google`/`microsoft` registration ID across tenants on the same pod |

### Kubernetes Workload Hardening (Enforced On Every Manifest)

Several active review rules on this repository require every Kubernetes workload under `manifests/**/*.yaml` (and Helm `values*.yaml`) to run with a locked-down security context. These rules fire on code review and are not optional style preferences:

> ⚠️ **Rules `OPENFRAM-005-4`, `OPENFRAM-005-18`, `OPENFRAM-006-8`, `OPENFRAM-009-7`, `OPENFRAM-009-9`, `OPENFRAM-009-12`:** Every Deployment, Job, StatefulSet, and init container must declare both a pod-level `podSecurityContext` and a container-level `securityContext`:
>
> - `runAsNonRoot: true` at both levels
> - explicit non-zero `runAsUser` / `runAsGroup` / `fsGroup` (the `openframe-saas-*` services use UID/GID `1001`; curl-based init containers and jobs use UID `100` / GID `101`)
> - `allowPrivilegeEscalation: false`
> - `capabilities.drop: [ALL]`
> - `privileged: false`
> - `readOnlyRootFilesystem: true`
> - `seccompProfile.type: RuntimeDefault`
>
> A workload missing any of these fields, or that sets `runAsNonRoot: false` or `privileged: true`, is a security violation and will be flagged in review.

When adding a new service to `manifests/tenant/values.yaml`, `manifests/platform/`, or `manifests/datasources/`, copy the `securityContext`/`podSecurityContext` block from an existing, already-hardened entry rather than writing one from scratch.

### GitOps Secret References

> ⚠️ **Rule `FLEETMDM-007` (applies to `it-and-security/**/*.yml`, `.yaml`):** Scripts, configuration profiles, policies, and reports must be declared as `path:` references relative to the YAML file's location — never inlined. Secrets must be referenced as environment-variable placeholders (for example `$DOGFOOD_TESTING_AND_QA_ENROLL_SECRET`), never as literal values in GitOps YAML.

## Security Testing And Code Review Guidelines

### Automated Review Rules

This repository has an active set of organization-wide and repository-specific review rules enforced on every change (summarized above and covering Kubernetes hardening, tenant isolation, authentication-provider wiring, GitOps secret handling, and CI credential hygiene). Before writing security-relevant code — anything touching `**/*SecurityConfig.java`, `**/*AuthenticationProvider.java`, `**/document/**/*.java`, or any file under `manifests/`, review the rules that apply to the files you are about to change. These rules are judged automatically on pull requests; violating them is treated as an error, not a suggestion.

### What To Test When Touching Security Code

- **Tenant isolation**: any new `@Document` class with per-tenant data must implement `TenantScoped`, and tests should verify a cross-tenant read/write is rejected, not merely that same-tenant access works.
- **Authentication flows**: `AuthServices`/`MachineTokenGuard`-style guards should be tested with the "no evidence" case (unknown machine, unknown tenant) explicitly allowed through, and the "positive evidence" case (deleted machine, blocked tenant) explicitly refused — see [Auth Services](../../reference/architecture/openframe-client-core-java/auth-services/auth-services.md) for the exact fail-open contract this platform relies on.
- **Redirect targets**: any new OAuth or signup-handoff endpoint that accepts a client-supplied redirect must be tested against an external, cross-origin, and localhost URL to confirm the allow-list rejects everything not explicitly configured.
- **Disposable-domain / external HTTP dependencies**: test the timeout and failure path explicitly — assert that an unreachable or slow external service does not block the parent user flow (fail-open, not fail-closed, for availability-sensitive external checks).
- **JWT claims**: if you add or rename a claim (`tenant_id`, `userId`, `roles`, `machine_id`, `grant_type`), update every consumer that reads it; these claims are relied on by downstream services for authorization decisions, not just display.

The shared Spring Boot test infrastructure for the API service lives in `openframe/services/openframe-api/src/test/java/com/openframe/api/`, including `TestAuthenticationManager` (a minimal `AuthenticationManager` that always throws `BadCredentialsException`, useful for asserting that unauthenticated paths are actually protected) and `TestConfig`/`TestConstants`/`TestUtils` for test wiring. The test profile `openframe/services/openframe-api/src/test/resources/application-test.yml` disables MongoDB, Redis, Cassandra, and Kafka auto-configuration and supplies a fixed `jwt.secret: test-secret-key` — use this profile as the baseline for new security-related unit tests in that service rather than standing up real infrastructure.

For general testing practices beyond security-specific concerns, see [Testing](../testing/README.md).

### Dependency And CVE Hygiene

The root `pom.xml` pins several transitive dependencies above the versions the Spring Boot 4.1 BOM would otherwise select, specifically to close HIGH/CRITICAL CVEs flagged by vulnerability scanning (Trivy): `jackson-bom` (3.1.7), `jackson-2-bom` (2.21.7), `tomcat` (11.0.26), `freemarker` (2.3.35), `plexus-utils` (3.6.2), `bcprov-lts8on` (2.73.13), `libthrift` (0.25.0), `async-http-client` (3.0.14), `lz4-java` (1.8.1), and the Kafka-side `at.yawk.lz4` fork (1.12.0) in place of the vulnerable `org.lz4` release that `kafka-clients` 4 would otherwise pull in. When bumping the Spring Boot parent version, re-check whether these overrides are still necessary — removing them without re-verifying CVE status can silently reintroduce a known vulnerability.

`renovate.json` at the repository root is scoped narrowly: it only auto-updates `com.openframe.oss:*` Maven artifacts (grouped as `openframe-libs`), the `@flamingo-stack/openframe-frontend-core` npm package, the FleetMDM and MeshCentral Helm charts, and the `openframe-client` Cargo dependencies. All other dependency updates are disabled by explicit `packageRules` entries. This means security patches to other dependencies (including the CVE-driven pins above) require a manual `pom.xml` change — they will not arrive automatically through Renovate.

## Environment Variables And Secrets Management

### How Configuration Flows

Each service's `src/main/resources/application.yml` (for example `openframe/services/openframe-api/src/main/resources/application.yml`) imports shared configuration from the Spring Cloud Config server:

```yaml
spring:
  application:
    name: openframe-api
  config:
    import: "optional:configserver:${SPRING_CONFIG_URL:http://openframe-config.microservices.svc.cluster.local:8888}"
```

`SPRING_CONFIG_URL` lets a deployment point each service at an environment-specific config server instead of the in-cluster default. The shared, cross-service configuration itself is defined in `configs/base/application.yml` and the per-service overlays (`configs/base/openframe-api.yml`, `configs/base/openframe-client.yml`, `configs/base/openframe-external-api.yml`, `configs/base/openframe-gateway.yml`, `configs/base/openframe-management.yml`, `configs/base/openframe-stream.yml`). This is served by the `openframe-config` service (`ConfigServerApplication`, `openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java`) and deployed through `manifests/platform/openframe-config`.

### Variables To Set Per Environment

| Variable | Used by | Purpose | Checked-in default |
| --- | --- | --- | --- |
| `ENCRYPTION_PASSWORD` | all services reading `configs/base/application.yml` | Symmetric key for encrypting sensitive stored values | development placeholder — override for any non-local deployment |
| `ENCRYPTION_SALT` | same | Salt for the above | development placeholder — override for any non-local deployment |
| `SPRING_CONFIG_URL` | every service's `application.yml` | Points the service at its config server | `http://openframe-config.microservices.svc.cluster.local:8888` |
| `OPENFRAME_CLUSTER_ID` | `configs/base/application.yml` (`openframe.cluster-id`) | Cluster identity used in multi-cluster deployments | `cluster-id` |
| `REDIS_CLUSTER_NODES` | `configs/base/application.yml` | Overrides the Redis cluster node list | the three in-cluster `redis-cluster-*` hostnames |
| `RELEASE_VERSION` | `configs/base/application.yml` (`management.endpoints.web.base-path`) | Versions the actuator base path | `v1` |
| `SPRING_CONFIG_URL` (logging) | `configs/base/application.yml` (`logging.config`) | Points at the shared Logback configuration served by `openframe-config` | the in-cluster config service URL |

Variables referenced with the `${VAR:default}` syntax in `configs/base/*.yml` always fall back to the checked-in default when unset. Treat every default value shown above as a development convenience, not a production secret — rotate `ENCRYPTION_PASSWORD`, `ENCRYPTION_SALT`, and the embedded MongoDB credential in `spring.mongodb.uri` before deploying outside a local or disposable environment.

### Secrets In Kubernetes

Datasource and service credentials for Helm-deployed components (MongoDB, Redis, Cassandra, Kafka, NATS, Pinot, MySQL for FleetMDM) should be supplied through Kubernetes Secrets referenced from the corresponding chart's `values.yaml` (for example `manifests/datasources/mongodb/values.yaml`, `manifests/datasources/mysql-fleetmdm/values.yaml`), not hard-coded inline. The `FLEETMDM-007` rule above encodes the same expectation for `it-and-security/**/*.yml` GitOps configuration: secrets are environment-variable placeholders, never literals.

### What Not To Commit

- Private RSA key material for JWT signing (generated per tenant at runtime by the authorization server, not stored in this repository).
- Production values for `ENCRYPTION_PASSWORD`, `ENCRYPTION_SALT`, or any datastore credential.
- OAuth client secrets for Google, Microsoft, or Apple SSO integrations (these belong in tenant-specific SSO configuration persisted by the authorization server, not in `configs/`).
- Any literal secret value inside `manifests/**/*.yaml` — use Kubernetes Secret references or environment-variable placeholders instead.

## Related Reading In This Repository

For the broader runtime architecture these security components plug into, see [OpenFrame OSS Tenant](../../reference/architecture/README.md) and the ecosystem summary in [OpenFrame OSS Tenant Ecosystem](../../reference/architecture/ecosystem.md). For environment setup before you can exercise any of the authentication flows locally, see [Environment Setup](../setup/environment.md) and [Local Development](../setup/local-development.md). For the contribution process, including how review rules are applied to pull requests, see [Contributing Guidelines](../contributing/guidelines.md).

[![Getting Started with OpenFrame - Organization Setup Basics](https://img.youtube.com/vi/-_56_qYvMWk/maxresdefault.jpg)](https://www.youtube.com/watch?v=-_56_qYvMWk)
