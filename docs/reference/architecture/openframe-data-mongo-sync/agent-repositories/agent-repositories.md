# Agent Repositories

## Overview

The Agent Repositories module provides MongoDB persistence access for agent log-key records. It is implemented by `AgentLogKeyRepository`, a Spring Data MongoDB repository supplied by the OpenFrame OSS Library and consumed by the OpenFrame tenant service through the `openframe-data-mongo-sync` artifact.

The repository exposes the standard CRUD operations inherited from `MongoRepository` and adds two agent-specific queries:

- Retrieve the newest stored agent log key by creation time.
- Determine whether at least one agent log key exists.

This module contains persistence abstractions only. It does not generate log keys, interpret agent messages, or manage the lifecycle of the associated agent records.

## Module Context

The Agent Repositories module belongs to the `openframe-data-mongo-sync` library module. The library is consumed by OpenFrame OSS Tenant at version `7.0.11` through the Maven artifact `com.openframe.oss:openframe-data-mongo-sync`.

The implementation is defined in the external OpenFrame OSS Library rather than in the tenant repository:

- [AgentLogKeyRepository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/agent/AgentLogKeyRepository.java)

## Architecture Overview

`AgentLogKeyRepository` is a Spring-managed repository interface. Spring Data MongoDB creates its runtime implementation from the interface declaration. The repository is parameterized with `AgentLogKey` as its document type and `String` as its identifier type.

```mermaid
flowchart LR
    Consumer["Agent-related service"] --> Repository["AgentLogKeyRepository"]
    Repository --> SpringData["Spring Data MongoDB"]
    SpringData --> Mongo["MongoDB"]
    Mongo --> AgentLogKey["AgentLogKey documents"]
```

### Responsibilities

| Component | Responsibility |
|---|---|
| `AgentLogKeyRepository` | Declares persistence operations for `AgentLogKey` documents. |
| `MongoRepository` | Supplies standard CRUD, paging, sorting, and repository infrastructure operations. |
| Spring Data MongoDB | Derives query implementations and translates repository calls into MongoDB operations. |
| MongoDB | Stores and retrieves `AgentLogKey` documents. |
| `AgentLogKey` | Represents the persisted agent log-key document; its definition is outside the supplied component set. |

## Repository Contract

### Repository Declaration

The repository is annotated with `@Repository`, making it discoverable as a Spring persistence component when repository scanning is enabled by the surrounding MongoDB configuration.

```java
@Repository
public interface AgentLogKeyRepository extends MongoRepository<AgentLogKey, String> {
    Optional<AgentLogKey> findFirstByOrderByCreatedAtDesc();

    @Query(value = "{}", exists = true)
    boolean existsAny();
}
```

The generic parameters establish the repository contract:

- `AgentLogKey` is the document entity handled by the repository.
- `String` is the type of the document identifier.

### Standard MongoRepository Operations

Because the interface extends `MongoRepository`, callers receive the standard Spring Data repository capabilities, including operations equivalent to:

- Save or update an `AgentLogKey` document.
- Find a document by identifier.
- Retrieve all documents.
- Delete one or more documents.
- Test existence by identifier.
- Count stored documents.
- Apply pageable and sortable queries where supported by the inherited contract.

The supplied component does not override these inherited operations or add custom write behavior.

## Custom Queries

### Find the Newest Log Key

`findFirstByOrderByCreatedAtDesc()` is a derived Spring Data query method. Its name expresses the following behavior:

1. Sort matching `AgentLogKey` documents by `createdAt` in descending order.
2. Select the first document in that ordering.
3. Return the result as `Optional<AgentLogKey>`.

The optional return type explicitly represents an empty repository: no matching document produces `Optional.empty()` rather than a null result.

```mermaid
flowchart TD
    Start["Request newest agent log key"] --> Sort["Sort by createdAt descending"]
    Sort --> Select["Select first document"]
    Select --> Found{{"Document found?"}}
    Found -->|"Yes"| ReturnDocument["Return Optional containing AgentLogKey"]
    Found -->|"No"| ReturnEmpty["Return Optional.empty()"]
```

The method depends on `createdAt` being populated consistently on persisted documents. The supplied repository does not define how that field is assigned, validated, or indexed.

### Check Whether Any Log Key Exists

`existsAny()` uses an explicit MongoDB query:

```java
@Query(value = "{}", exists = true)
boolean existsAny();
```

The `{}` query matches any document. With `exists = true`, Spring Data asks MongoDB to determine whether at least one matching document exists. The method returns:

