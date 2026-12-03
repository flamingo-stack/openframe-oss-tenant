# Openframe Gateway Service Core

## Overview

Openframe Gateway Service Core is the reusable reactive gateway layer for the OpenFrame Gateway service. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-gateway-service-core` version `7.0.11` and is assembled by the tenant service's `openframe-gateway` application.

The module combines Spring Cloud Gateway, Spring WebFlux, Reactor Netty, Spring Security, WebSocket proxying, tenant-aware upstream resolution, API-key protection, and audit and traffic instrumentation. Its most security-sensitive responsibility is mediating browser, agent, tool, and NATS-over-WebSocket traffic before forwarding it to internal services or integrated tools.

The running application is started by `GatewayApplication` in the tenant repository. Gateway routes are supplied by the service deployment configuration, while the reusable behavior described here comes from the OpenFrame OSS Library source files linked throughout this document.

## Responsibilities

The Openframe Gateway Service Core provides these capabilities:

- Reactive HTTP proxying and integration health checks for configured tools.
- WebSocket proxying for tool agents, tool APIs, MeshCentral sessions, and NATS clients.
- JWT authentication with per-issuer discovery, issuer allowlisting, revocation checks, and WebSocket-aware failure metrics.
- API-key authentication and tenant-scoped rate limiting for external API traffic.
- Client-version observation and optional minimum-version enforcement.
- MeshCentral control-channel and Fleet MDM endpoint allowlists.
- NATS subject, JetStream consumer, and credential validation at the WebSocket boundary.
- Relay lifecycle monitoring, device-removal disconnects, session cleanup, and remote-session limits.
- CORS, origin normalization, Netty socket tuning, WebClient timeouts, logging, and audit recording.

## Architecture Overview

```mermaid
flowchart LR
    Client["Browser, Agent, or API Client"] --> Security["Reactive Security and Gateway Filters"]
    Security --> Routing["HTTP and WebSocket Routing"]
    Routing --> OpenFrame["OpenFrame APIs and Services"]
    Routing --> Tools["Integrated Tool Upstreams"]
    Routing --> Nats["NATS WebSocket"]
    Security --> Data["MongoDB, Redis, and Tenant Context"]
    Routing --> Metrics["Audit and Gateway Metrics"]
    Tools --> Mesh["MeshCentral or Fleet MDM"]
```

The module is a library, not a standalone route manifest. The tenant service supplies the application entry point and deployment configuration; this module supplies the filters, controllers, security chains, resolvers, and WebSocket decorators that execute when those routes are matched.

## Request Processing Model

HTTP requests and WebSocket upgrades pass through several independent controls. Their exact ordering is determined by Spring filter order and route matching, but the logical sequence is:

```mermaid
flowchart TD
    Start["Incoming Request"] --> Origin["Normalize Unsafe Origin Header"]
    Origin --> Version["Record Client Version"]
    Version --> Upgrade["Apply Minimum Client Version Gate"]
    Upgrade --> Auth["Authenticate JWT or API Key"]
    Auth --> Tenant["Apply Tenant Context and Limits"]
    Tenant --> Route["Resolve Upstream and Forward"]
    Route --> Observe["Record Metrics and Audit"]
    Upgrade --> Reject["Return Upgrade Required"]
    Auth --> Unauthorized["Return Unauthorized"]
    Tenant --> Limited["Return Rate Limit Error"]
```

`OriginSanitizerFilter` removes an `Origin` header whose value is `null`, preventing that browser-origin spelling from affecting downstream CORS or proxy behavior. `ClientVersionMetricsFilter` observes every authenticated request and records the `X-OpenFrame-Client` identity, including clients that will later be rejected. `ClientUpgradeGateFilter` can reject old mobile bundles with HTTP 426 while exempting options requests, WebSocket upgrades, health and actuator paths, OAuth paths, and WebSocket paths.

## HTTP Gateway Surface

### Tool Integration Controller

`IntegrationController` exposes the following controller-level behaviors under `/tools`:

- `GET /tools/{toolId}/health` tests an integration connection.
- `POST /tools/{toolId}/test` tests the same integration path through an explicit test operation.
- `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `OPTIONS` requests under `/tools/{toolId}/**` are passed to the tool REST API.
- The equivalent `/tools/agent/{toolId}/**` paths proxy the agent-facing API plane.

The controller delegates connection checks to `IntegrationService` and general forwarding to `RestProxyService`. The route-specific resolver then selects the upstream for the integrated tool.

Source: [IntegrationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/controller/IntegrationController.java)

### Internal Authentication Probe

