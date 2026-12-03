# Openframe Gateway Service Core

## Purpose

Openframe Gateway Service Core is the reusable gateway runtime used by the `openframe-gateway` service in OpenFrame OSS Tenant. It is delivered by the `com.openframe.oss:openframe-gateway-service-core` artifact from OpenFrame OSS Library, pinned by this repository at version `7.0.11`.

The module combines Spring Cloud Gateway, Spring WebFlux, Reactor Netty, OAuth2 resource-server security, reactive WebSocket proxying, NATS-over-WebSocket policy enforcement, integrated-tool routing, API-key authentication, tenant-aware auditing, and gateway observability. The tenant repository supplies the executable application entry point through `openframe-gateway-app`, whose `GatewayApplication` starts the service.

The implementation documented here comes from the OpenFrame OSS Library source. The primary source files are available in the [OpenFrame OSS Library gateway service core](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core).

## Architectural Role

The gateway is the north-south boundary for browser, agent, mobile, tool, and NATS traffic. It authenticates requests, applies tenant and authorization boundaries, selects an upstream, and relays HTTP or WebSocket traffic without making the gateway a domain-service implementation.

```mermaid
flowchart LR
    Client["Browser, agent, mobile client"] --> Gateway["Openframe Gateway"]
    Gateway --> Security["JWT, API key, CORS, upgrade gates"]
    Gateway --> Routing["HTTP and WebSocket routing"]
    Gateway --> Policy["NATS and MeshCentral policy"]
    Gateway --> Audit["Audit and traffic metrics"]
    Routing --> Api["OpenFrame API"]
    Routing --> Tools["Integrated tools"]
    Routing --> ClientService["OpenFrame client service"]
    Routing --> Auth["Authorization server"]
    Policy --> Nats["NATS and JetStream"]
    Policy --> Mesh["MeshCentral"]
    Audit --> Data["MongoDB, Redis, metrics"]
```

## Runtime Composition

The tenant service consumes the gateway core as a Maven dependency and provides the application shell. Configuration in the tenant repository determines the gateway routes and upstream destinations; the library supplies the filters, controllers, security chain, resolver strategies, and WebSocket decorators that execute those routes.

The repository's configured gateway route topology includes:

| Gateway route | Destination | Function |
|---|---|---|
| `/sas/**` | Authorization server | Authentication and authorization flows |
| `/api-docs/**` | External API | OpenAPI and Swagger resources |
| `/api/**` | OpenFrame API | Main authenticated application API |
| `/clients/**` | OpenFrame client service | Agent and client-facing operations |
| `/**` | OpenFrame frontend | SPA fallback and browser delivery |

These route destinations are defined by the tenant deployment configuration rather than by hard-coded upstream URLs in this module.

## Request Processing Pipeline

The filters run before or alongside Spring Security and the gateway route chain. Their order is significant: client-version telemetry runs before upgrade rejection, while API-key authentication is applied to external API requests before they reach the proxied service.

```mermaid
flowchart TD
    Start["Incoming HTTP or WebSocket request"] --> Origin["Remove unsafe null Origin"]
    Origin --> ClientMetrics["Record client build metrics"]
    ClientMetrics --> Upgrade["Apply mobile upgrade gate"]
    Upgrade --> Security["Resolve JWT and authorities"]
    Security --> ApiKey["Authenticate external API key when applicable"]
    ApiKey --> Route["Select gateway route and upstream"]
    Route --> HttpOrWs{"HTTP or WebSocket?"}
    HttpOrWs -->|"HTTP"| Proxy["Proxy request"]
    HttpOrWs -->|"WebSocket"| WsPolicy["Decorate, authorize, and relay session"]
    Proxy --> Audit["Audit and traffic observations"]
    WsPolicy --> Audit
    Audit --> End["Return response or close session"]
```

## Security and Authentication

### JWT Authentication

`GatewaySecurityConfig` enables reactive OAuth2 resource-server security. JWT roles from the `roles` claim become `ROLE_*` authorities, scopes from the `scope` claim become `SCOPE_*` authorities, and the authenticated principal is taken from the `sub` claim.

The default authorization policy is role-aware:

- API routes require `ADMIN`.
- Agent HTTP and WebSocket routes require `AGENT`.
- NATS WebSocket routes accept either `AGENT` or `ADMIN`.
- Tool and tool-WebSocket routes require `ADMIN`, except agent-specific routes.
- Options requests and selected client registration or release-version endpoints are public.
- A configurable authentication-skip chain can permit paths already authenticated by an upstream proxy.

