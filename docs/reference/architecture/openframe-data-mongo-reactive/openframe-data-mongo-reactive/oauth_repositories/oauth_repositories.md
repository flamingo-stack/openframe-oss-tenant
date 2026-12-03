# OAuth Repositories

## Purpose

The OAuth Repositories sub-module exposes reactive persistence for OAuth client documents. It supports ordinary reactive CRUD through Spring Data and adds a client identifier lookup used by authentication flows.

## Core Component

### `ReactiveOAuthClientRepository`

`ReactiveOAuthClientRepository` is a Spring `@Repository` interface extending `ReactiveMongoRepository<OAuthClient, String>`.

| Method | Result | Behavior |
| --- | --- | --- |
| Inherited reactive CRUD methods | Reactor publishers | Create, read, update, and delete `OAuthClient` documents by string ID. |
| `findByClientId(String clientId)` | `Mono<OAuthClient>` | Finds the OAuth client associated with the supplied client identifier. |

Spring Data derives the custom query from the method name. The interface does not manually construct MongoDB queries or manage sessions.

## Data Flow

```mermaid
flowchart LR
    Auth["Authentication Flow"] --> Lookup["findByClientId(clientId)"]
    Lookup --> Proxy["Reactive Mongo Repository Proxy"]
    Proxy --> Mongo["MongoDB OAuth Client Collection"]
    Mongo --> Result["OAuthClient or Empty Mono"]
    Result --> Auth
```

A matching document is emitted through the `Mono`. If no client matches, the publisher completes empty; callers must translate that outcome into the appropriate authentication behavior.

## Reactive Usage Guidance

Callers should compose the returned publisher with operators such as `flatMap`, `switchIfEmpty`, and `map` rather than blocking for a result. Blocking inside a WebFlux request path would undermine the purpose of the reactive repository.

The repository is a persistence contract only. Authentication policy, client-secret validation, error mapping, and request authorization remain responsibilities of the consuming security or authorization service.

## Source

[ReactiveOAuthClientRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/reactive/repository/oauth/ReactiveOAuthClientRepository.java)
