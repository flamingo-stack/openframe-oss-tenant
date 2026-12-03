# Openframe Management Service Core

## Overview

Openframe Management Service Core is the management-plane runtime used by the `openframe-management` service in OpenFrame OSS Tenant. The service assembles the version `7.0.11` OpenFrame OSS Library artifact `com.openframe.oss:openframe-management-service-core` with tenant application wiring and deployment-specific configuration.

Its responsibilities span four operational areas:

- expose management endpoints for integrated tools, device-index repair, and release-version compatibility;
- initialize tenant-scoped secrets, client configuration, feature flags, agent definitions, and NATS streams at startup;
- enrich operating-system update records with vendor security intelligence;
- synchronize Homebrew and winget package catalogs for package search;
- coordinate recurring maintenance work with Spring scheduling and Redis-backed ShedLock.

The tenant application entry point is `openframe-management-app`, implemented by `com.openframe.management.ManagementApplication`. The application supplies `NoAdditionalStreamConfigurationProvider`, allowing the library initializer to retain a common stream-initialization path when the tenant has no extra stream definitions.

The implementation documented here comes from the OpenFrame OSS Library. Source files are linked to the pinned library revision shown in the component headers.

## Architecture Overview

```mermaid
flowchart LR
    Client["Management API clients"] --> Management["Openframe Management Service"]
    Management --> Mongo["MongoDB repositories"]
    Management --> Redis["Redis locks and statistics"]
    Management --> Nats["NATS JetStream"]
    Management --> Pinot["Pinot device index"]
    Management --> Vendors["CISA, MSRC, Homebrew, and winget"]
    Management --> Publishers["NATS update publishers"]
    Publishers --> Agents["OpenFrame clients and integrated tool agents"]
```

The service is tenant-aware. Database operations use tenant-aware repositories and services, while scheduled job locks are scoped according to the job type. General management locks use tenant-scoped Redis keys; package catalog synchronization uses global job keys so multiple service instances do not refresh the same catalog concurrently.

## Runtime Composition

The tenant application consumes the following pinned OpenFrame OSS Library artifacts relevant to this module:

| Artifact | Version | Role |
| --- | --- | --- |
| `openframe-management-service-core` | `7.0.11` | Management controllers, initializers, schedulers, enrichment, and package catalog synchronization |
| `openframe-data-mongo-common` | `7.0.11` | Device, tool, OS-update, package-catalog, and tenant data documents |
| `openframe-data-mongo-sync` | `7.0.11` | Synchronous repositories used by management operations |
| `openframe-data-redis` | `7.0.11` | Redis configuration, key construction, and distributed locks |
| `openframe-core` | `7.0.11` | HTTP client factories, version utilities, and shared validation/helpers |
| `openframe-api-lib` | `7.0.11` | Shared API contracts and domain services used by the wider platform |
| `openframe-tool-agent-nats-installation` | `7.0.11` | Tool-agent command and registration integration |

The service is delivered as the `openframe-management` container image and is deployed by the tenant Helm application configuration. The library source is maintained in the separate OpenFrame OSS Library repository.

## Configuration and Scheduling

### ManagementConfiguration

`ManagementConfiguration` enables component scanning for `com.openframe` and provides a BCrypt `PasswordEncoder`. This makes password hashing available to management components and their transitive services.

Source: [ManagementConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config/ManagementConfiguration.java)

### ShedLockConfig

`ShedLockConfig` enables Spring scheduling and scheduler locking. Its default maximum lock duration is ten minutes. The Redis lock provider builds tenant-scoped keys through `OpenframeRedisKeyBuilder` and includes `openframe.shedlock.environment` in the provider configuration.

This protects recurring work when multiple management instances are active. Individual schedulers can override lock duration and minimum lock duration for their workload.

Source: [ShedLockConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/config/ShedLockConfig.java)

## HTTP Management Endpoints

### Integrated Tool Management

`IntegratedToolController` serves `/v1/tools`.

- `GET /v1/tools` returns all integrated tools and records credential-safe audit views.
- `GET /v1/tools/{id}` returns one tool by identifier or an error payload when it is absent.
- `POST /v1/tools/{key}` creates or updates the tool addressed by the tenant-scoped tool key.

The save operation preserves the existing document identifier for updates, forces the tenant identifier and key, enables the tool, and avoids replacing an existing API key with a null value. A changed tool is persisted through `IntegratedToolService`, its Debezium connectors are created or updated, and registered post-save hooks are invoked independently so one failed hook does not prevent the response. Errors are returned as HTTP 500 responses with an error status payload.

