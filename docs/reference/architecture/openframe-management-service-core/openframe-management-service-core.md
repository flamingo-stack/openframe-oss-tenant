# Openframe Management Service Core

## Purpose

Openframe Management Service Core is the management-plane runtime used by the `openframe-management` service in OpenFrame OSS Tenant. It is delivered by the `com.openframe.oss:openframe-management-service-core` Maven artifact at version `7.0.11` and is assembled with the tenant service application.

The module coordinates management operations that are shared across tenants and management-service instances:

- Bootstrapping agent secrets, client configuration, feature flags, versions, and integrated tool-agent definitions.
- Maintaining tenant-aware NATS JetStream streams.
- Exposing operational endpoints for integrated tools and device-index resynchronization.
- Enriching operating-system update records from Microsoft MSRC and CISA KEV data.
- Synchronizing Homebrew and winget package catalogs.
- Running guarded background jobs for publishing, API-key statistics, device-heartbeat status, and Fleet MDM setup.
- Providing Redis-backed scheduling locks and BCrypt password hashing.

The implementation is in the upstream OpenFrame OSS Library. The tenant repository consumes it as a pinned Maven dependency; the source links below point to the exact upstream revision represented by the supplied components.

## Architecture Overview

```mermaid
flowchart LR
    App["Openframe Management Application"] --> Config["Spring Configuration"]
    App --> Startup["Startup Initializers"]
    App --> Controllers["Management Controllers"]
    App --> Jobs["Scheduled Management Jobs"]
    Startup --> Documents["Mongo Configuration Documents"]
    Startup --> Streams["NATS JetStream Streams"]
    Controllers --> Services["Management Services"]
    Jobs --> Services
    Services --> Mongo["MongoDB Repositories"]
    Services --> Redis["Redis Locks and Counters"]
    Services --> Nats["NATS Publishers and Streams"]
    Jobs --> Vendors["MSRC, CISA, Homebrew, and winget"]
```

The module is a Spring component library rather than a standalone process. The `openframe-management` service supplies the application entry point and runtime configuration, while this artifact supplies component scanning, controllers, runners, schedulers, clients, and supporting services.

## Runtime Boundaries

| Boundary | Responsibility | Main Collaborators |
| --- | --- | --- |
| Spring Boot lifecycle | Creates beans and invokes ordered `ApplicationRunner` components | `ManagementConfiguration`, initializer classes |
| HTTP management API | Provides tool administration, device Pinot resynchronization, and a temporary compatibility endpoint | `IntegratedToolController`, `DevicePinotResyncController`, `ReleaseVersionController` |
| Persistence | Reads and updates tenant-scoped management documents | Mongo repositories and data services from the OpenFrame OSS Library |
| Eventing | Creates NATS streams and publishes client or tool-agent updates | `NatsStreamConfigurationInitializer`, NATS management and publisher services |
| Distributed coordination | Prevents duplicate scheduled work across replicas | ShedLock with Redis-backed providers |
| External catalogs | Retrieves OS-update and package metadata | CISA KEV, MSRC CVRF, Homebrew, and winget clients |

## Spring Configuration and Scheduling

### Management Configuration

[`ManagementConfiguration`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config/ManagementConfiguration.java) enables component scanning for `com.openframe` and exposes a BCrypt `PasswordEncoder`. This makes management-service components and shared OpenFrame components available in the same application context while ensuring password material is hashed with BCrypt.

[`ShedLockConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config/ShedLockConfig.java) enables Spring scheduling and scheduler locks. Its default lock lifetime is ten minutes. Lock keys are tenant-scoped through `OpenframeRedisKeyBuilder`, using the `openframe.shedlock.environment` value to separate environments.

Package-catalog synchronization has a separate lock executor. [`PackageCatalogSyncLockConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogSyncLockConfig.java) uses a global Redis key prefix because catalog synchronization replaces the catalog snapshot for a package-manager namespace.

