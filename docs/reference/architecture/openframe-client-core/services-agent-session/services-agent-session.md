# Services Agent Session

The Services Agent Session module provides a process-local session identifier for the OpenFrame client agent. It creates one UUID on first use, caches it for the lifetime of the process, and returns the same identifier to every caller.

The module is implemented in the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client. Its source is [agent_session.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_session.rs).

## Purpose And Scope

Services Agent Session has one responsibility:

- Provide a stable, lazily initialized session identifier through `session_id()`.

The identifier is an in-memory process identity. It is not persisted, does not represent the durable machine identity, and does not replace registration or authentication credentials. A new process receives a new identifier.

## Architecture Overview

The module is intentionally small and has no service object or external dependencies beyond the Rust standard library and UUID generation.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Session["session_id()"]
    Session --> Cache["Process-local OnceLock<String>"]
    Cache --> Uuid["UUID v4 generator"]
    Cache --> Result["Stable session identifier"]
```

### Core Component

| Component | Responsibility |
| --- | --- |
| `session_id()` | Lazily initializes and returns the process-wide session identifier. |
| `SESSION_ID` | A private `OnceLock<String>` that stores the generated identifier exactly once. |
| `Uuid::new_v4()` | Generates the identifier when the cache is first accessed. |

## Initialization And Lifetime

The session identifier follows a lazy initialization strategy:

1. A caller invokes `session_id()`.
2. `SESSION_ID.get_or_init(...)` checks whether an identifier has already been stored.
3. On the first call, `Uuid::new_v4().to_string()` creates a UUID string.
4. The generated string is stored in the `OnceLock`.
5. The function returns a static string slice referencing the stored value.
6. Later calls return the same value without generating another UUID.

```mermaid
flowchart TD
    Start["Caller invokes session_id()"] --> Check{"Identifier initialized?"}
    Check -->|"No"| Generate["Generate UUID v4"]
    Generate --> Store["Store UUID in OnceLock"]
    Store --> Return["Return &'static str"]
    Check -->|"Yes"| Return
```

The value remains available until the process exits. Because the storage is static and the returned reference has a `'static` lifetime, callers do not need to manage ownership or cleanup.

## Concurrency Behavior

`OnceLock` provides safe one-time initialization for concurrent callers. If multiple client tasks or threads call `session_id()` at startup, only one initialization closure stores the UUID. All callers observe the same stored value after initialization completes.

This gives the module the following guarantees:

- At most one UUID is generated for a process.
- The returned identifier is stable across calls.
- The cached value is safe to access concurrently.
- No lock or network round trip is required after initialization.

```mermaid
sequenceDiagram
    participant A as Client Task A
    participant B as Client Task B
    participant S as session_id()
    participant L as OnceLock
    A->>S: Request session identifier
    B->>S: Request session identifier
    S->>L: get_or_init
    L-->>S: Initialize once or wait for initialization
    S-->>A: Same UUID string
    S-->>B: Same UUID string
```

## Data And Identity Model

The module exposes a single value with these characteristics:

| Property | Behavior |
| --- | --- |
| Format | UUID v4 rendered as a string. |
| Creation | Lazy, on the first call to `session_id()`. |
| Scope | One running client process. |
| Persistence | None; the value is not written to disk. |
| Stability | Stable for the process lifetime. |
| Sharing | Shared by all callers in the process. |
| Regeneration | Occurs when a new process starts. |
| Return type | `&'static str`. |

The session identifier should therefore be used for correlating activity within one client run. It should not be treated as a durable device identifier, a registration key, an access token, or a credential.

## Relationship To The Client Runtime

Services Agent Session is a low-level identity utility within the OpenFrame client service layer. It can support components that need to label in-process activity, but it does not itself perform authentication, registration, message publishing, or persistence.

The surrounding client capabilities are supplied by the same `openframe_agent_lib` artifact, including authentication, registration, NATS messaging, execution, logging, and machine identity services. Those services have separate responsibilities and should remain the source of truth for durable credentials, machine identity, transport state, and operational records.

```mermaid
flowchart TD
    Runtime["OpenFrame Client Process"] --> Session["Services Agent Session"]
    Runtime --> Auth["Authentication Services"]
    Runtime --> Registration["Registration Services"]
    Runtime --> Machine["Machine Identity Services"]
    Runtime --> Messaging["NATS Messaging Services"]
    Session --> Correlation["In-process correlation or tracing"]
    Auth --> Credentials["Access and refresh credentials"]
    Registration --> DurableIdentity["Agent registration identity"]
    Machine --> MachineIdentity["Durable machine identity"]
    Messaging --> Transport["Message transport"]
```

## API Reference

### `session_id`

```rust
pub fn session_id() -> &'static str
```

Returns the process-wide session identifier, initializing it with a UUID v4 when necessary.

#### Return Value

The function returns a string slice backed by the static `OnceLock` storage. The value remains valid for the lifetime of the process.

#### Operational Notes

- Calling the function has no configurable parameters.
- The function does not return a `Result` because UUID generation and in-memory initialization do not expose an expected recoverable error in this implementation.
- The function does not contact a server or require client configuration.
- Consumers should avoid assuming that the value survives an agent restart.

## Process Flow

```mermaid
flowchart LR
    Request["Component requests session ID"] --> Access["Read SESSION_ID"]
    Access --> Decision{"Already initialized?"}
    Decision -->|"No"| Create["Create UUID v4 string"]
    Create --> Cache["Cache in OnceLock"]
    Decision -->|"Yes"| Reuse["Reuse cached string"]
    Cache --> Return["Return static string slice"]
    Reuse --> Return
```

## Testing Considerations

The source file includes a test module through `agent_session_tests.rs`, indicating that session behavior is tested alongside the implementation. The important observable properties for tests are:

- Repeated calls return equal values.
- The value is non-empty and has UUID string form.
- Concurrent calls converge on one value.
- Initialization is lazy and occurs only when the function is called.

Tests should avoid asserting a fixed UUID because the value is intentionally generated at runtime.

## Failure Modes And Boundaries

Services Agent Session has a narrow failure surface:

- It does not fail because of missing network connectivity.
- It does not depend on filesystem permissions or configuration files.
- It does not recover or rotate the identifier during a process lifetime.
- A process restart intentionally creates a new session identifier.
- The identifier alone does not authenticate the client or prove ownership of a machine.

If a caller requires identity across restarts, it should use the client machine identity or registration configuration services rather than this module.

## Dependency And Delivery Context

The implementation comes from OpenFrame OSS Library's `openframe_agent_lib` Cargo artifact, consumed by the OpenFrame client. In this repository's generated ecosystem facts, `openframe_agent_lib` is consumed at version `v0.0.5`. The implementation itself uses:

- Rust's `std::sync::OnceLock` for one-time, process-local storage.
- The `uuid` crate for UUID v4 generation.

No OpenFrame server endpoint, database, message subject, or configuration key is owned by this module.

## Maintainer Guidance

When changing this module, preserve the distinction between session identity and durable client identity. Changes that introduce persistence, rotation, authentication semantics, or cross-process sharing would alter the module's contract and should be reviewed alongside the client registration, authentication, and machine identity flows.
