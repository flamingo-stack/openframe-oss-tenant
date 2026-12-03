# Services Installed Agent Message Publisher

The Services Installed Agent Message Publisher module is a small Rust service adapter in the OpenFrame client. It publishes an `InstalledAgentMessage` to the machine-specific NATS subject that represents an installed agent and its version. The module is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is executed by this repository's OpenFrame client.

Its responsibilities are deliberately narrow:

- Accept the machine identifier, agent type, and installed version.
- Construct the machine-scoped NATS subject.
- Construct the protocol message payload.
- Delegate serialization and transport to the shared `NatsMessagePublisher`.
- Add topic context to failures returned by the transport layer.

Source implementation: [installed_agent_message_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_agent_message_publisher.rs).

## Module Context

The module belongs to the `openframe-client-core` service layer. It does not discover installed agents, persist inventory, schedule publication, or manage NATS connections itself. Those concerns remain outside this component and are provided through its constructor or by the caller.

The implementation is part of the `openframe_agent_lib` Cargo artifact, consumed by OpenFrame OSS Tenant at version `v0.0.5`. The publisher's direct transport dependency is the shared `NatsMessagePublisher` service, while the payload type comes from `openframe_common::protocol`.

## Architecture Overview

`InstalledAgentMessagePublisher` is a thin façade over the shared NATS publisher. Its private helper functions keep subject naming and payload construction deterministic and local to the module.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Publisher["InstalledAgentMessagePublisher"]
    Publisher --> Topic["Machine Subject Builder"]
    Publisher --> Payload["Installed Agent Message Builder"]
    Publisher --> Nats["NatsMessagePublisher"]
    Payload --> Protocol["openframe_common Protocol"]
    Nats --> Broker["NATS Transport"]
```

### Component Responsibilities

| Component | Responsibility | Boundary |
|---|---|---|
| `InstalledAgentMessagePublisher` | Coordinates topic and message construction, then publishes the message. | Does not own a NATS connection. |
| `build_topic_name` | Formats the machine-specific subject. | Private implementation helper. |
| `build_message` | Creates an `InstalledAgentMessage` from the agent type and version. | Private implementation helper. |
| `NatsMessagePublisher` | Performs the underlying NATS publication. | Injected through `new`. |
| `InstalledAgentMessage` | Defines the protocol payload containing `agent_type` and `version`. | Supplied by `openframe_common`. |

## Public API

### `InstalledAgentMessagePublisher`

The publisher is cloneable and stores one `NatsMessagePublisher` instance.

```text
InstalledAgentMessagePublisher {
    nats_message_publisher: NatsMessagePublisher
}
```

`Clone` allows the service to be passed to tasks or components that require an owned copy, subject to the semantics of the injected NATS publisher.

### `new`

```text
new(nats_message_publisher: NatsMessagePublisher) -> InstalledAgentMessagePublisher
```

The constructor receives the transport dependency directly. Construction does not perform network activity, validate the machine identifier, or publish a message.

### `publish`

```text
publish(
    machine_id: String,
    agent_type: String,
    version: String,
) -> anyhow::Result<()>
```

The asynchronous `publish` method performs one publication attempt. It returns success after the delegated NATS publisher completes successfully. If the delegated publication fails, the error is preserved and augmented with the generated topic.

## Topic And Payload Contract

### Topic Format

The topic is generated using the following format:

```text
machine.<machine_id>.installed-agent
```

For example, a machine identifier of `machine-42` produces:

```text
machine.machine-42.installed-agent
```

The method does not normalize, escape, or otherwise transform `machine_id`. Callers are therefore responsible for supplying an identifier compatible with the system's subject naming conventions.

### Message Format

The payload is an `InstalledAgentMessage` with two fields:

| Field | Source argument | Meaning |
|---|---|---|
| `agent_type` | `agent_type` | Identifies the installed agent or agent category. |
| `version` | `version` | Reports the installed agent version. |

The module constructs the protocol value but does not inspect or validate either field. Serialization is delegated to `NatsMessagePublisher` and the protocol implementation.

## Publication Flow

The following flow describes one call to `publish`.

```mermaid
sequenceDiagram
    participant Caller as OpenFrame Client Caller
    participant Publisher as InstalledAgentMessagePublisher
    participant Nats as NatsMessagePublisher
    participant Broker as NATS Transport
    Caller->>Publisher: publish(machine_id, agent_type, version)
    Publisher->>Publisher: Build machine subject
    Publisher->>Publisher: Build InstalledAgentMessage
    Publisher->>Nats: publish(topic, message)
    Nats->>Broker: Send serialized message
    alt Publication succeeds
        Broker-->>Nats: Success
        Nats-->>Publisher: Ok
        Publisher-->>Caller: Ok
    else Publication fails
        Broker-->>Nats: Error
        Nats-->>Publisher: Error
        Publisher-->>Caller: Error with topic context
    end
