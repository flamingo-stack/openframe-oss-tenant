# Platform Chat Channel Macos

The Platform Chat Channel Macos module provides the macOS local inter-process communication channel used by the OpenFrame client to communicate with the graphical chat application. It combines a filesystem-backed Unix domain socket with macOS audit-token inspection, login-session checks, and code-signature validation.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs as part of the OpenFrame client. The source implementation is [macos.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/chat_channel/macos.rs).

## Purpose And Scope

Platform Chat Channel Macos is responsible for four related concerns:

- Creating a predictable Unix socket endpoint for the agent.
- Accepting local chat connections asynchronously.
- Identifying the connecting process through its macOS audit token.
- Verifying that the caller has a graphical session and is the signed OpenFrame chat application before the agent trusts the connection.

The module transports opaque byte payloads. It does not define a chat message schema, persist messages, or implement application-level routing. Higher-level client services determine the endpoint and payload semantics.

## Architectural Position

The module is a platform adapter below the client’s chat-channel service. The service starts the channel and consumes accepted connections, while this module supplies macOS-specific transport and identity checks. The Windows chat-channel implementation is a separate platform adapter and is not used by this module.

```mermaid
flowchart TD
    ChatService["Chat Channel Service"] -->|"starts and uses"| MacosChannel["Platform Chat Channel Macos"]
    MacosChannel -->|"binds and accepts"| UnixSocket["macOS Unix Domain Socket"]
    MacosChannel -->|"reads peer identity"| AuditToken["Peer Audit Token"]
    AuditToken --> Session["Graphical Session Check"]
    AuditToken --> Signature["Chat Code-Signature Check"]
    Session --> Decision{{"Caller trusted?"}}
    Signature --> Decision
    Decision -->|"yes"| Payload["Read or Write Payload"]
    Decision -->|"no"| Reject["Return Validation Error"]
```

## Core Components

### Listener

`Listener` wraps Tokio’s `UnixListener` and exposes the server side of the channel.

- `bind(endpoint: &str) -> Result<Listener>` prepares the endpoint directory, removes a stale socket file, binds a new Unix listener, and sets the socket mode to `0666`.
- `accept(&mut self) -> Result<Connection>` waits asynchronously for one client connection and wraps it in `Connection`.

`Listener` is not listed as a requested public core component, but it is the transport object used by the public `bind` and `accept` operations.

### `bind`

`bind` performs endpoint preparation in a deliberate order:

1. Treats the supplied endpoint as a filesystem path.
2. Requires the path to have a parent directory.
3. Creates the parent directory with mode `0755` when needed.
4. Verifies that the parent is a directory owned by the effective agent user.
5. Resets the parent directory mode to `0755`.
6. Removes a previous socket file, ignoring only a missing-file error.
7. Creates the Unix listener.
8. Sets the socket mode to `0666` so local users can connect.

The ownership check is important because the agent normally runs as root. It prevents the agent from placing a broadly accessible socket in a directory controlled by another owner.

### `accept`

`accept` awaits the next Unix socket connection and returns a `Connection`. Transport-level acceptance is intentionally separate from caller validation: a connection can be accepted before its audit token, session, and signature are checked.

### Connection And `caller`

`Connection::caller` obtains the peer’s `LOCAL_PEERTOKEN` socket option with `getsockopt`. It stores the resulting `audit_token_t` representation in `Caller`.

The audit token is the bridge between the Unix socket connection and macOS security APIs. It supplies:

- The peer process identifier for diagnostics.
- The audit session identifier for graphical-session checks.
- The peer identity used by Security.framework for signature validation.

`Caller` implements `Display` as `pid <process-id>`, which gives validation and operational errors a stable process-oriented description.

### `check_session`

`check_session` converts the audit token to an audit-session identifier with `audit_token_to_asid`, then calls the macOS `SessionGetInfo` API. Validation succeeds only when:

