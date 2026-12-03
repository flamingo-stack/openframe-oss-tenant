# Relationship Loaders

The Relationship Loaders module contains the GraphQL DataLoader implementations used to resolve collections related to primary API entities. It is part of the `openframe-api-service-core` library from OpenFrame OSS Library and runs with this repository's `openframe-api` service.

Each loader accepts a batch of entity identifiers, delegates the lookup to a domain service, and returns the related records grouped in the same batch order. This design reduces repeated relationship queries when a GraphQL response contains many parent entities.

## Module Scope

The module contains six DGS DataLoader components:

| Loader | Input Identifier | Related Records | Delegated Service | Service Method |
| --- | --- | --- | --- | --- |
| `InstalledAgentDataLoader` | Machine ID | Installed agents | `InstalledAgentService` | `getInstalledAgentsForMachines` |
| `KnowledgeBaseAttachmentDataLoader` | Knowledge Base item ID | Knowledge Base item attachments | `KnowledgeBaseAttachmentService` | `getAttachmentsByArticleIds` |
| `KnowledgeBaseTagDataLoader` | Knowledge Base item ID | Tags | `KnowledgeBaseTagService` | `getTagsByItemIds` |
| `ScriptTagDataLoader` | Script ID | Tags | `ScriptTagService` | `getTagsByScriptIds` |
| `TagDataLoader` | Machine ID | Tags | `TagService` | `getTagsForMachines` |
| `ToolConnectionDataLoader` | Machine ID | Tool connections | `ToolConnectionService` | `getToolConnectionsForMachines` |

The implementations are supplied by the `com.openframe.oss:openframe-api-service-core` artifact, pinned by this repository at version `7.0.11`.

## Architectural Role

Relationship Loaders sit between GraphQL field resolution and the service layer. DGS discovers each class through its `@DgsDataLoader` annotation, while constructor injection supplies the corresponding service dependency through Lombok's `@RequiredArgsConstructor`.

```mermaid
flowchart LR
    GraphQL["GraphQL Relationship Field"] --> DGS["DGS DataLoader Registry"]
    DGS --> Loader["Relationship Loader"]
    Loader --> Service["Domain Service"]
    Service --> Data["Relationship Data Store"]
    Data --> Service
    Service --> Loader
    Loader --> DGS
    DGS --> GraphQL
```

The loaders do not contain persistence queries, relationship filtering rules, or GraphQL schema definitions. Those concerns remain in the injected service implementations and the surrounding API modules.

## Loader Inventory

### Installed Agent Data Loader

`InstalledAgentDataLoader` is registered as `installedAgentDataLoader` and implements `BatchLoader<String, List<InstalledAgent>>`.

Its `load` method accepts machine IDs and delegates to `InstalledAgentService.getInstalledAgentsForMachines`. The result is exposed as a completion stage containing one installed-agent list for each requested machine.

Source: [InstalledAgentDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/InstalledAgentDataLoader.java)

### Knowledge Base Attachment Data Loader

`KnowledgeBaseAttachmentDataLoader` is registered as `knowledgeBaseAttachmentDataLoader` and implements `BatchLoader<String, List<KnowledgeBaseItemAttachment>>`.

It receives Knowledge Base item IDs and calls `KnowledgeBaseAttachmentService.getAttachmentsByArticleIds`. The loader also emits a debug message containing the number of Knowledge Base items in the batch before starting the delegated lookup.

Source: [KnowledgeBaseAttachmentDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseAttachmentDataLoader.java)

### Knowledge Base Tag Data Loader

`KnowledgeBaseTagDataLoader` is registered as `knowledgeBaseTagDataLoader` and implements `BatchLoader<String, List<Tag>>`.

It receives Knowledge Base item IDs and calls `KnowledgeBaseTagService.getTagsByItemIds`. This loader resolves the tags relationship for multiple Knowledge Base items in one service invocation.

Source: [KnowledgeBaseTagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/KnowledgeBaseTagDataLoader.java)

### Script Tag Data Loader

`ScriptTagDataLoader` is registered as `scriptTagDataLoader` and implements `BatchLoader<String, List<Tag>>`.

It receives script IDs and calls `ScriptTagService.getTagsByScriptIds`. Its class documentation explicitly identifies the loader as the batching mechanism for resolving `Script.tags`, allowing a collection of scripts to use one tag-assignment lookup rather than one lookup per script.

Source: [ScriptTagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ScriptTagDataLoader.java)

### Tag Data Loader

`TagDataLoader` is registered as `tagDataLoader` and implements `BatchLoader<String, List<Tag>>`.

It receives machine IDs and calls `TagService.getTagsForMachines`, returning the tags associated with each machine in the requested batch.

Source: [TagDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/TagDataLoader.java)

### Tool Connection Data Loader

`ToolConnectionDataLoader` is registered as `toolConnectionDataLoader` and implements `BatchLoader<String, List<ToolConnection>>`.

It receives machine IDs and calls `ToolConnectionService.getToolConnectionsForMachines`, resolving the tool connections related to each machine.

Source: [ToolConnectionDataLoader.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dataloader/ToolConnectionDataLoader.java)

## Common Execution Pattern

All six loaders follow the same control flow:

1. DGS collects relationship requests generated while resolving a GraphQL selection.
2. The DataLoader registry supplies the identifiers as a list to the matching loader.
3. The loader invokes its service method inside `CompletableFuture.supplyAsync`.
4. The service performs the domain-specific relationship lookup.
5. The completion stage returns a list of related-record lists to the GraphQL execution pipeline.

```mermaid
sequenceDiagram
    participant Query as GraphQL Query
    participant Registry as DGS Registry
    participant Loader as Relationship Loader
    participant Service as Domain Service
    Query->>Registry: Request related field for parent records
    Registry->>Loader: Provide batched identifiers
    Loader->>Service: Invoke one relationship lookup
    Service-->>Loader: Return grouped related records
    Loader-->>Registry: Complete CompletionStage
    Registry-->>Query: Resolve relationship field values
```

The generic type shape makes the grouping explicit. For example, `BatchLoader<String, List<Tag>>` receives `List<String>` and completes with `List<List<Tag>>`: each outer result corresponds to one input identifier, and each inner list contains the related tags for that identifier.

## Relationship Map

The six loaders cover relationships for machines, Knowledge Base items, and scripts.

```mermaid
flowchart TD
    Machine["Machine"] --> InstalledAgents["Installed Agents"]
    Machine --> MachineTags["Tags"]
    Machine --> ToolConnections["Tool Connections"]
    KnowledgeBaseItem["Knowledge Base Item"] --> Attachments["Attachments"]
    KnowledgeBaseItem --> KnowledgeBaseTags["Tags"]
    Script["Script"] --> ScriptTags["Tags"]
    InstalledAgents -.-> InstalledLoader["Installed Agent Data Loader"]
    MachineTags -.-> TagLoader["Tag Data Loader"]
    ToolConnections -.-> ToolLoader["Tool Connection Data Loader"]
    Attachments -.-> AttachmentLoader["Knowledge Base Attachment Data Loader"]
    KnowledgeBaseTags -.-> KnowledgeBaseTagLoader["Knowledge Base Tag Data Loader"]
    ScriptTags -.-> ScriptTagLoader["Script Tag Data Loader"]
```

## Batching And Asynchronous Completion

The module addresses the repeated relationship lookup pattern commonly produced by nested GraphQL fields. Instead of requiring each parent object to independently load its related records, DGS can collect identifiers and invoke the corresponding loader with a batch.

Each implementation returns a `CompletionStage`, allowing GraphQL execution to continue asynchronously while the service operation runs. The lookup is wrapped with `CompletableFuture.supplyAsync`, and the loader returns the future immediately to the DataLoader framework.

The loaders return grouped results rather than flattening all related records. Consumers therefore retain the association between each requested parent identifier and its related records. Empty relationships can be represented by an empty inner list without changing the result shape.

## Dependency Injection And Registration

The registration and dependency model is consistent across the module:

- `@DgsDataLoader(name = "...")` publishes the loader under a stable registry name.
- `@RequiredArgsConstructor` generates a constructor for the required service dependency.
- `BatchLoader` defines the batch input and grouped output contract.
- `CompletableFuture` and `CompletionStage` provide asynchronous completion.
- `@Slf4j` is used only by `KnowledgeBaseAttachmentDataLoader` for batch-size debug logging.

```mermaid
flowchart LR
    Annotation["DGS Loader Annotation"] --> Registration["DataLoader Registration"]
    Constructor["Required Service Constructor"] --> Instance["Loader Instance"]
    Registration --> Instance
    BatchContract["BatchLoader Contract"] --> Instance
    Instance --> Execution["Asynchronous Batch Execution"]
```

## Operational Considerations

### Batch Alignment

The service methods are responsible for returning grouped results corresponding to the identifier order supplied by the loader. Maintaining this alignment is essential because the DataLoader framework associates each result position with the matching input position.

### Service Ownership

Relationship Loaders should remain thin adapters. Changes to persistence, authorization, relationship filtering, or domain rules belong in the corresponding service layer rather than in the DataLoader classes.

### Observability

Only the Knowledge Base attachment loader currently logs batch size at debug level. The other loaders do not add logging around the delegated operation, so service-level instrumentation is the appropriate place to observe query duration and lookup failures.

### Failure Propagation

Because the service call is executed inside the future supplier, an exception raised by the service completes the returned future exceptionally. The surrounding GraphQL and DGS execution layers are responsible for translating that failure according to the API's error-handling configuration.

## Extension Guidance

A new relationship loader should follow the established pattern:

1. Identify the parent entity identifier and related record type.
2. Add a service method that accepts a batch of parent identifiers and returns grouped related records.
3. Implement `BatchLoader<String, List<RelatedType>>`.
4. Register the class with a unique `@DgsDataLoader` name.
5. Delegate through `CompletableFuture.supplyAsync` and return the resulting `CompletionStage`.
6. Preserve input-to-output ordering and the nested list result shape.
7. Add focused tests at the service and GraphQL integration layers for populated and empty relationships.

This approach keeps GraphQL relationship resolution consistent across machine, Knowledge Base, and script entities while allowing each service to own the underlying domain behavior.

## Source And Ownership

The documented classes are library components from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), consumed by the OpenFrame OSS Tenant repository through the `openframe-api-service-core` artifact. The source files are pinned to commit `7a569d782b661df3a80986fb78063b66ec1c244b` in the links above.
