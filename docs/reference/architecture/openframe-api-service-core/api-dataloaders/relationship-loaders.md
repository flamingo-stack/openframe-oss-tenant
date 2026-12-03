# Relationship Loaders

The Relationship Loaders module contains the GraphQL DataLoader implementations that resolve collection-valued relationships in the OpenFrame API. The loaders are part of the `openframe-api-service-core` library supplied by OpenFrame OSS Library and run inside the repository's `openframe-api` service.

Each loader accepts a batch of parent identifiers, delegates the relationship lookup to a domain service, and returns the results asynchronously. This design consolidates repeated relationship queries made while resolving a GraphQL response and preserves the ordering expected by the DataLoader contract.

## Module Scope

The module contains five loaders:

| Loader | Registered Name | Parent Relationship | Result Type | Domain Service |
| --- | --- | --- | --- | --- |
| `KnowledgeBaseAttachmentDataLoader` | `knowledgeBaseAttachmentDataLoader` | Knowledge Base item to attachments | `List<KnowledgeBaseItemAttachment>` | `KnowledgeBaseAttachmentService` |
| `KnowledgeBaseTagDataLoader` | `knowledgeBaseTagDataLoader` | Knowledge Base item to tags | `List<Tag>` | `KnowledgeBaseTagService` |
| `ScriptTagDataLoader` | `scriptTagDataLoader` | Script to tags | `List<Tag>` | `ScriptTagService` |
| `TagDataLoader` | `tagDataLoader` | Machine to tags | `List<Tag>` | `TagService` |
| `ToolConnectionDataLoader` | `toolConnectionDataLoader` | Machine to tool connections | `List<ToolConnection>` | `ToolConnectionService` |

The implementations do not contain persistence queries, GraphQL schema definitions, or relationship business rules. Those responsibilities remain in the injected domain services and the surrounding API service components.

## Architectural Position

The loaders sit between GraphQL field resolution and relationship-oriented domain services. DGS discovers each loader through its `@DgsDataLoader` annotation, while Lombok's `@RequiredArgsConstructor` supplies constructor injection for the service dependency.

```mermaid
flowchart LR
    GraphQLResolver["GraphQL field resolver"] --> DgsRegistry["DGS DataLoader registry"]
    DgsRegistry --> RelationshipLoader["Relationship loader"]
    RelationshipLoader --> DomainService["Relationship domain service"]
    DomainService --> DataAccess["Underlying data access"]
    DataAccess --> DomainService
    DomainService --> RelationshipLoader
    RelationshipLoader --> DgsRegistry
    DgsRegistry --> GraphQLResolver
```

At runtime, the application assembles these classes from `com.openframe.oss:openframe-api-service-core`. The tenant repository consumes that library at version `7.0.11`; the source files are maintained in the OpenFrame OSS Library repository.

## Common Processing Model

All five classes implement `org.dataloader.BatchLoader`. The key properties of the shared processing model are:

1. DGS registers the class under a stable loader name.
2. GraphQL resolution supplies a list of parent identifiers.
3. The loader logs the batch only where logging is explicitly implemented.
4. `CompletableFuture.supplyAsync` invokes the domain service without blocking the caller while the service performs its lookup.
5. The service returns one relationship collection per input identifier.
6. The resulting `CompletionStage` is handed back to the DataLoader runtime.

```mermaid
sequenceDiagram
    participant Resolver as GraphQL resolver
    participant Loader as Relationship loader
    participant Service as Domain service
    participant Store as Data access
    Resolver->>Loader: Request relationship values for parent IDs
    Loader->>Service: Submit the complete ID batch
    Service->>Store: Fetch relationship assignments
    Store-->>Service: Return grouped relationship data
    Service-->>Loader: Return one collection per parent ID
    Loader-->>Resolver: Complete the asynchronous stage
```

