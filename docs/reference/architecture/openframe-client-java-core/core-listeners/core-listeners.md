# Core Listeners

## Overview

The Core Listeners module is the event-ingestion boundary for the OpenFrame client service. It consumes machine, user, tool, and delivery events, converts serialized payloads into typed messages, extracts the identity carried by the NATS subject, and delegates state changes to application services.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library and runs in this repository's `openframe-client` service. The repository consumes the OpenFrame OSS Library at version `7.0.11`; the component source links below identify the inspected library revision.

The listeners deliberately keep transport handling separate from business processing. They are responsible for subscription setup, deserialization, validation, acknowledgement, retry behavior, and logging. Services such as `MachineStatusService`, `InstalledAgentService`, and `ToolConnectionService` own the resulting state changes.

## Responsibilities

- Subscribe to NATS Core or JetStream subjects.
- Extract machine or user identifiers from subject tokens.
- Deserialize JSON payloads with Jackson.
- Validate required fields before updating state.
- Delegate accepted events to client-domain services.
- Acknowledge successfully handled or permanently invalid JetStream messages.
- Leave transiently failed messages unacknowledged so JetStream can redeliver them.
- Drain the heartbeat dispatcher during application shutdown.
- React to Spring delivery events that complete tool uninstall operations.

## Architecture Overview

```mermaid
flowchart LR
    Agent["OpenFrame Agent"] -->|"NATS subject and JSON payload"| Transport["NATS Core or JetStream"]
    Transport --> Connection["Connection Listener"]
    Transport --> Heartbeat["Heartbeat Listener"]
    Transport --> JetStream["JetStream Push Listeners"]
    JetStream --> Identity["Subject Identity Extraction"]
    Connection --> Status["Machine Status Service"]
    Heartbeat --> Status
    Identity --> AgentState["Agent, Hostname, OS, Timezone, and Tool Services"]
    EventBus["Spring Delivery Event"] --> Uninstall["Tool Uninstall Listener"]
    Uninstall --> Reconcile["Tool OS Support Reconciler"]
    AgentState --> Persistence["Client State Persistence"]
    Status --> Persistence
```

## Listener Categories

### Connection State

`ClientConnectionListener` exposes two Spring Cloud Stream-style consumers. The machine-connected consumer and machine-disconnected consumer deserialize `ClientConnectionEvent`, read the machine name and event timestamp, and call `MachineStatusService.updateToOnline` or `updateToOffline` respectively.

These consumers convert any processing failure into `NatsException` after logging it. The source contains a TODO for a heartbeat fallback when NATS is unavailable, so connection events should not be considered the only source of machine liveness.

[View Client Connection Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ClientConnectionListener.java)

### Heartbeats

`MachineHeartbeatListener` uses a NATS dispatcher rather than JetStream. When the application is ready, it subscribes to `machine.*.heartbeat`. For each message it extracts the machine identifier from the subject, creates a server-side `Instant`, and calls `MachineStatusService.processHeartbeat`.

Heartbeat failures are logged without throwing from the NATS callback. On shutdown, the listener drains the dispatcher for up to five seconds, allowing in-flight callbacks to finish before the service exits.

[View Machine Heartbeat Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineHeartbeatListener.java)

### Machine Facts

The machine-fact listeners extend `AbstractJetStreamPushListener`. Each listener supplies a stream, subject filter, durable consumer name, delivery group, and delivery subject. The shared base class provides the JetStream push-listener lifecycle and retry-related behavior.

- `MachineHostnameListener` consumes `machine.*.hostname` from `MACHINE_HOSTNAME`, rejects blank hostnames by acknowledging without an update, and delegates valid values to `MachineHostnameService.updateHostname`.
- `MachineOsInfoListener` consumes the constants exposed by `MachineOsInfoMessage`. Malformed payloads and invalid subjects are treated as permanently bad and acknowledged. Blank OS versions are also acknowledged without an update. Valid messages call `MachineOsInfoService.updateOsInfo`.
- `MachineTimezoneListener` consumes `machine.*.timezone` from `MACHINE_TIMEZONE`, acknowledges blank timezones without an update, and delegates valid values to `MachineTimezoneService.updateTimezone`.

