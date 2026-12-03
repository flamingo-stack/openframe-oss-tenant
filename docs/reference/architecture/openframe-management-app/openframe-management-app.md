# Openframe Management App

## Purpose

The Openframe Management App is the Spring Boot entry point for the management service in the Openframe OSS Tenant distribution. It starts the management process, enables component discovery for management and shared data functionality, and contributes the distribution-specific JetStream stream policy.

The module is intentionally small because most management behavior is supplied by the pinned `openframe-management-service-core` library and its supporting OpenFrame libraries. The application module assembles those capabilities into a runnable service rather than implementing management workflows itself.

## Responsibilities

The Openframe Management App has two direct responsibilities:

1. **Application startup** — `ManagementApplication` launches Spring Boot and defines the component-scan boundary for management, data, and core components.
2. **Stream customization** — `NoAdditionalStreamConfigurationProvider` declares that this distribution contributes no additional JetStream streams beyond the streams created by the management service's standard initializer.

## Architecture Overview

```mermaid
flowchart TD
    Start["Management Application Startup"] --> Boot["Spring Boot Application Context"]
    Boot --> Management["Management Components"]
    Boot --> Data["Shared Data Components"]
    Boot --> Core["Shared Core Components"]
    Boot --> Initializer["Management Service Initializers"]
    Initializer --> Provider["No Additional Stream Configuration Provider"]
    Provider --> Empty["No Extra JetStream Streams"]
    Initializer --> Standard["Standard NATS Stream Configuration"]
    Standard --> Streams["Management Service Streams"]
```

## Application Bootstrap

`ManagementApplication` is annotated with `@SpringBootApplication`, so Spring Boot uses it as the application configuration and startup anchor. Its `main` method delegates to `SpringApplication.run`, which creates the application context and starts the management service.

The explicit component scan covers three package roots:

- `com.openframe.management` — management controllers, services, initializers, schedulers, and other management-specific components.
- `com.openframe.data` — shared persistence, repository, data-access, and data-integration components.
- `com.openframe.core` — shared utility, validation, and infrastructure components.

The scan excludes `CassandraHealthIndicator`. This keeps the management application from registering that health indicator through the shared data package scan. The exclusion is an application-composition decision: the management service can use the shared data package without automatically enabling that Cassandra health-check component.

## Startup Flow

```mermaid
sequenceDiagram
    participant JVM as "Java Process"
    participant App as "Management Application"
    participant Boot as "Spring Boot"
    participant Context as "Application Context"
    participant Init as "Management Initializers"

    JVM->>App: Invoke main
    App->>Boot: Run ManagementApplication
    Boot->>Context: Scan management, data, and core packages
    Context->>Context: Exclude CassandraHealthIndicator
    Context->>Init: Create initializer components
    Init->>Init: Request additional stream configurations
    Init-->>Context: Return empty additional stream list
    Context-->>Boot: Complete application startup
    Boot-->>JVM: Management service is running
```

## JetStream Stream Policy

`NoAdditionalStreamConfigurationProvider` is a Spring `@Component` implementing `AdditionalStreamConfigurationProvider`. Its `provide` method returns `List.of()`, meaning the tenant distribution contributes no extra `StreamConfiguration` objects.

This does not disable JetStream or remove the management service's normal stream setup. The class documentation states that the standard `NatsStreamConfigurationInitializer` remains responsible for the streams required by the service. The provider only supplies the extension point's distribution-specific answer: there are no additional streams for this build.

The resulting policy is:

```mermaid
flowchart LR
    Initializer["NATS Stream Configuration Initializer"] --> Provider["Additional Stream Configuration Provider"]
    Provider --> Decision{"Additional Streams?"}
    Decision -->|"No"| Standard["Use Standard Management Streams"]
    Decision -->|"Yes"| Extend["Merge Distribution Streams"]
    NoExtra["NoAdditionalStreamConfigurationProvider"] --> Provider
    NoExtra --> Decision
```

In this distribution, the `No` branch is always selected because the provider returns an empty immutable list.

## Artifact and Deployment Identity

The application is packaged as the `openframe-management` service artifact at version `1.0.0-SNAPSHOT`. Release automation also produces the container image `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-management`. The tenant Helm deployment consumes that image for the management workload.

These packaging and deployment identities belong to the repository delivery configuration. They do not change the application class's startup responsibilities.

