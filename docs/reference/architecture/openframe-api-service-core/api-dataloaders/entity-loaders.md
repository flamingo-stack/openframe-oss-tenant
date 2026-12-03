# Entity Loaders

## Overview

The Entity Loaders module provides batched GraphQL lookups for entity objects referenced by other API objects. It is implemented in the OpenFrame OSS Library and supplied to the OpenFrame OSS Tenant API service through the `openframe-api-service-core` artifact.

The module contains five Netflix DGS DataLoader implementations:

- `MachineDataLoader` resolves machines by `machineId`.
- `TicketDataLoader` resolves tickets by document ID.
- `KnowledgeBaseItemDataLoader` resolves knowledge-base items by ID.
- `ScriptDataLoader` resolves script response objects by ID.
- `UserDataLoader` resolves user response objects by ID.

Each loader implements `BatchLoader<String, T>`, removes null keys before querying its backing service or repository, performs the lookup asynchronously, reconstructs results in the same order as the incoming key list, and returns `null` for null or unknown keys.

## Module Context

The Entity Loaders module is part of the API Datafetching layer in `openframe-api-service-core`. Its primary purpose is to prevent repeated per-object lookups when GraphQL fields reference related entities. DGS discovers each loader through its `@DgsDataLoader` annotation and associates it with a stable loader name.

The implementation code is owned by the OpenFrame OSS Library at version `7.0.11`, which this tenant service consumes at runtime. The source files are linked in the component reference section below.

## Architecture Overview

```mermaid
flowchart LR
    GraphQL["GraphQL field resolver"] --> DGS["Netflix DGS DataLoader registry"]
    DGS --> Entity["Entity Loaders"]
    Entity --> Machine["MachineDataLoader"]
    Entity --> Ticket["TicketDataLoader"]
    Entity --> Article["KnowledgeBaseItemDataLoader"]
    Entity --> Script["ScriptDataLoader"]
    Entity --> User["UserDataLoader"]
    Machine --> MachineRepo["MachineRepository"]
    Ticket --> TicketRepo["TicketRepository"]
    Article --> ArticleRepo["KnowledgeBaseItemRepository"]
    Script --> ScriptService["ScriptService"]
    User --> UserService["UserService"]
```

The loaders deliberately use different access layers:

- Machine, ticket, and knowledge-base lookups use repository abstractions.
- Script and user lookups use service abstractions so domain behavior is retained during resolution.

## Loader Inventory

| Loader | DGS name | Result type | Key | Backing component | Documented consumer context |
| --- | --- | --- | --- | --- | --- |
| `MachineDataLoader` | `machineDataLoader` | `Machine` | `machineId` | `MachineRepository` | `AssignableTarget` device resolution |
| `TicketDataLoader` | `ticketDataLoader` | `Ticket` | ticket ID | `TicketRepository` | `AssignableTarget` ticket resolution |
| `KnowledgeBaseItemDataLoader` | `knowledgeBaseItemDataLoader` | `KnowledgeBaseItem` | item ID | `KnowledgeBaseItemRepository` | `AssignableTarget` knowledge-article resolution |
| `ScriptDataLoader` | `scriptDataLoader` | `ScriptResponse` | script ID | `ScriptService` | `Execution.scriptName` resolution |
| `UserDataLoader` | `userDataLoader` | `UserResponse` | user ID | `UserService` | `KnowledgeBaseItem.author` resolution |

## Common Batch-Loading Contract

All five implementations follow the same processing pattern:

1. DGS supplies a list of keys collected during one GraphQL execution.
2. The loader filters out null keys and converts the remaining keys to a set.
3. An empty non-null key set produces a result list containing one null value per input key.
4. The backing repository or service performs one multi-key lookup.
5. Returned entities are indexed by their identifier in a map.
6. The loader maps the original input list back to that map.
7. The result list preserves input order and positional alignment.
8. A null input key or an identifier not returned by the backing component produces a null result.

This alignment is required by the DataLoader contract: the result at position `n` corresponds to the key at position `n`, even when the data source returns records in another order or omits a requested record.

