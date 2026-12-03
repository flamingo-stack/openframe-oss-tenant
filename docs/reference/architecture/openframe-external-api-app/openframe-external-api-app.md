# Openframe External Api App

The Openframe External Api App is the Spring Boot entry point for OpenFrame's external-facing API service. It assembles the external API service implementation with shared data, core, API, and Kafka components, then starts them as one application process.

The application itself is intentionally small. Its primary responsibility is composition: declaring the Spring Boot application, selecting the packages that participate in component scanning, and delegating lifecycle management to Spring Boot.

## Purpose And Responsibilities

The Openframe External Api App provides the runtime boundary for the external API service. It is responsible for:

- Starting a Spring application through `SpringApplication.run`.
- Enabling Spring Boot auto-configuration with `@SpringBootApplication`.
- Discovering external API controllers and configuration under `com.openframe.external`.
- Discovering shared persistence, domain, API, and messaging components under `com.openframe.data`, `com.openframe.core`, `com.openframe.api`, and `com.openframe.kafka`.
- Creating the service process that is packaged and deployed as the `openframe-external-api` application.

Business operations, request models, persistence behavior, authentication, and external API route mappings are supplied by the scanned libraries and packages rather than implemented in `ExternalApiApplication` itself.

## Entry Point

The entry point is `com.openframe.external.ExternalApiApplication`.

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

`@SpringBootApplication` combines Spring Boot configuration, component scanning, and auto-configuration. The explicit `@ComponentScan` broadens discovery beyond the application package so that the service can assemble shared OpenFrame modules in the same process.

## Architecture Overview

The application is a composition root rather than a standalone domain layer. The external API package supplies the service-facing controllers and API-specific configuration, while the shared packages provide cross-cutting infrastructure and domain capabilities.

```mermaid
flowchart TD
    Launcher["JVM Process Launcher"] --> EntryPoint["ExternalApiApplication"]
    EntryPoint --> Boot["Spring Boot Auto-Configuration"]
    EntryPoint --> Scan["Explicit Component Scan"]
    Scan --> External["com.openframe.external"]
    Scan --> Data["com.openframe.data"]
    Scan --> Core["com.openframe.core"]
    Scan --> Api["com.openframe.api"]
    Scan --> Kafka["com.openframe.kafka"]
    External --> Controllers["External API Controllers"]
    Data --> Persistence["Tenant-Aware Data Access"]
    Core --> CrossCutting["Shared Core Services"]
    Api --> DomainApi["API Domain Services And DTOs"]
    Kafka --> Messaging["Kafka Integration"]
    Controllers --> Persistence
    Controllers --> DomainApi
    Controllers --> CrossCutting
    Controllers --> Messaging
```

## Component Scan Boundaries

### External Package

The `com.openframe.external` package is the application-owned boundary. The external API service core contributes controllers such as customer, device, integration, knowledge base, log, ticket, and tool controllers, along with OpenAPI and HTTP-client configuration. These components define the external API surface that this application hosts.

The application module does not duplicate those controllers. It makes them available by scanning the package where the service implementation is assembled.

### Data Package

The `com.openframe.data` package supplies shared data infrastructure. Relevant capabilities include MongoDB documents and repositories, tenant isolation, device and organization persistence, ticket and tool-agent persistence, and reactive or synchronous data access where required by the service implementation.

The external API therefore runs with the same persistence and tenant-boundary conventions as the other OpenFrame services that consume these shared data modules.

### Core Package

The `com.openframe.core` package supplies shared platform behavior, including validation, JSON compatibility, email-policy support, asset URL handling, and general-purpose utilities. These components support consistent behavior at the service boundary without placing those concerns in the application bootstrap class.

### API Package

The `com.openframe.api` package supplies shared API contracts and domain services. It includes DTOs and services for organizations, devices, tickets, knowledge bases, logs, software, vulnerabilities, and related RMM operations. The external controllers can use these contracts to expose domain data without creating a second set of incompatible models.

### Kafka Package

