# Openframe Data Redis

## Overview

Openframe Data Redis is the Redis integration module supplied by the OpenFrame OSS Library and consumed by this repository's OpenFrame services. It provides the Spring configuration needed to connect to Redis, expose synchronous and reactive Redis templates, enable Redis repositories, configure Spring Cache, and generate tenant-aware key namespaces.

The module is published as `com.openframe.oss:openframe-data-redis` at version `7.0.11`. In this repository, the module is run by the Openframe API service and is configured against the Redis cluster provisioned by the tenant deployment.

The implementation is maintained in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis).

## Module Responsibilities

Openframe Data Redis has four directly supplied configuration components and two supporting key-namespace types:

| Component | Responsibility |
| --- | --- |
| `CacheConfig` | Enables Spring Cache when Redis is enabled, creates a Redis-backed `CacheManager`, applies JSON serialization, and assigns cache TTLs. |
| `LettuceClientConfig` | Disables Lettuce maintenance notifications so Valkey-compatible deployments do not receive unsupported `CLIENT MAINT_NOTIFICATIONS` commands. |
| `RedisConfig` | Enables Redis repositories and creates synchronous and reactive string Redis templates. |
| `OpenframeRedisKeyConfiguration` | Registers `OpenframeRedisProperties` and exposes the default `OpenframeRedisKeyBuilder`. |
| `OpenframeRedisKeyBuilder` | Builds global, tenant-specific, and Spring Cache keys with the configured application prefix and optional Redis Cluster hash tags. |
| `OpenframeRedisProperties` | Defines the `openframe.redis` configuration namespace, tenant settings, and reusable domain key prefixes. |

The first four components are the module's documented core components. The key builder and properties are supporting components used by the configuration boundary and are included here because they define the module's key-isolation behavior.

## Architecture Overview

Openframe Data Redis sits between Spring Boot applications and the Redis or Valkey deployment. Configuration is conditional where Redis data features are optional, while the Lettuce customization is always registered whenever the application has a Redis host and Spring Boot creates a Lettuce client.

```mermaid
flowchart LR
    App["OpenFrame Service"] --> Boot["Spring Boot Redis Auto-Configuration"]
    Boot --> Lettuce["Lettuce Client"]
    Lettuce --> Redis["Redis or Valkey Cluster"]
    App --> Templates["Redis Templates"]
    App --> Cache["Spring Cache"]
    App --> Repositories["Redis Repositories"]
    Templates --> Redis
    Cache --> Redis
    Repositories --> Redis
    KeyConfig["Key Configuration"] --> KeyBuilder["Tenant-Aware Key Builder"]
    KeyBuilder --> Cache
    KeyBuilder --> Templates
```

### Configuration Activation

`RedisConfig` and `CacheConfig` are activated only when `spring.redis.enabled=true`. This prevents Redis repositories, templates, and cache infrastructure from being created for services that do not opt into Redis data access.

`OpenframeRedisKeyConfiguration` is not guarded by the Redis-enabled property. It binds the `openframe.redis` properties and provides the key builder whenever the module is present. The builder can therefore be injected consistently by application code, while actual Redis operations remain controlled by the Redis feature switch.

`LettuceClientConfig` is also not gated by `spring.redis.enabled`. Its purpose is to customize the Lettuce client whenever Spring Boot detects a Redis host, including applications that do not enable the higher-level Redis features.

## Redis Connection And Templates

### Synchronous Access

When Redis is enabled, `RedisConfig` creates a `RedisTemplate<String, String>` if an application has not supplied one. Keys, values, hash keys, and hash values all use `StringRedisSerializer`. This gives imperative callers predictable string-based Redis operations without introducing an object serialization format.

### Reactive Access

The module supplies two reactive beans when Redis is enabled:

- `ReactiveStringRedisTemplate`, using Spring Data Redis's standard string serialization.
- `ReactiveRedisTemplate<String, String>`, using an explicit string serialization context for keys, values, hash keys, and hash values.

The explicit context keeps reactive hash and value operations consistent with the synchronous template.