All three listeners extract the machine identifier from the subject through `NatsTopicMachineIdExtractor`. Processing failures after validation leave the message unacknowledged, allowing JetStream redelivery.

[View Machine Hostname Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineHostnameListener.java)

[View Machine OS Info Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineOsInfoListener.java)

[View Machine Timezone Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/MachineTimezoneListener.java)

### Agent And Tool State

`InstalledAgentListener` and `ToolConnectionListener` process machine-scoped installation and connection events.

- `InstalledAgentListener` consumes `machine.*.installed-agent` from the `INSTALLED_AGENTS` stream using consumer `installed-agent-processor-v1`. It extracts the machine ID, reads agent type and version, determines whether the delivery is the last allowed attempt, and calls `InstalledAgentService.addInstalledAgent`.
- `ToolConnectionListener` consumes `machine.*.tool-connection` from `TOOL_CONNECTIONS` using `tool-connection-processor-v2`. It extracts the machine ID, reads tool type and agent tool ID, computes the last-attempt flag, and calls `ToolConnectionService.addToolConnection`.

Both listeners acknowledge successful processing. Exceptions are logged and messages remain unacknowledged for redelivery. The tool connection consumer uses the `v2` suffix because the previous consumer could not be retrofitted with a delivery group in existing environments.

[View Installed Agent Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/InstalledAgentListener.java)

[View Tool Connection Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ToolConnectionListener.java)

### User-Scoped Agent State

`UserInstalledAgentListener` consumes `user.*.installed-agent` from the shared `INSTALLED_AGENTS` stream using consumer `user-installed-agent-processor-v1`. It extracts a user ID with `NatsTopicUserIdExtractor`, reads agent type and version, and calls `UserInstalledAgentService.upsertInstalledAgent`.

The listener acknowledges successful processing and leaves failures unacknowledged for redelivery. Unlike the machine-scoped installed-agent listener, it does not calculate a last-attempt flag for the delegated service.

[View User Installed Agent Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/UserInstalledAgentListener.java)

### Delivery Completion

`ToolUninstallDoneListener` is a Spring application-event listener rather than a NATS subscriber. It filters `DeliveryDoneEvent` instances for `DeliveryType.TOOL_UNINSTALL`, then passes the event's machine ID and target tool agent ID to `ToolOsSupportReconciler.completeUninstall`.

Events for other delivery types are ignored. Reconciliation failures are logged and do not escape the event callback.

[View Tool Uninstall Done Listener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/ToolUninstallDoneListener.java)

## Message Processing Flow

```mermaid
sequenceDiagram
    participant Agent as "OpenFrame Agent"
    participant Nats as "NATS"
    participant Listener as "Core Listener"
    participant Service as "Client Service"
    participant Store as "Client State Store"

    Agent->>Nats: Publish subject and JSON payload
    Nats->>Listener: Deliver message
    Listener->>Listener: Extract identity and deserialize payload
    alt Payload is permanently invalid
        Listener->>Nats: Acknowledge and discard
    else Required data is missing
        Listener->>Nats: Acknowledge without state update
    else Payload is valid
        Listener->>Service: Delegate domain update
        Service->>Store: Persist client state
        Service-->>Listener: Processing succeeds
        Listener->>Nats: Acknowledge message
    else Domain processing fails
        Listener-->>Listener: Log failure
        Listener-->>Nats: Leave message unacknowledged
    end
```

## NATS Subjects And Consumers

