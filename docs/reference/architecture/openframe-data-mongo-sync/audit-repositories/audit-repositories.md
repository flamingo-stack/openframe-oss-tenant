# Audit Repositories

## Overview

The Audit Repositories module provides the MongoDB persistence boundary for audit events in OpenFrame. It is implemented in the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by OpenFrame OSS Tenant through the pinned `com.openframe.oss:openframe-data-mongo-sync` dependency at version `7.0.11`.

The module currently contains one Spring Data repository: `AuditEventRepository`. The repository is deliberately small. It inherits the standard MongoDB repository operations for the `AuditEvent` document and uses the document's `String` identifier type. Domain services and API components can therefore persist, retrieve, update, and delete audit events without coupling themselves to MongoDB templates or driver APIs.

The implementation source is maintained in the upstream library:

[AuditEventRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/audit/AuditEventRepository.java)

## Module Scope

The module owns the repository abstraction for audit-event persistence. It does not define the audit-event document, expose an HTTP endpoint, publish an event, or implement custom query behavior.

| Concern | Responsibility | Evidence |
| --- | --- | --- |
| Repository contract | Declares `AuditEventRepository` as a Spring Data MongoDB repository | The interface extends `MongoRepository<AuditEvent, String>` |
| Document type | Persists `AuditEvent` instances | The repository imports `com.openframe.data.document.audit.AuditEvent` |
| Identifier type | Uses `String` identifiers | The second generic parameter is `String` |
| Spring registration | Makes the repository available for dependency injection | The interface is annotated with `@Repository` |
| Custom persistence logic | None in this module | The interface body is empty |

The document mapping, collection naming, indexes, validation, and tenant-isolation behavior are outside the supplied component. They should be documented from the `AuditEvent` document and MongoDB configuration definitions rather than inferred from this repository interface.

## Architecture

`AuditEventRepository` is an adapter between application services and the Spring Data MongoDB infrastructure. Spring generates the concrete implementation at runtime from the repository interface. The application depends on the repository contract, while Spring Data and the MongoDB driver handle query translation, serialization, connection management, and database access.

```mermaid
flowchart LR
    Service["Application Service"] -->|"AuditEventRepository"| Repository["AuditEventRepository"]
    Repository -->|"Generated Spring Data Adapter"| MongoTemplate["Spring Data Mongo Infrastructure"]
    MongoTemplate -->|"MongoDB Operations"| Database["MongoDB"]
    Document["AuditEvent Document"] -->|"Entity Mapping"| Repository
```

The upstream library supplies the repository implementation and its surrounding data-access infrastructure. OpenFrame OSS Tenant assembles that library into its service runtime through the Maven dependency shown in the repository ecosystem metadata.

## Core Component

### AuditEventRepository

`AuditEventRepository` is a repository interface in the `com.openframe.data.repository.audit` package.

```java
@Repository
public interface AuditEventRepository extends MongoRepository<AuditEvent, String> {
}
```

Its contract has three important characteristics:

1. **Spring-managed component**: `@Repository` marks the interface as a persistence component eligible for repository scanning and dependency injection.
2. **MongoDB-backed storage**: Extending `MongoRepository` selects Spring Data MongoDB as the persistence technology.
3. **Standard CRUD contract**: The empty interface inherits the generic repository methods supplied by Spring Data, including entity lookup, insertion and update through save operations, deletion, existence checks, and collection-oriented queries.

No custom finder methods are declared. Consequently, this module does not add a repository-specific query language or encode audit filtering rules. Any specialized query must either be added to this contract or implemented in a higher-level service according to the library's persistence conventions.

## Data Model Boundary

The repository is parameterized with two types:

- `AuditEvent` is the persisted domain document.
- `String` is the document identifier type.

The repository's generic signature establishes the type boundary but does not reveal the fields stored in an audit event. In particular, the supplied source does not establish the event actor, tenant, action, target, timestamp, metadata, collection name, or index strategy. Those details belong to the `AuditEvent` document mapping and database configuration.

```mermaid
flowchart TD
    AuditEvent["AuditEvent"] -->|"Mapped entity"| RepositoryContract["AuditEventRepository"]
    RepositoryContract -->|"Identifier type: String"| EntityId["Audit event identifier"]
    RepositoryContract -->|"Inherited CRUD methods"| Persistence["MongoDB persistence"]
```

## Runtime Request Flow

A typical persistence operation follows the flow below. The first and last application-level participants are conceptual because the supplied component contains only the repository interface; the exact caller must be established from the consuming services.

