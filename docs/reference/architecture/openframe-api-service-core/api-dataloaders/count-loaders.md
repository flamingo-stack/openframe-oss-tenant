# Count Loaders

The Count Loaders module provides GraphQL DataLoader adapters for resolving device-count fields without issuing one service query per parent object. It belongs to the `openframe-api-service-core` library and is executed by the OpenFrame API service. The module contains two batch loaders:

- `OsUpdateDeviceCountsDataLoader`, which resolves device counts for operating-system updates, grouped by device scope.
- `ScriptScheduleDeviceCountDataLoader`, which resolves the number of devices associated with script schedules.

Both loaders use the Netflix DGS `@DgsDataLoader` registration model and return results in the same order as their input keys. This ordering is essential because GraphQL DataLoader matches each returned value with the corresponding requested key by position.

## Module Context

Count Loaders is a child of the API Data Loaders area in `openframe-api-service-core`. The implementation is supplied by OpenFrame OSS Library version `7.0.11` and is consumed at runtime by this repository's OpenFrame API service.

| Loader | Registered Name | Input Key | Output Value | Supporting Service |
|---|---|---|---|---|
| `OsUpdateDeviceCountsDataLoader` | `osUpdateDeviceCountsDataLoader` | `OsUpdateDeviceCountsKey` | `OsUpdateDeviceCounts` | `OsUpdateService` |
| `ScriptScheduleDeviceCountDataLoader` | `scriptScheduleDeviceCountDataLoader` | `String` schedule ID | `Integer` device count | `ScheduleScriptDeviceService` |

## Architecture Overview

The loaders sit between GraphQL field resolution and domain services. DGS collects individual field requests into a batch, invokes the corresponding `BatchLoader`, and receives a list whose positions correspond to the submitted keys. The loaders delegate counting to services rather than accessing persistence directly.

```mermaid
flowchart LR
    GraphQL["GraphQL field resolution"] --> DGS["Netflix DGS DataLoader registry"]
    DGS --> OSLoader["OsUpdateDeviceCountsDataLoader"]
    DGS --> ScriptLoader["ScriptScheduleDeviceCountDataLoader"]
    OSLoader --> OSService["OsUpdateService"]
    ScriptLoader --> ScheduleService["ScheduleScriptDeviceService"]
    OSService --> OSCounts["Operating-system update device counts"]
    ScheduleService --> ScheduleCounts["Script schedule device counts"]
    OSCounts --> DGS
    ScheduleCounts --> DGS
```

## Component Responsibilities

### Os Update Device Counts Data Loader

`OsUpdateDeviceCountsDataLoader` implements `BatchLoader<OsUpdateDeviceCountsKey, OsUpdateDeviceCounts>`. Its purpose is to resolve the number of devices associated with multiple operating-system updates in a single DataLoader invocation.

The loader is constructed with `OsUpdateService`. For each batch, it:

1. Groups input keys by `OsUpdateDeviceScope`.
2. Extracts the operating-system update IDs from each scope group.
3. Calls `OsUpdateService.countDevices` once for each device-scope group.
4. Indexes the returned values by update ID.
5. Supplies `OsUpdateDeviceCounts.NONE` when the service returns no value for an update ID.
6. Reconstructs the result list by walking the original key list.
7. Returns the ordered list in an already-completed `CompletableFuture`.

This grouping strategy allows one batch to contain requests for multiple scopes while preserving the service contract that counts are calculated for a particular scope.

The loader is enabled only when the `openframe.rmm.os-update.enabled` property is set to `true`. When the property is disabled or absent, DGS does not register this loader through the conditional configuration.

Source: [OsUpdateDeviceCountsDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/OsUpdateDeviceCountsDataLoader.java)

### Script Schedule Device Count Data Loader

`ScriptScheduleDeviceCountDataLoader` implements `BatchLoader<String, Integer>`. It resolves device counts for multiple script schedule IDs.

The loader is constructed with `ScheduleScriptDeviceService`. For each batch, it:

1. Passes the complete schedule-ID list to `getMachineCountsByScheduleIds`.
2. Receives a map keyed by schedule ID.
3. Looks up every original schedule ID in input order.
4. Uses `0` when a schedule ID has no entry in the returned map.
5. Returns the ordered values in an already-completed `CompletableFuture`.

Unlike the operating-system update loader, this loader does not apply a feature-property condition. Its availability is controlled by normal component scanning and DGS registration.

Source: [ScriptScheduleDeviceCountDataLoader](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptScheduleDeviceCountDataLoader.java)

## Batch Processing Flows

### Operating-System Update Count Flow

```mermaid
flowchart TD
    Start["Batch of update-count keys"] --> Group["Group keys by device scope"]
    Group --> IDs["Collect update IDs per scope"]
    IDs --> Count["Call OsUpdateService.countDevices"]
    Count --> Index["Index counts by update ID"]
    Index --> Fallback["Use NONE for missing update counts"]
    Fallback --> Restore["Restore original key order"]
    Restore --> Return["Return completed future"]
```

The original key order is restored after service calls because grouping changes the traversal order. The final mapping is therefore positional and safe for DataLoader consumers even when the batch contains mixed scopes or the service omits an ID.

### Script Schedule Count Flow