## Startup Initialization

Startup initialization is deliberately idempotent where the underlying service supports update-or-create behavior. Failures in secret initialization are logged so the service can start and retry during a later deployment; configuration initialization failures can prevent successful startup when the required configuration is absent.

### Initialization Order

The explicit runner ordering establishes the dependencies below:

```mermaid
flowchart TD
    Start["Application Startup"] --> AgentConfig["Integrated Tool-Agent Configuration, Order 20"]
    AgentConfig --> ClientConfig["OpenFrame Client Configuration, Order 30"]
    ClientConfig --> ClientVersion["OpenFrame Client Version, Order 40"]
    ClientVersion --> FeatureFlags["OpenFrame Client Feature Flags, Order 50"]
    Start --> Secrets["Agent Log Key and Registration Secret"]
    Start --> StreamsInit["NATS Stream Configuration"]
```

- [`IntegratedToolAgentInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/IntegratedToolAgentInitializer.java) loads configured classpath JSON files. It applies deployment-provided versions for Fleet MDM and MeshCentral agents, updates OS minimum versions, and appends configured run arguments.
- [`OpenFrameClientConfigurationInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/OpenFrameClientConfigurationInitializer.java) loads `agent-configurations/client-configuration.json` and updates the persisted client configuration.
- [`OpenFrameClientVersionInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/OpenFrameClientVersionInitializer.java) reads the configured client version and delegates propagation to `ClientVersionService`. That propagation updates the client configuration and release-version tool agents.
- [`OpenFrameClientFeatureFlagsInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/OpenFrameClientFeatureFlagsInitializer.java) runs after the client configuration exists and applies configured feature flags.
- [`AgentLogKeyInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/AgentLogKeyInitializer.java) creates an agent log key if missing. Errors are logged and do not stop management startup.
- [`AgentRegistrationSecretInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/AgentRegistrationSecretInitializer.java) creates the initial agent-registration secret and logs failures for a later retry.
- [`NatsStreamConfigurationInitializer`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/NatsStreamConfigurationInitializer.java) creates or updates required streams, incorporates streams from the `AdditionalStreamConfigurationProvider` extension point, and attempts to remove obsolete streams.

## NATS Stream Provisioning

The initializer provisions file-backed, limits-retention streams for machine and user events. The supplied configuration includes streams for tool connections, installed agents, hostnames, time zones, operating-system information, execution acknowledgements, delivery results, package-manager information, OS updates, package-update status, and package-adoption status.

Several short-lived streams use maximum ages to limit stale operational data:

- Machine time zone, OS information, package-manager information, and OS-update streams retain data for one hour.
- Delivery results, package-update status, and package-adoption status retain data for one day.

The module also removes the legacy `TOOL_INSTALLATION`, `CLIENT_UPDATE`, `CLIENT_UNINSTALL`, and `TOOL_UPDATE` streams when they remain from an older release. Deletion failure is non-fatal and is retried on the next application start.

## Management HTTP API

### Integrated Tool Administration

[`IntegratedToolController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/IntegratedToolController.java) is rooted at `/v1/tools`.

- `GET /v1/tools` returns all integrated tools and records credential-safe audit views.
- `GET /v1/tools/{id}` returns one tool or an error response when it is absent.
- `POST /v1/tools/{key}` saves a tool addressed by its tenant-scoped key. The controller preserves an existing document identifier and stored API key when the incoming configuration omits that key, sets the tenant and enabled state, updates Debezium connector configuration, and invokes post-save hooks.

The save operation is intentionally resilient to hook failures: an individual hook failure is logged without undoing the saved tool. The endpoint returns an internal-server-error response when the overall save operation fails.

### Device Pinot Resynchronization

[`DevicePinotResyncController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/DevicePinotResyncController.java) exposes `POST /v1/devices/pinot-resync`. It loads all machines from `MachineRepository`, sends them through `MachineTagEventService.processMachineSaveAll`, and returns a completed status with the number of machines processed. The operation is audited as a platform device-index synchronization action when at least one device is processed.