`InternalAuthProbeController` exposes `GET /internal/authz/probe` only when `openframe.gateway.internal.enable` is `true`. It returns an empty successful response and is intended for an upstream authentication or authorization component to probe the gateway.

Source: [InternalAuthProbeController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/controller/InternalAuthProbeController.java)

## Authentication and Authorization

### JWT Authentication

`GatewaySecurityConfig` enables reactive OAuth 2.0 resource-server security. JWT roles are read from the `roles` claim and receive the `ROLE_` prefix; scopes are read from `scope` and receive the `SCOPE_` prefix. The JWT subject is the principal name.

The default authorization policy distinguishes agent and administrator traffic:

- OpenFrame API paths require the `ADMIN` role.
- Tool-agent and client paths require the `AGENT` role.
- NATS WebSocket paths accept either `AGENT` or `ADMIN`.
- Chat and content paths accept either `AGENT` or `ADMIN`.
- General tool paths require `ADMIN`.
- Explicit registration, reinstall, uninstall, metrics, release-version, and token paths have targeted anonymous access.
- CORS, CSRF, HTTP Basic, and form login are disabled in the security chain because this is a reactive bearer-token gateway.

`JwtAuthConfig` creates a cached reactive authentication manager per accepted issuer. The gateway's own issuer uses a configured public key; other issuers use non-blocking issuer discovery and JWKS retrieval with bounded connection and response timeouts. Unknown issuers are rejected before cache or network access. Short-lived failure caching prevents an unavailable issuer from causing an outbound discovery request on every request.

`DefaultIssuerUrlProvider` is the self-hosted fallback. It constructs the single accepted issuer from `openframe.security.jwt.allowed-issuer-base` and `openframe.security.jwt.super-tenant-id` when no deployment-specific issuer provider is present.

### Token Revocation

When enabled, `TokenRevocationChecker` checks user, machine, and tenant state in reactive MongoDB repositories. It rejects inactive or deleted subjects, tokens issued before a subject's revocation timestamp, and tokens belonging to blocked or deleted tenants. Results are cached for the configured revocation cache TTL. Missing records and lookup failures are fail-open, so a temporary revocation-store outage does not invalidate every active request.

### WebSocket Authentication Visibility

`WsAwareAuthenticationEntryPoint` preserves the standard bearer-token 401 response while making rejected WebSocket upgrades observable. It classifies failures as missing, expired, or invalid tokens and records a low-cardinality gateway metric. It can extract a subject for correlation without treating that unverified value as authenticated identity.

### CORS and Origin Handling

`CorsConfig` binds the configured Spring Cloud Gateway CORS policy to all paths when CORS is enabled. `CorsDisableConfig` is selected when `openframe.gateway.disable-cors=true` and installs a permissive policy intended for same-domain SaaS deployment. The permissive mode allows credentials and all origins, methods, and headers, so it must be selected deliberately.

## API-Key Protected External API

`ApiKeyAuthenticationFilter` is a global filter for `/external-api/**`. It skips direct API documentation and Swagger resources, then:

1. Requires the `X-API-Key` header.
2. Validates the key through `ApiKeyValidationService`.
3. Checks the key's tenant-scoped rate limit through `RateLimitService`.
4. Adds `X-API-Key-Id` and `X-User-Id` context headers.
5. Removes the raw API key before forwarding.
6. Adds minute, hour, and day rate-limit headers when configured.
7. Records successful and failed requests.

Failures are written directly as reactive JSON responses because low-level WebFlux filters are outside controller-advice exception handling. Missing or invalid credentials return 401; exhausted limits return 429 with `Retry-After: 60`; unexpected filter failures return 500.

`ApiKeyStatsService` performs non-blocking atomic Redis counter updates with a configured TTL. Its statistics updates are deliberately best-effort and do not fail the request when Redis is unavailable.

## Upstream Resolution

### MeshCentral

`MeshCentralRoutingProperties` defines separate HTTP and WebSocket upstreams, credentials, and an optional path prefix. `MeshCentralUpstreamResolver` uses those configured endpoints for the `meshcentral-server` tool rather than performing a MongoDB lookup per request.

In tenant-routing mode, the resolver applies the trusted tenant namespace to the upstream URI and substitutes the tenant UUID in the configured path prefix. It avoids duplicating a prefix when a MeshCentral relay URL is already tenant-scoped. In single-tenant mode, configured host and path values are used verbatim.

### Fleet MDM

`FleetUpstreamResolver` handles the `fleetmdm-server` tool. When shared multi-tenancy is enabled and a plane-specific shared URL is configured, REST and WebSocket traffic route to the shared Fleet service. Otherwise, each plane falls back to the integrated tool's per-tenant URL.

