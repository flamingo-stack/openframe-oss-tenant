# Openframe External Api Applications

The Openframe External Api Applications module is the Spring Boot entry point for the tenant's external API service. It creates the application context, enables Spring Boot auto-configuration, and discovers the external API implementation together with the shared data, core, API, and Kafka components.

The module is intentionally small: application startup is centralized in `ExternalApiApplication`, while controllers, DTOs, persistence adapters, security configuration, and integration behavior are supplied by the external API service and shared libraries.

Source: [ExternalApiApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-external-api/src/main/java/com/openframe/external/ExternalApiApplication.java)

## Purpose And Scope

Openframe External Api Applications provides the executable boundary for the external API service. Its responsibilities are:

- Define the Spring Boot application class.
- Start the service through `SpringApplication.run`.
- Enable component scanning for the external API package and shared OpenFrame packages.
- Assemble the service with shared data, core, API, and Kafka components.
- Produce the `com.openframe:openframe-external-api` service artifact, version `1.0.0-SNAPSHOT` in this repository's published-artifact metadata.

It does not implement endpoint behavior itself. The application class delegates that behavior to components discovered from the scanned packages and to the external API service-core library.

## Application Entry Point

`com.openframe.external.ExternalApiApplication` is the only application component listed for this module. It contains a conventional Java `main` method:

```java
@SpringBootApplication
@ComponentScan(basePackages = {
        "com.openframe.external",
        "com.openframe.data",
        "com.openframe.core",
        "com.openframe.api",
        "com.openframe.kafka"
})
public class ExternalApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(ExternalApiApplication.class, args);
    }
}
```

`@SpringBootApplication` combines Spring Boot configuration, component scanning, and auto-configuration for the application class. The explicit `@ComponentScan` broadens discovery beyond `com.openframe.external` so that shared service infrastructure is available in the same application context.

## Startup Flow

At startup, the JVM invokes the `main` method. Spring Boot then creates the application context, applies auto-configuration, scans the configured packages, and starts the embedded web runtime with the discovered external API components.

```mermaid
flowchart TD
    Start["JVM starts ExternalApiApplication"] --> Run["SpringApplication.run"]
    Run --> Boot["Spring Boot creates application context"]
    Boot --> Scan["Component scan"]
    Scan --> External["com.openframe.external"]
    Scan --> Data["com.openframe.data"]
    Scan --> Core["com.openframe.core"]
    Scan --> Api["com.openframe.api"]
    Scan --> Kafka["com.openframe.kafka"]
    External --> Context["External API service context"]
    Data --> Context
    Core --> Context
    Api --> Context
    Kafka --> Context
    Context --> Ready["Service ready"]
```

## Package Composition

The explicit scan configuration defines the composition boundary for this service.

| Package | Role In The Application Context |
|---|---|
| `com.openframe.external` | External API controllers, configuration, DTOs, and service-specific components. |
| `com.openframe.data` | Shared persistence configuration, repositories, documents, and data services. |
| `com.openframe.core` | Cross-cutting utilities, validation, Jackson compatibility, and shared service contracts. |
| `com.openframe.api` | Shared API contracts, services, data fetchers, processors, and domain-facing components. |
| `com.openframe.kafka` | Kafka-related integration components made available to the service. |

The scan list is an architectural contract. A component placed outside these packages is not automatically discovered by this entry point unless it is imported or registered through another configuration mechanism.

## Runtime Architecture

The application is a composition root rather than a domain layer. The external API service-core library supplies the externally facing API surface, while shared libraries provide cross-cutting and persistence capabilities.

```mermaid
flowchart LR
    Client["External API client"] --> App["Openframe External Api Applications"]
    App --> External["External API components"]
    App --> SharedApi["Shared API components"]
    App --> Data["Shared data components"]
    App --> Core["Shared core components"]
    App --> Kafka["Kafka integration components"]
    External --> Data
    External --> Core
    External --> SharedApi
    SharedApi --> Data
    SharedApi --> Core
    External --> Kafka
```

### External API Service Components

The upstream `openframe-external-api-service-core` library supplies the service implementation assembled by this application. Its indexed components include:

- `ExternalApiJacksonConfig` for external API JSON configuration.
- `OpenApiConfig` for OpenAPI-related service configuration.
- `ToolProxyHttpClientConfig` for tool proxy HTTP client configuration.
- `CustomerController`, `DeviceController`, `IntegrationController`, `KnowledgeBaseController`, `LogController`, `TicketController`, and `ToolController` for external API resource areas.
- External API DTOs for device filters and tags, knowledge-base operations, tickets, tools, and related responses.

These components are discovered because the service's external package is scanned and because the service consumes the external API service-core artifact at the pinned library release line `7.0.11`.

