# Websocket Relay And Tool Routing

The Websocket Relay And Tool Routing module is the gateway-side WebSocket proxy boundary for OpenFrame tool integrations. It resolves the correct upstream for MeshCentral and Fleet MDM traffic, relays frames between a client and the selected tool, applies MeshCentral control-command filtering, and provides diagnostics and cleanup around reactive WebSocket sessions.

The implementation is supplied by the pinned `com.openframe.oss:openframe-gateway-service-core` library at version `7.0.11`. In this service, the module runs as part of the OpenFrame gateway application. The source definitions are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Module Scope

The module combines five gateway responsibilities:

- **Upstream selection:** Selects MeshCentral or Fleet MDM routing based on the tool identity and request plane.
- **Tenant-aware URI construction:** Applies configured hosts, ports, path prefixes, and, for MeshCentral, tenant namespace and tenant identifier substitutions.
- **Bidirectional relay decoration:** Observes and manages the upstream proxy session without changing the WebSocket payload stream.
- **MeshCentral command enforcement:** Optionally rejects disallowed JSON control commands sent from the client toward MeshCentral.
- **Lifecycle observability and cleanup:** Logs connection state and frame metadata, then closes leaked upstream sessions after a bounded grace period.

The module does not own the complete gateway security chain or the route declarations. Those are configured by the surrounding gateway service. This module receives an already-selected request and participates in upstream resolution and WebSocket execution.

## Architecture Overview

The gateway sits between an OpenFrame client or browser and an external tool service. The resolver chooses an upstream URI before the proxy client connects. Once connected, the relay decorators operate on the client-facing and upstream-facing sessions as reactive publishers.

```mermaid
flowchart LR
    Client["OpenFrame Client or Browser"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Resolver["Tool Upstream Resolver"]
    Resolver --> MeshResolver["MeshCentral Upstream Resolver"]
    Resolver --> FleetResolver["Fleet Upstream Resolver"]
    MeshResolver --> Mesh["MeshCentral"]
    FleetResolver --> Fleet["Fleet MDM"]
    Gateway --> Relay["Reactive WebSocket Relay"]
    Relay --> MeshFilter["Mesh Control Filter"]
    Relay --> Logging["Frame Logging Decorator"]
    Relay --> Cleanup["Session Cleanup Client"]
    MeshFilter --> Mesh
    Logging --> Client
    Cleanup --> Mesh
```

All five core components come from the library artifact:

| Component | Responsibility | Library source |
|---|---|---|
| `LoggingWebSocketSessionDecorator` | Taps incoming and outgoing frames for bounded debug logging without consuming their buffers. | [LoggingWebSocketSessionDecorator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/LoggingWebSocketSessionDecorator.java) |
| `MeshControlFilteringWebSocketSessionDecorator` | Filters client-originated MeshCentral JSON commands against an allowlist. | [MeshControlFilteringWebSocketSessionDecorator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/MeshControlFilteringWebSocketSessionDecorator.java) |
| `ProxySessionCleanupWebSocketClient` | Wraps the upstream WebSocket client to classify failures, log lifecycle events, and close leaked sessions. | [ProxySessionCleanupWebSocketClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/ProxySessionCleanupWebSocketClient.java) |
| `MeshCentralUpstreamResolver` | Resolves REST and WebSocket destinations for the configured MeshCentral service. | [MeshCentralUpstreamResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/meshcentral/MeshCentralUpstreamResolver.java) |
| `FleetUpstreamResolver` | Resolves shared Fleet destinations when enabled, otherwise delegates to the default per-tenant resolver. | [FleetUpstreamResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/fleet/FleetUpstreamResolver.java) |

## Request And Relay Flow

A request first enters the gateway's normal routing and authentication pipeline. The relevant resolver then constructs a destination for either the REST or WebSocket plane. For a WebSocket request, the proxy client connects to that destination and relays frames through the configured session decorators.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Resolver
    participant P as Proxy WebSocket Client
    participant T as Tool Upstream
    C->>G: WebSocket request
    G->>R: Resolve tool and request plane
    R-->>G: Upstream URI
    G->>P: Execute upstream connection
    P->>T: WebSocket handshake
    T-->>P: Handshake accepted
    P-->>G: Upstream session
    G->>G: Apply filtering and logging decorators
    C->>G: Client frame
    G->>T: Allowed frame
    T-->>G: Tool response
    G-->>C: Relayed response
    C-->>G: Connection closes
    G->>P: Await natural close or cleanup grace period
