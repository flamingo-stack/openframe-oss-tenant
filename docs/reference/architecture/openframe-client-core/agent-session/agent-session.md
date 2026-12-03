# Agent Session

## Introduction

The Agent Session module provides a process-local session identifier for the OpenFrame client. It is implemented in the upstream `openframe_agent_lib` artifact and used by this repository's `openframe-client` runtime.

The module exposes one operation, `session_id`, which lazily creates a UUID version 4 and returns the same identifier for every subsequent call during the lifetime of the client process. The identifier is not persisted and is regenerated when the process starts again.

## Module Scope

| Property | Value |
| --- | --- |
| Runtime component | OpenFrame client |
| Upstream artifact | `openframe_agent_lib` |
| Artifact version consumed by this repository | `v0.0.5` |
| Source module | `clients/openframe-client/src/services/agent_session.rs` |
| Public operation | `session_id() -> &'static str` |
| Storage | Process-local static `OnceLock<String>` |
| Identifier format | UUID version 4 string |
| Persistence | None |

The implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_session.rs).

## Purpose And Responsibilities

Agent Session has a deliberately narrow responsibility:

- Create a unique identifier on first access.
- Initialize that identifier safely when multiple callers access it concurrently.
- Keep the identifier available for the rest of the process lifetime.
- Return a borrowed string without requiring callers to manage ownership or allocation.

It does not perform authentication, register the device, contact a server, write configuration, or restore an identifier from disk. Those concerns belong to the surrounding client services and are outside this module's implementation.

## Architecture Overview

The module consists of a single public function and one private static value. `OnceLock` provides one-time initialization, while `Uuid::new_v4` supplies the identifier value.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> SessionFunction["session_id()"]
    SessionFunction --> SessionStore["SESSION_ID: OnceLock<String>"]
    SessionStore --> UuidGenerator["Uuid::new_v4()"]
    UuidGenerator --> SessionValue["UUID v4 String"]
    SessionValue --> SessionFunction
    SessionFunction --> Caller
```

### Component Responsibilities

| Component | Responsibility | Lifetime |
| --- | --- | --- |
| `session_id` | Public access point for the process session identifier | Callable throughout process execution |
| `SESSION_ID` | Stores the initialized identifier exactly once | Static, process-local |
| `OnceLock<String>` | Coordinates one-time initialization and concurrent access | Static storage mechanism |
| `Uuid::new_v4` | Generates a random UUID version 4 | Used only during first initialization |

## Initialization And Data Flow

On the first call, `get_or_init` evaluates its initializer, generates a UUID, converts it to a string, and stores the result. The function then returns a static string slice borrowed from the stored `String`.

On later calls, the stored value is returned directly. UUID generation is therefore a first-access operation rather than a per-call operation.

```mermaid
flowchart TD
    Start["Caller requests session ID"] --> Lookup["Read SESSION_ID"]
    Lookup --> Initialized{{"Already initialized?"}}
    Initialized -->|"No"| Generate["Generate UUID v4"]
    Generate --> Store["Convert to String and store once"]
    Store --> Return["Return borrowed string slice"]
    Initialized -->|"Yes"| ReturnStored["Read stored String"]
    ReturnStored --> Return
```

## Process Flow

The session identifier follows a simple state transition from uninitialized storage to a stable process value.

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Initializing: First call to session_id
    Initializing --> Initialized: UUID stored successfully
    Initialized --> Initialized: Subsequent calls return same value
    Initialized --> [*]: Process exits
```

A new process starts in the uninitialized state. Because the value is not persisted, a later process does not reuse the identifier from an earlier process.

## Public API

### `session_id`

```rust
pub fn session_id() -> &'static str
```

Returns the current process's session identifier.

#### First Call

The first call initializes the static storage with `Uuid::new_v4().to_string()`. The generated value is a UUID version 4 represented as a string.

#### Subsequent Calls

Every later call returns the already initialized identifier. The function does not generate a new UUID, update the value, or perform external I/O.

#### Return Lifetime

The return type is `&'static str`. The reference points to the string held by the process-local static storage, so callers do not own or free the returned value.

## Concurrency Behavior

`SESSION_ID` is a `OnceLock<String>`, and `session_id` uses `get_or_init`. This gives the module one-time initialization semantics when calls occur concurrently:

1. Concurrent callers observe the same static storage.
2. One initialization path creates and stores the UUID.
3. Other callers wait for or observe completed initialization according to `OnceLock` semantics.
4. All successful callers receive the same string value.

The implementation contains no explicit mutex, background task, retry loop, or network operation. Its synchronization boundary is limited to initialization of the session value.

## Lifetime And Identity Semantics

The session identifier represents the lifetime of the running client process, not the lifetime of an authenticated account or device registration.

Important consequences are:

- It remains stable while the process is running.
- It is shared by all callers in that process.
- It is not a durable machine identifier.
- It is not a replacement for an access token, refresh token, or registration credential.
- Restarting the client creates a new identifier.
- Multiple client processes on the same machine each have their own identifier.

The source code does not define a wire subject, persistence format, configuration key, or server endpoint for this value.

## Error And Failure Characteristics

The function has no explicit `Result` or `Option` return type. UUID generation and string conversion are performed inside the one-time initializer and are expected to produce a value directly. The module itself does not define recovery, logging, or fallback behavior.

Operational failures related to authentication, registration, connectivity, or client startup must therefore be diagnosed in the services that call this function rather than in Agent Session.

## Integration Boundaries

Agent Session is a low-level utility in the OpenFrame client service layer. It can provide a stable per-process correlation value to client code, but the supplied implementation does not show which higher-level services consume it. The module should therefore be treated as an identity source rather than as an orchestration service.

Its boundaries are:

- **Inputs:** None. The function accepts no configuration or caller-provided identifier.
- **Outputs:** A borrowed UUID string.
- **External dependencies:** The Rust `uuid` crate for UUID generation and the Rust standard library's `OnceLock` for one-time storage.
- **External side effects:** None beyond in-memory initialization.
- **Persistence:** None.
- **Transport:** None.

## Testing Considerations

The source file declares a test module at `agent_session_tests.rs`, but the supplied component code does not include the test implementation. Based on the public behavior, the important test properties are:

- The first call returns a valid UUID string.
- Repeated calls return exactly the same value.
- Concurrent first access results in one shared value.
- The value is not expected to survive process termination.

Tests should avoid asserting a particular UUID value. They should validate format and identity stability instead.

## Maintenance Guidance

Changes to this module should preserve the distinction between process session identity and durable client identity. In particular:

- Do not persist the session identifier unless the contract is intentionally changed.
- Do not regenerate the value on every call.
- Do not replace `OnceLock` with unsynchronized mutable state.
- Do not use the session identifier as an authentication secret.
- If the identifier is added to logs or messages, document the consuming protocol separately and avoid treating it as a credential.

## Summary

Agent Session is a small, thread-safe session identity provider for the OpenFrame client. Its `session_id` function lazily creates one UUID v4 string, stores it in a process-local `OnceLock`, and returns the same borrowed value for the remainder of the process. The module has no network, persistence, authentication, or configuration responsibilities; those behaviors remain with the surrounding client services.
