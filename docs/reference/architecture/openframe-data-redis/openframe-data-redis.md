# Openframe Data Redis

## Overview

Openframe Data Redis is the shared Redis integration module used by OpenFrame services. It packages Spring Data Redis configuration, Spring Cache integration, Lettuce client compatibility settings, and tenant-aware key construction behind a small auto-configuration surface.

The module is published by OpenFrame OSS Library as `com.openframe.oss:openframe-data-redis` version `7.0.11`. In this repository it is consumed by the OpenFrame API service. Its implementation is maintained in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis).

## Responsibilities

Openframe Data Redis provides four closely related responsibilities:

- **Connection-facing templates:** Creates string-based imperative and reactive Redis templates when Redis is enabled.
- **Spring Cache integration:** Creates a Redis-backed `CacheManager` with JSON values, tenant-aware prefixes, and cache-specific time-to-live policies.
- **Lettuce compatibility:** Disables the Lettuce `CLIENT MAINT_NOTIFICATIONS` command, which is unsupported by Valkey and can otherwise produce command-error alerts during connection creation.
- **Key isolation:** Registers the `OpenframeRedisKeyBuilder`, which consistently applies the configured application prefix and tenant namespace to Redis keys.

## Architecture Overview

The module is conditionally enabled by the `spring.redis.enabled` property for Redis templates, repositories, and cache management. Key-builder registration is independent of that property so that the shared key policy is available to configuration consumers whenever the module is loaded.

```mermaid
flowchart LR
    App["OpenFrame API service"] --> Auto["Openframe Data Redis auto-configuration"]
    Auto --> Props["Openframe Redis properties"]
    Props --> Keys["Tenant-aware key builder"]
    Auto --> Templates["Redis templates"]
    Auto --> Cache["Redis cache manager"]
    Auto --> Lettuce["Lettuce client customizer"]
    Templates --> Redis["Redis or Valkey cluster"]
    Cache --> Redis
    Lettuce --> Redis
    Keys --> Templates
    Keys --> Cache
```

## Module Components

### Cache Configuration

`CacheConfig` enables Spring’s cache abstraction and supplies a `RedisCacheManager` when `spring.redis.enabled=true`. It does not replace an application-provided `CacheManager`, because the bean is guarded with `@ConditionalOnMissingBean`.

The default cache policy is:

- Six-hour entry TTL.
- Null values are not cached.
- Keys use `StringRedisSerializer`.
- Values use `GenericJacksonJsonRedisSerializer` with type metadata and Spring cache null-value support enabled.
- Jackson is configured not to fail when a newly added primitive field is absent from an older cached object. Older entries therefore continue to deserialize using the primitive’s default value until their TTL expires.
- Cache prefixes are generated through `OpenframeRedisKeyBuilder`, making cache keys tenant-aware by default.

The `fleetPolicyCache` and `fleetQueryCache` caches use a shorter one-hour TTL because fleet policies and queries can be renamed or deleted. The effective cache-key shape is conceptually:

```text
<application-prefix>:<tenant>:<cache-name>::<cache-key>
```

The exact tenant segment can include Redis Cluster hash-tag braces when `openframe.redis.tenant-hash-tag` is enabled.

Source: [CacheConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/CacheConfig.java)

### Lettuce Client Configuration

`LettuceClientConfig` registers a `LettuceClientOptionsBuilderCustomizer` that disables Lettuce maintenance notifications for every new connection.

Lettuce 7 sends `CLIENT MAINT_NOTIFICATIONS ON` by default. Valkey does not implement that subcommand. Although Lettuce can ignore the resulting error, managed Redis-compatible services may count it as a command error. Disabling the option prevents the error from being emitted during connection creation and applies even when Redis application features are disabled, because Spring Boot can still construct a Lettuce connection when a Redis host is configured.

Source: [LettuceClientConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/LettuceClientConfig.java)

### Redis Configuration

`RedisConfig` is active only when `spring.redis.enabled=true`. It enables Spring Data Redis repositories under `com.openframe.data.repository.redis` and conditionally provides three string-oriented beans:

