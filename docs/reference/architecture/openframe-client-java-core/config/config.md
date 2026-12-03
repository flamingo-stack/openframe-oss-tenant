# Config

The Config module provides Spring configuration for the OpenFrame Client service. It assembles three infrastructure concerns supplied by the `com.openframe.oss:openframe-client-core` library:

- A BCrypt password encoder for components that hash or verify passwords.
- A Redis-backed ShedLock provider for coordinating scheduled jobs across client replicas.
- A conditional Kafka listener container factory for delivery-dispatch events, including deserialization failure handling, retry policy, acknowledgement semantics, and rejection metrics.

The module is implemented in the OpenFrame OSS Library and runs as part of this repository's OpenFrame Client service. The tenant repository consumes the library at version `7.0.11`; the component source files are linked below at the source revision supplied for this documentation.

## Architecture Overview

Config is an application-startup module rather than a request-handling module. Spring discovers the configuration classes, creates the beans they expose, and makes those beans available to client-service controllers, services, schedulers, and Kafka listeners.

```mermaid
flowchart LR
    App["OpenFrame Client Service"] --> Spring["Spring Application Context"]
    Spring --> Password["Password Encoder Config"]
    Spring --> Lock["ShedLock Config"]
    Spring --> Delivery["Delivery Dispatch Listener Config"]
    Password --> BCrypt["BCrypt Password Encoder"]
    Lock --> Redis["Tenant-Scoped Redis Lock Provider"]
    Delivery --> Kafka["Kafka Listener Container Factory"]
    Kafka --> Dispatch["Delivery Dispatch Listener"]
    Kafka --> Metrics["Delivery Metrics"]
```

The three configurations are independent at startup, with one important exception: delivery-dispatch consumption is enabled only when both Kafka is enabled and a dispatch topic is configured. Redis is required when scheduled jobs request the lock provider, while the password encoder has no external data-store dependency.

## Components

| Component | Spring role | Primary responsibility |
| --- | --- | --- |
| `PasswordEncoderConfig` | Configuration class and bean provider | Exposes a BCrypt `PasswordEncoder`. |
| `ShedLockConfig` | Scheduling and distributed-lock configuration | Enables scheduling and ShedLock, then exposes a Redis-backed `LockProvider`. |
| `DeliveryDispatchListenerConfiguration` | Conditional Kafka configuration | Creates the delivery listener container factory and defines deserialization, retry, acknowledgement, and rejection behavior. |

## Configuration Flow

```mermaid
flowchart TD
    Start["Application Startup"] --> Scan["Spring Scans Configuration"]
    Scan --> PasswordConfig["Create Password Encoder Bean"]
    Scan --> LockConfig["Enable Scheduling and Scheduler Locks"]
    Scan --> KafkaCondition{"Kafka Enabled and Dispatch Topic Set?"}
    KafkaCondition -->|"Yes"| KafkaConfig["Create Delivery Listener Factory"]
    KafkaCondition -->|"No"| KafkaDisabled["Do Not Register Delivery Listener Factory"]
    KafkaConfig --> Consumer["Consume Delivery Records"]
    Consumer --> RecordOutcome{"Record Processing Outcome"}
    RecordOutcome -->|"Successful persistence"| Ack["Acknowledge Record"]
    RecordOutcome -->|"Mongo unavailable"| MongoRetry["Retry with Extended Backoff"]
    RecordOutcome -->|"Other repeated failure"| Reject["Record Rejected and Counted"]
```

## Password Encoder Configuration

`PasswordEncoderConfig` is a Spring `@Configuration` class that exposes a `PasswordEncoder` bean. The bean is an instance of `BCryptPasswordEncoder`, so callers depend on the Spring Security `PasswordEncoder` abstraction rather than constructing an encoder themselves.

This configuration centralizes password hashing policy for the client service. BCrypt provides salted, adaptive password hashing and is intended for one-way password storage and verification. The class does not define a password value, persistence mechanism, or authentication flow; those concerns remain with the services that inject the bean.

### Bean Contract

| Bean | Type | Implementation |
| --- | --- | --- |
| `passwordEncoder` | `PasswordEncoder` | `BCryptPasswordEncoder` |

Source: [PasswordEncoderConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/PasswordEncoderConfig.java)

## ShedLock Configuration

