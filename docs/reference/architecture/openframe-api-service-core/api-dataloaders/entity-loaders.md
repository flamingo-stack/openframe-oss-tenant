# Entity Loaders

The Entity Loaders module provides asynchronous, batched lookup components for GraphQL field resolution in OpenFrame API. It is implemented in the OpenFrame OSS Library and consumed by this repository's `openframe-api` service through the `com.openframe.oss:openframe-api-service-core` artifact.

The loaders prevent field resolvers from issuing one persistence request per parent object. Each loader accepts a batch of string identifiers, performs one service or repository lookup, reconstructs the response in the same order as the requested keys, and returns the result as a `CompletionStage`.

## Module Context

The module belongs to the API data-loader layer. Its six loaders resolve complete domain entities or API DTOs from identifiers carried by GraphQL objects:

| Loader | Registered Name | Key | Value | Lookup Boundary |
| --- | --- | --- | --- | --- |
| `InstalledAgentDataLoader` | `installedAgentDataLoader` | Machine ID | List of installed agents | `InstalledAgentService` |
| `KnowledgeBaseItemDataLoader` | `knowledgeBaseItemDataLoader` | Knowledge-base item ID | `KnowledgeBaseItem` | `KnowledgeBaseItemRepository` |
| `MachineDataLoader` | `machineDataLoader` | Machine ID | `Machine` | `MachineRepository` |
| `ScriptDataLoader` | `scriptDataLoader` | Script ID | `ScriptResponse` | `ScriptService` |
| `TicketDataLoader` | `ticketDataLoader` | Ticket ID | `Ticket` | `TicketRepository` |
| `UserDataLoader` | `userDataLoader` | User ID | `UserResponse` | `UserService` |

The classes use Netflix DGS's `@DgsDataLoader` annotation for registration and implement `org.dataloader.BatchLoader` for batch execution. Lombok's `@RequiredArgsConstructor` supplies constructor injection for each lookup dependency.

## Architecture Overview

Entity Loaders sit between GraphQL field resolvers and the service or repository layer. The API application receives the library implementation transitively from the pinned `com.openframe.oss:openframe-api-service-core` dependency at version `7.0.11`.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Resolver["GraphQL Field Resolver"]
    Resolver --> Registry["DGS DataLoader Registry"]
    Registry --> Loaders["Entity Loaders"]
    Loaders --> Services["Services and Repositories"]
    Services --> Storage["Tenant Data Stores"]
    Storage --> Services
    Services --> Loaders
    Loaders --> Registry
    Registry --> Resolver
    Resolver --> Client
