# Event Repositories

The Event Repositories module provides MongoDB persistence access for external application events. It is implemented by the `ExternalApplicationEventRepository` interface in the OpenFrame OSS Library and consumed through the pinned `openframe-data-mongo-sync` dependency at version `7.0.11`.

The repository specializes Spring Data MongoDB's standard CRUD operations with two event-oriented queries:

- Retrieve events for one user within an inclusive time range.
- Retrieve events by event type and a tag entry stored in the event metadata.

Source implementation: [ExternalApplicationEventRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/event/ExternalApplicationEventRepository.java)

## Purpose And Scope

Event Repositories acts as the persistence boundary for `ExternalApplicationEvent` documents. It does not define event creation, event validation, event transformation, or business workflows. Those concerns belong to callers and the event document model supplied by the library.

The module has one core component:

| Component | Role |
| --- | --- |
| `ExternalApplicationEventRepository` | Spring-managed MongoDB repository for `ExternalApplicationEvent` documents, identified by `String` IDs |

The interface is annotated with `@Repository`, allowing Spring component scanning and repository infrastructure to expose it as a managed dependency.

## Architecture Overview

The repository sits between application services and MongoDB. Spring Data supplies the base CRUD implementation from `MongoRepository`, while the interface adds domain-specific finder methods.

```mermaid
flowchart LR
    Caller["Application Service"] --> Repository["ExternalApplicationEventRepository"]
    Repository --> SpringData["Spring Data MongoDB"]
    SpringData --> MongoDB["MongoDB Event Collection"]
    Repository -.-> Document["ExternalApplicationEvent Document"]
```

### Dependency Relationships

`ExternalApplicationEventRepository` has the following direct relationships:

- **Persistence abstraction:** extends `MongoRepository<ExternalApplicationEvent, String>`.
- **Persisted document type:** operates on `ExternalApplicationEvent`.
- **Identifier type:** uses `String` as the repository ID type.
- **Query representation:** uses Spring Data's `@Query` annotation for the type-and-tags lookup.
- **Time representation:** accepts `Instant` values for time-window filtering.
- **Tag representation:** accepts a `Map<String, String>` for the queried tag value.

The repository implementation itself is supplied by Spring Data at runtime. No concrete implementation class is declared in the module.

## Repository Contract

### Standard MongoRepository Operations

By extending `MongoRepository`, the interface inherits Spring Data's standard persistence operations for `ExternalApplicationEvent`, including the usual create, read, update, delete, and collection access methods. The exact behavior of those inherited operations is governed by Spring Data MongoDB and the configured MongoDB infrastructure.

The repository does not override those operations. Its module-specific behavior is limited to the finder methods described below.

### Find Events By User And Time Range

```java
List<ExternalApplicationEvent> findByUserIdAndTimestampBetween(
    String userId,
    Instant start,
    Instant end
);
```

This derived query filters event documents using three properties:

1. `userId` equals the supplied `userId`.
2. `timestamp` is between `start` and `end`.
3. Matching documents are returned as a list of `ExternalApplicationEvent` instances.

The method relies on Spring Data's method-name query derivation. There is no inline MongoDB query for this operation.

The method is appropriate for user-scoped event history, audit-style timelines, and bounded event processing. Callers should provide a deliberate time window and handle the empty-list result as a normal outcome when no events match.

### Find Events By Type And Tags

```java
@Query("{'type': ?0, 'metadata.tags': ?1}")
List<ExternalApplicationEvent> findByTypeAndTags(
    String type,
    Map<String, String> tags
);
```

This method uses an explicit MongoDB query:

- `?0` binds to the `type` argument.
- `?1` binds to the `tags` argument.
- `metadata.tags` identifies the nested tag field in the event document.

The query requires both the event type and the supplied tag value to match. The result is a list because multiple external events can share the same type and tag metadata.

Because the method passes the tag map as one query value, callers should construct the map in the shape expected by the persisted `metadata.tags` field. The repository does not normalize keys, merge partial maps, or perform application-level tag filtering after MongoDB returns results.

## Query And Data Flow

The two custom methods use different Spring Data query mechanisms: property-name derivation for the user/time query and an explicit MongoDB query for type/tags.

```mermaid
flowchart TD
    Request["Caller Request"] --> Choice{{"Query Intent?"}}
    Choice -->|"User and time range"| Derived["Derived Finder"]
    Choice -->|"Type and tags"| Explicit["Explicit Mongo Query"]
    Derived --> UserFilter["userId and timestamp bounds"]
    Explicit --> EventFilter["type and metadata.tags"]
    UserFilter --> Mongo["MongoDB"]
    EventFilter --> Mongo
    Mongo --> Results["List of ExternalApplicationEvent"]
```