1. **`RedisTemplate<String, String>`**
   - Uses the configured `RedisConnectionFactory`.
   - Serializes keys, values, hash keys, and hash values as strings.
   - Supports imperative Redis operations.

2. **`ReactiveStringRedisTemplate`**
   - Uses the reactive connection factory supplied by Spring Boot.
   - Provides the standard reactive string API.

3. **`ReactiveRedisTemplate<String, String>`**
   - Uses a string serialization context for keys, values, hash keys, and hash values.
   - Supports reactive operations while retaining explicit serializer configuration.

Each bean is guarded by `@ConditionalOnMissingBean`, allowing a service to supply a more specialized template without competing with the module’s defaults.

Source: [RedisConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/config/RedisConfig.java)

### Redis Key Configuration

`OpenframeRedisKeyConfiguration` enables `OpenframeRedisProperties` under the `openframe.redis` prefix and registers an `OpenframeRedisKeyBuilder` unless an application already provides one.

The key builder supports three key scopes:

- **Tenant-derived keys:** `tenantKey(relativeKey)` obtains the tenant from configuration and fails fast if no tenant is configured.
- **Explicit-tenant keys:** `tenantKey(relativeKey, tenantId)` supports request-scoped or gateway-style callers that resolve a tenant dynamically. Blank tenant IDs are rejected.
- **Global keys:** `globalKey(relativeKey)` creates installation-wide keys outside a tenant namespace, which is useful for shared locks and other cross-tenant state.

The builder trims redundant colon separators and combines the configured application prefix, optional tenant segment, and relative key. With tenant hash tags enabled, a tenant segment is rendered as `{tenantId}` so all keys for that tenant can share a Redis Cluster hash slot.

`cacheKeyPrefix(domainPrefix, cacheName)` adds the cache name and required `::` delimiter to the same tenant-aware naming policy. This is the mechanism used by `CacheConfig` to keep Spring cache entries isolated between tenants.

Source: [OpenframeRedisKeyConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-redis/src/main/java/com/openframe/data/redis/OpenframeRedisKeyConfiguration.java)

## Key Namespace Model

The default configuration uses `of` as the application prefix and enables tenant hash tags. A tenant-scoped key therefore follows this general form:

```text
of:{tenant-id}:relative:key
```

A global key omits the tenant segment:

```text
of:relative:key
```

The `OpenframeRedisProperties.Keys` group provides conventional prefixes for common concerns, including password reset, email verification, login assertions, OAuth development tickets, rate limiting, API-key statistics, gateway state, and AI-agent state. These values are configuration vocabulary for consumers of the key builder; the module itself does not create those records or define their business workflows.

## Configuration Contract

The following properties are defined by the module or control its activation:

| Property | Default | Purpose |
|---|---|---|
| `spring.redis.enabled` | Not set by this module | Enables Redis templates, Redis repositories, and Spring Cache integration when `true`. |
| `openframe.redis.key-prefix` | `of` | Prevents collisions with other applications sharing Redis. |
| `openframe.redis.tenant-id` | None | Required for implicit tenant-scoped keys. Shared services should use a shared identifier; tenant services should use the actual tenant identifier. |
| `openframe.redis.tenant-hash-tag` | `true` | Wraps tenant IDs in braces for Redis Cluster slot locality. |
| `openframe.redis.keys.password-reset-prefix` | `pwdreset` | Prefix vocabulary for password-reset state. |
| `openframe.redis.keys.email-verify-prefix` | `emailverify` | Prefix vocabulary for email-verification state. |
| `openframe.redis.keys.login-assert-prefix` | `loginassert` | Prefix vocabulary for login assertions. |
| `openframe.redis.keys.oauth-dev-ticket-prefix` | `oauth:devticket` | Prefix vocabulary for OAuth development tickets. |
| `openframe.redis.keys.rate-limit-prefix` | `rate_limit` | Prefix vocabulary for rate-limiting state. |
| `openframe.redis.keys.api-key-stats-prefix` | `stats` | Prefix vocabulary for API-key statistics. |
| `openframe.redis.keys.gateway-prefix` | `gateway` | Prefix vocabulary for gateway state. |
| `openframe.redis.keys.ai-agent-prefix` | `ai-agent` | Prefix vocabulary for AI-agent state. |