- `true` when at least one `AgentLogKey` document is present.
- `false` when no `AgentLogKey` document is present.

This method is an existence check, not a count operation and not a retrieval operation. It does not expose the matching document or identify which record satisfied the query.

```mermaid
flowchart TD
    Check["Call existsAny()"] --> Query["Run empty MongoDB filter"]
    Query --> Match{{"At least one document?"}}
    Match -->|"Yes"| True["Return true"]
    Match -->|"No"| False["Return false"]
```

## Data Flow

The repository participates in two primary read paths: selecting the latest log key and checking whether initialization data exists.

```mermaid
sequenceDiagram
    participant Service as Agent Service
    participant Repo as AgentLogKeyRepository
    participant Spring as Spring Data MongoDB
    participant DB as MongoDB

    Service->>Repo: findFirstByOrderByCreatedAtDesc()
    Repo->>Spring: Derived sort and limit query
    Spring->>DB: Query AgentLogKey documents by createdAt descending
    DB-->>Spring: First matching document or no result
    Spring-->>Repo: Optional<AgentLogKey>
    Repo-->>Service: Latest key or empty result

    Service->>Repo: existsAny()
    Repo->>Spring: Execute explicit empty-filter existence query
    Spring->>DB: Check whether any AgentLogKey document exists
    DB-->>Spring: Boolean existence result
    Spring-->>Repo: Boolean
    Repo-->>Service: true or false
```

## Persistence Semantics

### Document Type

The repository persists `AgentLogKey` documents. The supplied code does not include the document class, so field mappings, collection naming, validation rules, and serialization details should be treated as responsibilities of the `AgentLogKey` model and MongoDB configuration rather than of this repository interface.

### Identifier Type

The repository uses `String` identifiers. Identifier generation, formatting, and assignment are not defined in the supplied component.

### Ordering Field

The newest-record query orders by `createdAt` descending. Correct results therefore depend on:

- `createdAt` being available on records that participate in the query.
- The field representing a comparable timestamp or sortable value.
- The application using a consistent time representation.

If multiple documents have identical `createdAt` values, the supplied method does not define a secondary ordering criterion.

### Empty-State Behavior

The module distinguishes two empty-state cases:

- `findFirstByOrderByCreatedAtDesc()` returns an empty `Optional` when no document is available.
- `existsAny()` returns `false` when no document is available.

Neither method throws an application-level not-found exception based on the supplied declaration.

## Runtime Integration

At runtime, Spring Data MongoDB supplies the concrete repository implementation. The surrounding application must provide the MongoDB infrastructure, including repository scanning and a configured `MongoTemplate` or equivalent Spring Data setup.

The repository itself does not define:

- MongoDB connection properties.
- Tenant isolation behavior.
- Transactions.
- Retry policies.
- Index creation.
- Log-key generation or rotation.
- Authorization rules for callers.

Those concerns are handled by the surrounding `openframe-data-mongo-sync` configuration and the consuming service layer.

## Operational Considerations

### Query Efficiency

`existsAny()` is intentionally narrower than counting all documents and is suitable for a presence check. The newest-record query requires ordering by `createdAt`; a production deployment should verify that the MongoDB indexing strategy supports the expected query volume.

### Consistency

The repository exposes ordinary Spring Data MongoDB operations. Read consistency, write concern, transaction boundaries, and retry behavior are determined by the configured MongoDB client and application infrastructure.

### Failure Handling

The interface does not declare custom exception translation or fallback behavior. MongoDB connectivity errors, mapping failures, and repository infrastructure failures are handled by Spring Data and the calling service according to the application's error-handling configuration.

## Testing Guidance

Tests for this module should verify the repository contract through representative `AgentLogKey` documents:

1. Saving a document makes it available through standard repository operations.
2. `findFirstByOrderByCreatedAtDesc()` returns the document with the greatest `createdAt` value.
3. The newest query returns an empty optional when the repository has no documents.
4. `existsAny()` returns `true` after a document is stored.
5. `existsAny()` returns `false` for an empty repository.
6. Documents with equal timestamps have no guaranteed relative order unless additional infrastructure imposes one.

## Summary

The Agent Repositories module is a focused persistence boundary for agent log-key documents. Its single repository, `AgentLogKeyRepository`, combines inherited MongoDB CRUD behavior with two targeted reads: selecting the most recently created log key and checking whether any log key exists. The implementation comes from the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, while the tenant application supplies the runtime MongoDB configuration and consuming services.
