# Rmm Watchdog Services

The Rmm Watchdog Services module provides the delivery-recovery boundary for Remote Monitoring and Management (RMM) work in the OpenFrame client. It identifies a delivery channel, reconstructs a persisted delivery message, applies channel-specific recovery behavior, and republishes the work to the appropriate NATS publisher.

The module is implemented by four components from the `com.openframe.oss:openframe-client-core` artifact in the OpenFrame OSS Library. In this repository, that library code runs as part of the OpenFrame client service.

## Purpose and Scope

Rmm Watchdog Services addresses deliveries that need to be republished after a watchdog or recovery workflow detects that a prior delivery did not complete normally. It deliberately separates channel selection from channel-specific message handling:

- `DeliveryRepublisher` defines the small strategy contract.
- `DeliveryRepublisherRegistry` maps each `DeliveryChannel` to exactly one strategy.
- `ScheduleDeliveryRepublisher` restores scheduled script execution messages and decrypts protected script environment values before publishing.
- `SoftwareDeliveryRepublisher` restores software delivery messages and republishes them when software support is enabled.

The module does not itself implement watchdog scheduling, persistence, retry timing, or NATS transport. Those responsibilities belong to collaborating services and publishers supplied by the broader OpenFrame client stack.

## Architecture Overview

```mermaid
flowchart LR
    Watchdog["Watchdog or recovery caller"] --> Registry["DeliveryRepublisherRegistry"]
    Registry --> Channel["DeliveryChannel"]
    Channel --> Schedule["ScheduleDeliveryRepublisher"]
    Channel --> Software["SoftwareDeliveryRepublisher"]
    Schedule --> ParseSchedule["Parse schedule message"]
    ParseSchedule --> Decrypt["Decrypt script environment values"]
    Decrypt --> SchedulePublisher["ScriptScheduleNatsPublisher"]
    Software --> ParseSoftware["Parse software message"]
    ParseSoftware --> SoftwarePublisher["SoftwareNatsPublisher"]
    SchedulePublisher --> Nats["NATS delivery path"]
    SoftwarePublisher --> Nats
```

`DeliveryRepublisherRegistry` is the composition point. Spring injects all available `DeliveryRepublisher` implementations into the registry. Each implementation advertises its channel through `channel()`, and the registry stores the strategy in an `EnumMap` keyed by `DeliveryChannel`.

## Republish Flow

```mermaid
sequenceDiagram
    participant Watchdog as "Watchdog caller"
    participant Registry as "Republisher registry"
    participant Republisher as "Channel republisher"
    participant Mapper as "Object mapper"
    participant Crypto as "Encryption service"
    participant Publisher as "NATS publisher"

    Watchdog->>Registry: Resolve delivery channel
    Registry->>Republisher: Return channel strategy
    Watchdog->>Republisher: republish machineId and messageJson
    Republisher->>Mapper: Deserialize persisted JSON
    alt Scheduled delivery
        Republisher->>Crypto: Decrypt protected script values
        Crypto-->>Republisher: Revealed schedule message
    end
    Republisher->>Publisher: Publish reconstructed message
    Publisher-->>Watchdog: Return from republish attempt
```

A republisher catches exceptions at its channel boundary and logs a warning containing the machine identifier and failure message. A failed republish therefore does not escape as an uncaught exception from the strategy implementation.

## Component Responsibilities

### Delivery Republisher

`DeliveryRepublisher` is the strategy interface. Implementations expose their supported `DeliveryChannel` and accept a machine identifier plus serialized message JSON. Keeping the contract channel-neutral allows watchdog code to recover different delivery types without knowing their message classes or publishers.

Source: [DeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisher.java)

### Delivery Republisher Registry

`DeliveryRepublisherRegistry` is a Spring component that builds an `EnumMap<DeliveryChannel, DeliveryRepublisher>` from all injected strategies.

Its invariants are explicit:

- Duplicate strategies for one channel fail startup with an `IllegalStateException`.
- A lookup for an unsupported or unavailable channel fails with an `IllegalStateException`.
- Successful lookup returns the one strategy registered for the requested channel.

This makes configuration errors visible early and prevents ambiguous recovery behavior.

Source: [DeliveryRepublisherRegistry.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisherRegistry.java)

### Schedule Delivery Republisher

`ScheduleDeliveryRepublisher` handles `DeliveryChannel.SCHEDULE`.

