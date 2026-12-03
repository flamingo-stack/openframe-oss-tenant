# Openframe Config Applications

Openframe Config Applications is the executable entry-point module for the OpenFrame configuration service. It contains the Spring Boot application class that starts the configuration server and assembles the configuration capabilities supplied by the OpenFrame Config Core library.

The module is intentionally small: application bootstrap belongs here, while configuration-server behavior, logging configuration, and configuration-repository recovery are provided by the service-core layer. This separation keeps the deployable application easy to discover and allows the shared configuration behavior to be reused and tested independently.

## Purpose and Scope

Openframe Config Applications is responsible for:

- Defining the process entry point for the configuration service.
- Bootstrapping a Spring application context through Spring Boot.
- Enabling component scanning and auto-configuration with `@SpringBootApplication`.
- Providing the runtime host for the configuration-server functionality supplied by Openframe Config Core.
- Emitting application logs through Lombok's `@Slf4j` integration when startup or application-level logging is added.

The module does not define configuration endpoints, repository access, Git-cache repair, or logging-configuration operations itself. Those concerns are represented by the adjacent Openframe Config Core components, including `ConfigServerConfiguration`, `ConfigGitCacheRepair`, and `LoggingConfigController`.

## Architecture Overview

The application follows a thin-bootstrap architecture. The executable class starts Spring Boot; Spring then discovers the configuration-server components and supporting infrastructure on the classpath.

```mermaid
flowchart LR
    Process["Java Process"] --> Entry["ConfigServerApplication"]
    Entry --> Boot["SpringApplication"]
    Boot --> Context["Spring Application Context"]
    Context --> ConfigCore["Openframe Config Core"]
    ConfigCore --> ServerConfig["ConfigServerConfiguration"]
    ConfigCore --> CacheRepair["ConfigGitCacheRepair"]
    ConfigCore --> LoggingController["LoggingConfigController"]
    Context --> Runtime["Running Configuration Service"]
```

### Component Responsibilities

| Component | Responsibility | Ownership |
| --- | --- | --- |
| `ConfigServerApplication` | Main class and Spring Boot bootstrap | Openframe Config Applications |
| `SpringApplication` | Creates and runs the Spring application context | Spring Boot |
| `ConfigServerConfiguration` | Supplies configuration-server infrastructure | Openframe Config Core |
| `ConfigGitCacheRepair` | Provides configuration Git-cache repair behavior | Openframe Config Core |
| `LoggingConfigController` | Exposes logging-configuration behavior | Openframe Config Core |

