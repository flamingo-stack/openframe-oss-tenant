# Machine Inventory Listeners

The Machine Inventory Listeners module receives machine inventory events from NATS JetStream and applies validated hostname, operating-system, and timezone updates to the local machine record. It is part of the `openframe-client-core` listener layer from the OpenFrame OSS Library and runs in this repository's `openframe-client` service.

The module contains three Spring-managed listeners:

- `MachineHostnameListener` processes machine hostname reports.
- `MachineOsInfoListener` processes operating-system version and build reports.
- `MachineTimezoneListener` processes machine timezone reports.

All three listeners derive the machine identity from the NATS subject, deserialize the payload with Jackson, delegate persistence or domain handling to a specialized service, and acknowledge successfully handled messages. Failures that may be transient are left unacknowledged so JetStream can redeliver them.

## Module Scope

Machine Inventory Listeners is a focused child of the `core-listeners` area in `openframe-client-core`. It does not itself define the inventory update services or the message model classes. Instead, it coordinates those collaborators at the messaging boundary.

| Listener | Stream | Subject Filter | Consumer | Delivery Subject | Update Service |
| --- | --- | --- | --- | --- | --- |
| `MachineHostnameListener` | `MACHINE_HOSTNAME` | `machine.*.hostname` | `machine-hostname-processor-v1` | `machine.hostname.delivery` | `MachineHostnameService` |
| `MachineOsInfoListener` | `MachineOsInfoMessage.STREAM` | `MachineOsInfoMessage.SUBJECT_FILTER` | `machine-os-info-processor-v1` | `machine.os-info.delivery` | `MachineOsInfoService` |
| `MachineTimezoneListener` | `MACHINE_TIMEZONE` | `machine.*.timezone` | `machine-timezone-processor-v1` | `machine.timezone.delivery` | `MachineTimezoneService` |

The hostname and timezone listeners expose their stream and subject values as literals. The operating-system listener obtains those values from `MachineOsInfoMessage`, keeping the listener aligned with the message contract defined by that model.

## Architecture Overview

Each listener extends `AbstractJetStreamPushListener`, which supplies the common NATS JetStream push-listener lifecycle. The concrete listener supplies stream, subject, consumer, delivery-group, and delivery-subject metadata, then implements message handling for its inventory attribute.

```mermaid
flowchart LR
    Agent["OpenFrame Client Agent"] -->|"NATS inventory event"| Nats["NATS JetStream"]
    Nats --> Host["MachineHostnameListener"]
    Nats --> OsInfo["MachineOsInfoListener"]
    Nats --> Timezone["MachineTimezoneListener"]
    Host --> HostService["MachineHostnameService"]
    OsInfo --> OsService["MachineOsInfoService"]
    Timezone --> TimeService["MachineTimezoneService"]
    HostService --> MachineState["Machine Inventory State"]
    OsService --> MachineState
    TimeService --> MachineState
```

The listeners are discovered as Spring components through `@Component`. Each constructor receives the shared NATS `Connection`, an `ObjectMapper`, the relevant update service, and `NatsTopicMachineIdExtractor`. This makes the message transport, decoding, identity extraction, and domain update responsibilities explicit dependencies rather than implementation details hidden inside the listener.

## Common Message Processing Pipeline

The three listeners follow the same broad sequence:

1. Read the NATS message body as UTF-8 text.
2. Read the message subject.
3. Extract the machine identifier from the subject using `NatsTopicMachineIdExtractor`.
4. Deserialize the body into the listener-specific message model.
5. Validate the inventory value required for the update.
6. Invoke the specialized inventory service.
7. Acknowledge the message only when it has been safely handled or intentionally discarded.

```mermaid
flowchart TD
    Receive["Receive JetStream Message"] --> Decode["Decode UTF-8 Payload"]
    Decode --> Identity["Extract Machine ID From Subject"]
    Identity --> Deserialize["Deserialize Message Model"]
    Deserialize --> Validate["Validate Required Inventory Field"]
    Validate -->|"Missing or malformed"| Discard["Warn and Acknowledge"]
    Validate -->|"Valid"| Update["Invoke Inventory Update Service"]
    Update -->|"Success"| Ack["Acknowledge Message"]
    Update -->|"Processing Failure"| Retry["Leave Message Unacknowledged"]
    Retry --> Redelivery["JetStream Redelivery"]
```