## Request and Result Flow

```mermaid
sequenceDiagram
    participant Resolver as GraphQL field resolver
    participant Registry as DGS registry
    participant Loader as Entity loader
    participant Source as Repository or service

    Resolver->>Registry: Request entity by key
    Registry->>Loader: Accumulate keys for the batch
    Loader->>Loader: Remove null keys and deduplicate query keys
    Loader->>Source: Perform one multi-key lookup
    Source-->>Loader: Return matching entities
    Loader->>Loader: Index entities by identifier
    Loader-->>Registry: Return results in original key order
    Registry-->>Resolver: Resolve field values
```

## MachineDataLoader

`MachineDataLoader` is registered as `machineDataLoader` and returns `Machine` objects. It is intended for polymorphic `AssignableTarget` resolution when the target type is `DEVICE`.

### Lookup Behavior

- Input keys are machine identifiers.
- Non-null identifiers are queried with `MachineRepository.findByMachineIdIn`.
- Returned machines are indexed with `Machine.getMachineId()`.
- The original key list determines result ordering.
- Null and missing identifiers resolve to `null`.

The loader uses the machine identifier rather than the persistence document ID because the documented target-resolution contract is based on `machineId`.

### Component Interaction

```mermaid
flowchart TD
    Target["AssignableTarget with DEVICE type"] --> Loader["machineDataLoader"]
    Loader --> Keys["Non-null machineId set"]
    Keys --> Repository["MachineRepository.findByMachineIdIn"]
    Repository --> Machines["Machine records"]
    Machines --> Mapping["Map by Machine.getMachineId"]
    Mapping --> Results["Ordered Machine results"]
```

## TicketDataLoader

`TicketDataLoader` is registered as `ticketDataLoader` and returns `Ticket` objects for polymorphic `AssignableTarget` resolution when the target type is `TICKET`.

### Lookup Behavior

- Input keys are ticket document IDs.
- Non-null IDs are queried with `TicketRepository.findAllById`.
- Returned tickets are indexed with `Ticket.getId()`.
- Result ordering follows the incoming key list.
- Null and unknown IDs resolve to `null`.

## KnowledgeBaseItemDataLoader

`KnowledgeBaseItemDataLoader` is registered as `knowledgeBaseItemDataLoader` and returns `KnowledgeBaseItem` objects. It supports polymorphic `AssignableTarget` resolution when the target type is `KNOWLEDGE_ARTICLE`.

### Lookup Behavior

- Input keys are knowledge-base item IDs.
- Non-null IDs are converted to a list and passed to `KnowledgeBaseItemRepository.findByIdIn`.
- Returned items are indexed with `KnowledgeBaseItem.getId()`.
- Result ordering and missing-key behavior follow the common batch contract.

The loader is an entity lookup boundary only. Author enrichment is delegated to `UserDataLoader` when a knowledge-base item author field is resolved.

## ScriptDataLoader

`ScriptDataLoader` is registered as `scriptDataLoader` and returns `ScriptResponse` objects. It is used by the `Execution.scriptName` field resolver to obtain a script display name at read time instead of copying that name onto every history row.

### Lookup Behavior

- Input keys are script IDs.
- Non-null IDs are passed to `ScriptService.getScriptsByIds`.
- Returned responses are indexed with `ScriptResponse.getId()`.
- Results preserve the input order.
- Unknown IDs resolve to `null`.

The service boundary is significant. The loader intentionally uses `ScriptService` rather than accessing a repository directly because the service applies tenant scoping and includes soft-deleted scripts. This allows historical execution records to continue resolving the name of a script that has since been deleted.

## UserDataLoader

`UserDataLoader` is registered as `userDataLoader` and returns `UserResponse` objects. It supports the `KnowledgeBaseItem.author` field resolver.

### Lookup Behavior

- Input keys are user IDs.
- Non-null IDs are passed to `UserService.getUsersByIds`.
- Returned responses are indexed with `UserResponse.getId()`.
- Results preserve the incoming key order.
- Null and unknown IDs resolve to `null`.