### User And Time Query Flow

```mermaid
sequenceDiagram
    participant Service as Application Service
    participant Repo as Event Repository
    participant Spring as Spring Data MongoDB
    participant DB as MongoDB
    Service->>Repo: findByUserIdAndTimestampBetween(userId, start, end)
    Repo->>Spring: Derive query from method name
    Spring->>DB: Filter by userId and timestamp range
    DB-->>Spring: Matching event documents
    Spring-->>Repo: Map documents to ExternalApplicationEvent
    Repo-->>Service: Return event list
```

### Type And Tag Query Flow

```mermaid
sequenceDiagram
    participant Service as Application Service
    participant Repo as Event Repository
    participant Spring as Spring Data MongoDB
    participant DB as MongoDB
    Service->>Repo: findByTypeAndTags(type, tags)
    Repo->>Spring: Apply explicit @Query
    Spring->>DB: Match type and metadata.tags
    DB-->>Spring: Matching event documents
    Spring-->>Repo: Map documents to ExternalApplicationEvent
    Repo-->>Service: Return event list
```

## Persistence Model Boundary

The repository is typed against `ExternalApplicationEvent`, but the provided component does not define that document class. Consequently, this module documents only the fields directly referenced by the repository contract:

| Field path | Used by | Purpose |
| --- | --- | --- |
| `userId` | `findByUserIdAndTimestampBetween` | Scopes events to a user |
| `timestamp` | `findByUserIdAndTimestampBetween` | Bounds the event search in time |
| `type` | `findByTypeAndTags` | Selects the event type |
| `metadata.tags` | `findByTypeAndTags` | Selects the event's tag metadata |

Other document fields may exist, but they are outside the evidence provided by this module's core component and should be documented with the event document definition.

## Operational Characteristics

### Result Shape

Both custom methods return `List<ExternalApplicationEvent>`:

- An empty list represents no matching documents.
- Multiple documents may match either query.
- The repository contract does not declare ordering for either method.
- The repository contract does not apply pagination or limits.

If callers require stable ordering, pagination, deduplication, or a maximum result size, those requirements must be implemented by an appropriate repository extension or a separate query contract.

### Time Handling

The time-window method uses Java `Instant`, which represents an absolute point on the UTC timeline. Callers should convert local times to `Instant` before invoking the repository and should use consistent boundaries when constructing `start` and `end`.

The method name uses Spring Data's `Between` keyword. Boundary behavior is determined by Spring Data's derived-query mapping and the MongoDB comparison semantics generated for the field.

### Tag Matching

The explicit query targets the nested `metadata.tags` path. It does not query arbitrary metadata fields. A tag lookup therefore depends on the persisted document structure retaining tags beneath `metadata` and on the supplied map matching the stored value according to MongoDB's document matching rules.

## Integration Guidance

When integrating with Event Repositories:

1. Inject the repository by its interface type rather than depending on a concrete implementation.
2. Use `findByUserIdAndTimestampBetween` for user-scoped time-window retrieval.
3. Use `findByTypeAndTags` when both event type and metadata tags are known.
4. Treat empty lists as valid no-match results.
5. Keep time values as `Instant` at the repository boundary.
6. Avoid assuming result order because neither custom query declares sorting.
7. Keep tag-map construction consistent with the persisted `metadata.tags` representation.
8. Avoid placing business decisions in the repository; keep orchestration and policy in the calling service layer.

## Failure And Consistency Considerations

The interface does not declare checked exceptions or encode retry behavior. Runtime failures related to MongoDB connectivity, serialization, query execution, or repository infrastructure are therefore handled by the surrounding Spring application and its persistence configuration.

The interface also does not expose transaction boundaries, optimistic-locking behavior, event retention policy, or archival behavior. Those concerns belong to the wider MongoDB configuration and service layer.

## Testing Considerations

Tests for this module should verify the repository contract against representative `ExternalApplicationEvent` documents:

- User and timestamp matching returns only events for the requested user.
- Events outside the requested time range are excluded.
- Type and tag matching requires both query criteria.
- Empty result sets are returned when no documents match.
- Multiple matching events are returned without assuming an order.
- Persisted nested `metadata.tags` values match the map shape passed to the explicit query.

Repository tests should use the same MongoDB field mapping and conversion configuration as the application. This is especially important because the type-and-tags query addresses a nested document path directly.

## Summary

Event Repositories is a focused persistence adapter for external application events. Its single Spring-managed interface combines inherited MongoDB CRUD behavior with two specialized read operations: user-and-time filtering through Spring Data query derivation, and type-and-tag filtering through an explicit nested-field query. The module keeps persistence concerns small and declarative, leaving event modeling, business workflows, ordering requirements, and operational policy to the surrounding application layers.
