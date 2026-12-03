# Agent Repositories

## Overview

The Agent Repositories module provides the MongoDB persistence boundary for agent log-key records. It is part of the `openframe-data-mongo-sync` library supplied by OpenFrame OSS Library and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module currently contains one Spring Data repository:

- `AgentLogKeyRepository`, which persists `AgentLogKey` documents using a string identifier.

The repository deliberately keeps its implementation small. Standard persistence operations come from Spring Data MongoDB's `MongoRepository`; the module adds focused queries for retrieving the newest log key and determining whether at least one log-key record exists.

## Position in the Persistence Layer

Agent Repositories sits between application services that need agent log-key data and the MongoDB infrastructure configured by the broader `openframe-data-mongo-sync` library.

```mermaid
flowchart LR
    Service["Agent-related service"] --> Repository["AgentLogKeyRepository"]
    Repository --> SpringData["Spring Data MongoRepository"]
    SpringData --> Mongo["MongoDB"]
    Repository --> Document["AgentLogKey document"]
```

The repository is supplied by the upstream OpenFrame OSS Library rather than implemented in the tenant application itself. Its source is available in [AgentLogKeyRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/agent/AgentLogKeyRepository.java).

## Architecture

### Repository Contract

`AgentLogKeyRepository` is a Spring component discovered through the `@Repository` annotation. It extends `MongoRepository<AgentLogKey, String>`, giving callers the standard Spring Data operations for an `AgentLogKey` aggregate whose identifier type is `String`.

The interface adds two read-oriented operations:

| Operation | Return type | Purpose |
| --- | --- | --- |
| `findFirstByOrderByCreatedAtDesc()` | `Optional<AgentLogKey>` | Returns the most recently created log-key record, when one exists. |
| `existsAny()` | `boolean` | Checks whether the collection contains at least one log-key record. |

The repository does not define custom write behavior, transaction handling, retry policy, serialization rules, or document mapping. Those concerns remain with Spring Data MongoDB and the shared Mongo configuration.

### Component Relationships

```mermaid
flowchart TD
    Contract["AgentLogKeyRepository"] -->|"extends"| Crud["MongoRepository<AgentLogKey, String>"]
    Contract -->|"returns"| OptionalResult["Optional<AgentLogKey>"]
    Contract -->|"checks"| PresenceResult["boolean"]
    Crud --> Mapping["Spring Data Mongo Mapping"]
    Mapping --> Store["MongoDB collection"]
```

## Query Behavior

### Finding the Latest Log Key

`findFirstByOrderByCreatedAtDesc()` uses Spring Data's derived-query naming convention. The method expresses three constraints:

1. Sort records by `createdAt` in descending order.
2. Select the first record after sorting.
3. Return the result as an `Optional` because the store may be empty.

This operation is appropriate when a caller needs the current or most recently persisted log-key record without loading the full collection.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Repo as AgentLogKeyRepository
    participant Mongo as MongoDB
    Caller->>Repo: findFirstByOrderByCreatedAtDesc()
    Repo->>Mongo: Sort by createdAt descending and limit to first record
    Mongo-->>Repo: AgentLogKey or no matching record
    Repo-->>Caller: Optional<AgentLogKey>
```

The method relies on the `createdAt` property being available to the mapped `AgentLogKey` document. The repository itself does not supply a fallback ordering when that property is absent or equal across records.

### Checking Whether Any Record Exists

`existsAny()` uses an explicit MongoDB query:

```java
@Query(value = "{}", exists = true)
boolean existsAny();
```

The empty query document matches all records, while `exists = true` asks Spring Data MongoDB to perform an existence check rather than return a document. The result is therefore a direct boolean presence test.

```mermaid
flowchart TD
    Start["Caller requests presence check"] --> Query["Run empty MongoDB filter"]
    Query --> Match{{"Any AgentLogKey record?"}}
    Match -->|"yes"| True["Return true"]
    Match -->|"no"| False["Return false"]