`JwtAuthConfig` resolves JWT authentication managers per issuer. The local issuer uses the configured public key; accepted external issuers use non-blocking issuer discovery and JWKS retrieval with bounded timeouts. Caffeine caches managers and temporarily remembers unreachable issuers so repeated failures do not create an outbound request for every incoming token.

`DefaultIssuerUrlProvider` is the self-hosted fallback. When no SaaS-specific issuer provider is present, it accepts the issuer formed from the configured issuer base and super-tenant identifier.

### Token Revocation

`TokenRevocationChecker` optionally checks user, machine, and tenant state after signature validation. It rejects:

- Users that are no longer active or whose token was issued before `tokensRevokedAt`.
- Deleted machines or tokens issued before a machine's revocation timestamp.
- Tokens belonging to blocked or deleted tenants.

Lookups are cached for a configurable short period. Unknown subjects and lookup failures are fail-open, preserving availability when the revocation data source is unavailable. The feature is disabled by default unless `openframe.gateway.token-revocation.enabled` is enabled.

### WebSocket Upgrade Observability

`WsAwareAuthenticationEntryPoint` delegates normal failures to Spring's bearer-token entry point but records WebSocket upgrade failures with a low-cardinality reason such as `missing_token`, `expired_token`, or `invalid_token`. It extracts the subject only for correlation after authentication has already failed; the token is not trusted by this logging path.

### CORS and Origin Handling

`CorsConfig` binds the standard Spring Cloud Gateway CORS configuration when CORS is enabled. `CorsDisableConfig` supplies a permissive configuration when `openframe.gateway.disable-cors=true`, intended for same-domain SaaS deployment and not for deployments that require origin restrictions. `OriginSanitizerFilter` removes an `Origin` header whose value is the literal `null`, preventing opaque browser origins from being forwarded as meaningful upstream origin data.

## HTTP Gateway Features

### API-Key Authentication and Rate Limiting

`ApiKeyAuthenticationFilter` is a global filter for `/external-api/**`:

1. Swagger and OpenAPI paths are exempted.
2. The `X-API-Key` header is required for external API paths.
3. The key is validated through `ApiKeyValidationService`.
4. Rate limits are checked through `RateLimitService`.
5. Successful requests receive API-key identity headers and the original secret is removed before proxying.
6. Success and failure statistics are recorded.

Missing or invalid keys produce a JSON `401`. Rate-limited requests produce `429` with `Retry-After` and, when configured, minute, hour, and day limit headers. In tenant-routing mode, validation, limits, and statistics are scoped with the trusted tenant header.

`ApiKeyStatsService` writes success and failure counters to Redis using atomic repository operations and a configured TTL. Statistics errors are logged and do not fail the user request.

### Client Version Gate and Metrics

`ClientVersionMetricsFilter` parses `X-OpenFrame-Client` and records client kind, shell version, and bundle version. It also records legacy native-shell traffic inferred from the request origin and counts requests without the client header. A bounded 24-hour cache avoids repeating the same client-seen log line for a user and build.

`ClientUpgradeGateFilter` enforces the configured minimum mobile bundle version. Options, WebSocket upgrades, health, actuator, OAuth, and `/ws/` paths are exempt. When enforcement rejects an old client, the filter returns `426 Upgrade Required` with a structured response containing the minimum bundle version and the configured store URL.

### Integration Controller and Tool HTTP Proxying

`IntegrationController` exposes tool-facing HTTP operations under `/tools`:

- `GET /tools/{toolId}/health` tests an integration connection.
- `POST /tools/{toolId}/test` tests an integration connection.
- `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and `OPTIONS` requests under `/tools/{toolId}/...` are sent through the tool REST proxy.
- The corresponding `/tools/agent/{toolId}/...` paths use the agent proxy plane.

`FleetEndpointAllowlist` adds defense in depth for Fleet MDM browser traffic when shared multi-tenancy is enabled. It permits only configured method-and-path combinations for `fleetmdm-server`; agent traffic and other tools are not filtered by this allowlist.

## Upstream Resolution

### MeshCentral

`MeshCentralRoutingProperties` defines separate API and WebSocket upstreams, credentials, ports, and an optional WebSocket path prefix. `MeshCentralUpstreamResolver` routes REST and WebSocket traffic to those configured endpoints and, in tenant-routing mode, applies the tenant namespace and tenant UUID path substitutions.

The resolver avoids duplicating a tenant path when a MeshCentral relay URL is already scoped. It also preserves raw query data when rebuilding a URI, which is important for encoded authentication-cookie values.

### Fleet MDM

`FleetUpstreamResolver` supports `fleetmdm-server`. When shared multi-tenancy is enabled and the relevant API or WebSocket URL is configured, it routes that plane to the shared Fleet endpoint. If the flag or plane-specific URL is absent, it delegates to the default per-tool resolver. API and WebSocket routing can therefore be rolled out independently.

```mermaid
flowchart TD
    ToolRequest["Tool HTTP or WebSocket request"] --> ToolId["Resolve tool identifier"]
    ToolId --> MeshCheck{"MeshCentral?"}
    MeshCheck -->|"yes"| MeshResolver["Configured MeshCentral resolver"]
    MeshCheck -->|"no"| FleetCheck{"Fleet shared routing enabled?"}
    FleetCheck -->|"yes"| FleetResolver["Configured shared Fleet resolver"]
    FleetCheck -->|"no"| DefaultResolver["Per-tool integrated-tool resolver"]
    MeshResolver --> Upstream["Resolved upstream URI"]
    FleetResolver --> Upstream
    DefaultResolver --> Upstream
