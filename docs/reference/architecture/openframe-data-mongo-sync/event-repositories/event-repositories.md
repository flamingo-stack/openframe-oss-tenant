# Event Repositories

The Event Repositories module provides the MongoDB persistence boundary for external application events. It is implemented by the `ExternalApplicationEventRepository` interface in the OpenFrame OSS Library and consumed by this tenant through the pinned `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11`.

The repository is intentionally small: it specializes Spring Data MongoDB's standard repository operations with queries for events belonging to a user and events selected by type and metadata tags. The persisted event document is supplied by the companion MongoDB common model, `ExternalApplicationEvent`.

## Module Scope

Event Repositories contains one repository abstraction:

| Component | Responsibility |
| --- | --- |
| `ExternalApplicationEventRepository` | Stores and queries `ExternalApplicationEvent` documents in MongoDB |

The module does not define controllers, event producers, serializers, or business workflows. Those responsibilities belong to the services that inject this repository. Because the available code graph has partial coverage and does not expose application-level callers, this document describes the repository contract and its verified persistence behavior rather than attributing it to a specific service.

## Architecture Overview

The repository sits between application services and the MongoDB persistence layer. Spring Data supplies the inherited CRUD implementation, while the interface declares two domain-specific query methods.

```mermaid
flowchart LR
    Service["Application Service"] --> Repository["ExternalApplicationEventRepository"]
    Repository --> SpringData["Spring Data MongoRepository"]
    SpringData --> Mongo["MongoDB"]
    Document["ExternalApplicationEvent"] --> Repository
    Tenant["Tenant Isolation Infrastructure"] -.-> Document
```

`ExternalApplicationEventRepository` is annotated with `@Repository`, so Spring can discover it as a persistence component. Its base type is `MongoRepository<ExternalApplicationEvent, String>`, which establishes the document type and the string identifier type.

## Data Model

`ExternalApplicationEvent` is a tenant-scoped MongoDB document stored in the `external_application_events` collection. The model contains the following fields:

| Field | Type | Persistence role |
| --- | --- | --- |
| `id` | `String` | MongoDB document identifier |
| `tenantId` | `String` | Tenant boundary; indexed for lookup and isolation infrastructure |
| `type` | `String` | Application-defined event classification |
| `payload` | `String` | Serialized event content |
| `timestamp` | `Instant` | Event occurrence time and range-query field |
| `userId` | `String` | User associated with the event |
| `metadata` | `EventMetadata` | Source, version, and tag information |

`EventMetadata` contains:

| Field | Type | Description |
| --- | --- | --- |
| `source` | `String` | Originating external application or integration |
| `version` | `String` | Source event or integration version |
| `tags` | `Map<String, String>` | Key-value attributes used for categorization |

The document implements `TenantScoped`, which marks it as part of the platform's tenant-aware data model. Tenant isolation behavior is provided by the surrounding MongoDB data infrastructure rather than by methods declared in this interface.

## Repository Contract

### Standard Persistence Operations

Through `MongoRepository<ExternalApplicationEvent, String>`, the repository inherits Spring Data operations for creating, reading, updating, and deleting event documents. The identifier is a string, and repository results are typed as `ExternalApplicationEvent`.

The inherited contract includes the normal Spring Data repository lifecycle, such as saving an event, retrieving an event by identifier, checking existence, and deleting an event. No custom implementation class is declared in the module.

### User And Time-Range Query

```java
List<ExternalApplicationEvent> findByUserIdAndTimestampBetween(
    String userId,
    Instant start,
    Instant end
);
```

This derived query returns events for one user whose timestamps fall between the supplied start and end instants. Spring Data parses the method name and creates the corresponding MongoDB query at runtime.

The method is useful for timeline views, event history, auditing, and bounded synchronization tasks. Callers should provide UTC-normalized instants consistently with the application's time-handling conventions.

### Type And Tag Query

```java
@Query("{'type': ?0, 'metadata.tags': ?1}")
List<ExternalApplicationEvent> findByTypeAndTags(
    String type,
    Map<String, String> tags
);
```

This explicitly declared MongoDB query selects documents where:

- `type` equals the first method argument.
- `metadata.tags` matches the second method argument.

The method returns all matching events and does not declare ordering, pagination, or a result limit. The exact matching behavior for a map value is delegated to MongoDB's query semantics and the stored document shape.

## Query Flow

