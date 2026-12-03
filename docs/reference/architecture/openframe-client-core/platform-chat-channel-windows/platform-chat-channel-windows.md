# Platform Chat Channel Windows

The Platform Chat Channel Windows module implements the Windows-specific local transport used by the OpenFrame client to communicate with its installed interactive chat application. It creates a secured named-pipe listener, identifies the connecting process and session, validates the caller executable, and writes a complete response before closing the connection.

The implementation lives in the OpenFrame OSS Library and runs through the `openframe_agent_lib` artifact consumed by the OpenFrame client. See the verified source: [Windows chat channel implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/windows.rs).

## Purpose And Scope

The module provides these Windows primitives:

- `Listener::bind` creates the named-pipe endpoint.
- `Listener::accept` asynchronously accepts a connection and immediately provisions the next pipe instance.
- `Connection::caller` obtains the client process identifier, Windows session identifier, and executable image path.
- `Caller::check_session` rejects processes running in session 0.
- `Caller::check_binary` compares the caller image with the canonical installed-chat path.
- `Connection::answer` writes the complete response payload to the pipe.

It does not define the payload schema, choose the installed-chat path, or dispatch chat requests. Those concerns belong to the higher-level chat-channel service and client orchestration.

## Architecture Overview

```mermaid
flowchart LR
    Chat["Interactive Chat"] -->|"Named pipe connection"| Listener["Listener"]
    Listener -->|"accept()"| Connection["Connection"]
    Connection -->|"caller()"| Caller["Caller metadata"]
    Caller --> Session["Session validation"]
    Caller --> Binary["Installed binary validation"]
    Connection -->|"answer(payload)"| Chat
    Security["Windows security descriptor"] --> Listener
```

The listener is owned by the OpenFrame client process, normally running with SYSTEM privileges. The interactive chat process connects locally and receives the response over the same pipe instance.

## Named-Pipe Listener

### Binding

`Listener::bind(endpoint)` delegates to the internal `bind_with` function using the module's fixed security descriptor. Binding fails if another process already holds the endpoint name. The first pipe instance is created with `first_pipe_instance(true)`, which prevents an unrelated existing instance from being silently reused.

Pipe creation is configured with these properties:

| Property | Behavior |
| --- | --- |
| Direction | Inbound access is disabled and outbound access is enabled. |
| Remote access | Remote clients are rejected. |
| Handle inheritance | Disabled. |
| Ownership | The security descriptor assigns ownership to `SYSTEM`. |
| Authorized readers | The interactive-user group receives generic read access. |

The descriptor is `O:SYG:SYD:P(A;;GA;;;SY)(A;;GR;;;IU)`. In practical terms, SYSTEM owns the pipe and has full access, while an interactive user can read the response. The module intentionally does not grant the connecting client write access through the pipe configuration.

### Accepting Connections

`Listener::accept` awaits `NamedPipeServer::connect`. After the connection is established, it creates another pipe instance before returning the connected instance wrapped in `Connection`. Replacing `next` in this order keeps the endpoint available for a subsequent client while the current connection is handled.

```mermaid
sequenceDiagram
    participant Client as Interactive Chat
    participant Listener as Listener
    participant Pipe as Named Pipe
    Client->>Pipe: Connect to endpoint
    Listener->>Pipe: Await connect
    Pipe-->>Listener: Connected server instance
    Listener->>Pipe: Create next free instance
    Listener-->>Client: Return Connection
    Listener->>Pipe: Write response
    Pipe-->>Client: Response bytes
    Listener-->>Client: Close connection
```

## Connection Metadata And Caller Identity

A `Connection` owns a `tokio` `NamedPipeServer`. Its `caller` method uses the pipe handle itself with the Windows APIs `GetNamedPipeClientProcessId` and `GetNamedPipeClientSessionId`. Reading both values from the connected pipe ties the metadata to that connection and avoids treating a reused process identifier as sufficient identity.

The process is opened with `PROCESS_QUERY_LIMITED_INFORMATION`. The resulting owned handle is passed to `QueryFullProcessImageNameW`, which reads the full Win32 image path into a UTF-16 buffer. The buffer supports up to 32,768 UTF-16 units, matching the documented maximum path length used by this implementation.

The resulting `Caller` stores:

- `pid`: the client process identifier.
- `image`: the reported executable image path.
- `session`: the client Windows session identifier.

Its `Display` implementation reports the process identifier and image path, which is useful for diagnostics without exposing the raw pipe handle.

## Caller Validation

### Session Check

