# Openframe Gateway App

The Openframe Gateway App is the Spring Boot entry point for the OpenFrame edge gateway. It starts the gateway service, enables Spring Boot auto-configuration, and makes the gateway, shared core, data, and security components available through a single application context.

The application itself is intentionally small. Its primary responsibility is composition: the gateway behavior is supplied by the `openframe-gateway-service-core` library and shared OpenFrame libraries, while this module provides the executable service boundary and component-scan configuration.

## Purpose And Scope

The Openframe Gateway App provides the process that exposes the tenant-facing gateway. At runtime it coordinates:

- HTTP gateway routing for the authorization server, external API, API, client service, and frontend.
- WebSocket proxying and relay behavior for tool agents, tool APIs, and remote access scenarios.
- Gateway-level authentication, request filtering, and client-version controls.
- Access to shared data and security infrastructure through the application context.
- Spring Boot lifecycle management, including startup, configuration binding, health handling, and shutdown.

The module does not define the gateway routes or WebSocket protocol handlers directly. Those capabilities come from the gateway service core and are activated when its components are discovered by the application scan.

## Application Bootstrap

`GatewayApplication` is the only application component supplied by this module. It has three relevant responsibilities:

1. `@SpringBootApplication` enables Spring Boot configuration, component discovery, and auto-configuration.
2. `@ComponentScan` expands discovery beyond the gateway package to shared core, data, and security packages.
3. `SpringApplication.run` creates the application context and starts the embedded service runtime.

The `@RequiredArgsConstructor` annotation is present on the application class, although the class currently has no constructor-injected fields. It keeps the class compatible with Lombok-based constructor generation if bootstrap dependencies are added later.

```java
@SpringBootApplication
@ComponentScan(basePackages = {
        "com.openframe.gateway",
        "com.openframe.core",
        "com.openframe.data",
        "com.openframe.security"
})
@RequiredArgsConstructor
public class GatewayApplication {

    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
```

## Architecture Overview

The application is a composition root rather than an independent gateway implementation. The gateway package contributes gateway-specific controllers, filters, WebSocket components, and configuration. Shared packages contribute cross-service utilities, persistence integration, and security infrastructure.

```mermaid
flowchart TD
    Start["GatewayApplication.main"] --> Boot["SpringApplication.run"]
    Boot --> Context["Spring Application Context"]
    Context --> Gateway["com.openframe.gateway"]
    Context --> Core["com.openframe.core"]
    Context --> Data["com.openframe.data"]
    Context --> Security["com.openframe.security"]
    Gateway --> Routes["HTTP Gateway Routes"]
    Gateway --> WebSockets["WebSocket Relay And Validation"]
    Core --> Shared["Shared Configuration And Utilities"]
    Data --> Persistence["Data And Tenant Infrastructure"]
    Security --> Auth["Authentication And Authorization"]
```

## Component Boundaries

### Gateway Components

The gateway service core supplies the gateway-specific runtime. Its indexed components include HTTP client and Netty configuration, integration and internal-auth controllers, API-key and client-upgrade filters, client-version metrics, and WebSocket relay infrastructure.

The WebSocket portion includes secured sessions, logging decorators, cleanup clients, relay-access watching, remote-session caps, tool-agent and tool-API proxy URL filters, and NATS subject validation. These components allow the gateway to proxy controlled sessions without making the application bootstrap class responsible for protocol details.

### Shared Core Components

The shared core package is included so gateway components can use common OpenFrame configuration and utility services. The application class does not enumerate those services; Spring Boot discovers them through component scanning and auto-configuration.

### Data Components

The data package is included for shared persistence and tenant-aware infrastructure used by gateway features. This package boundary allows gateway components to resolve data services without placing repository or database wiring in the application module.

### Security Components

The security package is included to make shared JWT and access-denial behavior available to gateway endpoints and filters. Gateway authentication is therefore assembled from the gateway service core together with shared security configuration rather than implemented in `GatewayApplication`.

## Request Routing

The deployed gateway configuration defines the following route groups. The route predicates and target services are configured outside the bootstrap class, in the tenant configuration consumed by the gateway runtime.

| Route Group | Path Predicate | Target | Role |
| --- | --- | --- | --- |
| Authorization | `/sas/**` | Authorization server | Login, authorization, and tenant-facing identity flows |
| API Documentation | `/api-docs/**` | External API | External API documentation and discovery |
| Openframe API | `/api/**` | API service | Core application API traffic |
| Client Service | `/clients/**` | Client service | Client-facing service traffic |
| Frontend | `/**` | Frontend service | Single-page application fallback and web UI traffic |

The catch-all frontend route is listed last conceptually so more specific route groups can be matched before requests fall through to the UI service.

```mermaid
flowchart LR
    Request["Incoming Request"] --> Gateway["Openframe Gateway"]
    Gateway --> AuthRoute["/sas/**"]
    Gateway --> DocsRoute["/api-docs/**"]
    Gateway --> ApiRoute["/api/**"]
    Gateway --> ClientRoute["/clients/**"]
    Gateway --> FrontendRoute["/**"]
    AuthRoute --> AuthService["Authorization Server"]
    DocsRoute --> ExternalApi["External API"]
    ApiRoute --> ApiService["API Service"]
    ClientRoute --> ClientService["Client Service"]
    FrontendRoute --> Frontend["Frontend"]
```

## WebSocket And Relay Architecture

The gateway service core also supplies a WebSocket relay layer. The available components show several control points in the relay path:

- Secured WebSocket sessions establish the authenticated session boundary.
- Logging decorators provide session-level observability.
- Mesh-control filtering prevents unauthorized control traffic from crossing the relay.
- Tool-agent and tool-API URL filters constrain proxy destinations.
- Relay access watching tracks access-related state during a session.
- Proxy-session cleanup closes or removes relay resources when a session ends.
- Remote-session cap properties limit concurrent or otherwise bounded remote sessions.
- NATS subject patterns and validators restrict connection credentials, publishing, subscribing, and JetStream consumer operations.