```mermaid
sequenceDiagram
    participant App as Application Service
    participant Repo as Repository Proxy
    participant Mongo as MongoDB
    App->>Repo: Query events by user and time range
    Repo->>Mongo: Derived MongoDB query
    Mongo-->>Repo: Matching event documents
    Repo-->>App: List of ExternalApplicationEvent
```

The same flow applies to type-and-tag searches, except that the repository proxy uses the explicit `@Query` expression instead of deriving the query from the method name.

## Component Interaction

```mermaid
flowchart TD
    Input["Event Query Parameters"] --> Contract["Repository Interface"]
    Contract --> Derived["Derived User and Time Query"]
    Contract --> Explicit["Explicit Type and Tag Query"]
    Derived --> Proxy["Spring Data Repository Proxy"]
    Explicit --> Proxy
    Proxy --> Collection["external_application_events Collection"]
    Collection --> Result["Typed Event Results"]
```

The repository interface is the stable boundary. Query construction and execution remain delegated to Spring Data, which keeps persistence concerns out of callers and avoids a hand-written data-access implementation.

## Event Persistence Lifecycle

```mermaid
stateDiagram-v2
    [*] --> EventReceived
    EventReceived --> EventSaved: save through repository
    EventSaved --> EventQueried: matching query
    EventQueried --> EventUpdated: save changed event
    EventQueried --> EventDeleted: delete operation
    EventUpdated --> EventQueried
    EventDeleted --> [*]
```

This lifecycle represents the capabilities exposed by the combined custom and inherited repository contract. The repository itself does not define event validation, deduplication, retention, or publication behavior.

## Tenant Isolation Considerations

The event document includes an indexed `tenantId` and implements `TenantScoped`. This indicates that events participate in tenant-aware persistence. The repository methods shown here do not accept `tenantId` explicitly; tenant scoping is therefore expected to be applied by the shared MongoDB synchronization infrastructure or the execution context around repository access.

When adding methods to this repository, maintain the existing tenant-isolation model. In particular:

- Do not bypass the tenant-aware MongoDB configuration with a separate collection or client.
- Keep event queries compatible with the platform's tenant context.
- Treat event payloads and metadata as tenant-owned data.
- Avoid introducing unbounded scans when a tenant, user, type, or time constraint is available.

## Dependencies And Ownership

The implementation is supplied by the OpenFrame OSS Library rather than defined directly in this tenant repository. The relevant library source is:

- [`ExternalApplicationEventRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/event/ExternalApplicationEventRepository.java)

The tenant consumes the following related artifact at the pinned version recorded in the repository ecosystem metadata:

| Artifact | Version | Role |
| --- | --- | --- |
| `com.openframe.oss:openframe-data-mongo-sync` | `7.0.11` | Supplies the repository interface and MongoDB synchronization infrastructure |
| `com.openframe.oss:openframe-data-mongo-common` | `7.0.11` | Supplies the `ExternalApplicationEvent` document model |

## Operational Characteristics

- **Persistence technology:** MongoDB through Spring Data MongoDB.
- **Collection:** `external_application_events`.
- **Identifier:** String-backed MongoDB identifier.
- **Result shape:** Lists of typed `ExternalApplicationEvent` documents.
- **Custom query count:** Two.
- **Pagination:** Not declared by the module.
- **Ordering:** Not declared by the module.
- **Retention:** Not declared by the module.
- **Transactions:** Not declared by the repository interface.

Callers that need deterministic ordering, bounded result sizes, pagination, or retention should use an existing higher-level service policy or extend the repository contract deliberately with the corresponding Spring Data mechanism.

## Extension Guidance

Changes to Event Repositories should preserve the separation between the persistence contract and application workflows. Before adding a query, identify:

1. Whether the query must be tenant-aware through the shared data infrastructure.
2. Whether a derived query name is sufficient or an explicit MongoDB query is required.
3. Whether the result needs sorting, pagination, or a limit.
4. Whether the relevant fields require MongoDB indexes at the document or infrastructure level.
5. Whether the event payload or metadata contains sensitive tenant data.

Any new method should return the document model consistently and should avoid encoding service-specific business rules in the repository interface.

## Summary

Event Repositories is a focused MongoDB access layer for external application events. Its single repository combines Spring Data's standard document lifecycle operations with two specialized searches: user-and-time-range retrieval and type-and-tag retrieval. The event document is tenant-scoped, while tenant-aware behavior is supplied by the shared OpenFrame MongoDB infrastructure. The module is intentionally persistence-focused and leaves event production, processing, retention, and business interpretation to its callers.