## Dependency Composition

The application depends on the shared management service implementation supplied by the `openframe-management-service-core` artifact. The pinned ecosystem metadata identifies that artifact as version `7.0.11` from the OpenFrame OSS Library. That library supplies the management configuration, scheduled jobs, controllers, initializers, operating-system update enrichment, package-catalog synchronization, and related service components used at runtime.

The application also composes shared data and core packages through its component scan. In the tenant distribution, the broader runtime is configured around MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS. The management service specifically uses Kafka and NATS through its service configuration, while the application class itself does not create those clients directly.

The application boundary can be summarized as follows:

```mermaid
flowchart LR
    App["Openframe Management App"] --> Mgmt["openframe-management-service-core 7.0.11"]
    App --> Data["Shared Data Components"]
    App --> Core["Shared Core Components"]
    Mgmt --> Nats["NATS and JetStream"]
    Mgmt --> Kafka["Kafka"]
    Mgmt --> Persistence["Configured Persistence Services"]
```

## Component Reference

### `ManagementApplication`

**Source:** `openframe/services/openframe-management/src/main/java/com/openframe/management/ManagementApplication.java`

`ManagementApplication` is the executable Spring Boot configuration class. Its behavior is limited to application assembly:

- Declares the application as a Spring Boot application.
- Starts the application from `main`.
- Scans management, data, and core package roots.
- Excludes `CassandraHealthIndicator` from component discovery.

It does not expose a controller endpoint, perform business processing, or manage external connections directly.

### `NoAdditionalStreamConfigurationProvider`

**Source:** `openframe/services/openframe-management/src/main/java/com/openframe/management/initializer/NoAdditionalStreamConfigurationProvider.java`

`NoAdditionalStreamConfigurationProvider` is the tenant-specific implementation of `AdditionalStreamConfigurationProvider`. It is registered as a Spring component and returns an empty list from `provide`.

Its purpose is to make the absence of distribution-specific AI chat streams explicit. This is preferable to leaving the extension point unimplemented because the management initializer can use the same provider contract in distributions that do need additional streams.

## Runtime Behavior

At runtime, the application follows this sequence:

1. The JVM invokes `ManagementApplication.main`.
2. Spring Boot creates the application context.
3. Component scanning discovers management, data, and core beans.
4. `CassandraHealthIndicator` is omitted from the scanned bean set.
5. Management-service initializers configure their standard resources.
6. The additional-stream provider returns an empty list.
7. The service starts with its standard management streams and configured infrastructure clients.

No endpoint, scheduler, persistence repository, or message handler is declared directly in this module. Those capabilities belong to the composed management-service and shared library modules.

## Configuration Boundaries

Configuration is split between this application module and the libraries it assembles:

- **Application boundary:** package scanning, Spring Boot startup, and component exclusions.
- **Management library boundary:** management controllers, schedulers, initializers, stream setup, package catalog synchronization, and operating-system update enrichment.
- **Shared data boundary:** persistence configuration, repositories, data documents, and tenant-aware data access.
- **Shared core boundary:** cross-service utilities and infrastructure support.
- **Deployment boundary:** service configuration supplies environment-specific connection details for Kafka, NATS, and persistence systems.

This separation keeps the tenant application thin and allows the reusable management implementation to evolve independently from the distribution's startup policy.

## Operational Considerations

- Verify that the management service's external dependencies are available before startup, especially NATS, Kafka, and the configured persistence services.
- Treat the Cassandra health-indicator exclusion as intentional. Re-enabling it changes the health model of the application and should be accompanied by an explicit configuration decision.
- Do not expect this module to create additional JetStream streams. Additions belong in another `AdditionalStreamConfigurationProvider` implementation or in the standard management initializer, depending on whether the streams are distribution-specific or common to all deployments.
- When troubleshooting startup, begin with Spring component discovery and initializer execution before investigating management business logic, because the application module primarily controls assembly.

## Scope and Extension Points

The module has two practical extension points:

1. **Component composition:** adjust the application scan or exclusions when the tenant needs a different set of shared beans.
2. **Additional stream configuration:** provide a different `AdditionalStreamConfigurationProvider` when the distribution needs streams beyond the standard management set.

Changes to management endpoints, scheduled operations, data access, or event processing should be made in the corresponding shared library module rather than in this application bootstrap module.