```mermaid
sequenceDiagram
    participant Browser as Client
    participant Gateway as Openframe Gateway
    participant Auth as Security Layer
    participant Relay as WebSocket Relay
    participant Nats as NATS
    participant Agent as Tool Or Agent Endpoint
    Browser->>Gateway: Open HTTP or WebSocket connection
    Gateway->>Auth: Validate request credentials
    Auth-->>Gateway: Accept or reject request
    Gateway->>Relay: Apply proxy URL and session policies
    Relay->>Nats: Validate controlled subject operations
    Relay->>Agent: Relay permitted session traffic
    Agent-->>Relay: Return session data
    Relay-->>Browser: Forward permitted response
```

## Startup Flow

At startup, Spring Boot constructs the application context before accepting traffic. Component scanning makes gateway and shared package types candidates for registration, while library auto-configuration supplies infrastructure such as HTTP clients, security, and persistence integration.

```mermaid
flowchart TD
    Launch["Process Launch"] --> Main["GatewayApplication.main"]
    Main --> Run["SpringApplication.run"]
    Run --> Scan["Scan Gateway, Core, Data, And Security"]
    Scan --> Configure["Apply Auto-Configuration And Properties"]
    Configure --> Validate["Initialize Security And Gateway Components"]
    Validate --> Ready["Gateway Ready"]
    Ready --> Serve["Route HTTP And WebSocket Traffic"]
```

## Runtime Dependencies

The tenant repository consumes the OpenFrame OSS Library at version `7.0.11`. The gateway application is assembled with the following relevant library capabilities:

- `openframe-gateway-service-core`: gateway routing, WebSocket relay, proxy validation, gateway controllers, and gateway filters.
- `openframe-core`: shared application utilities and common configuration support.
- `openframe-data-*`: shared data, tenant, cache, and persistence infrastructure used by gateway features.
- `openframe-security-core`: JWT and shared security behavior.
- `openframe-security-oauth`: OAuth-related support where enabled by the service configuration.

The exact set of beans active in a deployment depends on the service configuration and the transitive dependency graph. The application class establishes the package boundaries; it does not hard-code environment-specific hosts, credentials, or route destinations.

## Configuration And Deployment Context

The gateway is deployed as the `openframe-gateway` service. Its runtime configuration defines the route targets and shared infrastructure addresses. In the tenant deployment model, the configured service targets are:

- `openframe-authorization-server.tenant.svc.cluster.local` for `/sas/**`.
- `openframe-external-api.tenant.svc.cluster.local` for `/api-docs/**`.
- `openframe-api.tenant.svc.cluster.local` for `/api/**`.
- `openframe-client.tenant.svc.cluster.local` for `/clients/**`.
- `openframe-frontend.tenant.svc.cluster.local` for the frontend fallback route.

The gateway also participates in the shared messaging topology where its WebSocket and relay features require NATS connectivity. The deployment configuration, rather than `GatewayApplication`, supplies environment-specific connection details.

## Security Model

Security is applied in layers:

1. The gateway receives the request or socket handshake.
2. Shared security configuration validates the applicable credentials or token.
3. Gateway filters apply endpoint-specific controls such as API-key authentication and client upgrade gating.
4. WebSocket decorators and NATS validators constrain session behavior and message subjects.
5. Only validated traffic is proxied to an internal service or agent endpoint.

This separation keeps authentication policy and relay policy close to the gateway runtime while allowing shared security primitives to be reused by other services.

## Observability

The gateway service core includes client-version metrics and WebSocket logging support. These facilities provide visibility into:

- Client versions reaching the gateway.
- WebSocket session establishment and closure.
- Relay and proxy lifecycle events.
- Access-control decisions and subject validation failures.
- Cleanup behavior after disconnected or terminated sessions.

Operational dashboards and alert thresholds are deployment concerns. The application bootstrap only ensures that the relevant components can be discovered and initialized.

## Failure And Recovery Considerations

Potential failures occur at different layers:

- **Startup failure:** Spring configuration, missing dependencies, or invalid required properties can prevent the application context from becoming ready.
- **Authentication failure:** Invalid credentials or rejected API keys stop traffic before it reaches a target service.
- **Routing failure:** An unavailable downstream service causes gateway proxy or HTTP client errors.
- **WebSocket failure:** Session policy, remote-session limits, NATS validation, or downstream disconnects can terminate a relay.
- **Cleanup failure:** Proxy-session cleanup components are responsible for releasing relay resources when connections close unexpectedly.

The bootstrap class does not catch or transform these failures. They are handled by Spring Boot, gateway filters, WebSocket infrastructure, and the configured downstream clients.

## Extension Guidance

When extending the Openframe Gateway App:

- Add gateway behavior to the gateway service core or gateway package rather than expanding `GatewayApplication` with business logic.
- Keep shared concerns in the appropriate core, data, or security package so other services can reuse them.
- Add route configuration through the established gateway configuration rather than hard-coding destinations in Java.
- Apply authentication and authorization before introducing a new proxy or WebSocket path.
- Preserve the existing package scan boundaries unless a new application-owned package is intentionally introduced.
- Add observability for new routes, relay paths, and failure modes.

## Summary

The Openframe Gateway App is the executable composition root for the tenant gateway. Its small bootstrap class starts Spring Boot and scans the gateway, core, data, and security namespaces. The substantive behavior is supplied by the version-pinned OpenFrame OSS Library, especially the gateway service core, which provides HTTP routing, WebSocket relay, authentication filters, NATS subject controls, metrics, and session lifecycle handling.
