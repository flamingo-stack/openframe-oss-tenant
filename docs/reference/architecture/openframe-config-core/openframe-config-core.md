# Openframe Config Core

## Overview

Openframe Config Core is the shared Spring Cloud Config Server module used by the OpenFrame configuration service. It enables the service to serve centralized application configuration, recover a damaged local Git-backed configuration cache during startup, and expose the module's packaged Logback XML resources to downstream services over HTTP.

The module is published by OpenFrame OSS Library as `com.openframe.oss:openframe-config-core`, pinned by this repository at version `7.0.11`. The module runs in this repository's `openframe/services/openframe-config` service alongside the service application bootstrap.

The implementation is provided by three Spring-managed components:

- `ConfigServerConfiguration` enables the Spring Cloud Config Server runtime.
- `ConfigGitCacheRepair` repairs or removes an interrupted Git working copy before the service accepts requests.
- `LoggingConfigController` serves allow-listed logging configuration files and rewrites their classpath includes to server-relative HTTP includes.

## Architecture Overview

Openframe Config Core sits between configuration consumers and the Git-backed configuration repository. Spring Cloud Config owns configuration lookup and refresh behavior, while the module contributes startup recovery and a small HTTP resource controller for shared logging configuration.

```mermaid
flowchart LR
    Client["OpenFrame Service"] -->|"Requests configuration"| ConfigServer["Spring Cloud Config Server"]
    ConfigServer -->|"Reads configuration"| GitCache["Local Git Configuration Cache"]
    GitCache -->|"Backed by"| GitRepo["Configuration Git Repository"]
    Startup["Service Startup"] --> Repair["Config Git Cache Repair"]
    Repair -->|"Cleans or wipes"| GitCache
    Client -->|"GET /logging/{filename}"| Logging["Logging Config Controller"]
    Logging -->|"Reads packaged XML"| Resources["Classpath logging resources"]
    Logging -->|"Rewrites includes"| Client
```

### Component Responsibilities

| Component | Spring Role | Responsibility |
| --- | --- | --- |
| `ConfigServerConfiguration` | Configuration class and `@EnableConfigServer` entry point | Activates the Spring Cloud Config Server infrastructure. |
| `ConfigGitCacheRepair` | Conditional configuration component | Removes stale JGit lock files, resets dirty state, and wipes an unrecoverable cache. |
| `LoggingConfigController` | REST controller at `/logging` | Validates and serves packaged Logback XML files while rewriting classpath include references. |

## Configuration Server Enablement

`ConfigServerConfiguration` is intentionally minimal. Its `@Configuration` annotation registers the class with Spring, and `@EnableConfigServer` enables the Spring Cloud Config Server infrastructure supplied by the Spring Cloud dependency stack.

This component does not define repository credentials, the Git URI, search paths, or the local cache location. Those values belong to the service's Spring configuration. The cache repair component activates only when `spring.cloud.config.server.git.basedir` is configured.

Source: [`ConfigServerConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigServerConfiguration.java)

## Git Cache Repair

### Purpose

`ConfigGitCacheRepair` addresses a failure mode in which a pod stops during a JGit branch switch. The persistent-volume clone can be left dirty, partially checked out, or protected by stale `.lock` files. A later Spring Cloud Config request may fail before the normal force-pull or checkout recovery path can run.

The repair runs from `@PostConstruct`, before the embedded server begins handling requests. This startup timing is important because it allows the component to repair the clone while no application request should be using it.

### Activation and Inputs

The component is active only when the property `spring.cloud.config.server.git.basedir` is present. Spring injects that property as a `Path`, which becomes the cache directory inspected by the repair process.

The repair logic assumes the cache directory contains the standard `.git` directory when it represents an existing clone. If that directory is absent, the component returns without creating or modifying the cache.

### Repair Sequence

```mermaid
flowchart TD
    Start["Application startup"] --> GitDir["Check cache/.git"]
    GitDir -->|"Missing"| Skip["Skip repair"]
    GitDir -->|"Present"| Locks["Find stale .lock files"]
    Locks --> Delete["Delete stale lock files"]
    Delete --> Status["Open repository and inspect status"]
    Status -->|"Clean"| Ready["Leave cache unchanged"]
    Status -->|"Dirty"| Reset["Hard reset and force clean"]
    Reset --> Ready
    Delete -->|"I O, Git, or runtime failure"| Wipe["Delete cache directory"]
    Status -->|"I O, Git, or runtime failure"| Wipe
    Wipe --> Reclone["Spring Cloud Config can re-clone later"]
```

### Recovery Steps

1. Resolve the configured cache directory's `.git` path.
2. Return immediately if `.git` is not a directory.
3. Walk the Git directory recursively and identify regular files whose names end in `.lock`.
4. Delete each stale lock file and log the deletion.
5. Open the repository with JGit and inspect its status.
6. If the working tree is dirty, perform a hard reset and force-clean untracked files and directories.
7. If any checked operation fails, log a warning and recursively delete the complete cache directory. Spring Cloud Config can then recreate the clone on a later request.

The fallback is deliberately destructive: it removes the local cache rather than attempting to preserve a repository that may be inconsistent. A failure to wipe the directory is surfaced as an `UncheckedIOException`.

### Operational Considerations

- The configured cache directory is mutable state and should normally be backed by the same persistent volume used by the Config Server.
- A hard reset discards local changes in the cache. The cache is treated as a disposable checkout, not as a source of authoritatively edited configuration.
- The wipe fallback causes a later re-clone, so Git connectivity and credentials must remain available after startup.
- Repair activity is recorded through the component's warning-level logs, including stale locks, dirty caches, and unrecoverable repairs.

Source: [`ConfigGitCacheRepair.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigGitCacheRepair.java)

