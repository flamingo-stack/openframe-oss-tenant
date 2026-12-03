# Services Os Updates Report Publisher

The Services Os Updates Report Publisher module serializes and delivers a machine's operating-system update report to the OpenFrame messaging layer. It is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client, rather than in the tenant repository itself.

The publisher has three responsibilities:

- Resolve the client machine identifier.
- Build the machine-scoped `os-updates` subject.
- Enforce the available NATS payload budget before publishing an acknowledged message.

When a complete update list cannot fit within that budget, the module preserves the report metadata and replaces only the list with an explicit `TooLarge` confidence state.

## Module Scope And Ownership

The implementation is supplied by OpenFrame OSS Library version `7.0.11` through the `openframe_agent_lib` client artifact. The source file is [report_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report_publisher.rs).

The tenant repository runs this library code as part of its OpenFrame client workloads. The module does not expose an HTTP endpoint, persist an update report locally, or perform the Windows inventory scan itself. Inventory collection, report construction, scheduling, and message delivery are separate responsibilities that converge at this publisher.

## Architecture Overview

```mermaid
flowchart LR
    Inventory["Windows Inventory"] --> Gate["Manageability Gate"]
    Gate --> Report["OS Updates Report Builder"]
    Report --> RunManager["OS Updates Report Run Manager"]
    RunManager --> Publisher["Services Os Updates Report Publisher"]
    Config["Agent Configuration Service"] --> Publisher
    Nats["NATS Message Publisher"] --> Publisher
    Publisher --> Subject["machine.{machine_id}.os-updates"]
    Subject --> JetStream["NATS JetStream"]
```

The normal runtime path is:

1. The platform OS-updates reader collects Windows system, update, reboot, management, security, and scan facts.
2. The manageability gate determines whether update state can be meaningfully reported.
3. The report builder converts the inventory and manageability result into a `MachineOsUpdatesMessage`.
4. The report run manager invokes the publisher on its scheduled run.
5. The publisher resolves the machine identifier, checks the NATS payload limit, serializes the message, and publishes it with JetStream acknowledgement.

## Core Components

### Os Updates Report Publisher

`OsUpdatesReportPublisher` is a cloneable service object containing two collaborators:

- `NatsMessagePublisher`, which provides the server payload limit and acknowledged JetStream publishing.
- `AgentConfigurationService`, which provides the persisted machine identifier.

The constructor `new(nats_publisher, config_service)` stores these collaborators without performing I/O. This makes the publisher suitable for reuse by the report run manager and keeps configuration and transport concerns injectable.

### Publish Operation

`publish(message)` is asynchronous and returns an `anyhow::Result<()>`. Its processing stages are:

1. Call `get_machine_id()` on the configuration service.
2. Format the subject as `machine.<machine_id>.os-updates`.
3. Query the NATS server's maximum payload through `max_payload()`.
4. Convert the maximum payload into a usable application limit with `payload_limit()`.
5. Serialize the complete message to JSON.
6. If the serialized bytes exceed the limit, remove the update items and mark the list confidence as `TooLarge`.
7. Serialize the reduced message again.
8. Publish the bytes through `publish_acked()`.
9. Log the payload size, manageability, patch state, and scan state.

A failure to read the machine identifier, serialize either representation, obtain a usable NATS client, publish to JetStream, or receive the JetStream acknowledgement is returned to the caller.

## Message Contract

The publisher accepts `MachineOsUpdatesMessage`. The message contains report identity and operating-system context before its optional update state:

| Field | Purpose |
| --- | --- |
| `reported_at` | UTC time at which the inventory was read. |
| `platform` | Operating-system platform represented by the report. |
| `architecture` | Detected native architecture, when available. |
| `os_version` | Operating-system version, when available. |
| `os_build` | Operating-system build identifier, when available. |
| `os_product_name` | Product or edition name, when available. |
| `os_update_authorization` | Whether update authorization is required. |
| `manageability` | Whether the device can be managed for OS updates, including reasons when it cannot. |
| `state` | Optional update state containing scan, patch, reboot, installation, Windows, and update-list information. |

The update state includes an `UpdateSet` with a confidence value and an optional collection of update items. The confidence values are `Confirmed`, `Unconfirmed`, `Unreadable`, and `TooLarge`.

### Oversized Payload Behavior

The publisher applies a payload headroom policy rather than using the raw NATS maximum. `payload_limit(max_payload)` uses the server-reported maximum when available, falls back to a configured NATS default otherwise, and subtracts reserved headroom with saturating arithmetic.

If the complete JSON representation exceeds that limit, the publisher performs a lossy reduction limited to the update list:

- `state` remains present when it was present in the original message.
- `state.updates.confidence` becomes `TooLarge`.
- `state.updates.items` becomes `None`.
- Other report metadata and update-state fields remain unchanged.

This behavior distinguishes an oversized report from an unreadable or unconfirmed update inventory. It also ensures that a large update list does not prevent machine identity, manageability, scan, patch, reboot, and operating-system metadata from reaching the server.

```mermaid
flowchart TD
    Start["Receive Machine OS Updates Message"] --> Machine["Resolve Machine ID"]
    Machine --> Limit["Read NATS Maximum Payload"]
    Limit --> Budget["Calculate Payload Budget"]
    Budget --> Encode["Serialize Complete Message"]
    Encode --> Fits{"Fits Within Budget?"}
    Fits -->|"Yes"| Publish["Publish With JetStream Ack"]
    Fits -->|"No"| Trim["Set Update List To TooLarge And Remove Items"]
    Trim --> Reencode["Serialize Reduced Message"]
    Reencode --> Publish
    Publish --> Log["Log Report Summary"]
```