```mermaid
sequenceDiagram
    participant Caller as Application Service
    participant Repo as AuditEventRepository
    participant Spring as Spring Data MongoDB
    participant Mongo as MongoDB
    Caller->>Repo: Invoke inherited repository operation
    Repo->>Spring: Dispatch generated repository implementation
    Spring->>Spring: Map AuditEvent to MongoDB operation
    Spring->>Mongo: Execute query or write
    Mongo-->>Spring: Return document or operation result
    Spring-->>Repo: Convert result to AuditEvent or repository result
    Repo-->>Caller: Return operation result
```

For a save operation, Spring Data serializes the `AuditEvent` and chooses insert or update behavior based on the entity identifier and mapping state. For a lookup, it converts the returned MongoDB document into an `AuditEvent`. These mechanics are provided by Spring Data and are not custom behavior in `AuditEventRepository`.

## Supported Operations

Because the interface extends `MongoRepository<AuditEvent, String>`, consumers receive the standard Spring Data repository contract. Common operation categories include:

| Operation category | Typical inherited capability | Module-specific type |
| --- | --- | --- |
| Create or update | Save one or more entities | `AuditEvent` |
| Read | Find by identifier, retrieve all entities, test existence | `String` identifier |
| Count | Count persisted entities | Audit-event collection |
| Delete | Delete by entity, identifier, or collection | `AuditEvent` and `String` |
| Query derivation | Available if finder methods are later declared | Not currently customized |

The exact overload set is supplied by the Spring Data version used by the upstream artifact. Consumers should treat the interface as the stable contract and avoid relying on implementation details of the generated proxy.

## Component Interaction

The module has a narrow dependency direction:

```mermaid
flowchart TD
    App["OpenFrame Application"] --> Repository["AuditEventRepository"]
    Repository --> Entity["AuditEvent"]
    Repository --> SpringData["Spring Data MongoRepository"]
    SpringData --> MongoDriver["MongoDB Driver"]
    MongoDriver --> Store["MongoDB Store"]
```

The repository depends directly on the `AuditEvent` document type and on Spring Data MongoDB's `MongoRepository`. It does not directly depend on controllers, message brokers, HTTP clients, or the OpenFrame client runtime. Those components may use audit persistence elsewhere in the assembled application, but no such caller is present in the supplied module component.

## Configuration And Infrastructure

`AuditEventRepository` requires the normal Spring Data MongoDB repository infrastructure to be active at runtime. The surrounding application must provide, as appropriate:

- A MongoDB connection and database configuration.
- Component or repository scanning that includes `com.openframe.data.repository.audit`.
- MongoDB mapping support for `AuditEvent`.
- Any tenant-isolation, auditing, conversion, retry, or index configuration required by the broader data layer.

None of these settings is declared in the interface itself. Configuration changes should therefore be reviewed against the owning application and the upstream `openframe-data-mongo-sync` module rather than this file alone.

## Error And Consistency Considerations

The repository exposes the failure behavior of the underlying Spring Data MongoDB stack. Connection failures, serialization failures, duplicate-key errors, timeouts, and transaction or write-concern failures are not caught or transformed here. Callers are responsible for selecting the appropriate retry, error translation, and transaction boundaries.

The interface also does not define idempotency rules for audit events. Whether repeated saves create distinct events or overwrite an existing event depends on the `AuditEvent` identifier and persistence semantics. Consumers should establish those rules at the service layer and preserve audit records according to the system's compliance requirements.

## Extension Points

The current empty interface is an intentional extension point. Future repository-specific behavior could be introduced through:

- Derived finder methods for common audit filters.
- Explicit `@Query` methods for MongoDB queries that cannot be expressed by method naming.
- Paging or sorting contracts for large audit histories.
- Custom repository fragments for aggregation or specialized write behavior.

Any extension should remain aligned with the `AuditEvent` mapping, tenant boundaries, indexes, and retention policy. Query methods should be added only when their access pattern is required by a verified consumer; the supplied component does not establish any custom query requirement.

## Operational Summary

- **Artifact**: `com.openframe.oss:openframe-data-mongo-sync`
- **Consumed version**: `7.0.11`
- **Package**: `com.openframe.data.repository.audit`
- **Component**: `AuditEventRepository`
- **Persistence technology**: Spring Data MongoDB
- **Entity**: `AuditEvent`
- **Identifier**: `String`
- **Custom methods**: None
- **Custom implementation**: None shown
- **Primary responsibility**: Provide standard MongoDB repository access for audit events

## Limitations Of This Documentation

The supplied core component contains only the repository interface. It is sufficient to document the repository contract and its role in the persistence architecture, but it does not verify the `AuditEvent` schema, database collection name, indexes, callers, API routes, retention behavior, or tenant-specific query constraints. Those topics require the corresponding source components and configuration from the upstream library or consuming services.
