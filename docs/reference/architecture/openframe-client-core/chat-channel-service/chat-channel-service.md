# Chat Channel Service

The Chat Channel Service is the local IPC bridge that supplies the installed chat application with the credentials and machine identity it needs to connect to OpenFrame. It runs inside the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact and listens on the shared chat-channel endpoint defined by `openframe_common::chat_channel::ENDPOINT`.

The service does not expose an HTTP API. Instead, it accepts local platform-specific callers, validates the calling chat binary and session, and returns a serialized `ChatSettings` payload containing an access token, the configured server URL, and the machine ID.

The implementation is provided by [the upstream Chat Channel Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/chat_channel_service.rs).

## Purpose And Scope

The Chat Channel Service is responsible for:

- Starting a long-lived background listener for the platform chat channel.
- Binding the endpoint and retrying when a previous client process still owns it.
- Accepting and processing multiple callers concurrently.
- Confirming that the caller has a valid local session.
- In non-development mode, confirming that the caller is the installed chat executable.
- Reading the agent access token, server host, and machine ID from client configuration services.
- Returning those values as serialized `ChatSettings` data.
- Avoiding credential responses until both the access token and machine ID are available.
- Limiting slow operations and caller responses with bounded timeouts.
- Reducing repeated error noise through failure-log backoff.

The service is intentionally narrow: it brokers local chat initialization data, while authentication, registration, persistent configuration, and tool installation remain owned by the surrounding client services.

## Architectural Context

The service is part of the client-side service layer. Its dependencies divide into three groups:

1. **Configuration providers** supply the access token, machine ID, and server host.
2. **Installation and platform providers** identify the installed chat executable and validate the caller's session and binary.
3. **IPC primitives** bind the endpoint, accept connections, and send the serialized response.

The repository consumes this implementation through the `openframe_agent_lib` Cargo artifact. The generated service is part of the `openframe-client` runtime; the source implementation is maintained in the OpenFrame OSS Library.

```mermaid
flowchart LR
    ChatApp["Installed Chat Application"] -->|"Local caller connection"| Platform["Platform Chat Channel"]
    Platform --> Service["Chat Channel Service"]
    Service --> Session["Caller Session Check"]
    Service --> Binary["Installed Chat Binary Check"]
    Service --> Config["Agent Configuration Service"]
    Service --> Initial["Initial Configuration Service"]
    Service --> Payload["ChatSettings Response"]
    Config --> Payload
    Initial --> Payload
```

In development mode, the session check still runs, but the installed-binary verification is skipped. This makes the service usable in development and test environments without weakening the caller/session boundary itself.

## Core Components

### `ChatChannelService`

`ChatChannelService` is a clonable service object containing:

- `AgentConfigurationService` for access-token and machine-ID retrieval.
- `InitialConfigurationService` for the configured server host.
- `InstalledToolsService` for locating the installed chat tool record.
- `DirectoryManager` for resolving the executable path for that tool.
- A development-mode flag.
- The endpoint string, initialized from `ENDPOINT`.
- A function pointer for session checking, replaceable in tests.

Cloning the service allows each accepted connection to be handled in its own asynchronous task while retaining the same service configuration.

### `new`

`new` constructs the service with its required configuration and dependencies. It sets the endpoint to the shared chat-channel endpoint and uses `Caller::check_session` as the default session validator.

The constructor does not bind the endpoint or perform I/O. Binding begins only when `start` launches the background task.

### `start`

`start` clones the service and spawns its asynchronous `run` loop using Tokio. It returns immediately, so the caller can continue starting the rest of the OpenFrame client without waiting for the chat listener.

The spawned task is intended to live for the lifetime of the client process. The service has no normal shutdown path in this implementation; listener failures are treated as recoverable and trigger a retry loop.

## Endpoint Lifecycle

The listener lifecycle is managed by `run` and `serve`:

1. `run` attempts to bind the configured endpoint.
2. On success, it logs that the chat channel is listening and enters `serve`.
3. If binding or serving fails, it records the failure and waits three seconds before retrying.
4. Repeated failures are filtered through `FailureLogBackoff` so logs remain useful without flooding the client log.
5. `serve` accepts connections until accepting a connection fails.
6. An accept failure returns control to `run`, which retries the bind.

