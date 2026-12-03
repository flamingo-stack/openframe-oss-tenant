# Openframe Config Server App

The Openframe Config Server App module is the executable Spring Boot entry point for the OpenFrame configuration service. Its application class performs one responsibility: it starts a Spring application context for `ConfigServerApplication` and allows Spring Boot to discover and assemble the configuration-server capabilities supplied by the surrounding service and library modules.

The entry point is intentionally small. Configuration management behavior is provided by the `openframe-config-core` library, while deployment and runtime settings are supplied by the tenant repository's service configuration and Kubernetes manifests.

## Purpose And Scope

Openframe Config Server App provides the process boundary for the configuration service. It is responsible for:

- Starting the Spring Boot application.
- Enabling Spring Boot component scanning and auto-configuration through `@SpringBootApplication`.
- Providing the application class used to build the service's application context.
- Making the configuration service deployable as an independent tenant service.
- Providing an SLF4J logger through Lombok's `@Slf4j` annotation for application-level diagnostics.

The application class does not itself define controllers, persistence operations, configuration repository behavior, or request handlers. Those responsibilities are assembled from the service's dependencies, most notably the `openframe-config-core` artifact.

## Source Location

The application entry point is [`ConfigServerApplication`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java).

## Architectural Position

Openframe Config Server App sits at the boundary between the tenant deployment and the reusable OpenFrame configuration implementation. The executable module supplies the `main` method, Spring Boot supplies application startup and auto-configuration, and `openframe-config-core` supplies the configuration-service components discovered during startup.

```mermaid
flowchart LR
    Deployment["Tenant Deployment"] -->|"starts process"| EntryPoint["ConfigServerApplication"]
    EntryPoint -->|"SpringApplication.run"| Boot["Spring Boot Context"]
    Boot -->|"component scan and auto-configuration"| ConfigCore["openframe-config-core"]
    ConfigCore --> Controller["LoggingConfigController"]
    ConfigCore --> Repair["ConfigGitCacheRepair"]
    ConfigCore --> Properties["ConfigServerConfiguration"]
    Boot --> Runtime["Running Configuration Service"]
    Controller --> Runtime
    Repair --> Runtime
    Properties --> Runtime
```

### Responsibilities By Layer

| Layer | Representative component | Responsibility |
| --- | --- | --- |
| Process entry point | `ConfigServerApplication` | Defines the JVM entry point and starts Spring Boot. |
| Framework bootstrap | `SpringApplication` | Creates and refreshes the application context, applies auto-configuration, and starts the service lifecycle. |
| Configuration service implementation | `openframe-config-core` | Provides configuration-server controllers, configuration properties, and configuration-cache repair behavior. |
| Deployment configuration | Tenant service configuration and manifests | Supplies environment-specific values, service packaging, and Kubernetes deployment settings. |

## Application Entry Point

The module contains one application class in the `com.openframe.config` package:

```java
package com.openframe.config;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import lombok.extern.slf4j.Slf4j;

@SpringBootApplication
@Slf4j
public class ConfigServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

### `ConfigServerApplication`

`ConfigServerApplication` is the executable application class. Its `main` method passes the application class and command-line arguments to `SpringApplication.run`.

The class-level annotations establish the following behavior:

- `@SpringBootApplication` marks the class as a Spring Boot application and combines the conventional configuration, auto-configuration, and component-scanning behavior expected by the service.
- `@Slf4j` generates a logger field for the class. The current entry point does not emit a startup message directly, but the generated logger is available for future application-level diagnostics.

No explicit component registration or custom startup hook is present in this class. Consequently, startup behavior should be understood as framework-driven and dependency-driven rather than implemented in the entry point itself.

## Startup Flow

At runtime, the process follows a short bootstrap sequence:

```mermaid
sequenceDiagram
    participant Runtime as "Java Runtime"
    participant App as "ConfigServerApplication"
    participant Boot as "SpringApplication"
    participant Context as "Spring Application Context"
    participant Core as "openframe-config-core"
    participant Service as "Configuration Service"

    Runtime->>App: Invoke main(args)
    App->>Boot: Run ConfigServerApplication with args
    Boot->>Context: Create and configure context
    Context->>Core: Discover configuration components
    Core-->>Context: Register controllers, properties, and repair support
    Context-->>Boot: Refresh application context
    Boot->>Service: Start managed service
    Service-->>Runtime: Accept configuration-service work
```

The entry point does not manually invoke any component from `openframe-config-core`. Spring discovers and wires those components as part of context creation. This keeps the executable module decoupled from the implementation details of configuration storage and configuration-related request handling.

## Dependency Assembly

The module tree identifies `openframe-config-core` as the primary implementation dependency for this service. Its relevant components are:

- `LoggingConfigController`, which represents the configuration-service controller surface for logging configuration.
- `ConfigGitCacheRepair`, which represents configuration Git-cache repair behavior.
- `ConfigServerConfiguration`, which represents configuration-server setup and properties.

The application module contributes the process boundary; the library contributes the service behavior.

```mermaid
flowchart TD
    App["Openframe Config Server App"] -->|"starts"| Context["Spring Application Context"]
    Context --> Config["ConfigServerConfiguration"]
    Context --> Logging["LoggingConfigController"]
    Context --> Cache["ConfigGitCacheRepair"]
    Config -->|"configures"| Service["Configuration Service"]
    Logging -->|"handles logging configuration"| Service
    Cache -->|"repairs configuration cache"| Service