The acknowledgement policy is significant. A message with a missing required value is not useful for an inventory update, so the listeners acknowledge it after logging a warning. Processing failures are treated differently: the message remains unacknowledged, allowing the JetStream delivery mechanism to attempt redelivery.

## Machine Hostname Listener

`MachineHostnameListener` subscribes to the `MACHINE_HOSTNAME` stream with the `machine.*.hostname` subject pattern. It deserializes each payload as `MachineHostnameMessage`, extracts the hostname, and calls `MachineHostnameService.updateHostname(machineId, hostname)`.

A blank hostname is considered an invalid inventory update. The listener logs a warning containing the machine identifier and acknowledges the message without calling the update service. For a valid hostname, it logs the update, invokes the service, acknowledges the message, and emits a debug message confirming successful acknowledgement.

### Hostname Processing Flow

```mermaid
sequenceDiagram
    participant JetStream as NATS JetStream
    participant Listener as Hostname Listener
    participant Extractor as Machine ID Extractor
    participant Service as Hostname Service
    JetStream->>Listener: Deliver machine hostname message
    Listener->>Extractor: Extract ID from subject
    Extractor-->>Listener: Machine ID
    Listener->>Listener: Deserialize hostname payload
    alt Hostname is blank
        Listener-->>JetStream: Acknowledge without update
    else Hostname is present
        Listener->>Service: Update hostname
        Service-->>Listener: Return
        Listener-->>JetStream: Acknowledge message
    end
```

Source: [MachineHostnameListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineHostnameListener.java) in the OpenFrame OSS Library.

## Machine Operating-System Information Listener

`MachineOsInfoListener` subscribes using the stream and subject filter exposed by `MachineOsInfoMessage`. Its payload contains an operating-system version and may contain an operating-system build. The listener calls `MachineOsInfoService.updateOsInfo(machineId, osVersion, osBuild)` after validation.

This listener has an explicit malformed-message path. Jackson deserialization failures and invalid subject-derived arguments are logged as malformed input and acknowledged, preventing permanently invalid data from being redelivered indefinitely. A successfully decoded message with a blank operating-system version follows the same discard-and-acknowledge policy as the other inventory listeners.

If the update service throws an exception, the listener logs the failure and does not acknowledge the message. This preserves the opportunity for redelivery. Unlike the malformed-input path, the service-failure path does not intentionally discard the event.

### Operating-System Information Processing Flow

```mermaid
flowchart TD
    OsMessage["OS Info Message"] --> OsDecode["Decode With Jackson"]
    OsDecode -->|"Jackson or subject error"| OsMalformed["Log Malformed Input"]
    OsMalformed --> OsMalformedAck["Acknowledge and Drop"]
    OsDecode -->|"Decoded"| OsVersion["Read OS Version"]
    OsVersion -->|"Blank"| OsInvalid["Warn About Missing Version"]
    OsInvalid --> OsInvalidAck["Acknowledge Without Update"]
    OsVersion -->|"Present"| OsUpdate["Update Version and Build"]
    OsUpdate -->|"Success"| OsAck["Acknowledge"]
    OsUpdate -->|"Exception"| OsRetry["Leave Unacknowledged"]
```

Source: [MachineOsInfoListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineOsInfoListener.java) in the OpenFrame OSS Library.

## Machine Timezone Listener

`MachineTimezoneListener` subscribes to the `MACHINE_TIMEZONE` stream with the `machine.*.timezone` subject pattern. It deserializes each payload as `MachineTimezoneMessage`, validates the timezone field, and invokes `MachineTimezoneService.updateTimezone(machineId, timezone)`.

A blank timezone is logged and acknowledged without an update. A valid timezone is passed to the service and acknowledged after the service returns successfully. Any exception during subject extraction, deserialization, validation, or service execution is logged while the message remains unacknowledged for JetStream redelivery.