The `com.openframe.kafka` package supplies messaging integration discovered by the application context. The deployed external API configuration declares Kafka and NATS service endpoints for the OpenFrame environment. The application bootstrap does not create producers or consumers directly; those are created by the scanned configuration and service components when applicable.

## Startup Flow

The startup sequence is straightforward:

1. The JVM invokes `ExternalApiApplication.main`.
2. `SpringApplication.run` creates the Spring application context.
3. Spring Boot applies auto-configuration based on the runtime classpath and application configuration.
4. The explicit component scan discovers beans in the five configured package roots.
5. External API controllers, shared services, repositories, configuration, and messaging infrastructure are registered.
6. The embedded web runtime starts and the service begins accepting requests after successful context initialization.

```mermaid
sequenceDiagram
    participant Runtime as JVM Runtime
    participant App as ExternalApiApplication
    participant Boot as Spring Boot
    participant Context as Application Context
    participant Api as External API Controllers
    participant Stores as Data And Messaging Services
    Runtime->>App: Invoke main(args)
    App->>Boot: SpringApplication.run
    Boot->>Context: Create and configure context
    Context->>Context: Scan external, data, core, api, and kafka packages
    Context->>Api: Register controller beans
    Context->>Stores: Register infrastructure beans
    Context-->>Boot: Context initialized
    Boot-->>Runtime: Service ready
```

## Request And Data Flow

At runtime, requests enter through the external API web layer. Controller behavior is implemented by the external API service core and delegates to shared API services, core utilities, and data repositories. Domain data is persisted or read through the configured data modules, while messaging-related operations use the Kafka integration discovered in the same context.

The exact HTTP paths and payload contracts belong to the external API service core. This application module supplies the process in which those contracts execute; it does not define route mappings itself.

```mermaid
flowchart LR
    Client["External API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Web["External API Web Layer"]
    Web --> Service["Shared API And Domain Services"]
    Service --> Mongo["MongoDB Data Access"]
    Service --> Redis["Redis Support"]
    Service --> Stream["Kafka And NATS Integration"]
    Service --> ExternalSystems["External Integrations"]
```

The gateway is configured to route `/api-docs/**` traffic to the external API service. Other application traffic is routed to the API, client, authorization, or frontend services according to the deployment configuration. The external API application should therefore be considered a backend service behind the gateway, not the public routing layer itself.

## Functional Areas Hosted By The Application

The scanned external API service core contributes the following functional areas:

- **Customer operations:** Customer-oriented API behavior and related organization data.
- **Device operations:** Device lookup, filtering, tagging, and device-related actions.
- **Integration operations:** Integration-facing endpoints and service coordination.
- **Knowledge base operations:** Article, folder, attachment, archive, and tag workflows.
- **Log operations:** Device and service log access through shared log-query services.
- **Ticket operations:** Ticket creation, assignment, filtering, attachments, and status-related workflows.
- **Tool operations:** Tool-oriented API behavior and proxy HTTP-client support.
- **API documentation:** OpenAPI configuration supplied by the external API service core.

These areas are implemented by library components at the pinned OpenFrame OSS Library version. The tenant application contributes the executable composition and deployment packaging.

## Runtime Dependencies

The repository consumes the OpenFrame OSS Library artifacts at version `7.0.11`. The most directly relevant artifacts for this application are:

- `openframe-external-api-service-core`, which supplies external controllers, configuration, and external API DTOs.
- `openframe-api-lib`, which supplies shared API contracts and domain services.
- `openframe-api-service-core`, which supplies shared API configuration, controllers, data fetchers, and domain orchestration.
- `openframe-core`, which supplies validation and shared utilities.
- `openframe-data-mongo-common`, `openframe-data-mongo-sync`, and `openframe-data-mongo-reactive`, which supply persistence models and repositories.
- `openframe-data-redis`, which supplies Redis configuration and cache support.
- `openframe-security-core` and `openframe-security-oauth`, which supply shared security and OAuth-related infrastructure when included in the runtime composition.
- `openframe-stream-service-core`, where stream-related event processing is required by the assembled service.