## Data And Dependency Flow

The module is intentionally a boundary component. It does not calculate update applicability or manage updates. Those concerns are upstream:

- The Windows inventory reader gathers raw facts such as applicable updates, scan dates, update history, reboot signals, policy values, service state, BitLocker state, and write-filter state.
- The manageability gate evaluates those facts and returns either `Manageable` or `NotManageable` with reasons.
- The report builder maps the inventory into `MachineOsUpdatesMessage`. For a manageable Windows system it adds the detailed update state; otherwise, the report can carry the machine and manageability context without detailed state.
- The report run manager starts the recurring OS-updates read and passes the resulting report to this publisher.

```mermaid
sequenceDiagram
    participant Run as Report Run Manager
    participant Read as OS Updates Reader
    participant Build as Report Builder
    participant Pub as Report Publisher
    participant Config as Agent Configuration
    participant Nats as NATS Publisher
    participant JS as JetStream
    Run->>Read: Read inventory
    Read-->>Run: Windows inventory
    Run->>Build: Build report
    Build-->>Run: Machine OS updates message
    Run->>Pub: Publish report
    Pub->>Config: Get machine ID
    Config-->>Pub: Machine ID
    Pub->>Nats: Get maximum payload
    Nats-->>Pub: Optional server limit
    Pub->>Nats: Publish acknowledged bytes
    Nats->>JS: Publish subject and payload
    JS-->>Nats: Acknowledgement
    Nats-->>Pub: Success
```

## Subject Naming

The subject is not a global `os-updates` channel. It is scoped to the configured machine:

```text
machine.<machine_id>.os-updates
```

The fixed suffix is `os-updates`. The machine identifier is read at publish time, so the subject follows the current persisted client identity rather than a value cached in the publisher constructor.

Consumers should treat the subject as a machine-level report stream and use the JSON message body as the source of operating-system and update state. The publisher itself does not define subscription behavior or downstream persistence.

## Delivery Semantics

The publisher uses the acknowledged publishing path. The NATS publisher obtains a current client, creates a JetStream context, publishes the bytes, and waits for the JetStream acknowledgement. Consequently, a successful return from `publish` means that the transport accepted the message and returned an acknowledgement, not merely that bytes were handed to an in-process buffer.

The operation is not described as an exactly-once application-level protocol. The publisher does not add a report identifier, deduplicate messages, or retry inside `publish`. Retry and scheduling behavior belong to the surrounding run-management and service layers.

## Error And Degradation Behavior

The method fails rather than silently dropping a report when a required operation returns an error. Important failure points include:

- Missing or unreadable machine configuration.
- JSON serialization failure.
- Failure to obtain a NATS client or server payload information.
- JetStream publish failure.
- Missing JetStream acknowledgement.

An unavailable maximum payload does not by itself fail the operation. The payload helper can use its fallback budget when the NATS publisher cannot return a server limit. An oversized report also does not fail immediately: the publisher first attempts the reduced representation with the update items removed.

The implementation logs a warning when reduction is required. After successful delivery it logs the final byte count and selected state summaries, including manageability, patch state, and scan state.

## Operational Considerations

### Payload Sizing

Update inventories can contain many update items and may exceed the broker's payload limit. The `TooLarge` state is an expected degradation path, not an indication that inventory collection failed. Operators investigating incomplete lists should compare the final logged byte count with the configured NATS payload capacity and inspect the report's update-list confidence.

### Machine Identity

Because the subject includes the machine identifier, configuration integrity directly affects routing. Registration and configuration services are responsible for establishing and persisting that identifier. This publisher only reads it and does not create or repair it.

### Manageability Interpretation

A `NotManageable` result is produced by upstream platform logic. It can reflect unsupported operating-system editions or versions, policy management, MDM, Configuration Manager, disabled update services, BitLocker pre-boot requirements, write filters, or unreadable facts. The publisher forwards that result and does not override it.

### Observability

The successful log entry exposes the subject, final payload size, manageability, patch state, and scan state. The warning entry exposes the original serialized size and the effective limit when update items are removed. These fields provide enough context to distinguish transport sizing problems from inventory or manageability problems without logging the complete report payload.

## Testing And Extension Guidance

The source file declares a colocated test module in `report_publisher_tests.rs`. Tests for this module should focus on observable boundary behavior:

- Subject construction from the configured machine identifier.
- Successful acknowledged publication.
- Use of the payload fallback and headroom calculation.
- Reduction of an oversized update list to `TooLarge` with no items.
- Preservation of unrelated report and update-state fields during reduction.
- Propagation of configuration, serialization, publish, and acknowledgement errors.

When extending the message schema, preserve the size-reduction contract. New essential summary fields should remain available after reduction, while potentially unbounded collections should be evaluated for their impact on the payload budget. Changes to subject naming are compatibility-sensitive because downstream consumers subscribe to the machine-scoped subject.

## Summary

Services Os Updates Report Publisher is the delivery boundary for operating-system update reports in the OpenFrame client. It combines the current machine identity with a stable report subject, protects NATS delivery from oversized update lists, and requires a JetStream acknowledgement before reporting success. Inventory collection, manageability analysis, report construction, scheduling, and downstream consumption remain separate concerns, allowing this module to stay focused on safe serialization and reliable message publication.
