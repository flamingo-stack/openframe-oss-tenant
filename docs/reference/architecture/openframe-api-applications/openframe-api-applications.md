# Openframe Api Applications

Openframe Api Applications is the executable Spring Boot application for the OpenFrame tenant API. Its direct implementation is intentionally small: `ApiApplication` logs startup, establishes the Spring Boot entry point, and launches the application context. The application assembles the API service from the OpenFrame OSS Library modules and tenant-repository configuration.

The application publishes the `com.openframe:openframe-api` Maven artifact at version `1.0.0-SNAPSHOT` and is delivered as the `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-api` container image by the release workflow.

## Responsibilities

Openframe Api Applications has four primary responsibilities:

1. Provide the JVM process entry point through `ApiApplication.main`.
2. Enable Spring Boot auto-configuration with `@SpringBootApplication`.
3. Define the application component-scan boundary for API, data, shared-core, notification, and Kafka packages.
4. Delegate API behavior to the assembled service modules rather than implementing controllers or domain workflows locally.

The source implementation is available at [`ApiApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-api/src/main/java/com/openframe/api/ApiApplication.java).

## Application Entry Point

The entry point is `com.openframe.api.ApiApplication`. Its `main` method performs two observable actions:

- Writes `Starting OpenFrame API` at info level through Lombok's generated SLF4J logger.
- Calls `SpringApplication.run(ApiApplication.class, args)` to create and run the Spring application context.

There is no custom argument parsing, server lifecycle management, or request handling in this class. Those concerns are provided by Spring Boot and the scanned service modules.

```java
@SpringBootApplication
@ComponentScan(basePackages = {
        "com.openframe.api",
        "com.openframe.data",
        "com.openframe.core",
        "com.openframe.notification",
        "com.openframe.kafka"
})
@Slf4j
public class ApiApplication {

    public static void main(String[] args) {
        log.info("Starting OpenFrame API");
        SpringApplication.run(ApiApplication.class, args);
    }
}
```

## Runtime Architecture

The executable application is the composition root for the API service. The local package supplies the bootstrap class, while the OpenFrame OSS Library supplies most runtime capabilities.

```mermaid
flowchart LR
    Launcher["JVM process"] --> Entry["ApiApplication"]
    Entry --> Boot["SpringApplication"]
    Boot --> Context["Spring application context"]
    Context --> Api["com.openframe.api"]
    Context --> Data["com.openframe.data"]
    Context --> Core["com.openframe.core"]
    Context --> Notification["com.openframe.notification"]
    Context --> Kafka["com.openframe.kafka"]
    Api --> Services["API controllers and data fetchers"]
    Services --> Persistence["MongoDB and Redis integrations"]
    Services --> Events["Kafka and NATS integrations"]
```

### Component-Scan Boundaries

The explicit `@ComponentScan` declaration makes the application boundary clear:

| Package | Runtime role |
| --- | --- |
| `com.openframe.api` | API configuration, controllers, data fetchers, data loaders, DTOs, validation, and API services from the API service-core artifact |
| `com.openframe.data` | Tenant-aware persistence, MongoDB repositories, Redis configuration, documents, and data services |
| `com.openframe.core` | Shared validation, utility, Jackson compatibility, email-policy, and common service support |
| `com.openframe.notification` | Notification and email delivery support |
| `com.openframe.kafka` | Kafka-related components included by the assembled application |

`@SpringBootApplication` also enables component scanning and Spring Boot auto-configuration. The explicit scan supplements that default behavior so the application can discover components across the shared library package roots.

## Assembled API Capabilities

The application itself does not declare the API endpoints. At runtime, those endpoints are contributed by the pinned `com.openframe.oss:openframe-api-service-core` dependency, version `7.0.11`, and its related library modules.

The supplied module tree identifies the following API service-core areas:

- **API configuration:** application configuration, authentication, scalar registration, REST client configuration, security, and initialization.
- **API controllers:** agent keys, agent log keys, agent registration secrets, API keys, devices, forced-agent actions, health, invitations, knowledge-base images, current-user operations, client configuration, organizations, release versions, SSO configuration, and users.
- **API data fetchers:** GraphQL or data-fetching adapters for assignments, devices, device logs and wipes, invitations, and related API resources.
- **RMM data fetchers:** command execution, operating-system update management, software management, and security or vulnerability operations.
- **Data loaders:** entity, relationship, and count loaders used to avoid repeated related-resource lookups.
- **DTOs and contracts:** request, response, and service contracts shared across the API boundary.
- **Relay and validation:** API relay behavior and domain-level validation.
- **Agent-key services:** services supporting agent authentication material and key operations.
- **Package-search services:** package catalog and package-search integration.
- **Processor services:** API-facing processors for domain operations.
- **Tenant-domain provider:** tenant context resolution used by multi-tenant operations.

These capabilities are assembled into the `com.openframe.api` scan boundary; the application class remains responsible only for starting them.

## Dependency Composition

Openframe Api Applications consumes the OpenFrame OSS Library at pinned version `7.0.11`. The API service is principally formed from the following artifacts:

| Artifact | Contribution to this application |
| --- | --- |
| `openframe-api-service-core` | API configuration, controllers, data fetchers, data loaders, validation, and API services |
| `openframe-api-lib` | API DTOs, domain contracts, RMM services, ticket and knowledge-base services, and shared API operations |
| `openframe-core` | Shared utilities, validation, email policy, and Jackson compatibility |
| `openframe-data-device-aspect` | Device-related data aspects and machine-tag event behavior |
| `openframe-data-mongo-common` | Tenant-aware documents, domain types, and MongoDB data abstractions |
| `openframe-data-mongo-reactive` | Reactive MongoDB repositories and configuration |
| `openframe-data-mongo-sync` | Synchronous MongoDB configuration, repositories, indexes, retries, and tenant isolation |
| `openframe-data-redis` | Redis client, cache, and key configuration |
| `openframe-notification-mail` | SMTP and HubSpot-backed email services when configured |
| `openframe-security-core` | JWT security configuration and access-denied handling |
| `openframe-security-oauth` | OAuth BFF support and redirect or development-ticket services |
| `openframe-tool-agent-nats-installation` | Tool-agent command parameter and registration-secret support |
| `sdk-fleetmdm` | Fleet MDM model types used by integrations |

The repository also declares the broader tenant runtime dependencies, including `fleetmdm`, `openframe-config-core`, `openframe-gateway-service-core`, `openframe-management-service-core`, and `openframe-stream-service-core`. Those services run as separate applications; they are part of the platform surrounding Openframe Api Applications rather than additional entry points in this class.

```mermaid
flowchart TD
    App["Openframe Api Applications"] --> ApiCore["openframe-api-service-core 7.0.11"]
    App --> ApiLib["openframe-api-lib 7.0.11"]
    ApiCore --> Security["Security and OAuth support"]
    ApiCore --> Data["MongoDB and Redis data modules"]
    ApiLib --> Domain["API contracts and domain services"]
    Data --> Mongo["MongoDB"]
    Data --> Redis["Redis"]
    Domain --> External["Fleet MDM and platform integrations"]
```

## Startup Flow

Startup is synchronous from the caller's perspective until Spring Boot has created the application context and started the embedded server or other configured runtime infrastructure.

```mermaid
sequenceDiagram
    participant JVM as JVM launcher
    participant App as ApiApplication
    participant Boot as SpringApplication
    participant Ctx as Spring context
    participant API as API components
    JVM->>App: Invoke main(args)
    App->>App: Log startup message
    App->>Boot: Run ApiApplication with args
    Boot->>Ctx: Apply Spring Boot auto-configuration
    Ctx->>Ctx: Scan configured package roots
    Ctx->>API: Register controllers, services, loaders, and integrations
    Ctx-->>Boot: Complete application context
    Boot-->>JVM: Start application runtime
```

## Request And Data Flow

The exact endpoint paths are supplied by the assembled controller modules and are not declared in `ApiApplication.java`. At a system level, an API request is handled by a discovered controller or data fetcher, passed through authentication and tenant-aware services, and resolved against the shared persistence and integration layers.

```mermaid
flowchart LR
    Client["API client"] --> Security["Authentication and security"]
    Security --> Controller["Discovered API controller or data fetcher"]
    Controller --> Validation["Domain validation and DTO mapping"]
    Validation --> Service["API service and processor layer"]
    Service --> Loader["Entity, relationship, or count loader"]
    Loader --> Repository["Tenant-aware repository"]
    Repository --> Mongo["MongoDB"]
    Service --> Cache["Redis cache"]
    Service --> Integration["Fleet MDM, tools, or notification integration"]
    Integration --> Response["API response"]
    Mongo --> Response
    Cache --> Response
```

## Multi-Tenant Runtime

Tenant isolation is not implemented in the bootstrap class. It is supplied by the data and security modules that the application discovers. The relevant library components include tenant-aware MongoDB configuration, tenant isolation auto-configuration, a default tenant ID provider, tenant-scoped repositories, and API tenant-domain services.

Operationally, this means:

- Authentication and request context establish the active tenant.
- API services pass tenant context into domain and repository operations.
- Data access uses tenant-aware repositories and isolation configuration.
- Shared documents and indexes are managed by the MongoDB modules.
- Redis-backed state uses the shared Redis configuration and key conventions.

The bootstrap class must therefore continue scanning the shared `com.openframe.data` and `com.openframe.core` roots. Restricting discovery to `com.openframe.api` would prevent the tenant and persistence infrastructure from being registered.

## Configuration And Infrastructure

Application configuration is external to `ApiApplication.java`. The tenant repository supplies shared configuration for MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS. For the API runtime, the recorded datasource relationships include:

- MongoDB for shared application persistence.
- Redis cluster nodes for cache and shared transient state.
- Kafka for tenant event and messaging integration.
- NATS for client and agent messaging integration.
- Cassandra and Pinot as platform-level data services available to the broader tenant deployment.

Configuration values, credentials, and deployment-specific endpoints should be treated as environment or configuration-server concerns. The entry point does not hard-code them.

## Deployment Context

The API application is one service in the tenant platform. The gateway routes `/api/**` traffic to the API service, while the authorization server, external API, client service, management service, stream service, and frontend run as separate platform applications.

```mermaid
flowchart TD
    User["User or API client"] --> Gateway["OpenFrame gateway"]
    Gateway --> API["Openframe Api Applications"]
    Gateway --> Auth["Authorization server"]
    Gateway --> External["External API"]
    Gateway --> Client["Client service"]
    API --> Data["MongoDB and Redis"]
    API --> Messaging["Kafka and NATS"]
    Stream["Stream service"] --> Messaging
    Management["Management service"] --> Data
```

The release delivery chain builds the API container image as `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-api`. The tenant Helm deployment consumes that image alongside the other OpenFrame service images.

## Operational Considerations

### Startup Diagnostics

The first application-specific startup signal is the info-level message `Starting OpenFrame API`. Subsequent lifecycle and dependency diagnostics come from Spring Boot and the discovered library components. When troubleshooting startup, inspect:

1. Whether the API image was built from the expected release or snapshot.
2. Whether the Spring application context can discover all five configured package roots.
3. Whether MongoDB and Redis connectivity is available.
4. Whether security, tenant, and configuration-server settings are present.
5. Whether Kafka and NATS endpoints are reachable when messaging components are enabled.

### Component-Scan Changes

Changes to the explicit package list can alter the runtime substantially. Adding a package may register controllers or infrastructure that changes the public surface. Removing one can silently disable persistence, security, notifications, or messaging. Any scan-boundary change should therefore be reviewed together with the corresponding library dependency and deployment configuration.

### API Surface Ownership

`ApiApplication.java` is not the authoritative source for endpoint paths or request contracts. Those are owned by the controllers, data fetchers, DTOs, and service implementations contributed by the API service-core and API library artifacts. Use the dependency source for endpoint-level behavior and use this module documentation for application composition and startup behavior.

## Summary

Openframe Api Applications is a thin, deliberate Spring Boot composition root. It starts the API process, scans the shared OpenFrame package boundaries, and delegates authentication, tenant isolation, persistence, API operations, messaging, notifications, and integrations to the assembled library modules. Its stability depends less on local business logic than on preserving the component-scan boundary, dependency versions, and external infrastructure configuration that make the service-core capabilities available at runtime.
