# Listener Remote Access

## Overview

The Listener Remote Access module keeps the OpenFrame client’s chat application available when the client receives a remote-access event. It is implemented by `RemoteAccessMessageListener` in the upstream `openframe_agent_lib` artifact and runs as a long-lived asynchronous NATS subscriber.

The listener does not establish the remote-access session itself and does not process a request payload. Instead, it subscribes to the machine-specific remote-access subject and asks `ToolRunManager` to ensure that the chat tool agent is running. The chat application can then resynchronize the current session through its own startup and session APIs.

This repository consumes the implementation through the pinned `openframe_agent_lib` dependency from OpenFrame OSS Library. The implementation source is available at [remote_access_message_listener.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/remote_access_message_listener.rs).

## Responsibilities

The Listener Remote Access module has four responsibilities:

- Construct a machine-scoped NATS subject for remote-access events.
- Subscribe to that subject using the current client supplied by `NatsConnectionManager`.
- Start or resubscribe the listener when the NATS client is replaced or the message stream ends.
- Trigger `ToolRunManager` to ensure the chat application identified by `CHAT_TOOL_AGENT_ID` is running for each received event.

The module intentionally keeps the message path small. It uses the message subject as an operational log context, but it does not inspect or deserialize the message body.

## Architecture Overview

The listener sits between the client’s NATS connection lifecycle and the local tool process manager. `AgentConfigurationService` supplies the machine identity, which scopes the subscription. `NatsConnectionManager` supplies both the active NATS client and a change notification for client replacement. `ToolRunManager` performs the platform-specific work of making the chat application available.

```mermaid
flowchart LR
    RemoteAccessPublisher["Remote Access Publisher"] -->|"machine-specific NATS event"| NatsClient["NATS Client"]
    NatsManager["NATS Connection Manager"] -->|"current client"| Listener["Remote Access Message Listener"]
    NatsManager -->|"client replacement signal"| Listener
    ConfigService["Agent Configuration Service"] -->|"machine ID"| Listener
    NatsClient -->|"remote-access subject"| Listener
    Listener -->|"ensure chat app running"| ToolRuns["Tool Run Manager"]
    ToolRuns --> ChatApp["Chat Application"]
```

## Core Components

### RemoteAccessMessageListener

`RemoteAccessMessageListener` is a clonable coordinator containing three dependencies:

- `NatsConnectionManager`, used to obtain the current NATS client and observe client replacement.
- `AgentConfigurationService`, used to retrieve the persisted machine ID.
- `ToolRunManager`, used to start or reuse the chat application.

The struct does not own a NATS connection directly. This allows it to reacquire the active client after a connection replacement without rebuilding the listener’s service dependencies.

### new

`new` constructs a listener from the three required services. It performs no I/O, configuration validation, subscription, or process launch. Those actions are deferred until `start` runs.

### start

`start` clones the listener and spawns a Tokio task. The task repeatedly calls the private listening loop and sleeps for `RECONNECTION_DELAY_MS` after the loop exits, whether the exit was caused by an error or by a normal stream termination.

The method returns a `JoinHandle<()>` wrapped in `Result`. The current implementation does not synchronously verify that the NATS subscription succeeds; subscription errors are reported by the spawned task and handled by the reconnect loop.

### remote_access_subject

`remote_access_subject` maps a machine ID to the wildcard subject:

```text
machine.<machine-id>.remote-access.>
```

The `>` suffix subscribes to all descendants below the machine’s `remote-access` namespace. The function is deterministic and has no network or configuration side effects.

### listen

The private `listen` method performs one subscription session:

1. Obtain a receiver for NATS client replacement notifications.
2. Await the current NATS client from `NatsConnectionManager`.
3. Read the machine ID from `AgentConfigurationService`.
4. Build the machine-specific remote-access subject.
5. Subscribe to the subject.
6. Wait for either a message or a client replacement notification.

A subscription failure is converted into an error containing the subject, allowing `start` to log the failure and retry. When the message stream ends or the NATS client changes, `listen` returns so the outer loop can resubscribe with a fresh client.

### Message Handling

For every received message, the listener logs the subject and spawns a separate Tokio task. That task calls `ensure_gui_app_running(CHAT_TOOL_AGENT_ID)` on `ToolRunManager`.

Message handling is deliberately detached from the subscription loop. Starting a GUI application may wait for a console user or perform other slow platform operations. Running it in a child task prevents one event from blocking receipt of subsequent NATS messages.

## Subject Routing

The subject is scoped by the machine ID returned by `AgentConfigurationService`:

```mermaid
flowchart TD
    MachineId["Persisted Machine ID"] --> SubjectBuilder["remote_access_subject"]
    SubjectBuilder --> Subject["machine.<machine-id>.remote-access.>"]
    Subject --> Subscription["NATS Subscription"]
    Event["Remote Access Event"] --> Subscription
    Subscription --> Handler["Message Handler"]
```

The wildcard is significant: the listener accepts any event beneath the machine’s remote-access subject hierarchy. Because the message body is ignored, any event accepted by this subject subscription produces the same local action: ensure that the chat application is running.

## Runtime Process Flow

