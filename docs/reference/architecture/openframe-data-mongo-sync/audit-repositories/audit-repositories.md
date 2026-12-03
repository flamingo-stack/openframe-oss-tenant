# Audit Repositories

## Overview

The Audit Repositories module provides the MongoDB persistence boundary for audit events in OpenFrame. It is implemented by the `AuditEventRepository` interface from the `com.openframe.oss:openframe-data-mongo-sync` library, version `7.0.11` in this repository's dependency set.

The module is intentionally small: it declares a Spring Data MongoDB repository for the `AuditEvent` document and delegates persistence behavior to the Spring Data repository infrastructure. No custom query methods, mapping rules, event transformation, or audit policy logic are declared here.

## Responsibilities

The Audit Repositories module is responsible for:

- Registering an injectable repository bean through Spring's repository scanning.
- Associating the audit persistence boundary with the `AuditEvent` document type.
- Using `String` as the entity identifier type.
- Exposing the standard `MongoRepository` persistence operations inherited by `AuditEventRepository`.
- Keeping audit storage concerns separate from audit event creation, enrichment, and application workflows.

The module does not define the `AuditEvent` document, custom indexes, retention rules, authorization decisions, or audit event construction. Those concerns belong to the corresponding audit document, configuration, service, or application layers.

## Source And Ownership

`AuditEventRepository` is supplied by the OpenFrame OSS Library rather than implemented in this tenant repository. Its source is available in the `openframe-data-mongo-sync` module:

- [AuditEventRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/audit/AuditEventRepository.java)

The repository graph identifies the interface at lines 7–9 of that file. The current source declares no repository-specific methods, and graph coverage is partial, so an empty caller list should not be interpreted as proof that no runtime component uses the repository.

## Architecture Overview

The repository sits between OpenFrame services that need to persist or retrieve audit events and the MongoDB persistence infrastructure provided by Spring Data and `openframe-data-mongo-sync`.

```mermaid
flowchart LR
    Service["OpenFrame Service"] --> Repository["AuditEventRepository"]
    Repository --> SpringData["Spring Data MongoRepository"]
    SpringData --> Mapping["AuditEvent Mapping"]
    Mapping --> MongoDB["MongoDB"]
```

### Component Boundary

| Component | Role | Defined By |
|---|---|---|
| `AuditEventRepository` | Audit-event persistence interface and Spring bean registration point | OpenFrame OSS Library |
| `MongoRepository<AuditEvent, String>` | Standard CRUD and repository operations | Spring Data MongoDB |
| `AuditEvent` | Persisted audit document model | OpenFrame OSS Library, outside the supplied component |
| MongoDB | Durable document store | Deployment infrastructure |

## Core Component

### `AuditEventRepository`

`AuditEventRepository` is a public Java interface in the `com.openframe.data.repository.audit` package. It has two framework-level characteristics:

1. It is annotated with `@Repository`, allowing Spring to treat it as a repository component.
2. It extends `MongoRepository<AuditEvent, String>`, binding the generic repository contract to audit events with string identifiers.

The interface body is empty. Consequently, its behavior is inherited from `MongoRepository`; the module adds no derived queries or custom persistence operations.

```java
@Repository
public interface AuditEventRepository extends MongoRepository<AuditEvent, String> {
}
```

### Type Contract

The generic parameters establish the persistence contract:

- `AuditEvent`: the document aggregate handled by the repository.
- `String`: the identifier type used by standard repository methods.

Because the supplied interface does not declare additional methods, callers should use the standard Spring Data repository contract rather than relying on module-specific operations.

## Persistence Flow

A typical persistence interaction follows the sequence below. The first step is performed by an application or domain service; the remaining steps are provided by the repository framework and MongoDB integration.

```mermaid
sequenceDiagram
    participant Service as OpenFrame Service
    participant Repo as AuditEventRepository
    participant Data as Spring Data MongoDB
    participant Store as MongoDB
    Service->>Repo: Save or query an AuditEvent
    Repo->>Data: Delegate standard repository operation
    Data->>Store: Execute MongoDB operation
    Store-->>Data: Return document or operation result
    Data-->>Repo: Map result to AuditEvent
    Repo-->>Service: Return repository result
```

## Standard Operations

Since `AuditEventRepository` extends `MongoRepository`, it inherits the standard Spring Data repository surface, including operations conceptually equivalent to:

- Saving a new or changed audit event.
- Finding an audit event by its string identifier.
- Loading all audit events or checking whether records exist.
- Counting stored audit events.
- Deleting an audit event or clearing repository-managed records.

The exact inherited method signatures and transaction behavior are defined by the Spring Data MongoDB version used by the consuming application. No custom method signature is present in the supplied source, so this module should not be documented as providing specialized filtering or reporting queries.

## Data And Mapping Boundary

