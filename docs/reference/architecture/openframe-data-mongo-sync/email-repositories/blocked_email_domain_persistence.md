# Blocked Email Domain Persistence

## Overview

The Blocked Email Domain Persistence module provides the MongoDB-backed implementation of the blocked-email-domain policy used by OpenFrame. It contains two Spring components from the `openframe-data-mongo-sync` library:

- `BlockedEmailDomainRepository`, a Spring Data MongoDB repository for storing, listing, searching, and paging blocked-domain documents.
- `StoredBlockedEmailDomainSource`, a policy source that answers whether one domain is blocked and converts datastore failures into an allow decision.

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, consumed by OpenFrame OSS Tenant at version `7.0.11`. The source files are maintained in the library repository rather than this tenant repository.

## Module Location And Source

The module belongs to the following library hierarchy:

```text
openframe-data-mongo-sync
└── email-repositories
    └── blocked_email_domain_persistence
```

The implementation source is available in the OpenFrame OSS Library:

- [`BlockedEmailDomainRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/BlockedEmailDomainRepository.java)
- [`StoredBlockedEmailDomainSource.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/email/StoredBlockedEmailDomainSource.java)

## Responsibilities

The module has a deliberately narrow persistence boundary:

1. Store and retrieve `BlockedEmailDomain` documents through Spring Data MongoDB.
2. Provide deterministic, case-insensitive search over the domain and reason fields.
3. Support sorted full-list retrieval and pageable filtered retrieval for administrative data access.
4. Expose a domain-policy query through the shared `BlockedEmailDomainSource` contract.
5. Fail open when MongoDB reports a `DataAccessException`, so a database outage does not independently reject a registration.

The module does not define the blocked-domain document, registration workflow, HTTP endpoint, authorization policy, or MongoDB connection configuration. Those concerns belong to the surrounding library and application modules that assemble this repository.

## Architecture Overview

The repository and policy-source components form a small adapter layer between the email-domain policy contract and MongoDB.

```mermaid
flowchart LR
    PolicyConsumer["Email Policy Consumer"] --> DomainSource["BlockedEmailDomainSource"]
    DomainSource --> StoredSource["StoredBlockedEmailDomainSource"]
    StoredSource --> Repository["BlockedEmailDomainRepository"]
    Repository --> Mongo["MongoDB"]
    Repository --> DomainDocument["BlockedEmailDomain Document"]
```

`StoredBlockedEmailDomainSource` is the policy-facing component. It delegates storage access to `BlockedEmailDomainRepository`, which inherits standard CRUD behavior from `MongoRepository<BlockedEmailDomain, String>` and adds module-specific query methods.

## Components

### Blocked Email Domain Repository

`BlockedEmailDomainRepository` is a Spring `@Repository` interface in the `com.openframe.data.repository.email` package. It extends `MongoRepository<BlockedEmailDomain, String>`, giving the application standard persistence operations keyed by a `String` identifier.

The interface declares two additional query operations:

| Method | Purpose |
| --- | --- |
| `findAll(Sort sort)` | Returns all blocked-domain documents in the requested sort order. |
| `findByDomainContainingIgnoreCaseOrReasonContainingIgnoreCase(String domain, String reason, Pageable pageable)` | Returns a page of documents where either the domain or reason contains the corresponding search text, without case sensitivity. |

The second method is a Spring Data derived query. Its name expresses an OR condition between two case-insensitive containment predicates:

```text
(domain contains searchDomain, ignoring case)
OR
(reason contains searchReason, ignoring case)
```

The method accepts a `Pageable`, so callers can control page size, page number, and sort through the Spring Data abstraction.

### Stored Blocked Email Domain Source

`StoredBlockedEmailDomainSource` is a Spring `@Component` implementing the shared `BlockedEmailDomainSource` contract. Lombok supplies constructor injection through `@RequiredArgsConstructor`, and `@Slf4j` supplies the warning logger.

Its `isBlocked(String domain)` operation performs exactly one repository existence lookup:

1. Call `repository.existsById(domain)`.
2. Return the repository result when the lookup succeeds.
3. Catch `DataAccessException` when the datastore cannot answer.
4. Log a warning containing the queried domain and exception message.
5. Return `false`, allowing the caller to proceed.

This is an intentional fail-open policy. A domain is blocked only when the persistence layer positively confirms that the domain exists as an identifier. A failed lookup is not treated as evidence that the domain is blocked.

## Query And Decision Flows

### Policy Lookup Flow

```mermaid
flowchart TD
    Start["Domain policy check"] --> Lookup["Call existsById(domain)"]
    Lookup --> Decision{{"Datastore lookup succeeds?"}}
    Decision -->|"Yes"| Exists["Use repository boolean"]
    Decision -->|"No"| Catch["Catch DataAccessException"]
    Catch --> Warn["Write warning log"]
    Warn --> Allow["Return false, allow domain"]
    Exists --> Result["Return blocked or allowed result"]
```

The flow has no retry or fallback datastore in this module. It also does not normalize, transform, or otherwise modify the supplied domain before passing it to `existsById`.

### Administrative Search Flow

```mermaid
sequenceDiagram
    participant Caller as Administrative Caller
    participant Repo as BlockedEmailDomainRepository
    participant Mongo as MongoDB
    Caller->>Repo: Request sorted list or filtered page
    Repo->>Mongo: Execute Spring Data query
    Mongo-->>Repo: Documents and page metadata
    Repo-->>Caller: List or Page of blocked domains
```

Administrative callers can use the inherited CRUD methods in addition to the two declared methods. The module itself does not expose a controller or define the caller-facing transport format.

## Persistence Contract

### Identifier-Based Blocking

