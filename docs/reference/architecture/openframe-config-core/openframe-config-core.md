# Openframe Config Core

## Overview

Openframe Config Core is the configuration-server support module used by the OpenFrame Config service. It packages Spring Cloud Config Server enablement, startup repair for a persistent Git-backed configuration cache, and an HTTP endpoint that serves approved Logback XML resources to downstream services.

The module is published by OpenFrame OSS Library as `com.openframe.oss:openframe-config-core` version `7.0.11` and is run by this repository's OpenFrame Config service. The application entry point is provided by the tenant's `ConfigServerApplication`.

Source implementation:

- [LoggingConfigController](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/controller/LoggingConfigController.java)
- [ConfigGitCacheRepair](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigGitCacheRepair.java)
- [ConfigServerConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigServerConfiguration.java)

## Responsibilities

Openframe Config Core has three closely related responsibilities:

1. **Enable configuration serving** through Spring Cloud Config Server.
2. **Recover the Git cache before requests are accepted** when a persistent-volume clone contains stale lock files or an interrupted checkout.
3. **Serve remote logging configuration** from a constrained classpath directory and rewrite nested includes so services fetch them from the Config service.

## Architecture Overview

```mermaid
flowchart TD
    Service["OpenFrame Config Service"] --> Boot["Spring Boot Startup"]
    Boot --> Enable["Config Server Enablement"]
    Boot --> Repair["Git Cache Repair"]
    ServiceRequest["Downstream Service Request"] --> ConfigEndpoint["Spring Cloud Config Server"]
    ServiceRequest --> LoggingEndpoint["GET /logging/{filename}"]
    Repair --> Cache["Persistent Git Cache"]
    LoggingEndpoint --> Resource["Classpath logging/*.xml"]
    LoggingEndpoint --> Rewrite["Rewrite classpath includes to server URLs"]
```

`ConfigServerConfiguration` activates the standard Spring Cloud Config Server. `ConfigGitCacheRepair` runs during bean initialization when a Git basedir is configured. `LoggingConfigController` is independently exposed under `/logging` and does not replace the normal configuration-server routes.

## Component Documentation

The detailed documentation is organized as follows:

- [Config Server Configuration](openframe-config-core/config-server-configuration/config-server-configuration.md)
- [Config Git Cache Repair](openframe-config-core/config-git-cache-repair/config-git-cache-repair.md)
- [Logging Configuration Controller](openframe-config-core/logging-config-controller/logging-config-controller.md)


### Configuration Server Enablement

[Config Server Configuration](openframe-config-core/config-server-configuration/config-server-configuration.md) declares the module as a Spring configuration and enables Spring Cloud Config Server. It is intentionally small: repository selection, backend settings, and environment-specific values remain outside this library component.

### Persistent Git Cache Recovery

[Config Git Cache Repair](openframe-config-core/config-git-cache-repair/config-git-cache-repair.md) protects startup when a pod terminates during a JGit branch switch. It removes stale `.lock` files, hard-resets dirty worktrees, cleans untracked files and directories, and wipes an unrecoverable cache so Spring Cloud Config can clone it again on a later request.

### Logging Configuration Delivery

[Logging Configuration Controller](openframe-config-core/logging-config-controller/logging-config-controller.md) serves only lower-case alphanumeric filenames ending in `.xml` from the `logging/` classpath directory. For a valid resource, it changes `resource="logging/..."` includes to URL-based includes rooted at the current request context, allowing the consuming service to resolve included resources from the Config service.

## Request and Startup Flows

### Startup Repair Flow

```mermaid
flowchart TD
    Start["Application Startup"] --> Property{"Git basedir configured?"}
    Property -->|"No"| Ready["Continue Startup"]
    Property -->|"Yes"| GitDir{"Cache contains .git directory?"}
    GitDir -->|"No"| Ready
    GitDir -->|"Yes"| Locks["Delete stale .lock files"]
    Locks --> Status["Inspect Git status"]
    Status --> Clean{"Worktree clean?"}
    Clean -->|"Yes"| Ready
    Clean -->|"No"| Reset["Hard reset and clean"]
    Reset --> Ready
    Locks --> Failure["Repair failure"]
    Status --> Failure
    Reset --> Failure
    Failure --> Wipe["Delete cache directory"]
    Wipe --> Reclone["Allow Spring Cloud Config to re-clone later"]
```

### Logging Resource Flow

```mermaid
sequenceDiagram
    participant Client as "Downstream Service"
    participant Config as "Config Service"
    participant Classpath as "Classpath Resource Store"

    Client->>Config: GET /logging/{filename}
    Config->>Config: Validate filename against the XML allow-list
    Config->>Classpath: Read logging/{filename}
    Classpath-->>Config: UTF-8 XML content
    Config->>Config: Rewrite logging resource includes to request URL
    Config-->>Client: XML response or 404
```

## Operational Behavior

### Git Cache Safety

The repair component is enabled only when `spring.cloud.config.server.git.basedir` is present. It operates before the web server accepts requests, which avoids competing with request-time Git operations. A clean cache is left untouched. A dirty cache is reset with `HARD` mode and cleaned forcefully, so local modifications and untracked files are discarded by design.

If repair cannot complete because of an I/O, JGit, or runtime failure, the cache directory is recursively deleted. The next Spring Cloud Config operation can then recreate the clone. Failure to delete the cache is surfaced as an unchecked I/O failure.

### Logging Endpoint Safety

The controller rejects names that do not match `[a-z0-9-]+\\.xml` or do not exist under `logging/`, returning HTTP 404. This prevents the path variable from being used to access unrelated classpath resources such as application configuration. Successful responses use `application/xml` and read content as UTF-8.

The include rewrite uses the request context path and the `/logging/` endpoint path. This is important when the Config service is deployed behind a gateway or under a non-root context path.

## Dependencies and Integration Boundary

Openframe Config Core is an upstream library component consumed by the tenant's OpenFrame Config service. The service also participates in the repository's shared configuration deployment, where the Config service is deployed as the `openframe-config` image. This module itself does not define database access, message consumption, or business-domain persistence.

The module relies on:

- Spring Boot configuration and bean lifecycle processing.
- Spring Cloud Config Server for configuration serving.
- JGit for inspecting and repairing the cached repository.
- Servlet request context information for constructing logging-resource URLs.

## Failure Modes and Diagnostics

| Area | Condition | Behavior |
|---|---|---|
| Git cache | No configured Git basedir | Repair bean is not activated. |
| Git cache | No `.git` directory | Startup continues without repair. |
| Git cache | Stale lock files | Lock files are logged and deleted. |
| Git cache | Dirty worktree | Repository is hard-reset and cleaned. |
| Git cache | Repair exception | Cache is wiped and a warning is logged. |
| Logging endpoint | Invalid or missing XML filename | HTTP 404 and a warning log. |
| Logging endpoint | Resource read failure | An unchecked I/O exception is raised. |

## Scope and Limitations

Openframe Config Core does not document or redefine the configuration keys consumed by individual services. Those values belong to the deployed Spring Cloud Config repository and environment overlays. It also does not authenticate the logging endpoint in the shown controller; access control, routing, and network exposure must therefore be supplied by the surrounding service and deployment configuration.
