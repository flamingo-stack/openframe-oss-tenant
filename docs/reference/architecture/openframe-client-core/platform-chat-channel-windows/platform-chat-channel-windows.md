# Platform Chat Channel Windows

The Platform Chat Channel Windows module implements the Windows transport used by the OpenFrame client to exchange a request and response with the installed interactive chat application. It is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside the client process provided by OpenFrame OSS Tenant.

The module uses a local Windows named pipe rather than a network socket. A SYSTEM-owned listener accepts a connection, identifies the connecting process, validates its Windows session and executable path, and writes the complete response before closing the pipe.

Source implementation: [windows.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/windows.rs).

## Purpose and Responsibilities

The Platform Chat Channel Windows module is responsible for:

- Creating a named-pipe listener for the chat endpoint.
- Restricting pipe creation and access with a Windows security descriptor.
- Accepting successive local client connections without a listening gap.
- Identifying the connecting process by process ID, session ID, and executable image path.
- Rejecting callers running in session 0.
- Comparing the caller image with the canonical installed chat executable path.
- Writing a complete response payload and closing the connection.

It does not define the chat protocol payload, persist chat state, or perform application-level authorization. Those concerns belong to the service and message layers that invoke this platform transport.

## Position in the Client

The module is part of the Windows-specific platform layer of the OpenFrame client. The broader client contains a chat-channel service that selects and starts a platform transport. On Windows, that service uses the listener and connection types implemented here.

The module is consumed at runtime through the `openframe_agent_lib` dependency, pinned by OpenFrame OSS Tenant to version `v0.0.5` of the `openframe_agent_lib` Cargo artifact. The implementation itself is maintained in the OpenFrame OSS Library repository rather than in the tenant repository.

```mermaid
flowchart LR
    ChatService["Chat Channel Service"] --> WindowsChannel["Platform Chat Channel Windows"]
    WindowsChannel --> NamedPipe["Windows Named Pipe"]
    NamedPipe --> ChatApp["Installed Interactive Chat Application"]
    WindowsChannel --> ProcessChecks["Caller Process Validation"]
    ProcessChecks --> WindowsSecurity["Windows Process and Session APIs"]
```

## Architecture Overview

The module has four principal responsibilities represented by its public types and functions:

| Element | Responsibility |
| --- | --- |
| `Listener` | Owns the named-pipe endpoint and the next available server instance. |
| `Listener::bind` | Creates the first named-pipe instance and claims the endpoint. |
| `Listener::accept` | Waits for one client, provisions the next instance, and returns a connection. |
| `Connection` | Wraps an accepted named-pipe server instance. |
| `Connection::caller` | Extracts caller identity and resolves the caller executable image. |
| `Connection::answer` | Writes the response bytes and completes the connection. |
| `Caller` | Holds the caller process ID, image path, and session ID. |
| `Caller::check_session` | Ensures the caller is not running in session 0. |
| `Caller::check_binary` | Ensures the caller image matches the installed chat executable. |

The lower-level `create_instance` helper configures each pipe with the same security and transport properties. The `image_of` and `is_same_path` helpers isolate executable-path lookup and Windows path comparison.

## Named-Pipe Security Model

The listener uses the security descriptor `O:SYG:SYD:P(A;;GA;;;SY)(A;;GR;;;IU)`:

- The owner and group are `SYSTEM`.
- `SYSTEM` receives full access.
- An interactive user receives read access.
- The descriptor is protected from inheritance through the explicit security attributes used during pipe creation.

The pipe is configured to accept inbound connections and provide outbound access for responses. Remote clients are rejected, and the first instance is marked as the first pipe instance so another process cannot silently claim the endpoint.

```mermaid
flowchart TD
    Bind["Bind Named Pipe"] --> Descriptor["Apply SYSTEM-Owned Security Descriptor"]
    Descriptor --> Options["Configure Pipe Options"]
    Options --> LocalOnly["Reject Remote Clients"]
    Options --> FirstOnly["Claim First Pipe Instance"]
    Options --> Direction["Inbound Connection and Outbound Response"]
    LocalOnly --> Ready["Listener Ready"]
    FirstOnly --> Ready
    Direction --> Ready
```

### Security Boundary

The listener runs with sufficient privilege to create the protected pipe and inspect the connecting process. The caller is not trusted solely because it connected successfully. The caller must pass both checks exposed by `Caller`:

1. `check_session` rejects session `0`, which represents a non-interactive service session.
2. `check_binary` compares the caller's reported image path with the canonical path of the installed chat executable.

This design avoids opening the caller's executable as SYSTEM. Instead, the operating system reports the image associated with the pipe connection, while only the known installed path is canonicalized by the client.

## Connection Lifecycle

`Listener::bind` creates one server instance. `Listener::accept` waits for that instance to connect. Immediately after the connection succeeds, it creates a replacement instance before returning the accepted connection. This keeps an available instance registered under the endpoint while the current request is being validated and answered.

```mermaid
stateDiagram-v2
    [*] --> Bound
    Bound --> Waiting: accept()
    Waiting --> Connected: client connects
    Connected --> ReplacementReady: create next pipe instance
    ReplacementReady --> Validating: return Connection
    Validating --> Answering: caller checks pass
    Validating --> Rejected: caller check fails
    Answering --> Closed: write payload completes
    Rejected --> Closed: connection dropped
    Closed --> Waiting: accept next connection
```

### Binding

`Listener::bind(endpoint)` delegates to the internal binding operation with the module's fixed security descriptor. The first pipe instance is created with `first_pipe_instance(true)`. If another process already owns the endpoint, creation fails and the caller receives an error with endpoint context.

### Accepting

`Listener::accept` awaits `NamedPipeServer::connect`. A failed connection is reported as `cannot accept a connection`. Once connected, the listener creates another named-pipe server with `first_pipe_instance(false)` and replaces the previous `next` instance. The accepted server is returned inside a `Connection`.

The replacement-first behavior is important: a slow caller validation or response does not prevent a new client from reaching the listener endpoint.

### Answering

`Connection::answer` takes ownership of the connection and writes the entire byte slice with Tokio's `write_all`. The method then returns, allowing the connection to close when the owned pipe is dropped. The implementation intentionally treats the response as one complete payload; it does not expose streaming or partial-response semantics.

## Caller Identification and Validation

`Connection::caller` derives caller identity directly from the named pipe handle:

1. Convert the Tokio pipe handle into a Windows `HANDLE`.
2. Call `GetNamedPipeClientProcessId` to obtain the process ID.
3. Call `GetNamedPipeClientSessionId` to obtain the session ID associated with that pipe.
4. Open the process with `PROCESS_QUERY_LIMITED_INFORMATION`.
5. Call `QueryFullProcessImageNameW` to obtain the Win32 image path.
6. Return a `Caller` containing the process ID, image path, and session ID.

The session ID is read from the pipe itself, reducing the risk that a reused process ID could be associated with a different session. The process handle is wrapped in `OwnedHandle`, so it is closed safely when no longer needed.

```mermaid
sequenceDiagram
    participant Service as Chat Channel Service
    participant Listener as Windows Listener
    participant Pipe as Named Pipe
    participant Windows as Windows APIs
    participant Chat as Interactive Chat Application

    Service->>Listener: accept()
    Listener->>Pipe: await client connection
    Chat->>Pipe: connect
    Pipe-->>Listener: connected pipe handle
    Listener->>Pipe: create replacement instance
    Service->>Listener: caller()
    Listener->>Windows: read client process ID and session ID
    Windows-->>Listener: process identity
    Listener->>Windows: open process and query image path
    Windows-->>Listener: executable path
    Service->>Listener: check_session()
    Service->>Listener: check_binary(installed path)
    Service->>Listener: answer(payload)
    Listener->>Pipe: write complete response
    Pipe-->>Chat: response bytes
```

### Session Check

`Caller::check_session` requires a nonzero session ID. A zero session indicates a service or system session rather than an interactive user session, so the check fails with `it runs in session 0`.

### Binary Check

`Caller::check_binary` accepts a future that resolves to the expected installed chat path. It canonicalizes that expected path with Tokio filesystem operations and compares it with the image path reported by Windows.

The comparison performed by `is_same_path`:

- Removes a leading `\\?\` prefix when present.
- Converts both paths to strings using lossy UTF-16-to-string conversion already provided by the Windows API wrapper.
- Compares paths case-insensitively, matching Windows path semantics.

The check compares path names, not file identity. Consequently, a hard link or another file presented under a different path does not satisfy the installed-path check. The implementation deliberately canonicalizes only the known installed path; it does not open the caller's executable as SYSTEM.

## Error Handling

The module uses `anyhow::Result` and adds operation-specific context at Windows and asynchronous boundaries. Important failure points include:

| Operation | Failure Meaning |
| --- | --- |
| `bind` | The endpoint cannot be claimed or its security descriptor cannot be applied. |
| `accept` | The named pipe cannot complete a client connection. |
| `caller` | The process ID, session ID, process handle, or image path cannot be read. |
| `check_session` | The caller is running in session 0. |
| `check_binary` | The expected installed path cannot be resolved or does not match the caller image. |
| `answer` | The response cannot be written completely. |

A failed caller check should be treated as a rejected chat connection. A failed bind or accept operation affects the availability of the chat channel and should be surfaced to the owning service for logging or retry policy.

## Concurrency and Resource Ownership

The listener owns exactly one pending server instance in its `next` field. Acceptance requires mutable access to the listener, which serializes replacement of the pending instance. Each accepted connection is moved into a `Connection`, preventing the listener from accidentally reusing it while the response is being written.

The implementation uses Tokio for asynchronous pipe connection and response writes. Windows process handles are represented by `OwnedHandle`, and the named-pipe server is owned by `Connection`; both choices provide deterministic cleanup through Rust ownership.

The module does not contain an explicit timeout, retry loop, request-size limit, or response framing layer. Those policies must be supplied by the surrounding chat-channel service or protocol implementation.

## End-To-End Processing Flow

The normal processing sequence is:

1. The platform chat service chooses the Windows implementation.
2. The listener binds the configured named-pipe endpoint.
3. The listener waits for an interactive chat process to connect.
4. The listener immediately provisions the next pipe instance.
5. The service obtains the caller process identity.
6. The service rejects session 0 callers.
7. The service resolves the installed chat executable and validates the caller image path.
8. The service handles the chat request outside this transport module.
9. The connection writes the complete response.
10. Ownership cleanup closes the pipe and the listener accepts the next client.

```mermaid
flowchart TD
    Start["Start Windows Chat Channel"] --> Bind["Bind Named Pipe"]
    Bind --> Wait["Wait for Client"]
    Wait --> Accept["Accept Connection"]
    Accept --> Replace["Create Replacement Instance"]
    Replace --> Identity["Read PID, Session, and Image"]
    Identity --> Session{"Interactive Session?"}
    Session -->|"No"| Reject["Reject Connection"]
    Session -->|"Yes"| Binary{"Installed Binary?"}
    Binary -->|"No"| Reject
    Binary -->|"Yes"| Handle["Handle Chat Request"]
    Handle --> Answer["Write Complete Answer"]
    Answer --> Close["Close Connection"]
    Reject --> Close
    Close --> Wait
```

## Public API Summary

### `Listener`

Represents a Windows named-pipe listener.

- `bind(endpoint: &str) -> Result<Self>` creates the protected first pipe instance.
- `accept(&mut self) -> Result<Connection>` waits for one connection and prepares the next instance.

### `Connection`

Represents one accepted named-pipe connection.

- `caller(&self) -> Result<Caller>` resolves process and session identity.
- `answer(self, payload: &[u8]) -> Result<()>` writes the complete response and consumes the connection.

### `Caller`

Represents the process connected to a pipe.

- `check_session(&self) -> Result<()>` rejects session 0.
- `check_binary(&self, installed_chat) -> Result<()>` validates the caller image against the installed chat path.
- Display formatting reports the process ID and image path for diagnostics.

## Operational Considerations

- The endpoint must be unique and available when the listener starts.
- The process must have permission to create the SYSTEM-owned pipe and inspect the caller with limited query information.
- The expected installed chat path should describe the actual installation location, because validation is path-based.
- The interactive chat application must connect from a nonzero Windows session.
- The surrounding service should define cancellation and timeout behavior for clients that connect but do not complete the request.
- Diagnostics should preserve the contextual errors returned by the module, especially endpoint, process ID, and installed-path details.

## Scope Boundaries

The Platform Chat Channel Windows module provides transport and caller validation only. It does not implement:

- Chat commands or response schemas.
- Authentication tokens or tenant authorization.
- Client registration and configuration.
- Logging shipment or metrics publication.
- Windows service installation or lifecycle management.
- Cross-platform behavior for macOS or Unix systems.

Those concerns remain in the surrounding OpenFrame client services and platform modules. This module's platform-specific contract is the secure local handoff between the Windows client process and the installed interactive chat application.
