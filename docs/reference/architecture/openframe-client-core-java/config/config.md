# Config

The Config module provides the Spring configuration that assembles core runtime infrastructure for the OpenFrame client service. It is supplied by the `com.openframe.oss:openframe-client-core` library and runs in this repository's `openframe-client` service.

The module has three responsibilities:

- Expose a BCrypt password encoder for Spring Security consumers.
- Enable distributed scheduling and configure Redis-backed ShedLock coordination.
- Enable the delivery-dispatch Kafka listener only when Kafka delivery dispatch is explicitly configured, then apply record-level acknowledgement and failure handling.

The implementation is intentionally infrastructure-focused. It does not define business workflows; instead, it supplies beans and listener behavior consumed by authentication, scheduled-job, and delivery-processing components elsewhere in the client service.

## Architecture Overview

The three configuration classes participate in application startup as Spring-managed configuration. Password encoding is always available. Scheduling and ShedLock are enabled by `ShedLockConfig`. Delivery dispatch is conditional and creates a dedicated Kafka listener container factory when both the Kafka feature flag and dispatch topic are present.

```mermaid
flowchart TD
    App["OpenFrame Client Application"] --> Spring["Spring Application Context"]
    Spring --> Password["PasswordEncoderConfig"]
    Spring --> Scheduling["ShedLockConfig"]
    Spring --> Delivery["DeliveryDispatchListenerConfiguration"]
    Password --> BCrypt["BCrypt PasswordEncoder bean"]
    Scheduling --> RedisFactory["RedisConnectionFactory"]
    Scheduling --> KeyBuilder["OpenframeRedisKeyBuilder"]
    RedisFactory --> LockProvider["Redis LockProvider"]
    KeyBuilder --> LockProvider
    Delivery --> KafkaFactory["Delivery Listener Container Factory"]
    KafkaFactory --> KafkaConsumer["ossTenantKafkaConsumerFactory"]
    KafkaFactory --> ErrorPolicy["Deserialization and retry policy"]
    LockProvider --> ScheduledJobs["Client scheduled jobs"]
    KafkaConsumer --> DeliveryTopic["Configured dispatch topic"]
```

## Configuration Components

### Password Encoder Configuration

`PasswordEncoderConfig` is a Spring `@Configuration` class that exposes a `PasswordEncoder` bean backed by `BCryptPasswordEncoder`. Any authentication or credential-related component that requests Spring's `PasswordEncoder` interface receives this implementation through dependency injection.

BCrypt keeps password hashing details behind the standard Spring Security abstraction. Consumers should depend on `PasswordEncoder`, rather than constructing a BCrypt implementation themselves.

Source: [PasswordEncoderConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/PasswordEncoderConfig.java)

### ShedLock Configuration

`ShedLockConfig` enables Spring scheduling with `@EnableScheduling` and enables ShedLock annotations with a default maximum lock duration of ten minutes through `@EnableSchedulerLock(defaultLockAtMostFor = "10m")`.

Its `lockProvider` bean constructs a Redis-backed `RedisLockProvider` using:

- The application-managed `RedisConnectionFactory`.
- `OpenframeRedisKeyBuilder` to create a tenant-scoped key prefix.
- The `openframe.shedlock.environment` property, defaulting to `default`.

The key prefix is derived from `keyBuilder.tenantKey("job-lock")`. This isolates scheduled-job locks by tenant and prefixes each lock with the configured environment. The design allows multiple client replicas to compete for the same scheduled work while ensuring that one execution acquires the lock for a given job.

The configuration comment identifies the RMM schedule sweep and `ScriptExecution` watchdog as representative scheduled workloads. The lock provider is shared infrastructure; the individual scheduled jobs remain responsible for declaring their own lock names and scheduling expressions.

Source: [ShedLockConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/ShedLockConfig.java)

### Delivery Dispatch Listener Configuration

`DeliveryDispatchListenerConfiguration` wires the Kafka listener container used for delivery dispatch. The configuration is active only when both conditions are true:

- `spring.oss-tenant.kafka.enabled` is `true`.
- `openframe.delivery.dispatch-topic` is not empty.

When active, it enables Kafka support and registers the `deliveryDispatchListenerContainerFactory` bean. The factory uses the shared `ossTenantKafkaConsumerFactory`, wraps value deserialization with `ErrorHandlingDeserializer`, acknowledges records in `AckMode.RECORD`, and installs a common `DefaultErrorHandler`.

The configuration separates failures into two retry policies:

- MongoDB resource or transient-data-access failures use a five-second backoff with unlimited attempts. This keeps a delivery record pending while the persistence dependency is unavailable.
- Other failures use a one-second backoff with ten attempts. After those attempts, the record is given up, counted as unrecoverable through `DeliveryMetrics`, and logged with its machine ID, topic, and offset.