The application class is located at [`ConfigServerApplication.java`](https://github.com/flamingo-stack/openframe-oss-tenant/blob/main/openframe/services/openframe-config/src/main/java/com/openframe/config/ConfigServerApplication.java).

## Bootstrap Flow

The `main` method passes the application class and command-line arguments to `SpringApplication.run`. Spring Boot then builds the application context and starts the service according to the configuration available in the deployment environment.

```mermaid
sequenceDiagram
    participant JVM as "JVM"
    participant App as "ConfigServerApplication"
    participant Boot as "SpringApplication"
    participant Context as "Application Context"
    participant Core as "Openframe Config Core"
    JVM->>App: Invoke main(args)
    App->>Boot: Run ConfigServerApplication with args
    Boot->>Context: Create and configure context
    Context->>Core: Discover configuration components
    Core-->>Context: Register server and support beans
    Context-->>Boot: Context is ready
    Boot-->>JVM: Configuration service is running
```

### Startup Sequence

1. The JVM loads `com.openframe.config.ConfigServerApplication`.
2. The static `main` method receives the process arguments.
3. `SpringApplication.run` creates the Spring Boot runtime.
4. `@SpringBootApplication` activates Spring Boot auto-configuration and component scanning from the application package.
5. Configuration-server infrastructure and related beans are registered from Openframe Config Core and other runtime dependencies.
6. The application context completes initialization.
7. The process remains active as the configuration service until it is stopped by the runtime environment.

## Application Class

The module contains one supplied core component:

| Symbol | Role |
| --- | --- |
| `com.openframe.config.ConfigServerApplication` | Spring Boot application entry point |

Its implementation has three relevant characteristics:

- `@SpringBootApplication` identifies the class as the application configuration and enables the standard Spring Boot startup model.
- `@Slf4j` generates a class-level logger field through Lombok.
- `main(String[] args)` delegates process startup to `SpringApplication.run`.

```java
@SpringBootApplication
@Slf4j
public class ConfigServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

There is no custom startup branching, manual bean construction, explicit port configuration, or shutdown logic in this class. Such behavior is expected to come from Spring Boot configuration, service configuration files, and the Openframe Config Core implementation.

## Runtime Composition

Openframe Config Applications is the tenant repository's application wrapper around the OpenFrame OSS Library configuration components. The repository consumes the pinned `com.openframe.oss:openframe-config-core` artifact at version `7.0.11`, as recorded in the repository ecosystem metadata.

At runtime, the composition can be viewed in three layers:

```mermaid
flowchart TD
    Application["Openframe Config Applications"] --> Bootstrap["Spring Boot Bootstrap"]
    Bootstrap --> ConfigArtifact["openframe-config-core 7.0.11"]
    ConfigArtifact --> Server["Configuration Server"]
    ConfigArtifact --> Recovery["Git Cache Repair"]
    ConfigArtifact --> Logging["Logging Configuration Controller"]
    Server --> Consumers["OpenFrame Services"]
```

### Application Layer

The application layer supplies the process boundary and the conventional Spring Boot startup contract. It is the layer built into the `openframe-config` service image.

### Configuration-Service Layer

Openframe Config Core supplies the configuration-server behavior. The application class does not know how configuration is stored, retrieved, refreshed, or exposed; it only makes those components part of a running Spring context.

### Platform Layer

The deployment environment supplies externalized settings, service discovery, credentials, network access, and lifecycle management. These settings are not hard-coded in `ConfigServerApplication`.

## Configuration and Dependencies

The bootstrap class accepts command-line arguments without interpreting them. Spring Boot and the composed configuration modules resolve runtime settings from the normal Spring configuration sources, such as packaged configuration, environment variables, command-line properties, and deployment-provided configuration.

The application therefore depends on the following runtime conditions:

- A compatible Java runtime and Spring Boot dependency set.
- The OpenFrame Config Core artifact and its transitive dependencies.
- Configuration values required by the configuration-server implementation.
- Access to the configuration repository or backing store expected by the selected configuration-server setup.
- Network and credential configuration for services that consume or publish configuration.

Because the provided application class contains no property declarations, the authoritative property names and defaults must be taken from the Openframe Config Core configuration classes and the service deployment configuration. This module should not be treated as the source of truth for those values.

## Service Interactions

The configuration service sits upstream of the other OpenFrame service applications. Those applications are separate deployable modules and are not directly called by `ConfigServerApplication`; instead, they obtain configuration through the configuration-server capabilities composed into the Spring context.

```mermaid
flowchart LR
    ConfigService["Openframe Config Applications"] --> ConfigStore["Configuration Repository"]
    ConfigService --> ConfigEndpoint["Configuration Server Endpoint"]
    Api["Openframe API"] --> ConfigEndpoint
    Client["Openframe Client"] --> ConfigEndpoint
    Gateway["Openframe Gateway"] --> ConfigEndpoint
    Management["Openframe Management"] --> ConfigEndpoint
    Stream["Openframe Stream"] --> ConfigEndpoint
```

The diagram expresses the service boundary rather than a hard-coded endpoint contract. Exact routes, authentication requirements, repository providers, and refresh semantics belong to the configuration-server implementation and deployment manifests.

## Lifecycle and Shutdown

Spring Boot owns the application lifecycle after `SpringApplication.run` returns. The process normally remains active while the application context is running. Shutdown is initiated by the hosting platform or by a JVM termination signal, after which Spring closes the application context and invokes lifecycle callbacks registered by the composed components.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Initializing: "SpringApplication.run"
    Initializing --> Running: "Context ready"
    Running --> Stopping: "Termination signal"
    Stopping --> Stopped: "Context closed"
    Stopped --> [*]
```

No application-specific shutdown hook is declared in the supplied class. Operational shutdown behavior should therefore be evaluated in the Spring Boot version, the service configuration, and the Openframe Config Core beans.

## Observability

The class is annotated with `@Slf4j`, which provides a logger for application-level messages. The supplied implementation does not currently write startup messages directly, but the generated logger is available to future bootstrap diagnostics.

Operational observability is expected to be supplied by the composed service and its deployment environment, including:

- Spring Boot startup and failure logs.
- Configuration-server request and repository logs.
- Git-cache repair diagnostics from `ConfigGitCacheRepair`.
- Logging configuration operations handled by `LoggingConfigController`.
- Container, orchestration, and readiness signals managed outside this class.

When diagnosing startup failures, distinguish between failures before the application context is created and failures in configuration-server beans after component discovery. The former usually indicate runtime or classpath problems; the latter usually indicate missing configuration, unavailable backing services, or dependency initialization failures.

## Failure Scenarios

| Scenario | Likely stage | Investigation focus |
| --- | --- | --- |
| JVM cannot load the main class | Process startup | Image contents, classpath, Java runtime |
| Spring context fails immediately | Application initialization | Dependency versions, auto-configuration, bean creation logs |
| Configuration repository is unavailable | Configuration-server initialization or request handling | Repository URL, credentials, DNS, network policy |
| Git cache is inconsistent | Configuration repository support | `ConfigGitCacheRepair` diagnostics and repository state |
| Consumers cannot obtain configuration | Runtime request handling | Service discovery, authentication, routes, and client configuration |
| Logging changes are not applied | Logging configuration handling | `LoggingConfigController` behavior and deployment permissions |

The application class itself has no fallback path. A failure from `SpringApplication.run` is propagated through the normal Spring Boot startup path, so the process should be considered unhealthy unless the hosting platform observes a successful readiness state.

## Deployment Boundary

The repository publishes an `openframe-config` service image as part of its release workflow. The tenant deployment metadata identifies the configuration image as:

```text
ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-config
```

The application image is consumed by the tenant deployment's platform configuration. The image, service name, port exposure, probes, environment variables, and external dependencies are deployment concerns rather than responsibilities of `ConfigServerApplication`.

## Testing and Maintenance Guidance

Changes to this module should preserve the thin-bootstrap contract unless there is a deliberate architectural reason to add application-specific behavior.

Recommended checks include:

1. Compile the `openframe-config` service with the configured dependency versions.
2. Start the application in an environment containing the required configuration-server settings.
3. Verify that the Spring context reaches a ready state.
4. Exercise configuration retrieval through the deployment's documented route.
5. Confirm that repository access and Git-cache repair failures are visible in logs.
6. Validate graceful termination under the target container or service manager.

When modifying configuration behavior, prefer changes in Openframe Config Core or deployment configuration rather than adding logic to the application entry point. When modifying startup behavior, keep the `main` method as the single, conventional delegation point so Spring Boot lifecycle semantics remain intact.

## Summary

Openframe Config Applications is the executable shell for the OpenFrame configuration service. Its single core component, `ConfigServerApplication`, delegates to Spring Boot and relies on Openframe Config Core for the actual configuration-server capabilities. This design makes the module straightforward to launch, while placing repository access, cache recovery, logging control, and configuration-server behavior in the appropriate shared service layer.
