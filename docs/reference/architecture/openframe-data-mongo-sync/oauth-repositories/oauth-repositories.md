# Oauth Repositories

The Oauth Repositories module provides the MongoDB persistence boundary for OAuth tokens used by OpenFrame services. It is implemented by `OAuthTokenRepository`, a Spring Data MongoDB repository supplied by the OpenFrame OSS Library and consumed by this tenant repository through the `com.openframe.oss:openframe-data-mongo-sync` artifact.

The module has one documented core component and exposes two purpose-built lookup operations in addition to the standard `MongoRepository` persistence methods:

- Find a token by its access token.
- Find a token by its refresh token.

## Module Scope

Oauth Repositories is a data-access module rather than an HTTP or authorization-flow module. It does not issue tokens, validate credentials, define OAuth endpoints, or perform token rotation itself. Its responsibility is to expose a typed repository interface for storing and retrieving `OAuthToken` documents.

The implementation is located in the upstream OpenFrame OSS Library:

- [OAuthTokenRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/oauth/OAuthTokenRepository.java)

## Architecture Overview

The repository is assembled from three principal layers:

1. **Application services** request token persistence or lookup through the repository interface.
2. **Spring Data MongoDB** supplies the repository implementation at runtime from the `MongoRepository<OAuthToken, String>` contract.
3. **MongoDB** stores the `OAuthToken` documents addressed by string identifiers.

```mermaid
flowchart LR
    AppServices["Application Services"] -->|"inject repository"| OAuthRepo["OAuthTokenRepository"]
    OAuthRepo -->|"Spring Data proxy"| MongoRepository["MongoRepository<OAuthToken, String>"]
    MongoRepository -->|"MongoDB operations"| MongoDB["MongoDB OAuthToken Documents"]
```

`OAuthTokenRepository` is marked with `@Repository`, making it a Spring-managed persistence component. The interface declaration allows Spring Data to derive query implementations from method names without a hand-written repository class.

## Component Inventory

### OAuthTokenRepository

| Property | Details |
|---|---|
| Package | `com.openframe.data.repository.oauth` |
| Type | Spring Data repository interface |
| Annotation | `@Repository` |
| Base contract | `MongoRepository<OAuthToken, String>` |
| Domain type | `OAuthToken` |
| Identifier type | `String` |
| Custom operations | `findByAccessToken`, `findByRefreshToken` |
| Return type | `Optional<OAuthToken>` |
| Source artifact | `com.openframe.oss:openframe-data-mongo-sync` |
| Tenant dependency version | `7.0.11` |

The repository source defines the following contract:

```java
public interface OAuthTokenRepository extends MongoRepository<OAuthToken, String> {
    Optional<OAuthToken> findByAccessToken(String accessToken);

    Optional<OAuthToken> findByRefreshToken(String refreshToken);
}
```

The `OAuthToken` document type is imported from `com.openframe.data.document.oauth`. Its field mapping and lifecycle behavior are outside the supplied component, so this module documents the repository contract without inferring document fields beyond the two properties used by its query methods.

## Repository Contract

### Standard MongoRepository Operations

By extending `MongoRepository<OAuthToken, String>`, the module inherits standard CRUD and persistence operations for `OAuthToken` documents. The inherited contract provides the normal Spring Data operations for creating, reading, updating, deleting, and counting entities, subject to the configuration of the surrounding MongoDB data layer.

The repository does not override those operations. Any caller that needs standard persistence should use the inherited repository methods rather than introducing a separate data-access path.

### Access-Token Lookup

`findByAccessToken(String accessToken)` returns an `Optional<OAuthToken>` for the document whose `accessToken` property matches the supplied value.

The optional result explicitly represents both outcomes:

- A matching OAuth token document exists.
- No matching document exists.

The method does not expose an exception-based “not found” contract in the interface.

### Refresh-Token Lookup

`findByRefreshToken(String refreshToken)` returns an `Optional<OAuthToken>` for the document whose `refreshToken` property matches the supplied value.

As with access-token lookup, callers must handle the empty result. The repository interface itself does not define refresh, revocation, expiration, or rotation behavior.

## Query Flow

Both custom methods use Spring Data’s method-name query derivation. The method name identifies the property to match, and the returned `Optional` provides a single-result repository contract.

```mermaid
flowchart TD
    Request["Token Lookup Request"] --> Choice{{"Lookup by access or refresh token?"}}
    Choice -->|"access token"| AccessQuery["findByAccessToken(accessToken)"]
    Choice -->|"refresh token"| RefreshQuery["findByRefreshToken(refreshToken)"]
    AccessQuery --> DerivedAccess["Derived MongoDB property query"]
    RefreshQuery --> DerivedRefresh["Derived MongoDB property query"]
    DerivedAccess --> Result["Optional<OAuthToken>"]
    DerivedRefresh --> Result
    Result --> Match{{"Matching document found?"}}
    Match -->|"yes"| Token["OAuthToken"]
    Match -->|"no"| Empty["Optional.empty()"]
```