1. Deserializes JSON into `ScriptScheduleExecutionMessage`.
2. Obtains the current tenant identifier from `TenantIdProvider`.
3. Builds an `EncryptionContext` for the `SCRIPT_ENV_VAR` secret purpose.
4. Reveals encrypted values through `EncryptionService`.
5. Publishes the resulting message through `ScriptScheduleNatsPublisher` for the target machine.

The tenant-scoped decryption step is important: scheduled script payloads can contain protected environment values, so the republisher restores the message before it re-enters the delivery path.

Source: [ScheduleDeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/ScheduleDeliveryRepublisher.java)

### Software Delivery Republisher

`SoftwareDeliveryRepublisher` handles `DeliveryChannel.SOFTWARE` and is active only when `openframe.rmm.software.enabled` is set to `true`.

1. Deserializes JSON into `ScriptMessage`.
2. Calls `SoftwareNatsPublisher.publishSoftware` with the machine identifier and message.
3. Logs a warning if deserialization or publication fails.

The conditional bean prevents software recovery behavior from being registered when the software feature is disabled.

Source: [SoftwareDeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/SoftwareDeliveryRepublisher.java)

## Channel and Error Behavior

The registry uses `DeliveryChannel` as the single dispatch key. The currently documented strategies are:

| Channel | Strategy | Activation | Output publisher |
|---|---|---|---|
| `SCHEDULE` | `ScheduleDeliveryRepublisher` | Always registered as a component | `ScriptScheduleNatsPublisher` |
| `SOFTWARE` | `SoftwareDeliveryRepublisher` | `openframe.rmm.software.enabled=true` | `SoftwareNatsPublisher` |

Malformed JSON, missing tenant context, decryption errors, and publisher failures are handled inside the applicable republisher and produce warning logs. Registry construction errors are different: duplicate channel registrations and missing lookup entries are configuration or dispatch failures and are raised as `IllegalStateException`.

## Dependencies and Integration Boundaries

Rmm Watchdog Services consumes the following abstractions from the OpenFrame OSS Library:

- Jackson `ObjectMapper` for JSON reconstruction.
- `DeliveryChannel` and RMM message models for typed dispatch.
- `TenantIdProvider`, `EncryptionService`, `EncryptionContext`, and `SCRIPT_ENV_VAR` for tenant-aware schedule payload recovery.
- `ScriptScheduleNatsPublisher` and `SoftwareNatsPublisher` for delivery publication.
- Spring component and conditional-property support for registration and feature gating.

The module is packaged in `com.openframe.oss:openframe-client-core` version `7.0.11`, which this repository consumes as part of its OpenFrame client service.

## Operational Considerations

- Confirm that every enabled delivery channel has exactly one republisher.
- Treat registry duplicate-channel errors as deployment or dependency-assembly defects.
- Enable software republishing only when the software delivery path and its publisher are available.
- Use the machine identifier in warning logs to correlate failed recovery attempts with a device.
- Preserve tenant context for scheduled deliveries because decryption depends on tenant-scoped cryptographic context.
- Investigate repeated warning logs as delivery recovery failures; the republish methods do not expose exceptions to their caller.

## Extension Guidance

A new delivery channel can be added by implementing `DeliveryRepublisher` and registering it as a Spring component. The implementation should return one `DeliveryChannel`, deserialize the channel-specific message type, publish through the matching NATS publisher, and preserve the module's warning-based failure isolation. The registry does not require a manual registration change because Spring supplies the implementation list automatically.

Before adding a republisher, verify that no existing implementation claims the same channel. Duplicate channel ownership is rejected when the registry is constructed.

## Verification Checklist

- Confirm the registry starts with one handler for every enabled delivery channel.
- Exercise duplicate-channel construction and verify the expected `IllegalStateException`.
- Verify missing-channel lookup fails explicitly rather than silently dropping a delivery.
- Test schedule payload deserialization, tenant lookup, `SCRIPT_ENV_VAR` decryption, and schedule publication.
- Test software bean activation with `openframe.rmm.software.enabled=true` and absence when the property is disabled.
- Confirm malformed JSON, decryption failures, and publisher failures generate warning logs containing the machine identifier.

## Summary

Rmm Watchdog Services is a focused channel-dispatch layer for RMM delivery recovery. `DeliveryRepublisherRegistry` provides deterministic handler selection, while the schedule and software implementations adapt recovered JSON messages to their respective NATS publishers. Schedule recovery additionally performs tenant-scoped decryption, and software recovery is feature-gated. Watchdog timing, persistence, and retry orchestration remain outside this module.
