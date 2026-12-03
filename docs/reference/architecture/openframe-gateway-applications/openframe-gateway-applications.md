# Openframe Gateway Applications

Openframe Gateway Applications is the executable Spring Boot entry point for the OpenFrame gateway service. It creates the gateway application context and explicitly enables component discovery across the gateway, shared core, data, and security packages.

The module contains one application class, `GatewayApplication`. Most gateway behavior is supplied by the gateway service core and shared libraries assembled by the tenant service. The application class is intentionally small: its responsibility is composition and startup rather than request handling.

Source: [`GatewayApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-gateway/src/main/java/com/openframe/gateway/GatewayApplication.java)

## Purpose and Responsibilities

The Openframe Gateway Applications module has four primary responsibilities:

1. **Declare the Spring Boot application** with `@SpringBootApplication`.
2. **Define the component-scan boundary** for gateway, shared core, data, and security components.
3. **Provide the Java process entry point** through `main(String[] args)`.
4. **Delegate lifecycle management** to `SpringApplication.run`, including environment creation, auto-configuration, bean registration, and application startup.

It does not define controllers, filters, routes, WebSocket handlers, persistence repositories, or security policies itself. Those concerns are discovered from the packages listed in `@ComponentScan` or provided through Spring Boot and the OpenFrame libraries.

## Application Composition

The application class scans the following package roots:

| Package root | Runtime responsibility |
| --- | --- |
| `com.openframe.gateway` | Gateway controllers, filters, WebSocket relay behavior, gateway configuration, and gateway-specific services |
| `com.openframe.core` | Shared platform utilities and cross-service infrastructure |
| `com.openframe.data` | Data access, data configuration, and persistence integration |
| `com.openframe.security` | JWT, authentication, authorization, and security integration |

The explicit scan is important because the gateway assembles components from several library areas rather than restricting discovery to the application class package.

```mermaid
flowchart TD
    Entry["GatewayApplication.main"] --> Boot["SpringApplication.run"]
    Boot --> Context["Spring Application Context"]
    Context --> Gateway["com.openframe.gateway"]
    Context --> Core["com.openframe.core"]
    Context --> Data["com.openframe.data"]
    Context --> Security["com.openframe.security"]
    Gateway --> Runtime["Running Gateway Service"]
    Core --> Runtime
    Data --> Runtime
    Security --> Runtime
```

## Startup Lifecycle

`GatewayApplication.main` passes the command-line arguments unchanged to `SpringApplication.run`. Spring Boot then performs the following high-level sequence:

1. Creates the application bootstrapper for `GatewayApplication`.
2. Builds the environment from command-line arguments, configuration files, and deployment-provided properties.
3. Applies Spring Boot auto-configuration enabled by `@SpringBootApplication`.
4. Scans the four configured package roots.
5. Registers discovered components and resolves their dependencies.
6. Starts the embedded web runtime and gateway integrations.
7. Publishes the ready application context for request, WebSocket, and infrastructure traffic.

```mermaid
sequenceDiagram
    participant JVM as "Java Process"
    participant App as "GatewayApplication"
    participant Boot as "Spring Boot"
    participant Context as "Application Context"
    participant Gateway as "Gateway Components"
    JVM->>App: Invoke main(args)
    App->>Boot: Run GatewayApplication
    Boot->>Context: Create and configure context
    Context->>Gateway: Scan gateway, core, data, and security packages
    Gateway-->>Context: Register beans and integrations
    Context-->>Boot: Application ready
    Boot-->>JVM: Start gateway runtime
```

## Runtime Architecture

The gateway is the edge service between external clients and internal OpenFrame services. The application entry point supplies the process boundary; gateway service core components supply the protocol and policy behavior.

The gateway service core dependency includes HTTP/WebClient configuration, gateway filters, integration controllers, WebSocket relay and tool routing, and NATS-over-WebSocket validation and filtering. These components are assembled into the application context through the `com.openframe.gateway` scan.

The deployment configuration defines the following gateway routes:

| Route identifier | Path predicate | Destination |
| --- | --- | --- |
| `sas` | `/sas/**` | Authorization server |
| `swagger-api-docs` | `/api-docs/**` | External API |
| `openframe-api` | `/api/**` | OpenFrame API |
| `openframe-client` | `/clients/**` | OpenFrame client service |
| `openframe-ui-spa` | `/**` | OpenFrame frontend |

These routes are deployment configuration rather than declarations in `GatewayApplication` itself. The application provides the runtime in which the gateway configuration and filters operate.

```mermaid
flowchart LR
    Client["External Client"] --> Gateway["Openframe Gateway"]
    Gateway --> Auth["Authorization Server"]
    Gateway --> Api["OpenFrame API"]
    Gateway --> External["External API"]
    Gateway --> ClientService["OpenFrame Client"]
    Gateway --> Frontend["OpenFrame Frontend"]
    Gateway --> Realtime["WebSocket and NATS Relay"]
```

## Gateway Service Core Integration

The application depends on the gateway service core at runtime. The library is published by OpenFrame OSS Library and is pinned in this repository's dependency graph at version `7.0.11`.

Important gateway service core areas represented in the module tree include:

- **WebSocket relay and tool routing**: proxies remote-access and tool-related sessions while applying session cleanup, relay access, and URL filtering.
- **NATS WebSocket policy**: validates connection credentials, publish subjects, subscriptions, and JetStream consumer operations before allowing them through the WebSocket boundary.
- **Security and gateway filters**: applies API-key authentication, client upgrade gating, client-version metrics, and related gateway request policies.
- **Gateway configuration**: configures Netty sockets and WebClient behavior used by proxy and relay operations.
- **Integration endpoints**: exposes gateway-specific integration and internal authentication probe behavior supplied by the library.

The tenant application does not duplicate these implementations. Its explicit scan makes them available alongside the tenant's shared data and security components.

```mermaid
flowchart TD
    App["GatewayApplication"] --> Scan["Explicit Component Scan"]
    Scan --> GatewayCore["Gateway Service Core"]
    GatewayCore --> Http["HTTP Proxy and WebClient"]
    GatewayCore --> Filters["Authentication and Upgrade Filters"]
    GatewayCore --> WebSocket["WebSocket Relay and Tool Routing"]
    GatewayCore --> Nats["NATS WebSocket Policy"]
    Scan --> Shared["Shared Core, Data, and Security"]
    Shared --> Context["Unified Spring Context"]
    Http --> Context
    Filters --> Context
    WebSocket --> Context
    Nats --> Context
```

## Request and Relay Flow

A normal HTTP request enters through the gateway runtime, passes gateway filters, and is routed according to the deployed path configuration. A real-time request follows the same application context but is handled by WebSocket relay and policy components from the gateway service core.

```mermaid
flowchart TD
    Request["Incoming Request"] --> Filter["Gateway Filters"]
    Filter --> Decision{{"Allowed?"}}
    Decision -->|"No"| Reject["Reject Request"]
    Decision -->|"Yes"| Route["Resolve Gateway Route"]
    Route --> HttpTarget["Forward HTTP Request"]
    Route --> SocketTarget["Open or Relay WebSocket"]
    SocketTarget --> Policy["Apply NATS and Session Policy"]
    Policy -->|"Allowed"| Relay["Relay Traffic"]
    Policy -->|"Denied"| Close["Close Session"]
```

## Configuration and Deployment

`GatewayApplication` does not hard-code environment-specific values. The runtime obtains configuration through Spring Boot configuration sources and the tenant deployment manifests. In the supplied repository ecosystem facts, gateway configuration includes service destinations for the authorization server, external API, OpenFrame API, OpenFrame client, and frontend.

The gateway also participates in the tenant deployment's shared infrastructure model. The broader service configuration uses the tenant namespace and connects gateway-facing services through Kubernetes service DNS names. Exact values should be changed in deployment configuration rather than in the Java entry point.

For the gateway service, verify configuration in:

- `configs/base/openframe-gateway.yml` for gateway route definitions.
- `manifests/tenant/values.yaml` for the deployed gateway image and service values.
- The OpenFrame OSS Library gateway service core for implementation-level gateway properties and filters.

The first two paths are repository configuration references; they are not additional documentation pages and therefore are intentionally not linked as Markdown documents.

## Class Structure

The class has no instance fields or business methods. Lombok's `@RequiredArgsConstructor` is present, but there are no required fields in the current class, so the generated constructor has no operational effect on startup.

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

## Operational Boundaries

### In Scope

- Starting the gateway JVM process.
- Creating the Spring Boot application context.
- Discovering gateway and shared infrastructure beans.
- Enabling the gateway runtime to serve HTTP and real-time traffic.
- Wiring the gateway service core with shared data and security components.

### Out of Scope

- Defining gateway routes directly in Java.
- Implementing authentication or authorization rules.
- Implementing WebSocket proxying or NATS subject validation.
- Persisting gateway domain data.
- Managing Kubernetes resources or external service lifecycle.

Those capabilities belong to the scanned gateway and shared packages or to deployment configuration.

## Failure Modes and Diagnostics

Because the module is a bootstrap boundary, failures generally occur during context construction rather than in the entry-point method itself. Typical categories include:

| Failure category | Likely location |
| --- | --- |
| Missing bean or incompatible bean definition | Scanned gateway, core, data, or security components |
| Invalid route or destination configuration | Gateway deployment configuration |
| Authentication or authorization startup failure | Security configuration or key material |
| Database or cache connectivity failure | Data configuration and deployment services |
| WebSocket or NATS relay failure | Gateway service core configuration and policy components |
| Port or Netty binding failure | Gateway runtime and environment configuration |

When diagnosing startup, first confirm that the expected configuration profile is active, required service destinations resolve, security keys are available, and all library versions are compatible with the tenant application's release.

## Dependency Summary

The application module is a tenant-side executable that assembles shared OpenFrame libraries. The most direct functional dependency is the OpenFrame gateway service core at version `7.0.11`. The broader tenant service also consumes shared security, data, core, API, client, external API, management, stream, and configuration libraries at the versions recorded in the repository dependency graph.

The gateway application publishes no public Java API of its own. Its operational output is a running gateway service and, through the release workflow, the gateway container image used by the tenant deployment.

## Related Components in This Module Tree

The following module-tree components are relevant to understanding the running gateway, but no unverified local documentation links are created:

- **Openframe Gateway Service Core** supplies gateway filters, WebSocket relay behavior, NATS policy, and gateway controllers.
- **Openframe Security Core** supplies shared JWT and security configuration used by the scanned security package.
- **Openframe Data Mongo Sync** and related data modules supply persistence infrastructure discovered under `com.openframe.data` when required by gateway integrations.
- **Openframe Authorization Server Applications**, **Openframe API Applications**, **Openframe Client Applications**, and **Openframe External API Applications** are downstream service applications addressed by the deployed gateway routes.

## Summary

Openframe Gateway Applications is a composition root, not a feature implementation. `GatewayApplication` starts Spring Boot and broadens component discovery to the gateway and shared platform packages. The resulting application context hosts the gateway service core, security integration, data infrastructure, proxy behavior, WebSocket relay, and NATS policy components. Deployment configuration then supplies the environment-specific routes and service destinations that make the gateway the entry point for OpenFrame HTTP and real-time traffic.
