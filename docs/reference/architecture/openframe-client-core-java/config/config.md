# Config

The Config module provides Spring Boot configuration for the OpenFrame client service. It assembles three runtime concerns from the OpenFrame OSS Library's `openframe-client-core` artifact:

- A BCrypt password encoder for components that need password hashing.
- Redis-backed ShedLock coordination for scheduled jobs running across client replicas.
- Conditional Kafka delivery-dispatch consumption with record-level acknowledgement, deserialization protection, retry policy, and rejection metrics.

All three components are supplied by the library source used by this repository's `openframe-client` service. They are discovered as Spring configuration classes during application startup rather than being invoked directly by application code.

## Module Context

The Config module belongs to `openframe-client-core-java` in the OpenFrame OSS Library. In this deployment, the library is assembled into the OpenFrame client service. The repository consumes the OpenFrame OSS Library at version `7.0.11`; the source links below identify the exact library revision represented by the provided components.

```mermaid
flowchart LR
    App["OpenFrame Client Service"] --> Spring["Spring Application Context"]
    Spring --> Password["Password Encoder Configuration"]
    Spring --> Lock["ShedLock Configuration"]
    Spring --> Delivery["Delivery Dispatch Listener Configuration"]
    Password --> BCrypt["BCrypt Password Encoder"]
    Lock --> Redis["Tenant-Scoped Redis Lock"]
    Delivery --> Kafka["Kafka Delivery Dispatch Consumer"]
    Delivery --> Metrics["Delivery Rejection Metrics"]
```

## Responsibilities

| Configuration | Activation | Main responsibility | External infrastructure |
| --- | --- | --- | --- |
| `PasswordEncoderConfig` | Always discovered as Spring configuration | Exposes a `PasswordEncoder` bean backed by BCrypt | None |
| `ShedLockConfig` | Always discovered as Spring configuration | Enables scheduling and distributed scheduler locks | Redis |
| `DeliveryDispatchListenerConfiguration` | Enabled only when Kafka is enabled and a dispatch topic is configured | Creates a Kafka listener container with safe deserialization and failure handling | Kafka and the delivery persistence/metrics layers |

## Configuration Components

### Password Encoder Configuration

`PasswordEncoderConfig` is a Spring `@Configuration` class that exposes one bean:

- `passwordEncoder()` returns a new `BCryptPasswordEncoder`.

The bean is typed as Spring Security's `PasswordEncoder`, allowing authentication or registration services to depend on the abstraction rather than on BCrypt directly. The class does not define a strength parameter, so BCrypt uses the library and framework default configuration.

Source: [PasswordEncoderConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/PasswordEncoderConfig.java)

### ShedLock Configuration

`ShedLockConfig` connects Spring scheduling with a Redis-backed distributed lock provider.

The class enables:

- Spring scheduled task processing through `@EnableScheduling`.
- ShedLock annotations through `@EnableSchedulerLock`.
- A default maximum lock duration of 10 minutes through `defaultLockAtMostFor = "10m"`.

The `lockProvider(...)` bean receives a `RedisConnectionFactory`, an `OpenframeRedisKeyBuilder`, and the property `openframe.shedlock.environment`. The property defaults to `default` when absent. The key builder supplies the tenant-scoped `job-lock` prefix, and `RedisLockProvider` combines that prefix with the environment and lock name.

The resulting key shape is documented in the source as:

```text
of:{tenantId}:job-lock:<environment>:<lockName>
```

This prevents multiple OpenFrame client replicas from executing the same scheduled job concurrently while preserving tenant isolation. The configuration is used for scheduled client work such as RMM schedule sweeps and script-execution watchdog processing.

Source: [ShedLockConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/ShedLockConfig.java)

#### Scheduled Job Coordination Flow

```mermaid
sequenceDiagram
    participant Scheduler as "Client Scheduler"
    participant Provider as "Redis Lock Provider"
    participant Redis as "Tenant Redis"
    participant Job as "Scheduled Job"

    Scheduler->>Provider: Request tenant-scoped job lock
    Provider->>Redis: Acquire lock with environment and lock name
    Redis-->>Provider: Grant or deny lock
    alt lock granted
        Provider-->>Scheduler: Lock acquired
        Scheduler->>Job: Execute one scheduled run
        Job-->>Scheduler: Run completes
        Scheduler->>Provider: Release lock
        Provider->>Redis: Delete or expire lock
    else lock denied
        Provider-->>Scheduler: Another replica owns the lock
        Scheduler-->>Scheduler: Skip this replica's run
    end
```

### Delivery Dispatch Listener Configuration

`DeliveryDispatchListenerConfiguration` configures the Kafka consumer used for delivery dispatch. It is guarded by this condition:

```text
spring.oss-tenant.kafka.enabled == true
and
openframe.delivery.dispatch-topic is not empty
```

If either condition is false, the configuration does not create the listener container factory. This keeps delivery consumption disabled unless the deployment explicitly enables the tenant Kafka integration and supplies a dispatch topic.

The configuration performs the following setup:

1. Enables Kafka listener processing.
2. Creates the named `deliveryDispatchListenerContainerFactory` bean.
3. Reuses the shared `ossTenantKafkaConsumerFactory` consumer settings.
4. Wraps the value deserializer with `ErrorHandlingDeserializer` and the library's Kafka JSON value deserializer.
5. Uses record-level acknowledgements so a delivery record is acknowledged after its listener processing succeeds.
6. Installs a `DefaultErrorHandler` with different backoff behavior for Mongo availability failures and other failures.
7. Records unrecoverable delivery rejections through `DeliveryMetrics` before logging and skipping the record.

Source: [DeliveryDispatchListenerConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListenerConfiguration.java)

#### Kafka Error Policy

The listener distinguishes infrastructure unavailability from other failures:

| Failure category | Detection | Backoff | Outcome |
| --- | --- | --- | --- |
| Mongo unavailable or transient data access failure | `DataAccessResourceFailureException` or `TransientDataAccessException` | 5 seconds, unlimited attempts | Keep retrying until Mongo is available |
| Other processing failure | All other exceptions | 1 second, up to 10 attempts | Invoke the rejection callback after retries are exhausted |
| Value deserialization failure | Wrapped by `ErrorHandlingDeserializer` | Handled by the common error handler | Avoid blocking the consumer poll loop; unrecoverable records can be skipped |

When a record is given up, the configuration increments the `unrecoverable` delivery-rejection metric and logs the record key, topic, and offset. This prevents a permanently malformed or otherwise unrecoverable record from blocking a partition indefinitely. Mongo-related failures intentionally remain retryable because acknowledging the record before persistence would risk losing the delivery hand-off.

#### Delivery Listener Flow

```mermaid
flowchart TD
    Record["Kafka Delivery Record"] --> Deserialize["Error-Handling JSON Deserializer"]
    Deserialize --> Valid{"Deserialization succeeds?"}
    Valid -->|"yes"| Listener["Delivery Listener"]
    Valid -->|"no"| Handler["Common Error Handler"]
    Listener --> Persist{"Delivery processing succeeds?"}
    Persist -->|"yes"| Ack["Acknowledge Record"]
    Persist -->|"no"| Mongo{"Mongo availability failure?"}
    Mongo -->|"yes"| MongoRetry["Retry every 5 seconds indefinitely"]
    MongoRetry --> Listener
    Mongo -->|"no"| GeneralRetry["Retry every 1 second up to 10 attempts"]
    GeneralRetry --> Exhausted{"Retries exhausted?"}
    Exhausted -->|"no"| Listener
    Exhausted -->|"yes"| Reject["Record rejection metric and log"]
    Handler --> Reject
```

## Runtime Dependencies

The Config module does not own the infrastructure it connects to. It expects the surrounding OpenFrame client application to provide the following beans or services:

- A Spring `RedisConnectionFactory` for ShedLock.
- `OpenframeRedisKeyBuilder` for tenant-scoped lock keys.
- A shared `ossTenantKafkaConsumerFactory` for Kafka connection and consumer properties.
- `DeliveryMetrics` for rejection accounting.
- The delivery listener and persistence path that process records after the container invokes them.

The repository's deployment configuration supplies Kafka and Redis endpoints for the OpenFrame client service, while the library configuration shown here supplies the application-level wiring and failure behavior. The Config module itself does not define credentials, hostnames, topics, or Redis cluster members.

## Operational Considerations

### Redis Locks

- Keep the lock namespace tenant-scoped through `OpenframeRedisKeyBuilder`.
- Choose distinct `openframe.shedlock.environment` values when independent environments share Redis infrastructure.
- Ensure the maximum execution time of scheduled jobs is compatible with the 10-minute default lock duration. A job that legitimately runs longer requires an explicit ShedLock policy at the scheduled method or an appropriate configuration change.

### Kafka Delivery Dispatch

- Set `spring.oss-tenant.kafka.enabled` to `true` and configure `openframe.delivery.dispatch-topic` before expecting delivery records to be consumed.
- Treat Mongo connectivity failures as an infrastructure recovery condition. Unlimited retry is intentional and prevents premature acknowledgement.
- Monitor the `unrecoverable` delivery rejection metric and correlate it with the logged Kafka topic and offset.
- Preserve the deserializer wrapper. Without it, malformed values can fail inside the Kafka poll path and repeatedly stall a partition before the listener error handler can make a decision.

### Password Handling

- Inject the `PasswordEncoder` abstraction rather than constructing BCrypt encoders in services.
- Store only encoded password values. This configuration does not provide password recovery, credential storage, or authentication flow orchestration.

## Component Reference

| Component | Package | Role | Source |
| --- | --- | --- | --- |
| `PasswordEncoderConfig` | `com.openframe.client.config` | BCrypt bean configuration | [Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/PasswordEncoderConfig.java) |
| `ShedLockConfig` | `com.openframe.client.config` | Scheduling and Redis lock configuration | [Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/ShedLockConfig.java) |
| `DeliveryDispatchListenerConfiguration` | `com.openframe.client.listener.delivery` | Conditional Kafka listener factory and error policy | [Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListenerConfiguration.java) |

## Summary

Config is the application-wiring boundary for three cross-cutting client capabilities: secure password encoding, singleton scheduled execution across replicas, and resilient delivery dispatch consumption. Its behavior is primarily determined by Spring bean discovery and conditional properties. Redis coordinates scheduled work, Kafka delivers dispatch records, and the error policy ensures transient persistence failures are retried while malformed or unrecoverable records are measured and released from the partition.