```mermaid
flowchart TD
    Start["Batch of schedule IDs"] --> Service["Call ScheduleScriptDeviceService"]
    Service --> Map["Receive counts by schedule ID"]
    Map --> Lookup["Look up IDs in original order"]
    Lookup --> Default["Use zero for missing IDs"]
    Default --> Return["Return completed future"]
```

## Data Contracts

### Operating-System Update Keys

The operating-system update loader receives `OsUpdateDeviceCountsKey` values. Each key contains:

- An operating-system update identifier.
- An `OsUpdateDeviceScope` value.

The pair is significant: the same update ID can be evaluated under different device scopes and must remain distinct while batching. The loader uses both fields when constructing its internal lookup key.

### Operating-System Update Counts

The output type is `OsUpdateDeviceCounts`. The loader preserves the service-provided count object and uses the type's `NONE` value when an update has no returned count. The fallback avoids returning a missing list element and ensures one output value exists for every input key.

### Script Schedule Counts

The script schedule loader returns primitive integer counts. A missing schedule entry is interpreted as zero devices, represented by the integer value `0`.

## Ordering And Missing Data

Ordering and fallback behavior are shared design properties of both loaders:

| Concern | Operating-System Update Loader | Script Schedule Loader |
|---|---|---|
| Service result shape | Map of update ID to count, calculated per scope | Map of schedule ID to integer |
| Missing result | `OsUpdateDeviceCounts.NONE` | `0` |
| Output ordering | Original `OsUpdateDeviceCountsKey` order | Original schedule-ID order |
| Completion | Completed `CompletableFuture` | Completed `CompletableFuture` |

The loaders do not rely on map iteration order when creating their final results. Instead, they explicitly stream the original request list and perform a lookup for each requested key.

## Dependency Relationships

```mermaid
classDiagram
    class OsUpdateDeviceCountsDataLoader {
        -OsUpdateService osUpdateService
        +load(List~OsUpdateDeviceCountsKey~) CompletionStage
    }
    class ScriptScheduleDeviceCountDataLoader {
        -ScheduleScriptDeviceService scheduleScriptDeviceService
        +load(List~String~) CompletionStage
    }
    class OsUpdateService {
        +countDevices(List~String~, OsUpdateDeviceScope) Map
    }
    class ScheduleScriptDeviceService {
        +getMachineCountsByScheduleIds(List~String~) Map
    }
    class OsUpdateDeviceCountsKey {
        +String osUpdateId
        +OsUpdateDeviceScope osUpdateDeviceScope
    }
    class OsUpdateDeviceCounts {
        +NONE
    }
    OsUpdateDeviceCountsDataLoader --> OsUpdateService : delegates counting
    OsUpdateDeviceCountsDataLoader --> OsUpdateDeviceCountsKey : accepts
    OsUpdateDeviceCountsDataLoader --> OsUpdateDeviceCounts : returns
    ScriptScheduleDeviceCountDataLoader --> ScheduleScriptDeviceService : delegates counting
```

The classes shown in the diagram are collaboration points visible in the loader implementations. The loaders do not expose persistence repositories or database details; those concerns remain behind `OsUpdateService` and `ScheduleScriptDeviceService`.

## Runtime Configuration

The operating-system update loader has one explicit activation condition:

| Property | Required Value | Effect |
|---|---|---|
| `openframe.rmm.os-update.enabled` | `true` | Registers `osUpdateDeviceCountsDataLoader` |
| `openframe.rmm.os-update.enabled` | Any other value or absent | Prevents registration of the loader |

The script schedule loader has no property condition in its implementation. Its registration is provided by the DGS component annotation when the containing application scans the library.

## Operational Considerations

### Batch Size And Scope Diversity

`OsUpdateDeviceCountsDataLoader` can receive keys for multiple scopes in one invocation. It creates one service call per distinct scope, not necessarily one call for the entire DataLoader batch. A batch with many scopes therefore produces the same number of counting calls as distinct scope groups.

`ScriptScheduleDeviceCountDataLoader` sends all schedule IDs in one service call.

### Result Completeness

Both loaders guarantee one result position for every input position when their service calls return normally. Missing service entries are converted to explicit defaults rather than omitted.

### Error Propagation

The loader methods create completed futures after their synchronous service calls. Service failures are not converted into fallback values by the loader implementations. A failure from either delegated service therefore remains part of the normal request error path rather than being treated as a zero or `NONE` result.

### Duplicate Keys

The final output is built by iterating over the original input list, so duplicate requests retain duplicate output positions. For operating-system updates, the internal map key includes both update ID and device scope; for script schedules, repeated IDs resolve to the same returned count at each position.

## Extension Guidance

When adding another count loader to this module, preserve the established conventions:

1. Register it with `@DgsDataLoader` and use a stable, descriptive name.
2. Implement the appropriate `BatchLoader` generic types.
3. Delegate counting to a domain service rather than embedding persistence logic in the loader.
4. Keep the output list aligned with the input list.
5. Define an explicit fallback for missing service results.
6. Add a conditional property only when the associated feature is optional.
7. Return a `CompletionStage` compatible with the DGS DataLoader contract.

## Summary

Count Loaders centralizes batched count resolution for GraphQL API fields. `OsUpdateDeviceCountsDataLoader` adds scope-aware grouping and feature-gated registration for operating-system update counts. `ScriptScheduleDeviceCountDataLoader` performs a direct batch lookup for script schedule device counts. Both adapters isolate GraphQL batching concerns from domain services, preserve request ordering, and provide deterministic defaults for missing data.