The returned type is nested because each parent can have multiple related values. For example, `BatchLoader<String, List<Tag>>` receives a list of strings and completes with `List<List<Tag>>`: the outer list corresponds to the requested identifiers, and each inner list contains the related tags for one identifier.

## Knowledge Base Attachment Loading

`KnowledgeBaseAttachmentDataLoader` is registered as `knowledgeBaseAttachmentDataLoader` and implements `BatchLoader<String, List<KnowledgeBaseItemAttachment>>`.

Its `load` method:

- accepts Knowledge Base item identifiers;
- logs the number of items in the batch at debug level;
- invokes `KnowledgeBaseAttachmentService.getAttachmentsByArticleIds(itemIds)` asynchronously; and
- completes with the attachment collection for each item.

This loader keeps attachment retrieval out of individual Knowledge Base field resolvers. A response containing multiple Knowledge Base items can therefore submit their identifiers as one relationship lookup.

Source: [KnowledgeBaseAttachmentDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseAttachmentDataLoader.java)

## Knowledge Base Tag Loading

`KnowledgeBaseTagDataLoader` is registered as `knowledgeBaseTagDataLoader` and implements `BatchLoader<String, List<Tag>>`.

The loader delegates the complete identifier batch to `KnowledgeBaseTagService.getTagsByItemIds(itemIds)`. Its output is a list of tag collections aligned with the input Knowledge Base item identifiers. The class has no logging of its own, so operational diagnostics for the lookup are provided by the service or lower layers.

Source: [KnowledgeBaseTagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseTagDataLoader.java)

## Script Tag Loading

`ScriptTagDataLoader` is registered as `scriptTagDataLoader` and implements `BatchLoader<String, List<Tag>>`.

The loader delegates script identifiers to `ScriptTagService.getTagsByScriptIds(scriptIds)`. Its class documentation explicitly describes the purpose: batching `Script.tags` resolution so a list of scripts can use one tag-assignment lookup. The implementation mirrors the Knowledge Base tag loader while using the script-specific service and identifier terminology.

Source: [ScriptTagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptTagDataLoader.java)

## Machine Tag Loading

`TagDataLoader` is registered as `tagDataLoader` and implements `BatchLoader<String, List<Tag>>`.

The `load` method treats its identifiers as machine identifiers and invokes `TagService.getTagsForMachines(machineIds)`. The service result is returned asynchronously as the per-machine tag collections. This loader is distinct from the Knowledge Base and script tag loaders because tag assignments are resolved through the general machine-oriented `TagService` rather than an item-specific tag service.

Source: [TagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TagDataLoader.java)

## Tool Connection Loading

`ToolConnectionDataLoader` is registered as `toolConnectionDataLoader` and implements `BatchLoader<String, List<ToolConnection>>`.

The loader accepts machine identifiers and delegates to `ToolConnectionService.getToolConnectionsForMachines(machineIds)`. Each parent machine receives its own collection of `ToolConnection` documents. As with the other loaders, the service call is wrapped in `CompletableFuture.supplyAsync` and exposed as a `CompletionStage`.

Source: [ToolConnectionDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ToolConnectionDataLoader.java)

## Relationship Coverage

The five loaders cover two broad relationship groups:

```mermaid
flowchart TD
    KnowledgeBase["Knowledge Base item"] --> AttachmentLoader["Attachment loader"]
    KnowledgeBase --> KnowledgeTagLoader["Knowledge Base tag loader"]
    Script["Script"] --> ScriptTagLoader["Script tag loader"]
    Machine["Machine"] --> MachineTagLoader["Machine tag loader"]
    Machine --> ConnectionLoader["Tool connection loader"]
    AttachmentLoader --> Attachments["Knowledge Base item attachments"]
    KnowledgeTagLoader --> KnowledgeTags["Tags"]
    ScriptTagLoader --> ScriptTags["Tags"]
    MachineTagLoader --> MachineTags["Tags"]
    ConnectionLoader --> ToolConnections["Tool connections"]
```

