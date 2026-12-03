# Services Chat Channel

The Services Chat Channel module provides the local request-and-response bridge between the installed chat tool and the OpenFrame client agent. It exposes a platform-specific local endpoint, validates callers, and returns the agent access token, configured server address, and machine identifier as a serialized `ChatSettings` payload.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by the `openframe-client` service in OpenFrame OSS Tenant. The source file is [chat_channel_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/chat_channel_service.rs).

## Responsibilities

Services Chat Channel is responsible for:

- Starting a background listener for the shared chat endpoint.
- Retrying endpoint binding when a previous process still owns the endpoint or binding otherwise fails.
- Accepting and processing multiple callers, with a concurrency limit of eight callers.
- Checking that the caller belongs to an available session.
- In production mode, checking that the installed chat binary is the permitted caller.
- Reading authentication and machine identity data from the agent configuration.
- Reading the configured server host from the initial configuration.
- Returning a JSON-encoded `ChatSettings` response over the local connection.
- Bounding slow validation and response operations so one caller does not indefinitely block the channel.
- Reducing repeated log noise with failure backoff.

It does not register the agent, obtain tokens, install the chat tool, or persist chat credentials. Those responsibilities belong to the collaborating configuration, registration, authentication, and installed-tool services.

## Position in the Client Runtime

Services Chat Channel is one of the long-running services assembled into the Rust OpenFrame client. Its implementation depends on platform chat-channel abstractions and shared client services supplied by the OpenFrame OSS Library.

```mermaid
flowchart LR
    ChatTool["Installed Chat Tool"] -->|"Local caller connection"| Channel["ChatChannelService"]
    Channel -->|"Validate session and binary"| Platform["Platform Chat Channel"]
    Channel -->|"Read token and machine ID"| AgentConfig["Agent Configuration Service"]
    Channel -->|"Read server host"| InitialConfig["Initial Configuration Service"]
    Channel -->|"Locate installed executable"| Tools["Installed Tools Service"]
    Channel -->|"Return JSON ChatSettings"| ChatTool
```

## Public API

### `ChatChannelService`

`ChatChannelService` is a cloneable service object containing the dependencies needed to answer local chat requests:

- `AgentConfigurationService` supplies the access token and machine ID.
- `InitialConfigurationService` supplies the configured server host.
- `InstalledToolsService` locates the installed chat tool record.
- `DirectoryManager` resolves the installed tool executable path.
- `dev_mode` controls whether the installed-binary check is skipped.
- The endpoint defaults to the shared `openframe_common::chat_channel::ENDPOINT` value.
- The session-check function is replaceable in tests, allowing environments without graphical session access to provide a test implementation.

### `new`

`new` constructs a service with the supplied configuration, tool, and directory dependencies. It initializes the endpoint from the shared chat-channel constant and uses `Caller::check_session` as the default session validator.

The constructor does not bind the endpoint or start any task. Binding begins only when `start` is called.

### `start`

`start` clones the service and spawns its asynchronous run loop with Tokio. It returns immediately, so the caller can continue starting other client services. The spawned task remains responsible for keeping the local chat endpoint available for the lifetime of the process.

## Endpoint Lifecycle

The service uses a self-healing listener lifecycle:

1. `start` creates a background task.
2. The run loop attempts to bind `Listener` to the configured endpoint.
3. A successful bind resets bind-failure backoff and enters the serving loop.
4. A bind failure is recorded and, when logging policy permits, reported as an unavailable chat channel.
5. The service waits three seconds before trying to bind again.
6. If serving stops because accepting a connection fails, the run loop returns to the bind phase.

The retry delay is defined by `BIND_RETRY`. This is particularly relevant when a previous agent process has not yet released the endpoint.

```mermaid
stateDiagram-v2
    [*] --> Binding
    Binding --> Serving: Bind succeeds
    Binding --> Waiting: Bind fails
    Waiting --> Binding: Three-second delay
    Serving --> Handling: Connection accepted
    Handling --> Serving: Caller task started
    Serving --> Waiting: Accept fails
    Waiting --> Binding: Retry
```