```

### Runtime Ownership

- **OpenFrame OSS Library** owns the loader source files and the API service-core artifact.
- **OpenFrame OSS Tenant** runs the `openframe-api` application that assembles and exposes the API.
- **DGS and DataLoader** provide registration, batching, and asynchronous completion integration.
- **Service and repository abstractions** own authorization, tenant scoping, query construction, enrichment, and persistence details. The loaders deliberately delegate those concerns rather than reproducing them.

## Loader Responsibilities

### Installed Agent Lookup

`InstalledAgentDataLoader` is registered as `installedAgentDataLoader` and accepts machine IDs. It delegates the complete batch to `InstalledAgentService.getInstalledAgentsForMachines(machineIds)`. Because one machine can have multiple installed agents, its value type is `List<InstalledAgent>` and its batch result is consequently a list of lists.

This loader does not build an identifier map itself. The service result is returned directly inside a `CompletableFuture`, so the service is responsible for producing the batch-aligned collection expected by the DataLoader contract.

Source: [InstalledAgentDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/InstalledAgentDataLoader.java)

### Knowledge-Base Item Lookup

`KnowledgeBaseItemDataLoader` is registered as `knowledgeBaseItemDataLoader`. It resolves `KnowledgeBaseItem` objects by item ID and is used for polymorphic `AssignableTarget` resolution when the target type is `KNOWLEDGE_ARTICLE`.

The loader:

1. Removes null keys and deduplicates the remaining IDs in a set.
2. Returns an all-null, position-preserving list when no usable IDs remain.
3. Calls `KnowledgeBaseItemRepository.findByIdIn(...)` once for the unique IDs.
4. Builds a map keyed by `KnowledgeBaseItem.getId()`.
5. Reconstructs the output using the original key sequence.

An ID that is not returned by the repository becomes `null`, rather than causing the entire batch to fail.

Source: [KnowledgeBaseItemDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseItemDataLoader.java)

### Machine Lookup

`MachineDataLoader` is registered as `machineDataLoader` and resolves `Machine` documents by `machineId`. It is used for polymorphic `AssignableTarget` resolution when the target type is `DEVICE`.

The loader removes null IDs, deduplicates the remaining machine IDs, and calls `MachineRepository.findByMachineIdIn(...)`. It maps the returned machines by `Machine.getMachineId()` and then restores the original request order. Null keys and IDs with no matching document resolve to `null`.

Source: [MachineDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/MachineDataLoader.java)

### Script Lookup

`ScriptDataLoader` is registered as `scriptDataLoader` and resolves `ScriptResponse` objects by script ID. It supports the `Execution.scriptName` field resolver, allowing a history record to resolve the current display name at read time instead of storing a copied name on every history row.

The lookup is deliberately routed through `ScriptService.getScriptsByIds(...)` rather than directly through a repository. This preserves tenant scoping and allows the service to include soft-deleted scripts, which is required for historical execution records that still need to display the script name. Returned scripts are indexed by `ScriptResponse.getId()`, and unknown or null IDs resolve to `null` while preserving list alignment.

Source: [ScriptDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptDataLoader.java)

### Ticket Lookup

`TicketDataLoader` is registered as `ticketDataLoader` and resolves `Ticket` documents by ID. It supports polymorphic `AssignableTarget` resolution when the target type is `TICKET`.

The loader removes null IDs, deduplicates the remaining keys, and calls `TicketRepository.findAllById(...)` once. It maps results by `Ticket.getId()` and recreates the output in the original request order. Missing tickets and null keys are represented by null values.

Source: [TicketDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TicketDataLoader.java)

### User Lookup

`UserDataLoader` is registered as `userDataLoader` and resolves `UserResponse` objects by user ID. It supports the `KnowledgeBaseItem.author` field resolver.

The loader delegates to `UserService.getUsersByIds(...)`, keeping user retrieval and response enrichment in the service layer. The service can apply a registered `UserProcessor`, including SaaS-specific image-data enrichment. The loader then maps responses by `UserResponse.getId()` and restores the input order. Null and unknown IDs resolve to null.

Source: [UserDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/UserDataLoader.java)

## Common Batch Algorithm

Five loaders use the same identifier-to-result reconstruction pattern: knowledge-base items, machines, scripts, tickets, and users. The pattern separates query efficiency from GraphQL response semantics.

```mermaid
flowchart TD
    Input["Requested identifier list"] --> Filter["Discard null identifiers"]
    Filter --> Unique["Deduplicate usable identifiers"]
    Unique --> Empty{"Any identifiers?"}
    Empty -->|"No"| Nulls["Return null for each original position"]
    Empty -->|"Yes"| Query["Run one service or repository query"]
    Query --> Index["Index returned entities by identifier"]
    Index --> Restore["Walk the original identifier list"]
    Restore --> Missing["Map missing identifiers to null"]
    Missing --> Output["Return position-aligned batch result"]
    Nulls --> Output