The first group resolves relationships for content entities: Knowledge Base items and scripts. The second group resolves relationships for machines: tags and tool connections. Although several loaders return tags, separate loaders are appropriate because each relationship has a different parent type and service-level lookup method.

## Dependency Structure

The direct dependency structure is intentionally small. Every loader depends on DGS and the DataLoader API, a domain service, and the document type returned by that service.

```mermaid
flowchart LR
    Dgs["DGS @DgsDataLoader"] --> Loaders["Five relationship loaders"]
    Batch["org.dataloader.BatchLoader"] --> Loaders
    Loaders --> KnowledgeServices["Knowledge Base services"]
    Loaders --> ScriptServices["Script tag service"]
    Loaders --> MachineServices["Machine tag and connection services"]
    KnowledgeServices --> KnowledgeDocuments["Knowledge Base attachment and tag documents"]
    ScriptServices --> TagDocument["Tag documents"]
    MachineServices --> MachineDocuments["Tag and tool connection documents"]
```

The code uses constructor injection rather than creating services internally. This keeps the loaders focused on batching and makes service behavior, data access, and transaction concerns replaceable outside the loader classes.

## Ordering And Result Alignment

The DataLoader contract requires the completed values to align with the requested keys. If the input contains identifiers `A`, `B`, and `C`, the service result must represent the relationships for `A`, `B`, and `C` in that same positional order, including an empty collection where a parent has no relationships.

```text
Input keys:       [A, B, C]
Completed value:  [[A relationships], [B relationships], [C relationships]]
```

The loader classes do not reorder or transform the service response. Consequently, the corresponding domain service is responsible for returning correctly grouped and ordered collections.

## Asynchronous Execution

Each implementation uses `CompletableFuture.supplyAsync` to wrap the service call and returns a `CompletionStage`. This provides the asynchronous shape expected by `BatchLoader` while leaving relationship lookup details in the service layer.

The module does not define a custom executor in the supplied implementations. Changes to executor selection, timeout behavior, cancellation, retry policy, or error translation should therefore be evaluated at the surrounding service and application runtime layers rather than assumed to be features of these loader classes.

## Operational Considerations

- **Batch boundaries:** The effective batch size is determined by the GraphQL DataLoader lifecycle and request execution. The loaders accept all keys supplied by that lifecycle in one call.
- **Service behavior:** Query efficiency, filtering, authorization, and persistence behavior belong to the injected relationship services.
- **Empty relationships:** A service should return an empty inner list for a parent with no related records rather than changing the outer result shape.
- **Failure propagation:** Exceptions raised by a service call complete the asynchronous operation exceptionally unless handled by a surrounding layer.
- **Logging:** Only the attachment loader emits an explicit debug message in the supplied code. The other loaders rely on lower-level diagnostics.
- **Registration names:** The annotation names are runtime integration points. Renaming one requires corresponding changes wherever the DataLoader is referenced by GraphQL resolution code.

## Extension Guidelines

When adding a relationship loader, follow the established shape:

1. Choose a stable `@DgsDataLoader` name.
2. Implement `BatchLoader<ParentId, List<Relationship>>` for collection-valued relationships.
3. Inject the domain service with a required constructor dependency.
4. Pass the full identifier batch to a service method designed for batched lookup.
5. Return a `CompletionStage<List<List<Relationship>>>` with positional alignment.
6. Keep persistence and relationship policy in the service layer.
7. Add focused tests for batching, empty relationships, ordering, and service failures.

Avoid duplicating a generic loader across unrelated parent types. The existing loaders demonstrate that the service method and parent relationship determine the loader boundary, even when the returned document type is shared.

## Source And Ownership

The Relationship Loaders module is assembled from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core`, consumed by OpenFrame OSS Tenant at version `7.0.11`. The five source files are maintained in the library repository and execute as part of the tenant repository's `openframe-api` service.
