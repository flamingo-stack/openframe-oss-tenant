# Email Repositories

## Purpose

The Email Repositories module provides MongoDB persistence and policy-source adapters for blocked email addresses and domains. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, which this repository consumes at version `7.0.11`.

The module supports two related responsibilities:

- Persisting blocked-address and blocked-domain records through Spring Data MongoDB repositories.
- Exposing those stored records as email-policy sources that can answer whether a canonical address or domain is blocked.

The policy adapters fail open when MongoDB returns a `DataAccessException`: a datastore outage does not independently prevent registration. The adapters log the failure while allowing the lookup to continue.

## Architecture Overview

```mermaid
flowchart LR
    PolicyEngine["Email Policy Consumer"] --> AddressSource["Stored Blocked Email Address Source"]
    PolicyEngine --> DomainSource["Stored Blocked Email Domain Source"]
    AddressSource --> AddressRepository["Blocked Email Address Repository"]
    DomainSource --> DomainRepository["Blocked Email Domain Repository"]
    AddressRepository --> AddressCollection[("MongoDB Address Collection")]
    DomainRepository --> DomainCollection[("MongoDB Domain Collection")]
    AddressSource --> Canonicalizer["Email Address Canonicalizer"]
```

The policy interfaces and canonicalization utility come from the library's `openframe-core` artifact. The persistence interfaces and source implementations come from `openframe-data-mongo-sync`. This separation keeps policy contracts independent from the MongoDB implementation while allowing the application to discover the adapters as Spring components.

## Components

### Blocked Email Address Persistence

The address repository extends `MongoRepository<BlockedEmailAddress, String>`. Its identifier is the stored address key, so `existsById` can perform an exact block lookup. It also provides a case-insensitive, paginated search over both the email address and the reason associated with a block.

See the detailed [Blocked Email Address Persistence](email-repositories/blocked_email_address_persistence/blocked_email_address_persistence.md) documentation.

### Blocked Email Domain Persistence

The domain repository extends `MongoRepository<BlockedEmailDomain, String>`. It supports exact identifier lookup for policy decisions, sorted full retrieval, and a case-insensitive, paginated search over the domain and block reason.

See the detailed [Blocked Email Domain Persistence](email-repositories/blocked_email_domain_persistence/blocked_email_domain_persistence.md) documentation.

### Stored Policy Sources

`StoredBlockedEmailAddressSource` implements the library's `BlockedEmailAddressSource` contract. It receives a canonical address, checks the address repository, and derives only the domain for warning logs when a lookup fails.

`StoredBlockedEmailDomainSource` implements `BlockedEmailDomainSource`. It checks one requested domain at a time, so a newly stored domain block is visible to the next lookup without requiring a local cache refresh.

Both source adapters are Spring-managed components and use constructor injection through Lombok's required-arguments constructor generation. Both catch `DataAccessException`, log the failure, and return `false`.

## Runtime Flow

```mermaid
sequenceDiagram
    participant Consumer as "Email Policy Consumer"
    participant Source as "Stored Policy Source"
    participant Repo as "Mongo Repository"
    participant Mongo as "MongoDB"

    Consumer->>Source: Ask whether address or domain is blocked
    Source->>Repo: Perform exact identifier lookup
    Repo->>Mongo: Query stored block record
    alt Record exists
        Mongo-->>Repo: Matching record
        Repo-->>Source: true
        Source-->>Consumer: Blocked
    else Record is absent
        Mongo-->>Repo: No matching record
        Repo-->>Source: false
        Source-->>Consumer: Allowed
    else MongoDB access fails
        Mongo-->>Repo: DataAccessException
        Repo-->>Source: Exception
        Source-->>Consumer: false, with warning log
    end
```

## Data Access Behavior

The repositories use Spring Data's method-name query derivation:

- Address search matches `email` or `reason`, ignoring case, and returns a `Page` controlled by `Pageable`.
- Domain search matches `domain` or `reason`, ignoring case, and returns a `Page` controlled by `Pageable`.
- Domain listing accepts an explicit `Sort` so callers control ordering.
- Exact policy checks use `existsById`, avoiding unnecessary document loading.

The module does not define document classes or the policy contracts itself. Those types are supplied by the consumed OpenFrame OSS Library artifacts. The source files are maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/).

## Failure Semantics and Observability

A repository access failure is deliberately non-blocking for registration policy evaluation:

1. The source catches `DataAccessException`.
2. It writes a warning through SLF4J.
3. The address source logs the derived domain rather than the full address.
4. The domain source logs the requested domain.
5. The source returns `false`, treating the failed lookup as not blocked.

This behavior favors availability, but it also means operators should monitor warning logs and MongoDB health. A `false` result after an access failure is not equivalent to a confirmed absence of a block.

## Dependency Placement

```mermaid
flowchart TD
    Core["openframe-core email contracts"] --> Sources["Stored policy sources"]
    MongoSync["openframe-data-mongo-sync"] --> Repositories["Mongo repositories"]
    MongoSync --> Sources
    Repositories --> MongoDB[("MongoDB")]
    Sources --> Registration["Registration policy evaluation"]
```

The tenant service consumes the library's MongoDB synchronization artifact at version `7.0.11`. The email repository code is library code assembled into the tenant runtime rather than a repository-local implementation.

## Operational Considerations

- Ensure MongoDB connectivity and the expected blocked-email collections are available before relying on stored policy enforcement.
- Use the paginated search methods for administrative or diagnostic views rather than loading unbounded address results.
- Provide an explicit sort when displaying all blocked domains.
- Treat warning logs from either source as a policy-availability signal.
- Preserve canonicalization before address lookups so the repository identifier matches the stored address representation.

## Documentation Map

The detailed component documentation is organized beneath this module:

- [Blocked Email Address Persistence](email-repositories/blocked_email_address_persistence/blocked_email_address_persistence.md) covers exact canonical-address checks, address search, and fail-open behavior.
- [Blocked Email Domain Persistence](email-repositories/blocked_email_domain_persistence/blocked_email_domain_persistence.md) covers domain existence checks, sorted retrieval, filtered search, and fail-open behavior.

## Scope and Limitations

This module documents persistence and lookup adapters only. It does not define how blocked records are created, how registration policy is composed, or how the MongoDB document mappings are configured. Those concerns belong to the consuming services and the corresponding library modules.
