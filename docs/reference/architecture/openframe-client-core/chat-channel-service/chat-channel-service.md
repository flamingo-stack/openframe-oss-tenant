# Chat Channel Service

The Chat Channel Service is the OpenFrame client’s local handoff channel for the installed chat application. It runs in the background for the lifetime of the client process, listens on the platform chat endpoint, validates incoming callers, and returns the client credentials required to connect the chat application to the tenant server.

The implementation is provided by the `openframe_agent_lib` artifact consumed by the OpenFrame client. The source file is [`chat_channel_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/chat_channel_service.rs).

## Purpose and Scope

Chat Channel Service bridges the installed chat tool and the running OpenFrame client without exposing the credential exchange as a general network API. Its responsibilities are:

- Create and retain the service dependencies needed to identify the machine, locate the installed chat binary, and read tenant configuration.
- Start a background asynchronous listener.
- Bind the platform-specific chat endpoint and recover when the previous client process still owns it.
- Accept and process multiple callers concurrently, with a maximum of eight active callers.
- Verify the caller session and, outside development mode, verify that the caller is the installed chat binary.
- Construct a JSON-encoded `ChatSettings` response containing the access token, HTTPS server URL, and machine ID.
- Bound individual validation and response operations so a slow caller cannot block the channel indefinitely.
- Reduce repeated error logging through failure backoff.

The service does not authenticate the caller against the remote server itself. It supplies the locally configured access token and connection settings to the installed chat application, which can then use those settings for its own server interaction.

## Position in the Client

Chat Channel Service belongs to the client service layer. It depends on platform chat-channel abstractions rather than directly implementing macOS or Windows IPC behavior. The platform implementations are represented in the module tree by the macOS and Windows chat-channel modules.

Its runtime collaborators are:

| Collaborator | Role in the channel |
| --- | --- |
| `AgentConfigurationService` | Provides the access token and machine ID. |
| `InitialConfigurationService` | Provides the configured server host. |
| `InstalledToolsService` | Finds the installed chat tool by `CHAT_TOOL_AGENT_ID`. |
| `DirectoryManager` | Resolves the installed chat executable path. |
| Platform `Listener` | Binds the endpoint and accepts connections. |
| Platform `Connection` | Exposes the caller and sends the encoded answer. |
| Platform `Caller` | Checks the caller session and, in production mode, the caller binary. |
| `FailureLogBackoff` | Suppresses repetitive bind and request failures while preserving diagnostics. |

```mermaid
flowchart LR
    Client["OpenFrame Client Process"] --> Service["Chat Channel Service"]
    Service --> Listener["Platform Listener"]
    Listener --> Chat["Installed Chat Application"]
    Service --> AgentConfig["Agent Configuration Service"]
    Service --> InitialConfig["Initial Configuration Service"]
    Service --> Tools["Installed Tools Service"]
    Service --> Directories["Directory Manager"]
    Listener --> Mac["macOS Chat Channel"]
    Listener --> Windows["Windows Chat Channel"]
```

## Public API

### `ChatChannelService`

`ChatChannelService` is a cloneable service object containing the configuration and dependencies required by the listener. The clone implementation allows the service to move an owned copy into the Tokio task that runs the background loop and into each caller task.

The service stores an injectable `check_session` function. Production construction uses `Caller::check_session`; tests can replace the function so environments without graphical-session access can exercise the service behavior.

### `new`

`new` accepts the four client services used to assemble the answer and validate the installed chat binary, plus a `dev_mode` flag:

- `agent_configuration_service`
- `initial_configuration_service`
- `installed_tools_service`
- `directory_manager`
- `dev_mode`

The endpoint is initialized from the shared `openframe_common::chat_channel::ENDPOINT` constant. The constructor does not bind or spawn anything; it only creates the service state.

### `start`

`start` clones the service and spawns its asynchronous `run` loop with Tokio. It returns immediately and leaves the listener running in the background for the lifetime of the spawned task.

## Listener Lifecycle

The listener lifecycle is deliberately self-healing. `run` repeatedly attempts to bind the configured endpoint. A successful bind resets the bind-failure backoff and enters `serve`. If binding or serving fails, the service records the failure, emits a rate-controlled warning, waits three seconds, and tries again.

The retry delay is represented by `BIND_RETRY`. This handles transient conditions such as the previous agent process still holding the endpoint.

```mermaid
stateDiagram-v2
    [*] --> Binding
    Binding --> Serving: bind succeeds
    Binding --> Waiting: bind fails
    Serving --> Binding: listener or accept fails
    Waiting --> Binding: three-second delay expires
    Serving --> Serving: caller handled
```

A successful bind logs that the chat channel is listening. A failed bind does not terminate the client service; it becomes a recoverable condition.

## Caller Acceptance and Concurrency

`serve` owns the bound listener and accepts connections in a loop. Each accepted connection consumes one permit from a Tokio semaphore. The semaphore has `MAX_CALLERS` permits, so at most eight caller tasks can be active concurrently.

The service stores caller tasks in a `JoinSet`. Before spawning a new task, it collects completed tasks and logs task-level failures. When a caller finishes, its permit is released, allowing another caller to proceed.

This design provides two protections:

1. Several callers can be checked and answered at the same time.
2. A caller that is slow or loops does not permanently prevent all other callers from being served, provided capacity remains.

```mermaid
flowchart TD
    Accept["Accept Connection"] --> Permit["Acquire Caller Permit"]
    Permit --> Spawn["Spawn Caller Task"]
    Spawn --> Handle["Validate and Answer Caller"]
    Handle --> Outcome["Record Outcome"]
    Outcome --> Release["Release Permit"]
    Release --> Accept
```

If `listener.accept` fails, `serve` returns the error to `run`. The outer loop then retries the bind after the configured delay.

## Caller Validation

Each caller is processed by `handle` in the following order:

1. Extract the platform `Caller` from the accepted `Connection`.
2. Check the caller session through the injectable session-check function.
3. If development mode is disabled, locate the installed chat executable and ask the caller abstraction to verify that binary within `STEP_BOUND`.
4. Read the current answer data.
5. If credentials are incomplete, finish without sending a response.
6. Otherwise, send the serialized settings with a two-second timeout.

The session check runs for every caller. Development mode skips the installed-binary check, but it does not skip the session check.

The installed binary is resolved by finding the installed tool identified by `CHAT_TOOL_AGENT_ID`, obtaining its installation executable path, and passing that path through `DirectoryManager::get_tool_executable_path`. If no chat tool is installed, validation fails and the caller is refused.

```mermaid
sequenceDiagram
    participant Chat as Installed Chat
    participant Listener as Platform Listener
    participant Service as Chat Channel Service
    participant Tools as Installed Tools Service
    participant Config as Configuration Services

    Chat->>Listener: Connect to chat endpoint
    Listener-->>Service: Accepted connection
    Service->>Service: Check caller session
    Service->>Tools: Locate installed chat
    Tools-->>Service: Executable path
    Service->>Service: Check caller binary
    Service->>Config: Read token, machine ID, and server host
    Config-->>Service: Chat settings inputs
    Service-->>Chat: JSON ChatSettings
```

## Response Construction

`answer` obtains three values:

- The access token from `AgentConfigurationService::get_access_token`.
- The machine ID from `AgentConfigurationService::get_machine_id`.
- The server host from `InitialConfigurationService::get_server_url`.

If the access token or machine ID is empty, `answer` returns `None`. This is treated as a temporary unavailable state rather than a caller error: the service logs at debug level and waits for a later caller attempt.

When both required identity values are present, the service builds `ChatSettings` with:

- `token`: the current agent access token.
- `server_url`: the configured host prefixed with `https://`.
- `machine_id`: the persisted machine identifier.

The settings are serialized with `serde_json::to_vec` and sent as the connection response. The source code does not document a separate response envelope or application-level status code; the platform connection abstraction carries the serialized payload.

```mermaid
flowchart TD
    Start["Answer Request"] --> Token["Read Access Token"]
    Token --> Machine["Read Machine ID"]
    Machine --> Complete{"Credentials complete?"}
    Complete -->|"No"| Empty["Return no answer"]
    Complete -->|"Yes"| Host["Read server host"]
    Host --> Settings["Build ChatSettings"]
    Settings --> Serialize["Serialize as JSON bytes"]
    Serialize --> Send["Send through Connection"]
```

## Timeouts and Failure Handling

The service uses a two-second `STEP_BOUND` for operations that interact with a caller:

- Installed-binary validation is wrapped in a timeout.
- Sending the answer is wrapped in a timeout.

A timeout during validation becomes a caller-handling error and is logged through the unanswered-caller backoff. A timeout while sending is treated as a lost caller and returns `Ok(false)`, because the service cannot know whether the caller disconnected before receiving the response.

The result returned by `handle` has three practical meanings:

| Result | Meaning |
| --- | --- |
| `Ok(true)` | The caller received the complete answer. |
| `Ok(false)` | No answer was sent, either because credentials were not ready or the caller was lost. |
| `Err(error)` | The caller could not be validated or the answer could not be constructed. |

Bind failures and caller-processing failures use separate `FailureLogBackoff` instances. This keeps a noisy caller population from affecting bind diagnostics and prevents repeated transient failures from flooding logs. Successful binds reset the bind failure state, and successfully answered callers reset the unanswered-caller state.

## Security and Trust Boundaries

The service protects the local credential handoff with two checks:

- The platform session check confirms that the connection originates from an eligible local user session.
- In non-development mode, the platform caller verifies the installed chat executable.

The response contains an access token, so the channel should be treated as a privileged local boundary. The service does not log the token or the serialized payload. It logs endpoint state, caller identity information supplied by the platform abstraction, and high-level success or failure messages.

Development mode intentionally relaxes binary verification. It should therefore be treated as a development and test configuration, not as equivalent to production caller validation.

## Operational Behavior

### Startup

The owning client starts the service by calling `ChatChannelService::start`. Startup is non-blocking because the listener runs in a spawned Tokio task. The service may not be bound immediately after `start` returns; callers should tolerate the short initialization window.

### Endpoint Ownership

Only one listener can bind the endpoint at a time. If an earlier client process has not released it, the service logs a rate-controlled warning and retries after three seconds. Once the endpoint becomes available, the same service instance begins serving without external intervention.

### Configuration Readiness

The listener can be active before the agent token or machine ID is available. In that state, caller validation can succeed but `answer` returns no payload. This allows the client to start the channel early while authentication or registration completes, without sending incomplete settings.

### Capacity

The eight-permit limit is a bounded resource, not a queue-size guarantee. Accepted callers consume permits and are processed as tasks. The implementation does not define a separate application-level queue or a caller retry protocol; callers that time out or disconnect must retry according to their own behavior.

## Process Summary

```mermaid
flowchart LR
    Start["Service start"] --> Spawn["Spawn background run loop"]
    Spawn --> Bind["Bind platform endpoint"]
    Bind -->|"Failure"| Retry["Back off for three seconds"]
    Retry --> Bind
    Bind -->|"Success"| Accept["Accept callers"]
    Accept --> Check["Check session and binary"]
    Check -->|"Rejected"| Log["Record rate-controlled failure"]
    Check -->|"Accepted"| Read["Read token, host, and machine ID"]
    Read --> Ready{"Settings ready?"}
    Ready -->|"No"| Wait["Return without answer"]
    Ready -->|"Yes"| Reply["Send JSON settings"]
    Log --> Accept
    Wait --> Accept
    Reply --> Accept
```

## Testing Seams

The implementation includes platform-conditional tests in `chat_channel_service_tests.rs` for macOS. The injectable `check_session` function is the primary explicit seam for tests running without graphical access. The endpoint is also stored as a field and initialized from the shared endpoint constant, allowing the service’s endpoint configuration to be controlled by test construction within the module.

Tests and maintainers should focus on these behaviors:

- Binding retries after endpoint ownership or listener errors.
- Concurrent caller handling never exceeds eight active callers.
- Session rejection prevents an answer from being sent.
- Production mode rejects a caller whose binary is not the installed chat executable.
- Development mode skips binary verification while retaining session verification.
- Missing token or machine ID produces no payload.
- A complete configuration produces HTTPS `ChatSettings` JSON.
- Slow validation and response writes are bounded by two seconds.
- Caller failures are logged with backoff rather than on every repetition.

## Component Reference

| Component | Responsibility |
| --- | --- |
| `ChatChannelService` | Owns dependencies and coordinates the listener lifecycle. |
| `new` | Creates a configured service without starting it. |
| `start` | Spawns the background listener loop. |
| `run` | Rebinds and retries the listener for the process lifetime. |
| `serve` | Accepts callers and limits concurrency. |
| `handle` | Validates one caller and optionally sends one answer. |
| `check` | Performs session and production binary checks. |
| `installed_chat` | Resolves the installed chat executable. |
| `answer` | Builds and serializes the chat connection settings. |

All implementation details in this document are based on the `chat_channel_service.rs` source linked above and the module relationships provided for the OpenFrame client.