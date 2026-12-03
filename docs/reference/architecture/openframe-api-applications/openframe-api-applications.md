# Openframe Api Applications

The Openframe Api Applications module is the executable entry point for the OpenFrame API service. It bootstraps a Spring Boot application, enables component scanning, and assembles API, data, core, notification, and Kafka functionality into one runtime. The module itself contains one application class, `ApiApplication`; most business behavior is supplied by the scanned libraries and service modules.

The service is published by OpenFrame OSS Tenant as the Maven artifact `com.openframe:openframe-api:1.0.0-SNAPSHOT` and is delivered as the `openframe-api` container image. Its runtime configuration connects the application to MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS through the repository's shared and service-specific configuration.

## Responsibilities

Openframe Api Applications has a deliberately small responsibility set:

- Start the Spring application from the `main` method.
- Emit a startup log message identifying the OpenFrame API service.
- Enable Spring Boot auto-configuration through `@SpringBootApplication`.
- Scan the service's API package and the shared packages that provide persistence, common services, notification, and Kafka integration.
- Provide the composition root at which the API service's controllers, data fetchers, configuration, repositories, and supporting services become a single application context.

It does not define API endpoints, persistence repositories, message handlers, or business workflows itself. Those capabilities are supplied by the scanned components, especially the API service core and the data modules.

## Architecture Overview

`ApiApplication` is the composition root. Spring Boot starts from this class and discovers components in the configured package roots. The API service core contributes web configuration, security, controllers, GraphQL data fetchers, DTOs, validation, and API services. The data and shared packages contribute storage, domain models, common utilities, notifications, and Kafka integration.

```mermaid
flowchart LR
    Entry["ApiApplication"] --> Boot["Spring Boot Runtime"]
    Boot --> Api["com.openframe.api"]
    Boot --> Data["com.openframe.data"]
    Boot --> Core["com.openframe.core"]
    Boot --> Notification["com.openframe.notification"]
    Boot --> Kafka["com.openframe.kafka"]
    Api --> Services["API Controllers and Data Fetchers"]
    Data --> Persistence["MongoDB, Redis, Cassandra, and Pinot Access"]
    Core --> Shared["Shared Services and Validation"]
    Notification --> Messaging["Notification Services"]
    Kafka --> Events["Kafka Integration"]
```

## Application Bootstrap

The entry point is `com.openframe.api.ApiApplication` in `openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java`.

At startup, the `main` method performs two operations:

1. It logs `Starting OpenFrame API`.
2. It calls `SpringApplication.run(ApiApplication.class, args)` to create and start the Spring application context.

The `@SpringBootApplication` annotation enables Spring Boot configuration, component scanning, and auto-configuration using `ApiApplication` as the application source. The explicit `@ComponentScan` declaration broadens discovery to the package roots required by the service.

```java
@SpringBootApplication
@ComponentScan(basePackages = {
        "com.openframe.api",
        "com.openframe.data",
        "com.openframe.core",
        "com.openframe.notification",
        "com.openframe.kafka"
})
public class ApiApplication {

    public static void main(String[] args) {
        log.info("Starting OpenFrame API");
        SpringApplication.run(ApiApplication.class, args);
    }
}
```

## Component Scan Boundaries

The component scan is the primary integration contract of this module.

| Package root | Runtime role |
| --- | --- |
| `com.openframe.api` | API configuration, controllers, GraphQL data fetchers, DTOs, domain validation, processors, and API-facing services. |
| `com.openframe.data` | Domain documents, repositories, persistence configuration, tenant isolation, projections, and data services. |
| `com.openframe.core` | Shared validation, email policy, Jackson compatibility, string utilities, and common service contracts. |
| `com.openframe.notification` | Notification and email service implementations. |
| `com.openframe.kafka` | Kafka configuration and event integration used by the API runtime. |

The scan list makes the application assemble shared library functionality without requiring the entry point to instantiate each service manually. It also means that changes to component annotations, configuration classes, or package placement in these namespaces can affect application startup and dependency availability.

## Runtime Composition

The application context is built from several layers. The following flow shows how an inbound API operation is expected to cross the application boundary. The exact endpoint or GraphQL operation is owned by the scanned API components rather than by `ApiApplication`.

```mermaid
sequenceDiagram
    participant Caller as API Caller
    participant Spring as Spring Application Context
    participant Api as API Components
    participant Data as Data Components
    participant Store as Persistence Services
    Caller->>Spring: Send API request
    Spring->>Api: Route request to controller or data fetcher
    Api->>Data: Load or update domain data
    Data->>Store: Execute repository operation
    Store-->>Data: Return domain result
    Data-->>Api: Return application result
    Api-->>Caller: Return API response
```

## Key Supplied Capabilities

The module tree identifies the following major capabilities assembled into the application.

### API Configuration and Security

The API service core supplies application configuration, authentication configuration, scalar configuration, REST client configuration, and security configuration. These components establish the web and security behavior used after Spring Boot has created the context.

The application entry point does not select individual security rules. It makes the package available for discovery so that the service core can contribute those rules through Spring configuration.

### API Controllers and Data Fetchers

The API service core supplies controllers for health, devices, organizations, users, invitations, API keys, agent credentials, client configuration, releases, and related API concerns. It also supplies GraphQL data fetchers for devices, assignments, invitations, device logs, device wipe operations, and other API domains.

These components define the externally visible API behavior. `ApiApplication` only makes them available through component scanning.

### API Contracts and Domain Processing

