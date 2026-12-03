# Machine Delivery Sequence Repository Impl

## Introduction

The Machine Delivery Sequence Repository Impl module provides the tenant-scoped persistence implementation for allocating monotonically increasing delivery sequence numbers. It is implemented by `MachineDeliverySequenceRepositoryImpl` in the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and is consumed at runtime by OpenFrame OSS Tenant at version `7.0.11`.

For the complete implementation, see the [MachineDeliverySequenceRepositoryImpl source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/MachineDeliverySequenceRepositoryImpl.java).

## Purpose And Scope

This module has one focused responsibility:

- Identify the current tenant through `TenantAwareRepositorySupport`.
- Atomically increment the tenant's delivery sequence document in MongoDB.
- Create the document when it does not exist.
- Return the newly allocated sequence number to the caller.

The implementation is active only when tenant isolation is enabled through the `openframe.tenant-isolation.enabled` property. It does not expose an HTTP endpoint, publish a message, or perform delivery itself. Instead, it supplies a persistence primitive that other delivery components can use when they need a unique, ordered number for a tenant's machine delivery stream.

## Module Context

The module is part of the `openframe-data-mongo-sync` library and resides under the delivery implementation repositories. Its runtime role is defined by the following boundary:

```mermaid
flowchart LR
    Caller["Delivery Caller"] --> Contract["Machine Delivery Sequence Repository"]
    Contract --> Impl["Machine Delivery Sequence Repository Impl"]
    Impl --> Support["Tenant-Aware Repository Support"]
    Support --> Template["Tenant-Aware Mongo Template"]
    Template --> Mongo["MongoDB Tenant Data"]
```

The class implements the repository contract `MachineDeliverySequenceRepository` and inherits tenant context and MongoDB access support from `TenantAwareRepositorySupport`. The concrete class is supplied by the OpenFrame OSS Library rather than being defined in the OpenFrame OSS Tenant repository.

## Activation And Construction

`MachineDeliverySequenceRepositoryImpl` is registered as a Spring repository with `@Repository`. Spring creates it only when the following condition is satisfied:

```yaml
openframe:
  tenant-isolation:
    enabled: true
```

The constructor accepts a `TenantAwareMongoTemplate` and passes it to the superclass. This establishes the tenant-aware MongoDB access used by `next()`.

```java
public MachineDeliverySequenceRepositoryImpl(TenantAwareMongoTemplate mongoTemplate) {
    super(mongoTemplate);
}
```

When the property is not set to `true`, this implementation is not registered. The code shown does not define an alternative implementation or fallback behavior; selection of another repository configuration, if any, belongs to the surrounding application configuration.

## Data Model

The implementation addresses a `MachineDeliverySequence` document with two relevant fields:

| Field | MongoDB Name | Role |
| --- | --- | --- |
| Identifier | `_id` | Stores the tenant identifier used to locate the sequence document |
| Sequence value | `value` | Stores the current delivery sequence number |

The repository does not construct the document directly. Instead, it asks MongoDB to update or create it through `findAndModify` and maps the returned document to `MachineDeliverySequence`.

Conceptually, the collection contains one sequence document per tenant:

```text
_id: <tenant identifier>
value: <latest allocated sequence number>
```

The source code does not specify a collection name, serialization annotations, retention policy, or a reset operation. Those details are supplied by the `MachineDeliverySequence` document model and the inherited tenant-aware persistence infrastructure.

## Sequence Allocation Algorithm

The `next()` method performs four operations:

1. Read the active tenant identifier from `tenantId()`.
2. Build a query matching the sequence document whose `_id` equals that tenant identifier.
3. Build an update that increments `value` by one.
4. Execute `findAndModify` with upsert and return-new behavior, then return the resulting value.

The essential implementation is:

```java
Query byTenant = new Query(Criteria.where("_id").is(tenantId()));
Update increment = new Update().inc("value", 1);
MachineDeliverySequence sequence = mongoTemplate.findAndModify(
        byTenant,
        increment,
        FindAndModifyOptions.options().upsert(true).returnNew(true),
        MachineDeliverySequence.class);
return sequence.getValue();
```

### Atomicity And Ordering

The increment is executed as one MongoDB `findAndModify` operation. Consequently, concurrent callers targeting the same tenant are serialized by the database update operation rather than by an application-level read, increment, and write sequence.

This provides the following behavior:

- Each successful concurrent allocation observes a distinct incremented value.
- A later successful allocation does not overwrite the sequence with an older value.
- The caller receives the post-increment value because `returnNew(true)` is enabled.
- The first allocation can create the tenant's sequence document because `upsert(true)` is enabled.

The implementation guarantees atomic allocation for the matched tenant document. It does not itself guarantee transactionality across a sequence allocation and a separate delivery write. If a caller allocates a number and then fails before persisting or dispatching the associated delivery, the sequence value may contain a gap. The source code does not include retry, rollback, or compensation logic.

## Request And Data Flow

The following diagram shows the normal call path for one allocation:

```mermaid
sequenceDiagram
    participant Caller as Delivery Caller
    participant Repo as Machine Delivery Sequence Repository Impl
    participant Context as Tenant-Aware Repository Support
    participant Mongo as Tenant-Aware Mongo Template
    participant Store as MongoDB
    Caller->>Repo: next()
    Repo->>Context: tenantId()
    Context-->>Repo: tenant identifier
    Repo->>Mongo: findAndModify by _id, increment value
    Mongo->>Store: Atomic upsert and increment
    Store-->>Mongo: Updated MachineDeliverySequence
    Mongo-->>Repo: Updated sequence document
    Repo-->>Caller: New sequence value
```

## Process Flow

```mermaid
flowchart TD
    Start["next() called"] --> Tenant["Resolve active tenant identifier"]
    Tenant --> Query["Match document by _id"]
    Query --> Increment["Increment value by one"]
    Increment --> Existing{{"Sequence document exists?"}}
    Existing -->|"Yes"| Update["Update existing document atomically"]
    Existing -->|"No"| Create["Upsert tenant sequence document"]
    Update --> ReturnNew["Return updated document"]
    Create --> ReturnNew
    ReturnNew --> Result["Return value to caller"]
```

## Dependency Relationships

The implementation depends on a small set of abstractions and Spring Data MongoDB primitives:

| Dependency | Use In This Module |
| --- | --- |
| `MachineDeliverySequence` | Maps the returned MongoDB document and exposes `getValue()` |
| `TenantAwareMongoTemplate` | Executes the tenant-aware `findAndModify` operation |
| `TenantAwareRepositorySupport` | Supplies the Mongo template and resolves the active tenant through `tenantId()` |
| `MachineDeliverySequenceRepository` | Defines the repository contract implemented by this class |
| `ConditionalOnProperty` | Enables the implementation only when tenant isolation is active |
| `FindAndModifyOptions` | Enables upsert and requests the updated document |
| `Criteria`, `Query`, and `Update` | Express the tenant match and atomic increment |
| `Repository` | Registers the class as a Spring repository component |

The dependency direction is intentionally narrow:

```mermaid
flowchart TD
    Contract["Machine Delivery Sequence Repository"] --> Impl["Machine Delivery Sequence Repository Impl"]
    Impl --> Domain["Machine Delivery Sequence"]
    Impl --> Support["Tenant-Aware Repository Support"]
    Support --> Template["Tenant-Aware Mongo Template"]
    Impl --> SpringData["Spring Data MongoDB Operations"]
    SpringData --> Database["MongoDB"]
```

## Tenant Isolation Behavior

Tenant isolation is enforced at the lookup boundary by using the tenant identifier as the document `_id`. The implementation does not accept a tenant identifier as a method argument. Instead, it obtains the current tenant from inherited repository support, which keeps the repository API limited to `next()` and prevents callers from selecting an arbitrary tenant through this method.

This design assumes that:

- A valid tenant context is available when `next()` is called.
- `TenantAwareRepositorySupport.tenantId()` returns the identifier that should own the sequence.
- The tenant-aware Mongo template applies the expected database and collection access policy.
- The sequence document's `_id` is compatible with the tenant identifier returned by the support layer.

The provided implementation does not explicitly validate a missing tenant identifier. Any validation or failure behavior for an unavailable tenant context is therefore delegated to the inherited support class or the MongoDB operation.

## Operational Characteristics

### Concurrency

Concurrent calls for different tenants target different `_id` values and can progress independently. Concurrent calls for the same tenant target one MongoDB document and rely on MongoDB's atomic find-and-modify semantics to allocate values without duplicates.

### Initialization

No pre-seeding is required for a tenant. The first call uses upsert behavior to create the sequence document while applying the increment.

### Failure Handling

The method does not catch exceptions. MongoDB, tenant-context, mapping, and infrastructure failures propagate to the caller. Retry behavior, if needed, must be provided by the calling service or a surrounding persistence policy.

### Consistency Boundary

The sequence update is atomic within MongoDB, but it is not shown as part of a transaction with any machine delivery record. Sequence numbers should therefore be treated as allocated identifiers whose gaps are possible after downstream failures.

## Configuration Considerations

The only configuration key directly referenced by this class is:

| Property | Required Value For Activation | Effect |
| --- | --- | --- |
| `openframe.tenant-isolation.enabled` | `true` | Registers this repository implementation as a Spring bean |

MongoDB connection details, tenant context propagation, collection mapping, and write concern are not configured in this class. They must be supplied by the application's broader MongoDB and tenant-isolation configuration.

## Testing And Verification Guidance

Tests for this module should verify behavior at the repository boundary rather than relying only on the returned integer. Useful scenarios include:

1. A first call for a tenant creates a sequence document and returns the expected first incremented value.
2. Repeated calls for one tenant return increasing values.
3. Calls for two tenants maintain independent sequences.
4. Concurrent calls for one tenant return unique values.
5. The implementation is not registered when tenant isolation is disabled.
6. MongoDB or tenant-context failures are propagated according to the surrounding repository policy.

The source provided for this module contains no test class, retry policy, or explicit error translation. Verification should therefore include the inherited tenant-aware support and the document mapping used by the consuming application.

## Summary

Machine Delivery Sequence Repository Impl is a focused, tenant-aware MongoDB adapter. Its `next()` operation uses a single atomic `findAndModify` call with an incrementing update, upsert enabled, and the updated document returned. This gives each tenant a persistent, monotonically increasing allocation sequence while keeping tenant selection inside the repository support layer. The implementation is activated only for tenant-isolated deployments and is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact.