### Deprecated Release Endpoint

[`ReleaseVersionController`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/ReleaseVersionController.java) keeps `POST /v1/cluster-registrations` returning a successful response for an existing cluster-registration job. It is a no-op, marked for removal, and is scheduled for deletion with its caller by 2026-07-11. New code must use startup configuration through `OpenFrameClientVersionInitializer` instead.

## Operating-System Update Enrichment

OS-update enrichment is enabled only when both `openframe.rmm.os-update.enabled` and `openframe.rmm.os-update.enrichment.enabled` are true.

```mermaid
flowchart TD
    Scheduler["OS Update Enrichment Scheduler"] --> Service["OS Update Enrichment Service"]
    Service --> Repository["OS Update Repository"]
    Service --> Enricher["Windows OS Update Enricher"]
    Enricher --> Msrc["MSRC CVRF Client"]
    Enricher --> Kev["CISA KEV Client"]
    Msrc --> Parser["CVRF Parsers"]
    Service --> BuildRepository["OS Version Build Repository"]
    Service --> Metrics["Micrometer Metrics"]
```

[`OsUpdateEnrichmentScheduler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/OsUpdateEnrichmentScheduler.java) runs in UTC. Its default cron is hourly at minute 25, with a 24-hour enrichment TTL, a batch size of 500, and a six-hour Windows-build refresh interval. ShedLock prevents duplicate enrichment and build-refresh work.

[`OsUpdateEnrichmentService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/OsUpdateEnrichmentService.java) processes stale updates in ID-ordered batches. It isolates failures at batch and enricher boundaries, leaves source-failed entries eligible for a later run, and skips an individual save when optimistic locking detects that a report changed concurrently.

[`WindowsOsUpdateEnricher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/WindowsOsUpdateEnricher.java) groups Windows updates by bulletin month, obtains MSRC KB metadata, and combines CVE, severity, and exploitation information. A CISA KEV outage does not erase an earlier exploitation flag. Updates without applicable bulletin data are marked as checked without fabricated enrichment.

- [`MsrcCvrfClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/MsrcCvrfClient.java) caches up to six monthly bulletins for a configurable TTL. A not-found month is represented as an empty bulletin; transport and parse failures are surfaced as source-unavailable failures.
- [`CisaKevClient`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/CisaKevClient.java) caches the unauthenticated CISA catalog for a configurable TTL. Failed fetches are not cached.
- [`MsrcWindowsBuildParser`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/parser/MsrcWindowsBuildParser.java) selects cumulative security builds and compatible hotpatch builds for Windows client versions. It excludes servicing-stack fixes and unrelated product builds.
- [`OsUpdateEnrichmentMetrics`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/OsUpdateEnrichmentMetrics.java) records run duration, enriched and no-data entries, source fetch outcomes, and failures by processing stage. Tenant IDs are intentionally not metric tags.

## Package Catalog Synchronization