DTOs and contract types are supplied by the API library and API service core. The API library includes contracts for organizations, audit filtering, tickets, device logs, RMM software, operating-system updates, scripts, and related services. The API service core adds processors, relay behavior, tenant-domain access, and validation support.

This separation keeps transport contracts and application composition separate from the executable entry point.

### Persistence and Tenant-Aware Data Access

The scanned `com.openframe.data` namespace incorporates the data modules used by the service. The dependency set includes MongoDB common, reactive, and synchronous data support; Redis support; device aspects; and package-search repositories.

The repository and configuration layers provide tenant-aware data access and persistence behavior. Shared configuration points the service toward the configured MongoDB, Redis, Cassandra, and Pinot instances. The application class does not contain connection strings or persistence logic.

### Shared Services and Notifications

The core package supplies reusable validation and utility behavior, including email-domain policy checks, Jackson compatibility, text utilities, and tool-argument validation primitives. Notification components provide email service implementations such as SMTP and HubSpot-backed delivery.

These services are available to API components because their package roots are explicitly included in the scan.

### Event Integration

The Kafka package is included in the scan boundary so that Kafka configuration and event-related components can participate in the application context. The broader tenant runtime also uses NATS and Kafka for service communication, but the provided `ApiApplication` source specifically declares the Kafka package as a scan root. Connection endpoints are supplied through external configuration rather than hard-coded in the entry point.

## Dependency Relationships

The API application is a tenant-level assembly over shared OpenFrame OSS Library artifacts. The dependency graph relevant to this module is shown below.

```mermaid
flowchart TD
    App["Openframe Api Applications"] --> ApiCore["openframe-api-service-core"]
    App --> ApiLib["openframe-api-lib"]
    App --> DataCommon["openframe-data-mongo-common"]
    App --> DataReactive["openframe-data-mongo-reactive"]
    App --> DataSync["openframe-data-mongo-sync"]
    App --> DataRedis["openframe-data-redis"]
    App --> DataAspect["openframe-data-device-aspect"]
    App --> CoreLib["openframe-core"]
    App --> Notification["openframe-notification-mail"]
    App --> Kafka["Kafka Integration"]
    ApiCore --> CoreLib
    ApiCore --> DataSync
    ApiCore --> DataReactive
    DataSync --> Mongo["MongoDB"]
    DataRedis --> Redis["Redis"]
    Kafka --> KafkaStore["Kafka"]
```

The repository ecosystem records the OpenFrame OSS Library dependencies at version `7.0.11`, including `openframe-api-lib`, `openframe-api-service-core`, `openframe-core`, MongoDB modules, Redis support, and notification mail support. The tenant repository publishes the resulting API service as `com.openframe:openframe-api:1.0.0-SNAPSHOT`.

## Configuration and External Services

The application entry point receives configuration through Spring Boot's normal external configuration mechanisms. The repository's shared configuration identifies these runtime relationships:

| Concern | Configured service |
| --- | --- |
| Primary document storage | MongoDB |
| Cache and distributed data access | Redis cluster |
| Additional data platform | Cassandra |
| Analytics query endpoints | Pinot controller and broker |
| Event transport | Kafka |
| Agent and service messaging | NATS |

The API-specific configuration connects the API service to Kafka and NATS. Shared configuration supplies MongoDB, Redis, Cassandra, and Pinot endpoints. Deployment manifests provide the corresponding in-cluster services and the `openframe-api` image.

Because these values are externalized, the same application binary can be deployed into different environments without modifying `ApiApplication`.

## Startup And Failure Considerations

Spring startup succeeds only when the application can create all required beans and resolve the configuration needed by those beans. Common areas to investigate when startup fails include:

- A component moved outside one of the five explicit scan roots.
- A required configuration property missing from the active Spring configuration.
- A repository or service bean with an unsatisfied dependency.
- Database, cache, or messaging configuration that does not match the deployed infrastructure.
- Security or scalar configuration that conflicts with another auto-configuration.

The startup log emitted before `SpringApplication.run` confirms that process startup reached the application entry point. Later logs should be used to distinguish context construction failures from external-service connectivity failures.

## Operational Data Flow

The API service participates in a wider tenant architecture. Requests enter through the gateway, reach the API service, and may read or write persistent state or publish events for other services. The gateway routes `/api/**` traffic to `openframe-api` according to the repository's delivery configuration.

```mermaid
flowchart LR
    Client["OpenFrame Client or Frontend"] --> Gateway["OpenFrame Gateway"]
    Gateway --> ApiApp["Openframe Api Applications"]
    ApiApp --> MongoDb["MongoDB"]
    ApiApp --> RedisDb["Redis Cluster"]
    ApiApp --> CassandraDb["Cassandra"]
    ApiApp --> PinotDb["Pinot"]
    ApiApp --> KafkaBus["Kafka"]
    ApiApp --> NatsBus["NATS"]
    KafkaBus --> Stream["OpenFrame Stream"]
    NatsBus --> ClientAgent["OpenFrame Client"]
```

The application entry point does not implement the gateway route or downstream consumers. It supplies the runtime in which the API-side controllers, services, repositories, and event integrations execute.

## Source Reference

The implementation is located at [`ApiApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java).

## Summary

Openframe Api Applications is a thin but central bootstrap module. Its value is in composing the API service and shared libraries into a runnable Spring Boot process. The `ApiApplication` class establishes the lifecycle entry point and scan boundaries; the scanned packages provide the API surface, domain processing, persistence, security, notifications, and event integration used at runtime.
