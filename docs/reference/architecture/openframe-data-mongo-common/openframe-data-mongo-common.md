# Openframe Data Mongo Common

## Overview

Openframe Data Mongo Common is the shared MongoDB domain-model and persistence-support module used by OpenFrame services. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-data-mongo-common:7.0.11` and consumed by OpenFrame OSS Tenant at runtime.

The module does not provide a complete MongoDB application by itself. Instead, it supplies reusable document value objects, enums, a tenant identifier provider, audit serialization, and the custom package-catalog repository contract and implementation. The synchronous and reactive MongoDB modules add database configuration and concrete repository families around these shared types.

The source documented here comes from the pinned OpenFrame OSS Library revision [7a569d782b661df3a80986fb78063b66ec1c244b](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Responsibilities

- Define MongoDB-compatible domain documents and embedded value objects for devices, organizations, onboarding, tickets, and tool agents.
- Provide stable enum values used in persisted state and cross-service contracts.
- Convert audit maps to relaxed, human-readable JSON while preserving dates, decimal values, and object identifiers as readable values.
- Provide the package-catalog extension point and its MongoTemplate-backed bulk upsert and ranked cursor-pagination behavior.
- Supply a default tenant identifier when an application has not registered a more specific `TenantIdProvider`.
- Share retention policy constants with notification persistence code.

## Architecture Overview

```mermaid
flowchart LR
    App["OpenFrame Tenant Services"] --> Common["Openframe Data Mongo Common"]
    Common --> Documents["Shared Documents and Value Objects"]
    Common --> Conversion["Audit JSON Conversion"]
    Common --> Catalog["Package Catalog Repository"]
    Common --> Tenant["Default Tenant Provider"]
    Sync["Openframe Data Mongo Sync"] --> Common
    Reactive["Openframe Data Mongo Reactive"] --> Common
    Sync --> Mongo["MongoDB"]
    Reactive --> Mongo
```

The module is deliberately split from database infrastructure. [Openframe Data Mongo Sync](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync) supplies synchronous Mongo configuration, indexes, tenant isolation, and repositories. [Openframe Data Mongo Reactive](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive) supplies reactive configuration and repositories.

## Submodules

| Submodule | Purpose |
| --- | --- |
| [Audit Conversion](audit-conversion.md) | Converts Mongo values and audit maps to relaxed JSON text. |
| [Device Documents](device-documents.md) | Models device identity, health, configuration, compliance, and security state. |
| [Organization and Onboarding](organization-onboarding.md) | Models embedded organization contact data and tenant or user onboarding steps. |
| [Ticket and Tool Agent](ticket-toolagent.md) | Defines ticket ownership and activity values plus tool-agent installation and session metadata. |
| [Package Search and Tenancy](package-search-tenancy.md) | Implements package-catalog writes and cursor-based search, and supplies the default tenant ID. |

## Document Model

The central persisted aggregate is `Device`. It is mapped to the MongoDB `devices` collection, has a string identifier, and is tenant-scoped through an indexed `tenantId`. Its nested configuration and health objects keep operational state close to the device record.

```mermaid
flowchart TD
    Device["Device document"] --> Identity["id, tenantId, machineId"]
    Device --> Inventory["serialNumber, model, osVersion, type"]
    Device --> Status["status, lastCheckin"]
    Device --> Configuration["DeviceConfiguration"]
    Configuration --> Settings["settings and networkConfig"]
    Configuration --> Software["installedSoftware"]
    Configuration --> Security["SecuritySettings"]
    Device --> Health["DeviceHealth"]
    Health --> Usage["CPU, memory, and disk usage"]
    Health --> Processes["activeProcesses"]
    Health --> Alerts["Alert list"]