Tool reads and writes are connected to audit recording through `ToolCredentialParts` and `AuditRecorder`. Tool persistence is tenant-aware through `TenantIdProvider`.

Source: [IntegratedToolController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/IntegratedToolController.java)

### Device Pinot Resynchronization

`DevicePinotResyncController` serves `POST /v1/devices/pinot-resync`.

The endpoint loads all machines from `MachineRepository`, passes them to `MachineTagEventService.processMachineSaveAll`, and returns a completion payload containing the number of machines processed. The operation is audited as `PLATFORM_DEVICE_INDEX_SYNC` only when at least one device is processed. This is a repair or rebuild operation for the device index rather than the normal device-event path.

Source: [DevicePinotResyncController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/DevicePinotResyncController.java)

### Deprecated Release-Version Compatibility Endpoint

`ReleaseVersionController` retains `POST /v1/cluster-registrations` as a no-op compatibility endpoint. Existing cluster-registration automation can continue receiving a 2xx response while migration occurs. The endpoint no longer changes the client version; startup initialization now obtains the version from `openframe.client-versions.client`.

The implementation is marked for removal, including its caller, by 2026-07-11. New integrations must not depend on this endpoint.

Source: [ReleaseVersionController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/controller/ReleaseVersionController.java)

## Startup Initialization

Startup initialization is implemented with Spring `ApplicationRunner` components. Most initializers are deliberately fault-tolerant: a failure is logged and retried by a later startup or recurring fallback rather than preventing the management service from starting.

```mermaid
flowchart TD
    Start["Application starts"] --> Secrets["Create agent log key and registration secret"]
    Secrets --> Agents["Load integrated tool-agent configurations"]
    Agents --> ClientConfig["Load OpenFrame client configuration"]
    ClientConfig --> ClientVersion["Apply configured client version"]
    ClientVersion --> Flags["Apply client feature flags"]
    Flags --> Streams["Create and remove NATS streams"]
    Streams --> Ready["Management service ready"]
```

### Secret Initialization

- `AgentLogKeyInitializer` calls `AgentLogKeyService.createIfMissing` and logs failures without aborting startup.
- `AgentRegistrationSecretInitializer` calls `AgentRegistrationSecretManagementService.createInitialSecret` and logs failures without aborting startup.
- `DefaultAgentRegistrationSecretManagementProcessor` provides a no-op extension point when no custom processor is installed.

### Integrated Tool-Agent Configuration

`IntegratedToolAgentInitializer` loads paths from agent configuration properties and reads each resource as an `IntegratedToolAgentConfiguration`. It applies deployment overrides for versions, minimum operating-system versions, and extra run arguments before updating the persisted configuration.

The built-in version strategies are:

- `meshcentral-agent`: receives the configured Mesh version;
- `fleetmdm-agent`: receives the configured Fleet version, and its nested `osqueryd` asset receives the configured osquery version.

Missing resources are skipped with a warning. A configuration path list with no entries is treated as an invalid deployment and raises an initialization error.

Source: [IntegratedToolAgentInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/IntegratedToolAgentInitializer.java)

### OpenFrame Client Configuration, Version, and Flags

`OpenFrameClientConfigurationInitializer` reads `agent-configurations/client-configuration.json` from the classpath and updates the persistent OpenFrame client configuration.

`OpenFrameClientVersionInitializer` then reads `openframe.client-versions.client` and delegates to `ClientVersionService`. The service updates the client configuration and propagates the release version to integrated tool agents configured for release-version updates.

`OpenFrameClientFeatureFlagsInitializer` reads the configured feature-flag map and passes it to `ClientFeatureFlagsService`. Its order is later than the client configuration initializer because the feature flags are stored in that configuration document.

Sources:

- [OpenFrameClientConfigurationInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/OpenFrameClientConfigurationInitializer.java)
- [OpenFrameClientVersionInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/OpenFrameClientVersionInitializer.java)
- [OpenFrameClientFeatureFlagsInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/OpenFrameClientFeatureFlagsInitializer.java)

### NATS Stream Lifecycle

`NatsStreamConfigurationInitializer` creates or updates streams for tool connections, installed agents, host identity changes, operating-system information, execution acknowledgements, delivery results, package-manager messages, OS-update messages, and package status messages. Retention is limits-based with file storage; short-lived status streams use one-hour or one-day maximum ages.