## Logging Configuration Delivery

### Endpoint

`LoggingConfigController` is mapped to `/logging` and exposes a filename-based GET resource:

```text
GET /logging/{filename}
```

The response is declared as `application/xml`. A matching resource is returned with HTTP 200. A filename that is not permitted by the allow-list, or a permitted filename that does not exist in the packaged resources, returns HTTP 404.

### Filename Safety

The controller accepts only filenames matching the pattern `[a-z0-9-]+\\.xml`. This limits requests to lower-case, numeric, hyphenated XML filenames and prevents the path variable from being used to address unrelated classpath resources such as `application.yml`.

The resource is resolved beneath the fixed `logging/` classpath directory. The controller checks both the filename pattern and resource existence before reading content.

### Include Rewriting

Logging XML resources can contain classpath includes beginning with `resource="logging/`. Because a downstream service downloads the configuration over HTTP, those includes must resolve against the Config Server rather than the downstream service's own classpath.

For a valid request, the controller:

1. Reads the resource as UTF-8.
2. Builds the current server context path from the incoming servlet request.
3. Appends `/logging/` to form the logging resource base URL.
4. Replaces the known classpath include prefix with an HTTP `url=` prefix.
5. Returns the transformed XML body.

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Service"
    participant Controller as "Logging Config Controller"
    participant Classpath as "Classpath logging resources"

    Service->>Controller: GET /logging/{filename}
    Controller->>Controller: Validate filename allow-list
    Controller->>Classpath: Read logging/{filename} as UTF-8
    Classpath-->>Controller: Logback XML content
    Controller->>Controller: Build context-relative logging URL
    Controller->>Controller: Rewrite classpath includes to URL includes
    Controller-->>Service: 200 application/xml
```

### Failure Behavior

If validation fails or the resource is absent, the controller logs a warning containing the requested filename and returns `404 Not Found`. If the resource exists but cannot be read, the controller converts the checked `IOException` into an `UncheckedIOException`, allowing the application-level error handling path to process the failure.

Source: [`LoggingConfigController.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/controller/LoggingConfigController.java)

## Request and Startup Flows

### Configuration Request Flow

The Config Server enablement supplies the configuration-serving runtime. A service requests its configuration from the Config Server, which uses the configured Git-backed repository and local cache. The module's repair logic is not part of the normal request path; it runs before request handling to make that cache usable.

### Logging Resource Request Flow

Logging configuration is a separate resource path. A service requests an allow-listed XML file from `/logging`, and the controller returns XML whose include references point back to the Config Server. This allows a single packaged logging configuration set to be shared without requiring every consuming service to contain the same resources.

## Integration Boundary

Openframe Config Core is consumed by the `openframe-config` service in this repository. The surrounding service provides the application bootstrap and deployment configuration, while this library supplies the reusable Config Server, Git cache recovery, and logging-resource behavior.

The module does not itself define:

- A Git repository location or credentials.
- Service-specific configuration keys.
- A separate persistence model.
- Authentication or authorization rules for the logging endpoint.
- A client-side refresh scheduler.

Those concerns must be supplied by the host service or the broader Spring Cloud deployment configuration.

## Published Artifact and Version

| Artifact | Version | Role |
| --- | --- | --- |
| `com.openframe.oss:openframe-config-core` | `7.0.11` | Shared library used by the Openframe Config service |

The artifact source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). The source links in this document are pinned to the revision used for the documented implementation.

## Design Summary

Openframe Config Core combines three focused responsibilities:

- **Enablement:** one configuration class turns on Spring Cloud Config Server.
- **Resilience:** one startup component makes a persistent Git cache recoverable after interrupted JGit operations, with a wipe-and-reclone fallback.
- **Distribution:** one controller serves safe, packaged Logback XML resources and adapts their includes for HTTP consumption.

Together, these components keep configuration delivery centralized while making the local Git cache self-healing and allowing shared logging configuration to be consumed by the other OpenFrame services.