A service that uses implicit tenant keys must set `openframe.redis.tenant-id`. Missing it causes `OpenframeRedisKeyBuilder` to throw `IllegalStateException` rather than silently creating keys in an ambiguous namespace.

## Runtime Flow

```mermaid
sequenceDiagram
    participant Service as "OpenFrame service"
    participant Config as "Spring configuration"
    participant Builder as "Redis key builder"
    participant Template as "Redis template or cache manager"
    participant Store as "Redis or Valkey"

    Service->>Config: Start with Redis properties
    Config->>Builder: Register tenant-aware key builder
    Config->>Template: Create enabled Redis infrastructure
    Service->>Builder: Request a relative key
    Builder-->>Service: Return prefixed and scoped key
    Service->>Template: Read or write using the key
    Template->>Store: Execute serialized Redis operation
    Store-->>Template: Return string or JSON value
    Template-->>Service: Return operation result
```

## Serialization and Compatibility

The module intentionally uses two serialization strategies:

- **String templates:** Redis templates serialize all key and value positions as strings. This is appropriate for direct string state, tokens, counters, and other explicitly textual values.
- **Spring Cache:** Cache keys are strings, while cache values are Jackson JSON with type information. This lets cached application objects be reconstructed without requiring each cache consumer to configure its own serializer.

Cache entries are time-bounded and null values are excluded. Consumers should treat cached values as disposable representations rather than a source of durable state, especially when changing serialized object structures.

## Failure and Override Behavior

- Redis infrastructure is not created by `RedisConfig` or `CacheConfig` unless `spring.redis.enabled=true`.
- An existing `RedisTemplate`, reactive template, or `CacheManager` is preserved because the module uses missing-bean conditions.
- An existing `OpenframeRedisKeyBuilder` is preserved, allowing applications with specialized namespace policies to override the default.
- An absent tenant ID fails at key-generation time for implicit tenant operations.
- A blank explicit tenant ID is rejected with `IllegalArgumentException`.
- Lettuce maintenance notifications are disabled regardless of the Redis feature flag when the configuration class is loaded.

## Integration Boundaries

Openframe Data Redis is infrastructure rather than a business-domain module. It does not define controllers, domain entities, or Redis record workflows. Services such as the OpenFrame API consume its auto-configured templates and cache manager, while application-specific code supplies relative keys and determines the meaning and lifecycle of stored values.

The module is designed to coexist with the repository’s other persistence integrations. MongoDB remains the durable document-store boundary, while Redis provides low-latency cache and transient-state capabilities. The module’s tenant-aware key policy is the boundary that prevents cache and transient-state collisions across tenants.

## Operational Guidance

1. Set `spring.redis.enabled=true` only for services that should create Redis templates, repositories, or Spring Cache infrastructure.
2. Set `openframe.redis.tenant-id` for every service that calls the implicit tenant-key methods.
3. Keep `openframe.redis.tenant-hash-tag=true` when tenant-local multi-key operations benefit from Redis Cluster slot locality.
4. Use global keys only for intentionally installation-wide state such as cross-tenant coordination.
5. Treat cache TTLs as part of consistency behavior: general caches expire after six hours, while fleet policy and query caches expire after one hour.
6. Do not manually concatenate tenant prefixes when the key builder is available; doing so can bypass isolation, hash-tag behavior, and configured prefixes.

## Dependency and Delivery Context

Openframe Data Redis is consumed from OpenFrame OSS Library at the pinned Maven version `7.0.11`. In the OpenFrame OSS Tenant deployment, Redis is provided by the `redis-cluster` data-source application and shared service configuration supplies Redis cluster nodes to Spring services. The module itself does not package or deploy Redis; deployment manifests and service configuration are responsible for the runtime Redis or Valkey endpoint.