- `SessionGetInfo` returns status `0`.
- The returned attributes contain `SESSION_HAS_GRAPHIC_ACCESS` (`0x10`).

This prevents a background or non-graphical process from using the graphical chat channel merely because it can reach the Unix socket.

### `check_binary`

`check_binary` validates the peer process asynchronously from the Tokio runtime’s perspective. It moves the audit token into `spawn_blocking`, where `check_signature` performs the Security.framework work.

The method accepts an `_installed_chat` future for interface compatibility, but the future is deliberately not read. The module identifies the chat application by its signature, regardless of where the application is installed.

The signature requirement is:

- Identifier: `com.openframe.chat`.
- Apple generic anchor.
- Required OpenFrame chat certificate marker.
- Required leaf certificate marker.
- Team identifier: `F7LDSU8JPJ`.

The requirement therefore checks the signed identity of the running peer rather than trusting an installation path or filename.

### `answer`

`Connection::answer` writes the complete response payload with Tokio’s `write_all`, then shuts down the stream. The shutdown is significant: it marks the end of the answer even if a child process inherited the socket file descriptor and would otherwise keep the connection open.

## Interaction Sequence

The expected server-side interaction is to accept a connection, derive its caller, validate the caller, and then return a response or an error. The module itself exposes the operations needed for that sequence but does not prescribe the caller’s policy for handling failed validation.

```mermaid
sequenceDiagram
    participant Agent as Agent
    participant Channel as Platform Chat Channel Macos
    participant Chat as Chat Application
    participant Sec as macOS Security APIs

    Agent->>Channel: bind(endpoint)
    Channel->>Channel: Prepare owned directory
    Channel->>Channel: Remove stale socket and bind listener
    Chat->>Channel: Connect to Unix socket
    Agent->>Channel: accept()
    Channel-->>Agent: Connection
    Agent->>Channel: caller()
    Channel->>Sec: Read LOCAL_PEERTOKEN
    Sec-->>Channel: Audit token
    Channel-->>Agent: Caller
    Agent->>Channel: check_session()
    Channel->>Sec: SessionGetInfo(audit session)
    Sec-->>Channel: Graphical-session attributes
    Agent->>Channel: check_binary()
    Channel->>Sec: Validate peer code signature
    Sec-->>Channel: Signature result
    Agent->>Channel: answer(payload)
    Channel-->>Chat: Response bytes
    Channel->>Chat: Shutdown write stream
```

## Data And Trust Flow

```mermaid
flowchart LR
    Endpoint["Endpoint Path"] --> Directory["Owned 0755 Parent Directory"]
    Directory --> Socket["Unix Socket 0666"]
    Socket --> Peer["Connected Peer"]
    Peer --> Token["Audit Token"]
    Token --> Pid["Peer PID"]
    Token --> SessionId["Audit Session ID"]
    Token --> GuestCode["Guest SecCode"]
    SessionId --> Graphic["Graphic Access Attribute"]
    GuestCode --> Requirement["CHAT_REQUIREMENT"]
    Graphic --> Trust["Caller Validation"]
    Requirement --> Trust
    Trust --> Payload["Answer Payload"]
```

## Security Model

### Filesystem Boundary

The parent directory must be owned by the effective user of the agent and must be a real directory. The module rejects a missing parent, a non-directory path, or a directory owned by another user. It also normalizes the directory mode to `0755`.

The socket itself is set to `0666`, which permits local users to initiate connections. This is an intentional design choice: authorization is performed after connection using macOS process identity and session information rather than by socket mode alone.

### Peer Identity

The peer identity comes from the kernel-provided audit token returned for the connected socket. The module does not accept a caller-supplied PID, executable path, or application path as proof of identity.

### Graphical-Session Requirement

A valid OpenFrame chat signature is insufficient by itself. The audit session must also advertise graphical access. This separates the desktop chat channel from headless or background execution contexts.

### Code-Signature Requirement

