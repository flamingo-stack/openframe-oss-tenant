# Listener Remote Access Message

The Listener Remote Access Message module is the OpenFrame client component that reacts to remote-access events for a specific machine. It subscribes to a machine-scoped NATS subject and ensures that the chat tool agent's GUI application is running whenever a matching message arrives.

The module is implemented by `RemoteAccessMessageListener` in the `openframe_agent_lib` artifact from the OpenFrame OSS Library. This repository consumes that artifact at version `v0.0.5` through the OpenFrame client runtime.

## Purpose And Responsibilities

The Listener Remote Access Message module has four responsibilities:

1. Build the machine-specific remote-access subject.
2. Obtain the current NATS client and subscribe to that subject.
3. React to incoming messages without blocking the subscription loop.
4. Recover from an ended subscription or replaced NATS client by resubscribing after a configured delay.

The listener does not process a remote-access payload, open a session itself, or execute a remote-access command. Its message-side effect is to ask `ToolRunManager` to ensure that the GUI application associated with `CHAT_TOOL_AGENT_ID` is running.

## Source And Ownership

- **Implementation:** [`remote_access_message_listener.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/remote_access_message_listener.rs)
- **Artifact:** `openframe_agent_lib`
- **Owning library:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Runtime context:** OpenFrame client
- **Language:** Rust

## Architecture Overview

The listener is a small coordination component. It depends on the connection manager for NATS client access and replacement notifications, the configuration service for the machine identity, and the tool run manager for starting the chat application.

```mermaid
flowchart LR
    NatsServer["NATS Server"] -->|"machine-scoped remote-access message"| Listener["RemoteAccessMessageListener"]
    ConnectionManager["NatsConnectionManager"] -->|"current client and replacement signal"| Listener
    ConfigService["AgentConfigurationService"] -->|"machine ID"| Listener
    Listener -->|"ensure GUI app is running"| ToolRunManager["ToolRunManager"]
    ToolRunManager --> ChatAgent["Chat Tool Agent GUI"]
```

The component is constructed with already-configured collaborators. It does not create the NATS connection, persist configuration, or own the chat tool process lifecycle.

## Component Structure

### RemoteAccessMessageListener

`RemoteAccessMessageListener` is a cloneable handle containing three services:

- `NatsConnectionManager`, which supplies the active NATS client and signals when that client is replaced.
- `AgentConfigurationService`, which supplies the machine ID used to scope the subscription.
- `ToolRunManager`, which starts or reuses the GUI application for the chat tool agent.

The struct is cloneable so the long-running task created by `start` can own an independent listener value while callers retain their own handle.

### Subject Builder

`remote_access_subject(machine_id: &str) -> String` returns the subject pattern:

```text
machine.<machine_id>.remote-access.>
```

The trailing `>` is a NATS wildcard. Therefore, the listener accepts remote-access messages below the machine-specific prefix rather than subscribing to an organization-wide or global subject.

### Message Handler

`on_message` logs the received subject and spawns a separate asynchronous task. That task calls `ToolRunManager::ensure_gui_app_running` with `CHAT_TOOL_AGENT_ID`.

The handler intentionally does not await the GUI startup operation inside the subscription loop. This prevents operations such as waiting for a console user from delaying receipt of subsequent NATS messages.

## Startup And Lifecycle

The public `start` method creates a Tokio task and returns its `JoinHandle`. The task runs continuously until the surrounding process stops it or the task is aborted.

Each iteration follows the same lifecycle:

1. Log that listener startup is beginning.
2. Call the internal subscription loop.
3. Log any subscription or connection error.
4. Wait for `RECONNECTION_DELAY_MS`.
5. Start the subscription process again.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Subscribing: start listen loop
    Subscribing --> Active: subscription succeeds
    Active --> Handling: message arrives
    Handling --> Active: handler task spawned
    Active --> Resubscribe: message stream ends
    Active --> Resubscribe: NATS client replaced
    Subscribing --> Resubscribe: subscribe or connection error
    Resubscribe --> Waiting: log and delay
    Waiting --> Starting: delay expires
```

`start` itself does not establish the NATS subscription synchronously. It schedules the background task, which performs connection and subscription work asynchronously.

## Subscription Flow

The internal `listen` operation performs the following setup:

1. Register for the NATS client replacement notification.
2. Request the current NATS client from `NatsConnectionManager`.
3. Read the machine ID from `AgentConfigurationService`.
4. Build the machine-scoped remote-access subject.
5. Subscribe through the current NATS client.
6. Wait for either a message, an ended message stream, or a client replacement.

```mermaid
sequenceDiagram
    participant L as Remote Access Listener
    participant N as NATS Connection Manager
    participant C as Agent Configuration Service
    participant S as NATS Server
    participant T as Tool Run Manager

    L->>N: Request client replacement signal
    L->>N: Get current NATS client
    L->>C: Get machine ID
    C-->>L: Machine ID
    L->>S: Subscribe to machine remote-access subject
    S-->>L: Subscription active
    S-->>L: Remote-access message
    L->>L: Spawn non-blocking handler task
    L->>T: Ensure chat GUI is running
    T-->>L: Success or error is logged by handler
```

## Message Handling Flow

The listener uses the message subject as the observable message detail. The message body is not decoded or passed to the tool manager by this module.

```mermaid
flowchart TD
    Message["NATS message received"] --> Log["Log received subject"]
    Log --> Spawn["Spawn asynchronous handler"]
    Spawn --> Ensure["Ensure chat GUI is running"]
    Ensure --> Success{{"GUI already running or started?"}}
    Success -->|"yes"| Done["Handler completes"]
    Success -->|"no"| Warn["Log warning with startup error"]
    Warn --> Done
```

Because every message creates a handler task, several remote-access notifications may be in flight concurrently. Coordination, idempotency, and process-level locking are delegated to `ToolRunManager` and the services it uses.

## Reconnection Behavior

The listener has two explicit resubscription triggers:

- **Message stream termination:** When `subscriber.next()` returns no message, the listener logs that the stream ended and returns from `listen`.
- **NATS client replacement:** When the connection manager's replacement watch changes, the listener returns from `listen` so the outer loop can obtain the new client and subscribe again.

Subscription failures and failures while obtaining the client or machine ID are returned from `listen`. The outer loop logs the error and applies the same configured reconnection delay before retrying.

The retry delay comes from `RECONNECTION_DELAY_MS` in the client configuration update module. The listener reports this delay in seconds in its informational log, while the actual sleep uses milliseconds.

## Error Handling

The module uses three error-handling paths:

| Operation | Behavior |
|---|---|
| Get the current NATS client | Return the error from `listen`; the outer loop logs it and retries. |
| Read the machine ID | Return the error from `listen`; the outer loop logs it and retries. |
| Subscribe to the subject | Wrap the NATS error with the subject and return it; the outer loop logs it and retries. |
| Message stream ends | Log a warning and resubscribe. |
| Chat GUI startup fails | Log a warning in the spawned handler; the subscription remains active. |

A failure to start the chat application does not terminate the NATS listener. This separation allows later remote-access notifications to trigger another attempt.

## Public API

### `RemoteAccessMessageListener::new`

Constructs a listener from the three required collaborators:

```rust
pub fn new(
    nats_connection_manager: NatsConnectionManager,
    config_service: AgentConfigurationService,
    tool_run_manager: ToolRunManager,
) -> Self
```

The constructor performs no network access and does not start a task.

### `RemoteAccessMessageListener::start`

Starts the background listener task and returns its Tokio join handle:

```rust
pub async fn start(&self) -> Result<tokio::task::JoinHandle<()>>
```

The returned handle can be retained by the service that owns the client runtime. The task is designed to retry internally rather than return after an ordinary connection interruption.

### `remote_access_subject`

Builds the machine-scoped NATS subscription subject:

```rust
pub fn remote_access_subject(machine_id: &str) -> String
```

For a machine ID of `abc123`, the resulting subject is `machine.abc123.remote-access.>`.

## Dependency Relationships

The module's direct dependencies are narrow:

| Dependency | Role in this module |
|---|---|
| `NatsConnectionManager` | Provides the active NATS client and a notification when that client is replaced. |
| `AgentConfigurationService` | Supplies the persisted or configured machine ID. |
| `ToolRunManager` | Ensures that the chat tool agent's GUI application is running. |
| `CHAT_TOOL_AGENT_ID` | Identifies the chat tool agent passed to the run manager. |
| `RECONNECTION_DELAY_MS` | Controls the delay between listener attempts. |
| Tokio | Provides task spawning, selection, sleeping, and asynchronous timing. |
| NATS client API | Provides subject subscription and message streaming. |

The broader OpenFrame client contains related command listeners, execution listeners, remote-access mode services, and chat-channel platform adapters. Those components are separate responsibilities: this module only receives the event and triggers chat application availability.

## Operational Considerations

### Machine Scoping

The machine ID is part of the NATS subject. A correctly configured machine ID is therefore required for the client to receive its remote-access notifications.

### Connection Replacement

The listener does not continue using a stale NATS client after the connection manager reports replacement. It exits the current subscription loop and obtains the replacement client through the outer retry cycle.

### Non-Blocking Message Receipt

The handler is deliberately detached from the subscription loop. This is important when GUI startup requires a user session or takes longer than normal message processing.

### Duplicate Notifications

The listener does not deduplicate notifications. Repeated notifications can result in repeated calls to `ensure_gui_app_running`; the downstream tool-run subsystem is responsible for making that operation safe and idempotent.

### Shutdown

There is no explicit stop method in this component. Lifecycle management is provided by the Tokio task handle and the owning client process. A caller that needs to stop the listener must manage or abort the returned task as part of overall service shutdown.

## Testing Considerations

The source declares a dedicated test module at `remote_access_message_listener_tests.rs`, but the test implementation is not included in the supplied component code. Based on the public and observable behavior, useful coverage should verify:

- Subject construction for representative machine IDs.
- Subscription to the exact machine-scoped wildcard subject.
- Recovery after the message stream ends.
- Resubscription after a NATS client replacement notification.
- Error propagation when the client or machine ID cannot be obtained.
- Error wrapping when subscription fails.
- Invocation of `ensure_gui_app_running` with `CHAT_TOOL_AGENT_ID`.
- The fact that message handling does not block the subscription loop.

## Summary

The Listener Remote Access Message module is the OpenFrame client's event-to-availability bridge for remote access. It listens on a machine-specific NATS wildcard subject, watches for connection replacement, retries after interruptions, and asynchronously ensures that the chat GUI is available. Remote-access session behavior and process lifecycle details remain outside this module, allowing the listener to stay focused on reliable event reception and dispatch.