The three-second retry interval exists in particular for the case where a previous agent process still holds the endpoint.

```mermaid
flowchart TD
    Start["Background Task Starts"] --> Bind["Bind Shared Endpoint"]
    Bind -->|"Success"| Listen["Log Listening State"]
    Listen --> Serve["Accept Callers"]
    Serve -->|"Accept Succeeds"| Handle["Spawn Caller Task"]
    Handle --> Serve
    Serve -->|"Accept Fails"| Retry["Record Failure"]
    Bind -->|"Bind Fails"| Retry
    Retry --> Wait["Wait 3 Seconds"]
    Wait --> Bind
```

## Caller Processing

`serve` uses a Tokio semaphore with a capacity of eight. Each accepted connection consumes one permit and is processed in a `JoinSet`. This provides bounded concurrency: up to eight callers can be checked and answered at the same time, while additional callers wait for a permit.

Completed tasks are drained opportunistically before another task is spawned. If a caller task itself panics or returns a join error, the service logs that task failure and continues accepting callers.

The caller outcome has three meanings:

- `Ok(true)`: the caller received the complete answer.
- `Ok(false)`: the caller was unavailable, lacked required configuration, or disconnected before the response completed. These cases are not treated as service-level failures.
- `Err`: validation or answer construction failed. Such failures are logged using a second backoff tracker dedicated to unanswered callers.

```mermaid
sequenceDiagram
    participant App as Chat Application
    participant Listener as Platform Listener
    participant Service as Chat Channel Service
    participant Config as Configuration Services

    App->>Listener: Open local caller connection
    Listener->>Service: Accept connection
    Service->>Service: Acquire one of 8 caller slots
    Service->>Listener: Read caller identity
    Service->>Service: Check session and binary
    Service->>Config: Read token, machine ID, and server host
    Config-->>Service: Return configuration values
    Service-->>App: Send serialized ChatSettings
```

## Caller Validation

Validation occurs before credentials are assembled:

1. The connection produces a platform `Caller` identity.
2. `check_session` invokes the platform session check.
3. If development mode is disabled, `Caller::check_binary` verifies the caller against the installed chat executable.
4. The executable path is resolved by finding the installed tool with `CHAT_TOOL_AGENT_ID` and asking `DirectoryManager` for its executable path.
5. The binary check is bounded by `STEP_BOUND`, which is two seconds.

If no chat tool is installed, binary validation fails with a contextual error. If a session or binary check fails, the connection is refused and no credentials are sent.

The injected `check_session` function pointer allows platform session behavior to be replaced by tests. The source includes platform-specific tests for macOS.

## Answer Construction

The `answer` method reads:

- The access token from `AgentConfigurationService`.
- The machine ID from `AgentConfigurationService`.
- The server host from `InitialConfigurationService`.

If either the token or machine ID is empty, `answer` returns `None`. The caller remains connected long enough to receive no credential payload, and the condition is logged at debug level. This prevents the chat application from receiving incomplete settings during initial startup or registration.

When all required values exist, the service constructs:

```json
{
  "token": "<agent access token>",
  "server_url": "https://<configured server host>",
  "machine_id": "<machine identifier>"
}
```

The object is serialized with `serde_json` and sent through the platform connection. The exact wire field naming is defined by `ChatSettings` in the shared chat-channel model; the service itself supplies the three values shown above.

The server URL is assembled by prefixing the configured host with `https://`. Therefore, the initial configuration value is expected to be a host value suitable for that transformation rather than an already-prefixed URL.

## Timeouts And Failure Handling

The service uses two-second bounds for operations that could otherwise stall a caller:

- Installed chat binary validation.
- Sending the final answer to the caller.

A timeout while sending is treated as a lost caller rather than a listener failure. A caller that disconnects does not stop the listener or affect other callers.

Two `FailureLogBackoff` instances are used for different failure domains:

- The outer tracker controls repeated bind or listener failure logs.
- The shared unanswered tracker controls repeated per-caller processing errors.

Successful binds reset the listener failure tracker. Successfully answered callers reset the unanswered tracker. This preserves visibility into new failures while suppressing repetitive messages during an outage.