### Redis Repositories

`RedisConfig` enables Spring Data Redis repositories under `com.openframe.data.repository.redis`. Repository implementations in that package can therefore be discovered by Spring when Redis is enabled. The module itself does not define repository classes in the supplied component set; it supplies the infrastructure in which application-specific repositories run.

## Spring Cache Configuration

`CacheConfig` enables Spring caching and creates a `RedisCacheManager` only when no application-specific `CacheManager` already exists.

The default cache policy is:

- Entries live for six hours.
- Null values are not cached.
- Cache keys use `StringRedisSerializer`.
- Cache values use `GenericJacksonJsonRedisSerializer` with type metadata and Spring cache null-value support enabled.
- Jackson is configured not to fail when a primitive field is absent or null in an older cached representation. This allows compatible model evolution until existing entries expire.
- Cache prefixes are generated through `OpenframeRedisKeyBuilder`, so cache names and entries inherit the configured tenant namespace.

Two Fleet caches receive a shorter one-hour TTL:

| Cache name | TTL | Reason |
| --- | --- | --- |
| `fleetPolicyCache` | One hour | Policies may be renamed or deleted. |
| `fleetQueryCache` | One hour | Query definitions may be renamed or deleted. |

The resulting cache key shape includes the configured namespace, tenant, cache name, and Spring Cache's key separator. Conceptually, it is equivalent to:

```text
<key-prefix>:<tenant>:<cache-name>::<entry-key>
```

The exact tenant segment may be wrapped in braces when Redis Cluster hash tags are enabled.

## Tenant-Aware Key Construction

`OpenframeRedisKeyBuilder` centralizes key construction so callers do not have to concatenate tenant identifiers manually. The configured application prefix defaults to `of`, and the tenant identifier is mandatory for tenant-scoped keys.

### Key Categories

| Builder operation | Namespace | Intended use |
| --- | --- | --- |
| `tenantKey(relativeKey)` | Configured tenant | Services whose tenant is supplied through `openframe.redis.tenant-id`. |
| `tenantKey(relativeKey, tenantId)` | Explicit tenant | Shared or gateway services resolving a tenant per request. |
| `globalKey(relativeKey)` | No tenant | Installation-wide state such as cross-tenant locks. |
| `cacheKeyPrefix(domainPrefix, cacheName)` | Configured tenant plus cache name | Spring Cache prefixes. |

The builder trims redundant colons at namespace boundaries and rejects missing tenant identifiers early. `tenantKey(relativeKey)` throws when `openframe.redis.tenant-id` is absent. The overload accepting an explicit tenant rejects blank values.

When `tenantHashTag=true`, the tenant segment is formatted as `{tenantId}`. Redis Cluster then places keys for one tenant in the same hash slot, which is useful for multi-key operations. Global keys deliberately omit the tenant segment and cannot collide with tenant keys solely because of the namespace shape.

```mermaid
flowchart TD
    Request["Key Request"] --> Kind{{"Tenant or Global?"}}
    Kind -->|"tenant"| Tenant["Resolve Tenant ID"]
    Kind -->|"global"| Global["Omit Tenant Segment"]
    Tenant --> Valid{{"Tenant Present?"}}
    Valid -->|"no"| Fail["Fail Fast"]
    Valid -->|"yes"| Hash{{"Cluster Hash Tag Enabled?"}}
    Hash -->|"yes"| Hashed["Use Braced Tenant Segment"]
    Hash -->|"no"| Plain["Use Plain Tenant Segment"]
    Hashed --> Join["Join Prefix and Relative Key"]
    Plain --> Join
    Global --> Join
    Join --> Result["Redis Key"]
```

## Configuration Properties

The supporting `OpenframeRedisProperties` class binds the `openframe.redis` prefix.

| Property | Default | Meaning |
| --- | --- | --- |
| `openframe.redis.key-prefix` | `of` | Global application prefix used to avoid collisions in a shared Redis deployment. |
| `openframe.redis.tenant-id` | None | Required tenant identifier for tenant-scoped keys. Shared services should use an installation-wide value such as `shared`; tenant services should use their actual tenant. |
| `openframe.redis.tenant-hash-tag` | `true` | Wraps tenant identifiers in Redis Cluster hash-tag braces. |

