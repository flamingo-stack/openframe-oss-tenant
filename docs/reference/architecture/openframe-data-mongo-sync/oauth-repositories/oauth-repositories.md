# Oauth Repositories

The Oauth Repositories module provides the MongoDB persistence boundary for OAuth access and refresh tokens used across the OpenFrame platform. It is supplied by the `openframe-data-mongo-sync` library artifact (published by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)) and consumed by this repository (OpenFrame OSS Tenant) at the pinned version `7.0.11`, as recorded in the ecosystem facts for this repository.

The module consists of a single Spring Data MongoDB repository interface, `OAuthTokenRepository`, defined for the `OAuthToken` document. It inherits standard CRUD operations from `MongoRepository` and exposes two derived-query lookup methods for retrieving a stored token by its access token or by its refresh token value.

## Purpose

OAuth access and refresh tokens issued by the platform's authorization flows must be persisted somewhere durable so that:

- Resource servers and gateways can validate an incoming access token against the stored record.
- The authorization server can look up and rotate a token when a client presents a refresh token.
- Token state (e.g., revocation, expiry) can be centrally tracked in MongoDB rather than only in memory or in a cache.

The Oauth Repositories module is the thin, synchronous data-access layer that fulfills these needs. It does not implement any OAuth protocol logic itself — token issuance, validation rules, grant types, and expiry enforcement are the responsibility of other modules (such as the authorization server's security and service layers) that depend on this repository.

## Position in the Library

Oauth Repositories is one of many repository packages inside `openframe-data-mongo-sync`, the synchronous MongoDB data-access library published by OpenFrame OSS Library. That library groups its repositories by domain — agent, assignment, audit, auth, connector, delivery, device, email, event, feature-flags, knowledgebase, notification, **oauth**, onboarding, organization, push-device, rmm, sequence, ticket, timetracking, tool, and user — each as a sibling child module under `openframe-data-mongo-sync`.

```mermaid
flowchart TD
    subgraph lib["openframe-data-mongo-sync (OpenFrame OSS Library)"]
        MongoConfig["mongo-config"]
        AuthRepos["auth-repositories"]
        OAuthRepos["Oauth Repositories"]
        UserRepos["user-repositories"]
        OnboardingRepos["onboarding-repositories"]
        ToolRepos["tool-repositories"]
        OtherRepos["... other domain repositories"]
    end
    MongoConfig -->|"configures MongoTemplate"| OAuthRepos
    OAuthRepos -->|"persists"| OAuthTokenDoc["OAuthToken document"]
```

## Core Component

### OAuthTokenRepository

`OAuthTokenRepository` is a Spring Data `@Repository` interface extending `MongoRepository<OAuthToken, String>`. It is defined in the `com.openframe.data.repository.oauth` package of the `openframe-data-mongo-sync` library.

Source: [OAuthTokenRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/oauth/OAuthTokenRepository.java)

```java
package com.openframe.data.repository.oauth;

import com.openframe.data.document.oauth.OAuthToken;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface OAuthTokenRepository extends MongoRepository<OAuthToken, String> {
    Optional<OAuthToken> findByAccessToken(String accessToken);

    Optional<OAuthToken> findByRefreshToken(String refreshToken);
}
```

**Capabilities inherited from `MongoRepository<OAuthToken, String>`:**

| Capability | Description |
|---|---|
| `save(OAuthToken)` | Insert or update an `OAuthToken` document. |
| `findById(String)` | Fetch a token document by its MongoDB document id. |
| `findAll()` | Retrieve all persisted token documents. |
| `deleteById(String)` / `delete(OAuthToken)` | Remove a token document. |
| `count()`, `existsById(String)` | Standard CRUD helpers. |

**Capabilities declared by `OAuthTokenRepository` itself:**

| Method | Purpose |
|---|---|
| `findByAccessToken(String accessToken)` | Resolves the stored `OAuthToken` record by its access token value. Used when validating or introspecting an incoming bearer token. |
| `findByRefreshToken(String refreshToken)` | Resolves the stored `OAuthToken` record by its refresh token value. Used during token refresh/rotation flows. |

Both derived-query methods return `Optional<OAuthToken>`, so callers must explicitly handle the case where no matching token exists (e.g., because it expired, was revoked, or never existed), rather than relying on a null check.

## How the Repository Is Used at Runtime

```mermaid
sequenceDiagram
    participant Client as OAuth Client
    participant AuthServer as Authorization Server
    participant Repo as OAuthTokenRepository
    participant Mongo as MongoDB

    Client->>AuthServer: Present access token or refresh token
    AuthServer->>Repo: findByAccessToken or findByRefreshToken
    Repo->>Mongo: Query oauth token collection
    Mongo-->>Repo: Matching document, or empty
    Repo-->>AuthServer: Optional of OAuthToken
    AuthServer-->>Client: Validate, refresh, or reject
```

The repository is autowired wherever Spring component scanning picks up the `com.openframe.data.repository.oauth` package — typically by services inside components that depend on `openframe-data-mongo-sync`, such as authorization and security-oriented modules of this repository (OpenFrame OSS Tenant). This repository's own ecosystem facts list `openframe-data-mongo-sync` as a pinned upstream dependency (version `7.0.11`), confirming that the published artifact — including this `OAuthTokenRepository` — is assembled into this repository's running services rather than being re-implemented locally.

## Related Library Modules

Within the same `openframe-data-mongo-sync` library, several sibling modules complement the Oauth Repositories module:

- **mongo-config** — provides the Spring Mongo configuration (`MongoSyncConfig`, `MongoIndexConfig`, `TenantIsolationAutoConfiguration`, etc.) that wires up the `MongoTemplate` and tenant-aware behavior all repositories in this library rely on, including `OAuthTokenRepository`.
- **auth-repositories** — persists authentication-user records (`CustomAuthUserRepository`), a related but distinct concern from OAuth token storage.
- **user-repositories** — persists platform user and invitation records that OAuth-authenticated sessions are ultimately associated with.

These are documented separately as part of the broader `openframe-data-mongo-sync` library surface; consult the OpenFrame OSS Library source for their full definitions.

## Summary

The Oauth Repositories module is a minimal, focused piece of the data-access layer: one Spring Data MongoDB repository, `OAuthTokenRepository`, giving the platform durable, queryable storage for OAuth access and refresh tokens. It is delivered to this repository exclusively through the `com.openframe.oss:openframe-data-mongo-sync` library dependency and contains no logic of its own beyond the two derived query methods shown above — all OAuth protocol behavior is implemented by the services that call into this repository.
