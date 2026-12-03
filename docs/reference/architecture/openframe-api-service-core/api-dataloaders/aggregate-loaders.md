# Aggregate Loaders

## Introduction

The Aggregate Loaders module contains GraphQL DataLoader adapters that resolve aggregate values for collections of OpenFrame API records. It belongs to the API data-loader layer and is implemented in the `openframe-api-service-core` library consumed by the OpenFrame API service.

The module currently provides two loaders:

- **OS Update Device Counts DataLoader** — batches device-count requests by operating-system update scope, delegates counting to the OS update service, and preserves the order requested by GraphQL.
- **Script Schedule Device Count DataLoader** — batches script-schedule identifiers, delegates machine-count lookup to the schedule-device service, and supplies zero for schedules without a result.

Both loaders use Netflix DGS DataLoader registration and return `CompletionStage` instances, allowing GraphQL field resolution to remain asynchronous even though the current service calls are completed synchronously before the future is returned.

## Module Scope

Aggregate Loaders are distinct from entity loaders and relationship loaders. Entity loaders resolve a related domain object, while relationship loaders resolve collections or associations. Aggregate Loaders resolve derived values—primarily counts—without returning the underlying device records.

The supplied implementation is defined by the OpenFrame OSS Library at version `7.0.11` and runs as part of this repository's OpenFrame API service.

## Architecture Overview

```mermaid
flowchart LR
    GraphQL["GraphQL Field Resolver"] --> Dgs["Netflix DGS DataLoader Registry"]
    Dgs --> OsLoader["OS Update Device Counts DataLoader"]
    Dgs --> ScheduleLoader["Script Schedule Device Count DataLoader"]
    OsLoader --> OsService["OS Update Service"]
    ScheduleLoader --> ScheduleService["Schedule Script Device Service"]
    OsService --> OsAggregate["Device Counts by Update and Scope"]
    ScheduleService --> ScheduleAggregate["Machine Counts by Schedule"]
    OsAggregate --> OsLoader
    ScheduleAggregate --> ScheduleLoader
    OsLoader --> Dgs
    ScheduleLoader --> Dgs
```

The loader layer owns batching, key grouping, fallback behavior, and response ordering. Domain services own the aggregate queries themselves:

- `OsUpdateDeviceCountsDataLoader` delegates to `OsUpdateService.countDevices`.
- `ScriptScheduleDeviceCountDataLoader` delegates to `ScheduleScriptDeviceService.getMachineCountsByScheduleIds`.

This separation keeps GraphQL data-fetching concerns out of the OS update and scheduling services.

## Components

### OS Update Device Counts DataLoader

Source: [OsUpdateDeviceCountsDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/OsUpdateDeviceCountsDataLoader.java)

The loader is registered with DGS under the name `osUpdateDeviceCountsDataLoader` and implements `BatchLoader<OsUpdateDeviceCountsKey, OsUpdateDeviceCounts>`.

Its key contains two values:

- The operating-system update identifier.
- The `OsUpdateDeviceScope` used to define which devices should be counted.

The scope is part of the key because the same update can produce different counts for different device populations.

#### Activation

The loader is conditional on the property `openframe.rmm.os-update.enabled` having the value `true`. When the property is disabled or absent, Spring does not register this loader, preventing OS-update aggregate resolution from being activated.

#### Batch Algorithm

For an incoming batch of keys, the loader:

1. Groups keys by `OsUpdateDeviceScope`.
2. Extracts the update identifiers for each scope while retaining insertion order.
3. Calls `OsUpdateService.countDevices` once per scope.
4. Builds a lookup keyed by update identifier and scope.
5. Uses `OsUpdateDeviceCounts.NONE` when the service has no count for an update.
6. Reconstructs the output by iterating over the original key list.
7. Returns the ordered list as an already completed future.

Grouping by scope avoids mixing requests that require different counting semantics while still combining multiple updates into one service call for each scope.

### Script Schedule Device Count DataLoader

Source: [ScriptScheduleDeviceCountDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptScheduleDeviceCountDataLoader.java)

