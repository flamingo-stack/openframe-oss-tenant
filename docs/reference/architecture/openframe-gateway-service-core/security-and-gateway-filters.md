# Security And Gateway Filters

## Overview

The Security And Gateway Filters module is the gateway's reactive request-protection and client-observability layer. It is implemented in the OpenFrame OSS Library's `openframe-gateway-service-core` artifact, version `7.0.11`, and runs in this repository's `openframe-gateway` service.

The module combines four responsibilities:

- Configuring Spring WebFlux security and route authorization.
- Resolving and validating JWTs for the gateway's own issuer and accepted tenant issuers.
- Authenticating external API requests with API keys and enforcing rate limits.
- Measuring client versions and rejecting mobile clients whose bundle version is below policy.

The implementation is reactive throughout. Authentication, issuer discovery, key retrieval, gateway filtering, and response generation use Reactor and WebFlux APIs so request processing does not block Netty event-loop threads.

## Source Components

All components described here come from the following library source files:

- [`GatewaySecurityConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/security/GatewaySecurityConfig.java)
- [`JwtAuthConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/security/JwtAuthConfig.java)
- [`ApiKeyAuthenticationFilter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/filter/ApiKeyAuthenticationFilter.java)
- [`ClientUpgradeGateFilter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/filter/ClientUpgradeGateFilter.java)
- [`ClientVersionMetricsFilter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/filter/ClientVersionMetricsFilter.java)

The tenant repository consumes the library at version `7.0.11`; the source links above identify the library implementation rather than duplicating it in the tenant repository.

## Architectural Role

The gateway receives browser, native-client, agent, WebSocket, and external API traffic. Global gateway filters perform request-wide checks, while the Spring Security filter chains apply authentication and authorization rules. JWT issuer resolution supplies the authentication manager used by the main security chain.

```mermaid
flowchart LR
    Client["Client Request"] --> Metrics["Client Version Metrics Filter"]
    Metrics --> Upgrade["Client Upgrade Gate Filter"]
    Upgrade --> Gateway["Spring Cloud Gateway"]
    Gateway --> ApiKey["API Key Authentication Filter"]
    Gateway --> Security["Spring WebFlux Security"]
    Security --> Jwt["JWT Issuer Resolver"]
    Jwt --> Issuer["Issuer Managers Cache"]
    Issuer --> Services["Gateway Routes and Upstream Services"]
    ApiKey --> Services
```

The exact route-specific behavior depends on the gateway's route configuration, but this module establishes the security and filter behavior applied before an upstream service receives a request.

## Filter Ordering

The three `GlobalFilter` implementations deliberately use negative orders:

| Order | Component | Primary Responsibility |
| ---: | --- | --- |
| `-210` | `ClientVersionMetricsFilter` | Count and identify client builds before any upgrade rejection. |
| `-200` | `ClientUpgradeGateFilter` | Enforce the configured minimum mobile bundle version. |
| `-100` | `ApiKeyAuthenticationFilter` | Authenticate `/external-api/` requests and enforce API-key rate limits. |

The metrics filter runs before the upgrade gate so rejected clients are still visible in rollout measurements. The API-key filter is independent of the client-version policy and only acts on external API paths or documented Swagger paths.

```mermaid
flowchart TD
    Start["Request enters gateway"] --> M["Order -210: Record client metrics"]
    M --> U["Order -200: Check client upgrade policy"]
    U --> K["Order -100: Authenticate external API key when applicable"]
    K --> S["Spring Security authentication and authorization"]
    S --> R["Route to upstream service"]
```

## Spring Security Configuration

### Security Filter Chains

`GatewaySecurityConfig` is enabled only for a reactive web application. It disables CSRF, CORS, HTTP Basic, and form login because the gateway exposes reactive API and gateway routes rather than browser form authentication.

It defines two security chains:

1. **Authentication-skip chain**: created only when `openframe.gateway.security.auth-skip-paths` is configured. It has highest precedence, matches the configured paths, disables the same stateful web mechanisms, and permits every exchange. This is intended for paths already authenticated by an upstream proxy.
2. **Main chain**: validates bearer tokens through the configured reactive issuer resolver, installs the WebSocket-aware authentication entry point, adds the authorization-header filter before authentication, and applies route authorization rules.

The main chain also permits all `OPTIONS` requests and explicitly permits registration, reinstall, uninstall, release-version, metrics, and OAuth token paths under the clients prefix. The final catch-all permits paths not covered by a more restrictive matcher, so route order is significant.

### Authorization Matrix

The configured role names are `ADMIN` and `AGENT`. JWT roles become authorities with the `ROLE_` prefix, allowing Spring Security's `hasRole` matchers to enforce them.

| Request Pattern | Required Access |
| --- | --- |
 | `OPTIONS /**` | Public |
 | Client metrics, agent registration, reinstall, uninstall, release version, and OAuth token paths | Public |
 | `/api/**` | `ADMIN` |
 | `/tools/agent/**` and WebSocket tool-agent paths | `AGENT` |
 | NATS WebSocket and NATS API WebSocket paths | `AGENT` or `ADMIN` |
 | Chat and content paths | `AGENT` or `ADMIN` |
 | `/clients/**` | `AGENT` |
 | `/tools/**` and WebSocket tools | `ADMIN` |
 | Other paths | Public by the final catch-all rule |

The concrete prefix values are supplied by the gateway's path constants and WebSocket configuration. This keeps the authorization rules aligned with the routes defined elsewhere in the gateway service.

### JWT Authority Conversion

The reactive JWT converter reads two claims:

- `roles`, converted to `ROLE_<value>` authorities.
- `scope`, converted to `SCOPE_<value>` authorities.

Both authority streams are concatenated. The JWT subject claim, `sub`, is used as the principal name. This principal is also consumed by client-version metrics to attribute a seen client build to an authenticated user or device identity.

The configuration exposes a BCrypt `PasswordEncoder` for components that need password hashing, although bearer-token authentication is the main request authentication mechanism described by this module.

## JWT Issuer Authentication

`JwtAuthConfig` creates a cached, per-issuer `ReactiveAuthenticationManager` through Caffeine and Spring Security's reactive JWT support.

### Issuer Resolution

The resolver rejects an issuer before cache access or network access when the issuer is neither the gateway's configured issuer nor accepted by `IssuerUrlProvider`. Accepted issuers follow one of two paths:

- **Gateway issuer**: the configured public key is loaded locally, and the decoder validates the token against that key and the configured issuer.
- **Accepted external issuer**: issuer-location discovery and JWKS retrieval are performed through a bounded, non-blocking `WebClient`.

External issuers are checked by a strict issuer validator in addition to Spring's default JWT validators. A `RevokedKeyValidator` and a post-authentication `TokenRevocationChecker` ensure that a correctly signed token can still be rejected when its key, user, or device has been revoked.

```mermaid
flowchart TD
    Token["Bearer JWT"] --> Resolver["Reactive issuer resolver"]
    Resolver --> Trusted{{"Issuer accepted?"}}
    Trusted -->|"No"| Reject["Reject as invalid issuer"]
    Trusted -->|"Yes"| Cache["Issuer manager cache"]
    Cache --> Local{{"Gateway issuer?"}}
    Local -->|"Yes"| LocalDecoder["Local public-key decoder"]
    Local -->|"No"| Discovery["Bounded issuer discovery and JWKS"]
    LocalDecoder --> Validate["JWT validation and authority conversion"]
    Discovery --> Validate
    Validate --> Revoked["Revocation checks"]
    Revoked --> Authenticated["Authenticated exchange"]
```

### Caching And Failure Handling

The issuer-manager cache is configured with maximum size, expiration, and refresh durations from the `openframe.security.jwt.cache.*` settings. The cache loader creates decoder and manager objects; discovery remains lazy and reactive until the first token decode.

Discovery uses configurable connection and response timeouts. If an issuer is unreachable, the resolver records it in a separate short-lived Caffeine cache. Subsequent requests fail quickly during the failure TTL instead of repeatedly initiating outbound discovery calls. This protects the event loop and prevents an unavailable issuer from causing an outbound request on every gateway request.

## API Key Authentication And Rate Limiting

`ApiKeyAuthenticationFilter` is a global filter for `/external-api/` requests. It runs as follows:

1. Skip direct API documentation paths: `/api-docs`, `/swagger-ui`, `/swagger-ui.html`, and `/webjars`.
2. Skip paths outside `/external-api/`.
3. Require a nonblank `X-API-Key` header.
4. Validate the key through `ApiKeyValidationService`.
5. Check the key's rate limit through `RateLimitService`.
6. Add rate-limit response headers when enabled.
7. Replace the sensitive incoming key with trusted context headers and continue routing.
8. Record successful or failed request statistics.

On a valid key, the filter forwards `X-API-Key-Id` and `X-User-Id`, then removes `X-API-Key` before the request reaches the external API. In tenant-routing mode, the trusted tenant context is read from `X-Tenant-Id` and used to scope validation statistics and rate-limit keys. In single-tenant mode, no tenant header is read and the pod-wide tenant context applies.

### API Key Outcomes

| Condition | Response |
| --- | --- |
 | Missing or invalid key | `401 UNAUTHORIZED` with a JSON error body |
 | Rate limit exceeded | `429 TOO_MANY_REQUESTS`, `Retry-After: 60`, and current rate-limit headers |
 | Unexpected filter failure | `500 INTERNAL_SERVER_ERROR` with a JSON error body |
 | Valid key | Request continues with user context headers |

Rate-limit headers can expose minute, hour, and day limits and remaining counts. Remaining values are clamped at zero. Responses are written directly by the filter because low-level WebFlux filters do not pass through controller advice in the same way as controller exceptions.

```mermaid
sequenceDiagram
    participant Caller as External API Caller
    participant Filter as API Key Filter
    participant Key as API Key Validation
    participant Limit as Rate Limit Service
    participant Upstream as External API
    Caller->>Filter: Request with X-API-Key
    Filter->>Key: Validate key and tenant scope
    Key-->>Filter: Valid key or failure
    alt Invalid or missing key
        Filter-->>Caller: 401 JSON error
    else Valid key
        Filter->>Limit: Check key limit
        alt Limit exceeded
            Limit-->>Filter: Denied with status
            Filter-->>Caller: 429 with Retry-After
        else Allowed
            Limit-->>Filter: Allowed with counters
            Filter->>Upstream: Forward user context, remove raw key
            Upstream-->>Caller: Upstream response
        end
    end
```

## Client Upgrade Enforcement

`ClientUpgradeGateFilter` enforces `MobileVersionPolicyProperties` when the policy is enabled. It reads the `X-OpenFrame-Client` header and parses it into a `ClientIdentity` containing client kind, shell version, and bundle version.

The gate does not block:

- `OPTIONS` requests.
- WebSocket upgrade requests.
- Paths beginning with `/oauth/`, `/actuator`, `/health`, or `/ws/`.

For mobile clients, only the bundle version is compared with the configured minimum. This is intentional because the shell version may be `-` while the native bridge is still responding. A client below the minimum receives `426 UPGRADE_REQUIRED` with a JSON `ClientUpgradeRequiredResponse`, including the required bundle version and the store URL selected for the client kind.

Missing-header behavior is configurable. When `enforce-missing-header` is enabled, a missing header is rejected as an unknown client. Otherwise, the request continues and is still observable through the metrics filter.

## Client Version Metrics

`ClientVersionMetricsFilter` records client build adoption independently of whether the upgrade policy is enabled. It runs before the upgrade gate and therefore counts clients that are subsequently rejected.

For requests with `X-OpenFrame-Client`, it records:

- Client kind.
- Shell version.
- Bundle version.
- Gateway traffic counters.

For requests without the header, it checks the `Origin` header. Known native-shell origins are represented as `legacy-<kind>` with unknown versions. Other headerless requests are counted as `none` with unknown versions.

The filter records an authenticated principal only when a reactive security context contains an authenticated `Authentication`. It logs a `Client seen` event once per tenant, principal, client kind, shell version, and bundle version during a 24-hour period. The local Caffeine cache is bounded to 100,000 entries. A metrics failure is caught and logged so observability cannot fail the request.

## End-To-End Request Processing

```mermaid
flowchart TD
    Request["Incoming request"] --> Observe["Record client build and authenticated principal"]
    Observe --> Exempt{{"Upgrade exemption?"}}
    Exempt -->|"Yes"| Security["Spring Security chain"]
    Exempt -->|"No"| Header["Read client identity"]
    Header --> Policy{{"Mobile bundle below minimum?"}}
    Policy -->|"Yes"| Upgrade["Return 426 upgrade required"]
    Policy -->|"No"| Security
    Security --> External{{"External API path?"}}
    External -->|"Yes"| ApiKeyCheck["Validate API key and rate limit"]
    External -->|"No"| Authorization["Apply JWT authorization rules"]
    ApiKeyCheck --> Allowed{{"Allowed?"}}
    Allowed -->|"No"| ApiError["Return 401, 429, or 500"]
    Allowed -->|"Yes"| Authorization
    Authorization --> Route["Forward to configured upstream"]
```

The diagram describes the responsibilities represented by the supplied components. Actual framework filter invocation can vary by Spring Cloud Gateway and Spring Security integration, but the explicit `Ordered` values preserve the intended relative order among the three global filters.

## Configuration Surface

The supplied components read or depend on the following configuration categories:

| Configuration Area | Used By | Purpose |
| --- | --- | --- |
 | `openframe.gateway.security.auth-skip-paths` | `GatewaySecurityConfig` | Optional paths authenticated by an upstream proxy. |
 | `openframe.security.jwt.cache.*` | `JwtAuthConfig` | Issuer-manager cache size, expiration, and refresh behavior. |
 | `openframe.security.jwt.discovery.*` | `JwtAuthConfig` | Discovery connection timeout, response timeout, and failure TTL. |
 | Gateway issuer and public-key settings | `JwtAuthConfig` | Local issuer validation and public-key decoding. |
 | Accepted tenant issuer policy | `JwtAuthConfig` | Restricts external issuer discovery and token issuers. |
 | `openframe.gateway.tenant-routing.enabled` | `ApiKeyAuthenticationFilter` | Enables trusted tenant-scoped API-key operations. |
 | Rate-limit properties | `ApiKeyAuthenticationFilter` | Enables and controls rate-limit response headers. |
 | Mobile version policy | `ClientUpgradeGateFilter` | Enables enforcement, minimum bundle version, missing-header policy, and store URLs. |

## Security And Operational Considerations

- Keep issuer acceptance restrictive. An issuer that is not accepted by `IssuerUrlProvider` is rejected before discovery and cache access.
- Preserve discovery timeouts and failure caching. Removing either can turn an unavailable identity provider into repeated network pressure.
- Do not forward the raw `X-API-Key` header. The API-key filter deliberately removes it and forwards only the derived context headers.
- Treat `X-Tenant-Id` as trusted only when tenant-context enforcement guarantees it. The filter reads it only when tenant routing is enabled.
- Keep the final authorization catch-all in context when adding new matchers. A new protected path must appear before the permissive `/**` rule.
- Do not make client metrics a request prerequisite. The implementation intentionally isolates metric failures from request processing.
- Preserve WebSocket exemptions and the WebSocket-aware authentication entry point. WebSocket handshakes have different failure and observability characteristics from ordinary HTTP requests.

## Summary

The Security And Gateway Filters module is the gateway's first line of request policy enforcement. It combines ordered client telemetry, mobile upgrade control, API-key authentication, tenant-aware rate limiting, reactive JWT validation, issuer discovery, role-based authorization, and token revocation checks. Its most important design constraints are non-blocking identity operations, explicit issuer trust, deliberate filter ordering, and direct reactive error responses for failures that occur below controller handling.