Wrapping the value deserializer is important because malformed or incompatible records can otherwise fail during Kafka polling before the listener and error handler receive them. With `ErrorHandlingDeserializer`, the failure reaches the configured error handler and can be rejected without permanently blocking the partition.

The record acknowledgement mode is `RECORD`, so a record is acknowledged independently after successful processing. The error-handling comments further indicate that persistence must complete before a record is considered successfully handled.

Source: [DeliveryDispatchListenerConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListenerConfiguration.java)

## Runtime Flows

### Scheduled Job Coordination

```mermaid
sequenceDiagram
    participant Job as "Scheduled Client Job"
    participant Spring as "Spring Scheduler"
    participant Provider as "Redis LockProvider"
    participant Redis as "Redis"

    Spring->>Job: Trigger scheduled method
    Job->>Provider: Request tenant-scoped job lock
    Provider->>Redis: Acquire environment-qualified lock
    alt Lock acquired
        Redis-->>Provider: Lock granted
        Provider-->>Job: Proceed with execution
        Job->>Redis: Release or expire lock
    else Lock already held
        Redis-->>Provider: Lock denied
        Provider-->>Job: Skip this replica
    end
```

The default lock ceiling is ten minutes. If a job exceeds that period without renewing or completing, the lock can become available again according to ShedLock behavior; job implementations should therefore use appropriate lock names and execution bounds.

### Delivery Dispatch Error Handling

```mermaid
flowchart TD
    Record["Kafka delivery record"] --> Deserialize["Deserialize value"]
    Deserialize -->|"Failure"| Handler["DefaultErrorHandler"]
    Deserialize -->|"Success"| Listener["Delivery listener"]
    Listener --> Persist["Persist delivery result"]
    Persist -->|"Mongo unavailable"| MongoRetry["Retry every 5 seconds"]
    MongoRetry --> Persist
    Persist -->|"Other failure"| GeneralRetry["Retry every 1 second, up to 10 attempts"]
    GeneralRetry --> Persist
    GeneralRetry -->|"Attempts exhausted"| GiveUp["Record unrecoverable and skip"]
    Handler --> GiveUp
    Persist -->|"Success"| Ack["Acknowledge record"]
    GiveUp --> Metrics["Record rejected metric"]
    GiveUp --> Log["Log machine, topic, and offset"]
```

## Configuration Contract

| Property or bean | Role | Behavior |
|---|---|---|
| `PasswordEncoder` | Password hashing abstraction | Provided as a BCrypt-backed bean. |
| `openframe.shedlock.environment` | ShedLock environment namespace | Defaults to `default` when absent. |
| `spring.oss-tenant.kafka.enabled` | Kafka feature switch | Delivery listener configuration requires the value `true`. |
| `openframe.delivery.dispatch-topic` | Delivery dispatch activation guard | Must be non-empty for the delivery listener configuration to load. |
| `RedisConnectionFactory` | ShedLock persistence connection | Injected into the Redis lock provider. |
| `OpenframeRedisKeyBuilder` | Tenant-aware lock key construction | Builds the `job-lock` prefix used by ShedLock. |
| `ossTenantKafkaConsumerFactory` | Shared Kafka consumer settings | Supplies consumer configuration to the delivery listener factory. |

## Operational Considerations

- If Kafka is disabled or the dispatch topic is unset, the delivery listener configuration is not created. This is an intentional feature gate rather than a listener failure.
- Redis availability affects distributed scheduling. Without the Redis-backed lock provider, multiple client replicas may not be able to coordinate scheduled work safely.
- The lock key is tenant-scoped and environment-qualified. Deployments should preserve consistent tenant and environment configuration across replicas that share scheduled workloads.
- MongoDB outages are treated as recoverable and retried indefinitely by the delivery listener. Operators should monitor retry volume and persistence health because a continuously unavailable MongoDB can keep a partition from advancing.
- Non-Mongo failures eventually result in a rejected record. The `DeliveryMetrics` counter and structured error log provide the primary signals for investigation.
- The deserializer wrapper prevents malformed records from repeatedly blocking polling before the listener error handler can act.

## Module Boundaries

Config supplies application infrastructure for the OpenFrame client service. It does not own password lifecycle management, scheduled business logic, delivery persistence, Redis key semantics, or Kafka topic provisioning. Those responsibilities belong to the consuming services and shared libraries that provide the injected interfaces and factories.

The implementation is published by the OpenFrame OSS Library and consumed at runtime through the `com.openframe.oss:openframe-client-core` artifact. The source links above point to the exact library files that provide these configuration classes.