`ShedLockConfig` enables Spring scheduling with `@EnableScheduling` and enables ShedLock with a default maximum lock duration of 10 minutes through `@EnableSchedulerLock(defaultLockAtMostFor = "10m")`.

Its `lockProvider` bean uses three inputs:

1. A `RedisConnectionFactory` supplied by Spring Data Redis.
2. An `OpenframeRedisKeyBuilder`, which creates tenant-scoped key prefixes.
3. The `openframe.shedlock.environment` property, defaulting to `default` when absent.

The key prefix is produced by calling `keyBuilder.tenantKey("job-lock")`. The resulting Redis lock namespace is documented in the source as `of:{tenantId}:job-lock:<environment>:<lockName>`. This keeps lock names separated by tenant and environment while allowing multiple client-service replicas to compete for the same scheduled work.

```mermaid
sequenceDiagram
    participant Scheduler as "Scheduled Job"
    participant ShedLock as "ShedLock"
    participant Redis as "Redis Cluster"
    participant Pod as "Winning Client Pod"

    Scheduler->>ShedLock: Request distributed lock
    ShedLock->>Redis: Set tenant-scoped job lock
    Redis-->>ShedLock: Grant or deny lock
    ShedLock-->>Scheduler: Permit one replica to run
    Scheduler->>Pod: Execute scheduled task
    Pod->>Redis: Release or expire lock
```

### Locking Semantics

- The default maximum lock duration is 10 minutes. A job that exceeds this duration can become eligible for another execution after the lock expires.
- The lock provider is Redis-backed, so replicas coordinate through shared infrastructure rather than process-local state.
- The lock namespace includes the tenant key prefix and environment, reducing collisions between tenants and deployment environments.
- The configuration enables scheduling globally for the client service; individual scheduled jobs still determine their own schedules and lock names.

### Relevant Property

| Property | Default | Purpose |
| --- | --- | --- |
| `openframe.shedlock.environment` | `default` | Adds an environment segment to ShedLock keys. |

Source: [ShedLockConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/config/ShedLockConfig.java)

## Delivery Dispatch Listener Configuration

`DeliveryDispatchListenerConfiguration` defines the Kafka infrastructure used to consume delivery-dispatch records. It is active only when both conditions are true:

- `spring.oss-tenant.kafka.enabled` is exactly `true`, defaulting to `false`.
- `openframe.delivery.dispatch-topic` is not empty.

This prevents the client service from starting a delivery consumer when Kafka consumption is intentionally disabled or when no dispatch topic has been selected.

The configuration enables Kafka support and publishes a listener container factory named `deliveryDispatchListenerContainerFactory`. The factory uses the shared `ossTenantKafkaConsumerFactory`, changes value deserialization to an `ErrorHandlingDeserializer`, acknowledges records in `RECORD` mode, and applies a common error handler.

### Listener Container Behavior

| Setting | Value or behavior | Effect |
| --- | --- | --- |
| Factory bean name | `deliveryDispatchListenerContainerFactory` | Selects this factory for delivery-dispatch listeners. |
| Consumer factory | Shared `ossTenantKafkaConsumerFactory` configuration | Reuses the tenant service's Kafka connection and consumer properties. |
| Value deserializer | `ErrorHandlingDeserializer` wrapping `KafkaJsonSerdes.valueDeserializer()` | Converts value-deserialization failures into listener-visible errors. |
| Acknowledgement mode | `RECORD` | A record is acknowledged individually after successful listener processing. |
| Common error handler | `DefaultErrorHandler` | Chooses retry or give-up behavior based on the exception. |

### Deserialization Protection

Kafka can fail while polling when a value deserializer cannot read a record. In that situation, the listener and ordinary error handling may never receive the failure, allowing a malformed record to repeatedly block a partition.

The `failingDeserializationAsError` method copies the shared consumer configuration and creates a new `DefaultKafkaConsumerFactory` with an `ErrorHandlingDeserializer` for values. This moves the failure into the consumer error path, where the configured `DefaultErrorHandler` can classify it and give up on an unrecoverable record instead of retrying the same poll indefinitely.

The source comments call out a compatibility case in which a Jackson 2 deserializer cannot read a Jackson 3 payload. The wrapper is therefore an operational safeguard for malformed or incompatible records, not just a serialization convenience.

### Retry and Rejection Policy

The listener uses two fixed backoff policies:

- `MONGO_UNREACHABLE`: 5 seconds with unlimited attempts.
- `ANYTHING_ELSE`: 1 second with 10 attempts.