The repository does not define the document schema itself. Instead, it asks Spring Data MongoDB to persist the `AuditEvent` type. The effective stored shape therefore depends on:

1. The fields and mapping annotations on `AuditEvent`.
2. Any MongoDB converter or custom conversion configuration enabled by `openframe-data-mongo-sync`.
3. MongoDB naming, identifier, and serialization conventions.
4. Deployment-level database and collection configuration.

```mermaid
flowchart TD
    Event["AuditEvent Object"] --> Converter["Spring Data Mapping Converter"]
    Converter --> Document["MongoDB Document"]
    Document --> Collection["Audit Event Collection"]
```

The supplied component does not identify the collection name, event fields, indexes, or retention policy. Those details must be obtained from the `AuditEvent` document definition and the active MongoDB configuration before making operational or schema-level assumptions.

## Integration With The Wider System

Audit Repositories is one repository slice within `openframe-data-mongo-sync`. That library also contains repository groups for devices, users, tickets, notifications, deliveries, RMM data, and other persistence concerns. The Audit Repositories module is isolated from those groups at the interface level: its supplied component imports only `AuditEvent`, `MongoRepository`, and `Repository`.

The broader runtime composition is therefore:

```mermaid
flowchart TD
    Application["OpenFrame Application"] --> AuditService["Audit Event Workflow"]
    AuditService --> AuditRepository["AuditEventRepository"]
    AuditRepository --> MongoInfrastructure["Mongo Sync Infrastructure"]
    MongoInfrastructure --> MongoStore["MongoDB"]
    OtherRepositories["Other Repository Groups"] --> MongoInfrastructure
```

The audit repository should be treated as a persistence dependency of audit workflows, not as an API endpoint or an event transport. Event publication, message delivery, and audit presentation are separate concerns.

## Dependency And Configuration Considerations

The repository depends on the following framework capabilities:

- Spring component scanning to discover the `@Repository` interface.
- Spring Data MongoDB repository proxy generation.
- MongoDB client and template infrastructure configured by the consuming application.
- The `AuditEvent` document model and its mapping metadata.

The tenant consumes the OpenFrame OSS Library persistence artifacts at version `7.0.11`, including `com.openframe.oss:openframe-data-mongo-sync`. The repository source itself belongs to that library and is assembled into applications that include the library's MongoDB synchronization configuration.

No repository-local environment variable, endpoint, queue, or scheduled process is declared by the supplied component. Runtime configuration should therefore be investigated in the application that injects the repository and in the shared MongoDB configuration.

## Error And Consistency Behavior

The interface does not add error translation, retry handling, optimistic-lock handling, or transactional annotations. Failures therefore originate from the underlying Spring Data MongoDB and MongoDB layers unless an outer service adds policy around repository calls.

Maintainers should consider the following boundaries when changing this module:

- Preserve the `AuditEvent` entity type unless the document model is migrated together with the repository.
- Preserve the identifier type unless all callers and stored identifiers are migrated.
- Add custom query methods only when their query semantics and index requirements are explicitly defined.
- Keep retries and consistency policy in the appropriate service or infrastructure layer rather than hiding them in an otherwise empty repository interface.

## Testing And Verification

The code graph identifies imports of `AuditEventRepository` from audit-related tests in the OpenFrame OSS Library, including `AuditEventWriterTest` and `NestedAuditTest`. Those references indicate that the repository participates in audit persistence testing, but the supplied component does not expose the test implementations or their behavioral assertions.

Useful verification areas include:

- Spring context startup discovers the repository bean.
- An `AuditEvent` can be saved and read back using its string identifier.
- Standard repository operations map correctly to the configured MongoDB collection.
- Audit workflows preserve the expected event fields and ordering semantics.
- MongoDB failures are surfaced or handled according to the owning service's policy.

## Extension Guidelines

When extending Audit Repositories, first determine whether the required behavior belongs in the repository, the `AuditEvent` document, or an audit service. A repository extension is appropriate for a stable persistence query that can be expressed against the document model and supported by suitable indexes.

Before adding a method, document:

- The query inputs and expected result cardinality.
- The fields used for filtering and sorting.
- Required indexes and their deployment implications.
- Tenant isolation or authorization assumptions.
- Pagination, ordering, and time-zone behavior.
- Error handling expected by callers.

Avoid adding business decisions, event formatting, transport publication, or authorization policy to this interface. Those responsibilities would make the persistence boundary harder to test and couple storage details to application behavior.

## Summary

Audit Repositories is a deliberately minimal Spring Data MongoDB adapter. `AuditEventRepository` registers a repository bean for `AuditEvent` documents keyed by `String` and inherits all persistence behavior from `MongoRepository`. The module contains no custom queries or business logic; its correctness depends on the audit document mapping, shared MongoDB infrastructure, and the services that use the repository.