`FleetEndpointAllowlist` adds defense-in-depth for the browser REST proxy in shared multi-tenancy mode. It matches the HTTP method and path after the Fleet tool prefix and blocks endpoints outside the configured allowlist. Agent traffic and non-Fleet tools are not filtered by this component.

## WebSocket Proxying

WebSocket sessions are represented by `SecuredWebSocket`, which carries the exchange, session, path, authenticated subject, and debug-path decision. `RelayDevice` carries the tenant and machine identity associated with a relay.

`ToolAgentWebSocketProxyUrlFilter` resolves the tool ID from the agent WebSocket path and uses the shared tool-upstream registry. `ToolApiWebSocketProxyUrlFilter` performs the equivalent API-plane resolution, removes the browser `Origin`, adds tool API-key headers, and adds MeshCentral control authentication where applicable. It also removes credential parameters from MeshCentral control-channel upstream URIs.

`ProxySessionCleanupWebSocketClient` wraps upstream connections to log connection state and close leaked sessions. After relay termination it waits for natural close signaling, then force-closes a still-open session after a short grace period. This avoids duplicate close-frame release while preventing abandoned upstream sessions.

`RelayAccessWatcher` periodically checks the associated machine. In tenant-routing mode it queries by tenant and machine ID. If the machine becomes frozen, the relay closes with a policy-violation reason indicating that the device was removed. Missing machines and repository failures keep the relay open until a later check, avoiding accidental disconnects during transient data failures.

`RemoteSessionCapProperties` supplies the maximum remote-session duration, defaulting to 14,400 seconds. `CloseReason` provides stable labels for JWT expiry and remote-session-cap closures.

## WebSocket Observability and MeshCentral Controls

`WebSocketLoggingProperties` controls debug-path selection, frame-payload logging, binary previews, and maximum logged payload size. `LoggingWebSocketSessionDecorator` taps both directions without advancing or releasing the underlying Netty buffer. Text frames are truncated by character count; binary frames can be rendered as bounded printable previews. Logging failures are isolated so diagnostics cannot disrupt the relay.

`MeshControlCommandProperties` identifies MeshCentral control paths while excluding byte-tunnel endpoints such as desktop, terminal, file-manager, and agent-transfer paths. Its rollout switches are:

- `enabled=false`: relay unchanged.
- `enabled=true` and `enforce=false`: log commands that would be rejected but continue relaying them.
- `enabled=true` and `enforce=true`: drop commands outside the allowlist.

The default allowed actions are `ping`, `pong`, `authcookie`, `msg`, `poweraction`, `wake`, and `urlargs`. `MeshControlFilteringWebSocketSessionDecorator` inspects both text and binary JSON frames, fails closed for malformed control frames when enforcement is active, and explicitly releases dropped buffers. Responses from MeshCentral are not filtered.

## NATS WebSocket Security

The NATS WebSocket path is treated as a protocol boundary rather than an opaque byte tunnel. `NatsControlLine` preserves the raw control line while exposing the operation, subject, reply subject, payload size, verb, and arguments. `NatsSubjectPattern` compiles tenant- or client-specific subject patterns. Its `*` matches exactly one literal subject token and `>` matches the remaining subject tokens, preventing clients from supplying their own wildcards to broaden access.

`NatsSubjectFilteringWebSocketSessionDecorator` copies incoming frames before asynchronous validation, assembles complete NATS commands, validates them in order, and relays only permitted bytes. When enforcement is active, refused commands produce NATS permission errors, protocol violations close the session, and undecidable checks are refused. When enforcement is disabled, the validator still reports decisions but preserves traffic. Once a session is intentionally switched to unfiltered mode, subsequent frames are relayed without inspection.

The validation chain is extensible through `NatsCommandValidator` and ordered rules:

- `ConnectCredentialsValidator` closes sessions whose CONNECT options include credentials.
- `SubscribeSubjectValidator` permits only subjects covered by the client's subscribe policy.
- `PublishSubjectValidator` checks publish subjects and reply-to subjects.
- `JetStreamConsumerCreateValidator` rejects ambiguous or durable consumers, checks delivery subjects, asks the stream authorizer, and remembers approved ephemeral consumers.
- `JetStreamConsumerAccessValidator` permits consumer operations only for consumers created by the same session.
- `SubjectPolicyConsumerAuthorizer` rejects unfiltered consumers and requires every filter subject to be subscribable by the client.
- `NatsSubjectPatternContributor` lets a product add subject patterns for a client kind without weakening the common pattern semantics.