The policy source uses `existsById(domain)`. Therefore, the value passed to `isBlocked` is used as the repository identifier for the existence check. The implementation does not query the `domain` property using a separate derived method.

This distinction matters when maintaining the document model: the identifier used by the persistence mapping must represent the domain values expected by the policy caller. The `BlockedEmailDomain` document definition is outside the two components supplied for this module, so this page does not infer additional fields, indexes, or collection names.

### List Retrieval

`findAll(Sort sort)` is intended for callers that need all stored records in a specified order. Sorting is delegated to Spring Data MongoDB; this module does not impose a default sort.

### Filtered Retrieval

`findByDomainContainingIgnoreCaseOrReasonContainingIgnoreCase` supports searching across two fields with an OR relationship. The query is pageable and therefore suitable for interfaces that need bounded result sets rather than loading every record at once.

The query behavior can be summarized as follows:

```text
Input:
  domain = domain search fragment
  reason = reason search fragment
  pageable = page, size, and optional sort

Match:
  domain contains domain, ignoring case
  OR reason contains reason, ignoring case

Output:
  Page<BlockedEmailDomain>
```

## Error Handling And Availability Semantics

Only the policy lookup in `StoredBlockedEmailDomainSource` defines explicit error handling. `DataAccessException` is caught, logged at warning level, and converted to `false`.

This creates the following availability behavior:

| Condition | `isBlocked` result | Meaning |
| --- | --- | --- |
| Identifier exists | `true` | The domain is blocked. |
| Identifier does not exist | `false` | The domain is not blocked by this source. |
| MongoDB access failure | `false` | Allow the domain and record a warning. |

The fail-open behavior is intentionally limited to this source method. It does not claim that other repository operations, such as administrative searches or writes, silently succeed after a database error. Those operations retain the normal Spring Data exception behavior unless handled by their callers.

## Dependency Relationships

```mermaid
classDiagram
    class BlockedEmailDomainSource {
        <<interface>>
        +isBlocked(domain: String) boolean
    }
    class StoredBlockedEmailDomainSource {
        -repository: BlockedEmailDomainRepository
        +isBlocked(domain: String) boolean
    }
    class BlockedEmailDomainRepository {
        <<interface>>
        +findAll(sort: Sort) List~BlockedEmailDomain~
        +findByDomainContainingIgnoreCaseOrReasonContainingIgnoreCase(domain: String, reason: String, pageable: Pageable) Page~BlockedEmailDomain~
    }
    class BlockedEmailDomain {
        <<document>>
    }
    BlockedEmailDomainSource <|.. StoredBlockedEmailDomainSource
    StoredBlockedEmailSource --> BlockedEmailDomainRepository
    BlockedEmailDomainRepository --> BlockedEmailDomain
```

The `StoredBlockedEmailSource` label in the diagram represents `StoredBlockedEmailDomainSource`; the shortened label keeps the diagram readable. The concrete Java type is `StoredBlockedEmailDomainSource`.

At runtime, the library supplies the following dependency chain:

```text
OpenFrame OSS Tenant
  └── com.openframe.oss:openframe-data-mongo-sync:7.0.11
      ├── BlockedEmailDomainRepository
      └── StoredBlockedEmailDomainSource
          └── BlockedEmailDomainSource contract
```

## Runtime Integration

The `@Repository` and `@Component` annotations allow Spring component scanning and repository configuration to assemble the implementation. Constructor injection ensures that `StoredBlockedEmailDomainSource` cannot be created without a repository instance.

The module expects the surrounding application to provide:

- A configured Spring Data MongoDB context.
- A compatible `BlockedEmailDomain` document type.
- A consumer of the `BlockedEmailDomainSource` contract.
- MongoDB availability when a positive policy decision is required.

No endpoint, scheduled task, message subscription, or write workflow is declared in the supplied source. Consequently, this module should be treated as a reusable persistence and policy adapter rather than a standalone service.

## Operational Considerations

### Monitoring

A failed policy lookup emits a warning with the queried domain and the datastore exception message. Operators should monitor these warnings because fail-open behavior can temporarily permit domains that would normally be blocked.

### Consistency

Because `isBlocked` performs a fresh repository existence lookup for each call, a successfully committed domain entry can affect the next lookup without an application-level cache delay. The source does not cache positive or negative results.

### Security And Privacy

The warning message includes the queried domain. Logging policies should account for the fact that email-domain values can be tenant-sensitive configuration data. The source does not log the full document or reason field during a failed lookup.

### Failure Boundaries

The source handles `DataAccessException` from the existence lookup only. Failures outside that exception hierarchy, configuration errors during startup, and failures in unrelated list or search operations are not converted by this class.

## Testing Guidance

Tests for this module should verify the observable contract without assuming implementation details beyond the supplied code:

1. A repository result of `true` causes `isBlocked` to return `true`.
2. A repository result of `false` causes `isBlocked` to return `false`.
3. `existsById` receives the exact domain argument supplied to `isBlocked`.
4. A `DataAccessException` causes a warning and a `false` result.
5. The filtered repository method represents an OR between case-insensitive domain and reason containment.
6. The paged search passes the supplied `Pageable` through to the repository abstraction.
7. Sorted retrieval passes the supplied `Sort` through to `findAll`.

Tests should avoid asserting an unverified MongoDB collection name, index strategy, normalization rule, or document field mapping because those definitions are not present in the module components supplied here.

## Summary

Blocked Email Domain Persistence is a focused MongoDB adapter. `BlockedEmailDomainRepository` provides standard persistence plus sorted and pageable search operations, while `StoredBlockedEmailDomainSource` turns identifier existence into the blocked-domain policy decision. Its explicit fail-open handling protects registration availability during datastore failures, while warning logs preserve operational visibility into those degraded decisions.
