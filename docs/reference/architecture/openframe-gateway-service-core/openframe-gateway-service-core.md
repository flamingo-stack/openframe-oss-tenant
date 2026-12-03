# Openframe Gateway Service Core

Openframe Gateway Service Core is the reusable gateway layer for the OpenFrame Gateway application. It is supplied by the OpenFrame OSS Library as `com.openframe.oss:openframe-gateway-service-core:7.0.11` and is assembled by the tenant service's `openframe-gateway` application. The application entry point is `GatewayApplication` in the tenant repository; the gateway behavior described here comes from the library artifact.

The module combines Spring Cloud Gateway routing, reactive HTTP and WebSocket proxying, tenant-aware upstream resolution, OAuth2/JWT security, API-key protection for external APIs, client-version controls, audit recording, and protocol-level authorization for NATS-over-WebSocket and MeshCentral control traffic.

## Module Role

At runtime, the gateway is the boundary between authenticated OpenFrame users or agents and internal services and integrated tools. It performs policy decisions before forwarding traffic, then preserves the reactive, streaming nature of HTTP and WebSocket sessions.

The tenant repository pins the gateway core and its related libraries at version `7.0.11`. The deployed gateway image is `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-gateway:latest`, as configured by the repository's tenant manifests.

```mermaid
flowchart LR
    Client["Browser, Agent, or API Client"] --> Gateway["Openframe Gateway"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> ClientSvc["OpenFrame Client"]
    Gateway --> External["External API"]
    Gateway --> Tools["Integrated Tools"]
    Gateway --> Nats["NATS over WebSocket"]
    Gateway --> Mesh["MeshCentral WebSocket"]
    Gateway --> Data["MongoDB, Redis, and tenant context"]
```

## Architectural Layers

### Reactive Gateway Foundation

`NettySocketConfig` customizes the Reactor Netty server, gateway HTTP client, and WebSocket client. It disables lingering sockets and enables `TCP_NODELAY`, which reduces teardown delays and buffering for proxied connections. `WebClientConfig` supplies a shared `WebClient.Builder` with a 30-second connection, response, read, and write timeout and the library's Jackson codec compatibility.

Source: [NettySocketConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/NettySocketConfig.java), [WebClientConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/WebClientConfig.java)

### HTTP Proxy and Integration Surface

`IntegrationController` exposes the `/tools` integration surface:

- `GET /tools/{toolId}/health` checks an integration connection.
- `POST /tools/{toolId}/test` performs an integration test.
- `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `OPTIONS` requests under `/tools/{toolId}/**` are sent through the tool API proxy.
- The corresponding `/tools/agent/{toolId}/**` routes use the agent proxy path.

The controller delegates routing and request forwarding to `IntegrationService` and `RestProxyService`. Tool-specific upstream resolvers select MeshCentral or Fleet MDM behavior, while the default resolver can use the integrated-tool record.

`FleetUpstreamResolver` supports shared Fleet MDM routing when multi-tenancy is enabled and the relevant API or WebSocket endpoint is configured. Otherwise, it delegates to the default per-tool resolver. `FleetEndpointAllowlist` adds defense-in-depth for the Fleet browser proxy by restricting configured method and path combinations when shared multi-tenancy is active.

Source: [IntegrationController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/controller/IntegrationController.java), [FleetUpstreamResolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/fleet/FleetUpstreamResolver.java), [FleetEndpointAllowlist](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/service/FleetEndpointAllowlist.java)

### MeshCentral Upstream Routing

`MeshCentralRoutingProperties` defines separate HTTP and WebSocket upstreams, credentials, ports, and an optional path prefix. `MeshCentralUpstreamResolver` resolves both planes without a database lookup on every request. In tenant-routing mode it applies the tenant namespace to the host and substitutes the tenant UUID in the path prefix. It also avoids adding a prefix twice when MeshCentral already embeds the domain in a relay URL.

The gateway's MeshCentral WebSocket filters distinguish the command channel from binary tunnels. `MeshControlCommandProperties` normalizes paths, excludes tunnel endpoints such as `meshrelay.ashx` and `agent.ashx`, and allowlists the product's control actions. `ToolApiWebSocketProxyUrlFilter` removes the browser `Origin`, adds tool API-key headers, and adds MeshCentral control authentication only for the control path. `ToolAgentWebSocketProxyUrlFilter` resolves the agent tool identifier from the agent WebSocket path.

Source: [MeshCentralRoutingProperties](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/meshcentral/MeshCentralRoutingProperties.java), [MeshCentralUpstreamResolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/meshcentral/MeshCentralUpstreamResolver.java), [ToolApiWebSocketProxyUrlFilter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/ToolApiWebSocketProxyUrlFilter.java), [ToolAgentWebSocketProxyUrlFilter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/ToolAgentWebSocketProxyUrlFilter.java)

## WebSocket Session Lifecycle

The WebSocket layer is built from decorators around Spring's `WebSocketSession`. `SecuredWebSocket` carries the exchange, session, path, authenticated subject, and debug-path state. `ProxySessionCleanupWebSocketClient` wraps the upstream client, records connection outcomes, and force-closes a leaked upstream session after a two-second grace period, with a five-second close timeout. `RelayAccessWatcher` periodically checks the machine in the tenant-aware reactive repository and closes a relay with a policy-violation status when the device becomes frozen or removed. `RemoteSessionCapProperties` supplies the maximum remote-session duration, defaulting to 14,400 seconds.

`CloseReason` standardizes session termination labels for JWT expiry and remote-session caps. `WebSocketLoggingProperties` controls debug paths, frame logging, binary previews, and payload truncation. `LoggingWebSocketSessionDecorator` observes both directions without consuming or releasing the underlying Netty buffer, so diagnostics cannot corrupt the relayed frame.

```mermaid
sequenceDiagram
    participant User as "Client"
    participant Gateway as "Gateway WebSocket"
    participant Tool as "Integrated Tool"
    participant Repo as "Machine Repository"
    User->>Gateway: WebSocket upgrade
    Gateway->>Gateway: Authenticate JWT and resolve upstream
    Gateway->>Tool: Open upstream WebSocket
    Tool-->>Gateway: Accept connection
    Gateway-->>User: Start bidirectional relay
    Gateway->>Repo: Recheck device access every five minutes
    Repo-->>Gateway: Device frozen or removed
    Gateway-->>User: Close with policy violation
    Gateway-->>Tool: Close leaked upstream session if needed
```

## NATS-over-WebSocket Authorization

The NATS session decorator captures each incoming frame because Reactor Netty releases the original buffer as soon as the frame is delivered. It assembles frames into protocol commands, validates them serially, and forwards only the original bytes of allowed commands. Responses from NATS remain untouched, except that refused commands can produce a NATS permission error for the client.

The validation chain is intentionally layered:

1. `ConnectCredentialsValidator` closes sessions that attempt to provide credentials through the gateway.
2. `SubscribeSubjectValidator` checks `SUB` subjects against the caller's subscription policy.
3. `PublishSubjectValidator` checks publish subjects and reply subjects.
4. `JetStreamConsumerCreateValidator` rejects ambiguous or durable consumers, validates delivery subjects and stream filters, and records approved ephemeral consumers in the session registry.
5. `JetStreamConsumerAccessValidator` limits consumer inspection, deletion, and message pulls to consumers created by the same session.
6. `SubjectPolicyConsumerAuthorizer` denies unfiltered consumers and requires every filter subject to be subscribable by the caller.

`NatsSubjectPattern` implements the restricted `{id}`, `*`, and `>` pattern language. A single-token `*` matches one literal token and never a wildcard supplied by the client; `>` covers the remaining subject tokens. `NatsControlLine` preserves the raw control line and exposes subjects, reply subjects, verbs, and payload presence to validators. `NatsSubjectPatternContributor` allows an application to add product-specific subjects without replacing the OSS defaults.

```mermaid
flowchart TD
    Frame["Inbound NATS WebSocket frame"] --> Capture["Copy frame bytes"]
    Capture --> Assemble["Assemble NATS command"]
    Assemble --> Validate["Run ordered validators"]
    Validate --> Allowed{{"Allowed?"}}
    Allowed -->|"yes"| Relay["Relay original bytes"]
    Allowed -->|"no, observe"| Observe["Report and relay unchanged"]
    Allowed -->|"no, enforce"| Refuse["Permission error or close session"]
    Relay --> Upstream["NATS upstream"]
    Observe --> Upstream
```

## Security and Authentication

`GatewaySecurityConfig` enables reactive WebFlux security, disables CSRF, CORS handling inside Spring Security, HTTP Basic, and form login, then configures OAuth2 resource-server authentication. JWT roles are read from `roles` with a `ROLE_` prefix, scopes from `scope` with a `SCOPE_` prefix, and `sub` is the principal name. The authorization rules distinguish administration, agent, client, tool, chat, content, and NATS WebSocket paths.

`JwtAuthConfig` creates a bounded, refreshable authentication-manager cache per accepted issuer. The local issuer uses its configured public key; remote issuers use reactive discovery with connect and response timeouts. Untrusted issuers are rejected before cache or network access. `TokenRevocationChecker` optionally checks user, machine, and tenant state in MongoDB and caches positive state briefly, rejecting deleted, blocked, inactive, or explicitly revoked subjects while allowing requests through when only the lookup fails.

`DefaultIssuerUrlProvider` is the single-tenant fallback that constructs the accepted issuer from the configured issuer base and super-tenant identifier. `WsAwareAuthenticationEntryPoint` makes failed WebSocket upgrades observable by classifying missing, expired, and invalid tokens and recording gateway metrics. `OriginSanitizerFilter` removes the literal `null` Origin value before downstream processing. CORS is either loaded from Spring Cloud Gateway configuration by `CorsConfig` or made permissive by `CorsDisableConfig` when explicitly enabled.

The optional `InternalAuthProbeController` exposes `GET /internal/authz/probe` only when `openframe.gateway.internal.enable=true`; it is intended for an upstream authentication decision rather than public application traffic.

Source: [GatewaySecurityConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/security/GatewaySecurityConfig.java), [JwtAuthConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/security/JwtAuthConfig.java), [TokenRevocationChecker](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/security/TokenRevocationChecker.java), [CorsConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/security/cors/CorsConfig.java)

## External API Authentication and Rate Limiting

`ApiKeyAuthenticationFilter` runs as a high-priority global filter for `/external-api/**`. It skips direct Swagger and OpenAPI paths, requires `X-API-Key`, validates the key, scopes validation and rate-limit state by tenant when tenant routing is enabled, and rejects over-limit requests with HTTP 429 and a `Retry-After` header. Successful requests receive API-key and user context headers while the raw key is removed. Errors are serialized directly because lower-level WebFlux filters do not reach controller advice.

`ApiKeyStatsService` records successful and failed request counters through atomic Redis operations. `ReactiveAuditRecorder` derives audit actors from JWTs or API-key context and writes tenant-aware audit entries, including once-per-window records.

## Client Version Controls and Observability

`ClientVersionMetricsFilter` records client kind, shell version, bundle version, tenant, and authenticated subject. It also records legacy native-shell traffic identified by Origin and logs a client build only once per user and build per day using a bounded Caffeine cache. `ClientUpgradeGateFilter` runs after the metrics filter, exempts WebSocket upgrades and operational paths, and can reject mobile clients below the configured minimum bundle version with HTTP 426 and a store URL.

WebSocket logging is deliberately opt-in. Payloads are capped, binary logging is disabled by default, and connection failures are distinguished from expected peer-close races. These controls are important for avoiding sensitive payload exposure and excessive log volume while retaining enough context to diagnose relay failures.

## Request and Session Flow

```mermaid
flowchart TD
    Request["Incoming request"] --> Metrics["Record client-version metrics"]
    Metrics --> Upgrade["Check minimum client version"]
    Upgrade --> Security["Authenticate JWT or permitted public path"]
    Security --> ApiKey{{"External API?"}}
    ApiKey -->|"yes"| Key["Validate API key and rate limit"]
    ApiKey -->|"no"| Route["Resolve route or WebSocket upstream"]
    Key --> Route
    Route --> Policy{{"Protocol or endpoint policy?"}}
    Policy -->|"yes"| Filter["Validate command or endpoint allowlist"]
    Policy -->|"no"| Forward["Forward request"]
    Filter --> Forward
    Forward --> Audit["Record metrics and audit events"]
```

## Configuration Groups

The core component exposes configuration through the following prefixes and properties. Exact deployment values belong to the tenant repository's environment configuration.

| Area | Configuration surface | Purpose |
| --- | --- | --- |
| WebSocket diagnostics | `openframe.gateway.websocket.logging` | Debug paths, frame payload logging, binary previews, and payload limits. |
| MeshCentral control policy | `openframe.tools.meshcentral.ws.control` | Enablement, observe/enforce mode, control paths, tunnel exclusions, and allowed actions. |
| Remote sessions | `openframe.remote-access-approval.session.max-duration-seconds` | Maximum approved remote-session duration. |
| Tenant routing | `openframe.gateway.tenant-routing.enabled` | Enables trusted tenant headers and tenant-scoped resolution and checks. |
| JWT discovery | `openframe.security.jwt.discovery.*` | Discovery timeouts and temporary failure caching. |
| Token revocation | `openframe.gateway.token-revocation.*` | Enablement and cache sizing for revocation checks. |
| Client rollout | Mobile version policy properties | Minimum mobile bundle and missing-header enforcement. |
| Fleet routing | `openframe.fleet.multi-tenancy.*` | Shared Fleet endpoints and browser endpoint allowlist. |
| MeshCentral routing | `openframe.tools.meshcentral.*` | HTTP and WebSocket upstreams, path prefixes, and credentials. |

For MeshCentral command filtering, the safe rollout is to keep filtering disabled while logging, enable observation with `enforce=false`, review the observed actions, and only then set `enforce=true`. This avoids breaking binary tunnel endpoints that must remain unfiltered.

## Dependency and Delivery Context

Openframe Gateway Service Core is consumed by the tenant's `openframe-gateway` application and is part of the `com.openframe:openframe-gateway:1.0.0-SNAPSHOT` service artifact. It uses shared OpenFrame OSS Library components for security, data repositories, core HTTP behavior, and tenant-aware persistence. The repository's ecosystem snapshot reports partial graph coverage, so the absence of additional downstream consumers is not evidence that none exist.

The gateway image is delivered by the tenant release workflow and deployed through the tenant Helm and Argo CD manifests. The module itself does not define a public REST contract independently; its runtime contract is the set of routes, filters, WebSocket protocols, and configuration properties assembled by the `GatewayApplication` service.

## Detailed Sub-Module Documentation

The implementation is split into focused references for maintainers:

- [WebSocket Relay and Tool Routing](websocket-relay-and-tool-routing.md) covers upstream selection, session decoration, MeshCentral and Fleet routing, and relay lifecycle behavior.
- [NATS WebSocket Policy](nats-websocket-policy.md) covers command assembly, subject policy, JetStream consumer authorization, and enforcement outcomes.
- [Security and Gateway Filters](security-and-gateway-filters.md) covers JWT authentication, revocation, API-key authentication, client-version gates, and request observability.

## Source and Maintenance Notes

The implementation documented here is from OpenFrame OSS Library commit `7a569d782b661df3a80986fb78063b66ec1c244b`. The tenant application consumes the published `7.0.11` artifact, so source links are intentionally directed to the library repository rather than duplicated under the tenant repository.

When changing a public route, WebSocket path, security rule, NATS subject policy, or tool resolver, check the corresponding tenant configuration and deployment manifests as well as the library implementation. Preserve reactive behavior: do not introduce blocking discovery, repository, or proxy operations on Netty event-loop threads, and do not consume or release a WebSocket payload buffer unless the decorator owns the frame.