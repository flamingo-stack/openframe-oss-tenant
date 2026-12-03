# Openframe Management Service Core

## Overview

Openframe Management Service Core is the management-plane implementation used by the tenant's `openframe-management` Spring Boot application. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-management-service-core` version `7.0.11` and assembled by this repository's management application.

The module coordinates tenant-scoped administration and background maintenance. Its responsibilities include:

- Bootstrapping management services, password hashing, scheduling, and distributed locks.
- Exposing administrative endpoints for integrated tools, device-index repair, and legacy release-version callers.
- Initializing agent secrets, client configuration, feature flags, versions, integrated tool-agent definitions, and NATS streams.
- Enriching operating-system update records from Microsoft MSRC and CISA KEV data.
- Synchronizing Homebrew and WinGet package catalogs for package search.
- Supporting Fleet MDM setup and API-token resolution.
- Retrying publication of client and tool-agent version changes when an earlier publication did not complete.

The implementation runs in the tenant service, while most domain documents, repositories, NATS publishers, Redis key builders, and shared services come from other OpenFrame OSS Library artifacts.

## Runtime Context

The tenant application entry point is `com.openframe.management.ManagementApplication`. The application supplies a tenant-specific `AdditionalStreamConfigurationProvider` implementation named `NoAdditionalStreamConfigurationProvider`; the library's default stream initializer therefore remains reusable while the tenant can add deployment-specific streams.

The module consumes the OpenFrame OSS Library release `7.0.11`, including management, data, security, Redis, API, and shared-core artifacts. The management service is configured by the tenant repository's service configuration, including MongoDB, Redis, Kafka, and NATS connections. The module itself does not define the infrastructure instances; it uses the clients and repositories supplied by those artifacts.

```mermaid
flowchart LR
    App["Openframe Management Application"] --> Core["Openframe Management Service Core"]
    Core --> Mongo["MongoDB Repositories"]
    Core --> Redis["Redis Locks and Keys"]
    Core --> Nats["NATS Streams and Publishers"]
    Core --> Vendors["MSRC, CISA KEV, Brew, and WinGet"]
    Core --> Fleet["Fleet MDM API"]
    Core --> Metrics["Micrometer Metrics"]
```

## Architecture Overview

The module is organized around four runtime layers:

1. **Application configuration** wires component scanning, password encoding, scheduling, and ShedLock.
2. **HTTP controllers** provide operational and administrative entry points.
3. **Startup initializers** reconcile required configuration and secrets into tenant data stores and NATS.
4. **Scheduled maintenance** enriches update metadata, refreshes package catalogs, repairs publication state, synchronizes statistics, and performs optional Fleet or heartbeat tasks.

```mermaid
flowchart TD
    Startup["Application Startup"] --> Config["Management Configuration"]
    Startup --> Init["Ordered Initializers"]
    Init --> Secrets["Secrets and Client Configuration"]
    Init --> Agents["Tool-Agent Definitions"]
    Init --> Streams["NATS JetStream Configuration"]
    Request["Administrative Request"] --> Controllers["Management Controllers"]
    Controllers --> Services["Domain Services"]
    Services --> Stores["MongoDB and Redis"]
    Scheduler["Scheduled Jobs"] --> Locks["Tenant or Global ShedLock"]
    Locks --> Maintenance["Maintenance Services"]
    Maintenance --> Stores
    Maintenance --> Messaging["NATS Publishers"]
```

## Configuration and Scheduling

`ManagementConfiguration` enables component scanning under `com.openframe` and exposes a BCrypt `PasswordEncoder`. This makes password hashing available to management services without requiring each service to define its own encoder.

`ShedLockConfig` enables Spring scheduling and scheduler locking. It creates a Redis-backed `LockProvider` using tenant-scoped keys with the `job-lock` namespace and a configurable environment suffix. The default maximum lock duration is ten minutes. This prevents duplicate execution when multiple management instances share a tenant's Redis namespace.

The package-catalog lock configuration is intentionally separate. `PackageCatalogSyncLockConfig` uses a global key prefix because catalog replacement is coordinated as an environment-wide operation. Other scheduled jobs use the shared tenant-scoped provider from `ShedLockConfig`.

