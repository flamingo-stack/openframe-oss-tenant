# Email Repositories

## Purpose

The Email Repositories module provides the MongoDB-backed email blocking policy used by OpenFrame. It stores blocked email addresses and domains, exposes searchable repository operations for administration, and adapts persisted policy data to the core email-policy interfaces used during registration.

The module is supplied by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library. In this tenant, that dependency is pinned to version `7.0.11`.

The implementation is located in the OpenFrame OSS Library source tree:

- [BlockedEmailAddressRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/BlockedEmailAddressRepository.java)
- [BlockedEmailDomainRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/BlockedEmailDomainRepository.java)
- [StoredBlockedEmailAddressSource](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/StoredBlockedEmailAddressSource.java)
- [StoredBlockedEmailDomainSource](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/StoredBlockedEmailDomainSource.java)

## Architectural Role

Email Repositories sits at the persistence boundary between the core email-policy contracts and MongoDB documents. The repository interfaces inherit standard Spring Data MongoDB behavior, while the source components implement the policy interfaces consumed by higher-level authentication or registration logic.

```mermaid
flowchart LR
    Registration["Registration Policy"] --> AddressSource["Stored Blocked Email Address Source"]
    Registration --> DomainSource["Stored Blocked Email Domain Source"]
    AddressSource --> AddressContract["Blocked Email Address Source Contract"]
    DomainSource --> DomainContract["Blocked Email Domain Source Contract"]
    AddressSource --> AddressRepository["Blocked Email Address Repository"]
    DomainSource --> DomainRepository["Blocked Email Domain Repository"]
    AddressRepository --> Mongo["MongoDB"]
    DomainRepository --> Mongo
```

The policy is intentionally fail-open when MongoDB cannot be queried. A `DataAccessException` is logged and the source returns `false`, meaning the lookup does not block registration by itself. This behavior is explicit in both stored source adapters and prevents a datastore outage from becoming an automatic registration outage.

## Components

### Blocked Email Address Repository

`BlockedEmailAddressRepository` is a Spring Data MongoDB repository for `BlockedEmailAddress` documents keyed by `String` identifiers. It inherits CRUD operations from `MongoRepository`, including identifier existence checks used by the stored source adapter.

It also defines a paginated search operation:

```java
Page<BlockedEmailAddress> findByEmailContainingIgnoreCaseOrReasonContainingIgnoreCase(
        String email, String reason, Pageable pageable);
```

The query matches either the stored email address or its reason, using case-insensitive containment. A `Pageable` argument makes the operation suitable for administrative lists with pagination and sorting.

### Blocked Email Domain Repository

`BlockedEmailDomainRepository` is a Spring Data MongoDB repository for `BlockedEmailDomain` documents keyed by `String` identifiers. In addition to inherited CRUD and existence operations, it provides an explicitly sortable full-list operation:

```java
List<BlockedEmailDomain> findAll(Sort sort);
```

Its paginated search operation matches either the stored domain or its reason, case-insensitively:

```java
Page<BlockedEmailDomain> findByDomainContainingIgnoreCaseOrReasonContainingIgnoreCase(
        String domain, String reason, Pageable pageable);
```

The separate `Sort` overload supports callers that need a complete domain list in a deterministic order without supplying a page request.

### Stored Blocked Email Address Source

`StoredBlockedEmailAddressSource` implements the core `BlockedEmailAddressSource` contract and delegates address decisions to `BlockedEmailAddressRepository.existsById`.

The lookup flow is:

1. Receive a canonical email address.
2. Use the canonical address as the MongoDB identifier.
3. Return the repository existence result.
4. If MongoDB raises a `DataAccessException`, log the address domain and allow the address by returning `false`.

The log deliberately records the domain rather than the complete email address. This preserves useful operational context while avoiding unnecessary exposure of the full address in warning logs. The source uses the shared email canonicalizer to derive the domain for that message.

### Stored Blocked Email Domain Source