The diagram describes the repository contract, not an HTTP endpoint. The supplied source does not identify which application service initiates either lookup.

## Component Interaction

The repository participates in the following interaction sequence:

```mermaid
sequenceDiagram
    participant Service as Application Service
    participant Repo as OAuthTokenRepository
    participant Spring as Spring Data MongoDB
    participant Store as MongoDB
    Service->>Repo: Invoke token lookup
    Repo->>Spring: Execute derived repository query
    Spring->>Store: Query OAuthToken document
    Store-->>Spring: Matching document or no result
    Spring-->>Repo: Optional<OAuthToken>
    Repo-->>Service: Return lookup result
```

The repository is intentionally thin. It declares the data-access contract, while Spring Data provides the runtime proxy and MongoDB performs the durable storage operation.

## Data Model Boundary

The repository is parameterized with `OAuthToken` and `String`:

```mermaid
classDiagram
    class OAuthTokenRepository {
        <<interface>>
        +findByAccessToken(String) Optional~OAuthToken~
        +findByRefreshToken(String) Optional~OAuthToken~
    }
    class OAuthToken {
        OAuth token document
    }
    OAuthTokenRepository --> OAuthToken : manages
```

The source confirms the two queried property names, `accessToken` and `refreshToken`. It does not provide the complete document schema, indexes, expiration policy, encryption strategy, or uniqueness constraints. Those concerns belong to the `OAuthToken` document mapping and MongoDB configuration rather than to this repository interface.

## Error and Empty-Result Semantics

The repository contract makes absence explicit through `Optional<OAuthToken>`:

- Callers should distinguish a present token from an empty result.
- An empty result is not itself evidence of whether a token was expired, revoked, malformed, or never stored; those rules are not implemented in this interface.
- The repository does not define error translation, retry behavior, or authorization decisions.

Database connectivity failures and mapping failures remain runtime concerns of the Spring Data and MongoDB layers. No exception handling is declared by the interface methods.

## Runtime Dependencies

Oauth Repositories relies on the following directly visible dependencies:

| Dependency | Role |
|---|---|
| `OAuthToken` | MongoDB document type managed by the repository |
| `MongoRepository` | Generic Spring Data persistence contract |
| `Optional` | Explicit representation of a present or absent lookup result |
| `@Repository` | Spring component stereotype for persistence integration |
| MongoDB | Durable backing store selected by the Spring Data implementation |

Within OpenFrame OSS Tenant, the repository is delivered through the OpenFrame OSS Library’s `openframe-data-mongo-sync` artifact. The tenant’s ecosystem metadata records that artifact at version `7.0.11`.

## Configuration Considerations

The supplied component does not declare connection settings or collection names. To run this repository successfully, the enclosing application must provide the normal Spring Data MongoDB configuration and make the MongoDB data layer available to the Spring context.

Configuration responsibilities outside this module include:

- MongoDB connection and authentication settings.
- Database and collection mapping for `OAuthToken`.
- Indexes or uniqueness rules for access and refresh token properties.
- Tenant or security isolation policies, if required by the host application.
- Transaction, timeout, retry, and observability policies.

These settings should be maintained in the host service’s configuration and data-layer modules rather than duplicated in the repository interface.

## Process Boundaries

Oauth Repositories is one persistence boundary in the broader authorization and API architecture. It can be used by authorization-related services, API services, or other components that need to persist OAuth token state, but the supplied module tree does not identify concrete callers for this interface.

```mermaid
flowchart TD
    Client["OpenFrame Client or API Consumer"] --> AuthFlow["Authorization or Authentication Flow"]
    AuthFlow --> RepositoryBoundary["Oauth Repositories"]
    RepositoryBoundary --> TokenStore["MongoDB Token Store"]
    TokenStore --> RepositoryBoundary
    RepositoryBoundary --> AuthFlow
    AuthFlow --> Client
```

The flow intentionally leaves token issuance and validation inside the host authorization flow. Oauth Repositories supplies persistence and lookup only.

## Extension Guidance

When extending this module:

1. Keep repository methods focused on persistence queries.
2. Use domain-oriented return types consistent with the existing `Optional<OAuthToken>` contract.
3. Keep authorization decisions, token lifecycle rules, and business validation in service-layer components.
4. Add derived query methods only when their property names match the mapped `OAuthToken` document.
5. Add explicit query implementations only when method-name derivation cannot express the required operation.
6. Review indexes and data-protection requirements before adding queries over token material.

## Summary

Oauth Repositories is a concise Spring Data MongoDB adapter for OAuth token persistence. `OAuthTokenRepository` manages `OAuthToken` documents identified by strings, inherits standard MongoDB repository operations, and adds access-token and refresh-token lookups that return `Optional<OAuthToken>`. The implementation is supplied by Spring Data at runtime, while the source interface is maintained in the OpenFrame OSS Library and consumed by OpenFrame OSS Tenant through the version-pinned `openframe-data-mongo-sync` dependency.
