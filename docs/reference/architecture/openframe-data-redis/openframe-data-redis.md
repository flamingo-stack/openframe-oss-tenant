# Openframe Data Redis

## Overview

Openframe Data Redis is the Redis integration module supplied by the OpenFrame OSS Library and consumed by this repository's OpenFrame API service. It provides conditional Spring configuration for Redis repositories, imperative and reactive Redis templates, Spring Cache backed by Redis, and tenant-aware cache-key construction.

The module is published as the Maven artifact `com.openframe.oss:openframe-data-redis` at version `7.0.11` for this repository. Its implementation is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), rather than in the tenant service repository.

## Responsibilities

Openframe Data Redis has four primary responsibilities:

- Configure Spring Data Redis repositories when Redis is explicitly enabled.
- Provide string-based imperative and reactive Redis templates when an application has not supplied its own beans.
- Configure Spring Cache with JSON values, a six-hour default time to live, and shorter-lived Fleet caches.
- Supply the `OpenframeRedisKeyBuilder` through `OpenframeRedisProperties`, allowing cache prefixes to be generated consistently and with tenant context.

It also customizes Lettuce clients globally so new connections do not send the `CLIENT MAINT_NOTIFICATIONS ON` command, which is incompatible with Valkey and can otherwise be counted as a command error by managed Redis-compatible services.

## Architecture Overview

The module is a small auto-configuration layer around Spring Data Redis. Applications provide a Redis connection factory through Spring Boot configuration. Openframe Data Redis then contributes templates, cache management, repository scanning, and key-building infrastructure only where the relevant conditions apply.

```mermaid
flowchart LR
    App["OpenFrame Application"] --> Boot["Spring Boot Redis Infrastructure"]
    Boot --> Connection["Redis Connection Factories"]
    Connection --> RedisConfig["RedisConfig"]
    Connection --> CacheConfig["CacheConfig"]
    Connection --> Lettuce["LettuceClientConfig"]
    Properties["OpenframeRedisProperties"] --> KeyConfig["OpenframeRedisKeyConfiguration"]
    KeyConfig --> KeyBuilder["OpenframeRedisKeyBuilder"]
    KeyBuilder --> CacheConfig
    RedisConfig --> Templates["String Redis Templates"]
    RedisConfig --> Repositories["Redis Repository Scanning"]
    CacheConfig --> CacheManager["Redis Cache Manager"]
    Templates --> Redis["Redis or Valkey"]
    Repositories --> Redis
    CacheManager --> Redis
    Lettuce --> Connection
```

## Activation And Conditions

### Redis Templates And Repositories

`RedisConfig` is active only when `spring.redis.enabled=true`. The property must be explicitly enabled because the configuration uses `matchIfMissing=false`. When active, it enables repository scanning for the package `com.openframe.data.repository.redis` and contributes the following beans when equivalent beans are not already present:

- `RedisTemplate<String, String>` for imperative string operations.
- `ReactiveStringRedisTemplate` for reactive string operations.
- `ReactiveRedisTemplate<String, String>` with explicit string serializers for keys, values, hash keys, and hash values.

### Spring Cache

`CacheConfig` is also conditional on `spring.redis.enabled=true`. It enables Spring's cache annotations and creates a `RedisCacheManager` only when no `CacheManager` already exists. This permits an application-specific cache manager to override the module default.

### Lettuce Customization

`LettuceClientConfig` is not conditional on `spring.redis.enabled`. Spring Boot can construct a Lettuce connection when a Redis host is configured even if application-level caching or repository access is disabled. The module therefore always contributes its Lettuce customizer in that situation.

### Key Builder

`OpenframeRedisKeyConfiguration` enables `OpenframeRedisProperties` and creates an `OpenframeRedisKeyBuilder` when no application-provided builder exists. The key builder is consumed by cache configuration to produce the cache-key prefix.

## Component Responsibilities

### `RedisConfig`

[`RedisConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/RedisConfig.java) is the entry point for Spring Data Redis access. It applies the Redis-enabled condition, enables repositories under `com.openframe.data.repository.redis`, and creates string-safe imperative and reactive templates with conditional bean creation.

The imperative template assigns `StringRedisSerializer` to keys, values, hash keys, and hash values. The reactive template uses the same serializer for every part of its `RedisSerializationContext`. This keeps the module's basic Redis operations interoperable with string-oriented keys and values.

### `CacheConfig`

[`CacheConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/CacheConfig.java) enables Spring caching and supplies a default `RedisCacheManager`.

The default cache policy is:

| Setting | Behavior |
| --- | --- |
| Default entry TTL | Six hours |
| Null values | Not cached by the default cache configuration |
| Cache keys | Serialized as strings |
| Cache values | Generic Jackson JSON with type information and Spring cache-null support |
| Primitive compatibility | `FAIL_ON_NULL_FOR_PRIMITIVES` is disabled for reads of older entries |
| Key prefix | Generated through `OpenframeRedisKeyBuilder` and applied per cache name |

