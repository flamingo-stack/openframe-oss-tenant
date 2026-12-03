# Platform Chat Channel Macos

## Overview

The Platform Chat Channel Macos module provides the macOS local IPC boundary between the OpenFrame client and OpenFrame Chat. It binds a Unix domain socket, accepts local connections, identifies the connecting process through its audit token, and validates the peer's graphical session and Apple code signature.

The implementation comes from OpenFrame OSS Library and is assembled into the `openframe_agent_lib` client artifact. In this repository it runs as part of the `openframe-client` service. The verified source is [macos.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/macos.rs).

## Responsibilities

- Create and secure the parent directory for a Unix socket endpoint.
- Remove a stale socket and bind a Tokio Unix listener.
- Accept connections and retrieve the peer's kernel audit token.
- Require graphical-session access before processing a peer.
- Validate the connecting process against the OpenFrame Chat signing requirement.
- Write response bytes and explicitly terminate the response stream.

The module is a transport and authorization boundary. It does not define the application payload format or higher-level chat routing.

## Architecture Overview

The implementation centers on three types. `Listener` owns the server socket, `Connection` owns one accepted stream, and `Caller` retains the peer audit token used for authorization.

```mermaid
flowchart LR
    Chat["OpenFrame Chat"] --> Listener["Listener"]
    Listener --> Connection["Connection"]
    Connection --> Caller["Caller"]
    Caller --> Session["macOS audit session"]
    Caller --> Signature["macOS code signature"]
    Connection --> Response["Response bytes"]
```

## Core Types and Operations

### Listener

`Listener` wraps `tokio::net::UnixListener`.

- `bind(endpoint)` prepares the endpoint directory, removes an old socket file when present, binds the listener, and sets socket permissions.
- `accept()` asynchronously returns the next accepted `Connection`.

The bind operation is intentionally able to recover from a socket left by an earlier agent process.

### Connection

`Connection` wraps `tokio::net::UnixStream`.

- `caller()` reads `LOCAL_PEERTOKEN` with `getsockopt` and returns a `Caller`.
- `answer(payload)` writes the complete payload and shuts down the stream.

The shutdown is significant because a child process that inherited the socket could otherwise keep the peer from seeing the end of the response.

### Caller

`Caller` stores the peer's `audit_token_t`.

- `check_session()` resolves the audit session and requires graphical access.
- `check_binary(installed_chat)` validates the peer's code signature in a blocking task. The future argument is not used because the signature identifies the process independently of its installation path.
- Its display implementation reports the peer process ID for diagnostics.

### Private Helpers

- `prepare_directory(dir)` creates or validates the endpoint directory and applies ownership and permission checks.
- `has_graphic_access(attributes)` tests the `SESSION_HAS_GRAPHIC_ACCESS` bit.
- `check_signature(token, requirement)` uses the Security framework to validate the connecting process.

## Endpoint Preparation and Binding

`Listener::bind` performs these steps:

1. Interpret the endpoint as a filesystem path and require a parent directory.
2. Create the parent directory with mode `0755` when needed.
3. Verify that the parent is a directory owned by the agent's effective user ID.
4. Reset the directory mode to `0755`.
5. Remove an existing socket file, ignoring only a not-found result.
6. Bind the Tokio Unix listener.
7. Set the socket mode to `0666` so local users can connect.

The socket mode allows connection attempts; it is not the authorization decision. Peer checks provide the application-level trust boundary.

```mermaid
flowchart TD
    Start["Bind endpoint"] --> Parent["Resolve parent directory"]
    Parent --> Prepare["Create or validate directory"]
    Prepare --> Owner{"Owner and directory valid?"}
    Owner -->|"No"| Fail["Return error"]
    Owner -->|"Yes"| Remove["Remove stale socket"]
    Remove --> Bind["Bind Unix listener"]
    Bind --> Mode["Set socket mode to 0666"]
    Mode --> Ready["Return Listener"]
```

The directory ownership check is especially important because the agent is expected to run as root. It prevents use of a directory replaced by an untrusted owner.

## Connection and Authorization Flow

A connection is not trusted solely because it arrived through the local socket. The owning chat-channel workflow should extract the caller and perform authorization before handling privileged requests.

