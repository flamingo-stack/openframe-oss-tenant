# Openframe Client Applications

The Openframe Client Applications module is the Spring Boot application entry point for the OpenFrame client service. Its single application class starts the service, enables Spring Boot auto-configuration, defines the package scan boundary, and prevents the Cassandra health indicator from being registered in this application.

The application assembles client-service functionality from the `com.openframe.client` package together with shared data, core, security, and Kafka producer packages. The resulting process is packaged and deployed as the OpenFrame client service, including the `openframe-client` Maven artifact and the `openframe-client` container image published by this repository.

## Source Component

The module contains one application component:

- `ClientApplication` — the executable Spring Boot entry point.

[View `ClientApplication.java` in the repository](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-client/src/main/java/com/openframe/client/ClientApplication.java)

## Responsibilities

`ClientApplication` has four responsibilities:

1. Declare the class as a Spring Boot application through `@SpringBootApplication`.
2. Define the component-scan boundary for client, data, core, security, and Kafka producer components.
3. Exclude `CassandraHealthIndicator` from component scanning for this service.
4. Delegate process startup to `SpringApplication.run` from `main`.

It does not implement client business operations itself. Those operations are supplied by the scanned components and their dependencies, such as client controllers, listeners, schedulers, services, persistence adapters, and security configuration.

## Architecture Overview

The application is a composition root: it binds the client service to shared platform capabilities at startup.

```mermaid
flowchart TD
    Entry["ClientApplication.main"] --> Boot["SpringApplication.run"]
    Boot --> Scan["Spring Boot component scanning"]
    Scan --> Client["com.openframe.client"]
    Scan --> Data["com.openframe.data"]
    Scan --> Core["com.openframe.core"]
    Scan --> Security["com.openframe.security"]
    Scan --> Kafka["com.openframe.kafka.producer"]
    Scan --> Exclude["Exclude CassandraHealthIndicator"]
    Client --> Runtime["OpenFrame client service context"]
    Data --> Runtime
    Core --> Runtime
    Security --> Runtime
    Kafka --> Runtime
```

### Application Boundary

The explicit scan list establishes the application boundary:

| Package | Role in the client application |
| --- | --- |
| `com.openframe.client` | Client-service controllers, listeners, services, schedulers, and related configuration. |
| `com.openframe.data` | Shared data access, persistence, device, delivery, and data integration components. |
| `com.openframe.core` | Shared platform utilities, contracts, validation, and common services. |
| `com.openframe.security` | Security configuration and authentication-related infrastructure. |
| `com.openframe.kafka.producer` | Kafka producer components used to publish client-service events or messages. |

The scan is intentionally explicit rather than relying only on the package of `ClientApplication`. This allows the service to assemble components owned by shared libraries while keeping the application startup definition in the tenant repository.

## Startup Lifecycle

The `main` method passes the application class and command-line arguments to Spring Boot. Spring Boot then creates the application context, applies auto-configuration, scans the declared packages, and starts the embedded service runtime.

```mermaid
sequenceDiagram
    participant JVM
    participant App as ClientApplication
    participant Boot as Spring Boot
    participant Context as Application Context
    participant Services as Client Service Components

    JVM->>App: Invoke main(args)
    App->>Boot: SpringApplication.run(ClientApplication, args)
    Boot->>Context: Create and configure context
    Context->>Context: Scan declared packages
    Context->>Context: Skip CassandraHealthIndicator
    Context->>Services: Register eligible components
    Services-->>Context: Provide beans and infrastructure
    Context-->>Boot: Application context ready
    Boot-->>JVM: Start client service
```

## Component Scanning And Exclusions

The `@ComponentScan` declaration includes five base packages and one assignable-type exclusion. The exclusion applies to `CassandraHealthIndicator`, so that class is not registered through this scan even if it is available in the data dependency set.

This is an application-specific composition decision. It does not remove Cassandra classes from the classpath, change Cassandra repositories, or disable unrelated health indicators. It only excludes the specified health-indicator type from the component scan performed by this application.

```java
@SpringBootApplication
@ComponentScan(
    basePackages = {
        "com.openframe.data",
        "com.openframe.client",
        "com.openframe.core",
        "com.openframe.security",
        "com.openframe.kafka.producer"
    },
    excludeFilters = {
        @ComponentScan.Filter(
            type = FilterType.ASSIGNABLE_TYPE,
            classes = CassandraHealthIndicator.class
        )
    }
)
public class ClientApplication {
    public static void main(String[] args) {
        SpringApplication.run(ClientApplication.class, args);
    }
}
```

