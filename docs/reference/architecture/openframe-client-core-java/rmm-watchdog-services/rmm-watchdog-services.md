# Rmm Watchdog Services

## Purpose

The Rmm Watchdog Services module provides the republishing layer for RMM delivery messages that need to be retried or recovered by the OpenFrame client. It is implemented in the OpenFrame OSS Library's `openframe-client-core` artifact and runs inside this repository's `openframe/services/openframe-client` service.

The module has four components:

- `DeliveryRepublisher` defines the channel-specific republishing contract.
- `DeliveryRepublisherRegistry` discovers implementations and resolves them by `DeliveryChannel`.
- `ScheduleDeliveryRepublisher` restores scheduled script execution messages and publishes them to NATS.
- `SoftwareDeliveryRepublisher` restores software delivery messages and publishes them to NATS when software RMM support is enabled.

The implementation is supplied by the pinned `com.openframe.oss:openframe-client-core` library dependency. The dependency is consumed at version `7.0.11` by this repository. The source files are documented from the library source at the following verified locations:

- [`DeliveryRepublisher.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisher.java)
- [`DeliveryRepublisherRegistry.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisherRegistry.java)
- [`ScheduleDeliveryRepublisher.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/ScheduleDeliveryRepublisher.java)
- [`SoftwareDeliveryRepublisher.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/SoftwareDeliveryRepublisher.java)

## Architectural Role

The watchdog sits between persisted or recovered delivery payloads and the NATS publishers that deliver work back to an endpoint. It does not execute scripts or software operations itself. Instead, it selects a republisher for the delivery channel, deserializes the JSON payload into the channel's message type, applies any required tenant-scoped transformation, and submits the message to the appropriate publisher.

```mermaid
flowchart LR
    Watchdog["Watchdog or Recovery Caller"] --> Registry["Delivery Republisher Registry"]
    Registry --> Schedule["Schedule Delivery Republisher"]
    Registry --> Software["Software Delivery Republisher"]
    Schedule --> ScheduleMessage["Script Schedule Execution Message"]
    ScheduleMessage --> SchedulePublisher["Script Schedule NATS Publisher"]
    Software --> SoftwareMessage["Script Message"]
    SoftwareMessage --> SoftwarePublisher["Software NATS Publisher"]
    SchedulePublisher --> Nats["NATS Delivery Stream"]
    SoftwarePublisher --> Nats
```

## Component Responsibilities

### Delivery Republisher

`DeliveryRepublisher` is the extension point for delivery-channel recovery. Each implementation must:

1. Return the `DeliveryChannel` it handles through `channel()`.
2. Accept a machine identifier and serialized message through `republish(String machineId, String messageJson)`.
3. Convert and publish the message using the channel-specific protocol.

The interface keeps registry and watchdog logic independent of the concrete message schema and NATS publisher. Adding another delivery channel consists of implementing this contract and registering the implementation as a Spring component.

### Delivery Republisher Registry

`DeliveryRepublisherRegistry` is a Spring `@Component` that receives all available `DeliveryRepublisher` beans through constructor injection. It builds an `EnumMap<DeliveryChannel, DeliveryRepublisher>` during application startup.

The registry enforces two invariants:

- Every registered channel has at most one republisher. Duplicate registrations fail fast with an `IllegalStateException` that identifies both conflicting classes.
- Every requested channel must have a registered implementation. A missing channel fails with an `IllegalStateException` rather than silently dropping the delivery.

This makes channel selection deterministic and moves configuration errors to startup or the first explicit lookup, instead of allowing an ambiguous or lost retry.

### Schedule Delivery Republisher

`ScheduleDeliveryRepublisher` handles `DeliveryChannel.SCHEDULE`. Its processing sequence is:

1. Deserialize the JSON payload as `ScriptScheduleExecutionMessage`.
2. Obtain the current tenant identifier from `TenantIdProvider`.
3. Create a tenant-scoped `EncryptionContext` for the `SCRIPT_ENV_VAR` secret purpose.
4. Reveal encrypted values by decrypting them with `EncryptionService`.
5. Publish the revealed message for the target machine through `ScriptScheduleNatsPublisher`.

The transformation is important because scheduled script payloads can contain encrypted script environment variables. The message is decrypted only in the tenant context used for republishing, and the publisher receives the resulting message rather than the original encrypted representation.

Any deserialization, tenant lookup, decryption, or publishing exception is caught and logged at warning level with the machine identifier. The method does not propagate the exception to its caller.

### Software Delivery Republisher