Package synchronization is enabled with `openframe.package-search.sync.enabled=true`. [`PackageCatalogSyncScheduler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogSyncScheduler.java) runs independent Homebrew and winget jobs. Defaults are a ten-second initial delay, a 15-minute Homebrew delay, and a 30-minute winget delay.

```mermaid
flowchart LR
    Brew["Homebrew Catalog Fetcher"] --> Writer["Package Catalog Writer"]
    Winget["Winget Catalog Fetcher"] --> Writer
    Writer --> Catalog["Package Catalog Repository"]
    Scheduler["Package Catalog Scheduler"] --> Brew
    Scheduler --> Winget
    Scheduler --> Lock["Redis ShedLock"]
```

- [`BrewCatalogFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/BrewCatalogFetcher.java) imports formulae, casks, and best-effort 30-day popularity analytics. It supports gzip responses and skips disabled or incomplete records.
- [`WingetCatalogFetcher`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/WingetCatalogFetcher.java) reads the winget MSIX index, skips rows without an ID or name, and maps package identity, versions, publishers, aliases, and installer metadata.
- [`PackageCatalogWriter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogWriter.java) upserts the new snapshot before pruning stale entries. This preserves the previous catalog until the replacement data has been written.
- [`PackageCatalogSyncMetrics`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogSyncMetrics.java) counts successful and failed synchronizations by manager.

## Auxiliary Scheduled Jobs

The supplied management-service core also includes conditional scheduled jobs for the following operational responsibilities:

- `AgentVersionUpdatePublishFallbackScheduler` retries unpublished OpenFrame client and enabled tool-agent updates until they are published or reach the configured attempt limit.
- `ApiKeyStatsSyncScheduler` periodically transfers Redis API-key statistics to MongoDB under a distributed lock.
- `DeviceHeartbeatOfflineDetectionScheduler` marks devices offline when heartbeat data becomes stale.
- `FleetMdmSetupScheduler` initializes the Fleet MDM API token when the `fleetmdm-server` tool is present.
- `FleetWindowsMdmAddressScheduler` synchronizes Fleet's Windows MDM address when needed.

`FleetApiKeyResolver` supports the Fleet setup flow by locating the API URL, performing initial setup or admin login, then creating or logging in an API-only service user. It validates tenant-header configuration when Fleet multi-tenancy is enabled.

The publish fallback and Fleet jobs are conditional on their respective `openframe.*.enabled` properties. This keeps optional integrations out of deployments that do not configure them.

## Failure Handling and Consistency

The module favors retryable, non-destructive behavior:

- Startup secret creation logs errors and permits the application to start.
- NATS stream deletion failures are retried at the next startup.
- OS-update source failures leave existing enrichment intact and allow later runs to retry.
- Optimistic-lock conflicts do not overwrite a newer OS-update report.
- Package catalog writes upsert before pruning so a failed fetch preserves the previous snapshot.
- Individual tool post-save hooks, publish attempts, and scheduled integrations are isolated so one failure does not suppress unrelated work.
- Redis-backed ShedLock prevents duplicate execution across management-service replicas.

## Configuration Surface

The following property groups are evidenced by the supplied components. Deployments should provide values appropriate to their environment and should not assume that optional jobs are active by default.

| Property group | Used by | Purpose |
| --- | --- | --- |
| `openframe.shedlock.*` | `ShedLockConfig`, package sync lock configuration | Lock environment and lock timing |
| `openframe.client-versions.*` | Client and tool-agent initializers | Version propagation |
| `openframe.rmm.os-update.*` | OS-update enrichment | Enablement, schedules, TTLs, batches, endpoints, and cache lifetimes |
| `openframe.package-search.sync.*` | Package catalog synchronization | Enablement, intervals, endpoints, and request timeouts |
| `openframe.agent-version-update-publish-fallback.*` | Publish fallback scheduler | Retry interval, lock timing, and maximum attempts |
| `openframe.api-key-stats.*` | API-key statistics scheduler | Enablement, interval, and lock timing |
| `openframe.device.heartbeat.offline-detection.*` | Offline detection scheduler | Enablement and sweep interval |
| `openframe.fleet-mdm.setup.*` | Fleet setup scheduler and resolver | Setup scheduling and Fleet service-user defaults |
| `openframe.fleet-mdm.windows-mdm-address.*` | Fleet Windows address scheduler | Enablement and synchronization interval |

## Source Components

All implementation links in this document reference the supplied source revision in the OpenFrame OSS Library:

- [Management configuration](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config)
- [Management controllers](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller)
- [Startup initializers](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer)
- [OS-update enrichment](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate)
- [Package search](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch)
- [Management schedulers](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/scheduler)
