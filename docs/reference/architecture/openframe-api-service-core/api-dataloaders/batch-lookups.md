# Batch Lookups

## Overview

The Batch Lookups module contains the GraphQL DataLoader implementations used by the OpenFrame API service to resolve related objects and aggregates in batches. The loaders are defined in the `com.openframe.api.dataloader` package of the OpenFrame OSS Library and run as part of this repository's `openframe-api` service.

Each loader is registered with Netflix DGS through `@DgsDataLoader`. GraphQL field resolvers enqueue keys during a request, and the DataLoader framework invokes the corresponding `load` method with the collected keys. The loader then delegates to a service or repository, restores the requested key order, and returns a `CompletionStage` for asynchronous execution where appropriate.

The implementation is supplied by the pinned `com.openframe.oss:openframe-api-service-core` library, version `7.0.11`. The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader), while the resulting behavior is consumed by the `openframe-api` service in the OpenFrame OSS Tenant deployment.

## Responsibilities

Batch Lookups provides four broad lookup patterns:

- **Entity resolution:** Loads machines, tickets, knowledge base items, scripts, and users by identifier.
- **Machine-related collections:** Loads installed agents, machine tags, and tool connections for multiple machines.
- **Knowledge base and script relationships:** Loads article attachments, article tags, and script tags in bulk.
- **Computed aggregates:** Loads operating-system update device counts and scheduled-script device counts.

The loaders reduce repeated downstream calls when a GraphQL query requests related fields for many parent objects. They also preserve positional correspondence: the result at index `n` represents the key at index `n`, including a `null` result for an unknown or null entity key where the loader supports entity resolution.

## Architecture Overview

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Api["OpenFrame API"]
    Api --> Dgs["Netflix DGS DataLoader Registry"]
    Dgs --> Loaders["Batch Lookup Loaders"]
    Loaders --> Services["Domain Services"]
    Loaders --> Repositories["Mongo Repositories"]
    Services --> Repositories
    Repositories --> Mongo["MongoDB"]
    Services --> Domain["Domain Documents and DTOs"]
```

The module is an API-service integration layer rather than an independent process. The tenant deployment supplies the `openframe-api` container, while the loader classes and their domain services come from the OpenFrame OSS Library artifact.

## Loader Inventory

| Loader | Key | Result | Delegate | Main Use |
|---|---|---|---|---|
| `InstalledAgentDataLoader` | Machine ID | List of installed agents | `InstalledAgentService` | Installed-agent fields for machines |
| `KnowledgeBaseAttachmentDataLoader` | Knowledge base item ID | List of attachments | `KnowledgeBaseAttachmentService` | Attachments for knowledge base items |
| `KnowledgeBaseItemDataLoader` | Knowledge base item ID | Knowledge base item | `KnowledgeBaseItemRepository` | Polymorphic knowledge article targets |
| `KnowledgeBaseTagDataLoader` | Knowledge base item ID | List of tags | `KnowledgeBaseTagService` | Tags for knowledge base items |
| `MachineDataLoader` | Machine ID | Machine | `MachineRepository` | Polymorphic device targets |
| `OsUpdateDeviceCountsDataLoader` | Update ID and device scope | Device-count DTO | `OsUpdateService` | Counts for operating-system updates |
| `ScriptDataLoader` | Script ID | `ScriptResponse` | `ScriptService` | Script names on execution history |
| `ScriptScheduleDeviceCountDataLoader` | Schedule ID | Integer | `ScheduleScriptDeviceService` | Devices assigned to schedules |
| `ScriptTagDataLoader` | Script ID | List of tags | `ScriptTagService` | Tags for scripts |
| `TagDataLoader` | Machine ID | List of tags | `TagService` | Tags for machines |
| `TicketDataLoader` | Ticket ID | Ticket | `TicketRepository` | Polymorphic ticket targets |
| `ToolConnectionDataLoader` | Machine ID | List of tool connections | `ToolConnectionService` | Tool connections for machines |
| `UserDataLoader` | User ID | `UserResponse` | `UserService` | Knowledge base author resolution |

## Component Relationships

```mermaid
flowchart TD
    Registry["DGS DataLoader Registry"] --> Entity["Entity Loaders"]
    Registry --> Relations["Relationship Loaders"]
    Registry --> Counts["Count Loaders"]
    Entity --> Machine["MachineDataLoader"]
    Entity --> Ticket["TicketDataLoader"]
    Entity --> Article["KnowledgeBaseItemDataLoader"]
    Entity --> Script["ScriptDataLoader"]
    Entity --> User["UserDataLoader"]
    Relations --> MachineRelations["Machine Relationships"]
    Relations --> ArticleRelations["Knowledge Base Relationships"]
    Relations --> ScriptRelations["Script Relationships"]
    MachineRelations --> Installed["Installed Agents, Tags, Tool Connections"]
    ArticleRelations --> Attachments["Attachments and Tags"]
    ScriptRelations --> ScriptTags["Tags"]
    Counts --> UpdateCounts["OS Update Device Counts"]
    Counts --> ScheduleCounts["Schedule Device Counts"]