```mermaid
sequenceDiagram
    participant Bootstrap as Client Bootstrap
    participant Listener as Remote Access Listener
    participant Config as Agent Configuration Service
    participant Nats as NATS Connection Manager
    participant Broker as NATS Broker
    participant Tools as Tool Run Manager
    participant Chat as Chat Application

    Bootstrap->>Listener: start()
    Listener->>Nats: get current client
    Listener->>Config: get machine ID
    Config-->>Listener: machine ID
    Listener->>Broker: subscribe to machine-scoped subject
    Broker-->>Listener: subscription active
    Broker-->>Listener: remote-access event
    Listener->>Listener: spawn message task
    Listener->>Tools: ensure_gui_app_running(chat agent)
    Tools->>Chat: start or reuse application
    Nats-->>Listener: client replaced
    Listener->>Broker: end current subscription
    Listener->>Listener: wait for reconnection delay
    Listener->>Nats: acquire replacement client
```

## Connection And Recovery Behavior

### Initial Startup

The caller starts the listener once. The returned Tokio task owns the retry loop. Each iteration logs that it is starting, invokes `listen`, and then waits for the configured reconnection delay before trying again.

### Subscription Failure

If obtaining the NATS client, reading the machine ID, or subscribing fails, `listen` returns an error. The outer task logs the error and retries after `RECONNECTION_DELAY_MS`.

### Message Stream Termination

A `None` item from the subscriber stream is treated as a normal resubscription condition. The listener logs a warning, returns from `listen`, waits, and starts a new subscription.

### NATS Client Replacement

The listener concurrently waits for a notification from `on_client_replaced()`. When the connection manager replaces the active client, the listener exits the current subscription session and reacquires the new client on the next iteration. This avoids continuing to use a stale client.

### Chat Application Startup Failure

A failure from `ensure_gui_app_running` is logged as a warning inside the detached message task. It does not terminate the NATS subscription loop. A later remote-access event can therefore retry the application-start operation.

## Concurrency Model

The module uses two levels of asynchronous work:

1. A long-lived Tokio task created by `start` owns the reconnecting subscription loop.
2. A separate Tokio task is created for each received message to invoke the GUI application startup operation.

This separation provides subscription responsiveness, but it also means message-triggered startup tasks are not awaited by the listener. The listener does not serialize these tasks or maintain a per-message result queue. Any deduplication, process locking, readiness checks, or platform-specific startup behavior belongs to `ToolRunManager` and the services it uses.

## Dependency Responsibilities

| Dependency | Role In Listener Remote Access |
| --- | --- |
| `NatsConnectionManager` | Supplies the current NATS client and signals when that client is replaced. |
| `AgentConfigurationService` | Supplies the machine ID used to build the subscription subject. |
| `ToolRunManager` | Ensures the chat tool agent is running after an event arrives. |
| `CHAT_TOOL_AGENT_ID` | Identifies the chat application to start or reuse. |
| `RECONNECTION_DELAY_MS` | Controls the delay between failed or ended subscription attempts. |

These dependencies are provided by the upstream OpenFrame client library rather than implemented in this module. Their source-level behavior should be consulted in the corresponding OpenFrame OSS Library modules when changing listener startup, connection management, configuration persistence, or tool lifecycle behavior.

## Error Handling And Observability

The module uses structured logging at the following points:

- `info` when a listener iteration starts.
- `error` when the listening session returns an error.
- `info` when a retry delay is announced.
- `info` when the subscription becomes active.
- `warn` when the message stream ends.
- `info` when a NATS client replacement causes resubscription.
- `info` when a remote-access message is received.
- `warn` when the chat application cannot be started.

Subscription errors include the generated subject. Message handling errors are logged by the detached task and do not include a retry counter or delivery acknowledgement because this listener does not publish an acknowledgement or consume a message body.

## Operational Considerations

### Machine Identity

The machine ID is read when each subscription session begins. If the persisted machine identity changes, the next resubscription builds a subject for the new identity. An identity read failure prevents subscription for that iteration and enters the normal retry path.

### Subject Scope

The subscription is machine-specific but wildcarded below `remote-access`. Correct NATS subject authorization must therefore permit the client to consume the intended descendants while preventing access to other machines’ subjects.

### Event Semantics

The listener treats receipt as a trigger to make the chat application available. It does not guarantee that a remote-access session is accepted, connected, or completed. Those states are handled by the chat application and its related services.

### Shutdown

The provided implementation exposes the spawned task handle but does not define a dedicated shutdown method or cancellation token. Application-level shutdown is therefore expected to cancel or abort the returned Tokio task through the client’s broader lifecycle management.

## Testing Scope

The source file declares a companion test module at `remote_access_message_listener_tests.rs`. Based on the implementation boundary, tests should verify at least:

- Machine-specific subject construction.
- Successful subscription setup with the expected subject.
- Resubscription after a subscriber stream ends.
- Resubscription after the NATS client replacement signal changes.
- Non-blocking dispatch of chat application startup.
- Logging and continued listener operation when chat application startup fails.

The message body is not part of the listener’s decision logic, so tests should focus on subject routing and the resulting `ToolRunManager` invocation rather than payload interpretation.

## Source Reference

- [OpenFrame OSS Library remote-access listener source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/remote_access_message_listener.rs)