```

`Device` uses Lombok builders and accessors, Spring Data MongoDB mapping annotations, and an index on `tenantId`. `DeviceConfiguration`, `DeviceHealth`, `SecuritySettings`, `Alert`, `SecurityAlert`, and `ComplianceRequirement` are embedded Java objects rather than independent collection mappings in the provided source.

## Persistence And Tenant Isolation

`DefaultTenantIdProvider` is a Spring service conditional on the absence of another `TenantIdProvider`. It reads `TENANT_ID`, defaulting to `oss`. This makes standalone or OSS deployments usable without a tenant-specific integration while allowing the surrounding application to replace the provider.

Tenant-aware persistence is completed by the sync module, whose tenant-isolation configuration and repositories consume the common model. The common `Device` document itself marks `tenantId` as indexed, supporting tenant-filtered access patterns; application-level isolation must still be enforced by the configured repositories and services.

## Serialization And Compatibility

`AuditJsonTextConverter` implements Spring Data MongoDB's `MongoValueConverter<Map<String, ?>, String>`. On write, it delegates nested value conversion to the Mongo conversion context and serializes the resulting BSON document in relaxed JSON mode. Dates become ISO-8601 strings, decimal values become plain decimal numbers, and object IDs become hexadecimal strings. On read, it parses JSON text into a BSON `Document`, which is returned as a map-compatible value.

`EmailTicketOwner` is persisted polymorphically through its class metadata. Its source explicitly warns that the class name is stored in `owner._class`; renaming or moving the class requires a data migration. The public enum values in this module should likewise be treated as persisted compatibility values.

## Package Catalog Search

The package-catalog extension uses two operations:

1. `upsertAll` performs unordered bulk replacement with upsert semantics, keyed by each catalog entry's identifier.
2. `searchByName` builds a Mongo aggregation that filters by package manager, scores exact matches above prefixes and contains matches, applies either popularity or name ordering, and returns a cursor-based page with total count and `hasMore`.

The search cursor encodes `score|packageId|secondary`. The secondary key is popularity for most-popular ordering and name for name ordering. Invalid cursors are logged and treated as a first-page request. The implementation requests one extra hit beyond the caller's limit so it can determine `hasMore` without an additional query.

```mermaid
sequenceDiagram
    participant Caller as "Catalog Service"
    participant Repo as "PackageCatalogRepositoryImpl"
    participant Mongo as "MongoDB"
    Caller->>Repo: searchByName(manager, query, order, cursor, limit)
    Repo->>Mongo: Match manager and compute score
    Mongo-->>Repo: Ranked candidates
    Repo->>Mongo: Apply cursor and fetch limit plus one
    Repo->>Mongo: Count all matching entries
    Mongo-->>Repo: Hits, total, and extra-row signal
    Repo-->>Caller: PackageCatalogPage with cursor and hasMore
```

## Retention Policy

`NotificationRetention.HISTORY_TTL_SECONDS` is `2,592,000` seconds, or 30 days. It is intended for the `expireAfterSeconds` value of the notification history and read-state TTL index on `createdAt`. The constant is shared here so notification repository configuration can use one domain-level retention value.

## Integration With OpenFrame OSS Tenant

OpenFrame OSS Tenant publishes service applications such as the API, client, authorization server, management, stream, gateway, and external API services. Those applications consume the OpenFrame OSS Library artifacts, while MongoDB connectivity and repository behavior are supplied by the sync or reactive data modules. The common module sits below service APIs and above raw MongoDB representation concerns.

A typical dependency path is:

```mermaid
flowchart TD
    Service["OpenFrame service application"] --> ServiceCore["Service core library"]
    ServiceCore --> Sync["Mongo sync infrastructure"]
    ServiceCore --> Reactive["Mongo reactive infrastructure"]
    Sync --> Common["Openframe Data Mongo Common"]
    Reactive --> Common
    Common --> Models["Documents, enums, converters, and repository extensions"]
```

## Operational Considerations

- Keep `tenantId` populated for tenant-scoped documents and preserve the index when changing the `Device` mapping.
- Treat enum names and polymorphic Mongo class metadata as persisted schema. Renames require compatibility handling or migration.
- Preserve the three-part package cursor format when changing sort fields. A cursor must contain enough ordering state to avoid duplicate or skipped entries.
- Use the common retention constant rather than duplicating notification TTL values in repository configuration.
- Override `TenantIdProvider` when deployment identity cannot be represented by `TENANT_ID` or when tenant context is request-scoped.

## Source References

- [AuditJsonTextConverter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/audit/AuditJsonTextConverter.java)
- [Device](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Device.java)
- [PackageCatalogRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/repository/packagesearch/PackageCatalogRepositoryImpl.java)
- [DefaultTenantIdProvider](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/service/DefaultTenantIdProvider.java)
