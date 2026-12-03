# Os Updates Report Publisher

The Os Updates Report Publisher module publishes a machine's operating-system update inventory to the OpenFrame messaging fabric. It is a small outbound adapter in the Rust OpenFrame client: it obtains the machine identity, derives a machine-scoped NATS subject, serializes the report as JSON, protects the transport from oversized payloads, and waits for acknowledged publication.

The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client. Source: [report_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_publisher.rs).

## Purpose and Scope

The Os Updates Report Publisher is responsible for delivery, not for discovering or interpreting operating-system updates. Its responsibilities are:

- Resolve the current machine identifier through `AgentConfigurationService`.
- Address the report to the machine-specific `os-updates` subject.
- Serialize `MachineOsUpdatesMessage` to JSON.
- Compare the serialized size with the NATS publisher's effective payload limit.
- Remove update items while preserving an explicit `TooLarge` confidence state when the complete report cannot fit.
- Publish the final bytes with acknowledgement through `NatsMessagePublisher`.
- Return serialization, configuration, or transport failures to the caller.

The module does not retry independently, schedule collection, read the operating system, or mutate the source inventory beyond the in-memory fallback applied to an oversized message.

## Position in the Client

The publisher sits between OS-update reporting services and the shared NATS message publisher. A caller supplies a complete `MachineOsUpdatesMessage`; the publisher adds the machine-scoped routing context and performs the final transport-size check.

```mermaid
flowchart LR
    Collector["OS update collector"] -->|"MachineOsUpdatesMessage"| Publisher["Os Updates Report Publisher"]
    Publisher -->|"get_machine_id()"| Config["Agent Configuration Service"]
    Publisher -->|"max_payload() and publish_acked()"| Nats["NATS Message Publisher"]
    Nats -->|"machine ID and os-updates subject"| Broker["NATS broker"]
    Broker --> Consumer["OS update consumers"]
```

The implementation belongs to the OpenFrame OSS Library client code, while this repository consumes the resulting client artifact at runtime. The repository's ecosystem facts identify the upstream OpenFrame OSS Library dependency as version `7.0.11`; the source link above identifies the reviewed implementation revision.

## Core Components

### `OsUpdatesReportPublisher`

`OsUpdatesReportPublisher` is a cloneable service object containing two collaborators:

- `nats_publisher: NatsMessagePublisher`, which exposes the maximum payload size and acknowledged publication.
- `config_service: AgentConfigurationService`, which supplies the persisted machine identifier.

The publisher is deliberately orchestration-focused. It does not own NATS connection management or configuration persistence.

### `new`

`new(nats_publisher, config_service) -> OsUpdatesReportPublisher` stores the two required collaborators. Construction does not perform I/O, resolve the machine ID, or contact NATS.

### `publish`

`publish(&self, message: MachineOsUpdatesMessage) -> Result<()>` performs the complete delivery operation:

1. Read the machine ID from the configuration service.
2. Build the subject `machine.<machine_id>.os-updates`.
3. Ask the NATS publisher for its maximum payload and convert it to the effective result-store payload limit with `payload_limit`.
4. Serialize the report to JSON.
5. If the serialized bytes exceed the limit, replace the update list with an empty list representation and mark its confidence as `ListConfidence::TooLarge`.
6. Publish the resulting bytes with `publish_acked`.
7. Log the final size and selected report state after acknowledgement.

The method propagates errors with `anyhow::Result`. A successful return means that the acknowledged publish operation completed, not merely that serialization succeeded.

## Message and Routing Model

The publisher uses the following message-side types from the sibling OS updates message module:

- `MachineOsUpdatesMessage`: the complete report envelope.
- `UpdateSet`: the update-list portion of the report.
- `ListConfidence`: metadata describing the reliability or availability of the list, including the `TooLarge` fallback state.

The subject is assembled from a fixed suffix and the persisted machine ID:

```text
machine.<machine_id>.os-updates
```

The fixed suffix is the internal constant `os-updates`. Because the machine ID is part of the subject, consumers can subscribe to an individual machine's reports without relying on a machine identifier embedded only in the payload.

## Payload-Budget Handling

NATS payload limits are enforced after JSON serialization because the transport carries bytes, not the Rust object. The effective limit is obtained from the NATS publisher and normalized through the shared `payload_limit` helper.

When the first serialization is too large, the publisher does not discard the whole report and does not truncate JSON bytes. Instead, it changes only the update set:

- `state.updates.confidence` becomes `ListConfidence::TooLarge`.
- `state.updates.items` becomes `None`.
- Other report fields remain available.
- The reduced message is serialized again before publication.

If the message has no state, there is no update set to replace. In that case, the implementation reserializes the message unchanged and attempts publication. This preserves the available report envelope while allowing the transport layer to determine whether the reduced form can be delivered.

```mermaid
flowchart TD
    Start["Receive MachineOsUpdatesMessage"] --> Identity["Read machine ID"]
    Identity --> Subject["Build machine-scoped subject"]
    Subject --> Limit["Read effective payload limit"]
    Limit --> Encode["Serialize report as JSON"]
    Encode --> SizeCheck{"Payload within limit?"}
    SizeCheck -->|"Yes"| Publish["Publish with acknowledgement"]
    SizeCheck -->|"No"| HasState{"Report has state?"}
    HasState -->|"Yes"| Degrade["Set update confidence to TooLarge and remove items"]
    HasState -->|"No"| Reencode["Re-encode unchanged envelope"]
    Degrade --> Reencode
    Reencode --> Publish
    Publish --> Finish["Log result and return success"]
```

The fallback is an explicit data-quality signal. Consumers can distinguish “the update list was not available because it was too large” from an empty list that was genuinely reported by the collector.

## End-to-End Interaction

```mermaid
sequenceDiagram
    participant Caller as OS update reporting caller
    participant Publisher as Os Updates Report Publisher
    participant Config as Agent Configuration Service
    participant Nats as NATS Message Publisher
    participant Broker as NATS broker
    Caller->>Publisher: publish(report)
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine ID or error
    Publisher->>Nats: max_payload()
    Nats-->>Publisher: maximum payload
    Publisher->>Publisher: Serialize and check byte length
    alt Report fits within limit
        Publisher->>Nats: publish_acked(subject, bytes)
    else Report is too large
        Publisher->>Publisher: Remove update items and mark TooLarge
        Publisher->>Nats: publish_acked(subject, reduced bytes)
    end
    Nats->>Broker: Publish and await acknowledgement
    Broker-->>Nats: Acknowledgement
    Nats-->>Publisher: Success or error
    Publisher-->>Caller: Result
```

## Failure and Observability Behavior

Failures can occur at three main boundaries:

| Boundary | Possible failure | Result |
| --- | --- | --- |
| Configuration | Machine ID cannot be read | The method returns an error and does not publish. |
| Serialization | The message cannot be encoded as JSON | The method returns an error. |
| Messaging | Payload-size handling or acknowledged publication fails | The method returns the transport or helper error. |

On successful publication, the module emits an informational log containing:

- The final serialized byte count.
- The resolved subject.
- The report's manageability value.
- The patch state, when a state is present.
- The scan state, when a state is present.

When the original payload is too large, it emits a warning with the original byte count and effective limit before applying the fallback. The warning makes payload degradation visible without logging the report contents.

## Lifecycle and Ownership

`OsUpdatesReportPublisher` is constructed with already-initialized services and can be cloned for use by asynchronous client tasks. Its `publish` method borrows the publisher, so repeated reports can use the same configuration and NATS collaborators. The method takes ownership of the message value because it may update the report in memory before serialization.

The module does not own a background loop. Periodic execution belongs to the OS updates report run manager or another caller. This separation keeps scheduling, collection, transformation, and delivery independently testable.

## Operational Considerations

- **Subject stability:** Consumers must use the `machine.<machine_id>.os-updates` naming convention.
- **Machine identity:** A missing or unreadable machine ID prevents publication rather than producing an ambiguous shared subject.
- **Large inventories:** Reports with many update items may be published without item details and will carry `TooLarge` confidence.
- **Acknowledgements:** Callers should treat a returned error as unsuccessful delivery and apply any higher-level retry or outbox policy provided by the client.
- **Logging:** Logs expose routing and summary state, but the implementation does not log the serialized report body.

## Testing Boundary

The source file declares a colocated test module at `report_publisher_tests.rs`. The public behavior that should be covered includes subject construction, normal acknowledged publication, payload-limit fallback, preservation of non-list report state, and propagation of configuration, serialization, and NATS errors.

## Summary

Os Updates Report Publisher is the delivery boundary for operating-system update reports in the OpenFrame client. It combines machine identity with a stable NATS subject, enforces the byte budget before transport, communicates oversized-list degradation explicitly through `ListConfidence::TooLarge`, and publishes only through the acknowledged NATS path. Collection and scheduling remain outside the module, allowing this component to focus on safe, observable report delivery.
