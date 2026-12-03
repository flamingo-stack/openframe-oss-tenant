# Rmm Watchdog Services

This child document describes the four implementation components that make up Rmm Watchdog Services in `com.openframe.oss:openframe-client-core`. The code is supplied by the OpenFrame OSS Library and runs inside this repository's OpenFrame client service.

## Component Model

```mermaid
flowchart TD
    Contract["DeliveryRepublisher contract"] --> Registry["DeliveryRepublisherRegistry"]
    Registry --> Schedule["ScheduleDeliveryRepublisher"]
    Registry --> Software["SoftwareDeliveryRepublisher"]
    Schedule --> ScheduleMessage["ScriptScheduleExecutionMessage"]
    ScheduleMessage --> ScheduleNats["ScriptScheduleNatsPublisher"]
    Software --> SoftwareMessage["ScriptMessage"]
    SoftwareMessage --> SoftwareNats["SoftwareNatsPublisher"]
```

## Delivery Republisher Contract

`DeliveryRepublisher` defines two operations:

- `channel()` identifies the `DeliveryChannel` owned by the implementation.
- `republish(String machineId, String messageJson)` accepts the destination machine and serialized delivery payload.

The interface keeps dispatch independent of concrete message formats. A caller can resolve a strategy using the channel and pass the stored JSON without coupling itself to schedule or software message classes.

Source: [DeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisher.java)

## Registry Construction and Lookup

`DeliveryRepublisherRegistry` is a Spring `@Component` that receives a list of all available `DeliveryRepublisher` beans. During construction it builds an `EnumMap` keyed by `DeliveryChannel`.

The registry enforces two important invariants:

1. If two implementations claim the same channel, construction fails with an `IllegalStateException` that names both classes.
2. If a caller requests a channel without a registered strategy, `get` fails with an `IllegalStateException` instead of returning null.

These checks make channel coverage deterministic and expose assembly errors at startup or dispatch time.

Source: [DeliveryRepublisherRegistry.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisherRegistry.java)

## Schedule Recovery

`ScheduleDeliveryRepublisher` owns `DeliveryChannel.SCHEDULE` and is always declared as a Spring component.

```mermaid
flowchart LR
    Json["Serialized schedule JSON"] --> Mapper["ObjectMapper"]
    Mapper --> Message["ScriptScheduleExecutionMessage"]
    Message --> Context["Tenant encryption context"]
    Context --> Revealed["Revealed script values"]
    Revealed --> Publisher["ScriptScheduleNatsPublisher"]
    Publisher --> Machine["Target machine"]
```

The implementation performs the following sequence:

1. Deserialize `messageJson` into `ScriptScheduleExecutionMessage`.
2. Read the tenant identifier from `TenantIdProvider`.
3. Create an `EncryptionContext` for that tenant and the `SCRIPT_ENV_VAR` secret purpose.
4. Use `EncryptionService.decrypt` while calling the message's `revealed` transformation.
5. Publish the revealed message with `ScriptScheduleNatsPublisher.publish(machineId, revealed)`.

The entire operation is enclosed in a `try` block. Any mapping, tenant, decryption, or publishing error is logged at warning level with the machine identifier and does not escape the republisher method.

Source: [ScheduleDeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/ScheduleDeliveryRepublisher.java)

## Software Recovery

`SoftwareDeliveryRepublisher` owns `DeliveryChannel.SOFTWARE`. It is conditional on `openframe.rmm.software.enabled=true`, so disabled software functionality does not contribute a registry strategy.

Its recovery sequence is:

1. Deserialize `messageJson` into `ScriptMessage`.
2. Call `SoftwareNatsPublisher.publishSoftware(machineId, message)`.
3. Log a warning containing the machine identifier if deserialization or publishing fails.

Unlike schedule recovery, the software implementation has no decryption step in this class. It forwards the typed message to the software publisher after parsing.

Source: [SoftwareDeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/SoftwareDeliveryRepublisher.java)

## Runtime Matrix

| Implementation | Channel | Bean condition | Message type | Publisher |
|---|---|---|---|---|
| `ScheduleDeliveryRepublisher` | `SCHEDULE` | None | `ScriptScheduleExecutionMessage` | `ScriptScheduleNatsPublisher` |
| `SoftwareDeliveryRepublisher` | `SOFTWARE` | `openframe.rmm.software.enabled=true` | `ScriptMessage` | `SoftwareNatsPublisher` |

## Failure and Extension Rules

Republisher failures are isolated and reported through warning logs. This behavior is useful for watchdog processing because one malformed or unavailable delivery does not automatically terminate the caller's broader recovery loop.

To add a channel, implement `DeliveryRepublisher`, expose the new channel from `channel()`, deserialize the appropriate message, and publish it through the matching transport adapter. Register the implementation as a Spring component. Do not add a second implementation for an existing channel: the registry rejects duplicate ownership.

## Source and Version Context

All four components are from the OpenFrame OSS Library's `openframe-client-core` source tree. The repository consumes the corresponding library artifact at version `7.0.11`.
