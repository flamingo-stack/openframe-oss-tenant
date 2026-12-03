# Oauth Repositories

The Oauth Repositories module provides the MongoDB persistence boundary for OAuth token records used by OpenFrame services. It is implemented by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and contributes one Spring Data repository: `OAuthTokenRepository`.

The repository supports standard CRUD operations through Spring Data MongoDB and adds lookups by access token and refresh token. Both token lookups return `Optional` values so callers can explicitly handle missing credentials without receiving `null`.

## Module Scope

The Oauth Repositories module is intentionally small. It does not issue tokens, validate OAuth grants, refresh credentials, or define the `OAuthToken` document. Its responsibility is to expose persistence operations for that document.

| Responsibility | Implementation |
| --- | --- |
| Persist OAuth token records | Inherited from `MongoRepository<OAuthToken, String>` |
| Retrieve a record by access token | `findByAccessToken(String accessToken)` |
| Retrieve a record by refresh token | `findByRefreshToken(String refreshToken)` |
| Register the repository with Spring | `@Repository` |
| Storage technology | MongoDB through Spring Data MongoDB |

## Source And Ownership

The implementation is supplied by the OpenFrame OSS Library rather than declared in this repository. The source file is [`OAuthTokenRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/oauth/OAuthTokenRepository.java).

In this deployment, the repository is consumed through the pinned `com.openframe.oss:openframe-data-mongo-sync` library dependency at version `7.0.11`.

## Architecture Overview

The repository sits between application services that need token persistence and the MongoDB data layer. Spring discovers the interface as a repository bean and generates the implementation at runtime.

```mermaid
flowchart LR
    Service["OAuth-Aware Service"] --> Repository["OAuthTokenRepository"]
    Repository --> Spring["Spring Data MongoDB"]
    Spring --> Mongo["MongoDB OAuth Token Collection"]
    Document["OAuthToken Document"] --> Repository
```

### Architectural Boundaries

- **Application services** decide when a token must be stored or retrieved.
- **`OAuthTokenRepository`** defines the persistence contract specific to OAuth tokens.
- **Spring Data MongoDB** supplies the generated repository implementation and translates method names into MongoDB queries.
- **MongoDB** stores the `OAuthToken` records.
- **`OAuthToken`** is the persisted document type referenced by the repository, but its schema is outside this module's supplied component.

## Repository Contract

The complete repository contract is an interface extending `MongoRepository<OAuthToken, String>`:

```java
@Repository
public interface OAuthTokenRepository extends MongoRepository<OAuthToken, String> {
    Optional<OAuthToken> findByAccessToken(String accessToken);

    Optional<OAuthToken> findByRefreshToken(String refreshToken);
}
```

### Inherited Persistence Operations

Because the repository extends `MongoRepository`, callers receive the standard Spring Data operations for an entity whose identifier type is `String`. These operations include the usual create, read, update, delete, existence, and collection-oriented methods provided by the framework.

The module does not override those operations. Consequently, transaction behavior, generated query execution, mapping, and database connectivity are governed by the application's Spring Data MongoDB configuration.

### Access-Token Lookup

`findByAccessToken(String accessToken)` expresses a derived query over the `accessToken` property of an `OAuthToken` document.

Expected behavior:

1. The caller supplies an access-token value.
2. Spring Data derives a MongoDB equality query from the method name.
3. A matching `OAuthToken` is returned inside `Optional`.
4. No match is represented by `Optional.empty()`.

The method does not define token parsing, normalization, expiration checks, or authorization decisions.

### Refresh-Token Lookup

`findByRefreshToken(String refreshToken)` follows the same derived-query pattern for the `refreshToken` property.

Expected behavior:

1. The caller supplies a refresh-token value.
2. Spring Data queries the corresponding document property.
3. A matching `OAuthToken` is returned inside `Optional`.
4. No match is represented by `Optional.empty()`.

Refresh-token rotation, validity windows, revocation, and replacement policies belong to the calling authentication workflow rather than this repository contract.

## Data Flow

The following flow describes a typical read operation. The repository itself is synchronous because it extends the synchronous `MongoRepository` interface.

```mermaid
flowchart TD
    Request["Authentication Request"] --> Service["OAuth-Aware Service"]
    Service --> Choice{{"Lookup Type"}}
    Choice -->|"Access token"| Access["findByAccessToken"]
    Choice -->|"Refresh token"| Refresh["findByRefreshToken"]
    Access --> Query["Spring Data Derived Query"]
    Refresh --> Query
    Query --> Mongo["MongoDB"]
    Mongo --> Result["Optional OAuthToken"]
    Result --> Service
    Service --> Response["Authentication Workflow Result"]
```

## Component Interaction

The persistence interaction is deliberately narrow. The caller selects one repository method, while Spring Data performs query creation, mapping, and execution.

```mermaid
sequenceDiagram
    participant Caller as OAuth-Aware Service
    participant Repo as OAuthTokenRepository
    participant Spring as Spring Data MongoDB
    participant DB as MongoDB
    Caller->>Repo: findByAccessToken or findByRefreshToken
    Repo->>Spring: Execute derived repository query
    Spring->>DB: Query OAuthToken document
    DB-->>Spring: Matching document or no result
    Spring-->>Repo: Optional OAuthToken
    Repo-->>Caller: Optional result
```

## Persistence Lifecycle

The repository participates in two broad lifecycle paths:

- **Write path:** application code uses inherited `save` operations to insert or update an `OAuthToken` record.
- **Read path:** application code uses one of the two token-specific finder methods to retrieve a record.
- **Removal path:** application code may use inherited delete operations when a token must be removed.

```mermaid
stateDiagram-v2
    [*] --> NotPersisted
    NotPersisted --> Persisted: save OAuthToken
    Persisted --> Persisted: update OAuthToken
    Persisted --> Readable: find by access or refresh token
    Readable --> Persisted: use returned record
    Persisted --> Removed: delete OAuthToken
    Removed --> [*]
    NotPersisted --> NotFound: lookup returns empty
    NotFound --> [*]
```

## Query And Result Semantics

### Query Derivation

The two custom methods use Spring Data's method-name query derivation. The property names embedded in the method names must correspond to properties exposed by `OAuthToken`:

- `findByAccessToken` targets `accessToken`.
- `findByRefreshToken` targets `refreshToken`.

No explicit query annotation is present in the supplied component. Query shape, mapping, and execution are therefore delegated to Spring Data MongoDB.

### Optional Results

Both methods return `Optional<OAuthToken>` rather than a nullable entity. Callers should treat an empty result as a normal lookup outcome and decide whether it means an unknown token, an expired or removed token, or another authentication failure according to the surrounding service's policy.

The repository does not guarantee that a token is valid merely because a document is found. Presence checks such as expiration, revocation, client association, or tenant ownership must be implemented by the consuming authentication workflow if those fields and policies apply.

### Identifier Type

The repository declares `String` as the entity identifier type. Any inherited identifier-based operation therefore expects the `OAuthToken` document's identifier to be represented as a string.

## Configuration And Runtime Integration

The `@Repository` annotation makes the interface eligible for Spring's repository scanning. At runtime, the application must provide the surrounding MongoDB configuration, including:

- A MongoDB connection and database selection.
- Spring Data MongoDB repository scanning.
- Mapping support for `OAuthToken`.
- Any required tenant-isolation or MongoDB infrastructure configuration supplied by the parent data module.

Those settings are not declared in the supplied `OAuthTokenRepository` source and should be inspected in the consuming application's configuration when troubleshooting connectivity or mapping issues.

## Error Handling Considerations

The repository contract exposes absence through `Optional.empty()`, but database failures remain possible. Callers should account for infrastructure errors such as connection failures, timeouts, serialization problems, and mapping exceptions. These errors are not converted into authentication-specific exceptions by this module.

A robust caller should keep the concerns separate:

1. Handle repository infrastructure failures according to the service's resilience policy.
2. Interpret an empty optional as a missing record.
3. Apply token-specific validation only after a record is found.
4. Avoid exposing token values in logs or error messages.

## Security Considerations

OAuth access and refresh tokens are credentials. The repository's API accepts raw token strings, so callers should:

- Avoid logging method arguments or returned token documents.
- Restrict repository access to trusted authentication and session components.
- Apply expiration and revocation checks outside the persistence lookup when those fields exist.
- Preserve tenant and user isolation through the application's data-access configuration and authorization rules.
- Treat an empty lookup result as an authentication failure or reauthentication signal where appropriate.

The supplied repository does not itself hash tokens, encrypt fields, enforce uniqueness, or apply authorization checks. Those guarantees must be provided by the document model, database indexes, configuration, and consuming services.

## Testing Guidance

Tests for consumers of the Oauth Repositories module should cover at least:

- A matching access-token lookup.
- A matching refresh-token lookup.
- Empty results for unknown access and refresh tokens.
- Persistence through inherited `save` behavior when the workflow creates or updates a token.
- Mapping of the `OAuthToken` identifier and token fields.
- Database or repository failures surfaced by the surrounding authentication service.
- Tenant isolation and authorization behavior when the application is multi-tenant.

Repository integration tests should use the same MongoDB mapping and configuration assumptions as production. Unit tests for service logic can mock `OAuthTokenRepository`, but should still verify that empty optionals are handled explicitly.

## Operational Troubleshooting

| Symptom | Likely area to inspect |
| --- | --- |
| Repository bean is unavailable | Spring repository scanning and MongoDB module configuration |
| Query fails because a property is missing | `OAuthToken` field names and Spring Data mapping |
| Every lookup returns empty | Stored field names, token normalization, database selection, or tenant context |
| Lookup finds a token that should be invalid | Expiration, revocation, and authorization checks in the calling service |
| Database operation times out | MongoDB connectivity, credentials, network policy, or timeout configuration |
| Token data appears in logs | Logging configuration and exception handling around callers |

## Summary

Oauth Repositories is a focused persistence adapter for OAuth token documents. Its single `OAuthTokenRepository` interface combines Spring Data MongoDB CRUD behavior with two derived equality lookups: one by access token and one by refresh token. It deliberately leaves authentication policy, token lifecycle decisions, security validation, and infrastructure configuration to the services and modules that consume it.