The initializer also asks `AdditionalStreamConfigurationProvider` for application-specific streams. The tenant application provides `NoAdditionalStreamConfigurationProvider`, so the tenant contributes no additional stream definitions in the supplied application tree. Legacy streams named `TOOL_INSTALLATION`, `CLIENT_UPDATE`, `CLIENT_UNINSTALL`, and `TOOL_UPDATE` are removed when present. A failed removal is logged and retried on the next startup.

Sources:

- [AdditionalStreamConfigurationProvider.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/AdditionalStreamConfigurationProvider.java)
- [NatsStreamConfigurationInitializer.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/initializer/NatsStreamConfigurationInitializer.java)

## Operating-System Update Enrichment

OS-update enrichment is enabled only when both `openframe.rmm.os-update.enabled` and `openframe.rmm.os-update.enrichment.enabled` are true. The scheduler runs in UTC and uses ShedLock to ensure one active enrichment run per tenant.

```mermaid
flowchart TD
    Schedule["UTC enrichment schedule"] --> Batch["Find stale OS updates"]
    Batch --> Windows["Windows enricher"]
    Windows --> Msrc["Read MSRC CVRF bulletin"]
    Windows --> Kev["Read CISA KEV catalog"]
    Msrc --> Merge["Merge KB, CVE, severity, and exploited state"]
    Kev --> Merge
    Merge --> Save["Save unless changed concurrently"]
    Save --> Metrics["Record metrics"]
```

### Enrichment Scheduling and Batching

`OsUpdateEnrichmentScheduler` performs two jobs:

- enriches entries older than `openframe.rmm.os-update.enrichment.ttl`, in batches controlled by `openframe.rmm.os-update.enrichment.batch-size`;
- refreshes Windows version builds using the current and previous UTC months, subject to the configured refresh interval.

The default enrichment cron is `0 25 * * * *`. The default lock maximum is thirty minutes and the default minimum is one minute. A failed run is logged and counted without stopping the service.

`OsUpdateEnrichmentService` processes stale records by tenant and identifier, isolates failed batches, isolates failed enrichers, and uses optimistic locking so a concurrently changed report is deferred to a later run. Records for which no enricher applies are marked as checked without fabricated enrichment data.

### Windows Enrichment

`WindowsOsUpdateEnricher` applies to Windows updates. It derives the bulletin month from a display-name prefix such as `2026-11`, or from the publication timestamp when the prefix is absent. It normalizes KB identifiers, matches them to MSRC articles, combines CVE identifiers, chooses the most severe matched rating, and sets exploited status from MSRC or CISA KEV data.

A temporary outage of CISA KEV does not erase an earlier exploited flag. A temporary MSRC outage leaves affected updates for a later run. Preview updates, driver updates, and updates without a resolvable bulletin month can be checked without receiving vendor data.

`MsrcCvrfClient` caches up to six monthly MSRC bulletins for the configured cache duration, defaulting to six hours. A missing monthly bulletin is treated as an empty bulletin rather than a source failure.

`CisaKevClient` caches the known-exploited CVE set for a configurable duration, defaulting to six hours. Fetch failures are not cached, allowing recovery on the next request.

`MsrcWindowsBuildParser` extracts Windows client versions and cumulative or hotpatch builds from MSRC product and remediation data. The service never lowers a stored latest build and associates a hotpatch with the latest cumulative build from which it was derived.

Sources:

- [OsUpdateEnrichmentScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/OsUpdateEnrichmentScheduler.java)
- [OsUpdateEnrichmentService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/OsUpdateEnrichmentService.java)
- [WindowsOsUpdateEnricher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/WindowsOsUpdateEnricher.java)
- [CisaKevClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/CisaKevClient.java)
- [MsrcCvrfClient.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/MsrcCvrfClient.java)
- [MsrcWindowsBuildParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/osupdate/parser/MsrcWindowsBuildParser.java)

### Enrichment Metrics

`OsUpdateEnrichmentMetrics` publishes Micrometer metrics for run duration, enriched and no-data entries, source fetch success or failure, and failures at the enricher, batch, and run stages. Tenant identifiers are intentionally not metric tags because each tenant management service is a separate scrape target.

## Package Catalog Synchronization

Package catalog synchronization is enabled by `openframe.package-search.sync.enabled`. It maintains package search snapshots for Homebrew and winget.

```mermaid
flowchart LR
    BrewSchedule["Homebrew scheduler"] --> BrewFetch["Fetch formulae, casks, and analytics"]
    WingetSchedule["winget scheduler"] --> WingetFetch["Fetch MSIX index"]
    BrewFetch --> Normalize["Normalize catalog entries"]
    WingetFetch --> Normalize
    Normalize --> Upsert["Upsert current snapshot"]
    Upsert --> Prune["Prune stale entries"]
```