`backOffFor` classifies `DataAccessResourceFailureException` and `TransientDataAccessException` as Mongo availability failures. Those failures keep retrying because the record should remain available until the delivery result can be persisted. Other failures are retried briefly and then passed to `giveUp`.

`giveUp` records the `unrecoverable` rejection metric and logs the record key, topic, and offset. The record is then skipped so one application defect does not permanently block the tenant's Kafka partition.

```mermaid
flowchart TD
    Poll["Kafka Poll"] --> Deserialize["Deserialize Value"]
    Deserialize -->|"Failure"| ErrorHandler["Common Error Handler"]
    Deserialize -->|"Success"| Listener["Delivery Listener"]
    Listener --> Persist["Persist Delivery Result"]
    Persist -->|"Mongo unavailable"| LongRetry["Retry Every 5 Seconds Without Limit"]
    Persist -->|"Other failure"| ShortRetry["Retry Every 1 Second, Up to 10 Attempts"]
    ShortRetry -->|"Attempts Exhausted"| GiveUp["Count Rejection and Skip Record"]
    Persist -->|"Success"| Acknowledge["Acknowledge Record"]
    ErrorHandler -->|"Unrecoverable Deserialization"| GiveUp
```

### Delivery Failure Matrix

| Failure category | Detection | Backoff | Final behavior |
| --- | --- | --- | --- |
| Mongo resource or transient access failure | `DataAccessResourceFailureException` or `TransientDataAccessException` | 5 seconds, unlimited attempts | Keep retrying until persistence can proceed. |
| Other listener or persistence failure | Any other exception | 1 second, 10 attempts | Call `giveUp`, count rejection, and skip the record. |
| Value deserialization failure | `ErrorHandlingDeserializer` error path | Handled by the common error handler | Give up when unrecoverable, preventing a stuck partition. |

Source: [DeliveryDispatchListenerConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/delivery/DeliveryDispatchListenerConfiguration.java)

## Runtime Dependencies

Config relies on infrastructure that is configured outside these three classes:

- Spring Security supplies the `PasswordEncoder` abstraction and BCrypt implementation.
- Spring Data Redis supplies the Redis connection factory used by ShedLock.
- OpenFrame's Redis key builder supplies tenant-aware key naming.
- ShedLock coordinates scheduled execution across replicas.
- Spring Kafka supplies listener containers, consumer factories, acknowledgement handling, and error handling.
- OpenFrame Kafka JSON serdes provide the value deserializer.
- Delivery metrics receive the unrecoverable rejection count.

The service-level data source and message-broker endpoints are supplied by the tenant deployment configuration. This module consumes those beans and properties; it does not create Redis or Kafka infrastructure itself.

## Operational Considerations

### Redis Availability

Scheduled jobs that require the `LockProvider` depend on Redis connectivity. Verify that all client replicas resolve the same Redis cluster and that tenant-aware key construction is preserved. If the Redis namespace or environment property changes, previously held locks may no longer be visible under the new key space.

### Lock Duration

The 10-minute `lockAtMostFor` default should exceed the normal execution time of the protected scheduled jobs. It should not be treated as an unlimited lease. Long-running jobs need an explicit review of lock duration and job idempotency.

### Kafka Enablement

A delivery consumer is intentionally absent unless Kafka is enabled and `openframe.delivery.dispatch-topic` is populated. When diagnosing missing consumption, check both conditions before investigating listener code or broker connectivity.

### Poison Records

Unrecoverable records are logged and counted, then skipped. Operators should use the topic, partition or offset context available in surrounding Kafka tooling together with the logged record key and offset to investigate malformed or incompatible payloads.

### Partition Progress

The error-handling design prioritizes partition progress for non-transient failures while preserving retry behavior for Mongo availability. This is appropriate for a single-partition or low-partition tenant workflow, but it means skipped records require observability and follow-up if delivery guarantees are business-critical.

## Scope and Boundaries

Config does not define the delivery listener's business processing, scheduled job implementations, Redis cluster deployment, Kafka topics, or password authentication endpoints. It supplies the Spring wiring and failure policies that let those higher-level components operate consistently.

For source-level implementation details, consult the linked files in the OpenFrame OSS Library. For deployment-level values, consult the tenant service configuration that supplies the referenced Spring properties and infrastructure beans.