The nested `openframe.redis.keys` group defines reusable domain prefixes. The supplied defaults include password resets (`pwdreset`), email verification (`emailverify`), login assertions (`loginassert`), OAuth development tickets (`oauth:devticket`), rate limiting (`rate_limit`), API key statistics (`stats`), gateway state (`gateway`), and AI agent state (`ai-agent`). These values provide vocabulary for callers; the four documented configuration classes do not themselves perform operations for each domain.

## Redis And Valkey Compatibility

`LettuceClientConfig` disables Lettuce maintenance notifications through `LettuceClientOptionsBuilderCustomizer`. Lettuce 7 can send `CLIENT MAINT_NOTIFICATIONS ON` on new connections. Valkey does not implement that subcommand, and managed services may count the resulting error against command-error alerts. Disabling the feature prevents the incompatible command during connection establishment and applies independently of the Redis feature flag.

This customization is particularly relevant when the tenant deployment uses a Valkey-compatible Redis service or a managed Redis provider with command-error monitoring.

## Runtime Flow

The normal startup and request flow is:

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Service"
    participant Spring as "Spring Boot"
    participant Builder as "Key Builder"
    participant Client as "Lettuce Client"
    participant Store as "Redis or Valkey"

    Service->>Spring: Start with Redis properties
    Spring->>Builder: Bind openframe.redis properties
    Spring->>Client: Build Redis connection options
    Client->>Store: Open compatible connection
    Spring->>Service: Provide templates, repositories, and cache manager
    Service->>Builder: Request tenant-aware key
    Builder->>Service: Return normalized key
    Service->>Client: Execute Redis operation
    Client->>Store: Read or write data
    Store->>Client: Return result
    Client->>Service: Return result
```

## Operational Considerations

### Tenant Isolation

Every tenant-scoped cache key must be produced through the key builder or an equivalent tenant-aware convention. A missing `openframe.redis.tenant-id` is treated as a configuration error rather than silently producing an unscoped tenant key.

Services that serve multiple tenants in one process should use the explicit-tenant overload. They should not rely on a pod-wide tenant property when the tenant is determined from the request or message context.

### Cache Freshness

The default six-hour cache lifetime is suitable for relatively stable application data. Fleet policy and query caches intentionally expire sooner. Applications requiring stricter freshness should provide an application-specific cache configuration or explicitly evict entries when the underlying data changes.

### Serialization Compatibility

Cache values include Jackson type metadata. Changes to cached model types should preserve deserialization compatibility where possible. The compatibility setting for missing primitive values reduces failures when a newly introduced primitive field is read from an older cache entry, but it does not make arbitrary incompatible type changes safe.

### Bean Overrides

The module uses conditional bean creation for templates, cache managers, and the key builder. Applications can provide their own beans when they need specialized serialization, connection behavior, or cache policies. Such overrides should preserve tenant isolation and the string key conventions expected by the surrounding services.

## Source Components

The implementation files are maintained in the versioned OpenFrame OSS Library source:

- [`CacheConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/CacheConfig.java)
- [`LettuceClientConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/LettuceClientConfig.java)
- [`RedisConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/RedisConfig.java)
- [`OpenframeRedisKeyConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/redis/OpenframeRedisKeyConfiguration.java)

The supporting key builder and property classes are part of the same `openframe-data-redis` library package and define the namespace behavior described above.

## Summary

Openframe Data Redis is a focused infrastructure module rather than a business-domain feature. It standardizes Redis access across OpenFrame services by combining conditional Spring Data Redis infrastructure, Redis-backed caching, Valkey-safe Lettuce settings, and explicit tenant-aware key construction. Its most important safety property is that cache prefixes and application keys can share one consistent namespace model, reducing cross-tenant collisions in both standalone Redis and Redis Cluster deployments.