```

## WebSocket Proxying

WebSocket sessions are represented by `SecuredWebSocket`, which carries the exchange, session, request path, authenticated subject, and debug-path state. `RelayDevice` carries the tenant and machine identity used by relay access checks.

`NettySocketConfig` configures server, gateway HTTP client, and Reactor Netty WebSocket client sockets with `SO_LINGER=0` and `TCP_NODELAY=true`. `WebClientConfig` provides a shared `WebClient.Builder` with a 30-second connect timeout, response timeout, read timeout, and write timeout, using the OpenFrame Jackson compatibility codec configuration.

`ProxySessionCleanupWebSocketClient` wraps upstream WebSocket connections to:

- Correlate connection, relay, and teardown logs with the authenticated subject.
- Distinguish handshake failures from expected peer-closed relay sessions.
- Wait briefly for natural closure after a handler completes.
- Force-close genuinely leaked sessions with `GOING_AWAY`, bounded by a close timeout.

### Frame Logging

`WebSocketLoggingProperties` controls debug paths, frame logging paths, payload logging, binary logging, and maximum payload size. `LoggingWebSocketSessionDecorator` taps both directions without consuming or releasing the underlying buffer. Text payloads are truncated by character count; binary payloads can be rendered as a bounded printable preview. Logging failures are deliberately non-fatal to the relay.

### MeshCentral Control-Channel Filtering

`MeshControlCommandProperties` identifies MeshCentral control paths while excluding byte-tunnel endpoints such as desktop, terminal, file-manager, and agent-transfer paths. Its rollout controls are:

- `enabled=false`: filtering is inactive.
- `enabled=true, enforce=false`: disallowed frames are logged but relayed.
- `enabled=true, enforce=true`: disallowed frames are dropped.

`MeshControlFilteringWebSocketSessionDecorator` inspects both text and binary command frames, extracts the JSON `action`, and allows the configured actions such as `ping`, `pong`, `authcookie`, `msg`, and power actions. Dropped payload buffers are explicitly released. Responses from MeshCentral are not filtered.

### Relay Access Watching

`RelayAccessWatcher` periodically checks the device behind a relay session. In tenant-routing mode it queries by tenant and machine ID; otherwise it uses the machine ID alone. Frozen devices cause the session to close with a policy-violation status indicating that the device was removed. Missing devices and repository failures keep the relay open until the next check rather than terminating a live session on uncertain evidence.

`RemoteSessionCapProperties` supplies the maximum remote-session duration, defaulting to 14,400 seconds. `CloseReason` provides stable labels for JWT-expiry and remote-session-cap closures.

## NATS-over-WebSocket Security

The NATS WebSocket path is treated as a protocol boundary rather than a transparent byte tunnel. `NatsSubjectFilteringWebSocketSessionDecorator` copies inbound frames, assembles complete NATS commands, validates them in order, and relays only approved command bytes. Validation is serialized so an asynchronous authorization lookup cannot allow later commands to overtake it.

When enforcement is enabled, refused commands generate NATS permission errors, protocol violations close the session, and invalid or ambiguous requests are not forwarded. Observation mode reports the decision but preserves client behavior. Once a session has switched to unfiltered mode because filtering is disabled, later frames are relayed without inspection.

### Subject Policy

`NatsSubjectPattern` compiles per-client subject patterns. `{id}` is replaced with the client identity, `*` matches exactly one literal subject token, and `>` matches the remaining subject tokens. This deliberately prevents a client-supplied wildcard from broadening access to another client's inbox or machine subjects.

`NatsSubjectPatternContributor` lets a product add subject patterns for a client kind without changing the OSS defaults. `SubjectPolicyConsumerAuthorizer` rejects unfiltered JetStream consumers and requires every filter subject to be subscribable by the caller.

### Command Validation

Validators are ordered and applied only when their `appliesTo` predicate matches:

| Validator | Protection |
|---|---|
| `ConnectCredentialsValidator` | Closes sessions whose `CONNECT` options carry credentials; the gateway connection does not need them. |
| `SubscribeSubjectValidator` | Limits `SUB` to subjects allowed by the client's read policy. |
| `PublishSubjectValidator` | Limits `PUB` and `HPUB` destinations and reply subjects. |
| `JetStreamConsumerCreateValidator` | Rejects ambiguous or durable consumers, checks delivery subjects, authorizes filters, and records approved ephemeral consumers. |
| `JetStreamConsumerAccessValidator` | Allows consumer info, delete, and message-next operations only for consumers created by the same session. |

`NatsControlLine` preserves the original control-line bytes while exposing operation, subject, reply subject, payload size, verb, and arguments. This enables policy decisions without rewriting permitted protocol traffic.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Validator
    participant Nats
    Client->>Gateway: WebSocket NATS frame
    Gateway->>Gateway: Copy frame and assemble commands
    Gateway->>Validator: Validate command in order
    alt command allowed
        Validator-->>Gateway: Allowed
        Gateway->>Nats: Relay original command bytes
        Nats-->>Gateway: NATS response
        Gateway-->>Client: Relay response
    else command refused
        Validator-->>Gateway: Refused or protocol violation
        Gateway-->>Client: Permission error or close
    end
```