```

This algorithm provides the following guarantees:

- **Batch efficiency:** repeated keys are queried once within the loader invocation.
- **Positional alignment:** results are emitted in the same order as the input keys.
- **Partial resolution:** a missing entity does not shift later results.
- **Null safety:** null keys do not reach repository or service queries.
- **Stable GraphQL behavior:** unresolved references become field-level null values where the schema permits them.

`InstalledAgentDataLoader` is the exception to the map-and-restore implementation: it delegates a list of machine IDs to a service that returns machine-aligned lists of installed agents.

## Asynchronous Execution Flow

Every loader wraps its blocking service or repository operation in `CompletableFuture.supplyAsync(...)`. The `BatchLoader` method therefore returns immediately with a `CompletionStage`, while the lookup runs asynchronously.

```mermaid
sequenceDiagram
    participant Resolver as GraphQL Resolver
    participant Dgs as DGS DataLoader
    participant Loader as Entity Loader
    participant Boundary as Service or Repository
    participant Store as Data Store
    Resolver->>Dgs: Queue entity identifier
    Dgs->>Loader: Invoke one batch
    Loader->>Loader: Filter nulls and prepare lookup
    Loader->>Boundary: Execute batched lookup asynchronously
    Boundary->>Store: Read entities
    Store-->>Boundary: Return matching entities
    Boundary-->>Loader: Return service or repository result
    Loader->>Loader: Restore request order
    Loader-->>Dgs: Complete CompletionStage
    Dgs-->>Resolver: Resolve GraphQL field values
```

The supplied code does not define a custom executor, timeout policy, retry policy, or error translation layer. Those behaviors remain governed by the application runtime and the delegated service or repository implementation.

## Integration Points

### GraphQL Resolution

The loaders are intended for field resolvers that encounter related entities while resolving a parent object. The registered names allow DGS/DataLoader integration to collect requests during one GraphQL execution and invoke the corresponding `BatchLoader` with a combined key list.

Known resolution scenarios are:

- `AssignableTarget` to a knowledge-base article through `knowledgeBaseItemDataLoader`.
- `AssignableTarget` to a device through `machineDataLoader`.
- `AssignableTarget` to a ticket through `ticketDataLoader`.
- `Execution.scriptName` through `scriptDataLoader`.
- `KnowledgeBaseItem.author` through `userDataLoader`.
- Installed agents associated with machines through `installedAgentDataLoader`.

### Service and Repository Boundaries

The choice of lookup dependency is intentional:

- Use a **service** when tenant scoping, soft-delete behavior, response transformation, or domain enrichment is required.
- Use a **repository** for direct document retrieval where the repository query already expresses the required lookup.
- Keep DataLoader classes focused on batching and response alignment rather than authorization or domain policy.

## Error and Missing-Data Semantics

The loaders explicitly handle missing data but do not catch exceptions from their delegated operations.

- A null input key produces a null output at the same position for the five map-based loaders.
- An identifier absent from the service or repository result produces a null output at that position.
- An all-null batch avoids a data-store call and returns an all-null result.
- A service or repository exception completes the `CompletionStage` exceptionally and is left for the GraphQL/application error pipeline to handle.
- The installed-agent loader delegates the batch result directly, so its service contract determines how machine IDs with no installed agents are represented.

## Performance Characteristics

The implementation is optimized for the common GraphQL N+1 problem:

- One loader invocation performs one delegated batch lookup instead of one lookup per parent object.
- Map-based loaders deduplicate keys before querying.
- Results are indexed in memory for linear-time reconstruction after the data-store call.
- Only the requested entity type is materialized by each lookup boundary.
- Asynchronous completion allows the GraphQL execution engine to compose the lookup with other field work.

The code does not specify cache scope or cache invalidation. Any per-request caching and dispatch scheduling are provided by the DGS/DataLoader runtime configuration.

## Maintenance Guidance

When adding or changing an entity loader:

1. Keep the `@DgsDataLoader` name stable unless every field resolver using it is updated.
2. Preserve input-to-output positional alignment.
3. Filter null identifiers before constructing repository or service queries.
4. Use a service boundary when tenant scoping, enrichment, or soft-delete semantics matter.
5. Return null for an unknown identifier unless the GraphQL contract requires a different behavior.
6. Keep blocking persistence work inside the asynchronous supplier used by the `BatchLoader` implementation.
7. Add or update resolver-level tests for null keys, missing entities, duplicate keys, and result ordering.
8. Avoid placing domain authorization or transformation logic in the loader when the delegated service already owns it.

## Source And Versioning

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core`, pinned by OpenFrame OSS Tenant at version `7.0.11`. The source files are maintained in the library repository; the tenant repository runs the resulting API service and provides its deployment configuration.