## Caller Validation and Response Flow

Every accepted connection is handled in an independent Tokio task. The service first obtains a platform `Caller` from the connection. It then validates the caller before reading sensitive configuration data.

Validation has two layers:

1. `check_session` verifies that the caller is associated with an available user session.
2. Unless `dev_mode` is enabled, `Caller::check_binary` verifies the installed chat executable resolved from `InstalledToolsService` and `DirectoryManager`.

Both the binary check and the response write are bounded by `STEP_BOUND`, which is two seconds. A caller that cannot be checked or answered within the bound is refused or treated as lost without holding up the channel indefinitely.

```mermaid
flowchart TD
    Accept["Accept connection"] --> Caller["Resolve platform caller"]
    Caller --> Session["Check caller session"]
    Session --> DevMode{{"Development mode?"}}
    DevMode -->|"Yes"| Read["Read answer data"]
    DevMode -->|"No"| Binary["Check installed chat binary"]
    Binary --> Read
    Read --> Ready{{"Token and machine ID available?"}}
    Ready -->|"No"| NoAnswer["Close without answer"]
    Ready -->|"Yes"| Serialize["Serialize ChatSettings as JSON"]
    Serialize --> Write["Write response within two seconds"]
    Write --> Done["Caller complete"]
```

## Response Construction

The private `answer` operation creates the response only when the agent has the values required by the chat client:

1. Read the access token from `AgentConfigurationService`.
2. Read the machine ID from `AgentConfigurationService`.
3. If either value is empty, return `None`. The caller is not given a partial response.
4. Read the server host from `InitialConfigurationService`.
5. Construct `ChatSettings` with:
   - `token`: the agent access token.
   - `server_url`: the configured host prefixed with `https://`.
   - `machine_id`: the persisted machine identifier.
6. Serialize the settings to JSON bytes with Serde.
7. Send the bytes through the platform connection's `answer` operation.

The service therefore acts as a local bootstrap channel: the installed chat tool obtains the information needed to communicate with the configured OpenFrame server without the channel itself performing a remote API request.

```mermaid
sequenceDiagram
    participant Chat as Installed Chat Tool
    participant Service as ChatChannelService
    participant Config as Agent Configuration Service
    participant Initial as Initial Configuration Service
    participant Connection as Local Connection

    Chat->>Service: Open local endpoint connection
    Service->>Service: Validate session and caller binary
    Service->>Config: Read access token
    Config-->>Service: Token
    Service->>Config: Read machine ID
    Config-->>Service: Machine ID
    Service->>Initial: Read server host
    Initial-->>Service: Server host
    Service->>Service: Build and serialize ChatSettings
    Service->>Connection: Send JSON response
    Connection-->>Chat: Token, HTTPS server URL, machine ID
```

## Concurrency and Failure Isolation

The serving loop uses a Tokio `Semaphore` with `MAX_CALLERS` set to eight. Each accepted caller consumes one permit and receives its own task in a `JoinSet`. The permit is released when the task finishes, including after validation failure or response failure.

This design provides three useful properties:

- Up to eight callers can be processed concurrently.
- A slow caller does not prevent other available slots from being used.
- The service does not create an unbounded number of caller tasks.

Completed tasks are collected opportunistically before new caller work is spawned. If a caller task unexpectedly panics or otherwise returns a join error, the service logs the task failure while continuing to serve other callers.

```mermaid
flowchart LR
    Listener["Listener"] --> Queue["Accepted connections"]
    Queue --> Slots["Semaphore, eight permits"]
    Slots --> Task1["Caller task"]
    Slots --> Task2["Caller task"]
    Slots --> TaskN["Up to eight tasks"]
    Task1 --> Join["JoinSet cleanup"]
    Task2 --> Join
    TaskN --> Join
    Join --> Slots
```