```

## Upstream Resolution

### MeshCentral Routing

`MeshCentralUpstreamResolver` supports the tool identifier `meshcentral-server`. It resolves REST and WebSocket requests from separate configured endpoints while using the same MeshCentral service topology. The resolver delegates URL and port handling to `ProxyUrlResolver`, then applies a configured path prefix.

In single-tenant mode, the configured host and path prefix are used verbatim. In multi-tenant mode, trusted tenant routing headers provide:

- A namespace substitution for the upstream host.
- A tenant identifier substitution for the `tenant-uuid` path-prefix placeholder.

The resolver avoids duplicating a prefix when the incoming URI is already tenant-scoped. This matters for MeshCentral relay URLs, which can already contain the domain path. URI reconstruction preserves raw query and fragment components, including query values that contain characters such as Base64 padding.

```mermaid
flowchart TD
    Request["Incoming Tool Request"] --> MeshBuild["Build MeshCentral URI"]
    MeshBuild --> ProxyResolve["Resolve Host, Port, and Request Path"]
    ProxyResolve --> TenantMode{{"Tenant Routing Enabled?"}}
    TenantMode -->|"No"| StaticPrefix["Apply Configured Prefix"]
    TenantMode -->|"Yes"| TenantHeaders["Read Trusted Tenant Headers"]
    TenantHeaders --> Namespace["Rewrite Namespace"]
    TenantHeaders --> TenantPrefix["Rewrite Tenant UUID Prefix"]
    Namespace --> PrefixCheck["Avoid Duplicate Prefix"]
    TenantPrefix --> PrefixCheck
    StaticPrefix --> Destination["MeshCentral Destination"]
    PrefixCheck --> Destination
```

### Fleet MDM Routing

`FleetUpstreamResolver` supports the tool identifier `fleetmdm-server`. It treats REST and WebSocket routing as independent planes. For each plane, shared routing is enabled only when both conditions are true:

1. Fleet multi-tenancy is enabled.
2. The endpoint URL for that plane is nonblank.

When shared routing is active, the resolver sends the request to the configured shared Fleet endpoint. When it is inactive, it delegates to `DefaultToolUpstreamResolver`, preserving the per-tenant URL stored in the `IntegratedTool` document. This independent gating allows an API-only rollout without accidentally routing WebSocket traffic to an empty destination.

```mermaid
flowchart TD
    FleetRequest["Fleet Request"] --> Plane["Select REST or WebSocket Endpoint"]
    Plane --> Enabled{{"Multi-Tenancy Enabled and URL Present?"}}
    Enabled -->|"Yes"| Shared["Resolve Configured Shared Fleet URI"]
    Enabled -->|"No"| Default["Delegate to Default Per-Tenant Resolver"]
    Shared --> FleetDestination["Fleet Destination"]
    Default --> FleetDestination
```

## WebSocket Session Decorations

### Frame Logging

`LoggingWebSocketSessionDecorator` explicitly delegates the `WebSocketSession` contract and overrides only `receive` and `send` to observe frames:

- `receive()` logs frames traveling from the client toward the gateway and upstream tool.
- `send(Publisher)` logs frames traveling from the gateway toward the client.
- Text payloads are truncated to the configured character limit.
- Binary payloads are logged only when binary payload logging is enabled.
- Binary previews preserve printable ASCII and replace non-printable bytes with periods.
- Payload inspection uses non-consuming reads, so the same buffer remains available for relay.
- Logging failures are swallowed and written at debug level so diagnostics cannot interrupt the proxy stream.

The log context includes the session identifier, request path, tenant, frame direction, frame type, byte count, and, when permitted, a bounded payload preview. The tenant value is normalized to `-` when no tenant is available.

### MeshCentral Control Filtering

`MeshControlFilteringWebSocketSessionDecorator` filters only the client-to-upstream direction. The upstream-to-client direction is passed through unchanged. For text and binary frames, it parses the payload as JSON and reads the textual `action` property.

The behavior is controlled by the decorator properties:

- When filtering is disabled, every frame is relayed.
- When enforcement is disabled, an unknown or disallowed command is logged and relayed.
- When enforcement is enabled, an unknown or disallowed command is logged, its payload is explicitly released, and the frame is dropped.
- Ping and pong messages bypass command inspection.
- A non-JSON frame is logged at most once per session to avoid noisy logs for tunnel traffic.
- An allowed action remains intact and continues downstream without payload reconstruction.

Dropping a frame requires explicit `DataBuffer` release because no downstream subscriber receives the frame after it leaves the stream. This is an important reactive resource-ownership rule.

```mermaid
flowchart TD
    Frame["Client WebSocket Frame"] --> ControlType{{"Text or Binary?"}}
    ControlType -->|"No"| RelayKeepalive["Relay Keepalive"]
    ControlType -->|"Yes"| Parse["Parse JSON and Read Action"]
    Parse --> Parsed{{"Valid JSON Command?"}}
    Parsed -->|"No"| Enforcement{{"Enforcement Enabled?"}}
    Parsed -->|"Yes"| Allowlist["Check Allowed Action"]
    Allowlist --> Allowed{{"Action Allowed?"}}
    Allowed -->|"Yes"| Relay["Relay Frame"]
    Allowed -->|"No"| Enforcement
    Enforcement -->|"No"| RelayLogged["Log and Relay"]
    Enforcement -->|"Yes"| Release["Release Data Buffer"]
    Release --> Drop["Drop Frame"]