`SoftwareDeliveryRepublisher` handles `DeliveryChannel.SOFTWARE`. It is conditional on the Spring property `openframe.rmm.software.enabled` being set to `true`, so software delivery recovery is not active when the software RMM feature is disabled.

When enabled, it:

1. Deserializes the JSON payload as `ScriptMessage`.
2. Publishes the message for the target machine through `SoftwareNatsPublisher.publishSoftware`.
3. Logs a warning if deserialization or publishing fails.

Unlike the schedule path, the software path does not perform tenant-scoped decryption in this component. It forwards the deserialized software message to the software publisher.

## Message Flow

```mermaid
sequenceDiagram
    participant Caller as "Watchdog Caller"
    participant Registry as "Republisher Registry"
    participant Republisher as "Channel Republisher"
    participant Mapper as "Object Mapper"
    participant Crypto as "Encryption Service"
    participant Publisher as "NATS Publisher"
    participant Agent as "Machine Delivery Consumer"

    Caller->>Registry: Resolve republisher by delivery channel
    Registry-->>Caller: Return unique channel handler
    Caller->>Republisher: Republish machine identifier and JSON
    Republisher->>Mapper: Deserialize channel message
    alt Schedule delivery
        Republisher->>Crypto: Decrypt script environment values in tenant context
        Crypto-->>Republisher: Return revealed message
    end
    Republisher->>Publisher: Publish message for machine
    Publisher-->>Agent: Deliver recovered RMM message
```

## Channel Resolution

The registry uses the `DeliveryChannel` enum as the lookup key. The currently documented mappings are:

| Delivery channel | Implementation | Message type | Publisher | Activation |
|---|---|---|---|---|
| `SCHEDULE` | `ScheduleDeliveryRepublisher` | `ScriptScheduleExecutionMessage` | `ScriptScheduleNatsPublisher` | Always registered as a component |
| `SOFTWARE` | `SoftwareDeliveryRepublisher` | `ScriptMessage` | `SoftwareNatsPublisher` | Registered only when `openframe.rmm.software.enabled=true` |

A channel is not inferred from the JSON payload. The caller must supply the channel to the registry before invoking the selected handler. This keeps routing explicit and allows each handler to use the correct deserialization target.

## Error Handling And Operational Behavior

The registry treats duplicate channel implementations as a configuration error and throws during construction. It also throws when a caller asks for a channel with no active implementation.

The concrete republishers use a different policy for delivery-time failures: they catch exceptions and emit warning logs containing the machine identifier. This prevents one malformed or temporarily undeliverable message from interrupting the broader watchdog processing loop. The trade-off is that callers cannot distinguish success from failure through the `void` return type; operational monitoring should therefore include the warning logs and the downstream NATS delivery state.

The schedule republisher logs failures using the message `Failed to re-publish schedule delivery`, while the software republisher uses `Failed to re-publish software delivery`. These messages provide channel-level filtering for troubleshooting.

## Configuration And Dependencies

The module relies on Spring component discovery and constructor injection. Its direct runtime collaborators are:

- Jackson `ObjectMapper` for message deserialization.
- `DeliveryChannel` and RMM message models from the OpenFrame data layer.
- `ScriptScheduleNatsPublisher` and `SoftwareNatsPublisher` for NATS delivery.
- `TenantIdProvider`, `EncryptionService`, `EncryptionContext`, and `SecretPurpose.SCRIPT_ENV_VAR` for schedule-message decryption.
- The `openframe.rmm.software.enabled` property to enable software delivery republishing.

The module does not define a separate persistence store, scheduler, endpoint, or command-line interface. It is a focused service-layer adapter used by the surrounding OpenFrame client watchdog and recovery workflows.

## Extension Guidelines

To support a new delivery channel:

1. Implement `DeliveryRepublisher` in the RMM watchdog package.
2. Return a unique `DeliveryChannel` value from `channel()`.
3. Deserialize the payload into the channel-specific message model.
4. Apply channel-specific security or transformation requirements before publishing.
5. Publish through the channel's NATS publisher.
6. Register the implementation as a Spring component, optionally guarded by a feature property.
7. Verify that no other active bean returns the same channel.

The implementation should preserve the existing failure boundary: log the machine identifier and channel when republishing fails, and avoid allowing a single delivery error to stop unrelated watchdog work.

## Source And Ownership

All four core components belong to the OpenFrame OSS Library's `openframe-client-core` artifact. In this tenant repository, the artifact is assembled into the OpenFrame client service rather than reimplemented locally. For changes to the component behavior, consult and update the library source linked above, then consume the corresponding published library version in the tenant service.
