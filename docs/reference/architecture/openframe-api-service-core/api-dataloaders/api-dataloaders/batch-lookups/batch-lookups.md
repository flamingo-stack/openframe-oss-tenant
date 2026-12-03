# Batch Lookups

The Batch Lookups sub-module contains the 13 Netflix DGS `BatchLoader` implementations used by the Api Dataloaders module. The classes are supplied by `com.openframe.oss:openframe-api-service-core` version `7.0.11` from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader) and run inside the tenant's `openframe-api` service.

## Responsibilities

The sub-module groups loaders into entity lookups, relationship lookups, and aggregate lookups. Every loader is registered with `@DgsDataLoader`, receives a batch of keys through `load`, and returns a `CompletionStage`. The returned list must preserve the input-key order.

## Entity Lookups

`MachineDataLoader`, `TicketDataLoader`, `KnowledgeBaseItemDataLoader`, `ScriptDataLoader`, and `UserDataLoader` resolve one object per identifier. They filter null keys, deduplicate identifiers for the backend query, index returned records, and reconstruct the original sequence. Duplicate keys therefore produce duplicate values, missing identifiers produce null, and null keys are not sent to the backend.

- `MachineDataLoader` uses `MachineRepository.findByMachineIdIn` and supports device-target resolution.
- `TicketDataLoader` uses `TicketRepository.findAllById` and supports ticket-target resolution.
- `KnowledgeBaseItemDataLoader` uses `KnowledgeBaseItemRepository.findByIdIn` and supports knowledge-article target resolution.
- `ScriptDataLoader` uses `ScriptService.getScriptsByIds`, retaining tenant scoping and soft-deleted scripts so execution history can still resolve a script name.
- `UserDataLoader` uses `UserService.getUsersByIds`, allowing registered user processors to enrich `UserResponse` values.

```mermaid
flowchart TD
    Keys["Input identifiers"] --> Filter["Remove null keys"]
    Filter --> Query["Batch repository or service query"]
    Query --> Index["Index records by identifier"]
    Index --> Restore["Restore original order"]
    Restore --> Values["Entity values or null"]
```

## Relationship Lookups

`InstalledAgentDataLoader`, `KnowledgeBaseAttachmentDataLoader`, `KnowledgeBaseTagDataLoader`, `ScriptTagDataLoader`, `TagDataLoader`, and `ToolConnectionDataLoader` return a nested list. The outer list corresponds to the submitted parent keys and each inner list contains that parent's related records.

| Loader | Parent key | Delegate | Related value |
|---|---|---|---|
| `InstalledAgentDataLoader` | Machine ID | `InstalledAgentService` | Installed agents |
| `KnowledgeBaseAttachmentDataLoader` | Knowledge-base item ID | `KnowledgeBaseAttachmentService` | Article attachments |
| `KnowledgeBaseTagDataLoader` | Knowledge-base item ID | `KnowledgeBaseTagService` | Article tags |
| `ScriptTagDataLoader` | Script ID | `ScriptTagService` | Script tags |
| `TagDataLoader` | Machine ID | `TagService` | Machine tags |
| `ToolConnectionDataLoader` | Machine ID | `ToolConnectionService` | Tool connections |

These adapters move relationship batching into the service layer, preventing one downstream lookup per parent object. `KnowledgeBaseAttachmentDataLoader` logs the batch size at debug level; the other relationship loaders contain no logging in the supplied implementations.

## Aggregate Lookups

### OS Update Device Counts

`OsUpdateDeviceCountsDataLoader` accepts a compound `OsUpdateDeviceCountsKey` containing an OS update identifier and an `OsUpdateDeviceScope`. It groups the keys by scope, invokes `OsUpdateService.countDevices` once per scope, indexes the returned values by update identifier and scope, and restores the original compound-key order. Missing values use `OsUpdateDeviceCounts.NONE`.

The loader is conditional on `openframe.rmm.os-update.enabled=true`. When that property is not enabled, DGS does not register this loader.

### Script Schedule Device Counts

`ScriptScheduleDeviceCountDataLoader` sends schedule IDs to `ScheduleScriptDeviceService.getMachineCountsByScheduleIds`, maps the returned counts to the original IDs, defaults absent entries to `0`, and completes with an ordered list.

```mermaid
flowchart LR
    UpdateKeys["Update ID and scope"] --> Group["Group by scope"]
    Group --> Count["Count devices"]
    Count --> RestoreUpdate["Restore compound-key order"]
    ScheduleKeys["Schedule IDs"] --> ScheduleCount["Bulk schedule count"]
    ScheduleCount --> RestoreSchedule["Default missing values to zero"]
```

## Execution Model

Most loaders wrap repository or service work in `CompletableFuture.supplyAsync`. The two count loaders aggregate synchronously and return `CompletableFuture.completedFuture`. The classes do not create their own cache or scheduler; batching and request-level DataLoader behavior are supplied by DGS.

## Component Reference

The source implementations are maintained in the OpenFrame OSS Library:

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