### Shared API And Data Components

The scanned `com.openframe.api` and `com.openframe.data` packages allow the external API controllers to reuse shared domain services and persistence infrastructure. The broader platform includes API controllers and data fetchers for devices, organizations, users, invitations, agent operations, and related resources, together with MongoDB repositories and tenant-aware data configuration.

The application class does not select individual controllers or repositories. Selection is package-based, so the effective runtime surface depends on the components present on the classpath and their Spring conditions.

### Cross-Cutting Components

The scanned `com.openframe.core` package provides common behavior such as validation, string handling, Jackson compatibility, and shared service contracts. Kafka components are also made available through `com.openframe.kafka`, enabling event or messaging integrations required by the assembled service.

## Request And Data Flow

A typical request enters through the external API web layer, is handled by a controller from the external API service-core library, and then uses shared API and data components to read or mutate tenant-scoped state.

```mermaid
sequenceDiagram
    participant Client as External API client
    participant App as Spring Boot application
    participant Controller as External API controller
    participant Service as Shared API service
    participant Data as Data repository
    participant Event as Kafka integration

    Client->>App: HTTP request
    App->>Controller: Route request to discovered controller
    Controller->>Service: Validate and execute operation
    Service->>Data: Read or persist tenant data
    Data-->>Service: Domain result
    Service-->>Controller: Service result
    Controller-->>Client: HTTP response
    Service->>Event: Publish or consume integration event when required
```

The exact endpoint paths and payload contracts are owned by the external API service-core components. This application module contributes the startup and discovery boundary, not endpoint-specific routing logic.

## Dependencies And Delivery

The service consumes the OpenFrame OSS Library at the pinned version `7.0.11`. Relevant upstream artifacts include `openframe-external-api-service-core`, `openframe-api-lib`, `openframe-api-service-core`, `openframe-core`, MongoDB data modules, Redis support, and security modules. The application therefore assembles behavior from both tenant-local code and reusable library code.

The repository publishes the external API service artifact as `com.openframe:openframe-external-api` at `1.0.0-SNAPSHOT` according to the generated ecosystem metadata. The release workflow also builds the container image `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-external-api`, and the tenant deployment chart consumes that image.

```mermaid
flowchart TD
    Source["Tenant source"] --> Build["Build openframe-external-api"]
    Library["OpenFrame OSS Library 7.0.11"] --> Build
    Build --> Artifact["Maven artifact"]
    Build --> Image["External API container image"]
    Image --> Chart["Tenant Helm deployment"]
    Chart --> Runtime["External API runtime"]
```

## Configuration Boundary

No application properties or environment variables are declared in `ExternalApiApplication` itself. Configuration is supplied through Spring Boot configuration and the scanned configuration components. In the assembled tenant deployment, shared configuration connects services to infrastructure such as MongoDB, Redis, Kafka, and other platform data services.

Operational configuration should therefore be reviewed in the service configuration and deployment manifests rather than added to the application class. The application class should remain focused on bootstrapping and package composition.

## Security And Tenant Isolation

The entry point does not define authentication or authorization rules directly. Security behavior is provided by the assembled API, security, and data components. Likewise, tenant isolation is implemented by the shared data and service infrastructure rather than by the `main` method.

This separation keeps the application class stable while allowing authentication, authorization, tenant-aware repositories, and API policies to evolve in their owning libraries or service packages.

## Extension Guidance

When adding a component needed by the external API service:

1. Place it under one of the explicitly scanned package roots, or register it through a configuration class already discovered by Spring.
2. Keep endpoint and DTO behavior in the external API service layer rather than in the application class.
3. Reuse shared API, core, data, and Kafka abstractions where they already provide the required behavior.
4. Verify that new beans do not create duplicate registrations with components supplied by the pinned library version.
5. Test startup as well as the affected API flow, because component-scan changes can affect the complete application context.

## Limitations And Observability

The application class has no custom startup logging, health checks, retry policy, or shutdown handler in the provided source. Those concerns are expected to come from Spring Boot auto-configuration and the scanned service libraries.

For diagnosis, distinguish between:

- **Startup failures**, such as missing dependencies, invalid configuration, or bean conflicts.
- **Discovery failures**, where a component is outside the scanned packages or is excluded by a Spring condition.
- **Service failures**, where a discovered controller or service cannot access its configured data or messaging dependency.

## Summary

Openframe External Api Applications is the composition root for the tenant's external API service. `ExternalApiApplication` starts Spring Boot and explicitly scans the external API, data, core, API, and Kafka package trees. The resulting application context combines tenant-local startup code with the OpenFrame OSS Library's API, persistence, security, and integration components, producing the deployable external API service.