`PackageCatalogSyncProperties` defines the initial delay, independent Homebrew and winget intervals, source URLs, and request timeouts. Defaults are fifteen minutes for Homebrew, thirty minutes for winget, and thirty seconds for each HTTP client timeout.

`PackageCatalogSyncScheduler` runs each manager independently under a global Redis ShedLock. A failed fetch or write retains the previous snapshot and records a failure metric.

`BrewCatalogFetcher` reads formula and cask JSON plus best-effort 30-day analytics. Disabled or nameless entries are skipped. Analytics failures do not fail the catalog refresh.

`WingetCatalogFetcher` downloads the `source2.msix` index, reads it through `WingetIndexReader`, and skips entries without an identifier or name. It derives publisher and display-version metadata where available.

`PackageCatalogWriter` assigns stable composite identifiers, stamps all entries with one synchronization timestamp, upserts the new entries, and removes older entries for the same manager. This preserves a non-empty previous snapshot until the new snapshot has been written.

Sources:

- [PackageCatalogSyncProperties.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogSyncProperties.java)
- [PackageCatalogSyncScheduler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogSyncScheduler.java)
- [BrewCatalogFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/BrewCatalogFetcher.java)
- [WingetCatalogFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/WingetCatalogFetcher.java)
- [PackageCatalogWriter.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-management-service-core/src/main/java/com/openframe/management/packagesearch/PackageCatalogWriter.java)

## Supporting Maintenance Schedulers

The module tree includes additional schedulers that are conditionally enabled by deployment properties:

- `AgentVersionUpdatePublishFallbackScheduler` retries unpublished OpenFrame client and enabled tool-agent updates up to a configured attempt limit.
- `ApiKeyStatsSyncScheduler` periodically transfers API-key statistics from Redis to MongoDB under a distributed lock.
- `DeviceHeartbeatOfflineDetectionScheduler` marks stale devices offline at a configurable interval.
- `FleetMdmSetupScheduler` initializes or repairs Fleet MDM credentials when the `fleetmdm-server` tool exists.
- `FleetWindowsMdmAddressScheduler` synchronizes Fleet's Windows MDM address when the corresponding feature is enabled.

These schedulers follow a failure-isolation pattern: work is logged, the current tick fails safely, and a later tick retries the operation. The Fleet API-key flow uses the Fleet SDK to set up or log into the Fleet administrator and create or log into an API-only service user.

## Data and Messaging Boundaries

The module depends on shared data and messaging components rather than defining its own persistence model:

- MongoDB documents represent machines, integrated tools, tool agents, client configuration, OS updates, Windows version builds, and package catalog entries.
- Redis provides scheduler locks, shared key construction, and API-key statistics storage.
- NATS JetStream carries device, agent, delivery, execution, package, and client-update messages.
- Debezium connector management is triggered after integrated-tool configuration changes.
- Pinot receives device index updates through the machine tag event service.
- External vendor APIs provide MSRC, CISA KEV, Homebrew, and winget metadata.

The broader module tree also identifies adjacent client, API, authorization, gateway, stream, security, and data modules. Those modules provide the consumers and infrastructure around this management runtime; they are not duplicated here because their implementation files were not part of the current component set.

## Operational Considerations

1. **Redis availability:** scheduler locking and package synchronization depend on Redis configuration and key construction. Verify Redis connectivity before enabling recurring jobs.
2. **Tenant isolation:** do not replace tenant-aware repositories or key builders with global access patterns. Management data and job locks have different scoping requirements.
3. **Vendor outages:** MSRC, CISA, Homebrew, or winget failures should preserve existing data. The supplied implementation intentionally keeps prior snapshots and retries later.
4. **Startup ordering:** client-agent definitions must exist before client-version propagation, and the client configuration must exist before feature flags are applied.
5. **Deprecated endpoint:** remove callers of `POST /v1/cluster-registrations` before removing the compatibility controller.
6. **Metrics:** use the existing Micrometer names and bounded tags. Do not add tenant identifiers as tags to the enrichment metrics.
7. **Auditability:** tool credentials and device-index repairs are audited through the shared audit services. New management operations that expose or mutate sensitive tool data should follow the same pattern.

## Source and Version Scope

This documentation describes the supplied OpenFrame OSS Library component set at revision `7a569d782b661df3a80986fb78063b66ec1c244b`, consumed by OpenFrame OSS Tenant through artifact version `7.0.11`. It describes behavior visible in the provided core components and the tenant application composition. Configuration defaults can be overridden by deployment properties.
