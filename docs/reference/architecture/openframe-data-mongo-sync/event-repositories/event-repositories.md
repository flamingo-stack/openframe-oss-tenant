# Event Repositories

The Event Repositories module provides MongoDB persistence access for events emitted by external applications. Its only documented component is `ExternalApplicationEventRepository`, a Spring Data Mongo repository supplied by the `openframe-data-mongo-sync` library. The repository stores and retrieves `ExternalApplicationEvent` documents and adds query methods for user- and tag-oriented event lookups.

The module is consumed as part of the OpenFrame OSS Tenant service through the pinned `com.openframe.oss:openframe-data-mongo-sync` dependency at version `7.0.11`. The implementation is maintained in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/event/ExternalApplicationEventRepository.java).

## Module Scope

Event Repositories is a narrow data-access module rather than an event-processing workflow. It defines a repository contract with three responsibilities:

- Persist and retrieve `ExternalApplicationEvent` documents through the standard Spring Data MongoDB repository API.
- Find events for a user within an inclusive time interval represented by two `Instant` values.
- Find events by event type and a metadata tag map.

The module does not define event creation logic, event publication, validation rules, controller endpoints, or a custom repository implementation in the supplied component. Those responsibilities belong to callers and to other modules in the application.

## Architecture Overview

The repository sits between application services and MongoDB. Spring Data creates the concrete repository implementation at runtime from the interface declaration, while the external library supplies the event document type and the repository contract.

```mermaid
flowchart LR
    Caller["Application Service or Handler"] --> Repository["ExternalApplicationEventRepository"]
    Repository --> SpringData["Spring Data MongoRepository"]
    SpringData --> Mongo["MongoDB"]
    Repository -.-> Document["ExternalApplicationEvent Document"]
```

### Dependency Boundaries

The repository belongs to the `com.openframe.data.repository.event` package in the OpenFrame OSS Library. The tenant service consumes the library artifact; it does not reimplement the repository in the supplied source.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Artifact["openframe-data-mongo-sync 7.0.11"]
    Artifact --> Contract["ExternalApplicationEventRepository"]
    Contract --> Event["ExternalApplicationEvent"]
    Contract --> MongoDriver["Spring Data MongoDB"]
```

## Repository Contract

`ExternalApplicationEventRepository` is declared as follows conceptually:

```java
@Repository
public interface ExternalApplicationEventRepository
        extends MongoRepository<ExternalApplicationEvent, String> {

    List<ExternalApplicationEvent> findByUserIdAndTimestampBetween(
            String userId,
            Instant start,
            Instant end);

    @Query("{'type': ?0, 'metadata.tags': ?1}")
    List<ExternalApplicationEvent> findByTypeAndTags(
            String type,
            Map<String, String> tags);
}
```

The interface has the following characteristics:

| Aspect | Behavior |
| --- | --- |
| Spring stereotype | `@Repository` marks the interface as a persistence component. |
| Aggregate type | `ExternalApplicationEvent` is the MongoDB document type. |
| Identifier type | The inherited repository identifier is `String`. |
| Base API | `MongoRepository` supplies standard CRUD and MongoDB repository operations. |
| Result shape | Both custom queries return `List<ExternalApplicationEvent>`. |
| Query execution | Spring Data derives one query from the method name and executes one explicit MongoDB query from `@Query`. |

## Query Methods

### Find Events For a User In a Time Range

`findByUserIdAndTimestampBetween(String userId, Instant start, Instant end)` uses Spring Data method-name query derivation. It filters on `userId` and constrains `timestamp` with `Between` using the supplied `start` and `end` instants.

This method is appropriate for retrieving a chronological slice of one user's external-application events. The supplied component does not declare sorting, pagination, projection, or a limit, so callers should not assume any of those behaviors from this interface alone.

```mermaid
flowchart TD
    Request["User ID and Time Window"] --> Derived["Derived Query: userId and timestamp between start and end"]
    Derived --> Mongo["MongoDB Event Documents"]
    Mongo --> Results["List of ExternalApplicationEvent"]
```

### Find Events By Type And Tags

`findByTypeAndTags(String type, Map<String, String> tags)` uses the explicit query:

```java
@Query("{'type': ?0, 'metadata.tags': ?1}")
```

The first positional parameter is matched against the document's `type` field. The second is matched against the nested `metadata.tags` field. The method accepts a `Map<String, String>`, so callers provide the tag representation expected by the persisted event document and the MongoDB mapping layer.

The repository source does not specify whether the query is intended to match a complete tag map or a particular MongoDB map-matching behavior beyond the literal query shown above. Callers should therefore treat the persisted document shape and integration tests as the authority for exact tag matching semantics.

```mermaid
sequenceDiagram
    participant Caller as Application Caller
    participant Repo as Event Repository
    participant Mongo as MongoDB
    Caller->>Repo: findByTypeAndTags(type, tags)
    Repo->>Mongo: Match type and metadata.tags
    Mongo-->>Repo: Matching event documents
    Repo-->>Caller: List of ExternalApplicationEvent