```mermaid
sequenceDiagram
    participant Chat as OpenFrame Chat
    participant Listener as Listener
    participant Connection as Connection
    participant Caller as Caller
    participant MacOS as macOS Security APIs
    Chat->>Listener: Connect to Unix socket
    Listener->>Connection: Accept Unix stream
    Connection->>MacOS: Read LOCAL_PEERTOKEN
    MacOS-->>Connection: Return audit token
    Connection->>Caller: Create caller context
    Caller->>MacOS: Check graphical audit session
    MacOS-->>Caller: Return session attributes
    Caller->>MacOS: Check guest code signature
    MacOS-->>Caller: Return signature result
    Caller-->>Connection: Authorization result
    Connection->>Chat: Write response payload
    Connection->>Chat: Shut down response stream
```

## Graphical Session Check

`Caller::check_session` converts the audit token to an audit session identifier using `audit_token_to_asid`. It then calls the macOS `SessionGetInfo` API and requires the `SESSION_HAS_GRAPHIC_ACCESS` attribute.

This ensures that the peer belongs to a graphical user session rather than merely being a local process. Failures distinguish an unreadable audit session from a session that lacks graphical access, and include the native status code where available.

## Code-Signature Check

`Caller::check_binary` runs `check_signature` through Tokio's blocking worker pool so Security framework work does not block the asynchronous runtime.

The requirement is:

```text
identifier "com.openframe.chat" and anchor apple generic and certificate 1[field.1.2.840.113635.100.6.2.6] and certificate leaf[field.1.2.840.113635.100.6.1.13] and certificate leaf[subject.OU] = "F7LDSU8JPJ"
```

It verifies the application identifier, Apple signing anchor, expected certificate markers, and the expected Apple team organization unit. The peer audit token is converted to `CFData` and supplied to `SecCode::copy_guest_with_attribues`. The resulting guest code object is checked with `SecCode::check_validity`.

This validates the process that actually connected rather than trusting a path supplied by the caller.

## Response Semantics

`Connection::answer` uses `write_all`, then calls `shutdown`. A successful operation therefore writes the supplied byte slice and explicitly marks the response complete. The module does not serialize or deserialize messages; higher-level code supplies and interprets the payload.

## Error Handling

The module returns `anyhow::Result` values with contextual errors. Important failure categories include:

- Missing or invalid endpoint directory.
- Directory ownership or permission failure.
- Failure to remove a stale socket.
- Socket bind, accept, or response-write failure.
- Failure to read the peer audit token.
- Unreadable audit session or absent graphical access.
- Invalid signature requirement, unavailable guest code, or signature mismatch.

A failed authorization check should reject the peer, while bind and accept failures indicate channel availability problems.

## Security Properties

Platform Chat Channel Macos combines filesystem, kernel, session, and signing controls:

1. The endpoint directory must be owned by the agent and have controlled permissions.
2. A stale socket is removed before binding.
3. Peer identity comes from the kernel audit token rather than caller-supplied metadata.
4. The peer must have graphical-session access.
5. The connecting process must satisfy the OpenFrame Chat signing requirement.
6. Response completion is explicit through stream shutdown.

The `0666` socket mode should therefore be understood as transport accessibility, not authentication.

## Operational Considerations

### Startup

The owning chat-channel service should call `Listener::bind` before accepting requests. A stale endpoint is recoverable when it can be removed. Any other removal error should stop startup rather than leave the service using an unknown endpoint state.

### Runtime

The owning service should obtain a `Caller` immediately after accepting a connection and run the session and binary checks before processing privileged requests. The caller's process ID is available for diagnostic logging.

### Platform Scope

This module is macOS-specific. It links the `Security` and `bsm` frameworks and uses Unix file-descriptor and socket APIs. The Windows chat-channel implementation is a separate platform adapter and is not part of this module.

## Component Reference

| Component | Role |
| --- | --- |
| `Listener::bind` | Creates the endpoint and listener. |
| `Listener::accept` | Accepts and wraps an incoming stream. |
| `Connection::caller` | Extracts the peer audit token. |
| `Connection::answer` | Writes and terminates a response. |
| `Caller::check_session` | Requires a graphical audit session. |
| `Caller::check_binary` | Verifies the connecting process signature. |
| `prepare_directory` | Enforces directory ownership and permissions. |
| `check_signature` | Performs Security framework validation. |

## Source and Ownership

Platform Chat Channel Macos is implemented in OpenFrame OSS Library and assembled into the `openframe_agent_lib` client artifact. OpenFrame OSS Tenant runs that client functionality as part of its `openframe-client` service. Refer to [the verified macOS implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/macos.rs) for source-level details.

## Summary

Platform Chat Channel Macos is a focused, security-sensitive macOS IPC adapter. It binds a controlled Unix socket, derives peer identity from the kernel audit token, requires graphical-session access, validates the signed OpenFrame Chat process, and explicitly terminates responses. Higher-level chat routing and message semantics remain outside the module.