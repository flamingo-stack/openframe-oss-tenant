# Openframe Data Mongo Common

## Purpose

Openframe Data Mongo Common is the shared domain-model and persistence-support module for OpenFrame's MongoDB-backed services. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-data-mongo-common` version `7.0.11` and consumed by the tenant services through the library dependency set.

The module does not provide a complete MongoDB runtime configuration or a full repository catalog. Instead, it supplies stable types and focused persistence primitives that are reused by the synchronous and reactive Mongo modules and by API, management, stream, authorization, and client services.

The implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common).

## Architectural Role

The module sits between application services and MongoDB-specific adapters. Its documents and value types define the shape of shared data, while its custom repository and tenant provider encode cross-service persistence behavior.

```mermaid
flowchart LR
    services["OpenFrame Services"] --> api["Shared Domain Documents"]
    services --> repos["Custom Repository Contracts"]
    api --> mongo["Mongo Sync and Reactive Modules"]
    repos --> mongo
    mongo --> database[("MongoDB")]
    config["Tenant Configuration"] --> tenant["Tenant ID Provider"]
    tenant --> repos
```

### Responsibilities

- Define MongoDB document and embedded-value types for devices, organizations, onboarding, tickets, notifications, tools, and operating-system update workflows.
- Provide enums that constrain persisted state and workflow transitions.
- Convert audit maps to predictable relaxed JSON text while preserving useful date, decimal, and object identifier representations.
- Define notification retention policy constants used by TTL-index configuration elsewhere.
- Provide a cursor-based package-catalog repository extension with bulk upsert support.
- Provide a default tenant identifier when an application has not supplied a more specialized `TenantIdProvider`.

### Non-Responsibilities

- Mongo client creation, connection pooling, retry policies, index creation, and tenant-isolation wiring belong to Openframe Data Mongo Sync or Openframe Data Mongo Reactive.
- HTTP, GraphQL, event-stream, and controller behavior belongs to the service modules that consume these types.
- Device lifecycle orchestration and package-catalog synchronization are implemented by higher-level service modules.

## Module Organization

The detailed component documentation generated for this module is split into four verified files:

- [Device Documents](device-documents.md) — device identity, health, configuration, compliance, and security value objects.
- [Organization and Onboarding](organization-and-onboarding.md) — embedded organization contact data and tenant or user onboarding steps.
- [Shared Domain Types](shared-domain-types.md) — audit conversion, retention, installation, ticket, tool-agent, and operating-system update types.
- [Package Catalog and Tenancy](package-catalog-and-tenancy.md) — package search persistence and the default tenant provider.

## Document Model

### Device Aggregate

`Device` is the only explicitly shown Mongo collection document in this module. It maps to the `devices` collection, uses `id` as its Mongo identifier, and indexes `tenantId` for tenant-scoped access. Its nested configuration and health objects remain embedded in the device document.

The aggregate combines:

- Identity: `machineId`, `serialNumber`, `model`, and `type`.
- Operational state: `status` and `lastCheckin`.
- Configuration: arbitrary settings, installed software, network configuration, and security settings.
- Health: resource utilization, active processes, and alerts.
- Tenant boundary: `tenantId`, through the `TenantScoped` contract.

```mermaid
classDiagram
    class Device {
        String id
        String tenantId
        String machineId
        String status
        Instant lastCheckin
        DeviceConfiguration configuration
        DeviceHealth health
    }
    class DeviceConfiguration {
        Map settings
        List installedSoftware
        Map networkConfig
        SecuritySettings security
    }
    class DeviceHealth {
        double cpuUsage
        double memoryUsage
        double diskUsage
        List activeProcesses
        List alerts
    }
    class SecuritySettings {
        boolean firewallEnabled
        boolean antivirusEnabled
        String encryptionStatus
        String lastSecurityScan
        Map securityPolicies
    }
    class Alert {
        String id
        String severity
        String message
        Instant timestamp
        boolean resolved
    }
    Device *-- DeviceConfiguration
    Device *-- DeviceHealth
    DeviceConfiguration *-- SecuritySettings
    DeviceHealth *-- Alert
```

### Embedded Organization Data

`Address`, `ContactPerson`, and `ContactInformation` are explicitly modeled as embedded documents rather than independent collections. `ContactInformation` initializes its contacts list to an empty list through Lombok's builder defaults and records whether the mailing address is the physical address.

### Workflow State Types

The enums in this module are persisted vocabulary rather than service logic. Their values represent installation modes, compliance and security state, onboarding progress, ticket activity, tool-agent processing, and OS-update incident severity. Renaming an enum value can therefore require data migration and compatibility handling.

`EmailTicketOwner` has an additional persistence constraint: its class name is stored in Mongo type metadata through `owner._class`. Moving or renaming it must be treated as a data migration, not as a source-only refactor.

## Audit JSON Conversion