```

## Request And Batch Flow

A typical GraphQL request can resolve several parent records before asking for related fields. DGS collects the requested keys for each named loader and invokes that loader once for the collected batch.

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Api as OpenFrame API
    participant Resolver as Field Resolver
    participant Loader as DataLoader
    participant Service as Domain Service
    participant Store as Repository or Data Store
    Client->>Api: Query parent records and related fields
    Api->>Resolver: Resolve related fields
    Resolver->>Loader: Enqueue keys by loader name
    Loader->>Service: Submit one batch lookup
    Service->>Store: Query documents or aggregate counts
    Store-->>Service: Return matching records
    Service-->>Loader: Return records or collections
    Loader-->>Resolver: Restore key order and fill defaults
    Resolver-->>Api: Complete GraphQL fields
    Api-->>Client: Return response
```

The loaders use two completion strategies:

1. Entity and relationship loaders that perform blocking service or repository work inside the batch use `CompletableFuture.supplyAsync`.
2. Count loaders that already obtain their results synchronously return `CompletableFuture.completedFuture` after ordering or grouping the results.

## Entity Resolution

### Machine, Ticket, Knowledge Base Item, Script, And User Lookups

`MachineDataLoader`, `TicketDataLoader`, `KnowledgeBaseItemDataLoader`, `ScriptDataLoader`, and `UserDataLoader` share the same positional lookup pattern:

1. Remove null keys and deduplicate them into a set for the backing lookup.
2. Return an all-null result list immediately when there are no non-null keys.
3. Fetch the available records through a repository or domain service.
4. Index the records by their identifier.
5. Map the original key list back to the index, preserving duplicates and order.
6. Return `null` for a null key or an identifier that was not found.

This behavior is important for polymorphic target resolution. The knowledge base item, machine, and ticket loaders are used to resolve `AssignableTarget` values for their respective target types. The script loader resolves a display name at read time and intentionally uses `ScriptService`, which keeps the lookup tenant-scoped and allows execution history to continue resolving names for soft-deleted scripts. The user loader also goes through `UserService`, allowing registered user processors to enrich the returned `UserResponse`.

### Entity Lookup Data Flow

```mermaid
flowchart TD
    Keys["Original Identifier Keys"] --> Filter["Filter Null Keys"]
    Filter --> Unique["Build Unique Identifier Set"]
    Unique --> Lookup["Repository or Domain Service Lookup"]
    Lookup --> Index["Index Records by Identifier"]
    Index --> Restore["Map Against Original Key Order"]
    Restore --> Result["Ordered Entity Results"]
    Restore --> Missing["Null for Missing or Null Keys"]
```

## Relationship Lookups

`InstalledAgentDataLoader`, `KnowledgeBaseAttachmentDataLoader`, `KnowledgeBaseTagDataLoader`, `ScriptTagDataLoader`, `TagDataLoader`, and `ToolConnectionDataLoader` return a collection for every input key. Their services are responsible for performing the bulk relationship lookup and returning nested lists aligned with the supplied key order.

These loaders intentionally use a result type such as `List<List<Tag>>` or `List<List<ToolConnection>>`: the outer list corresponds to the batch keys, and the inner list contains the related records for one parent. This prevents a GraphQL field resolver from issuing one relationship query per parent object.

`KnowledgeBaseAttachmentDataLoader` emits a debug message containing the number of knowledge base items in the batch. `ScriptTagDataLoader` follows the same relationship-loading design for script tags. `TagDataLoader`, `InstalledAgentDataLoader`, and `ToolConnectionDataLoader` use machine identifiers as their keys.

## Aggregate Count Lookups

### Operating-System Update Counts

`OsUpdateDeviceCountsDataLoader` accepts a compound key made of an operating-system update identifier and an `OsUpdateDeviceScope`. It groups keys by scope, invokes `OsUpdateService.countDevices` once per scope, and indexes the returned counts by update identifier. It then reconstructs the results in the exact order of the original compound-key list.

If the service does not return a count for a requested update, the loader supplies `OsUpdateDeviceCounts.NONE`. The loader is registered only when `openframe.rmm.os-update.enabled` is `true`, so the feature flag controls whether this DataLoader is available.

### Scheduled-Script Device Counts

`ScriptScheduleDeviceCountDataLoader` submits all schedule identifiers to `ScheduleScriptDeviceService.getMachineCountsByScheduleIds`. It maps each requested identifier to its count and defaults missing entries to `0`. The completed list is returned in request order.