### Timezone Processing Flow

```mermaid
sequenceDiagram
    participant JetStream as NATS JetStream
    participant Listener as Timezone Listener
    participant Extractor as Machine ID Extractor
    participant Service as Timezone Service
    JetStream->>Listener: Deliver machine timezone message
    Listener->>Extractor: Extract ID from subject
    Extractor-->>Listener: Machine ID
    Listener->>Listener: Deserialize timezone payload
    alt Timezone is blank
        Listener-->>JetStream: Acknowledge without update
    else Timezone is present
        Listener->>Service: Update timezone
        Service-->>Listener: Return
        Listener-->>JetStream: Acknowledge message
    end
```

Source: [MachineTimezoneListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineTimezoneListener.java) in the OpenFrame OSS Library.

## Dependency Responsibilities

| Dependency | Responsibility In This Module |
| --- | --- |
| `AbstractJetStreamPushListener` | Provides the base listener integration with NATS JetStream push delivery. |
| NATS `Connection` | Supplies the connection used by the base listener. |
| `ObjectMapper` | Converts UTF-8 message payloads into inventory message models. |
| `NatsTopicMachineIdExtractor` | Derives the machine identifier from the incoming subject. |
| `MachineHostnameMessage` | Defines the hostname message payload contract. |
| `MachineOsInfoMessage` | Defines the operating-system payload contract and exposes stream and subject metadata. |
| `MachineTimezoneMessage` | Defines the timezone message payload contract. |
| `MachineHostnameService` | Applies hostname changes. |
| `MachineOsInfoService` | Applies operating-system version and build changes. |
| `MachineTimezoneService` | Applies timezone changes. |

The listener classes are supplied by the `com.openframe.oss:openframe-client-core` artifact from the OpenFrame OSS Library. This repository consumes that library at version `7.0.11`; the source links above identify the reviewed listener implementations and their upstream ownership.

## Reliability and Error Handling

The acknowledgement behavior separates invalid input from recoverable processing failures:

- **Valid update:** The service call completes, then the message is acknowledged.
- **Missing required field:** The event is logged as incomplete and acknowledged without changing inventory state.
- **Malformed operating-system event:** The event is logged as malformed and acknowledged because retrying cannot repair invalid serialization or subject input.
- **Unexpected hostname or timezone failure:** The exception is logged and the message remains unacknowledged.
- **Unexpected operating-system service failure:** The exception is logged and the message remains unacknowledged.

This policy prevents bad payloads from creating an endless redelivery loop while retaining failed service operations for retry. Operational monitoring should therefore distinguish acknowledged invalid events from unacknowledged events awaiting redelivery.

## Operational Characteristics

The listener metadata defines independent JetStream processing identities for each inventory stream:

- Consumer names are versioned with a `-v1` suffix.
- Delivery groups separate hostname, operating-system, and timezone processing.
- Delivery subjects identify the inventory category being processed.
- Subject patterns include the machine identifier as a wildcard segment, which is consumed by `NatsTopicMachineIdExtractor`.

The classes log the machine identifier and the relevant inventory value during normal processing. Error logs include the payload for troubleshooting. Because payloads may contain machine information, log access should be handled according to the deployment's operational and privacy requirements.

## Extension Guidelines

When adding another machine inventory listener, preserve the established boundary responsibilities:

1. Extend the shared JetStream push-listener base class.
2. Define a dedicated stream, subject filter, consumer name, delivery group, and delivery subject.
3. Inject the shared NATS connection, object mapper, machine ID extractor, and a focused update service.
4. Decode the payload using a dedicated message model.
5. Validate the required inventory field before invoking the service.
6. Acknowledge intentionally discarded malformed or incomplete events.
7. Leave unexpected processing failures unacknowledged when redelivery may succeed.
8. Keep persistence and domain rules in the specialized service rather than in the listener.

This keeps Machine Inventory Listeners consistent with the other listener categories in `openframe-client-core` while limiting each class to transport coordination and input validation.
