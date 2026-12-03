# Rmm Watchdog Services

## Purpose

The Rmm Watchdog Services module provides the delivery-recovery boundary for the OpenFrame client. It selects a republisher for a delivery channel and re-emits serialized RMM delivery messages to the appropriate NATS publisher when a delivery must be retried or recovered.

The module is implemented by the `openframe-client-core` artifact in the OpenFrame OSS Library and runs inside this repository's `openframe/services/openframe-client` service. The consumed library version is `7.0.11`. The source files are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Architectural Role

Rmm Watchdog Services sits between watchdog or delivery-recovery orchestration and channel-specific NATS publishers. The registry hides the concrete implementation from callers: callers provide a `DeliveryChannel`, obtain a `DeliveryRepublisher`, and pass the target machine identifier together with the serialized message.

```mermaid
flowchart LR
    Watchdog["Delivery recovery caller"] --> Registry["DeliveryRepublisherRegistry"]
    Registry --> Schedule["ScheduleDeliveryRepublisher"]
    Registry --> Software["SoftwareDeliveryRepublisher"]
    Schedule --> ParseSchedule["Deserialize schedule message"]
    ParseSchedule --> Decrypt["Decrypt script environment values"]
    Decrypt --> ScheduleNats["ScriptScheduleNatsPublisher"]
    Software --> ParseSoftware["Deserialize software message"]
    ParseSoftware --> SoftwareNats["SoftwareNatsPublisher"]
    ScheduleNats --> Machine["Machine-specific NATS delivery"]
    SoftwareNats --> Machine
```

## Components

### Delivery Republisher

`DeliveryRepublisher` is the channel-specific contract. Each implementation identifies its supported `DeliveryChannel` through `channel()` and republishes a serialized message for a machine through `republish(String machineId, String messageJson)`.

This interface keeps channel selection separate from message parsing, decryption, and publishing. Its source is [DeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisher.java).

### Delivery Republisher Registry

`DeliveryRepublisherRegistry` is a Spring component that receives all available `DeliveryRepublisher` implementations and indexes them by `DeliveryChannel`.

Its construction-time guarantees are:

- A republisher is registered under the channel returned by `channel()`.
- Duplicate implementations for the same channel cause an `IllegalStateException` during construction.
- A lookup for an unregistered channel causes an `IllegalStateException` rather than returning `null`.

These checks make missing or ambiguous channel wiring fail explicitly. The registry source is [DeliveryRepublisherRegistry.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/DeliveryRepublisherRegistry.java).

### Schedule Delivery Republisher

`ScheduleDeliveryRepublisher` handles `DeliveryChannel.SCHEDULE` deliveries.

Its processing sequence is:

1. Deserialize the JSON payload as `ScriptScheduleExecutionMessage`.
2. Obtain the current tenant identifier from `TenantIdProvider`.
3. Create an `EncryptionContext` for that tenant and the `SCRIPT_ENV_VAR` secret purpose.
4. Reveal encrypted values by decrypting them through `EncryptionService`.
5. Publish the revealed message through `ScriptScheduleNatsPublisher` for the target machine.

The implementation catches processing and publishing failures and logs a warning containing the machine identifier and exception message. It does not rethrow the exception from `republish`, so a failed recovery attempt is isolated from the caller. The source is [ScheduleDeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/ScheduleDeliveryRepublisher.java).

```mermaid
sequenceDiagram
    participant Caller as "Watchdog caller"
    participant Registry as "Republisher registry"
    participant Republisher as "Schedule republisher"
    participant Mapper as "Object mapper"
    participant Tenant as "Tenant ID provider"
    participant Crypto as "Encryption service"
    participant Publisher as "Schedule NATS publisher"

    Caller->>Registry: Get SCHEDULE republisher
    Registry-->>Caller: Return schedule republisher
    Caller->>Republisher: Republish machine ID and JSON
    Republisher->>Mapper: Deserialize schedule message
    Republisher->>Tenant: Get tenant ID
    Tenant-->>Republisher: Return tenant ID
    Republisher->>Crypto: Decrypt script environment values
    Crypto-->>Republisher: Return revealed message
    Republisher->>Publisher: Publish for machine
    Publisher-->>Republisher: Complete publish attempt
```

### Software Delivery Republisher

`SoftwareDeliveryRepublisher` handles `DeliveryChannel.SOFTWARE` deliveries. It is registered only when the `openframe.rmm.software.enabled` property is `true`.

Its processing sequence is:

1. Deserialize the JSON payload as `ScriptMessage`.
2. Publish the message for the target machine through `SoftwareNatsPublisher.publishSoftware`.
3. Log a warning if deserialization or publication fails.

Like the schedule implementation, it catches exceptions at the republishing boundary and does not propagate them to the caller. The conditional registration means software channel lookup is expected to fail when software RMM support is disabled, which exposes configuration and call-path mismatches through the registry's explicit missing-channel exception. The source is [SoftwareDeliveryRepublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/watchdog/SoftwareDeliveryRepublisher.java).

## Message Flow

```mermaid
flowchart TD
    Start["Serialized delivery arrives"] --> Select["Select delivery channel"]
    Select --> Lookup["Registry lookup"]
    Lookup --> ChannelCheck{"Registered channel?"}
    ChannelCheck -->|"No"| LookupFailure["Fail with missing republisher error"]
    ChannelCheck -->|"Yes"| Republish["Invoke republish"]
    Republish --> TypeCheck{"Schedule or software?"}
    TypeCheck -->|"Schedule"| ScheduleParse["Parse ScriptScheduleExecutionMessage"]
    ScheduleParse --> ScheduleDecrypt["Decrypt tenant script environment values"]
    ScheduleDecrypt --> SchedulePublish["Publish through schedule NATS publisher"]
    TypeCheck -->|"Software"| SoftwareParse["Parse ScriptMessage"]
    SoftwareParse --> SoftwarePublish["Publish through software NATS publisher"]
    SchedulePublish --> Complete["Recovery attempt completes"]
    SoftwarePublish --> Complete
    ScheduleParse -->|"Exception"| Warn["Log warning"]
    ScheduleDecrypt -->|"Exception"| Warn
    SchedulePublish -->|"Exception"| Warn
    SoftwareParse -->|"Exception"| Warn
    SoftwarePublish -->|"Exception"| Warn
```

## Configuration and Runtime Boundaries

The module itself defines no new configuration properties. Its only explicit feature switch is the conditional registration of `SoftwareDeliveryRepublisher` through `openframe.rmm.software.enabled=true`.

The schedule path always declares its channel implementation and depends on tenant-aware cryptographic services because scheduled script messages can contain encrypted environment values. The software path is optional and is present only when software RMM support is enabled.

The module relies on the following injected runtime collaborators:

| Component | Used by | Responsibility |
|---|---|---|
| `ObjectMapper` | Schedule and software republishers | Convert serialized JSON into channel-specific message models |
| `ScriptScheduleNatsPublisher` | Schedule republisher | Publish schedule execution messages for a machine |
| `SoftwareNatsPublisher` | Software republisher | Publish software delivery messages for a machine |
| `EncryptionService` | Schedule republisher | Decrypt script environment values |
| `TenantIdProvider` | Schedule republisher | Supply the tenant used to build the encryption context |

## Failure Handling

Failure behavior is intentionally split between wiring errors and delivery-processing errors:

- **Wiring errors:** Duplicate channels and missing channels throw `IllegalStateException` in the registry. These indicate invalid application composition or an unsupported channel configuration.
- **Processing errors:** JSON parsing, decryption, and NATS publication failures are caught by the concrete republisher and written as warnings with the target machine identifier.
- **Optional software support:** When software support is disabled, the software republisher is not registered. A request for the software channel therefore reaches the registry's missing-republisher failure path.

Because processing exceptions are logged rather than rethrown, callers should use the surrounding watchdog or delivery state mechanisms to determine whether a republish ultimately succeeded. This module does not itself persist retry state, impose backoff, or report delivery outcomes.

## Extension Guidance

To add another delivery channel:

1. Implement `DeliveryRepublisher`.
2. Return a unique `DeliveryChannel` from `channel()`.
3. Parse the channel's expected payload in `republish`.
4. Publish it through the appropriate channel publisher.
5. Apply a Spring condition if the channel is feature-gated.
6. Ensure the channel's callers and configuration enable the implementation before requesting it from `DeliveryRepublisherRegistry`.

The registry automatically discovers Spring-managed implementations, but it deliberately rejects duplicate channel ownership. A new implementation should therefore not reuse an existing channel unless the existing implementation is removed or the channel model changes.

## Source and Ownership

All four core components documented here are supplied by the OpenFrame OSS Library's `openframe-client-core` artifact and assembled into the tenant service's OpenFrame client. Refer to the linked source files for implementation-level details and to the service's existing runtime configuration for deployment-specific publisher and NATS settings.
