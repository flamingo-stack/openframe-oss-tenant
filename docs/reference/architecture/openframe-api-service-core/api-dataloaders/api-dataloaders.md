# Api Dataloaders

The Api Dataloaders module contains the request-scoped batching adapters used by the OpenFrame GraphQL API. It is implemented in the OpenFrame OSS Library and runs in this repository's `openframe/services/openframe-api` service. Each adapter is registered with Netflix DGS through `@DgsDataLoader` and implements the `org.dataloader.BatchLoader` contract.

The module's primary purpose is to prevent repeated field-resolution queries when a GraphQL response contains many related objects. A resolver submits keys during one request, the matching data loader aggregates them, delegates to a service or repository, and returns values in the same order as the requested keys.

## Ownership and Source

The runtime implementation comes from the pinned `com.openframe.oss:openframe-api-service-core` artifact, version `7.0.11`, supplied by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib). The source files documented here are:

- [InstalledAgentDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/InstalledAgentDataLoader.java)
- [KnowledgeBaseAttachmentDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseAttachmentDataLoader.java)
- [KnowledgeBaseItemDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseItemDataLoader.java)
- [KnowledgeBaseTagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseTagDataLoader.java)
- [MachineDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/MachineDataLoader.java)
- [OsUpdateDeviceCountsDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/OsUpdateDeviceCountsDataLoader.java)
- [ScriptDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptDataLoader.java)
- [ScriptScheduleDeviceCountDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptScheduleDeviceCountDataLoader.java)
- [ScriptTagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptTagDataLoader.java)
- [TagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TagDataLoader.java)
- [TicketDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TicketDataLoader.java)
- [ToolConnectionDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ToolConnectionDataLoader.java)
- [UserDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/UserDataLoader.java)

## Architecture Overview

```mermaid
flowchart LR
    GraphQL["GraphQL field resolver"] --> DGS["DGS data-loader registry"]
    DGS --> Batch["BatchLoader implementation"]
    Batch --> Service["Domain service"]
    Batch --> Repository["Mongo repository"]
    Service --> Data["Batch result"]
    Repository --> Data
    Data --> Ordered["Values aligned to requested keys"]
    Ordered --> GraphQL
```

The module has three recurring adapter shapes:

1. **Entity-by-identifier loaders** return one object per key. They remove null keys, query unique identifiers, index the result, and reconstruct the original order. Missing identifiers and null keys become null values.
2. **Machine or article relation loaders** return a list per key. They delegate the complete batch to a service that returns positional collections, such as installed agents, tags, attachments, or tool connections.
3. **Aggregate loaders** return counts. They group compound keys or request identifiers, call an aggregate service once per relevant scope, apply defaults, and restore request order.

## Data Flow

```mermaid
sequenceDiagram
    participant Resolver as "GraphQL resolver"
    participant Loader as "Api Dataloaders"
    participant Backend as "Service or repository"
    participant Result as "GraphQL response"

    Resolver->>Loader: Submit related-object keys
    Loader->>Loader: Coalesce keys for the request
    Loader->>Backend: Perform one batch lookup
    Backend-->>Loader: Return entities or aggregates
    Loader->>Loader: Re-index and preserve key order
    Loader-->>Resolver: Complete the data-loader future
    Resolver-->>Result: Resolve the nested field
```

## Loader Inventory

| Loader | Key | Value | Backend responsibility |
|---|---|---|---|
| `InstalledAgentDataLoader` | Machine ID | Installed-agent list | `InstalledAgentService` loads agents for machines. |
| `KnowledgeBaseAttachmentDataLoader` | Knowledge-base item ID | Attachment list | `KnowledgeBaseAttachmentService` loads article attachments. |
| `KnowledgeBaseItemDataLoader` | Knowledge-base item ID | Knowledge-base item | `KnowledgeBaseItemRepository` performs an ID-in query. |
| `KnowledgeBaseTagDataLoader` | Knowledge-base item ID | Tag list | `KnowledgeBaseTagService` loads tags for articles. |
| `MachineDataLoader` | Machine ID | Machine | `MachineRepository` performs a machine-ID-in query. |
| `OsUpdateDeviceCountsDataLoader` | OS update ID plus device scope | Device-count aggregate | `OsUpdateService` counts devices separately for each scope. |
| `ScriptDataLoader` | Script ID | Script response | `ScriptService` supplies tenant-scoped script data, including soft-deleted scripts needed by history resolution. |
| `ScriptScheduleDeviceCountDataLoader` | Schedule ID | Integer | `ScheduleScriptDeviceService` returns machine counts, defaulting absent entries to zero. |
| `ScriptTagDataLoader` | Script ID | Tag list | `ScriptTagService` loads script-tag assignments. |
| `TagDataLoader` | Machine ID | Tag list | `TagService` loads machine tags. |
| `TicketDataLoader` | Ticket ID | Ticket | `TicketRepository` performs a batch ticket lookup. |
| `ToolConnectionDataLoader` | Machine ID | Tool-connection list | `ToolConnectionService` loads connections for machines. |
| `UserDataLoader` | User ID | User response | `UserService` loads users and applies registered response enrichment. |

## Correctness Guarantees

### Positional Alignment

DataLoader requires the result list to correspond to the input key list. `KnowledgeBaseItemDataLoader`, `MachineDataLoader`, `ScriptDataLoader`, `TicketDataLoader`, and `UserDataLoader` explicitly rebuild their results from the original key sequence after querying unique non-null identifiers. This means duplicate keys remain duplicate results and missing records do not shift later values.

The relation loaders rely on their service methods to return one relation list for each submitted key. The count loaders explicitly map backend maps back onto the original key sequence.

### Null, Missing, and Default Values

Entity loaders preserve null input keys as null output values. They also return null when a non-null key is not found. Count loaders use domain-safe defaults: `OsUpdateDeviceCounts.NONE` for absent OS-update aggregates and `0` for absent schedule counts.

### Tenant and Historical Semantics

Loaders delegate authorization and tenant semantics to application services rather than querying documents directly where a service is available. In particular, `ScriptDataLoader` uses `ScriptService`, which keeps lookups tenant-scoped and includes soft-deleted scripts so historical execution rows can still display their script name. `UserDataLoader` uses `UserService` so registered user processors can enrich responses.

### Asynchronous Execution

Most loaders wrap service or repository work in `CompletableFuture.supplyAsync`. `OsUpdateDeviceCountsDataLoader` and `ScriptScheduleDeviceCountDataLoader` return an already completed future after synchronous aggregation. The loader contract remains asynchronous in all cases through `CompletionStage`.

## Conditional Availability

`OsUpdateDeviceCountsDataLoader` is registered only when `openframe.rmm.os-update.enabled` is `true`. Its availability therefore follows the OS-update feature configuration. The other documented loaders have no conditional annotation in the supplied implementations.

## Operational Considerations

- Keep loader names stable because GraphQL resolver wiring refers to names such as `machineDataLoader` and `scriptTagDataLoader`.
- Preserve output order whenever changing a loader or its backend service.
- Keep tenant scoping in the service layer and avoid replacing service calls with unscoped repository access.
- Preserve null and default-value behavior because GraphQL clients may distinguish a missing related object from an empty relation list.
- Review batch query behavior when adding fields, especially for relation loaders where a large response can produce many related records.

## Detailed Component Documentation

The loader implementations are grouped by their lookup behavior in the [Batch Lookups](api-dataloaders/batch-lookups/batch-lookups.md) document. The child document contains the per-component responsibilities and implementation details.
