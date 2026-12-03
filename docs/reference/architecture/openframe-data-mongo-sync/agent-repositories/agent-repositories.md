# Agent Repositories

## Overview

The Agent Repositories module provides MongoDB persistence access for agent-related data in OpenFrame. Its currently documented component is `AgentLogKeyRepository`, a Spring Data MongoDB repository for the `AgentLogKey` document.

The repository is implemented in the upstream OpenFrame OSS Library and consumed by this tenant through the `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11`. The module is therefore a persistence boundary rather than a standalone service: it supplies typed data access to higher-level services that need to read or write agent log-key state.

Source implementation: [AgentLogKeyRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/agent/AgentLogKeyRepository.java).

## Responsibilities

The Agent Repositories module has a small, focused responsibility set:

- Expose Spring Data MongoDB persistence operations for `AgentLogKey` documents.
- Support standard document lifecycle operations through `MongoRepository`.
- Retrieve the newest log-key document by descending `createdAt` order.
- Determine whether at least one agent log-key document exists without loading a document.
- Allow Spring component scanning to discover the repository through the `@Repository` annotation.

The module does not define agent registration, authentication, log shipping, key generation, or rotation policy. Those concerns belong to the services and client components that call the repository.

## Architecture Overview

`AgentLogKeyRepository` sits between application services and MongoDB. Spring Data supplies the implementation at runtime from the repository interface and its method signatures.

```mermaid
flowchart LR
    Service["Agent-Related Service"] --> Repository["AgentLogKeyRepository"]
    Repository --> SpringData["Spring Data MongoDB"]
    SpringData --> MongoDB["MongoDB AgentLogKey Documents"]
    Repository -.-> Document["AgentLogKey Document"]
```

The repository belongs to the synchronous MongoDB data-access layer. Its interface is intentionally free of database-driver code, session management, and query execution logic. These implementation details are delegated to Spring Data MongoDB.

## Components

### Agent Log Key Repository

`AgentLogKeyRepository` is declared in the `com.openframe.data.repository.agent` package:

```java
@Repository
public interface AgentLogKeyRepository extends MongoRepository<AgentLogKey, String> {

    Optional<AgentLogKey> findFirstByOrderByCreatedAtDesc();

    @Query(value = "{}", exists = true)
    boolean existsAny();
}
```

Its type parameters establish the persistence contract:

| Type Parameter | Meaning |
| --- | --- |
| `AgentLogKey` | The MongoDB document type managed by the repository. |
| `String` | The document identifier type used by inherited repository operations. |

The `@Repository` annotation makes the interface a repository component for Spring discovery and allows the framework to translate persistence exceptions into Spring's data-access exception hierarchy.

## Repository Operations

### Standard MongoDB Repository Operations

By extending `MongoRepository<AgentLogKey, String>`, the repository inherits the standard Spring Data CRUD and collection operations for `AgentLogKey`. The available contract includes operations such as saving, finding by identifier, deleting, counting, checking identifier existence, and retrieving collections of documents.

The interface does not override those operations. Consequently, their behavior is provided by the Spring Data MongoDB repository infrastructure configured by the host application.

### Find The Newest Log Key

`findFirstByOrderByCreatedAtDesc()` is a derived query method with the following semantics:

1. Sort matching `AgentLogKey` documents by `createdAt` in descending order.
2. Select the first document in that order.
3. Return the result as `Optional<AgentLogKey>`.

Because the method has no predicate, it considers the complete `AgentLogKey` collection. An empty collection produces `Optional.empty()` rather than `null`.

```mermaid
flowchart TD
    Request["Service Requests Current Log Key"] --> Sort["Sort AgentLogKey Documents By createdAt Descending"]
    Sort --> Select["Select First Document"]
    Select --> Present["Return Optional With AgentLogKey"]
    Select --> Empty["Return Optional.empty When No Document Exists"]
```

The method expresses recency through the persisted `createdAt` field. The repository does not itself define how timestamps are assigned or how ties are resolved when multiple documents have the same timestamp.

### Check Whether Any Log Key Exists

`existsAny()` uses an explicit MongoDB query:

```java
@Query(value = "{}", exists = true)
boolean existsAny();
```

The empty query document matches all documents, while `exists = true` instructs Spring Data to perform an existence check rather than return matching document data. The result is:

- `true` when at least one `AgentLogKey` document exists.
- `false` when the collection contains no matching document.

This operation is appropriate for readiness checks, initialization decisions, or guarding code paths that require a previously persisted log key. It should not be treated as proof that a particular key is valid, current, or associated with a particular agent.

## Data Flow

The normal read path for the latest log key is a short synchronous flow:

```mermaid
sequenceDiagram
    participant Service as Agent Service
    participant Repo as AgentLogKeyRepository
    participant Spring as Spring Data MongoDB
    participant Store as MongoDB
    Service->>Repo: findFirstByOrderByCreatedAtDesc()
    Repo->>Spring: Execute derived query
    Spring->>Store: Sort by createdAt descending and limit to first
    Store-->>Spring: Optional matching document
    Spring-->>Repo: Optional<AgentLogKey>
    Repo-->>Service: Latest log key or empty result
```

The existence path avoids materializing a complete document:

```mermaid
sequenceDiagram
    participant Service as Agent Service
    participant Repo as AgentLogKeyRepository
    participant Spring as Spring Data MongoDB
    participant Store as MongoDB
    Service->>Repo: existsAny()
    Repo->>Spring: Execute explicit existence query
    Spring->>Store: Check for any matching document
    Store-->>Spring: Boolean existence result
    Spring-->>Repo: true or false
    Repo-->>Service: Existence result
```

## Integration With The Tenant

The OpenFrame OSS Tenant uses the upstream MongoDB synchronization artifact as part of its service runtime. The Agent Repositories module contributes persistence capabilities to the broader agent lifecycle, which includes concepts such as agent registration, client authentication, log handling, and message publishing.

The repository itself does not establish a network endpoint. It is normally reached indirectly through an application service, controller, scheduled job, or message handler that has the repository injected by Spring. The calling component determines when a log key is created, read, replaced, or used.

A typical integration boundary is:

```mermaid
flowchart TD
    AgentEvent["Agent Lifecycle Or Log Event"] --> ApplicationService["Application Service"]
    ApplicationService --> Existence["Check Whether A Log Key Exists"]
    ApplicationService --> Latest["Load Latest Log Key"]
    ApplicationService --> Persist["Save Or Update AgentLogKey"]
    Existence --> AgentRepository["AgentLogKeyRepository"]
    Latest --> AgentRepository
    Persist --> AgentRepository
    AgentRepository --> MongoStore["MongoDB"]
```

The surrounding service layer should own business decisions such as whether a missing key triggers initialization, whether an existing key may be rotated, and how failures are reported to the agent or operator.

## Query And Persistence Semantics

### Query Derivation

The latest-key method follows Spring Data's method-name query derivation. The method name encodes both the sort field and direction:

- `findFirst` limits the result to one document.
- `By` begins the query portion; no predicate follows it, so all documents are candidates.
- `OrderByCreatedAtDesc` sorts by `createdAt` descending.

Changing the persisted field name or its mapping would affect this derived query and should be accompanied by repository tests and migration analysis.

### Explicit Existence Query

The existence method uses an explicit `@Query` annotation instead of a derived method name. The query value `{}` intentionally has no filtering criteria. The `exists = true` attribute changes the operation to an existence query, which communicates that the caller needs only a Boolean answer.

The method is collection-wide. It does not filter by agent identifier, tenant identifier, key status, or timestamp because none of those criteria appear in the query.

### Result Handling

Consumers should handle both branches of `Optional<AgentLogKey>` explicitly. A missing result is a valid repository outcome for a newly provisioned environment or an environment where initialization has not completed. Consumers should avoid calling `get()` without first establishing that a value is present.

## Operational Considerations

- **Indexes:** The latest-key query sorts by `createdAt`. MongoDB index configuration should be reviewed if the collection can grow beyond the expected small number of log-key documents.
- **Uniqueness:** The interface does not enforce uniqueness of log keys or timestamps. Any uniqueness or rotation invariant must be implemented by the document model, database indexes, or the service layer.
- **Concurrency:** The repository exposes ordinary Spring Data operations. Concurrent creation or replacement of log keys requires coordination in the calling service or through database constraints.
- **Tenant isolation:** No tenant or organization predicate is present in the two custom methods. If the document is expected to be tenant-scoped, that scope must be supplied by the surrounding persistence configuration or by a different repository contract; it should not be assumed from these method signatures alone.
- **Failure handling:** MongoDB connectivity, timeout, and write failures are surfaced through Spring Data's persistence infrastructure. Application services should define retry, fallback, and observability behavior.
- **Sensitive data:** Agent log keys may be security-sensitive. Logging and diagnostic code should avoid serializing complete `AgentLogKey` values unless explicitly required and protected.

## Testing Guidance

Tests for this module should verify the observable repository contract rather than Spring Data internals:

1. Saving an `AgentLogKey` makes `existsAny()` return `true`.
2. An empty collection makes `existsAny()` return `false`.
3. `findFirstByOrderByCreatedAtDesc()` returns the document with the greatest `createdAt` value.
4. The latest-key method returns `Optional.empty()` when no documents exist.
5. Multiple documents with equal timestamps have behavior documented by the persistence contract or constrained by the data model.
6. Inherited identifier and save operations use the declared `String` identifier type.
7. Persistence failures are translated and handled consistently by the calling service.

Integration tests should use the same MongoDB mapping and configuration applied in the host application, because collection names, converters, indexes, and tenant-aware behavior are supplied outside this interface.

## Extension Guidance

When adding an operation to Agent Repositories:

- Prefer a derived query when the operation is straightforward and its semantics are clear from the method name.
- Use an explicit `@Query` when the query shape or MongoDB operation cannot be expressed clearly through method naming.
- Preserve `Optional` for zero-or-one reads and avoid returning `null` for an absent document.
- Add predicates for tenant or agent scope when the domain contract requires them; do not rely on callers to remember an implicit filter.
- Keep key rotation, validation, and authorization decisions in the service layer rather than embedding them in repository methods.
- Add tests for query ordering, empty results, and concurrency-sensitive behavior before changing persistence semantics.

## Summary

Agent Repositories is a narrow persistence adapter centered on `AgentLogKeyRepository`. It combines Spring Data MongoDB's standard `MongoRepository` contract with two domain-specific operations: selecting the newest log key by `createdAt` and checking whether any log-key document exists. Higher-level OpenFrame services remain responsible for agent lifecycle policy, tenant context, security decisions, and error handling, while this module provides the typed MongoDB access boundary.