```mermaid
sequenceDiagram
    participant Client as "NATS WebSocket Client"
    participant Filter as "NATS Session Filter"
    participant Validator as "Ordered Validators"
    participant Nats as "NATS Server"
    Client->>Filter: "WebSocket frame"
    Filter->>Filter: "Assemble complete command"
    Filter->>Validator: "Validate command and session context"
    alt allowed
        Validator-->>Filter: "Allowed"
        Filter->>Nats: "Original command bytes"
    else refused
        Validator-->>Filter: "Refused"
        Filter-->>Client: "NATS permission error"
    else protocol violation
        Validator-->>Filter: "Close session"
        Filter-->>Client: "Policy-violation close"
    end
```

## Client Upgrade and Traffic Metrics

`ClientVersionMetricsFilter` records request volume by client kind, shell version, and bundle version. A bounded 24-hour cache prevents duplicate "Client seen" logs for the same tenant, user, and build while preserving aggregate counters.

`ClientUpgradeGateFilter` uses the same client identity to compare mobile bundle versions with the configured minimum. When a client is below the minimum, it returns a structured 426 response containing the required version and store URL. WebSocket upgrades are exempt so that their dedicated authentication and compatibility behavior remains in control.

## Audit and Tenant Context

`ReactiveAuditRecorder` derives an audit caller from the current JWT, API-key headers, or system fallback. It resolves the served tenant from trusted tenant-routing headers when multi-tenant routing is enabled and otherwise uses the deployment's served tenant. It supports normal and once-per-window writes through the reactive audit writer.

Tenant-sensitive operations consistently use the tenant context supplied by the gateway. This includes API-key rate-limit keys, machine relay lookups, MeshCentral URI rewriting, Fleet shared routing, audit attribution, and NATS client policy construction.

## Transport Configuration

`NettySocketConfig` configures the Reactor Netty server, gateway HTTP client, and WebSocket client with `SO_LINGER=0` and `TCP_NODELAY=true`. These settings favor prompt connection teardown and low-latency frame handling.

`WebClientConfig` provides a shared `WebClient.Builder` with a 30-second connect timeout, response timeout, read timeout, and write timeout. It also installs the OpenFrame Jackson compatibility codec configuration. These bounds prevent an upstream integration from occupying a reactive connection indefinitely.

## Configuration Areas

The principal configuration namespaces exposed by this module include:

- `openframe.gateway.internal` for the internal authorization probe.
- `openframe.gateway.tenant-routing` for tenant-aware routing behavior.
- `openframe.gateway.websocket.logging` for WebSocket diagnostics.
- `openframe.tools.meshcentral` for MeshCentral REST and WebSocket upstreams.
- `openframe.tools.meshcentral.ws.control` for MeshCentral control-channel filtering.
- `openframe.fleet.multi-tenancy` for shared Fleet routing and endpoint allowlisting.
- `openframe.remote-access-approval.session` for remote-session duration limits.
- `openframe.gateway.token-revocation` for revocation checks and cache behavior.
- `openframe.gateway.disable-cors` and `spring.cloud.gateway.globalcors` for CORS behavior.
- `openframe.security.jwt` for issuer, discovery, and authentication-manager caching.
- `openframe.api-key-stats.redis-ttl` for API-key statistics retention.

Configuration should be reviewed together with the tenant deployment files that instantiate the Gateway service. This module supplies the behavior and property bindings; deployment values determine the actual upstream addresses, route definitions, credentials, and enabled security controls.

## Failure and Security Considerations

- Do not enable permissive CORS as a substitute for a correctly scoped cross-origin policy.
- Treat MeshCentral control filtering and Fleet endpoint allowlisting as defense-in-depth controls around privileged upstream credentials.
- Roll out MeshCentral filtering in observe mode before enforcement so legitimate frontend actions and tunnel paths are visible.
- Keep WebSocket payload logging disabled or tightly scoped in production because binary tool traffic can be high volume and may contain sensitive data.
- Preserve the distinction between authentication failure, peer-closed relay teardown, and upstream connection failure when diagnosing WebSocket sessions.
- Keep NATS validation ordered and fail closed for malformed or ambiguous commands when enforcement is active.
- Tenant headers used for routing and rate limiting must be injected by trusted upstream enforcement; clients must not be allowed to choose them directly.
- Revocation lookup failures are intentionally fail-open, so deployments requiring stronger guarantees should monitor the revocation metrics and repository health.

## Source and Version

The documented implementation is from OpenFrame OSS Library commit `7a569d782b661df3a80986fb78063b66ec1c244b`, consumed by this repository as `com.openframe.oss:openframe-gateway-service-core` version `7.0.11`.

Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

Runtime entry point: `openframe-gateway` service in [Openframe OSS Tenant](https://github.com/flamingo-stack/openframe-oss-tenant)
