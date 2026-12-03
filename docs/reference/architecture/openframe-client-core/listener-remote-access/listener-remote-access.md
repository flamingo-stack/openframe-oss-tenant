# Listener Remote Access

## Overview

The Listener Remote Access module keeps the OpenFrame client’s chat application available when a remote-access event is published for the local machine. It subscribes to a machine-scoped NATS subject, monitors the subscription and NATS client lifecycle, and asks the tool-run subsystem to start the chat application when a message arrives.

The implementation is supplied by the OpenFrame OSS Library and is run by this repository’s OpenFrame client through the `openframe_agent_lib` artifact. The source of truth is [`remote_access_message_listener.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/remote_access_message_listener.rs).

The module is intentionally narrow in scope:

- It does not establish the NATS connection itself.
- It does not interpret a remote-access message payload.
- It does not open a remote-access session directly.
- It ensures that the chat GUI tool is running so the existing chat or remote-access flow can handle the event.

## Responsibility And Scope

`RemoteAccessMessageListener` is a long-lived asynchronous listener. Its responsibilities are to:

1. Obtain the current NATS client from `NatsConnectionManager`.
2. Read the local machine identifier from `AgentConfigurationService`.
3. Subscribe to the machine-specific remote-access subject.
4. React to incoming messages without blocking the subscription loop.
5. Stop the current listen attempt when the NATS client is replaced.
6. Reconnect after listener errors or a closed message stream.
7. Request the chat application through `ToolRunManager`.

The listener is constructed with these three collaborators:

| Collaborator | Responsibility Used by This Module |
| --- | --- |
| `NatsConnectionManager` | Provides the current NATS client and signals client replacement. |
| `AgentConfigurationService` | Provides the machine identifier used to build the subscription subject. |
| `ToolRunManager` | Ensures the chat application identified by `CHAT_TOOL_AGENT_ID` is running. |

## Architecture Overview

The module sits between the client’s NATS connection lifecycle and its tool execution lifecycle. The NATS manager owns connectivity, while the listener owns the subscription and recovery loop. The tool-run manager owns the platform-specific work required to launch or recover the GUI application.

```mermaid
flowchart LR
    Config["Agent Configuration Service"] -->|"machine ID"| Listener["Remote Access Message Listener"]
    Nats["NATS Connection Manager"] -->|"current client"| Listener
    Nats -->|"client replacement signal"| Listener
    Broker["NATS Broker"] -->|"machine remote-access subject"| Listener
    Listener -->|"ensure GUI app running"| Runs["Tool Run Manager"]
    Runs --> Chat["Chat Tool Agent"]
```

The listener is implemented in the OpenFrame OSS Library, versioned independently from this tenant repository. The tenant repository supplies the runtime environment and client application that starts the listener; the library supplies the listener behavior shown in this document.

## Core Components

### `RemoteAccessMessageListener`

`RemoteAccessMessageListener` is a cloneable state holder containing the three services required by the listener. Cloning allows `start` to move an owned listener into a Tokio task while preserving the original construction pattern.

Its private fields are:

- `nats_connection_manager: NatsConnectionManager`
- `config_service: AgentConfigurationService`
- `tool_run_manager: ToolRunManager`

### `new`

`new` creates a listener from the NATS connection manager, configuration service, and tool-run manager. It performs no I/O and does not subscribe immediately.

Conceptually, construction is:

```rust
let listener = RemoteAccessMessageListener::new(
    nats_connection_manager,
    config_service,
    tool_run_manager,
);
```

The exact service initialization and client startup sequence are outside this module. They belong to the surrounding client runtime.

### `start`

`start` launches the long-lived listener task and returns a `tokio::task::JoinHandle<()>`.

The spawned task repeatedly performs these steps:

1. Log that the listener is starting.
2. Call the internal `listen` operation.
3. Log any returned error.
4. Wait for `RECONNECTION_DELAY_MS`.
5. Try to listen again.

The outer loop does not terminate when `listen` fails. This makes transient NATS failures, closed subscriptions, and client replacement recoverable without requiring the entire client process to restart.

### `remote_access_subject`

`remote_access_subject` converts a machine identifier into the NATS wildcard subject used by the listener:

```text
machine.<machine_id>.remote-access.>
```

For example, if the machine identifier is `device-123`, the generated subject is:

```text
machine.device-123.remote-access.>
```

The `>` wildcard allows the listener to receive remote-access messages published beneath the machine’s `remote-access` subject hierarchy. The function only formats the subject; it does not validate or normalize the machine identifier.

## Subscription Lifecycle

The internal listen operation obtains a replacement notification receiver before obtaining the current NATS client. It then reads the machine identifier, creates the subject, and subscribes with the current client.

```mermaid
sequenceDiagram
    participant Start as "Listener Task"
    participant Manager as "NATS Connection Manager"
    participant Config as "Configuration Service"
    participant Broker as "NATS Broker"
    participant Tool as "Tool Run Manager"

    Start->>Manager: "Register for client replacement"
    Start->>Manager: "Get current client"
    Manager-->>Start: "NATS client"
    Start->>Config: "Get machine ID"
    Config-->>Start: "Machine ID"
    Start->>Broker: "Subscribe to machine remote-access wildcard"
    Broker-->>Start: "Subscription active"
    Broker-->>Start: "Remote-access message"
    Start->>Tool: "Ensure chat GUI is running"
```

After subscription, the listener waits on two asynchronous events:

- The next message from the NATS subscription.
- A change notification indicating that the NATS client has been replaced.

The `tokio::select!` loop gives both events a direct path to handling. A client replacement ends the current listen attempt with success so the outer `start` loop can wait and resubscribe using the replacement client.

## Message Handling

When a message is received, the listener logs the message subject and spawns a separate Tokio task. That task calls:

```rust
ToolRunManager::ensure_gui_app_running(CHAT_TOOL_AGENT_ID)
```

The message body is not decoded or inspected. The subject is used for logging, while the fixed `CHAT_TOOL_AGENT_ID` identifies the application that must be available.

Spawning the launch operation is important because starting a GUI application may wait for a console user or perform other platform-specific work. Running it separately prevents a slow launch from blocking receipt of later NATS messages.

```mermaid
flowchart TD
    Message["Remote-access NATS message"] --> Receive["Subscription receives message"]
    Receive --> Log["Log message subject"]
    Log --> Spawn["Spawn non-blocking launch task"]
    Spawn --> Ensure["Ensure chat GUI is running"]
    Ensure --> Ready["Chat application available"]
    Ensure --> Failure["Launch failure logged as warning"]
```

A failure from `ensure_gui_app_running` is logged as a warning inside the spawned task. It does not terminate the subscription loop and does not cause the listener task to fail by itself.

## Reconnection And Recovery

The module has recovery behavior at two levels.

### Subscription-Level Recovery

The internal listen loop returns when:

- Subscribing to the subject fails.
- The NATS message stream ends.
- The NATS client replacement signal changes.

A closed stream is treated as a resubscription condition and is logged as such. A replaced client is also treated as a resubscription condition, ensuring that the listener does not continue using a stale client.

### Listener-Level Recovery

The task created by `start` catches errors returned by the listen operation, logs them, waits for the configured reconnection delay, and retries. This protects the client from repeatedly spinning during an outage while preserving eventual recovery.

```mermaid
stateDiagram-v2
    [*] --> Connecting
    Connecting --> Subscribed: "Current client and subscription ready"
    Connecting --> Waiting: "Connection or subscribe error"
    Subscribed --> Handling: "Message received"
    Handling --> Subscribed: "Launch task spawned"
    Subscribed --> Waiting: "Stream ended"
    Subscribed --> Waiting: "NATS client replaced"
    Waiting --> Connecting: "Reconnection delay elapsed"
```

The listener does not implement a shutdown signal in the shown component. Its returned join handle can be managed by the surrounding client runtime, but shutdown orchestration is outside this module’s code.

## Error And Logging Behavior

The module uses structured logging at the following operational points:

| Event | Level | Meaning |
| --- | --- | --- |
| Listener task begins a listen attempt | `info` | A subscription cycle is starting. |
| Listener becomes active | `info` | The machine-specific subject has been subscribed. |
| A remote-access message arrives | `info` | The chat application launch path is being requested. |
| NATS client is replaced | `info` | The current subscription will be recreated. |
| Message stream ends | `warn` | The listener will return and resubscribe. |
| GUI launch fails | `warn` | The message was received, but the chat app could not be ensured. |
| Listen operation returns an error | `error` | The outer loop will retry after the reconnection delay. |

Subscription failures include the subject in the returned error. This makes configuration or NATS subject problems identifiable from logs without requiring message payload inspection.

## Configuration And Runtime Inputs

The module directly consumes two configuration inputs:

- The machine identifier returned by `AgentConfigurationService::get_machine_id`.
- `RECONNECTION_DELAY_MS`, used as the delay between listen attempts.

The NATS server address, authentication, connection establishment, and client replacement mechanics are not configured here. They are provided by `NatsConnectionManager` and the surrounding OpenFrame client configuration.

The listener also depends on the constant `CHAT_TOOL_AGENT_ID`. Because the constant is used rather than a message-provided tool identifier, every matching remote-access message targets the client’s standard chat tool agent.

## Operational Properties

### Ordering And Concurrency

Messages are received sequentially by the subscription loop, but each launch request is handed to its own Tokio task. Consequently:

- The listener can continue receiving messages while a GUI launch is pending.
- Multiple messages can result in overlapping calls to `ensure_gui_app_running`.
- Any deduplication, launch serialization, or already-running check must be provided by `ToolRunManager` or its underlying services.

### Delivery Semantics

The component subscribes to a live NATS subject and does not persist messages itself. The source comment states that an exited chat can miss a message, while a fresh chat resynchronizes through `sessions/current`. This listener’s responsibility is therefore to reactivate the chat application when a live remote-access event is observed; session resynchronization belongs to the chat application and its related services.

### Machine Scoping

The subject is built from the local machine identifier. This scopes the subscription to messages addressed to that machine while retaining wildcard matching for descendants under its remote-access namespace.

## Testing Considerations

The source file declares a test module in `remote_access_message_listener_tests.rs`. The component list identifies the production listener and subject-builder functions, but the test implementation is not included in the provided source. Based on the public behavior, the most important test areas are:

- Subject construction for a representative machine identifier.
- Successful subscription using the current NATS client.
- Resubscription after a NATS client replacement.
- Recovery after the subscription stream ends.
- Non-blocking dispatch of GUI launch work.
- Warning behavior when the chat application cannot be started.
- Retry behavior after a listen error.

## Extension Guidance

Changes to this module should preserve the separation of responsibilities:

- Keep connection ownership and reconnection signaling in `NatsConnectionManager`.
- Keep machine and client configuration access in `AgentConfigurationService`.
- Keep platform-specific GUI startup and concurrency safeguards in `ToolRunManager`.
- Keep subject formatting centralized in `remote_access_subject` so producers and consumers can maintain a consistent subject contract.
- Avoid making message payload parsing a prerequisite for starting the chat application unless the remote-access protocol explicitly requires it.

## Summary

Listener Remote Access is a resilient NATS-to-GUI activation bridge. It creates a machine-scoped wildcard subscription, follows NATS client replacement, retries after failures, and asynchronously ensures that the standard chat tool is running for every observed remote-access message. The implementation is provided by the OpenFrame OSS Library and consumed by the OpenFrame client runtime in this tenant deployment.