```

### Dependency Boundary

The boundary between the executable and the reusable library is important for maintenance:

1. Changes to the application class affect process startup and application-context creation.
2. Changes to configuration endpoints, configuration properties, or cache repair belong to the configuration-core implementation.
3. Changes to environment-specific values belong to tenant configuration and deployment manifests rather than the Java entry point.

This separation allows the same configuration-core behavior to be packaged behind a small, stable application launcher.

## Runtime Configuration

The application class does not declare configuration properties or hard-code service addresses. Runtime configuration is therefore expected to be resolved through Spring Boot configuration mechanisms and the configuration-core implementation.

The repository ecosystem records the configuration service as the `openframe-config` Maven application and as a container image named `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-config`. The tenant deployment uses this image for the platform configuration service. Exact values such as ports, credentials, repository locations, and environment-specific endpoints should be taken from the active service configuration and deployment manifests, not inferred from the entry-point class.

## Request And Configuration Flow

The entry point does not expose routes directly. Once the context is running, requests and configuration operations are delegated to beans supplied by the configuration implementation.

```mermaid
flowchart LR
    Client["Configuration Consumer"] --> Service["Running Configuration Service"]
    Service --> Controller["LoggingConfigController"]
    Controller --> Config["ConfigServerConfiguration"]
    Config --> Source["Configured Configuration Source"]
    Source --> Config
    Config --> Controller
    Controller --> Client
    Repair["ConfigGitCacheRepair"] -.->|"repair path"| Source
```

The diagram distinguishes normal configuration handling from cache repair. The exact transport and route details are owned by the configuration-core implementation and are not defined in `ConfigServerApplication`.

## Deployment Relationship

The service is delivered as one of the tenant's OpenFrame service images. The repository's release workflow generates metadata for the `openframe-config` image, and the tenant deployment references that image in its platform configuration.

```mermaid
flowchart TD
    SourceCode["Tenant Source Code"] --> Build["Application Build"]
    Build --> Image["openframe-config Image"]
    Image --> Platform["Platform Deployment"]
    Platform --> Pod["Config Server Pod"]
    Pod --> Context["Spring Application Context"]
    Context --> Service["Running Configuration Service"]
```

Operationally, a failed application-context startup prevents the configuration service from becoming ready. Because other services may depend on centralized configuration, startup diagnostics should distinguish among:

- JVM or process-launch failures.
- Spring application-context creation failures.
- Missing or invalid runtime configuration.
- Failures in configuration-core components during initialization.
- Downstream configuration-source or cache failures.

## Observability And Logging

The `@Slf4j` annotation supplies a logger to `ConfigServerApplication`, but the current class does not log from its `main` method. Startup, bean creation, and request-level logging are expected to come from Spring Boot and the assembled configuration-core components.

For troubleshooting, inspect logs in this order:

1. Process launch and JVM errors.
2. Spring Boot context initialization messages.
3. Configuration-core bean creation or configuration-source errors.
4. Configuration cache repair messages associated with `ConfigGitCacheRepair`.
5. Request-level diagnostics associated with `LoggingConfigController`.

## Failure Modes

| Failure point | Likely effect | Investigation focus |
| --- | --- | --- |
| `main` method is not invoked | No service process starts | Container command, image entrypoint, and JVM launch configuration. |
| `SpringApplication.run` fails | Process exits during startup | Spring Boot exception chain and active profiles. |
| Component scanning or auto-configuration fails | Application context cannot refresh | Package placement, dependency versions, and bean-creation errors. |
| Configuration-server properties are invalid | Service starts incompletely or fails readiness | `ConfigServerConfiguration` and environment-specific configuration. |
| Configuration cache cannot be repaired | Configuration retrieval may be degraded | `ConfigGitCacheRepair`, source availability, and writable cache storage. |
| Logging configuration handling fails | Logging configuration operations may fail | `LoggingConfigController` and its backing configuration source. |

## Maintenance Guidance

When modifying this module:

- Keep `ConfigServerApplication` focused on application bootstrap.
- Avoid adding service logic to the `main` method.
- Prefer configuration-core changes for controllers, configuration properties, and cache behavior.
- Preserve the package location unless component-scanning boundaries are updated deliberately.
- Validate application-context startup after changing dependency versions or configuration-core components.
- Treat deployment manifests and runtime configuration as part of the service contract when changing startup assumptions.

## Summary

Openframe Config Server App is a deliberately thin Spring Boot launcher. `ConfigServerApplication` starts the application context, while `openframe-config-core` supplies the configuration-server implementation assembled into that context. This design keeps startup concerns, configuration behavior, and deployment concerns separate, making the module easy to package and allowing the reusable configuration implementation to evolve independently of the process entry point.
