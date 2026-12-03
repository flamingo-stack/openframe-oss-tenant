# Platform Chat Channel Macos

Platform Chat Channel Macos provides the macOS-specific local communication channel used by the OpenFrame client to exchange data with the signed OpenFrame Chat application. It exposes a Unix domain socket, authenticates the peer through macOS audit-token and code-signing APIs, verifies that the peer is running in a graphical session, and writes a bounded response before closing the connection.

The implementation is supplied by the OpenFrame OSS Library and consumed by this repository through the `openframe_agent_lib` artifact. The documented source is [`macos.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/macos.rs).

## Responsibilities

Platform Chat Channel Macos is responsible for four concerns:

- Creating and preparing the Unix socket endpoint.
- Accepting local connections asynchronously.
- Identifying the connecting process using its audit token.
- Authorizing the peer by checking its graphical session and Apple code signature.
- Returning a byte payload and explicitly shutting down the response stream.

It does not implement chat message semantics, persistence, network transport, or application-level routing. Those responsibilities belong to the caller that supplies the socket endpoint and interprets the payload.

## Position in the Client

The module is a platform adapter under the Rust OpenFrame client. The client artifact is published as `openframe_agent_lib` version `0.0.5` in the repository ecosystem, while this module is assembled from the OpenFrame OSS Library source.

```mermaid
flowchart LR
    ChatApp["OpenFrame Chat"] -->|"Unix domain socket"| Listener["Platform Chat Channel Macos"]
    Listener --> Connection["Accepted Connection"]
    Connection --> Caller["Peer Identity"]
    Caller --> Session["Graphical Session Check"]
    Caller --> Signature["Code Signature Check"]
    Connection --> Answer["Payload Response"]
    Answer --> ChatApp
```

The macOS implementation is intentionally separate from the Windows chat-channel implementation. The two platform adapters expose comparable concepts—binding, accepting, identifying a caller, validating it, and answering—but use operating-system-specific IPC and security APIs.

## Core Components

### `bind`

`bind(endpoint: &str) -> Result<Listener>` creates a `Listener` around a Tokio `UnixListener`.

The operation performs these steps:

1. Treats `endpoint` as a filesystem path and requires it to have a parent directory.
2. Creates the parent directory if necessary with mode `0755`.
3. Confirms that the parent is a directory owned by the agent's effective user ID. The implementation expects the agent to run as root.
4. Resets the parent directory permissions to `0755`.
5. Removes a stale socket file left by an earlier agent process.
6. Binds a new Unix listener.
7. Sets the socket permissions to `0666`, allowing local users to connect.

The broad socket mode is paired with peer authorization. A successful filesystem connection is not, by itself, evidence that the peer is trusted; callers must run the `check_session` and `check_binary` checks before accepting application work.

### `accept`

Although `accept` is implemented on `Listener` rather than listed as a standalone core component, it is the receive-side operation for the module. It asynchronously waits for Tokio to accept a Unix-stream connection and wraps the stream in a `Connection`.

An accept failure is returned with the context `cannot accept a connection`.

### `caller`

`Connection::caller() -> Result<Caller>` reads the peer's audit token with `getsockopt` using `SOL_LOCAL` and `LOCAL_PEERTOKEN`. The token is stored in a `Caller` value and is later used for both session and signature checks.

The audit token also provides the process ID used by `Caller`'s display implementation. This makes diagnostic output identify the peer as `pid <number>` without trusting a process-supplied name.

### `check_session`

`Caller::check_session() -> Result<()>` converts the audit token into an audit session ID and calls macOS `SessionGetInfo`. It requires both of the following:

- The session information call succeeds.
- The session includes `SESSION_HAS_GRAPHIC_ACCESS`.

This prevents a background or non-interactive session from being treated as the graphical chat client. A failure identifies either the inability to read the audit session or the absence of graphical access.

### `check_binary`

`Caller::check_binary` performs the code-signing check on a blocking thread through `tokio::task::spawn_blocking`. Its installed-chat path parameter is intentionally unused: the signature identifies the application regardless of where it is installed.

The check creates a `SecRequirement` from the module's fixed requirement and asks Security.framework to:

1. Resolve the code object associated with the peer audit token.
2. Validate that code object against the requirement.

The requirement binds the peer to the `com.openframe.chat` identifier, Apple's generic anchor, the expected certificate characteristics, and team identifier `F7LDSU8JPJ`. This is stronger than checking only a path or process name, both of which can change when an application is relocated or replaced.

### `answer`

`Connection::answer(payload: &[u8]) -> Result<()>` writes the complete response with Tokio's `write_all` and then shuts down the stream.

The explicit shutdown is important because a child process started while the connection is open may inherit the socket. Closing the write side ensures that the client observes the end of the answer even if another process retains a file descriptor referring to the same socket.

## Connection Lifecycle

The normal lifecycle is:

```mermaid
sequenceDiagram
    participant Agent as OpenFrame Agent
    participant Socket as Unix Socket
    participant Chat as OpenFrame Chat
    participant Security as macOS Security APIs
    Agent->>Socket: bind endpoint
    Chat->>Socket: connect
    Socket-->>Agent: accepted UnixStream
    Agent->>Security: read peer audit token
    Security-->>Agent: audit token
    Agent->>Security: check audit session
    Security-->>Agent: graphical access result
    Agent->>Security: validate peer code signature
    Security-->>Agent: signature result
    Agent->>Chat: write response payload
    Agent->>Socket: shutdown stream
    Socket-->>Chat: end of response
```

Authorization should be treated as a gate between connection acceptance and application processing:

```mermaid
flowchart TD
    Start["Connection Accepted"] --> Identity["Read Peer Audit Token"]
    Identity --> Session{"Graphical Session?"}
    Session -->|"No"| RejectSession["Reject Connection"]
    Session -->|"Yes"| Signature{"Expected Code Signature?"}
    Signature -->|"No"| RejectSignature["Reject Connection"]
    Signature -->|"Yes"| Process["Process Request"]
    Process --> Respond["Write Payload and Shutdown"]
```

The diagram describes the security sequence implemented by the exposed methods. The module itself returns errors for failed checks; the surrounding service decides how those errors are logged and whether the client may retry.

## Filesystem And Socket Security

### Parent Directory

`prepare_directory` protects the socket's containing directory as follows:

- Creation uses mode `0755`.
- Existing paths must be directories.
- Ownership must match the agent's effective user ID.
- Permissions are reset to `0755` on every bind attempt.

The ownership check prevents the agent from binding inside a directory that has been substituted or is controlled by another user.

### Stale Endpoint Replacement

The bind operation removes an existing socket path before creating the listener. A missing path is normal. Other removal failures stop the operation and retain the original error context, so permission errors and unexpected filesystem conditions are not silently ignored.

### Socket Permissions

The socket itself is set to mode `0666` because connecting requires write permission. Consequently, socket mode is not the trust boundary. The trust boundary is the combination of audit-token acquisition, graphical-session validation, and code-signature validation.

## macOS Security Model

The module uses three identity signals from macOS:

| Signal | Mechanism | Purpose |
| --- | --- | --- |
| Process identity | `LOCAL_PEERTOKEN` audit token | Obtains an OS-issued identity for the connected process |
| Session state | `SessionGetInfo` and `SESSION_HAS_GRAPHIC_ACCESS` | Confirms that the peer belongs to a graphical login session |
| Application identity | Security.framework `SecCode` and `SecRequirement` | Confirms the peer is the signed OpenFrame Chat application |

The signature requirement is embedded in the client and is not derived from the installed path. This allows the chat application to be installed in different locations while preserving the same authorization rule.

## Error Handling

The implementation adds operation-specific context to failures, including:

- Missing socket parent directories.
- Failure to create, inspect, or chmod the parent directory.
- Failure to remove a stale endpoint.
- Failure to bind or accept the Unix socket.
- Failure to read the peer audit token.
- Failure to read the audit session or detect graphical access.
- Failure to parse or apply the signature requirement.
- Failure to complete the blocking signature task.
- Failure to write or close the response.

The functions return `anyhow::Result`, so higher-level client services can preserve this context while applying their own retry, logging, or user-facing behavior.

## Concurrency And Runtime Behavior

Socket acceptance and response writing are asynchronous Tokio operations. Code-signature validation is moved to `spawn_blocking` so Security.framework work does not occupy an asynchronous executor worker while the operating-system check completes.

The module does not maintain a connection pool or shared request state. Each accepted Unix stream is wrapped in a `Connection`, converted into a `Caller` for authorization, and then used to send the response. This keeps peer identity associated with the individual connection.

## Operational Considerations

- The agent must have permission to create and own the socket's parent directory.
- The agent's effective user ID must match the directory owner expected by `prepare_directory`.
- The chat application must be signed with the identity described by `CHAT_REQUIREMENT`.
- The chat process must run in a session with graphical access.
- The caller should perform both `check_session` and `check_binary` before processing a request.
- A stale socket is expected to be replaced during startup, but unrelated filesystem errors should be investigated.
- The endpoint is local IPC; network reachability is not part of this module's design.

## Testing Surface

The source declares a platform-local test module through `macos_tests.rs`, but the provided component listing does not include its test cases. The implementation's observable test surface should cover:

- Directory creation, ownership, and permission handling.
- Replacement of a stale socket.
- Successful and failed socket acceptance.
- Audit-token retrieval failures.
- Graphical-session acceptance and rejection.
- Signature acceptance and rejection.
- Complete payload writes followed by stream shutdown.

These are test concerns inferred from the module's explicit branches and system boundaries; exact test names and fixtures should be taken from the upstream test file when available.

## API Summary

| Component | Role | Execution Model |
| --- | --- | --- |
| `bind` | Prepare the endpoint and create a listener | Synchronous setup around Tokio listener creation |
| `accept` | Wait for a local peer | Asynchronous |
| `caller` | Capture the peer audit token | Synchronous system call on the connection |
| `check_session` | Require graphical session access | Synchronous macOS Security/AuthSession call |
| `check_binary` | Validate the signed chat application | Blocking system-security work spawned from async code |
| `answer` | Send and terminate a response | Asynchronous |

## Source And Ownership

Platform Chat Channel Macos is not implemented in this repository's application source. It comes from the OpenFrame OSS Library dependency and is assembled into the OpenFrame client artifact used by this repository. Refer to the verified upstream source for implementation changes, platform API details, and the macOS-specific test module:

- [OpenFrame OSS Library `macos.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/macos.rs)