## Failure Logging

Two `FailureLogBackoff` instances control repeated diagnostics:

- The run-loop instance limits repeated bind and listener-availability warnings.
- The shared unanswered-call instance limits repeated errors while handling callers.

Successful binds reset the bind-failure state. A caller that has no token or machine ID is reported at debug level and does not count as a successful answer. A successful response records recovery for the unanswered-call tracker; a failed internal handling result is logged according to the backoff policy.

A caller that disconnects while the response is being written is treated as a lost caller and logged at debug level rather than bringing down the listener.

## Configuration and Security Boundaries

Services Chat Channel reads, but does not modify, the following values:

| Value | Provider | Use |
| --- | --- | --- |
| Access token | Agent Configuration Service | Authentication credential returned to the installed chat tool |
| Machine ID | Agent Configuration Service | Identifies the client machine to the server |
| Server host | Initial Configuration Service | Forms the HTTPS server URL |
| Installed chat record | Installed Tools Service | Finds the chat tool agent and installation metadata |
| Executable path | Directory Manager plus installed tool record | Identifies the binary allowed to call the channel |
| Session state | Platform `Caller` implementation | Confirms the caller is associated with a valid session |

The service checks the caller before constructing the response. In normal operation, the binary check prevents an arbitrary local executable from using the endpoint as a credential-disclosure mechanism. `dev_mode` intentionally bypasses only the installed-binary check; the session check still runs.

The response is sent over the platform-local chat channel. The implementation does not expose a network listener or advertise a separate HTTP route.

## Platform Variants

The service is platform-neutral at the orchestration layer. The imported `Caller`, `Connection`, and `Listener` types are supplied by the platform chat-channel module, with platform-specific implementations represented in the module tree by macOS and Windows chat-channel components.

The platform layer owns the mechanics of:

- Binding and accepting the local endpoint.
- Representing the calling process or application.
- Checking the caller's session.
- Checking the caller binary.
- Writing the answer back to the caller.

Services Chat Channel owns the policy and data assembly around those primitives, including retries, time bounds, concurrency, and credential response construction.

## Operational Characteristics

| Characteristic | Behavior |
| --- | --- |
| Startup | Non-blocking; `start` spawns the service task |
| Endpoint bind retry | Three seconds after a failed bind or failed serving loop |
| Caller concurrency | Maximum of eight active caller tasks |
| Binary-check timeout | Two seconds |
| Response-write timeout | Two seconds |
| Missing credentials | No response payload is sent |
| Bind failure | Retried indefinitely with failure-log backoff |
| Caller handling failure | Isolated to the caller task when possible |
| Artifact origin | `openframe_agent_lib` from OpenFrame OSS Library |

## Testing Considerations

The session-check function is stored as a function pointer and initialized to `Caller::check_session`. Tests can replace it, which is useful for CI jobs that do not have access to a graphical session. The source file also includes a macOS-specific test module through `chat_channel_service_tests.rs` when compiled with tests on macOS.

Recommended behavioral coverage includes:

- Successful endpoint binding and response delivery.
- Retry after an endpoint bind failure.
- Rejection when session validation fails.
- Rejection when the installed chat binary is unavailable or invalid.
- Development-mode behavior with binary validation bypassed.
- Missing token or machine ID producing no answer.
- Correct HTTPS URL construction from the configured server host.
- Timeout behavior for slow binary checks and response writes.
- Concurrent callers up to the eight-caller limit.
- Recovery and suppression behavior from failure-log backoff.

## Summary

Services Chat Channel is a small but security-sensitive local integration service. It keeps a platform endpoint available, validates the installed chat process, and supplies the minimum connection settings required by that process. Its retry loop, bounded operations, concurrency limit, and failure backoff keep the channel available without allowing a stalled caller or repeated endpoint failure to destabilize the OpenFrame client.
