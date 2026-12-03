# Openframe Config Core

## Purpose

Openframe Config Core is the configuration-server foundation used by the `openframe-config` service. It combines Spring Cloud Config Server startup, recovery of a persistent JGit working copy, and a controlled HTTP endpoint for serving Logback XML resources.

The module is published by the OpenFrame OSS Library as `com.openframe.oss:openframe-config-core` at version `7.0.11` and is consumed by the tenant repository's Openframe Config Server application. The application entry point is `ConfigServerApplication`; the module supplies the configuration and operational components that make the server usable in a containerized deployment.

## Responsibilities

The module has three focused responsibilities:

1. **Enable the configuration server** through Spring Cloud Config Server.
2. **Repair the Git-backed configuration cache** before the web server accepts requests.
3. **Serve logging configuration resources** while rewriting classpath includes so remote services resolve nested resources from the configuration server.

## Architecture Overview

```mermaid
flowchart TD
    App["Openframe Config Server Application"] --> Config["ConfigServerConfiguration"]
    Config --> Cloud["Spring Cloud Config Server"]
    Cloud --> Git["Git-backed configuration repository"]
    Startup["Application startup"] --> Repair["ConfigGitCacheRepair"]
    Repair --> Cache["Persistent JGit cache"]
    Cache --> Cloud
    Client["Configuration client"] --> Logging["LoggingConfigController"]
    Logging --> Resource["Classpath logging XML"]
    Logging --> Client
```

`ConfigServerConfiguration` activates the Spring Cloud Config Server infrastructure. `ConfigGitCacheRepair` operates on the local Git cache during startup, before normal request handling. `LoggingConfigController` is an explicit web surface for Logback resources and is independent of the Git cache repair path.

## Components

### Config Server Configuration

Source: [ConfigServerConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigServerConfiguration.java)

`ConfigServerConfiguration` is a Spring configuration class annotated with `@EnableConfigServer`. Its purpose is deliberately small: importing the module into the Openframe Config Server application enables Spring Cloud Config Server without requiring the application to duplicate that bootstrap configuration.

The class has no application logic or configurable methods. Spring Cloud Config Server supplies the request handling and repository access behavior around it.

### Config Git Cache Repair

Source: [ConfigGitCacheRepair.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigGitCacheRepair.java)

`ConfigGitCacheRepair` is a conditional Spring configuration component. It is created only when `spring.cloud.config.server.git.basedir` is configured, because that property identifies the local working copy that needs repair.

At `@PostConstruct`, it performs the following sequence:

1. Resolves the `.git` directory below the configured cache directory.
2. Returns without changes when the cache is not an existing Git directory.
3. Walks the Git directory and removes stale files whose names end in `.lock`.
4. Opens the repository with JGit and checks its status.
5. If the working copy is dirty, performs a hard reset and forced clean, including clean directories.
6. If repair fails because of an I/O error, a JGit error, or another runtime failure, recursively deletes the cache so Spring Cloud Config can clone it again on a later request.

This protects the service from a common persistent-volume failure mode: a pod can stop during a branch switch, leaving a half-checked-out repository or stale lock files. The repair runs during initialization, before request processing, reducing the chance that concurrent requests encounter the damaged checkout.

```mermaid
flowchart TD
    Start["Application initialization"] --> Configured{{"Git base directory configured?"}}
    Configured -->|"No"| Skip["Skip repair"]
    Configured -->|"Yes"| GitDir{{"Cache contains .git?"}}
    GitDir -->|"No"| Ready["Continue startup"]
    GitDir -->|"Yes"| Locks["Delete stale lock files"]
    Locks --> Status["Read JGit status"]
    Status --> Clean{{"Working copy clean?"}}
    Clean -->|"Yes"| Ready
    Clean -->|"No"| Reset["Hard reset and clean"]
    Reset --> Ready
    Locks -->|"Failure"| Wipe["Delete cache directory"]
    Status -->|"Failure"| Wipe
    Reset -->|"Failure"| Wipe
    Wipe --> Reclone["Allow Spring Cloud Config to re-clone"]
```

The fallback is intentionally destructive to the local cache. The cache is treated as a recoverable clone rather than the authoritative source of configuration; the authoritative repository remains external to this component.

### Logging Config Controller

Source: [LoggingConfigController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/controller/LoggingConfigController.java)

`LoggingConfigController` is a REST controller rooted at `/logging`. It exposes Logback XML resources stored under the `logging/` classpath directory.

The endpoint is:

| Method | Path | Response | Behavior |
| --- | --- | --- | --- |
| `GET` | `/logging/{filename}` | `application/xml` | Returns an allowed, existing logging XML resource, or `404 Not Found` |

The filename is restricted by the pattern `[a-z0-9-]+\\.xml`. This allow-list prevents the path variable from being used to request unrelated classpath resources such as application configuration files. The controller also checks that the resolved resource exists before reading it.