## Runtime Relationships

The application entry point connects tenant-specific client code to shared OpenFrame libraries. The client service can therefore use shared models, persistence infrastructure, security components, and messaging producers without duplicating their bootstrap logic.

```mermaid
flowchart LR
    App["ClientApplication"] --> ClientRuntime["Client service components"]
    ClientRuntime --> SharedData["Shared data components"]
    ClientRuntime --> SharedCore["Shared core components"]
    ClientRuntime --> SharedSecurity["Shared security components"]
    ClientRuntime --> KafkaProducer["Kafka producer components"]
    SharedData --> Mongo["MongoDB and data services"]
    SharedData --> Redis["Redis and cache services"]
    KafkaProducer --> Kafka["Kafka"]
    SharedSecurity --> Auth["Authentication and authorization"]
```

The external resources shown in this diagram represent integration roles implied by the selected package boundaries and the repository's service configuration. Connection details are configured outside `ClientApplication`; the class itself contains no hostnames, credentials, ports, or resource lifecycle code.

## Deployment Context

The repository publishes the client service as part of the OpenFrame tenant platform. The application class is compiled into the `openframe-client` service, while deployment configuration determines how the process is exposed and which backing services it reaches.

At the repository level, the client service participates in the following delivery path:

```mermaid
flowchart TD
    Source["OpenFrame tenant source"] --> Build["Build openframe-client"]
    Build --> Artifact["Maven artifact openframe-client"]
    Build --> Image["Container image openframe-client"]
    Image --> Chart["Tenant deployment chart"]
    Chart --> Runtime["OpenFrame client workload"]
```

The application entry point is therefore the first code-level boundary for the client workload, while configuration and deployment manifests provide the environment-specific runtime settings.

## Configuration Considerations

`ClientApplication` does not declare configuration properties directly. Configuration is expected to be supplied by Spring Boot configuration sources and the scanned configuration components. When changing the scan list or exclusion policy, maintainers should consider:

- Whether the added package introduces duplicate beans or configuration intended for another service.
- Whether a newly scanned health indicator requires the corresponding datasource or infrastructure.
- Whether security beans remain present when package boundaries change.
- Whether Kafka producer beans have the configuration required to initialize successfully.
- Whether the client service's deployment configuration exposes the resources required by the selected components.

The Cassandra health-indicator exclusion is especially important when the client service should not initialize that indicator as part of its application context. Any change to that policy should be validated against the service's health and observability expectations.

## Extension And Maintenance Guidance

When adding a new client-service feature, prefer placing the implementation in the appropriate scanned package and keeping `ClientApplication` focused on composition. Changes to this class are generally appropriate when a feature requires:

- A new top-level package outside the existing scan boundary.
- A service-specific component exclusion.
- A change to the application bootstrap strategy.

Business logic, transport handlers, persistence behavior, and message processing should remain in their respective client or shared components rather than being added to the application entry point.

## Failure And Diagnostics Flow

Startup failures generally occur before the service is ready when a scanned configuration cannot create its beans or when required environment configuration is missing. The application class itself has no custom error handling; failures are delegated to Spring Boot's startup reporting.

```mermaid
flowchart TD
    Start["Start JVM"] --> Launch["Run SpringApplication"]
    Launch --> Scan["Scan configured packages"]
    Scan --> Valid{{"Context valid?"}}
    Valid -->|"Yes"| Ready["Client service ready"]
    Valid -->|"No"| Fail["Spring Boot startup failure"]
    Fail --> Logs["Inspect startup logs and environment configuration"]
```

Useful diagnostic categories include missing configuration, unavailable infrastructure, bean-definition conflicts, and accidental inclusion of components intended for a different service. Because the application uses an explicit scan list, comparing a failing component's package with that list is a useful first step.

## Related Module Boundaries

The module tree places this application alongside the tenant's API, authorization server, configuration server, external API, gateway, management, and stream applications. Those applications have separate entry points and should not be assumed to share the same component scan or exclusion policy. The Openframe Client Applications module documents only the client service bootstrap boundary represented by `ClientApplication`.

## Summary

Openframe Client Applications is a deliberately small but critical composition module. `ClientApplication` starts the client service, assembles client and shared OpenFrame capabilities through explicit package scanning, and excludes the Cassandra health indicator from this application context. Operational behavior is implemented by the scanned components and configured by the surrounding service and deployment configuration.
