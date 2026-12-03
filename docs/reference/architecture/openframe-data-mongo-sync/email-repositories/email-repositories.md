# Email Repositories

## Overview

The Email Repositories module provides MongoDB-backed email and domain blocklist access for OpenFrame. It is implemented by the `com.openframe.oss:openframe-data-mongo-sync` library from OpenFrame OSS Library and is consumed at runtime by the tenant service.

The module has two responsibilities:

- Persist and search blocked email addresses and blocked email domains.
- Expose stored blocklist data through policy-source components that answer whether a canonical email address or domain is blocked.

The policy sources fail open when MongoDB access fails. A datastore failure therefore allows the registration decision to continue rather than blocking a registration solely because the blocklist cannot be read.

## Architecture Overview

```mermaid
flowchart LR
    Registration["Registration Policy"] --> AddressSource["Stored Blocked Email Address Source"]
    Registration --> DomainSource["Stored Blocked Email Domain Source"]
    AddressSource --> AddressRepository["Blocked Email Address Repository"]
    DomainSource --> DomainRepository["Blocked Email Domain Repository"]
    AddressRepository --> Mongo["MongoDB"]
    DomainRepository --> Mongo
    AddressRepository --> AddressDocument["Blocked Email Address Document"]
    DomainRepository --> DomainDocument["Blocked Email Domain Document"]
```

`BlockedEmailAddressRepository` and `BlockedEmailDomainRepository` are Spring Data MongoDB repositories. `StoredBlockedEmailAddressSource` and `StoredBlockedEmailDomainSource` adapt those repositories to the policy interfaces from the OpenFrame core email package.

## Runtime Flow

A policy check follows a short, direct path:

1. A registration-related component supplies a canonical email address or normalized domain to a policy source.
2. The address source checks the address repository by identifier.
3. The domain source checks the domain repository by identifier.
4. A matching MongoDB document returns `true`.
5. A missing document returns `false`.
6. A `DataAccessException` is logged and also returns `false`, applying the module's fail-open behavior.

```mermaid
sequenceDiagram
    participant Registration as "Registration Policy"
    participant AddressSource as "Address Policy Source"
    participant DomainSource as "Domain Policy Source"
    participant Mongo as "MongoDB"

    Registration->>AddressSource: Check canonical email address
    AddressSource->>Mongo: existsById(address)
    Mongo-->>AddressSource: Match or no match
    AddressSource-->>Registration: Blocked or allowed
    Registration->>DomainSource: Check normalized domain
    DomainSource->>Mongo: existsById(domain)
    Mongo-->>DomainSource: Match or no match
    DomainSource-->>Registration: Blocked or allowed
```

## Repository Components

### Blocked Email Address Repository

`BlockedEmailAddressRepository` is a Spring `MongoRepository` for `BlockedEmailAddress` documents keyed by `String` identifiers. In addition to inherited CRUD operations, it supports a paginated, case-insensitive search across both the email and reason fields:

- `findByEmailContainingIgnoreCaseOrReasonContainingIgnoreCase(String email, String reason, Pageable pageable)`

The inherited `existsById` operation is used by `StoredBlockedEmailAddressSource` for an exact blocklist lookup. The repository does not perform canonicalization itself; callers provide the address representation used as the document identifier.

[View BlockedEmailAddressRepository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/BlockedEmailAddressRepository.java)

### Blocked Email Domain Repository

`BlockedEmailDomainRepository` is a Spring `MongoRepository` for `BlockedEmailDomain` documents keyed by `String` identifiers. It provides:

- `findAll(Sort sort)` for ordered retrieval.
- `findByDomainContainingIgnoreCaseOrReasonContainingIgnoreCase(String domain, String reason, Pageable pageable)` for paginated searches across domain and reason.
- The inherited `existsById` operation for exact domain blocklist checks.

The repository is marked as a Spring repository component and is injected into the stored domain policy source.

[View BlockedEmailDomainRepository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/BlockedEmailDomainRepository.java)

## Policy Source Components

### Stored Blocked Email Address Source

`StoredBlockedEmailAddressSource` implements `BlockedEmailAddressSource` from the OpenFrame core email package. Its `isBlocked(String canonicalAddress)` method performs an exact repository lookup with `existsById(canonicalAddress)`.