## Process Flow

```mermaid
flowchart TD
    Accept["Accept Connection"] --> Identity["Read Caller Identity"]
    Identity --> Session["Check Caller Session"]
    Session -->|"Rejected"| Refuse["Refuse Caller"]
    Session -->|"Accepted"| Mode{{"Development Mode?"}}
    Mode -->|"Yes"| Credentials["Read Chat Credentials"]
    Mode -->|"No"| Installed["Resolve Installed Chat Executable"]
    Installed --> Binary["Check Caller Binary"]
    Binary -->|"Rejected or Timed Out"| Refuse
    Binary -->|"Accepted"| Credentials
    Credentials --> Complete{{"Token and Machine ID Present?"}}
    Complete -->|"No"| NoAnswer["Return Without Payload"]
    Complete -->|"Yes"| Serialize["Serialize ChatSettings"]
    Serialize --> Send["Send Within 2 Seconds"]
    Send -->|"Sent"| Success["Record Answered Caller"]
    Send -->|"Failed"| Lost["Record Lost Caller"]
```

## Configuration And Dependencies

The Chat Channel Service does not own persistent configuration. It reads state from the following surrounding services:

| Dependency | Role In Chat Channel Service |
| --- | --- |
| `AgentConfigurationService` | Supplies the access token and machine ID. |
| `InitialConfigurationService` | Supplies the server host used to construct the HTTPS URL. |
| `InstalledToolsService` | Finds the installed chat tool by `CHAT_TOOL_AGENT_ID`. |
| `DirectoryManager` | Resolves the installed tool's executable path. |
| Platform `Caller`, `Listener`, and `Connection` | Implement local caller identity, endpoint binding, acceptance, validation, and response delivery. |
| `FailureLogBackoff` | Controls repeated failure logging. |
| `ChatSettings` and `ENDPOINT` | Define the shared response model and endpoint identity. |

At runtime, the client also depends on the surrounding OpenFrame client configuration and messaging infrastructure, but this service does not directly publish to NATS, access databases, or call remote HTTP endpoints. Its direct work is local IPC and local configuration lookup.

## Operational Characteristics

### Concurrency

The service supports eight active caller tasks. The semaphore permit is released when each task finishes, including after an error path. This prevents a slow or looping caller from consuming unlimited service resources.

### Availability

The listener is self-healing with respect to bind and accept failures. It retries indefinitely every three seconds. A successful bind after a failure is logged as a normal listening state and resets the outer failure backoff.

### Security Boundary

The service sends sensitive configuration only after caller validation. In production mode, both session validation and installed-binary validation are required. In development mode, binary validation is bypassed by design, but session validation remains active.

The service does not log the access token, machine ID, or serialized payload. Diagnostic messages identify caller or lifecycle outcomes without printing credential contents.

### Startup Dependency

The chat application may connect before the client has completed registration or token acquisition. In that case, the service remains available but returns no payload until both token and machine ID become non-empty. This avoids sending partial initialization data and allows a later caller attempt to succeed without restarting the client.

## Extension And Maintenance Notes

When changing this module, preserve the following invariants:

- Keep the endpoint sourced from the shared `ENDPOINT` definition so the client and chat application agree on the IPC location.
- Keep the response based on the shared `ChatSettings` model.
- Do not send a response when either required credential field is empty.
- Retain bounded caller validation and response delivery so local IPC cannot stall indefinitely.
- Release the concurrency permit on every caller-task path.
- Keep credential values out of logs.
- Treat listener failures as recoverable unless the surrounding client lifecycle introduces an explicit shutdown mechanism.

The implementation belongs to the OpenFrame OSS Library at version 7.0.11 as consumed by this repository's client runtime. Changes to the upstream service should be evaluated together with the platform chat-channel implementations and the shared `ChatSettings` contract.

## Summary

The Chat Channel Service is a small but security-sensitive local bridge. It continuously exposes a platform-specific endpoint, validates local callers, retrieves the client identity and authentication material, and returns a bounded `ChatSettings` response. Its retry loop, concurrency limit, timeouts, and failure backoff keep the channel available without allowing stale processes, slow callers, or incomplete configuration to compromise client startup or runtime stability.
