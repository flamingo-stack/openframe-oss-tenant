# Api Dataloaders

## Overview

The Api Dataloaders module contains the GraphQL DGS batch loaders used by the OpenFrame API service. It is implemented in the `com.openframe.api.dataloader` package of the OpenFrame OSS Library and runs in this repository's `openframe/services/openframe-api` application.

The loaders address the N+1 query problem that can occur when GraphQL fields resolve related machines, users, tags, knowledge-base records, scripts, tickets, tools, or operating-system update counts. Each loader is registered with a stable DGS name, accepts the keys requested during one GraphQL dispatch window, delegates retrieval to a service or repository, and returns values in the same order as the requested keys.

The module is supplied by `com.openframe.oss:openframe-api-service-core` at version `7.0.11`. The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core).

## Architecture Overview

The module has three collaborating layers:

- **GraphQL registration:** `@DgsDataLoader` exposes each loader under a name that field resolvers can request.
- **Batch orchestration:** `org.dataloader.BatchLoader` receives a list of keys and produces a `CompletionStage` containing aligned results.
- **Domain access:** service classes and repositories apply tenant scoping, enrichment, soft-delete behavior, aggregation, and persistence queries.

```mermaid
flowchart LR
    GraphQL["GraphQL field resolver"] --> Registry["DGS DataLoader registry"]
    Registry --> Batch["BatchLoader load(keys)"]
    Batch --> Services["Domain services"]
    Batch --> Repositories["Mongo repositories"]
    Services --> Data["Machines, users, tags, scripts, tickets, tools, knowledge-base data"]
    Repositories --> Data
    Batch --> Ordered["Ordered CompletionStage results"]
    Ordered --> GraphQL
```

All loaders use constructor injection through Lombok's `@RequiredArgsConstructor`. Most execute blocking service or repository work inside `CompletableFuture.supplyAsync`; count loaders that already receive an in-memory aggregate return `CompletableFuture.completedFuture`.

## Loader Inventory

| DGS loader name | Key | Value | Access path | Main purpose |
|---|---|---|---|---|
| `installedAgentDataLoader` | Machine ID | List of installed agents | `InstalledAgentService` | Resolve installed agents for multiple machines |
| `knowledgeBaseAttachmentDataLoader` | Knowledge-base item ID | List of attachments | `KnowledgeBaseAttachmentService` | Resolve article attachments in one batch |
| `knowledgeBaseItemDataLoader` | Knowledge-base item ID | Knowledge-base item | `KnowledgeBaseItemRepository` | Resolve polymorphic knowledge-article targets |
| `knowledgeBaseTagDataLoader` | Knowledge-base item ID | List of tags | `KnowledgeBaseTagService` | Resolve tags for multiple knowledge-base items |
| `machineDataLoader` | Machine ID | Machine | `MachineRepository` | Resolve polymorphic device targets |
| `osUpdateDeviceCountsDataLoader` | Update ID plus device scope | Device-count DTO | `OsUpdateService` | Aggregate device counts by update and scope |
| `scriptDataLoader` | Script ID | `ScriptResponse` | `ScriptService` | Resolve script names for execution history |
| `scriptScheduleDeviceCountDataLoader` | Schedule ID | Integer | `ScheduleScriptDeviceService` | Count machines assigned to schedules |
| `scriptTagDataLoader` | Script ID | List of tags | `ScriptTagService` | Resolve script tags in one assignment lookup |
| `tagDataLoader` | Machine ID | List of tags | `TagService` | Resolve machine tags |
| `ticketDataLoader` | Ticket ID | Ticket | `TicketRepository` | Resolve polymorphic ticket targets |
| `toolConnectionDataLoader` | Machine ID | List of tool connections | `ToolConnectionService` | Resolve tool connections for machines |
| `userDataLoader` | User ID | `UserResponse` | `UserService` | Resolve authors and preserve user enrichment |

## Detailed Sub-Modules

- [Entity Loaders](entity-loaders.md) — entity and DTO lookups with null-safe, position-preserving reconstruction.
- [Relationship Loaders](relationship-loaders.md) — collection-valued lookups for attachments, tags, and tool connections.
- [Aggregate Loaders](aggregate-loaders.md) — grouped OS update and script-schedule device counts with domain defaults.

## Batch Flow

A GraphQL selection that requests a related field for multiple parent objects is consolidated into one `load` call per registered loader. Entity loaders deduplicate non-null lookup keys for the database request, then reconstruct the original key order. Relationship loaders delegate list-valued lookups to services that return one list per input key.

```mermaid
sequenceDiagram
    participant Resolver as "GraphQL resolver"
    participant Loader as "DGS DataLoader"
    participant Access as "Service or repository"
    participant Store as "Data store"

    Resolver->>Loader: Request related values for parent keys
    Loader->>Loader: Collect keys in one dispatch window
    Loader->>Access: Execute one batch lookup or grouped aggregate
    Access->>Store: Query tenant-scoped data
    Store-->>Access: Return matching records
    Access-->>Loader: Return values or grouped counts
    Loader->>Loader: Restore request order and defaults
    Loader-->>Resolver: CompletionStage of aligned values
```

## Result Alignment and Missing Data

DataLoader contracts require the returned list to correspond positionally to the input key list. `MachineDataLoader`, `KnowledgeBaseItemDataLoader`, `TicketDataLoader`, `ScriptDataLoader`, and `UserDataLoader` explicitly build maps and then project the original keys over those maps. Null keys produce null values, and unknown non-null IDs also resolve to null rather than shifting the result list.

List-valued loaders return an outer list aligned to the input keys, with each element containing the related records for that key. `ScriptScheduleDeviceCountDataLoader` defaults missing schedule counts to `0`. `OsUpdateDeviceCountsDataLoader` defaults missing update-count combinations to `OsUpdateDeviceCounts.NONE`.

## Configuration and Availability

The operating-system update count loader is conditional. `OsUpdateDeviceCountsDataLoader` is registered only when `openframe.rmm.os-update.enabled` is set to `true`. The remaining loaders are ordinary Spring-managed DGS data loaders and are available when their containing API service module is enabled.

The source classes do not define public HTTP routes. They participate indirectly in GraphQL field resolution and therefore inherit authentication, tenant selection, and authorization behavior from the API configuration and the services they call.

## Operational Considerations

- Keep loader names stable because GraphQL resolvers use those names to obtain a loader.
- Preserve positional alignment when adding filtering, deduplication, or map-based lookup logic.
- Keep tenant-sensitive lookups behind the existing service layer. `ScriptDataLoader` intentionally uses `ScriptService` because it must remain tenant-scoped and include soft-deleted scripts needed by execution history.
- Treat null and missing records as distinct from exceptions. The current entity loaders represent both as null at the requested position, while aggregate loaders use explicit domain defaults.
- Review executor behavior when changing `supplyAsync` calls. The current implementation uses the default `CompletableFuture` executor and assumes the delegated operation is safe to run asynchronously.

## Source Components

The module's implementation is in the OpenFrame OSS Library. The following source links are verified from the component metadata:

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
