# Openframe Client App

The Openframe Client App module is the Spring Boot entry point for the OpenFrame client service. Its responsibility is intentionally small: it starts the application, enables Spring Boot auto-configuration, and defines the component-scan boundary for the client runtime.

The application assembles client functionality from the `com.openframe.client` package and shared OpenFrame libraries under `com.openframe.data`, `com.openframe.core`, `com.openframe.security`, and `com.openframe.kafka.producer`. The service consumes the OpenFrame Client Core library at version `7.0.11`, which supplies the client controllers, listeners, schedulers, services, models, and platform integrations used after startup.

## Purpose And Scope

Openframe Client App provides the executable composition root for the OpenFrame client service. It does not define business endpoints or client workflows itself. Instead, `ClientApplication` establishes the Spring application context in which those capabilities are discovered and initialized.

The module has three primary responsibilities:

- Start a Spring application through `SpringApplication.run`.
- Discover application and library components from the explicitly listed base packages.
- Prevent the Cassandra health indicator from being registered by this service.

The module contains one application component:

| Component | Role |
| --- | --- |
| `com.openframe.client.ClientApplication` | Spring Boot main class and component-scan configuration |

## Runtime Architecture

The application sits at the boundary between the deployable client service and the reusable OpenFrame libraries. The entry point contributes composition and startup policy, while the scanned packages contribute runtime behavior.

```mermaid
flowchart LR
    Launcher["Java Process"] --> Main["ClientApplication"]
    Main --> Boot["Spring Boot Application Context"]
    Boot --> Client["com.openframe.client"]
    Boot --> Data["com.openframe.data"]
    Boot --> Core["com.openframe.core"]
    Boot --> Security["com.openframe.security"]
    Boot --> Kafka["com.openframe.kafka.producer"]
    Boot -.->|"Excluded"| Cassandra["CassandraHealthIndicator"]
```

### Application Composition Boundary

`ClientApplication` uses an explicit `@ComponentScan` rather than relying only on the package of the application class. This makes the service boundary visible in the source and allows the executable application to assemble components that live outside `com.openframe.client`.

The scan includes:

- `com.openframe.client`: client-specific controllers, listeners, services, schedulers, and configuration.
- `com.openframe.data`: data access, persistence support, and shared data services used by the client.
- `com.openframe.core`: common utilities and cross-cutting application support.
- `com.openframe.security`: security configuration and authentication support.
- `com.openframe.kafka.producer`: Kafka producer integration used by client-side publishing paths.

The scan excludes `CassandraHealthIndicator`. This is a deliberate application-level override: Cassandra health reporting is not registered in the client service even though the broader data namespace is scanned.

## Startup Flow

The only executable method is `ClientApplication.main`. It delegates to Spring Boot, which creates and refreshes the application context. Component discovery and auto-configuration then initialize the client runtime.

```mermaid
sequenceDiagram
    participant JVM as Java Process
    participant App as ClientApplication
    participant Spring as SpringApplication
    participant Context as Application Context
    participant Client as Client Components

    JVM->>App: Invoke main(args)
    App->>Spring: run(ClientApplication.class, args)
    Spring->>Context: Create and configure context
    Context->>Context: Apply Spring Boot auto-configuration
    Context->>Client: Scan configured packages
    Context-->>Spring: Context refreshed
    Spring-->>App: Application running
```

The effective sequence is:

1. The JVM invokes `main` with the process arguments.
2. `SpringApplication.run` creates the Spring Boot application runtime.
3. `@SpringBootApplication` enables component scanning, auto-configuration, and configuration-property support supplied by Spring Boot.
4. The explicit scan discovers components in the five configured package roots.
5. The exclusion filter prevents `CassandraHealthIndicator` from being registered.
6. The context is refreshed and the client service begins serving its configured workloads.

## Component Relationships

The application class is a composition root, not a service layer. Its relationships are therefore package-level rather than method-level:

```mermaid
flowchart TD
    App["ClientApplication"] -->|"Scans"| ClientPkg["Client Runtime Components"]
    App -->|"Scans"| DataPkg["Data Components"]
    App -->|"Scans"| CorePkg["Core Components"]
    App -->|"Scans"| SecurityPkg["Security Components"]
    App -->|"Scans"| KafkaPkg["Kafka Producer Components"]
    App -->|"Filters"| Health["CassandraHealthIndicator"]
    ClientPkg --> Runtime["Controllers, Listeners, Services, Schedulers"]
    DataPkg --> Persistence["Repositories And Data Services"]
    SecurityPkg --> Auth["Authentication And Security"]
    KafkaPkg --> Events["Client Event Publishing"]
```