Configuration source: [ManagementConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config/ManagementConfiguration.java) and [ShedLockConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config/ShedLockConfig.java).

## Administrative Controllers

### Integrated Tool Management

`IntegratedToolController` exposes `/v1/tools`:

- `GET /v1/tools` returns the tenant's integrated tools and records credential-safe audit views.
- `GET /v1/tools/{id}` returns one tool or an error response when it is absent.
- `POST /v1/tools/{key}` saves a tool addressed by its tenant-scoped key, not by MongoDB `_id`.

Saving preserves the existing document identifier and an existing API key when a synchronization payload omits that secret. It forces the tenant identifier and enabled state, avoids an unnecessary write when the configuration is unchanged, updates Debezium connectors, and invokes post-save hooks. Hook failures are logged without hiding a successful tool save. The operation records failures as HTTP 500 responses.

Source: [IntegratedToolController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/IntegratedToolController.java).

### Device Index Repair

`DevicePinotResyncController` exposes `POST /v1/devices/pinot-resync`. It loads every `Machine` from `MachineRepository`, passes the complete list to `MachineTagEventService`, and returns a completion status with the number of machines processed. The endpoint is audited as `PLATFORM_DEVICE_INDEX_SYNC` only when at least one device is resynchronized.

This is an operational repair path, not the normal device-ingestion flow. It rebuilds the downstream Pinot-facing machine/tag projection from MongoDB state.

Source: [DevicePinotResyncController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/DevicePinotResyncController.java).

### Deprecated Release-Version Compatibility

`ReleaseVersionController` retains `POST /v1/cluster-registrations` as a no-op so an older cluster-registration job continues to receive a successful response during migration. Client versions are now initialized at startup by `OpenFrameClientVersionInitializer`. The endpoint is marked for removal, together with its caller, by 2026-07-11.

Source: [ReleaseVersionController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/ReleaseVersionController.java).

## Startup Initialization

Startup runners are deliberately idempotent or retryable. Initialization failures are generally logged so a transient external dependency does not prevent the management service from starting; the next application start or scheduled task can retry. The principal startup sequence is:

```mermaid
sequenceDiagram
    participant App as "Management Application"
    participant Agent as "Integrated Tool-Agent Initializer"
    participant ClientConfig as "Client Configuration Initializer"
    participant Version as "Client Version Initializer"
    participant Flags as "Feature Flags Initializer"
    participant Nats as "NATS Stream Initializer"

    App->>Agent: Load resource configurations
    Agent->>Agent: Apply versions, minimum OS versions, and extra arguments
    App->>ClientConfig: Load client-configuration.json
    App->>Version: Apply configured client version
    Version->>Version: Republish release-version agents when required
    App->>Flags: Apply configured feature flags
    App->>Nats: Create configured streams and remove obsolete streams
```

### Secrets and Configuration

- `AgentLogKeyInitializer` creates the agent log key if missing. Failure is logged and does not abort startup.
- `AgentRegistrationSecretInitializer` creates the initial agent registration secret, with the same non-fatal startup behavior.
- `OpenFrameClientConfigurationInitializer` loads `agent-configurations/client-configuration.json` and updates the persisted client configuration.
- `OpenFrameClientVersionInitializer` reads `openframe.client-versions.client`, updates the client version, and triggers propagation to integrated tool agents marked for release-version updates.
- `OpenFrameClientFeatureFlagsInitializer` applies `openframe.client` feature flags after the client configuration exists.

### Integrated Tool-Agent Definitions

`IntegratedToolAgentInitializer` loads paths from `AgentConfigurationProperties`. Each existing classpath resource is parsed into an `IntegratedToolAgentConfiguration`. The initializer can override MeshCentral and Fleet MDM agent versions, including the nested `osqueryd` asset for Fleet MDM; apply per-OS minimum versions; and append configured run arguments. Missing resources are skipped with a warning, while malformed resources are logged as errors.

The initializer is ordered before client configuration and version initialization. It requires at least one configured agent path and fails fast when the configuration contains none.

Source: [IntegratedToolAgentInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/IntegratedToolAgentInitializer.java).

### NATS Stream Provisioning