The loader is registered with DGS under the name `scriptScheduleDeviceCountDataLoader` and implements `BatchLoader<String, Integer>`.

For each batch, it:

1. Passes all schedule identifiers to `ScheduleScriptDeviceService.getMachineCountsByScheduleIds`.
2. Receives a map from schedule identifier to machine count.
3. Walks the original identifier list.
4. Uses the returned count when present.
5. Uses `0` when a schedule identifier is absent from the service response.
6. Returns the ordered values in a completed future.

The fallback makes the aggregate total deterministic for schedules with no associated machines or no returned map entry.

## Dependency Relationships

```mermaid
flowchart TD
    Registry["DGS DataLoader Registry"] --> OsLoader["osUpdateDeviceCountsDataLoader"]
    Registry --> ScheduleLoader["scriptScheduleDeviceCountDataLoader"]
    OsLoader -->|"countDevices(ids, scope)"| OsService["OsUpdateService"]
    ScheduleLoader -->|"getMachineCountsByScheduleIds(ids)"| ScheduleService["ScheduleScriptDeviceService"]
    OsLoader --> OsKey["OsUpdateDeviceCountsKey"]
    OsLoader --> OsValue["OsUpdateDeviceCounts"]
    OsLoader --> OsScope["OsUpdateDeviceScope"]
    ScheduleLoader --> ScheduleId["Schedule Identifier"]
    ScheduleLoader --> Count["Integer Machine Count"]
```

The implementation depends on the following framework and domain contracts:

| Dependency | Role |
|---|---|
| Netflix DGS `@DgsDataLoader` | Registers each loader for GraphQL field resolution. |
| `BatchLoader<K, V>` | Defines a batch operation from keys to values. |
| `OsUpdateService` | Calculates device counts for update identifiers within a device scope. |
| `ScheduleScriptDeviceService` | Calculates machine counts for script schedules. |
| `OsUpdateDeviceCountsKey` | Carries the update identifier and device scope. |
| `OsUpdateDeviceCounts` | Represents the OS update aggregate result, including the `NONE` fallback. |
| `OsUpdateDeviceScope` | Partitions OS update count requests by device population. |

## Request And Response Flow

```mermaid
sequenceDiagram
    participant Resolver as GraphQL Resolver
    participant Registry as DGS Registry
    participant Loader as Aggregate Loader
    participant Service as Domain Service

    Resolver->>Registry: Queue aggregate keys
    Registry->>Loader: Invoke one batch with queued keys
    Loader->>Loader: Group or preserve incoming identifiers
    Loader->>Service: Request aggregate counts
    Service-->>Loader: Return map of aggregate values
    Loader->>Loader: Apply defaults and restore input order
    Loader-->>Registry: Return completed CompletionStage
    Registry-->>Resolver: Resolve fields in key order
```

DataLoader consumers depend on the output list matching the input key list position-for-position. Both loaders explicitly restore that order rather than returning map iteration order.

## OS Update Count Processing

```mermaid
flowchart TD
    Start["Receive update keys"] --> Group["Group keys by device scope"]
    Group --> ScopeCall["Call countDevices once per scope"]
    ScopeCall --> Index["Index results by update identifier and scope"]
    Index --> Lookup["Look up each original key"]
    Lookup --> Missing{{"Count missing?"}}
    Missing -->|"Yes"| None["Use OsUpdateDeviceCounts.NONE"]
    Missing -->|"No"| Value["Use returned device counts"]
    None --> Ordered["Append in original key order"]
    Value --> Ordered
    Ordered --> Complete["Return completed future"]
```

The use of a composite lookup key prevents a result from one scope from being applied to an otherwise identical update identifier requested under another scope. The source code creates a `LinkedHashMap` during grouping, so scope processing follows the first-seen scope order; the final response order is governed by the original key list.

## Script Schedule Count Processing