The application also participates in the repository's service packaging and deployment model as the `com.openframe:openframe-external-api` Maven artifact at version `1.0.0-SNAPSHOT`.

## Infrastructure And Configuration

The deployed tenant configuration provides the external API with shared infrastructure endpoints. The documented environment includes:

- MongoDB for primary document persistence.
- Redis Cluster for caching and distributed data support.
- Cassandra for supported wide-column data access.
- Apache Pinot for analytics or query workloads exposed through shared services.
- Kafka for event and message integration.
- NATS for service messaging and agent-oriented communication.

The external API-specific configuration declares Kafka and NATS endpoints. Shared application configuration declares the common MongoDB, Redis, Cassandra, and Pinot endpoints. Actual bean activation depends on the classpath and profile-specific configuration used for a deployment.

```mermaid
flowchart TD
    ExternalApp["Openframe External Api App"] --> SharedConfig["Shared Application Configuration"]
    SharedConfig --> Mongo["MongoDB"]
    SharedConfig --> Redis["Redis Cluster"]
    SharedConfig --> Cassandra["Cassandra"]
    SharedConfig --> Pinot["Apache Pinot"]
    ExternalConfig["External API Configuration"] --> Kafka["Kafka"]
    ExternalConfig --> Nats["NATS"]
    ExternalApp --> ExternalConfig
```

## Security And Tenant Boundaries

The application inherits security and tenancy behavior from the shared OpenFrame components that it scans. The bootstrap class does not implement authentication or authorization logic, but it ensures the packages containing those integrations can participate in the application context.

Operationally, requests normally arrive through the OpenFrame Gateway, which provides the service routing boundary. The external API controllers and shared services then apply the configured authentication, authorization, and tenant-aware data access rules. Persistence components must preserve tenant isolation when reading or mutating organization, device, ticket, knowledge base, and tool-agent data.

## Deployment Relationship

The application is published as the `openframe-external-api` service image and is deployed as part of the tenant chart alongside the other OpenFrame services. The gateway routes API documentation requests to this service, while the service itself consumes the shared tenant infrastructure described above.

```mermaid
flowchart LR
    Release["Release Workflow"] --> Image["openframe-external-api Image"]
    Image --> Chart["Tenant Deployment Chart"]
    Chart --> Pod["External API Pod"]
    Pod --> Gateway["OpenFrame Gateway"]
    Pod --> DataServices["Tenant Data Services"]
    Pod --> MessageServices["Tenant Messaging Services"]
```

## Extension And Maintenance Guidance

Changes to `ExternalApiApplication` should be kept limited to application composition concerns. Before changing the scan roots or annotations, verify the following:

- The new package contains Spring-managed components that must be instantiated in this process.
- The package does not introduce duplicate beans already supplied by another scanned module.
- The required dependency is present in the application runtime classpath.
- Configuration properties and deployment endpoints exist for any newly enabled infrastructure.
- Security and tenant isolation behavior remains consistent with the shared service components.

New external API behavior should normally be implemented in the external API service core or its shared API modules. The application entry point should remain a stable, thin bootstrap layer.

## Operational Failure Points

Because this module is a composition root, failures commonly occur during context initialization rather than inside the entry-point method. Typical causes include:

- A missing required configuration property.
- An unavailable MongoDB, Redis, Cassandra, Pinot, Kafka, or NATS dependency.
- A bean-definition conflict introduced by a newly scanned package.
- Incompatible versions among the OpenFrame OSS Library artifacts.
- Security or tenant configuration that prevents shared controllers or repositories from initializing.
- A failed external integration client configuration.

A successful call to `SpringApplication.run` requires the entire assembled context to initialize. Consequently, diagnosing startup failures should begin with the first bean or configuration error in the application logs, then continue into the owning shared module.

## Summary

The Openframe External Api App is the executable composition layer for OpenFrame's external API. `ExternalApiApplication` starts Spring Boot and explicitly scans external API, data, core, API, and Kafka packages. The resulting process hosts external controllers and shared domain capabilities, connects to tenant infrastructure, and is deployed behind the OpenFrame Gateway as the `openframe-external-api` service.
