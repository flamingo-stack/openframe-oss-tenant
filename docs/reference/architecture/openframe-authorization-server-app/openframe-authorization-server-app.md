# Openframe Authorization Server App

The Openframe Authorization Server App module is the executable Spring Boot entry point for the OpenFrame authorization server. Its responsibility is intentionally small: it starts the application, enables service discovery, and defines the package boundary from which the authorization server and its shared platform capabilities are discovered.

The authorization behavior itself is supplied by the authorization-service core and its supporting libraries. The application class assembles those capabilities into a runnable service; it does not define authentication endpoints, persistence repositories, tenant filters, or key-management algorithms directly.

## Purpose and Scope

Openframe Authorization Server App provides the process boundary for the authorization server service. It performs four bootstrap functions:

1. Declares the Spring Boot application.
2. Enables service discovery for registration with the surrounding platform.
3. Scans the authorization-server package and selected shared packages.
4. Delegates application startup to Spring Boot through the `main` method.

The application source is the tenant repository file [OpenFrameAuthorizationServerApplication.java](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java).

## Architecture Overview

The module is a thin composition layer over reusable OpenFrame libraries. The `com.openframe.authz` package supplies the authorization-server implementation, while the other scanned packages expose shared security, data, email, and platform components to the Spring application context.

```mermaid
flowchart TD
    Launcher["Java process"] --> Main["OpenFrameAuthorizationServerApplication.main()"]
    Main --> SpringBoot["SpringApplication.run()"]
    SpringBoot --> Bootstrap["Spring Boot auto-configuration"]
    Bootstrap --> AuthzScan["com.openframe.authz component scan"]
    Bootstrap --> CoreScan["com.openframe.core component scan"]
    Bootstrap --> DataScan["com.openframe.data component scan"]
    Bootstrap --> NotificationScan["com.openframe.notification component scan"]
    Bootstrap --> Discovery["Service discovery integration"]
    AuthzScan --> AuthzRuntime["Authorization server runtime"]
    CoreScan --> SharedRuntime["Shared platform capabilities"]
    DataScan --> PersistenceRuntime["Data and repository capabilities"]
    NotificationScan --> NotificationRuntime["Notification capabilities"]
```

## Bootstrap Class

`OpenFrameAuthorizationServerApplication` is a public Java class in the `com.openframe.authz` package. Its annotations define the service composition:

| Declaration | Role |
| --- | --- |
| `@SpringBootApplication` | Marks the class as the Spring Boot application source and enables the standard Boot configuration, component scanning, and auto-configuration behavior. |
| `@EnableDiscoveryClient` | Enables integration with the configured service-discovery mechanism. The concrete discovery provider is supplied by the runtime dependencies and environment. |
| `@ComponentScan` | Extends component discovery to the authorization server and the selected shared OpenFrame packages. |
| `main(String[] args)` | Provides the JVM entry point and starts the Spring application context. |

The explicit component-scan list is:

- `com.openframe.authz`
- `com.openframe.core`
- `com.openframe.data`
- `com.openframe.notification`

## Application Startup Flow

Startup begins in the JVM and proceeds through Spring Boot. The application class does not manually instantiate services. Instead, Spring creates the application context, discovers components in the configured packages, applies auto-configuration, and starts the resulting web and infrastructure components.

```mermaid
sequenceDiagram
    participant JVM as JVM
    participant App as Application entry point
    participant Boot as Spring Boot
    participant Context as Application context
    participant Discovery as Service discovery
    participant Server as Authorization server

    JVM->>App: Invoke main(args)
    App->>Boot: Run application class
    Boot->>Context: Build and configure context
    Context->>Context: Scan authz, core, data, notification packages
    Context->>Discovery: Register or initialize discovery client
    Context->>Server: Initialize authorization-server components
    Server-->>Boot: Application components ready
    Boot-->>JVM: Keep service running
```

## Component-Scan Boundaries

### Authorization Components

The `com.openframe.authz` scan is the primary application boundary. The corresponding authorization-service core contains the authorization server configuration, security configuration, tenant filters, controllers, OAuth client repository integration, authentication key generation, and related authorization DTOs. Those capabilities are library-provided and become available because the application scans their package namespace.

The application class does not prescribe individual routes. Any login, password-reset, tenant-discovery, SSO, invitation, or discovery behavior belongs to the authorization components discovered under this package.

### Shared Core Components

The `com.openframe.core` scan makes shared platform services available to the authorization server. The supplied module tree identifies common concerns such as email-domain policy, validation, Jackson compatibility, asset URL handling, and general utilities. These services can be injected by authorization components when their configuration and dependencies are present.

### Data Components

The `com.openframe.data` scan exposes shared data-layer components. In the broader OpenFrame library set, this namespace includes tenant-aware persistence infrastructure, Mongo repositories, OAuth-related repositories, onboarding repositories, and common data documents. The application entry point does not select a database implementation itself; data configuration is supplied by the included data modules and deployment configuration.

### Notification Components

