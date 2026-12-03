# Audit Repositories

The Audit Repositories module provides the MongoDB persistence boundary for audit events in OpenFrame. Its only exposed component is `AuditEventRepository`, a Spring Data repository interface supplied by the OpenFrame OSS Library and consumed here through the `openframe-data-mongo-sync` artifact.

The module deliberately contains no custom query methods. It inherits the standard persistence operations provided by Spring Data MongoDB and uses the audit event identifier as a `String`.

## Module Scope

The Audit Repositories module is a focused repository adapter rather than a business-service module. It is responsible for declaring the persistence contract for `AuditEvent` documents; application services and event-processing components remain responsible for deciding when an audit event should be written, read, changed, or removed.

| Concern | Implementation |
| --- | --- |
| Repository type | `AuditEventRepository` |
| Persistence technology | Spring Data MongoDB |
| Domain type | `AuditEvent` |
| Identifier type | `String` |
| Custom methods | None declared |
| Spring registration | `@Repository` |
| Owning artifact | `com.openframe.oss:openframe-data-mongo-sync` |
| Consumed version | `7.0.11` |

The implementation is defined in the upstream OpenFrame OSS Library. See the [AuditEventRepository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/audit/AuditEventRepository.java) for the exact declaration.

## Architecture Overview

`AuditEventRepository` sits between OpenFrame application services and MongoDB. Spring Data supplies the concrete repository implementation at runtime from the interface declaration, so this module does not contain a manual adapter or database client implementation.

```mermaid
flowchart LR
    Application["OpenFrame application service"] --> Repository["AuditEventRepository"]
    Repository --> SpringData["Spring Data MongoDB"]
    SpringData --> MongoDB["MongoDB audit-event storage"]
    Repository -.-> Domain["AuditEvent document"]
```

### Dependency Relationships

The repository depends on two framework-level contracts:

1. `MongoRepository`, which supplies the standard repository API and MongoDB integration.
2. `AuditEvent`, which supplies the persisted domain-document type.

The `@Repository` stereotype makes the interface part of Spring's repository component model when component scanning and Spring Data repository configuration are enabled by the consuming application.

```mermaid
flowchart TD
    AuditRepository["AuditEventRepository"] --> MongoRepository["MongoRepository<AuditEvent, String>"]
    AuditRepository --> AuditEvent["AuditEvent"]
    AuditRepository --> RepositoryAnnotation["@Repository"]
    MongoRepository --> MongoDriver["Spring Data MongoDB infrastructure"]
    MongoDriver --> MongoDatabase["MongoDB"]
```

The source code shown for this module does not define the fields, collection mapping, indexes, validation rules, or lifecycle behavior of `AuditEvent`. Those details belong to the document model and the surrounding MongoDB configuration and should not be inferred from the repository interface alone.

## Repository Contract

The repository declaration is equivalent to the following contract:

```java
@Repository
public interface AuditEventRepository extends MongoRepository<AuditEvent, String> {
}
```

### Inherited Operations

Because the interface extends `MongoRepository<AuditEvent, String>`, callers receive the standard Spring Data repository operations for the `AuditEvent` type, including:

- Save and save-all operations.
- Lookup by identifier and existence checks.
- Retrieval of all audit events and count operations.
- Deletion by entity or identifier.
- Batch deletion and repository flushing operations exposed by the inherited API.

The exact query execution, ordering, pagination behavior, and database representation are controlled by Spring Data MongoDB and the `AuditEvent` mapping. No custom finder, projection, aggregation, or sort method is declared by this module.

## Data Flow

The normal persistence path is framework-mediated. A caller passes an `AuditEvent` to the repository contract, Spring Data maps the object to MongoDB, and MongoDB stores or returns the corresponding document. The repository does not transform the event or add module-specific validation in the declaration provided.

```mermaid
sequenceDiagram
    participant Service as Application service
    participant Repo as AuditEventRepository
    participant Data as Spring Data MongoDB
    participant Db as MongoDB
    Service->>Repo: Save or query AuditEvent
    Repo->>Data: Invoke inherited repository operation
    Data->>Db: Execute MongoDB operation
    Db-->>Data: Return document or operation result
    Data-->>Repo: Map result to AuditEvent or repository result
    Repo-->>Service: Return operation result
```

