# Api Dataloaders

## Purpose

The Api Dataloaders module provides request-scoped batching for related GraphQL fields in the OpenFrame API. It is implemented by the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11`, which is consumed by this repository's `openframe-api` service.

Each loader is registered with Netflix DGS through `@DgsDataLoader` and implements the `org.dataloader.BatchLoader` contract. A GraphQL resolver can request related records by identifier without issuing one database or service call per parent object. The DataLoader collects keys during a request, performs one batch operation, and returns results in the same order as the requested keys.

The module covers four main lookup patterns:

- **Entity resolution:** machines, tickets, knowledge-base items, scripts, and users are loaded by identifier.
- **Related collections:** installed agents, knowledge-base attachments, knowledge-base tags, script tags, machine tags, and tool connections are loaded for multiple parent identifiers.
- **Derived counts:** operating-system update device counts and script-schedule device counts are calculated in batches.
- **GraphQL polymorphism and field enrichment:** loaders resolve `AssignableTarget` entities and enrich fields such as article authors, script names, tags, and device-related collections.

## Library Ownership and Runtime Boundary

The loader implementations live in the OpenFrame OSS Library rather than in this repository. The source artifact is `com.openframe.oss:openframe-api-service-core:7.0.11`. At runtime, the tenant's `openframe-api` application assembles that library with the repository's service configuration and data-access dependencies.

The verified source files are hosted in the OpenFrame OSS Library:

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

## Architecture Overview

The loaders sit between GraphQL field resolvers and tenant-aware services or repositories. DGS discovers the annotated loaders, DataLoader dispatches a collected key set, and the loader delegates domain work to the appropriate service or repository.

```mermaid
flowchart LR
    GraphQL["GraphQL field resolvers"] --> DGS["Netflix DGS DataLoader registry"]
    DGS --> Batch["Api Dataloaders batch functions"]
    Batch --> Services["Tenant-aware application services"]
    Batch --> Repositories["Mongo repositories"]
    Services --> Data["Mongo documents and derived counts"]
    Repositories --> Data
    Batch --> Ordered["Results aligned to request keys"]
    Ordered --> GraphQL
```

### Request Lifecycle

1. A GraphQL resolver encounters a related field and submits an identifier to a named DataLoader.
2. DGS groups keys requested during the current execution into one `load` call.
3. The loader removes or deduplicates unusable keys where appropriate and delegates to a service or repository.
4. The batch result is indexed by identifier when the underlying operation does not preserve request order.
5. The loader reconstructs the original key order and returns a `CompletionStage` to the resolver.
6. GraphQL completes the parent field with the resolved entity, collection, count, or `null` value.

## Loader Inventory

The detailed loader families are documented here:

- [Entity Loaders](entity-loaders.md)
- [Relationship Loaders](relationship-loaders.md)
- [Count Loaders](count-loaders.md)

### Entity Loaders

| Loader | Key | Value | Delegate | Primary Use |
|---|---|---|---|---|
| `MachineDataLoader` | Machine identifier | `Machine` | `MachineRepository.findByMachineIdIn` | Resolves device targets during assignable-target polymorphism. |
| `TicketDataLoader` | Ticket identifier | `Ticket` | `TicketRepository.findAllById` | Resolves ticket targets during assignable-target polymorphism. |
| `KnowledgeBaseItemDataLoader` | Knowledge-base item identifier | `KnowledgeBaseItem` | `KnowledgeBaseItemRepository.findByIdIn` | Resolves knowledge-article targets during assignable-target polymorphism. |
| `ScriptDataLoader` | Script identifier | `ScriptResponse` | `ScriptService.getScriptsByIds` | Resolves script display names for execution history. |
| `UserDataLoader` | User identifier | `UserResponse` | `UserService.getUsersByIds` | Resolves knowledge-base article authors and allows user enrichment. |

These loaders use a common positional reconstruction strategy. They collect non-null keys, fetch the available records, build a map keyed by the domain identifier, and map the original key list back onto that map. Missing records and null keys therefore produce null values at their original positions.

`ScriptDataLoader` deliberately uses `ScriptService` rather than a repository. This keeps the lookup tenant-scoped and preserves resolution for soft-deleted scripts so historical execution rows can still display the script name. `UserDataLoader` also uses the service layer so registered user processors can enrich the returned response, such as with image data.

### Related-Collection Loaders

| Loader | Key | Value | Delegate |
|---|---|---|---|
| `InstalledAgentDataLoader` | Machine identifier | List of `InstalledAgent` | `InstalledAgentService.getInstalledAgentsForMachines` |
| `KnowledgeBaseAttachmentDataLoader` | Knowledge-base item identifier | List of `KnowledgeBaseItemAttachment` | `KnowledgeBaseAttachmentService.getAttachmentsByArticleIds` |
| `KnowledgeBaseTagDataLoader` | Knowledge-base item identifier | List of `Tag` | `KnowledgeBaseTagService.getTagsByItemIds` |
| `ScriptTagDataLoader` | Script identifier | List of `Tag` | `ScriptTagService.getTagsByScriptIds` |
| `TagDataLoader` | Machine identifier | List of `Tag` | `TagService.getTagsForMachines` |
| `ToolConnectionDataLoader` | Machine identifier | List of `ToolConnection` | `ToolConnectionService.getToolConnectionsForMachines` |

These loaders return nested lists because each input key maps to a collection. The delegated service is responsible for producing one collection per input key in the batch. `KnowledgeBaseAttachmentDataLoader` emits a debug message with the number of knowledge-base items in the batch, which helps diagnose inefficient resolver usage without logging the item contents.

### Derived-Count Loaders

`ScriptScheduleDeviceCountDataLoader` batches schedule identifiers through `ScheduleScriptDeviceService.getMachineCountsByScheduleIds`. It maps absent schedules to `0` and returns counts in the same order as the requested schedule identifiers.

`OsUpdateDeviceCountsDataLoader` handles a compound key consisting of an operating-system update identifier and an `OsUpdateDeviceScope`. It groups keys by scope, invokes `OsUpdateService.countDevices` once per scope, applies `OsUpdateDeviceCounts.NONE` when an update has no returned count, and finally restores the original compound-key order.

```mermaid
flowchart TD
    Keys["Compound update-count keys"] --> Group["Group identifiers by device scope"]
    Group --> Count["Count devices once per scope"]
    Count --> Index["Index counts by update identifier"]
    Index --> Restore["Restore original key order"]
    Restore --> Response["GraphQL count fields"]