`NatsStreamConfigurationInitializer` creates file-backed, limits-retention streams for tool connections, installed agents, host metadata, execution acknowledgements, delivery results, package-manager messages, and update status messages. Several short-lived streams have maximum ages from one hour to one day. It also asks `AdditionalStreamConfigurationProvider` for tenant-specific additions and removes legacy streams such as `TOOL_INSTALLATION`, `CLIENT_UPDATE`, `CLIENT_UNINSTALL`, and `TOOL_UPDATE`.

A failure to delete a removed stream is logged and retried at the next startup; it does not stop management from starting. The provider abstraction is defined by [AdditionalStreamConfigurationProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/AdditionalStreamConfigurationProvider.java).

Source: [NatsStreamConfigurationInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/NatsStreamConfigurationInitializer.java).

## Operating-System Update Enrichment

OS update enrichment is enabled only when both `openframe.rmm.os-update.enabled` and `openframe.rmm.os-update.enrichment.enabled` are `true`. The scheduler runs in UTC, uses ShedLock, and processes stale updates in batches. A failed batch does not prevent later batches from running, and optimistic-lock conflicts leave the changed record for a later run.

```mermaid
flowchart TD
    Cron["UTC Enrichment Schedule"] --> Batch["Find Stale Updates by Tenant"]
    Batch --> Windows["Windows Enricher"]
    Windows --> Cvrf["MSRC CVRF by Month"]
    Windows --> Kev["CISA KEV Catalog"]
    Cvrf --> Merge["Merge KB, CVE, Severity, and Exploitation"]
    Kev --> Merge
    Merge --> Save["Save Unless Changed Meanwhile"]
    Batch --> NoData["Mark Checked When No Enricher Applies"]
    Refresh["OS Version Build Refresh"] --> CvrfBuilds["MSRC Builds for Current and Previous Month"]
    CvrfBuilds --> Raise["Raise Stored Windows Builds"]
```

`OsUpdateEnrichmentService` selects records older than the configured TTL and processes them by identifier. Ordered enrichers claim only applicable records. A source outage leaves affected records eligible for a future run rather than marking them permanently complete.

`WindowsOsUpdateEnricher` identifies the bulletin month from a display-name prefix such as `YYYY-MM` or from publication time. It matches KB identifiers against MSRC data, writes CVEs and severity, and combines MSRC exploitation data with CISA KEV. If KEV is unavailable, an existing exploitation flag is preserved rather than cleared.

`MsrcCvrfClient` caches up to six monthly bulletins, treating a missing month as an empty bulletin. `CisaKevClient` caches the catalog for a configurable period, defaulting to six hours, and does not cache failures. `MsrcWindowsBuildParser` extracts Windows client versions and vendor fixed builds, distinguishes cumulative updates from hotpatches, and selects the highest applicable build.

`OsUpdateEnrichmentMetrics` records duration, enriched and no-data outcomes, source successes and failures, and failures at enricher, batch, and run stages. Tenant identifiers are deliberately not metric tags because each management service is a scrape target.

## Package Catalog Synchronization

Package synchronization is enabled by `openframe.package-search.sync.enabled`. Two independently scheduled jobs fetch external catalogs:

- **Homebrew** uses the configured Brew base URL, reads formula and cask indexes, and adds optional 30-day install counts as popularity data. Analytics failures are best effort and do not fail the catalog fetch.
- **WinGet** downloads the `source2.msix` index from the configured CDN and converts valid rows into package catalog entries, retaining publisher, aliases, product codes, normalized names, and package-family metadata.

`PackageCatalogSyncScheduler` protects each manager's job with an environment-wide Redis lock. `PackageCatalogWriter` assigns a deterministic composite identifier, upserts the new snapshot, and prunes entries from the same manager that predate the sync. Because upsert precedes pruning, the collection is not empty during a replacement. Failures preserve the previous snapshot and increment a failure metric.

Default timing is a ten-second initial delay, a fifteen-minute Brew interval, and a thirty-minute WinGet interval. Base URLs and timeouts are configurable through `openframe.package-search.sync`.

```mermaid
flowchart LR
    Brew["Brew Scheduler"] --> BrewFetch["Brew Catalog Fetcher"]
    Winget["WinGet Scheduler"] --> WingetFetch["WinGet Catalog Fetcher"]
    BrewFetch --> Writer["Package Catalog Writer"]
    WingetFetch --> Writer
    Writer --> Catalog["Package Catalog Repository"]
    BrewFetch --> Metrics["Sync Metrics"]
    WingetFetch --> Metrics
```