```

### Processing Steps

1. `publish` receives ownership of the machine identifier, agent type, and version strings.
2. `build_topic_name` formats the subject as `machine.<machine_id>.installed-agent`.
3. `build_message` creates an `InstalledAgentMessage` containing the agent type and version.
4. The publisher calls `NatsMessagePublisher::publish` with the subject and protocol message.
5. The asynchronous result is awaited.
6. A transport failure is enriched with `Failed to publish installed agent message to topic: <topic>` and returned as an `anyhow::Result`.

## Dependency Relationships

```mermaid
flowchart TD
    Service["InstalledAgentMessagePublisher"] --> Constructor["new"]
    Service --> Publish["publish"]
    Publish --> Subject["machine.<machine_id>.installed-agent"]
    Publish --> Message["InstalledAgentMessage"]
    Publish --> Transport["NatsMessagePublisher.publish"]
    Message --> Common["openframe_common::protocol"]
    Transport --> Nats["NATS"]
```

The dependency direction is intentionally one-way: the module knows how to prepare this message, while the shared transport component knows how to deliver messages. This separation prevents the installed-agent publisher from duplicating connection management, serialization, retry, or acknowledgment behavior implemented by the NATS publisher.

## Error Handling

The method uses `anyhow::Context` to attach the generated topic to an error from the underlying publisher. The returned context is useful when diagnosing routing or connectivity problems because it identifies the exact subject used for the failed attempt.

The module does not:

- Retry failed publications directly.
- Reconnect to NATS directly.
- Persist an undelivered message.
- Convert transport errors into a custom domain error.
- Distinguish validation failures from transport failures.

Any retry, reconnection, outbox, or delivery-result behavior must therefore be supplied by the injected NATS infrastructure or by a higher-level service. The context is added only when the delegated `publish` future returns an error.

## Lifecycle And Integration

The publisher has no explicit start or stop method. Its lifecycle is controlled by the owning OpenFrame client service:

```mermaid
stateDiagram-v2
    [*] --> Constructed
    Constructed --> Ready: new(NatsMessagePublisher)
    Ready --> Publishing: publish(...)
    Publishing --> Ready: publication succeeds
    Publishing --> Ready: publication fails
    Ready --> [*]: owner drops publisher
```

A typical integration sequence is:

1. The client initializes or obtains a `NatsMessagePublisher`.
2. The client constructs `InstalledAgentMessagePublisher` with `new`.
3. A higher-level inventory or installation workflow supplies the machine ID, agent type, and version.
4. The publisher emits the message on the machine-specific subject.
5. The caller decides whether a failed result should be logged, retried, deferred, or surfaced to another service.

The provided implementation does not identify which higher-level workflow invokes it. It should therefore be treated as a reusable publication primitive rather than as the owner of installed-agent inventory state.

## Operational Considerations

### Subject Routing

Consumers must subscribe to the same subject convention, `machine.<machine_id>.installed-agent`. A mismatch in the machine identifier or subject suffix prevents delivery even when the NATS connection is healthy.

### Input Integrity

Because the publisher passes `machine_id`, `agent_type`, and `version` through without local validation, upstream code should ensure that:

- The machine identifier is stable and suitable for a NATS subject.
- The agent type uses the expected protocol vocabulary.
- The version is represented consistently with the rest of the client inventory model.

### Transport Availability

Successful construction does not imply that NATS is connected. Delivery depends on the injected `NatsMessagePublisher` and its connection state at publication time.

### Observability

The module itself does not emit metrics or log records. Its primary diagnostic output is the topic-bearing error context returned from `publish`. Callers should record that error with the surrounding workflow context when publication is business-critical.

## Testing And Verification Guidance

Tests for this module should focus on the observable contract:

- A call with a known machine ID targets `machine.<machine_id>.installed-agent`.
- The payload contains exactly the supplied agent type and version.
- A successful delegated publication returns `Ok(())`.
- A delegated failure is returned and includes the generated topic in its context.
- Construction does not publish or require an active publication call.

The transport dependency should be isolated with a test double or an equivalent controlled NATS publisher so tests can verify the subject and payload without requiring a live broker.

## Relationship To Adjacent Client Services

The module complements, but does not replace, other client services in the `openframe-client-core` tree:

- The installed-tools service manages installed tool records, whereas this module publishes an installed-agent protocol message.
- The NATS message publisher provides generic transport, whereas this module supplies the installed-agent-specific subject and payload.
- Agent registration and configuration services establish client identity and credentials, whereas this module reports an installed-agent state after those values are available.
- Result-store and delivery services can provide durability or settlement for workflows that need it, but no such behavior is implemented here.

These relationships describe architectural boundaries; the provided source does not establish a direct call graph between every adjacent service.

## Summary

Services Installed Agent Message Publisher is a focused adapter that translates three caller-provided values into one machine-scoped NATS publication. Its stable contract is the subject format `machine.<machine_id>.installed-agent` and the `InstalledAgentMessage` payload containing `agent_type` and `version`. By delegating transport to `NatsMessagePublisher` and adding topic-aware error context, it keeps message semantics local while reusing the client-wide NATS infrastructure.