```

## Connection Lifecycle And Cleanup

`ProxySessionCleanupWebSocketClient` wraps a delegate `WebSocketClient`. It preserves the handler's subprotocols and records whether the upstream relay has started. That state distinguishes two otherwise similar failures:

- A failure before relay startup is treated as a connection or handshake failure and logged as a warning.
- A peer-close signature after relay startup is treated as an expected teardown race and logged at debug level.

When frame-payload logging is disabled, the wrapper returns the delegate connection directly. When enabled, it adds connection, failure, and completion diagnostics and associates them with the authenticated subject from the reactive security context. The subject defaults to `-` if the security context is absent or cannot be read.

After the handler completes, optional cleanup checks whether the upstream session is still open. If it is open, the client races two operations:

1. A natural close signal from `closeStatus()`.
2. A grace-period timer followed by a `GOING_AWAY` close, bounded by a five-second timeout.

This ordering prevents a second close frame from racing with a normal close and protects the relay from leaked upstream sessions.

```mermaid
stateDiagram-v2
    [*] --> Connecting
    Connecting --> Relaying: Upstream handshake succeeds
    Connecting --> Failed: Connect or handshake error
    Relaying --> NaturalClose: Relay completes and peer closes
    Relaying --> CleanupWait: Relay completes while session is open
    CleanupWait --> NaturalClose: Close signal arrives within grace period
    CleanupWait --> ForcedClose: Grace period expires
    ForcedClose --> Closed: GOING_AWAY close succeeds or times out
    NaturalClose --> Closed
    Failed --> Closed
    Closed --> [*]
```

## Data And Resource Semantics

The module is reactive and treats WebSocket payload buffers as owned resources:

- Inspection of a payload must not advance its reader index or release it when the frame is still being relayed.
- `getPayloadAsText()` is used for read-only text inspection.
- Absolute byte reads are used for non-consuming binary previews.
- A filtered frame that will not be relayed must release its payload explicitly.
- Responses are never parsed or filtered by the MeshCentral control decorator.
- Cleanup is bounded so an abnormal upstream cannot remain open indefinitely.

These rules preserve both correctness and backpressure behavior: diagnostic and policy layers observe the stream without manufacturing replacement frames or consuming buffers needed by the proxy.

## Configuration Concepts

The supplied components refer to configuration objects outside the five files. Their effective concepts are:

| Concern | Configuration concept | Effect |
|---|---|---|
| MeshCentral destinations | MeshCentral API and WebSocket upstream settings | Supplies URL, port, and path prefix for each request plane. |
| MeshCentral tenant routing | Tenant-routing enablement | Enables namespace and tenant-prefix substitutions from trusted headers. |
| MeshCentral control policy | Control-command properties | Enables filtering, enforcement, and the allowed-action set. |
| WebSocket diagnostics | WebSocket logging properties | Controls frame payload logging, binary previews, truncation, and debug paths. |
| Upstream cleanup | Cleanup enablement | Enables post-relay leaked-session detection and forced close. |
| Fleet shared routing | Fleet multi-tenancy properties | Independently enables shared REST and WebSocket endpoints. |

The names and defaults of those configuration properties are defined by the surrounding library configuration classes and application configuration. The five core components document the runtime decisions but do not define every deployment-level value.

## Operational Behavior

### Diagnostics

Use debug logging when investigating frame direction, session identity, request path, tenant association, or upstream lifecycle. Payload logging should be enabled deliberately because even bounded previews can expose protocol data. Binary payload logging is separately guarded.

### Policy Rollback

The MeshCentral filter re-reads its enabled switch for every frame rather than caching the value at session creation. Disabling the switch therefore makes already-open sessions inert without requiring a reconnect. Enforcement is also separate from enablement, allowing a relay-only observation mode before commands are actively dropped.

### Failure Investigation

A warning for an upstream connection failure indicates that relay startup did not complete, or that the failure did not match a recognized peer-close signature. A debug message after relay startup commonly represents normal peer teardown. The session identifier, path, tenant, and authenticated subject connect the downstream and upstream log lines.

## Boundaries And Dependencies

The module depends on the following runtime abstractions:

- Spring WebFlux `WebSocketSession`, `WebSocketClient`, and reactive publishers for transport and lifecycle management.
- Reactor `Mono` and `Flux` for connection execution, frame transformation, and cleanup races.
- Spring Security's reactive security context for the authenticated subject.
- OpenFrame tenant-routing headers for tenant namespace and identifier propagation.
- OpenFrame URL resolution and integrated-tool models for upstream selection.
- Jackson JSON parsing for MeshCentral command inspection.

The module is part of the `openframe-gateway-service-core` library consumed by the OpenFrame gateway service. The tenant repository pins that library through the OpenFrame OSS Library dependency set at version `7.0.11`.

## Source References

The complete implementation is available in the following verified library sources:

- [Logging WebSocket Session Decorator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/LoggingWebSocketSessionDecorator.java)
- [Mesh Control Filtering WebSocket Session Decorator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/MeshControlFilteringWebSocketSessionDecorator.java)
- [Proxy Session Cleanup WebSocket Client](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/config/ws/ProxySessionCleanupWebSocketClient.java)
- [MeshCentral Upstream Resolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/meshcentral/MeshCentralUpstreamResolver.java)
- [Fleet Upstream Resolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-gateway-service-core/src/main/java/com/openframe/gateway/upstream/fleet/FleetUpstreamResolver.java)