## Read And Write Scenarios

### Persisting an Audit Event

A service can use the inherited `save` operation to persist an event. Whether the operation inserts a new document or updates an existing document depends on the identifier and Spring Data's entity-state handling.

```mermaid
flowchart TD
    Start["Audit event is ready"] --> Save["Call inherited save operation"]
    Save --> Mapping["Map AuditEvent to MongoDB document"]
    Mapping --> Write["Write document to MongoDB"]
    Write --> Result["Return persisted entity"]
```

### Loading An Audit Event

A caller can use the inherited identifier lookup or other standard repository operations. The repository interface itself does not define a special not-found policy; callers should follow the return types and conventions of the selected Spring Data operation.

```mermaid
flowchart TD
    Request["Caller requests an audit event"] --> Lookup["Invoke inherited lookup operation"]
    Lookup --> Query["Spring Data builds MongoDB query"]
    Query --> Match{{"Matching document found?"}}
    Match -->|"Yes"| Map["Map document to AuditEvent"]
    Match -->|"No"| Empty["Return operation-specific empty result"]
    Map --> Return["Return result to caller"]
    Empty --> Return
```

## Runtime Integration

At application startup, Spring Data discovers the repository interface through repository configuration and creates a proxy backed by the MongoDB infrastructure. Callers depend on the interface, not on a concrete implementation. This keeps persistence concerns isolated from service logic and allows the consuming applications to configure the MongoDB connection separately.

```mermaid
flowchart TD
    Startup["Application startup"] --> Scan["Scan repository interfaces"]
    Scan --> Proxy["Create Spring Data repository proxy"]
    Proxy --> Inject["Inject AuditEventRepository into consumers"]
    Inject --> Operations["Execute inherited persistence operations"]
    Operations --> Mongo["Use configured MongoDB connection"]
```

This module does not itself specify:

- MongoDB connection properties.
- Database or collection names.
- Tenant-isolation rules.
- Audit-event field definitions.
- Custom indexes or query pipelines.
- Retry, transaction, or event-publication behavior.

Those concerns are supplied by the consuming application, the `AuditEvent` document mapping, and the broader `openframe-data-mongo-sync` infrastructure.

## Error And Consistency Boundaries

The repository is a thin Spring Data boundary. Database connectivity failures, mapping failures, duplicate-key conditions, and other persistence errors are surfaced through the exception behavior of Spring Data MongoDB and the configured MongoDB driver. No module-specific exception translation or retry policy is visible in the provided component.

Consistency and durability therefore depend on the MongoDB configuration and the operation selected by the caller. For example, a caller that needs a particular write concern, transaction boundary, or retry strategy must obtain it from the surrounding persistence configuration or service layer rather than from this empty repository declaration.

## Testing Considerations

Tests of consumers using this module should verify the behavior they own, such as:

- An audit-producing workflow invokes the repository with the expected event.
- A read workflow handles present and absent events correctly.
- Mapping and persistence failures are handled according to the service contract.
- MongoDB integration tests use the same document mapping and repository configuration as production.

The repository declaration contains no custom algorithm to unit test. The most valuable repository-level coverage is therefore Spring Data integration coverage that confirms the `AuditEvent` mapping and database configuration work with the inherited operations.

## Maintenance Notes

When changing this module, preserve the following boundaries:

- Keep persistence-specific behavior in the repository or persistence configuration, not in API or controller code.
- Add custom query methods only when a caller has a concrete query requirement that standard repository operations cannot express.
- Treat changes to the `AuditEvent` identifier or mapping as persistence compatibility changes.
- Validate tenant isolation, indexing, and retention implications before changing the document model or MongoDB configuration.
- Keep the repository interface aligned with the version of Spring Data MongoDB used by the consuming applications.

## Summary

Audit Repositories is a deliberately small persistence module. `AuditEventRepository` is a Spring-managed Spring Data MongoDB repository for `AuditEvent` documents keyed by `String`. Its behavior comes primarily from the inherited `MongoRepository` contract and the surrounding MongoDB configuration; the module itself adds no custom queries or business logic.