```mermaid
flowchart LR
    CompoundKeys["Update ID and Device Scope"] --> Group["Group Keys by Scope"]
    Group --> Count["Count Devices per Scope"]
    Count --> Index["Index Counts by Update ID"]
    Index --> Restore["Restore Compound-Key Order"]
    Restore --> UpdateResult["OS Update Count Results"]
    ScheduleKeys["Schedule IDs"] --> ScheduleLookup["Bulk Schedule Count Lookup"]
    ScheduleLookup --> ScheduleDefaults["Default Missing Counts to Zero"]
    ScheduleDefaults --> ScheduleResult["Schedule Count Results"]
```

## Ordering, Missing Values, And Null Handling

DataLoader's contract requires the returned list to align with the input key list. Batch Lookups preserves this contract in several ways:

- Entity loaders map the original list after indexing fetched records.
- Compound count keys are mapped back using the complete key, not only one part of the key.
- Relationship services return one nested collection per requested parent key.
- Missing entity records resolve to `null`.
- Missing schedule counts resolve to `0`.
- Missing operating-system update counts resolve to `OsUpdateDeviceCounts.NONE`.
- Null entity keys resolve to `null` without being sent to the backing repository or service.

Callers should therefore not assume that every requested identifier exists. They should treat absent entities as nullable and interpret count defaults according to the relevant domain contract.

## Concurrency And Execution Model

The loaders are request-scoped batching adapters. DGS controls when keys are collected and when each loader is invoked. The implementation does not create its own cache or scheduler; batching and any framework-level caching are provided by the DataLoader integration.

Most lookups wrap the delegated operation in `CompletableFuture.supplyAsync`. This keeps the `load` method non-blocking from the caller's perspective, while the actual repository or service operation remains synchronous inside the supplied task. Count loaders use an already-computed result and complete immediately with `completedFuture`.

Because the loaders delegate tenant-sensitive behavior to services such as `ScriptService` and `UserService`, changes to tenant filtering, soft-deletion behavior, enrichment, or authorization should be made in those services rather than duplicated in the DataLoader layer.

## Deployment Context

The tenant deployment packages the API service as the `openframe-api` image. Its shared configuration connects the service to MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS; Batch Lookups primarily relies on the API service's domain services and Mongo-backed repositories for the lookups documented here.

The library implementation is consumed at the pinned version shown below:

| Artifact | Version | Role |
|---|---|---|
| `com.openframe.oss:openframe-api-service-core` | `7.0.11` | Provides the DataLoader classes and API service implementation |
| `com.openframe.oss:openframe-api-lib` | `7.0.11` | Supplies shared API-library types used by the surrounding API stack |
| `com.openframe.oss:openframe-data-mongo-sync` | `7.0.11` | Supplies synchronous Mongo data access used by repository-backed lookups |

## Source References

All Batch Lookups source files are in the OpenFrame OSS Library. The links below point to the exact source revision used for the component descriptions:

- [InstalledAgentDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/InstalledAgentDataLoader.java)
- [KnowledgeBaseAttachmentDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseAttachmentDataLoader.java)
- [KnowledgeBaseItemDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseItemDataLoader.java)
- [KnowledgeBaseTagDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseTagDataLoader.java)
- [MachineDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/MachineDataLoader.java)
- [OsUpdateDeviceCountsDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/OsUpdateDeviceCountsDataLoader.java)
- [ScriptDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptDataLoader.java)
- [ScriptScheduleDeviceCountDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptScheduleDeviceCountDataLoader.java)
- [ScriptTagDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptTagDataLoader.java)
- [TagDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TagDataLoader.java)
- [TicketDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TicketDataLoader.java)
- [ToolConnectionDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ToolConnectionDataLoader.java)
- [UserDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/UserDataLoader.java)

## Operational Considerations

When extending Batch Lookups, preserve the following invariants:

1. Register each loader with a stable, unique `@DgsDataLoader` name that matches its field resolver.
2. Return one result for every input key and preserve input order.
3. Keep tenant scoping, authorization, soft-deletion rules, and response enrichment in the delegated service layer.
4. Handle null and unknown identifiers explicitly where the domain permits them.
5. Use domain-specific defaults only when the API contract defines them.
6. Group compound keys before invoking expensive aggregate operations when the backing service supports grouped queries.
7. Add observability for unusually large batches or slow delegated lookups without logging sensitive identifiers.

## Summary

Batch Lookups centralizes efficient related-data resolution for the OpenFrame GraphQL API. Its thirteen DGS loaders cover entity, relationship, and aggregate lookups across machines, users, tickets, knowledge base content, scripts, tools, and operating-system updates. By delegating domain rules to services and repositories while preserving DataLoader ordering semantics, the module reduces repeated queries and keeps GraphQL field resolution consistent across the tenant API.