The component is managed by Spring and uses constructor injection through Lombok's `@RequiredArgsConstructor`. If MongoDB raises a `DataAccessException`, the source:

- Logs a warning containing only the address domain and exception message.
- Returns `false`.
- Allows the broader registration policy to continue without treating the infrastructure failure as an address block.

The source derives the domain for logging through `EmailAddressCanonicalizer.domainOf`. This limits the logged identifier to a domain rather than logging the full email address.

[View StoredBlockedEmailAddressSource source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/StoredBlockedEmailAddressSource.java)

### Stored Blocked Email Domain Source

`StoredBlockedEmailDomainSource` implements `BlockedEmailDomainSource`. Its `isBlocked(String domain)` method performs one exact lookup using `BlockedEmailDomainRepository.existsById(domain)`.

Like the address source, it is a Spring component with constructor-injected dependencies and fails open on `DataAccessException`. The warning includes the queried domain and exception message, which gives operators a useful diagnostic without changing the policy result.

The one-point lookup design means a newly stored domain entry is considered on the next policy check; the source does not maintain a process-local cache.

[View StoredBlockedEmailDomainSource source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/StoredBlockedEmailDomainSource.java)

## Data And Error Semantics

### Exact Lookup Semantics

The policy sources use repository identifiers for exact membership checks. Search methods on the repositories are intended for administrative or supporting workflows, while registration policy checks use `existsById`.

The address source expects a canonical address. Canonicalization is outside this module and is represented by the `canonicalAddress` method argument and the use of `EmailAddressCanonicalizer.domainOf` for safe diagnostic logging.

The domain source expects the domain form used by the caller and repository identifier. This module does not itself describe case normalization or public-suffix handling, so those concerns remain with the caller and the data-ingestion path.

### Fail-Open Behavior

Both policy sources deliberately return `false` when MongoDB access raises `DataAccessException`. This means:

- A stored matching entry blocks the corresponding address or domain.
- A missing entry allows the policy check to proceed.
- A database access failure also allows the policy check to proceed, while emitting a warning.

This behavior prevents a blocklist outage from becoming an automatic registration outage. It also means operational monitoring should treat lookup warnings as important because a database failure temporarily disables enforcement of stored entries.

## Integration Boundaries

The module depends on the following surrounding contracts and infrastructure:

- **Spring Data MongoDB:** Supplies `MongoRepository`, pagination, sorting, and exception types.
- **OpenFrame email policy contracts:** Supplies `BlockedEmailAddressSource` and `BlockedEmailDomainSource`.
- **OpenFrame email canonicalization:** Supplies `EmailAddressCanonicalizer.domainOf` for address-domain extraction in warning logs.
- **MongoDB:** Stores the blocked address and domain documents and answers exact membership queries.

The module does not define controllers, HTTP routes, registration orchestration, canonicalization rules, or MongoDB connection configuration. Those responsibilities belong to the consuming services and shared configuration layers.

## Operational Considerations

- Ensure the MongoDB repositories are included in the application's Spring component and repository scanning configuration.
- Monitor warnings from the stored address and domain sources because fail-open behavior can temporarily bypass persisted blocklist enforcement.
- Keep identifiers consistent with the canonical address and domain formats used by the registration policy.
- Use the repository search methods for paginated administrative views rather than replacing exact policy checks with broad text searches.
- Treat the `reason` fields as searchable metadata; they do not participate in exact block decisions performed by `existsById`.

## Component Summary

| Component | Role | Primary Operation |
| --- | --- | --- |
| `BlockedEmailAddressRepository` | MongoDB repository for blocked addresses | Exact existence checks and paginated email/reason search |
| `BlockedEmailDomainRepository` | MongoDB repository for blocked domains | Exact existence checks, sorted listing, and paginated domain/reason search |
| `StoredBlockedEmailAddressSource` | Address block policy adapter | `existsById(canonicalAddress)` with fail-open error handling |
| `StoredBlockedEmailDomainSource` | Domain block policy adapter | `existsById(domain)` with fail-open error handling |

## Dependency And Ownership

The Email Repositories module is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by this repository at version `7.0.11`. The source implementations are maintained in the library repository, while this tenant repository assembles and runs the library as part of its service deployment.