## Auditing and Observability

`ReactiveAuditRecorder` derives an audit actor from the current JWT or API-key headers. It supports user, agent, API-key, and system actors, resolves the served tenant, preserves request metadata, and writes entries through the reactive audit writer. It also supports once-only audit events with a configurable deduplication window.

The gateway's traffic metrics cover client versions, rejected upgrades, and other gateway-level outcomes. Logging is intentionally defensive in request and WebSocket paths: metrics and diagnostic logging should not disrupt a proxied request or relay.

## Configuration Surface

The principal configuration prefixes exposed by this module include:

| Prefix | Purpose |
|---|---|
| `openframe.gateway.websocket.logging` | WebSocket debug paths, frame payload logging, and payload limits |
| `openframe.tools.meshcentral` | MeshCentral API and WebSocket upstreams and credentials |
| `openframe.tools.meshcentral.ws.control` | MeshCentral control-path and action allowlist |
| `openframe.remote-access-approval.session` | Remote-session maximum duration |
| `openframe.gateway.token-revocation` | Optional token revocation checks and cache settings |
| `openframe.gateway.internal` | Optional internal authentication probe |
| `openframe.gateway.tenant-routing` | Tenant-aware routing and lookup behavior |
| `openframe.fleet.multi-tenancy` | Shared Fleet routing and endpoint allowlisting |
| `openframe.gateway.disable-cors` | Selects configured or permissive CORS behavior |
| `openframe.security.jwt.*` | JWT issuer, discovery, cache, and timeout settings |

Sensitive values, especially MeshCentral credentials and API keys, should be supplied through the deployment secret mechanism rather than committed configuration.

## Operational Considerations

- Keep WebSocket frame payload logging disabled unless diagnosing a specific path. Binary payload logging can be high volume and may expose sensitive protocol data.
- Roll out MeshCentral command filtering in observe-only mode before enforcement so frontend actions and tunnel paths can be verified.
- Configure NATS subject patterns narrowly. A broad `>` pattern can authorize more traffic than intended even though the parser prevents wildcard expansion inside a single-token `*` match.
- Use the Fleet allowlist as a shared gateway policy and keep the agent proxy plane separate from browser-plane restrictions.
- Preserve the 30-second WebClient and discovery timeouts unless the deployment has a documented reason to change them.
- Treat an empty downstream-consumer list in repository ecosystem metadata as inconclusive when graph coverage is partial; the gateway is a runtime service and is delivered through the tenant deployment's container and chart chain.

## Source and Ownership

The gateway service core is owned by OpenFrame OSS Library and consumed by OpenFrame OSS Tenant. The application entry point in the tenant repository is `openframe-gateway-app`; the reusable gateway implementation remains in the library artifact. Refer to the source headers and the pinned library revision when tracing implementation details or comparing behavior across releases.