```

This method is useful for initialization or readiness decisions where the caller only needs to know whether log-key data has been established. It avoids fetching the matching document.

## Data And Type Boundaries

The module exposes the following persistence boundary:

| Boundary | Type or mechanism | Responsibility |
| --- | --- | --- |
| Document type | `AgentLogKey` | Represents the persisted agent log-key record. |
| Identifier type | `String` | Identifies an `AgentLogKey` through the inherited repository contract. |
| Repository abstraction | `MongoRepository` | Provides standard CRUD and pagination-related persistence operations. |
| Latest-record result | `Optional<AgentLogKey>` | Represents either the newest record or an empty store. |
| Presence result | `boolean` | Represents whether any record exists. |

The supplied repository source does not define the `AgentLogKey` document schema. Field-level documentation should therefore be maintained alongside that document's definition rather than inferred from this interface.

## Operational Flows

### Initial Presence Check

A service can use `existsAny()` before attempting a workflow that depends on an existing log key.

```mermaid
flowchart TD
    Begin["Start agent log-key workflow"] --> Exists["Call existsAny()"]
    Exists --> Present{{"Record exists?"}}
    Present -->|"yes"| Continue["Continue with existing log-key workflow"]
    Present -->|"no"| Initialize["Run caller-owned initialization path"]
    Initialize --> Continue
```

The repository only reports the state. It does not create a default record or perform initialization itself.

### Latest Record Retrieval

```mermaid
flowchart TD
    Request["Request newest agent log key"] --> Find["Call findFirstByOrderByCreatedAtDesc()"]
    Find --> Result{{"Optional contains a record?"}}
    Result -->|"yes"| Use["Caller uses AgentLogKey"]
    Result -->|"no"| Handle["Caller handles an empty repository"]
```

This keeps empty-store handling explicit for the caller and avoids returning `null` from the repository contract.

## Integration And Configuration

The repository depends on the shared MongoDB setup provided by `openframe-data-mongo-sync`. At the tenant level, the common application configuration points Spring MongoDB at the configured MongoDB service. The repository does not embed a host, database name, credentials, collection name, or timeout.

Runtime behavior consequently depends on:

- Spring component scanning discovering the `@Repository` interface.
- Spring Data MongoDB creating the repository proxy.
- The `AgentLogKey` type being available to the mapping infrastructure.
- MongoDB connectivity and the shared data-layer configuration being healthy.
- The mapped document exposing the `createdAt` property used by the derived query.

## Error And Empty-State Semantics

The interface distinguishes an empty store from a successful lookup:

- `findFirstByOrderByCreatedAtDesc()` returns `Optional.empty()` when no record is available.
- `existsAny()` returns `false` when no record is available.
- Inherited persistence methods follow Spring Data MongoDB behavior and may surface datastore or mapping failures to the caller.

No exception translation, retry loop, fallback record, or logging policy is implemented in this module.

## Extension Guidance

Changes to this module should preserve the repository's role as a persistence contract:

1. Prefer Spring Data derived queries when the required operation is expressible through a method name.
2. Use an explicit `@Query` when a direct MongoDB existence or filtering operation is clearer than a derived method.
3. Preserve `Optional` for single-record lookups that can legitimately return no result.
4. Keep initialization and business decisions in services rather than in the repository interface.
5. Add indexes or mapping changes with the `AgentLogKey` document and shared Mongo configuration, not only in the repository contract.
6. Verify query-property names against the mapped document before renaming fields such as `createdAt`.

## Source And Version

- **Library:** `com.openframe.oss:openframe-data-mongo-sync`
- **Pinned version consumed by OpenFrame OSS Tenant:** `7.0.11`
- **Implementation:** `AgentLogKeyRepository`
- **Source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Source file:** [AgentLogKeyRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/agent/AgentLogKeyRepository.java)