`Caller::check_session` requires a nonzero session identifier. A zero value indicates session 0, which is generally the non-interactive services session. Rejecting it prevents a service-session process from being accepted as the interactive chat client.

```mermaid
flowchart TD
    Start["Connected caller"] --> Read["Read process and session"]
    Read --> Session{"Session is nonzero?"}
    Session -->|"No"| RejectSession["Reject session 0"]
    Session -->|"Yes"| Image["Read process image"]
    Image --> Compare["Compare with installed path"]
    Compare --> Result{"Same path?"}
    Result -->|"No"| RejectBinary["Reject unexpected binary"]
    Result -->|"Yes"| Accept["Accept caller"]
```

### Binary Check

`Caller::check_binary` receives a future that resolves to the expected installed-chat path. It canonicalizes only that expected path with `tokio::fs::canonicalize`, then compares it with the image path reported for the caller.

Comparison is performed by `is_same_path`:

1. Convert both paths to lossily represented strings.
2. Remove a leading `\\?\` prefix when present.
3. Compare case-insensitively.

This is a name-based comparison rather than a file-identity comparison. Consequently, a hard link or another path referring to the same file is not treated as the installed chat unless its resolved name matches the installed path. The implementation also avoids opening the caller's executable as SYSTEM; doing so could allow a server-selected path to be inspected with elevated authority.

## Response Lifecycle

`Connection::answer` takes ownership of the connection and writes the entire byte slice with Tokio's `write_all`. Ownership ensures that the connection is closed after the method returns. The documented contract is that bytes already written remain readable by the caller after the server side closes the pipe.

The expected higher-level flow is:

1. Bind the listener to the configured endpoint.
2. Accept a connection.
3. Read and validate caller metadata.
4. Let the chat-channel service process the request.
5. Send the complete response with `answer`.
6. Allow the connection to close and continue accepting clients through the pre-created next instance.

## Security Model

The security boundary is layered rather than dependent on one check:

- The named pipe rejects remote clients.
- The security descriptor limits who can create and read pipe instances.
- The server does not enable inbound pipe access.
- The client session must be interactive rather than session 0.
- The reported caller image must match the canonical installed-chat path.
- Process inspection uses limited query rights.
- The expected path, not an attacker-controlled caller path, is canonicalized.

These checks establish that the channel is local, associated with an interactive session, and connected to the expected installed application before a response is returned.

## Error Handling

All fallible operations return `anyhow::Result`. Context is attached to operating-system and I/O failures, including pipe creation, connection acceptance, process opening, image-path lookup, installed-path resolution, and response writing. Callers should treat failures from binding, acceptance, identity checks, and writing as failed channel operations and log the attached context.

## Component Reference

| Component | Responsibility |
| --- | --- |
| `Listener` | Stores the endpoint name, security descriptor, and next available pipe instance. |
| `Listener::bind` | Creates the first named-pipe instance. |
| `Listener::accept` | Accepts one client and prepares the next instance. |
| `Connection` | Owns one connected named-pipe server. |
| `Connection::caller` | Builds caller metadata from the connected pipe and process handle. |
| `Connection::answer` | Writes the complete response and consumes the connection. |
| `Caller` | Represents the connecting process identity. |
| `Caller::check_session` | Rejects session 0. |
| `Caller::check_binary` | Validates the expected installed-chat image path. |
| `image_of` | Reads the Win32 executable image path. |
| `is_same_path` | Normalizes the path prefix and performs case-insensitive comparison. |

## Platform And Runtime Dependencies

The module is Windows-only and depends on:

- Tokio named-pipe networking and asynchronous writes.
- Windows process, pipe, handle, security, and UTF-16 path APIs.
- The library's `SecurityDescriptor::from_sddl` helper.
- Rust's Windows handle ownership types, including `OwnedHandle`.

At runtime, this library code is assembled into the OpenFrame client. The module's neighboring client services provide lifecycle orchestration and request handling; this module supplies only the Windows transport and caller-verification boundary.

## Testing Considerations

The source includes a Windows-specific test module through `windows_tests.rs`. Tests for this module should preserve the security and identity invariants rather than only checking successful writes. Important cases include:

- Binding when the endpoint is already occupied.
- Accepting multiple sequential connections while the next instance is available.
- Rejecting session 0.
- Rejecting a caller whose image path differs by executable name or location.
- Accepting case differences and the `\\?\` path prefix when they refer to the same path.
- Handling process-open and image-query failures.
- Confirming that the full response is readable after the server closes the connection.