The service boundary also preserves user enrichment behavior. The implementation documentation specifically calls out that a registered `UserProcessor`, such as a SaaS implementation, can enrich each response with image data before the loader returns it.

## Asynchronous Execution

Each `load` method returns a `CompletionStage<List<T>>` backed by `CompletableFuture.supplyAsync`. The repository or service call, map construction, and positional reconstruction execute within the asynchronous supplier.

```mermaid
flowchart TD
    Start["load(key list)"] --> Async["CompletableFuture.supplyAsync"]
    Async --> Filter["Filter null keys"]
    Filter --> Empty{{"Any non-null keys?"}}
    Empty -->|"No"| Nulls["Return one null per input key"]
    Empty -->|"Yes"| Query["Run multi-key repository or service lookup"]
    Query --> Index["Index returned entities by ID"]
    Index --> Align["Rebuild original key order"]
    Nulls --> Complete["Complete CompletionStage"]
    Align --> Complete
```

The supplied implementations do not define a custom executor, timeout, retry policy, or exception translation policy. Failures raised by a backing repository or service therefore remain part of the returned asynchronous computation and are handled by the surrounding GraphQL execution infrastructure.

## Null, Missing, and Duplicate Keys

### Null Keys

Null keys are excluded from the backing query. If every key is null, the loader avoids a data-source call and returns a same-sized list of nulls. If null keys are mixed with valid keys, null positions remain null in the reconstructed result.

### Missing Entities

The data source may return fewer records than requested. Map lookup naturally turns an absent record into `null`, while preserving the position of every requested key.

### Duplicate Keys

The non-null query set removes duplicate keys for the backing lookup. The final mapping still iterates over the original list, so duplicate input keys produce duplicate result positions referencing the same mapped entity.

## Dependency Boundaries

```mermaid
flowchart TB
    subgraph api["API service core"]
        Loaders["Entity Loaders"]
        DGS["Netflix DGS integration"]
    end
    subgraph domain["Domain access boundaries"]
        Repositories["Machine, ticket, and knowledge-base repositories"]
        Services["Script and user services"]
    end
    subgraph data["Resolved entities"]
        Entities["Machine, Ticket, KnowledgeBaseItem, ScriptResponse, UserResponse"]
    end
    DGS --> Loaders
    Loaders --> Repositories
    Loaders --> Services
    Repositories --> Entities
    Services --> Entities
```

The module does not own persistence models, repository implementations, service implementations, GraphQL schemas, or target polymorphism. Those concerns remain in their respective API, domain, and data modules. The loaders compose those boundaries into GraphQL-friendly batch operations.

## Operational and Maintenance Considerations

- Keep each DGS loader name stable unless all corresponding field-resolver registrations are changed together.
- Preserve positional alignment when changing lookup logic; returning data in repository order would violate the DataLoader contract.
- Preserve null-key handling so mixed or empty batches do not issue invalid data-source queries.
- Use service access for lookups that require tenant scoping, soft-delete visibility, or response enrichment.
- Ensure the map key matches the key supplied by the GraphQL resolver: machine loaders use `machineId`, while the other loaders use entity IDs.
- Consider identifier uniqueness when modifying repository queries or map construction because `Collectors.toMap` expects one value per identifier.
- Keep asynchronous failure behavior explicit when adding retries, timeouts, or exception translation; none is defined by the current loaders.

## Component References

The five implementations are provided by the OpenFrame OSS Library and are executed by this repository's OpenFrame API service:

- [MachineDataLoader source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/MachineDataLoader.java)
- [TicketDataLoader source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TicketDataLoader.java)
- [KnowledgeBaseItemDataLoader source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseItemDataLoader.java)
- [ScriptDataLoader source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptDataLoader.java)
- [UserDataLoader source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/UserDataLoader.java)

## Summary

Entity Loaders form the batching and ordering boundary between GraphQL field resolution and OpenFrame domain access. They reduce repeated lookups, preserve GraphQL request order, safely represent null or missing entities, and retain important service-level behavior for tenant-scoped, soft-deleted, and enriched responses.