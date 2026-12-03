# Openframe Authorization Server Applications

## Overview

The Openframe Authorization Server Applications module is the executable entry point for the Openframe authorization-server service. It creates and starts a Spring Boot application, enables service discovery, and explicitly assembles the authorization, shared-core, data, and notification components needed at runtime.

The module contains one application class:

- `com.openframe.authz.OpenFrameAuthorizationServerApplication`

This class is intentionally small. Most authorization-server behavior is supplied by the `openframe-authorization-service-core` library and its related OpenFrame libraries. The application module provides the service boundary, bootstrap configuration, and component-scan scope that turn those reusable capabilities into a deployable service.

## Responsibilities

The application entry point has four responsibilities:

1. Declare the class as a Spring Boot application.
2. Enable service discovery through `@EnableDiscoveryClient`.
3. Register the package roots that contain authorization, shared, persistence, and email-notification components.
4. Delegate lifecycle management to `SpringApplication.run`.

It does not define authorization endpoints, token persistence, tenant filtering, login flows, or key generation itself. Those capabilities are assembled from the authorization-service libraries discovered during startup.

## Source Location

The application class is implemented in [`OpenFrameAuthorizationServerApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-authorization-server/src/main/java/com/openframe/authz/OpenFrameAuthorizationServerApplication.java).

## Architecture Overview

The module is a composition layer between the deployable authorization-server process and reusable OpenFrame libraries. The application class owns startup, while the scanned packages contribute Spring-managed beans.

```mermaid
flowchart TD
    Start["Java process startup"] --> Main["OpenFrameAuthorizationServerApplication.main"]
    Main --> Boot["SpringApplication.run"]
    Boot --> Scan["Component scanning"]
    Scan --> Authz["com.openframe.authz"]
    Scan --> Core["com.openframe.core"]
    Scan --> Data["com.openframe.data"]
    Scan --> Notification["com.openframe.notification"]
    Authz --> Context["Spring application context"]
    Core --> Context
    Data --> Context
    Notification --> Context
    Context --> Server["Running authorization-server service"]
```

## Application Bootstrap

The `main` method passes `OpenFrameAuthorizationServerApplication.class` and the command-line arguments to `SpringApplication.run`. Spring Boot then creates the application context, applies auto-configuration, scans the declared packages, and starts the embedded service runtime.

```mermaid
sequenceDiagram
    participant JVM as JVM
    participant App as Application entry point
    participant Boot as Spring Boot
    participant Context as Spring application context
    participant Service as Authorization server
    JVM->>App: Invoke main(args)
    App->>Boot: Run application class with args
    Boot->>Context: Create and configure context
    Context->>Context: Scan declared package roots
    Context->>Service: Register authorization and infrastructure beans
    Service-->>JVM: Continue as running service
```

### Bootstrap Sequence

1. The JVM loads `OpenFrameAuthorizationServerApplication`.
2. The `main` method invokes `SpringApplication.run`.
3. Spring Boot applies `@SpringBootApplication` behavior, including auto-configuration and component scanning.
4. The explicit `@ComponentScan` adds the four package roots required by this service.
5. `@EnableDiscoveryClient` registers the application with the configured service-discovery mechanism.
6. The resulting context exposes the authorization-server runtime.

## Spring Annotations And Their Effects

| Annotation | Effect in this module |
| --- | --- |
| `@SpringBootApplication` | Marks the class as the Spring Boot application source and enables the standard Boot startup model. |
| `@EnableDiscoveryClient` | Enables integration with a service-discovery provider configured for the deployment. |
| `@ComponentScan` | Expands bean discovery to the authorization, shared-core, data, and notification package roots. |

The explicit component scan is significant because the application class resides in `com.openframe.authz`, while the service also needs beans located in sibling package trees such as `com.openframe.core` and `com.openframe.data`.

## Component-Scan Boundaries

The application scans the following package roots:

| Package root | Runtime role |
| --- | --- |
| `com.openframe.authz` | Authorization-server configuration, controllers, tenant handling, key management, repositories, and authorization-specific services. |
| `com.openframe.core` | Shared application services, validation, email-domain policy, serialization support, and common utilities. |
| `com.openframe.data` | MongoDB repositories, reactive persistence, tenant-aware data access, and shared data services. |
| `com.openframe.notification` | Email delivery implementations and notification-related services. |

```mermaid
flowchart LR
    App["Application class"] --> AuthzPkg["Authorization package"]
    App --> CorePkg["Shared core package"]
    App --> DataPkg["Data package"]
    App --> NotificationPkg["Notification package"]
    AuthzPkg --> AuthzBeans["Authorization beans"]
    CorePkg --> CoreBeans["Shared infrastructure beans"]
    DataPkg --> DataBeans["Persistence beans"]
    NotificationPkg --> NotificationBeans["Email and notification beans"]
    AuthzBeans --> Runtime["Authorization-server runtime"]
    CoreBeans --> Runtime
    DataBeans --> Runtime
    NotificationBeans --> Runtime
```

## Authorization Runtime Assembly

The authorization-server service consumes the pinned `openframe-authorization-service-core` library at version `7.0.11`. That library supplies the primary authorization implementation, including the following groups represented in the module tree:

- Authorization-server configuration and security configuration.
- Authorization-server chain customization.
- Dynamic OAuth client registration and registered-client persistence.
- Session configuration.
- Tenant forwarded-prefix and unknown-tenant filtering.
- Login, invitation registration, password reset, SSO discovery, SSO login, SSO joining, and tenant discovery controllers.
- Authentication key-pair generation and PEM handling.

The application module does not duplicate or override those facilities. Its role is to make their package available to Spring and provide the process entry point that runs them.

```mermaid
flowchart TD
    Entry["Application bootstrap"] --> AuthConfig["Authorization configuration"]
    AuthConfig --> Security["Security filter chain"]
    AuthConfig --> Tenant["Tenant request filters"]
    AuthConfig --> Clients["Dynamic client registration"]
    AuthConfig --> Sessions["Session configuration"]
    Security --> Controllers["Login and registration controllers"]
    Tenant --> Controllers
    Clients --> Persistence["Registered-client persistence"]
    Sessions --> Controllers
    Controllers --> Tokens["OAuth and OpenID Connect processing"]
    Persistence --> Tokens
```

## Supporting Library Roles

The package scan also makes supporting libraries available to the authorization runtime.

### Shared Core

The OpenFrame core library provides cross-cutting capabilities used by the service, including email-domain policy checks, disposable-domain integrations, Jackson compatibility, text utilities, and validation primitives. These capabilities allow authorization flows to validate and normalize user-provided data consistently.

### Data Access

The MongoDB libraries provide synchronous and reactive persistence infrastructure, tenant isolation, conversions, indexes, retry behavior, and repositories. The authorization runtime can therefore persist registered OAuth clients, users, organizations, onboarding state, and other authorization-related records through the configured data layer.

The data package is also the boundary where tenant-aware persistence behavior is assembled. Authorization requests are first interpreted by the authorization and tenant components, then persistence operations use the data-layer configuration and repositories.

### Notifications

The notification-mail library supplies email delivery implementations, including SMTP and HubSpot-backed services. Password reset, invitation, and related account workflows can use these beans when the corresponding provider configuration is enabled.

## Request And Data Flow

A typical authorization request enters the deployed service after the application context is ready. Tenant-related filters establish the request context, security configuration selects the applicable authentication behavior, and controllers delegate to authorization services and repositories.

```mermaid
flowchart LR
    Client["Browser or OAuth client"] --> Discovery["Service discovery or gateway"]
    Discovery --> Filters["Tenant and security filters"]
    Filters --> Controller["Authorization controller"]
    Controller --> Service["Authorization service"]
    Service --> UserData["User and organization repositories"]
    Service --> ClientData["Registered OAuth client repository"]
    Service --> Mail["Notification mail service"]
    Service --> Keys["Authentication key material"]
    UserData --> Response["Authentication response"]
    ClientData --> Response
    Mail --> Response
    Keys --> Response
    Response --> Client
```

The exact controller and repository path depends on the requested operation. For example, a password-reset operation may use authorization services, user persistence, and email delivery, whereas an OAuth client operation may primarily use dynamic client registration and registered-client persistence.

## Service Discovery Integration

`@EnableDiscoveryClient` makes the authorization server a discovery-aware service. The annotation does not select a specific registry in this class; the concrete discovery implementation and its connection settings are supplied by the application dependencies and deployment configuration.

At runtime, the service-discovery relationship is conceptually:

```mermaid
flowchart LR
    Authorization["Authorization server"] --> Register["Register service identity"]
    Register --> Registry["Configured discovery registry"]
    Registry --> Gateway["Other service clients"]
    Gateway --> Authorization
```

This allows other OpenFrame services or infrastructure components to resolve the authorization server without hard-coding its runtime location in the application class.

## Configuration And Deployment Context

The application class contains no environment-specific values. Runtime behavior is expected to come from Spring Boot configuration, dependency-provided configuration classes, and deployment manifests. This separation keeps the executable module stable across environments while allowing deployments to configure:

- Service-discovery registration.
- Database connection and tenant-isolation settings.
- OAuth and OpenID Connect behavior.
- Authentication key generation or key material persistence.
- Session behavior.
- SMTP or HubSpot email delivery.
- Logging, health, and management settings.

The repository ecosystem identifies the authorization-server container as `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-authorization-server`, and the tenant deployment uses the `openframe-authorization-server` service alongside the gateway and other OpenFrame services.

## Failure And Startup Considerations

Because all behavior is assembled during application startup, failures in any scanned subsystem can prevent the service from becoming ready. Typical failure categories include:

- Missing or invalid Spring configuration.
- Unavailable MongoDB or incomplete tenant-data configuration.
- Invalid authentication-key configuration.
- Missing notification-provider settings when an email implementation is required.
- Service-discovery registration failure.
- Bean-definition conflicts introduced by scanned dependencies.

The application class itself has no recovery or retry logic. Startup diagnostics therefore come from Spring Boot, the contributing library configuration, and the deployment health checks.

## Extension Points

Developers extending this service should generally add behavior in the appropriate reusable library or service package rather than placing business logic in the application class.

Recommended extension locations are:

- `com.openframe.authz` for authorization-specific controllers, filters, configuration, and services.
- `com.openframe.core` for reusable cross-service validation or utility behavior.
- `com.openframe.data` for persistence configuration, repositories, and tenant-aware data behavior.
- `com.openframe.notification` for notification-provider integrations.

If a new package is outside these roots, the `@ComponentScan` declaration must be reviewed so that the new Spring components are discoverable. Any such change should also consider bean naming, auto-configuration ordering, security behavior, and tenant isolation.

## Operational Summary

| Concern | Implementation boundary |
| --- | --- |
| Process entry point | `OpenFrameAuthorizationServerApplication.main` |
| Spring Boot startup | `@SpringBootApplication` and `SpringApplication.run` |
| Service discovery | `@EnableDiscoveryClient` and deployment configuration |
| Authorization behavior | `openframe-authorization-service-core` version `7.0.11` |
| Shared behavior | `com.openframe.core` package and supporting OpenFrame libraries |
| Persistence | `com.openframe.data` package and MongoDB libraries |
| Email delivery | `com.openframe.notification` package and notification-mail library |
| Deployable service | Openframe authorization-server container |

## Summary

The Openframe Authorization Server Applications module is a thin but essential composition boundary. Its application class starts Spring Boot, enables discovery, and deliberately scans the package roots required to assemble authorization, shared, persistence, and notification capabilities. The resulting service delegates domain behavior to reusable OpenFrame libraries while providing a single deployable authorization-server process for the broader OpenFrame platform.