The module gives `fleetPolicyCache` and `fleetQueryCache` a one-hour TTL. The shorter lifetime reflects the fact that Fleet policies and queries can be renamed or deleted and should not remain cached as long as general-purpose values.

The cache prefix is generated by calling `keyBuilder.cacheKeyPrefix(null, cacheName)`. The implementation comments document the resulting shape as `<prefix>:<cacheName>::<key>`, making tenant-aware prefixes the default for cache entries.

### `LettuceClientConfig`

[`LettuceClientConfig`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/LettuceClientConfig.java) contributes a `LettuceClientOptionsBuilderCustomizer`. It disables Lettuce maintenance notifications by applying `MaintNotificationsConfig.disabled()`.

This prevents Lettuce 7 from issuing `CLIENT MAINT_NOTIFICATIONS ON` on every new connection. Valkey does not support that subcommand, and managed Redis-compatible services may count the resulting error against command-error monitoring even when Lettuce ignores it.

### `OpenframeRedisKeyConfiguration`

[`OpenframeRedisKeyConfiguration`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/redis/OpenframeRedisKeyConfiguration.java) enables `OpenframeRedisProperties` and exposes a default `OpenframeRedisKeyBuilder`. The bean is conditional on the absence of another builder, so applications can replace key construction without changing the rest of the cache configuration.

## Runtime Flows

### Application Startup

```mermaid
sequenceDiagram
    participant App as "OpenFrame Application"
    participant Spring as "Spring Context"
    participant RedisCfg as "RedisConfig"
    participant CacheCfg as "CacheConfig"
    participant KeyCfg as "OpenframeRedisKeyConfiguration"
    participant LettuceCfg as "LettuceClientConfig"

    App->>Spring: Start with Redis properties
    Spring->>LettuceCfg: Register Lettuce customizer
    LettuceCfg-->>Spring: Disable maintenance notifications
    Spring->>KeyCfg: Bind OpenframeRedisProperties
    KeyCfg-->>Spring: Create default key builder if absent
    alt spring.redis.enabled is true
        Spring->>RedisCfg: Apply Redis configuration
        RedisCfg-->>Spring: Register templates and repository scanning
        Spring->>CacheCfg: Apply cache configuration
        CacheCfg-->>Spring: Register Redis cache manager if absent
    else Redis integration is disabled
        Spring-->>App: Skip Redis templates, repositories, and cache manager
    end
```

### Cache Read And Write

```mermaid
flowchart TD
    Request["Application Cache Operation"] --> CacheManager["Redis Cache Manager"]
    CacheManager --> Prefix["Build Tenant-Aware Prefix"]
    Prefix --> Key["Serialize Cache Key As String"]
    CacheManager --> Value["Serialize Value As Generic Jackson JSON"]
    Key --> Redis["Redis or Valkey"]
    Value --> Redis
    Redis --> TTL["Apply Cache TTL"]
    TTL --> DefaultTTL["Six Hours Default"]
    TTL --> FleetTTL["One Hour Fleet Caches"]
```

## Serialization And Compatibility

The general-purpose cache manager uses `StringRedisSerializer` for keys. Values use `GenericJacksonJsonRedisSerializer` configured with unsafe default typing and Spring cache-null support, matching the type-information behavior expected by the module's cache entries.

The serializer also disables `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES`. This allows a newly added primitive field to read its default value from an older cached object instead of failing every read until the entry expires. Applications should still treat cached data as disposable and ensure changes to serialized types remain compatible with the configured TTLs.

The Redis templates deliberately use string serialization for both ordinary and hash operations. Cache serialization is separate and is JSON-based so cached application objects can retain their type information.

## Integration With This Repository

The ecosystem metadata identifies `com.openframe.oss:openframe-data-redis:7.0.11` as an upstream dependency of OpenFrame OSS Tenant. The module is run by the repository's `openframe-api` service and participates in the service's shared Redis configuration. The repository's deployment metadata points shared application configuration at a Redis cluster and supplies service-specific Redis connectivity through the tenant deployment manifests.

Openframe Data Redis does not define HTTP endpoints, controllers, or business workflows. Its observable contribution is infrastructure: Spring beans, cache behavior, repository scanning, serializer selection, connection-client customization, and Redis key construction.

## Operational Considerations

- Set `spring.redis.enabled=true` only for services that should use the module's Redis templates, repositories, and cache manager.
- Provide a compatible Redis or Valkey connection factory through Spring Boot configuration.
- Preserve tenant-aware key construction when overriding cache configuration or the key builder.
- Account for the one-hour lifetime of Fleet policy and query caches when diagnosing stale data.
- Remember that cache entries are not durable storage. The module intentionally configures expiration and does not cache null values in its default cache configuration.
- If an application defines its own `CacheManager`, Redis templates, or key builder, the module's conditional beans allow those application-level definitions to take precedence.

## Source Components

The four documented components are maintained in the OpenFrame OSS Library:

- [`CacheConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/CacheConfig.java)
- [`LettuceClientConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/LettuceClientConfig.java)
- [`RedisConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/RedisConfig.java)
- [`OpenframeRedisKeyConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/redis/OpenframeRedisKeyConfiguration.java)