## Fleet MDM Integration

When enabled, Fleet setup schedulers look up the `fleetmdm-server` integrated tool and invoke setup services. `FleetApiKeyResolver` obtains the tool's API URL, validates tenant configuration when Fleet multi-tenancy is enabled, and then:

1. Attempts initial Fleet setup with the configured administrator credentials.
2. Falls back to administrator login when Fleet is already initialized.
3. Creates an API-only service user with the `admin` role.
4. Falls back to login when that service user already exists.
5. Returns the resulting API token for storage by the setup service.

Separate scheduled tasks can synchronize Fleet's Windows MDM address. Each task catches failures and retries on its next tick.

## Publication and Maintenance Schedulers

The module contains optional scheduled maintenance paths:

- `AgentVersionUpdatePublishFallbackScheduler` republishes unpublished OpenFrame client and enabled tool-agent updates until they succeed or reach the configured attempt limit.
- `ApiKeyStatsSyncScheduler` periodically transfers Redis API-key statistics to MongoDB under a distributed lock.
- `DeviceHeartbeatOfflineDetectionScheduler` marks stale devices offline.
- `FleetMdmSetupScheduler` retries Fleet initialization and API-token setup.
- `FleetWindowsMdmAddressScheduler` keeps Fleet's Windows MDM address synchronized.

Each scheduler is guarded by a feature property where appropriate. Failures are isolated to the current task and logged for operational diagnosis.

## Data, Messaging, and Security Boundaries

The module delegates persistence and messaging rather than owning their low-level implementations:

- MongoDB repositories persist integrated tools, client and agent configuration, OS updates, OS version builds, and package catalog entries.
- Redis supplies tenant-aware and global distributed locks, using the shared OpenFrame Redis key builder.
- NATS JetStream carries client, tool-agent, delivery, package, operating-system, and machine-state messages.
- Debezium connector management is triggered after integrated-tool saves.
- Audit recording covers tool credential views and device-index resynchronization.
- BCrypt is used for password hashing; the module does not expose raw password storage behavior.

The controller and service code should therefore be read together with the shared data and security artifacts when changing persistence schemas, tenant key construction, or message subjects.

## Failure and Retry Semantics

The module favors safe degradation:

- Startup initializers log recoverable failures and allow a later retry.
- Vendor source failures leave OS updates stale so they are retried after the TTL.
- A failed OS-update enricher does not block other enrichers or subsequent batches.
- Package catalog failures retain the previous complete snapshot.
- ShedLock prevents concurrent duplicate work across service instances.
- Fleet and heartbeat scheduler failures are logged and retried on the next interval.
- The deprecated release-version endpoint remains a successful no-op solely for compatibility.

## Operational Configuration Surface

The following properties are visible in the provided implementation and should be reviewed when operating the service:

- `openframe.shedlock.environment`
- `openframe.rmm.os-update.enabled`
- `openframe.rmm.os-update.enrichment.enabled`
- `openframe.rmm.os-update.enrichment.cron`
- `openframe.rmm.os-update.enrichment.ttl`
- `openframe.rmm.os-update.enrichment.batch-size`
- `openframe.rmm.os-update.enrichment.kev.*`
- `openframe.rmm.os-update.enrichment.msrc.*`
- `openframe.package-search.sync.*`
- `openframe.agent-version-update-publish-fallback.*`
- `openframe.api-key-stats.*`
- `openframe.device.heartbeat.offline-detection.*`
- `openframe.fleet-mdm.setup.*`
- `openframe.fleet-mdm.windows-mdm-address.*`
- `openframe.client-versions.*`

Defaults are defined in the corresponding configuration-properties classes and scheduler annotations. Deployment-specific values are supplied by the tenant application's configuration.

## Source and Version Provenance

The documented implementation is supplied by OpenFrame OSS Library artifact `com.openframe.oss:openframe-management-service-core:7.0.11`. The source links in this document point to the exact library revision represented by the provided component headers. The tenant application consumes that artifact; it does not duplicate the management implementation locally.