The client behavior assembled by this boundary is primarily supplied by the OpenFrame Client Core library. That library contains the client-side domain models, registration and authentication services, remote-access handling, tool operations, platform abstractions, logging, metrics, update processing, and NATS/Kafka-related integrations represented in the module tree.

## Library And Service Dependencies

### OpenFrame Client Core

Openframe Client App consumes the `com.openframe.oss:openframe-client-core` Maven artifact at version `7.0.11`. The application package scan exposes the library's client components through the `com.openframe.client` namespace. The library supplies the bulk of the running service, including:

- Agent authentication, registration, deregistration, and token refresh.
- Client configuration and initial configuration processing.
- Device and machine inventory reporting.
- Heartbeats, timezone, hostname, operating-system, and client-information publication.
- Command execution and tool installation, update, connection, restart, and removal workflows.
- Remote-access mode management.
- Package adoption and package update processing.
- NATS connection and message publication.
- Logging, log shipping, rotation, and metrics support.
- Platform-specific installation, permissions, process, service, update, and filesystem operations.
- Doctor checks and healing routines for client diagnostics.

These capabilities are not implemented in `ClientApplication`; they become available because their components are discovered during context initialization.

### Shared OpenFrame Packages

The explicit scan also assembles shared capabilities from the following package families:

| Package family | Contribution to the client runtime |
| --- | --- |
| `com.openframe.data` | Shared data and persistence components |
| `com.openframe.core` | Common utilities and cross-cutting infrastructure |
| `com.openframe.security` | Security and authentication integration |
| `com.openframe.kafka.producer` | Kafka event-production support |

The source component does not declare individual beans from these packages. Their concrete configuration, conditional behavior, and external connections are supplied by the corresponding libraries and application configuration.

## Health Indicator Exclusion

The component scan excludes `CassandraHealthIndicator` using an assignable-type filter. This means that matching implementations are omitted from component discovery even though the `com.openframe.data` package is included.

This exclusion has an important boundary effect:

- It does not remove all Cassandra-related classes from the classpath.
- It does not disable unrelated data components.
- It specifically prevents the Cassandra health indicator from participating in this application's health reporting.

The exclusion should be preserved when changing the scan configuration unless the client service is intentionally redesigned to depend on Cassandra health checks.

## Configuration And Environment

`ClientApplication` does not declare properties, profiles, ports, routes, credentials, or datasource URLs. Those concerns are external to the entry point and are provided through Spring configuration and the scanned application/library components.

When diagnosing startup behavior, inspect the client service configuration and the OpenFrame Client Core components rather than expecting configuration logic in this class. In particular, the entry point alone does not establish:

- Authentication endpoints or token settings.
- NATS or Kafka connection details.
- MongoDB, Redis, or other data-source settings.
- Platform-specific directories and permissions.
- Scheduling intervals or retry policies.
- Client registration or remote-access behavior.

## Failure And Operational Considerations

Because startup is delegated to Spring Boot, failures in component construction, configuration binding, dependency resolution, or external-client initialization can prevent the application context from refreshing. The entry point does not catch or transform startup exceptions.

Useful operational checks include:

1. Confirm that the required OpenFrame Client Core and shared library versions are available to the build and runtime.
2. Verify that configuration required by scanned components is present before starting the service.
3. Check that the package scan has not been narrowed in a way that removes required client components.
4. Confirm that the Cassandra health indicator remains excluded if Cassandra is not an intended client-service dependency.
5. Review client diagnostics and logging components supplied by OpenFrame Client Core when the context starts successfully but a client workflow fails later.

## Extension Guidelines

Changes to `ClientApplication` affect the complete client runtime because this class controls the application context boundary. Follow these guidelines when modifying it:

- Add a package to `basePackages` only when the service is intended to own and initialize components from that package.
- Prefer library or feature-level configuration for behavior changes instead of adding business logic to the main class.
- Preserve explicit exclusions that prevent incompatible infrastructure components from being initialized.
- Avoid registering duplicate beans in the entry point when the scanned libraries already provide the required component.
- Keep `main` as a thin delegation method so startup remains compatible with Spring Boot tooling and deployment environments.

## Source Component

The implementation is located at `openframe/services/openframe-client/src/main/java/com/openframe/client/ClientApplication.java` and contains:

- The `ClientApplication` class.
- The `main` method that invokes Spring Boot.
- The `@SpringBootApplication` declaration.
- The explicit component-scan package list.
- The Cassandra health-indicator exclusion filter.

## Summary

Openframe Client App is the executable composition root for the OpenFrame client service. It contributes no standalone business workflow; instead, it starts Spring Boot and assembles client, data, core, security, and Kafka producer components. The explicit package boundary and Cassandra health-indicator exclusion are the key design decisions in the module. Most runtime behavior comes from the OpenFrame Client Core library and the shared OpenFrame packages discovered during startup.
