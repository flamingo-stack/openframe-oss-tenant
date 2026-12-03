# Blocked Email Address Persistence

## Overview

The Blocked Email Address Persistence module provides the MongoDB-backed implementation used to determine whether an individual email address is blocked. It is part of the `com.openframe.oss:openframe-data-mongo-sync` library, consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module contains two collaborating components:

- `BlockedEmailAddressRepository` exposes Spring Data MongoDB persistence and paginated search for blocked-address records.
- `StoredBlockedEmailAddressSource` adapts the repository to the core `BlockedEmailAddressSource` policy interface and performs fail-open exact-address lookups.

The module does not decide the complete email policy by itself. The core email-policy layer combines this address source with configured domain lists, persisted domain sources, and optional disposable-domain checks.

## Module Position

The source files are supplied by the OpenFrame OSS Library and assembled into this tenant service through the pinned `openframe-data-mongo-sync` dependency.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"7.0.11"| MongoSync["openframe-data-mongo-sync"]
    MongoSync --> Repository["BlockedEmailAddressRepository"]
    MongoSync --> Source["StoredBlockedEmailAddressSource"]
    Source --> Contract["BlockedEmailAddressSource"]
    Contract --> Policy["EmailDomainPolicy"]
    Repository --> Mongo["MongoDB"]