`AuditJsonTextConverter` implements Spring Data MongoDB's `MongoValueConverter<Map<String, ?>, String>` contract.

- On write, it delegates nested value conversion to the supplied `MongoConversionContext`, then serializes the resulting BSON `Document` using relaxed JSON.
- Dates are emitted as ISO-8601 strings based on `Instant`.
- Decimal128 values are emitted as plain decimal numbers.
- ObjectIds are emitted as hexadecimal strings.
- On read, it parses the stored JSON text back into a BSON `Document`, which is returned as a map-compatible value.

This gives audit payloads a stable, human-readable representation while avoiding extended-JSON wrappers for common scalar values.

## Package Catalog Search

The custom package-catalog repository supports two operations:

1. `upsertAll` performs unordered bulk replacement with upsert semantics, keyed by each catalog entry's identifier.
2. `searchByName` builds a Mongo aggregation for manager filtering, case-insensitive name scoring, deterministic ordering, cursor pagination, and total-count reporting.

Name scoring is ordered as exact match, prefix match, contains match, and no match. Only positive matches are returned. Results can be ordered by popularity or by name. The cursor contains the score, package identifier, and secondary ordering key, allowing the next page to resume without offset pagination.

```mermaid
sequenceDiagram
    participant caller as "Catalog Service"
    participant repository as "Package Catalog Repository"
    participant mongo as "MongoDB"
    caller->>repository: searchByName(manager, query, order, cursor, limit)
    repository->>mongo: Match manager and calculate score
    mongo-->>repository: Ranked candidates
    repository->>mongo: Apply cursor and request limit plus one
    mongo-->>repository: Page, total, and hasMore candidate
    repository-->>caller: PackageCatalogPage
```

Invalid cursors are logged and treated as requests for the first page. The implementation deliberately limits the hit branch to one more item than requested so `hasMore` can be computed without a second page query, while the total branch counts all matching entries.

## Tenant Resolution

`DefaultTenantIdProvider` is a Spring service that reads `TENANT_ID` and defaults to `oss`. It is conditional on the absence of another `TenantIdProvider`, so applications can replace it with request-aware or deployment-aware tenant resolution without changing the shared module.

```mermaid
flowchart TD
    start["Resolve tenant"] --> custom{"Custom provider available?"}
    custom -->|"yes"| usecustom["Use application provider"]
    custom -->|"no"| env["Read TENANT_ID"]
    env --> fallback{"Value configured?"}
    fallback -->|"yes"| configured["Use configured tenant"]
    fallback -->|"no"| default["Use oss"]
```

Tenant resolution should be aligned with the tenant-isolation configuration in the Mongo sync or reactive module. The default is suitable for the OSS deployment profile, but multi-tenant deployments should provide an explicit provider where tenant identity comes from authenticated request or execution context.

## Retention Policy

`NotificationRetention.HISTORY_TTL_SECONDS` is `2,592,000` seconds, or 30 days. It is intended for the `expireAfterSeconds` value of a Mongo TTL index on notification `createdAt`. The constant centralizes the policy, while the repository or configuration module that owns notification indexes applies it.

## Integration With Neighboring Modules

- **Openframe Data Mongo Sync** supplies synchronous Mongo configuration, conversions, indexes, retry behavior, tenant isolation, and concrete repositories that use these shared documents.
- **Openframe Data Mongo Reactive** supplies reactive Mongo configuration and reactive repositories for selected OAuth and onboarding records.
- **Openframe Data Redis** complements Mongo persistence with cache configuration and Redis key conventions.
- **Openframe API Service Core** and **Openframe External API Service Core** expose application operations that read or write the shared document model.
- **Openframe Management Service Core** maintains operational data such as package catalogs and OS-update enrichment records.
- **Openframe Stream Service Core** consumes events that update device, software, ticket, and operational projections.

These relationships describe the supplied module tree and dependency artifacts; this module itself does not define the service endpoints.

## Compatibility And Migration Notes

- Treat Mongo field names, collection names, discriminator metadata, and enum values as persisted contracts.
- Preserve `Device.tenantId` indexing when changing the device document because tenant-scoped queries depend on it.
- Do not rename or move `EmailTicketOwner` without a migration for stored `_class` values.
- Preserve the three-part package cursor format: `score|packageId|secondary`.
- Keep audit JSON conversion rules stable if downstream audit queries or exports depend on scalar types.
- Apply notification TTL changes deliberately because reducing the retention period deletes historical records automatically.

## Published Artifact And Version

Openframe Data Mongo Common is consumed from OpenFrame OSS Library at version `7.0.11` by Openframe OSS Tenant. The tenant repository publishes service artifacts, but this module is an upstream library artifact rather than a tenant-local source module.

For source-level details, consult the verified [OpenFrame OSS Library module](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common) and the component-specific links in the generated child documentation.