```

## Component Behavior

### Asynchronous Execution

Most loaders wrap blocking service or repository work in `CompletableFuture.supplyAsync`. This exposes a `CompletionStage` to DGS and prevents the `load` method from synchronously returning the database result. The count loaders use `CompletableFuture.completedFuture` after their delegated batch call because the service invocation is already completed by the time the response list is assembled.

The code does not define a custom executor. Consequently, deployments should treat the default `CompletableFuture` executor and the latency of the delegated services as part of the runtime behavior when sizing the API service.

### Positional Alignment

DataLoader requires the returned list to align with the input key list. The entity loaders explicitly restore that alignment after repository queries, which may return records in a different order or omit unknown identifiers. The related-collection services are expected to preserve equivalent per-key alignment in their batch responses. The count loaders perform explicit map-based alignment and default missing counts safely.

### Null and Missing-Key Semantics

- Null entity keys remain null in the corresponding output position.
- Unknown entity identifiers resolve to null rather than failing the entire batch.
- Missing schedule counts resolve to `0`.
- Missing operating-system update counts resolve to `OsUpdateDeviceCounts.NONE`.
- Empty non-null key sets avoid unnecessary repository calls and return an output list containing nulls for the original positions.

### Conditional Availability

`OsUpdateDeviceCountsDataLoader` is enabled only when the Spring property `openframe.rmm.os-update.enabled` is `true`. The API therefore does not register that loader when operating-system update functionality is disabled.

## Integration With Neighboring API Components

The module is consumed by GraphQL field-resolution paths in the API service core. Its most explicit integrations are:

- `AssignableTarget` resolution, where machine, ticket, and knowledge-base item loaders resolve concrete target types.
- Knowledge-base item fields, where author, attachment, and tag relationships are resolved without per-item queries.
- Script and execution fields, where script names and tags are loaded in batches.
- Device-related fields, where installed agents, tags, and tool connections are resolved for multiple machines.
- RMM operating-system update and script-schedule fields, where device counts are calculated from grouped keys.

The loaders do not own authorization, tenant selection, persistence models, or GraphQL schema definitions. Those responsibilities remain with the delegated services, repositories, API configuration, and GraphQL resolver layer supplied by the OpenFrame OSS Library.

## Performance and Correctness Characteristics

### N Plus One Avoidance

Without these loaders, a list query containing many parent objects could trigger one related-record query per parent. The named loaders consolidate those requests into batch service or repository calls, reducing query amplification and allowing the service layer to optimize database access.

### Deduplication

`MachineDataLoader`, `KnowledgeBaseItemDataLoader`, `ScriptDataLoader`, `TicketDataLoader`, and `UserDataLoader` deduplicate non-null identifiers before querying. They still reconstruct one output for every original key, so deduplication does not change GraphQL response shape.

### Tenant and Soft-Delete Boundaries

Service-backed loaders intentionally use application services rather than bypassing them with direct repository access when the service owns tenant filtering or enrichment. In particular, script history resolution includes soft-deleted scripts by design. Changes to those service contracts can therefore affect both data isolation and historical GraphQL behavior.

### Failure Propagation

The loaders do not catch exceptions from their services or repositories. A failed batch completes exceptionally and is propagated through the GraphQL execution path. Operational diagnostics should therefore focus on the delegated service, repository, data source, and the batch key set that triggered the failure.

## Operational Guidance

When changing a loader or its delegate:

1. Preserve the exact output-to-input positional relationship required by `BatchLoader`.
2. Keep tenant-aware and enrichment behavior in the service layer where the current loader already uses it.
3. Preserve null, missing-record, zero-count, and `NONE` fallback semantics unless the GraphQL contract is intentionally changing.
4. Consider duplicate keys and empty batches when adding repository queries.
5. Keep the `@DgsDataLoader` name stable because resolver code uses that name to obtain the loader.
6. For operating-system update behavior, test both enabled and disabled values of `openframe.rmm.os-update.enabled`.
7. Measure batch size and delegated query latency before introducing a custom executor or additional concurrency.

## Summary

Api Dataloaders is the API service's batching boundary for GraphQL relationship and derived-field resolution. Thirteen DGS loaders coordinate entity lookups, related collections, and device counts while preserving key order and domain-specific fallback behavior. The implementations are supplied by `com.openframe.oss:openframe-api-service-core:7.0.11`; this repository runs them as part of the `openframe-api` service and supplies the surrounding tenant configuration and runtime infrastructure.