```

### Source Files

- [`BlockedEmailAddressRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/BlockedEmailAddressRepository.java)
- [`StoredBlockedEmailAddressSource.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/StoredBlockedEmailAddressSource.java)

## Responsibilities

### Persistence Adapter

`BlockedEmailAddressRepository` is a Spring `@Repository` interface extending `MongoRepository<BlockedEmailAddress, String>`. Spring Data supplies the standard CRUD operations, while the module adds a derived query for administrative or operational searches:

```java
Page<BlockedEmailAddress> findByEmailContainingIgnoreCaseOrReasonContainingIgnoreCase(
        String email, String reason, Pageable pageable);
```

The repository therefore supports:

- exact record operations through the string identifier;
- paginated, case-insensitive matching against either the email or reason fields;
- MongoDB persistence without handwritten query implementation code.

### Policy Source

`StoredBlockedEmailAddressSource` is a Spring `@Component` implementing the core `BlockedEmailAddressSource` contract. Its public operation is:

```java
boolean isBlocked(String canonicalAddress)
```

The source delegates to `repository.existsById(canonicalAddress)`. Because the canonical address is the record identifier, this is an exact lookup rather than a substring or domain lookup.

### Failure Behavior

Database access failures are deliberately fail-open. If MongoDB raises a Spring `DataAccessException`, the source:

1. logs a warning containing only the canonical domain and exception message;
2. returns `false`;
3. allows the caller to continue without treating the address as blocked solely because the database is unavailable.

This behavior prevents a persistence outage from independently stopping registration or another email-validation path. It also avoids logging the complete email address in the warning.

## Data Model

The repository stores `BlockedEmailAddress` documents in the `blocked_email_addresses` MongoDB collection. The email field is the document identifier. The persistence contract expects that identifier to already be in the canonical form produced by the shared email canonicalizer.

The stored record contains:

| Field | Role |
| --- | --- |
| `email` | Canonical email address and MongoDB document ID used for exact lookup. |
| `reason` | Explanation associated with the block; included in the repository search query. |
| `addedBy` | Actor or source that added the record. |
| `createdAt` | Caller-supplied creation timestamp. |

The repository does not canonicalize, validate, or transform records. Canonicalization is an upstream responsibility, and callers must use the same canonical representation when creating records and querying the source.

## Address Canonicalization

The source receives a canonical address from the policy layer. The shared canonicalizer trims and lowercases addresses, removes plus-tags from local parts, and applies Gmail-specific normalization for `gmail.com` and `googlemail.com`. Consequently, an address lookup must use the normalized value expected by the stored document ID.

The source itself calls `domainOf` only when it needs to produce a safe diagnostic log message after a database failure. It does not use the domain as the lookup key and does not implement blocked-domain behavior.

## Runtime Flow

The normal lookup path is:

```mermaid
flowchart TD
    Request["Email policy request"] --> Canonicalize["Canonicalize email address"]
    Canonicalize --> AddressSource["StoredBlockedEmailAddressSource.isBlocked"]
    AddressSource --> Exists["BlockedEmailAddressRepository.existsById"]
    Exists --> MongoLookup["Exact MongoDB ID lookup"]
    MongoLookup -->|"record exists"| Blocked["Address is blocked"]
    MongoLookup -->|"record absent"| NotBlocked["Address is not blocked"]
    MongoLookup -->|"DataAccessException"| Warn["Log domain-only warning"]
    Warn --> NotBlocked
```

At the policy level, the address result is evaluated before the domain result:

```mermaid
flowchart TD
    Email["Email address"] --> Policy["EmailDomainPolicy"]
    Policy --> Address["Check blocked address sources"]
    Address -->|"blocked"| AddressVerdict["BLOCKED_ADDRESS"]
    Address -->|"not blocked"| Domain["Check blocked domain and disposable-domain rules"]
    Domain -->|"blocked"| DomainVerdict["BLOCKED_DOMAIN"]
    Domain -->|"not blocked"| Allowed["ALLOWED"]
```

## Component Interaction

`EmailDomainPolicy` owns the broader decision process. It receives one or more `BlockedEmailAddressSource` implementations and invokes them with a canonical address. `StoredBlockedEmailAddressSource` is the persistence-backed implementation in this module.

The separation provides a stable core contract while keeping MongoDB details in the data layer:

```mermaid
sequenceDiagram
    participant Policy as EmailDomainPolicy
    participant Source as StoredBlockedEmailAddressSource
    participant Repository as BlockedEmailAddressRepository
    participant Database as MongoDB
    Policy->>Source: isBlocked(canonicalAddress)
    Source->>Repository: existsById(canonicalAddress)
    Repository->>Database: Exact ID lookup
    Database-->>Repository: Present or absent
    Repository-->>Source: Boolean result
    Source-->>Policy: Blocked or not blocked
```

When persistence fails, the final part of the interaction changes as follows:

```mermaid
sequenceDiagram
    participant Policy as EmailDomainPolicy
    participant Source as StoredBlockedEmailAddressSource
    participant Repository as BlockedEmailAddressRepository
    participant Database as MongoDB
    Policy->>Source: isBlocked(canonicalAddress)
    Source->>Repository: existsById(canonicalAddress)
    Repository->>Database: Exact ID lookup
    Database-->>Repository: DataAccessException
    Repository-->>Source: DataAccessException
    Source->>Source: Log canonical domain only
    Source-->>Policy: false
```

## Query Semantics

### Exact Block Check

The block check uses `existsById`. It does not inspect `reason`, perform partial matching, or infer a block from the email domain. A record blocks an address only when its identifier matches the canonical address supplied to the source.

### Paginated Search

The derived repository method searches both `email` and `reason` using case-insensitive containment and returns a `Page`. A caller can provide a `Pageable` to control page size and ordering. This search operation is separate from policy enforcement: it helps locate stored records but is not used by `isBlocked`.

## Error Handling And Observability

The persistence adapter catches `DataAccessException`, which covers Spring data-access failures surfaced by the MongoDB repository. Other programming or validation errors are not converted into an allowed result by this component.

The warning identifies the canonical domain rather than the complete address. This reduces exposure of personal data while preserving enough context to diagnose which email domain experienced a lookup problem. The exception message is included as the available database failure detail.

The fail-open rule has an important operational implication: a MongoDB outage can temporarily make persisted address blocks ineffective. Availability of the policy path is prioritized over enforcing a block when the backing store cannot be consulted.

## Persistence And Deployment Considerations

The module requires the MongoDB infrastructure configured for the consuming service. It relies on Spring Data MongoDB repository scanning and on the `BlockedEmailAddress` document mapping supplied by the OpenFrame OSS Library.

Operationally, maintainers should verify:

- MongoDB connectivity and credentials for the tenant deployment.
- Presence of the `blocked_email_addresses` collection or permission for MongoDB to create it on first write.
- Consistent canonicalization between record writers and policy callers.
- Monitoring for the warning emitted when address lookups fail.
- Appropriate pagination when using the email-or-reason search method.

## Testing Surface

The code graph identifies integration coverage for `BlockedEmailAddressRepository` and `StoredBlockedEmailAddressSource`, including the repository integration test application and source-level tests in the OpenFrame OSS Library. The tests are external to this tenant repository because the implementation is supplied by the library artifact.

The most important behaviors to preserve are:

1. an existing canonical ID returns `true`;
2. an absent canonical ID returns `false`;
3. repository data-access failure returns `false` and emits a domain-scoped warning;
4. the paginated search matches either email or reason without case sensitivity;
5. the source remains compatible with the core `BlockedEmailAddressSource` contract.

## Design Boundaries

This module intentionally does not provide:

- email syntax validation;
- email canonicalization before persistence or lookup;
- blocked-domain evaluation;
- disposable-domain detection;
- registration or SSO workflow orchestration;
- policy configuration management;
- direct API or UI endpoints.

Those concerns belong to the shared core email policy, configuration, service, or API layers. The module supplies the durable address-list lookup needed by those layers.

## Summary

Blocked Email Address Persistence is a small but security-sensitive persistence boundary. `BlockedEmailAddressRepository` provides MongoDB CRUD and paginated search, while `StoredBlockedEmailAddressSource` exposes exact canonical-address checks through the core email-policy contract. Its fail-open handling keeps database failures from blocking users by accident, but makes MongoDB availability and warning monitoring important to the effective enforcement of stored address blocks.