`SecCode::copy_guest_with_attribues` constructs a Security.framework representation of the connected process. `check_validity` then evaluates the process against `CHAT_REQUIREMENT`. Any inability to read the code signature or any mismatch is returned as an error.

The certificate requirement includes both application identity and the OpenFrame team identifier. The source comment notes that the team organizational unit alone can match Apple Development certificates, so the complete requirement includes certificate markers as well.

## Error Handling

The module uses `anyhow::Result` and adds context at system boundaries. Important failure categories include:

| Operation | Failure Examples |
| --- | --- |
| `bind` | Endpoint has no parent, directory creation fails, ownership is wrong, stale socket cannot be removed, listener cannot bind, or permissions cannot be set |
| `accept` | Tokio cannot accept the Unix socket connection |
| `caller` | The peer audit token cannot be read from the socket |
| `check_session` | The audit session cannot be queried or lacks graphical access |
| `check_binary` | Blocking task fails, signature requirement is invalid, peer code cannot be read, or signature validation fails |
| `answer` | Payload cannot be written or the stream cannot be shut down |

Errors retain operation-specific context, which is especially useful for diagnosing endpoint permissions and macOS Security.framework failures.

## Concurrency And Runtime Behavior

The transport uses Tokio for asynchronous socket acceptance and response writes. Signature validation is dispatched through `tokio::task::spawn_blocking`, keeping potentially blocking Security.framework work away from Tokio’s asynchronous executor.

The implementation is single-connection oriented at the API boundary: `accept` returns one `Connection`, and the caller decides whether to process connections sequentially or spawn independent tasks. Each `Connection` owns its `UnixStream`, which also makes response finalization explicit through `answer`.

## Platform Dependencies

Platform Chat Channel Macos is macOS-specific and depends on native facilities exposed through:

- `Security.framework` for `SecCode`, `SecRequirement`, guest attributes, and `SessionGetInfo`.
- The BSD Security Module interfaces in `bsm` for converting audit tokens to process and session identifiers.
- Unix file-descriptor and permission APIs for peer-token retrieval and endpoint protection.
- Tokio for asynchronous Unix sockets and blocking-task isolation.

The module is assembled into the OpenFrame client from the `openframe_agent_lib` Cargo artifact. In the repository ecosystem, that artifact is consumed from the OpenFrame OSS Library at version `v0.0.5`; the surrounding client also consumes the OpenFrame OSS Library’s Maven artifacts at version `7.0.11` for other services, but those Java artifacts are not part of this Rust implementation.

## Operational Invariants

Maintainers should preserve these invariants when changing the module:

1. A stale socket may be replaced, but unrelated filesystem errors must not be ignored.
2. The socket parent must remain an owned directory before the listener is created.
3. Caller identity must come from the connected socket’s audit token.
4. Graphical-session validation and code-signature validation are separate checks and should both remain available to the caller.
5. Signature validation must not depend on the installation path of the chat application.
6. Responses must shut down the stream after writing so inherited descriptors cannot keep the protocol open indefinitely.
7. Blocking Security.framework work must not run directly on the asynchronous executor.

## Testing Considerations

The source includes a platform-specific test module through `macos_tests.rs`, but the supplied component code does not expose the individual test cases. Changes should therefore be evaluated against the observable boundaries rather than only helper behavior:

- Binding into a new directory and replacing a stale socket.
- Rejecting a parent directory with the wrong owner or type.
- Accepting a local connection and obtaining a caller.
- Rejecting a caller without graphical access.
- Rejecting a caller whose code signature does not satisfy `CHAT_REQUIREMENT`.
- Writing a response and confirming that the stream reaches end-of-answer state.

## Summary

Platform Chat Channel Macos is a narrowly focused security boundary for desktop chat communication. It provides a local Unix socket, identifies peers with kernel-issued audit tokens, requires a graphical login session, and validates the signed OpenFrame chat binary. The surrounding client owns lifecycle and message semantics, while this module ensures that the macOS transport is available only to the intended graphical application.