`StoredBlockedEmailDomainSource` implements the core `BlockedEmailDomainSource` contract and delegates domain decisions to `BlockedEmailDomainRepository.existsById`.

The source performs one point lookup for the requested domain. Because it reads the repository on every decision, a newly stored blocked domain can affect the next registration without waiting for a cache refresh. On `DataAccessException`, it logs the requested domain and returns `false`, following the same fail-open policy as the address source.

## Request and Failure Flows

### Successful Address Lookup

```mermaid
sequenceDiagram
    participant Policy as "Registration Policy"
    participant Source as "Address Source"
    participant Repository as "Address Repository"
    participant Mongo as "MongoDB"

    Policy->>Source: Check canonical email address
    Source->>Repository: existsById(canonical address)
    Repository->>Mongo: Query address document
    Mongo-->>Repository: Existence result
    Repository-->>Source: true or false
    Source-->>Policy: Block decision
```

### Datastore Failure

```mermaid
sequenceDiagram
    participant Policy as "Registration Policy"
    participant Source as "Stored Policy Source"
    participant Repository as "MongoDB Repository"

    Policy->>Source: Check address or domain
    Source->>Repository: existsById(value)
    Repository-->>Source: DataAccessException
    Source->>Source: Log lookup failure and relevant domain
    Source-->>Policy: false, allow by fail-open policy
```

## Data and Query Semantics

| Concern | Address Policy | Domain Policy |
|---|---|---|
| Document type | `BlockedEmailAddress` | `BlockedEmailDomain` |
| Repository key | `String` | `String` |
| Direct decision lookup | `existsById(canonicalAddress)` | `existsById(domain)` |
| Administrative search | Email or reason, case-insensitive containment | Domain or reason, case-insensitive containment |
| Search result | `Page` | `Page` |
| Full sorted listing | Inherited or caller-defined repository behavior | `findAll(Sort)` |
| Datastore failure | Return `false` | Return `false` |

The address source expects canonical input, while the domain source expects the domain value used by the policy contract. Canonicalization is not performed inside the domain repository adapter; callers are responsible for providing the contract-compatible value.

## Dependency Boundaries

Email Repositories depends on three categories of infrastructure:

- **Spring Data MongoDB:** Supplies `MongoRepository`, `Page`, `Pageable`, and `Sort` behavior.
- **OpenFrame core email contracts:** Supplies `BlockedEmailAddressSource`, `BlockedEmailDomainSource`, and the email address canonicalization utility used for safe address-domain logging.
- **OpenFrame email document model:** Supplies `BlockedEmailAddress` and `BlockedEmailDomain` document types.

The module does not contain registration orchestration, policy composition, or HTTP controllers. Those concerns belong to higher layers that inject the two source components or use the repository interfaces for management operations.

## Operational Considerations

### Consistency

Each policy decision performs a repository existence check rather than reading a long-lived in-memory snapshot. This makes newly inserted or removed block entries visible to subsequent checks, subject to MongoDB read behavior and normal application transaction boundaries.

### Availability Trade-Off

The fail-open behavior prioritizes registration availability over enforcement during MongoDB failures. A database outage can therefore temporarily permit an address or domain that would otherwise be blocked. Operators should treat warning logs from either stored source as an indication that email policy enforcement is degraded.

### Logging

Address lookup failures log the derived domain and the exception message. Domain lookup failures log the requested domain and the exception message. Neither source logs a full email address in its failure message.

### Administrative Search

Search methods are case-insensitive and use containment matching across both the policy value and the recorded reason. Callers should provide a `Pageable` to bound result size. Domain administration can additionally request a sorted full list through the repository's `findAll(Sort)` method.

## Summary

Email Repositories is a small persistence adapter with two responsibilities: provide MongoDB repositories for blocked addresses and domains, and expose those records through the core email-policy source contracts. Its most important behavioral guarantee is fail-open handling of `DataAccessException`: a MongoDB problem is observable through logs but does not independently reject a registration.