```

## Standard Persistence Operations

Because the interface extends `MongoRepository<ExternalApplicationEvent, String>`, callers also receive the standard Spring Data repository contract. This includes the usual save, lookup, delete, existence, counting, and collection-oriented operations for `ExternalApplicationEvent` entities.

The supplied source does not override those inherited methods. Consequently, their concrete behavior is provided by Spring Data MongoDB and the Mongo configuration active in the consuming application, including connection settings, conversion rules, transaction configuration, and any repository customizations.

## Runtime Flow

At application startup, Spring discovers the interface through its repository configuration and creates a proxy implementation. A caller invokes either an inherited persistence method or one of the two custom methods. Spring Data translates the method into MongoDB operations, maps returned documents to `ExternalApplicationEvent` instances, and returns the resulting objects to the caller.

```mermaid
flowchart TD
    Start["Application Startup"] --> Discover["Discover Repository Interface"]
    Discover --> Proxy["Create Spring Data Repository Proxy"]
    Proxy --> Invoke["Caller Invokes Repository Method"]
    Invoke --> Choose{{"Custom Query or Inherited Operation?"}}
    Choose -->|"Custom Query"| Build["Derive or Apply Mongo Query"]
    Choose -->|"Inherited Operation"| Crud["Use MongoRepository Operation"]
    Build --> Execute["Execute Against MongoDB"]
    Crud --> Execute
    Execute --> Map["Map Documents to ExternalApplicationEvent"]
    Map --> Return["Return Result to Caller"]
```

## Data Access Considerations

### Time Values

The time-range method uses Java `Instant`, which represents an absolute point in time. Callers should normalize the intended time window before invoking the repository and should make the boundary expectations explicit at the application layer. The repository source does not add custom timezone conversion or validation.

### Tag Representation

The explicit query addresses `metadata.tags`, while the method parameter is a `Map<String, String>`. This establishes a contract between the event document model and the caller: event metadata must be mapped consistently for tag-based retrieval to work. The repository itself does not transform, normalize, or validate the map.

### Result Cardinality

Both custom methods return lists and do not expose pagination or a maximum result count. High-volume callers should consider the event volume represented by their filters and rely on the surrounding data-access configuration or a future repository extension if bounded retrieval is required.

### Error Handling

No exception translation, retry behavior, fallback, or logging is implemented in the interface. Persistence errors are consequently governed by Spring Data MongoDB and the consuming application's repository and infrastructure configuration.

## Integration With the Tenant Service

The repository is one part of the tenant service's MongoDB data-access layer. The service consumes the repository through the OpenFrame OSS Library artifact rather than through a local implementation. At runtime, the repository participates in the same MongoDB configuration and conversion infrastructure supplied by the broader data layer.

```mermaid
flowchart LR
    Service["Tenant Application Service"] --> EventRepo["ExternalApplicationEventRepository"]
    EventRepo --> EventDoc["ExternalApplicationEvent"]
    EventRepo --> MongoConfig["Shared MongoDB Configuration"]
    EventDoc --> Mongo["MongoDB"]
    MongoConfig --> Mongo
```

The module tree contains other repository families, such as audit, device, delivery, notification, ticket, and user repositories. They are separate data-access concerns and are not required by the supplied `ExternalApplicationEventRepository` declaration. No unverified file links are included here.

## Testing Guidance

Tests for consumers of this module should cover the repository contract at the persistence boundary:

1. Save an `ExternalApplicationEvent` and verify that it can be retrieved through inherited repository operations.
2. Query by `userId` with timestamps before, within, and after the requested interval.
3. Verify the boundary behavior of the `Between` query using events at the start and end instants.
4. Query by `type` and representative `metadata.tags` maps.
5. Confirm that no unrelated event documents are returned when either filter does not match.
6. Exercise MongoDB conversion and serialization for the event's timestamp and metadata fields.

These cases describe the observable contract implied by the repository declaration. Exact document fixtures should be based on the `ExternalApplicationEvent` model used by the consuming version of the library.

## Operational Summary

- **Artifact:** `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned version:** `7.0.11`
- **Package:** `com.openframe.data.repository.event`
- **Repository:** `ExternalApplicationEventRepository`
- **Document type:** `ExternalApplicationEvent`
- **Identifier type:** `String`
- **Persistence technology:** Spring Data MongoDB
- **Custom lookups:** user plus time range, and event type plus metadata tags
- **Custom implementation:** none shown in the supplied component