| Listener | Transport | Stream | Subject | Consumer or delivery group |
| --- | --- | --- | --- | --- |
| Client connection | Consumer bean | Not specified in listener | Configured externally | Configured externally |
| Machine heartbeat | NATS dispatcher | Not applicable | `machine.*.heartbeat` | Dispatcher subscription |
| Installed agent | JetStream | `INSTALLED_AGENTS` | `machine.*.installed-agent` | `installed-agent-processor-v1` / `installed-agent` |
| User installed agent | JetStream | `INSTALLED_AGENTS` | `user.*.installed-agent` | `user-installed-agent-processor-v1` / `user-installed-agent` |
| Machine hostname | JetStream | `MACHINE_HOSTNAME` | `machine.*.hostname` | `machine-hostname-processor-v1` / `machine-hostname` |
| Machine OS info | JetStream | Message-defined constant | Message-defined filter | `machine-os-info-processor-v1` / `machine-os-info` |
| Machine timezone | JetStream | `MACHINE_TIMEZONE` | `machine.*.timezone` | `machine-timezone-processor-v1` / `machine-timezone` |
| Tool connection | JetStream | `TOOL_CONNECTIONS` | `machine.*.tool-connection` | `tool-connection-processor-v2` / `tool-connection` |

Delivery subjects configured by the JetStream listeners include `machine.installed-agent.delivery`, `user.installed-agent.delivery`, `machine.hostname.delivery`, `machine.os-info.delivery`, `machine.timezone.delivery`, and `machine.tool-connection.delivery`.

## Acknowledgement And Retry Semantics

The acknowledgement decision is part of the listener contract:

1. Decode the subject identity and payload.
2. Acknowledge malformed or semantically unusable data when retrying cannot make it valid.
3. Invoke the domain service for valid data.
4. Acknowledge only after the delegated operation succeeds.
5. Leave transient failures unacknowledged so JetStream can redeliver them.

The OS information listener explicitly distinguishes malformed input from downstream processing errors. Hostname and timezone listeners acknowledge blank values without writing state. Installed-agent and tool-connection listeners use delivery metadata to calculate whether processing is on the last allowed attempt and pass that information to their services.

## Lifecycle And Operational Behavior

- Spring discovers all listener classes as components.
- `MachineHeartbeatListener` creates its dispatcher at `ApplicationReadyEvent` rather than during construction.
- The heartbeat dispatcher is drained during `PreDestroy` with a five-second timeout.
- JetStream listeners rely on the shared `AbstractJetStreamPushListener` for subscription setup and delivery handling.
- Payloads are logged with different levels depending on the listener and failure type. Operators should treat repeated unacknowledged-message logs as evidence of a downstream or connectivity problem.
- The source contains a deprecation note for older Spring Cloud Stream configuration around tool connections; the active implementation is the JetStream listener.

## Dependencies And Boundaries

The module depends on the OpenFrame OSS Library's client-core listener infrastructure and NATS data models. It also relies on application services for persistence and reconciliation. The listeners do not define the storage schema or business rules for those services.

```mermaid
flowchart TD
    Models["NATS Message Models"] --> Listeners["Core Listeners"]
    Nats["NATS Connection"] --> Listeners
    Extractors["Subject Identity Extractors"] --> Listeners
    Listeners --> Domain["Client Domain Services"]
    Domain --> State["Machine, Agent, Tool, and User State"]
    Delivery["Delivery Done Events"] --> Listeners
```

## Failure Modes And Troubleshooting

| Symptom | Likely boundary | Listener behavior |
| --- | --- | --- |
| Machine status does not change after a connection event | JSON decoding, timestamp parsing, or status service | Logs an error and raises `NatsException` |
| Heartbeats stop updating | NATS dispatcher, subject extraction, or status service | Logs callback failure; subscription remains active |
| A message is repeatedly redelivered | Domain service failure or transient infrastructure issue | Message remains unacknowledged |
| Hostname, timezone, or OS data is not stored | Required field is blank | Message is acknowledged without a state update |
| OS info is discarded immediately | Malformed payload or invalid subject | Message is acknowledged as permanently bad |
| Uninstall records remain | Reconciliation failure after delivery completion | Error is logged for the machine and tool |
| Tool connection processing uses an unexpected consumer | Existing consumer migration | `tool-connection-processor-v2` is the active consumer |

## Source And Version Context

All nine listener implementations documented here come from `com.openframe.oss:openframe-client-core`, which is consumed by the `openframe-client` service in this repository. The source links point to the exact inspected files in the OpenFrame OSS Library:

- [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- [Client Core Listener Package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener)

For deployment and NATS infrastructure configuration, consult the service and platform configuration documentation rather than assuming listener-level defaults.
