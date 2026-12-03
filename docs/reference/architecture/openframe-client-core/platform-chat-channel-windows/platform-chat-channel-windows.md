# Platform Chat Channel Windows

## Overview

The Platform Chat Channel Windows module provides the Windows transport used by the OpenFrame client to exchange chat-channel payloads with the installed interactive chat application. It implements a local, outbound-only Windows named-pipe server with a security descriptor that allows the Windows `SYSTEM` account to create pipe instances while permitting an interactive user to read from them.

The module is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the OpenFrame client. Its implementation is platform-specific and is paired conceptually with the macOS chat-channel implementation, while preserving Windows security and process-inspection semantics.

Source implementation: [windows.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/windows.rs).

## Responsibilities

The module has four primary responsibilities:

1. **Create a protected named-pipe listener** through `Listener::bind` and `bind_with`.
2. **Accept local chat connections** and keep a replacement pipe instance ready for the next caller.
3. **Identify the connecting process** using its process ID, Windows session ID, and executable image path.
4. **Validate the caller before responding** by rejecting session 0 and requiring the caller image to match the installed chat executable.

The module deliberately does not define the higher-level chat protocol. It transports an already-formed byte payload through the named pipe and closes the connection after the complete answer has been written.

## Architecture Overview

```mermaid
flowchart LR
    ClientService["OpenFrame Client Chat Service"] -->|"bind(endpoint)"| Listener["Windows Listener"]
    Listener -->|"create protected instance"| Pipe["Windows Named Pipe"]
    ChatApp["Installed Interactive Chat"] -->|"connect locally"| Pipe
    Pipe -->|"accept"| Connection["Accepted Connection"]
    Connection -->|"caller"| Identity["Caller Identity"]
    Identity -->|"check_session and check_binary"| Validation["Caller Validation"]
    Validation -->|"answer(payload)"| ChatApp
```

The client-side service owns the listener. The interactive chat application is the expected caller. A connection is not treated as trusted merely because it reached the pipe: the module derives identity from the pipe and validates both the Windows session and executable path before the caller is allowed to receive a response.

## Component Model

### Listener

`Listener` owns:

- `name`, the named-pipe endpoint supplied by the caller.
- `sddl`, the security descriptor used for all instances.
- `next`, the currently available `NamedPipeServer` instance.

`Listener::bind` creates the first instance with the module's fixed security descriptor. The first instance is created with Windows' first-instance flag, so binding fails if another process already owns the endpoint name. This prevents silently attaching to an existing listener.

`Listener::accept` waits asynchronously for the current instance to connect. Once connected, it creates the next instance before returning the accepted `Connection`. Replacing the current instance immediately keeps the endpoint available while the current request is being inspected and answered.

### Connection

`Connection` wraps the accepted `NamedPipeServer`. It exposes two operations:

- `caller`, which resolves the peer's process identity.
- `answer`, which writes the complete byte payload and then consumes the connection, closing the pipe.

The connection is intentionally one-shot from the module's perspective. Higher-level code is expected to perform validation and protocol handling around this lifecycle.

### Caller

`Caller` records the peer identity discovered from the pipe:

- `pid`: the Windows process identifier.
- `image`: the full process image path.
- `session`: the Windows session identifier.

It provides `check_session` and asynchronous `check_binary` validation methods, plus a display representation containing the process ID and image path for diagnostics.

## Named-Pipe Creation

The `create_instance` function configures each named-pipe server with these properties:

| Property | Behavior |
| --- | --- |
| Direction | Inbound access is disabled and outbound access is enabled. |
| Instance ownership | The first instance requires exclusive ownership of the endpoint name. |
| Remote access | Remote clients are rejected. |
| Security owner | `SYSTEM` owns the pipe security descriptor and may create instances. |
| Interactive access | An interactive user is granted read access by the SDDL policy. |
| Handle inheritance | The security attributes disable handle inheritance. |

The module uses the following SDDL policy:

```text
O:SYG:SYD:P(A;;GA;;;SY)(A;;GR;;;IU)
```

In practical terms, the descriptor makes the pipe owned by `SYSTEM`, grants `SYSTEM` generic access, and grants an interactive user read access. The pipe is therefore designed for a privileged client process to publish data to an interactive chat process, not for arbitrary processes to create or remotely access the endpoint.

### Instance Lifecycle