```mermaid
flowchart TD
    Start["Receive schedule identifiers"] --> Batch["Call getMachineCountsByScheduleIds"]
    Batch --> Map["Receive schedule-to-count map"]
    Map --> Iterate["Iterate over original identifiers"]
    Iterate --> Present{{"Identifier in result map?"}}
    Present -->|"Yes"| Returned["Use returned integer"]
    Present -->|"No"| Zero["Use zero"]
    Returned --> Ordered["Append in original order"]
    Zero --> Ordered
    Ordered --> Complete["Return completed future"]
```

## Ordering And Default Semantics

### Ordering Guarantee

The DataLoader contract requires the returned list to align with the input keys. Both implementations satisfy this by mapping over the original input list after service aggregation:

- OS update requests are resolved through a composite update-and-scope lookup.
- Schedule requests are resolved through the schedule-to-count map.

This is important when the domain service returns a map, because map order is not the same as GraphQL request order.

### Missing OS Update Results

Missing OS update counts resolve to `OsUpdateDeviceCounts.NONE`. This provides a domain-level empty aggregate rather than a null list entry and keeps the result shape consistent for callers.

### Missing Schedule Results

Missing schedule counts resolve to integer `0`. A missing map entry therefore represents a schedule with no countable machines, or a service response that did not include that identifier.

## Asynchronous Boundary

Both loaders return `CompletableFuture.completedFuture(...)` after invoking their services. The service calls shown in the supplied implementation are therefore synchronous from the loader's perspective, but the `CompletionStage` return type satisfies the DGS DataLoader contract and leaves room for asynchronous service implementations later.

The current sequence is:

1. DGS invokes `load` with a batch.
2. The loader calls its domain service on the current execution path.
3. The loader constructs the ordered response.
4. The loader wraps the response in a completed future.

The completed future does not itself create a background task or parallelize calls.

## Configuration And Runtime Behavior

Only the OS update loader has an explicit activation condition:

| Property | Required value | Effect |
|---|---|---|
| `openframe.rmm.os-update.enabled` | `true` | Registers `osUpdateDeviceCountsDataLoader`. |

The script schedule loader has no conditional annotation in the supplied implementation and is registered whenever its containing Spring application context discovers the class.

## Error Behavior And Boundaries

The loaders do not catch service exceptions. If `OsUpdateService` or `ScheduleScriptDeviceService` throws while processing a batch, the `load` operation does not produce a successful completed future. Error translation, logging, and GraphQL presentation are therefore handled by the surrounding service and GraphQL infrastructure.

The loaders do provide explicit handling for absent aggregate entries:

- OS update: `OsUpdateDeviceCounts.NONE`.
- Script schedule: `0`.

They do not perform input validation, deduplication, authorization, persistence, or direct database access.

## Performance Characteristics

The main performance purpose of this module is to reduce repeated aggregate queries during GraphQL resolution:

- Multiple OS update keys sharing a scope are combined into one `countDevices` call per scope.
- Multiple schedule identifiers are passed to one `getMachineCountsByScheduleIds` call.
- Response reconstruction is linear in the number of input keys after service results are available.

The OS update implementation may issue more than one service call for a single DataLoader batch when multiple device scopes are present. This is intentional because each scope changes the meaning of the count query.

## Maintenance Considerations

When changing an aggregate loader, preserve these invariants:

1. The output list must have the same positional alignment as the input key list.
2. Scope must remain part of OS update count identity.
3. Missing OS update results must retain the `NONE` fallback unless the domain contract changes.
4. Missing schedule results must retain the zero fallback unless the API contract changes.
5. Batch grouping should not combine requests whose service semantics differ.
6. Exceptions should remain visible to the surrounding GraphQL error-handling boundary unless a deliberate error policy is introduced.
7. Any change to a DGS loader name must be coordinated with the field resolvers that request that name.

## Summary

Aggregate Loaders provide the GraphQL-facing batching boundary for derived device counts in the OpenFrame API. `OsUpdateDeviceCountsDataLoader` partitions requests by device scope and returns domain-specific empty counts when needed. `ScriptScheduleDeviceCountDataLoader` batches schedule identifiers and returns zero for missing entries. Together, they keep aggregate query efficiency, default handling, and response ordering in a small adapter layer while leaving counting behavior to the domain services.