The `com.openframe.notification` scan makes notification services available to the application context. The notification-mail library supplies email service implementations, including SMTP- and provider-backed implementations. Which implementation is active is determined by the application configuration and runtime environment rather than by the bootstrap class.

## Runtime Dependency Assembly

The application is published as the `com.openframe:openframe-authorization-server` Maven artifact at version `1.0.0-SNAPSHOT`. It consumes the OpenFrame OSS Library artifacts pinned at version `7.0.11`, including the authorization-service core and the shared modules needed by the scanned packages.

The principal runtime assembly is shown below. This diagram describes package and capability relationships exposed to the application context; it does not imply that every class in each library is instantiated during every startup.

```mermaid
flowchart LR
    App["Openframe Authorization Server App"] --> Authz["Authorization-service core"]
    App --> Core["OpenFrame core"]
    App --> Data["OpenFrame data modules"]
    App --> Notification["Notification mail"]
    Authz --> Security["Security and OAuth configuration"]
    Authz --> Tenant["Tenant-aware request handling"]
    Authz --> Controllers["Authorization controllers"]
    Data --> Repositories["Persistence repositories"]
    Core --> Validation["Validation and shared utilities"]
    Notification --> Mail["Email delivery services"]
```

## Authorization Request Context

The application provides the process in which authorization requests are handled. A typical request enters through the server's configured HTTP interface, passes through the authorization-service security and tenant components, and may use shared data, core, and notification services.

The exact endpoint set and authentication flow are defined by the authorization-service core and its configuration. This application module contributes the startup and package visibility required for those components to operate.

```mermaid
flowchart TD
    Request["Incoming authorization request"] --> Security["Authorization security configuration"]
    Security --> Tenant["Tenant request processing"]
    Tenant --> Controller["Authorization controller"]
    Controller --> Repository["Data repository or service"]
    Controller --> Mail["Notification service when required"]
    Repository --> Response["HTTP response"]
    Mail --> Response
    Security --> Response
```

## Service Discovery Role

`@EnableDiscoveryClient` marks the service as a participant in the deployment's service-discovery system. The annotation enables the discovery integration; the application class does not contain a registry URL, service name, health policy, or registration credentials. Those values belong to Spring configuration and the deployment environment.

At runtime, discovery allows the authorization server to be located by other platform services without hard-coding its network location into each caller. The surrounding tenant deployment routes authorization traffic through the gateway to the authorization-server service.

```mermaid
flowchart LR
    Gateway["OpenFrame gateway"] --> Authorization["Authorization server"]
    Authorization --> Discovery["Service-discovery client"]
    Discovery --> Registry["Configured service registry"]
    Registry --> Gateway
```

## Configuration Responsibilities

The bootstrap class establishes package and lifecycle behavior, but it does not define operational values. Configure the following concerns in the service's Spring configuration and deployment manifests:

- HTTP server binding and application identity.
- Service-discovery provider and registration settings.
- Database connectivity and tenant-isolation behavior.
- Authorization-server keys and OAuth client persistence.
- Session, security, login, SSO, and password-reset settings.
- Email provider settings for notification delivery.
- Logging, tracing, metrics, and health exposure.

Configuration should be kept outside the Java entry point so the same executable can be deployed across environments with different infrastructure and credentials.

## Lifecycle and Failure Boundaries

The application startup can fail before the server accepts requests if Spring cannot create a required bean, a scanned configuration is invalid, a data dependency is unavailable during initialization, or discovery configuration is incomplete. These failures are startup failures rather than request-level authorization failures.

Once the context starts successfully, request processing failures are handled by the configured Spring security, controller, repository, and notification layers. The entry-point class does not add custom exception handling or recovery behavior.

## Extension Guidance

When extending this module:

- Keep `OpenFrameAuthorizationServerApplication` focused on composition and process startup.
- Add authorization behavior to the authorization-service core or the appropriate shared library rather than placing domain logic in the `main` class.
- Preserve the explicit scan boundary unless a new package is intentionally part of this service.
- Prefer Spring configuration and environment-backed properties for deployment-specific behavior.
- Verify that new components are in a scanned package or are imported through configuration.
- Consider startup ordering and discovery registration when adding infrastructure integrations.

A new component under `com.openframe.authz`, `com.openframe.core`, `com.openframe.data`, or `com.openframe.notification` is within the current scan boundary. Components outside those namespaces require an explicit import or an intentional scan-boundary change.

## Operational Summary

Openframe Authorization Server App is the executable composition root for the authorization server. Its runtime behavior is determined by the interaction of:

1. Spring Boot startup and auto-configuration.
2. Authorization-service components discovered under `com.openframe.authz`.
3. Shared core services under `com.openframe.core`.
4. Tenant-aware persistence and repository services under `com.openframe.data`.
5. Notification services under `com.openframe.notification`.
6. Service discovery enabled by `@EnableDiscoveryClient`.

The small size of the application class is deliberate. Keeping orchestration here and domain behavior in reusable library modules makes the service easier to configure, test, and deploy while allowing the authorization implementation to be shared across OpenFrame applications.