When a resource is found, its contents are read as UTF-8. Classpath include declarations beginning with `resource="logging/` are rewritten to URL-based includes rooted at the current request context and `/logging/`. This matters when another service downloads the main XML file over HTTP: nested includes must resolve against the configuration server rather than the downloading service's own classpath.

```mermaid
sequenceDiagram
    participant Service as "Configuration client"
    participant Controller as "LoggingConfigController"
    participant Classpath as "Classpath logging resources"

    Service->>Controller: GET /logging/{filename}
    Controller->>Controller: Validate filename allow-list
    Controller->>Classpath: Check resource and read UTF-8 content
    Classpath-->>Controller: Logback XML
    Controller->>Controller: Rewrite logging includes to server URLs
    Controller-->>Service: 200 application/xml
    Service->>Controller: GET rewritten nested logging resource
    Controller-->>Service: 200 application/xml
```

Invalid filenames and missing resources are logged as warnings and return `404`. Read failures are converted to `UncheckedIOException`, allowing the application error handling layer to process an unexpected classpath read failure.

## Request And Startup Flows

### Configuration Server Startup

The Openframe Config Server application imports the module's Spring configuration. Spring Boot discovers `ConfigServerConfiguration`, which enables the Spring Cloud Config Server infrastructure. If a Git base directory is configured, `ConfigGitCacheRepair` runs during bean initialization before the embedded web server is ready to handle normal traffic.

```mermaid
flowchart LR
    Boot["Spring Boot startup"] --> Discover["Discover module configuration"]
    Discover --> Enable["Enable Spring Cloud Config Server"]
    Enable --> Repair["Repair persistent Git cache"]
    Repair --> Web["Start web server"]
    Web --> Requests["Serve configuration requests"]
```

### Logging Resource Retrieval

A service requests a Logback XML file from `/logging`. The controller validates the filename, loads only resources below `logging/`, rewrites nested classpath includes to server-relative HTTP URLs, and returns XML. A client can then request each rewritten include from the same configuration server.

## Configuration And Operational Assumptions

The module's repair behavior depends on the following Spring property:

- `spring.cloud.config.server.git.basedir`: local directory containing the Spring Cloud Config Git cache. When absent, the repair component is not enabled.

Other Git repository settings, such as the remote URI, credentials, branch, and refresh behavior, belong to the Spring Cloud Config Server configuration consumed by the host application. They are not defined by the three components documented here.

Operationally, the Git base directory should be writable by the service and should be located on the persistent volume intended for the configuration cache. Because repair may remove the cache after an unrecoverable error, deployments should ensure that the service can clone the configured repository again.

## Security And Reliability Boundaries

- **Resource allow-listing:** only lowercase letters, digits, hyphens, and the `.xml` suffix are accepted for logging resource names.
- **Resource scoping:** resources are resolved below the fixed `logging/` classpath directory.
- **No cache trust:** a dirty or locked local Git checkout is reset or discarded rather than treated as authoritative.
- **Startup isolation:** cache repair occurs during initialization, before ordinary request traffic.
- **Explicit missing-resource behavior:** invalid or absent logging resources return `404` rather than exposing arbitrary classpath content.
- **UTF-8 handling:** logging XML is read with an explicit character set.

## Module Integration

Openframe Config Core is an upstream library module, not a standalone executable. In this repository it is part of the Openframe Config Server service and is published as the Maven artifact `com.openframe:openframe-config` at version `1.0.0-SNAPSHOT`. The service also consumes the library artifact `com.openframe.oss:openframe-config-core` pinned at version `7.0.11`.

The module's direct runtime boundary is therefore:

```mermaid
flowchart LR
    TenantApp["Openframe Config Server application"] -->|"uses"| Library["Openframe Config Core library"]
    Library -->|"enables"| Spring["Spring Cloud Config Server"]
    Library -->|"reads"| GitCache["Persistent Git cache"]
    Library -->|"serves"| LoggingFiles["Classpath logging XML"]
    ConfigClients["Configuration clients"] -->|"HTTP requests"| TenantApp
```

The library source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). This documentation links directly to the verified source files there because the components are assembled into the tenant service from that upstream artifact.

## Failure Modes And Recovery

| Condition | Result |
| --- | --- |
| Git base directory is not configured | Cache repair is disabled; Spring Cloud Config uses its normal behavior |
| Cache directory has no `.git` directory | Repair exits without modifying the directory |
| Stale Git lock files exist | Lock files are removed before status inspection |
| Working copy is dirty | JGit hard reset and forced clean restore the checkout |
| Repair cannot complete | The cache directory is deleted so it can be cloned again |
| Logging filename violates the allow-list | The controller returns `404` and logs a warning |
| Logging resource does not exist | The controller returns `404` and logs a warning |
| Logging resource cannot be read | An unchecked I/O failure is raised |

## Scope And Non-Responsibilities

Openframe Config Core does not define the configuration repository's business properties, tenant-specific configuration values, Git credentials, deployment manifests, or client-specific configuration contracts. It provides the server enablement and the two operational extensions required by the host service: cache recovery and remote logging-resource delivery.