```mermaid
sequenceDiagram
    participant Service as "Client Chat Service"
    participant Listener as "Listener"
    participant Pipe as "Named Pipe Instance"
    participant Chat as "Interactive Chat"

    Service->>Listener: bind(endpoint)
    Listener->>Pipe: create first instance
    Chat->>Pipe: connect
    Listener->>Pipe: await connect
    Listener->>Pipe: create replacement instance
    Listener-->>Service: return Connection
    Service->>Listener: caller()
    Service->>Service: validate session and binary
    Service->>Pipe: answer(payload)
    Pipe-->>Chat: read complete payload
    Service->>Pipe: close connection
```

Creating the replacement instance after the connection is established, but before returning the connection, is important: it keeps the endpoint ready for another connection even while the current caller is being validated or served.

## Caller Identity Resolution

`Connection::caller` obtains identity from the accepted pipe handle rather than from untrusted request data:

1. It converts the named-pipe handle to a Windows `HANDLE`.
2. It calls `GetNamedPipeClientProcessId` to obtain the peer process ID.
3. It calls `GetNamedPipeClientSessionId` to obtain the session ID associated with that pipe.
4. It opens the peer process with `PROCESS_QUERY_LIMITED_INFORMATION`.
5. It wraps the process handle in an owned handle so it is closed safely.
6. It calls `QueryFullProcessImageNameW` to retrieve the full Win32 image path.
7. It returns a `Caller` containing the PID, image path, and session.

The session is read from the pipe itself. This avoids relying on a later lookup that could be confused by process-ID reuse: the session value remains associated with the accepted pipe connection.

```mermaid
flowchart TD
    Start["Accepted Pipe"] --> Pid["Read Client Process ID"]
    Pid --> Session["Read Client Session ID"]
    Session --> Open["Open Process With Limited Query Rights"]
    Open --> Image["Query Full Win32 Image Path"]
    Image --> Caller["Construct Caller"]
    Caller --> Checks["Run Session and Binary Checks"]
```

### Image-Path Buffer

The image lookup allocates a UTF-16 buffer sized to `32768` units, matching the longest path Windows can return for this API. The returned length determines which portion of the buffer is converted into a Rust `PathBuf`.

## Security Validation

### Session Validation

`Caller::check_session` rejects session `0`. Session 0 is reserved for services and non-interactive system processes on modern Windows. Rejecting it ensures that the caller is associated with an interactive user session rather than another service context.

A nonzero session ID is necessary but not sufficient. The module also validates the executable image path.

### Binary Validation

`Caller::check_binary` receives a future that resolves to the configured installed-chat path. It then:

1. Awaits the installed path provider.
2. Canonicalizes only the installed path.
3. Compares the canonical installed path with the image path reported for the caller.
4. Rejects the connection when the paths differ.

The comparison normalizes the extended Windows path prefix `\\?\\` and is case-insensitive, matching normal Windows path semantics. It compares names rather than file identity. Consequently, a hard link or another equivalent file identity is not accepted if its resolved path is not the installed chat path.

The implementation intentionally does not canonicalize the caller's image by opening it as `SYSTEM`. Doing so could allow a caller-controlled path or server to influence the resolution. Only the trusted, locally configured installed-chat path is resolved.

```mermaid
flowchart TD
    Connection["Accepted Connection"] --> Identity["Resolve PID, Session, and Image"]
    Identity --> SessionCheck{{"Interactive Session?"}}
    SessionCheck -->|"No"| RejectSession["Reject Session 0"]
    SessionCheck -->|"Yes"| Installed["Resolve Installed Chat Path"]
    Installed --> PathCheck{{"Image Matches Installed Path?"}}
    PathCheck -->|"No"| RejectBinary["Reject Uninstalled or Unexpected Binary"]
    PathCheck -->|"Yes"| Authorize["Allow Answer"]
```

## Response Handling

`Connection::answer` accepts a byte slice and uses Tokio's `write_all` to ensure the entire payload is written before the operation completes. The method consumes `self`, so the pipe is closed when the answer finishes or when the connection is dropped after an error.

This behavior gives the caller a clear framing boundary: the answer remains readable from the pipe, and connection closure marks the end of the response. The module does not append delimiters, serialize objects, or retry partial responses; those concerns belong to the higher-level chat-channel service and protocol.

## Error Handling

The module uses `anyhow::Result` and adds operation-specific context to failures. Important failure categories include:

- Endpoint creation failure, including an already-owned first instance.
- Named-pipe connection failure while accepting a caller.
- Failure to read the peer process ID or session ID.
- Failure to open the peer process.
- Failure to query the peer image path.
- Failure to resolve the installed chat path.
- Session 0 rejection.
- Executable-path mismatch.
- Failure to write the complete answer.

The contextual errors include endpoint names, process IDs, and installed paths where useful for diagnosis. The `Caller` display implementation provides a concise `pid` and image summary for logs without exposing additional process metadata.

## Integration With the OpenFrame Client

The module tree places Platform Chat Channel Windows beside the broader client platform modules and the shared Chat Channel Service. The Windows transport is therefore a platform adapter rather than an independent application service:

- The **Chat Channel Service** is responsible for coordinating chat-channel startup and higher-level behavior.
- The **Platform Chat Channel Windows** module supplies Windows listener, connection, identity, validation, and response primitives.
- The client configuration and directory services provide the endpoint and installed-chat path through the surrounding client runtime.
- The macOS chat-channel module provides the analogous platform-specific implementation for macOS.

The available component code defines the transport boundary and validation behavior, but it does not specify the concrete endpoint naming convention or the payload schema. Those values must be obtained from the calling service and configuration rather than inferred from this module.

## Operational Sequence

A typical successful interaction is:

1. The client chat service calls `Listener::bind` with a named-pipe endpoint.
2. The listener creates a protected first instance.
3. The installed interactive chat application connects locally.
4. `Listener::accept` accepts the connection and creates a replacement instance.
5. The service calls `Connection::caller`.
6. The service calls `Caller::check_session`.
7. The service calls `Caller::check_binary` with the installed-chat path provider.
8. The service constructs the response payload.
9. The service calls `Connection::answer`.
10. The chat application reads the payload until the pipe closes.

An unsuccessful interaction terminates before the answer step when the process is in session 0, the process image is not the installed chat executable, or any Windows identity lookup fails.

## Design Invariants

The implementation maintains several invariants that are important to preserve when changing the module:

- The first pipe instance must be exclusive so an existing endpoint cannot be mistaken for the client-owned listener.
- Remote clients must remain rejected.
- Pipe handles must not be inherited by child processes.
- A replacement instance must be created before the accepted connection is handed to higher-level code.
- Caller session identity must come from the accepted pipe.
- The installed path, not the caller-controlled image path, is the path that may be canonicalized.
- Session validation and binary validation must both succeed before sending a response.
- The answer must be written completely, and the connection must close afterward.

## Testing Considerations

The source declares a platform-specific test module at `windows_tests.rs`. Tests for this module should preserve the security and lifecycle guarantees rather than only checking byte transfer. Useful scenarios include:

- Binding an endpoint and accepting a local connection.
- Rejecting a second first-instance bind for the same endpoint.
- Creating the replacement instance before processing the accepted connection.
- Rejecting session 0.
- Accepting a path that differs only by Windows case or the `\\?\\` prefix.
- Rejecting a hard link or alternate path that does not match the installed path string.
- Writing and reading a complete response payload.
- Reporting useful context when process inspection or path resolution fails.

## Dependency And Ownership Summary

| Dependency or API | Role |
| --- | --- |
| Tokio named pipes | Asynchronous Windows named-pipe server and connection I/O. |
| Windows `GetNamedPipeClientProcessId` | Obtains the connecting process ID from the pipe. |
| Windows `GetNamedPipeClientSessionId` | Obtains the session associated with the pipe connection. |
| Windows `OpenProcess` | Opens the peer with limited information rights. |
| Windows `QueryFullProcessImageNameW` | Obtains the peer's executable image path. |
| `SecurityDescriptor::from_sddl` | Converts the SDDL policy into Windows security attributes. |
| `anyhow` | Adds contextual error propagation across the transport operations. |

The module is part of the `openframe_agent_lib` client artifact supplied by the OpenFrame OSS Library. In this tenant, that library is consumed at version `v0.0.5` for the client runtime, while the Maven-side OpenFrame library dependencies are version `7.0.11`.

## Summary

Platform Chat Channel Windows is a narrowly scoped security boundary and transport adapter. It exposes a local Windows named pipe, maintains a continuously available listener, derives the connecting process identity from the pipe, and authorizes responses only for an interactive process whose image path matches the installed chat executable. Its one-shot write-and-close response model leaves protocol and orchestration decisions to the surrounding OpenFrame client services while keeping Windows-specific access control and process validation in one place.
