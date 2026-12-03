# Initial Authentication Processor

The Initial Authentication Processor is a startup authentication coordinator in the OpenFrame client. It determines whether the client already has an access token and, when it does not, repeatedly delegates initial authentication to the Agent Authentication Service until authentication succeeds.

The module is implemented in the OpenFrame OSS Library and runs as part of this repository's OpenFrame client. Its source is [initial_authentication_processor.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_authentication_processor.rs). The client consumes the library's `openframe_agent_lib` artifact at version `v0.0.5`.

## Purpose And Responsibilities

The Initial Authentication Processor has a deliberately narrow responsibility:

- Read the persisted access token through the Agent Configuration Service.
- Skip the initial authentication flow when a non-empty access token already exists.
- Start initial authentication through the Agent Authentication Service when the token is absent.
- Keep retrying failed authentication attempts every 60 seconds.
- Add contextual error information for failures while reading configuration or initializing authentication.
- Return successfully only after an existing token is found or an authentication attempt succeeds.

It does not implement token issuance, token persistence, network transport, credential parsing, or retry backoff itself. Those concerns belong to the injected services and the broader client runtime.

## Position In The Client

The processor sits between startup orchestration and two service-level collaborators. The client supplies both collaborators when constructing `InitialAuthenticationProcessor` through `new`.

```mermaid
flowchart LR
    Startup["OpenFrame Client Startup"] --> Processor["Initial Authentication Processor"]
    Processor --> Config["Agent Configuration Service"]
    Processor --> Auth["Agent Authentication Service"]
    Config --> Stored["Persisted Client Configuration"]
    Auth --> Credentials["Authentication Mechanism"]
```

The implementation is part of the upstream OpenFrame client library rather than a tenant-specific Java service. In this repository, it is therefore encountered through the client runtime and its published client artifact or image.

## Component Structure

### InitialAuthenticationProcessor

`InitialAuthenticationProcessor` is a cloneable Rust service object containing two collaborators:

- `auth_service: AgentAuthService`
- `config_service: AgentConfigurationService`

The processor owns the control flow but delegates all authentication and configuration operations. Its state is intentionally small, which makes it suitable for sharing across asynchronous startup components.

### Constructor

```rust
pub fn new(
    auth_service: AgentAuthService,
    config_service: AgentConfigurationService,
) -> Self
```

`new` stores the supplied services without performing I/O. Authentication begins only when the caller invokes `process`.

### Processing Entry Point

```rust
pub async fn process(&self) -> Result<()>
```

`process` is asynchronous because both configuration access and authentication are asynchronous operations. It has no success payload. A successful return means the client is already authenticated or initial authentication has completed successfully.

### Authentication Attempt

The private `attempt_authentication` helper calls `AgentAuthService::authenticate_initial` and adds the context `Authentication service init returned an error` when that call fails. It returns `Ok(())` after the delegated operation completes successfully.

## Authentication Decision Flow

The first operation is a read of the current access token. An empty token starts the retry loop, while any non-empty token short-circuits the process.

```mermaid
flowchart TD
    Start["process called"] --> ReadToken["Read access token"]
    ReadToken --> ReadError{{"Token read failed?"}}
    ReadError -->|"Yes"| ReturnReadError["Return contextual error"]
    ReadError -->|"No"| HasToken{{"Access token is non-empty?"}}
    HasToken -->|"Yes"| Skip["Log skip message and return success"]
    HasToken -->|"No"| Attempt["Call authenticate_initial"]
    Attempt --> AuthResult{{"Authentication succeeded?"}}
    AuthResult -->|"Yes"| Success["Log success and return"]
    AuthResult -->|"No"| Wait["Log warning and wait 60 seconds"]
    Wait --> Attempt
```

## Detailed Processing Behavior

### Existing Access Token

`process` calls `AgentConfigurationService::get_access_token`. If the returned string is not empty, the processor logs that an existing access token was detected and returns `Ok(())` immediately.

This makes the operation idempotent for an already authenticated client. The processor does not reauthenticate, refresh, replace, or validate the token in this branch. Token refresh and longer-lived session maintenance are separate responsibilities in the client service layer.

### Missing Access Token

When the returned string is empty, the processor logs that initial authentication is starting and enters an unbounded loop. Each iteration calls `attempt_authentication`, which delegates to `AgentAuthService::authenticate_initial`.

A successful delegated call ends the loop and returns `Ok(())`. The processor assumes the authentication service has completed any required credential exchange and configuration update before returning success.

### Failed Authentication

When an authentication attempt fails, the processor:

1. Logs the error.
2. Logs that it will retry in 60 seconds.
3. Sleeps asynchronously for 60 seconds.
4. Starts another authentication attempt.

The retry delay is fixed. The source contains a TODO to add exponential backoff, so the current implementation does not progressively increase the delay, cap retries, or stop after a maximum number of failures.

### Configuration Read Failure

A failure from `get_access_token` is handled differently from an authentication failure. The error is wrapped with `Failed to read existing access token` and returned immediately. The processor does not enter the authentication loop because it cannot reliably determine whether initial authentication is required.

## Runtime Interaction

The following sequence shows the two normal outcomes and the retry path. The processor itself does not directly contact an authentication endpoint; the Agent Authentication Service owns that operation.

```mermaid
sequenceDiagram
    participant Runtime as OpenFrame Client Runtime
    participant Processor as Initial Authentication Processor
    participant Config as Agent Configuration Service
    participant Auth as Agent Authentication Service

    Runtime->>Processor: process()
    Processor->>Config: get_access_token()
    Config-->>Processor: access token or error
    alt access token exists
        Processor-->>Runtime: Ok()
    else access token is empty
        loop until authentication succeeds
            Processor->>Auth: authenticate_initial()
            alt authentication succeeds
                Auth-->>Processor: success
                Processor-->>Runtime: Ok()
            else authentication fails
                Auth-->>Processor: error
                Processor-->>Processor: wait 60 seconds
            end
        end
    else configuration read fails
        Processor-->>Runtime: contextual error
    end
```

## Error And Retry Semantics

| Operation | Failure behavior | Retry behavior |
| --- | --- | --- |
| Read the existing access token | Return an error with `Failed to read existing access token` context | No retry in this module |
| Initial authentication | Add `Authentication service init returned an error` context to the failed attempt | Log the failure, wait 60 seconds, and retry indefinitely |
| Successful authentication | Return `Ok(())` | No further attempt |
| Existing non-empty token | Return `Ok(())` without authentication | No attempt |

The retry loop is asynchronous and uses Tokio's timer. The sleep does not block the executor thread, but the processor's `process` future remains pending while the delay elapses.

## Collaborator Contracts

### Agent Configuration Service

The processor depends on the following behavior from the Agent Configuration Service:

- `get_access_token()` returns the currently persisted access token as a string.
- An empty string represents the absence of an access token.
- A non-empty string is sufficient for this processor to skip initial authentication.
- Errors indicate that the client could not inspect its authentication state and should be surfaced to the caller.

The processor does not access configuration files or storage directly. This preserves the configuration service as the single boundary for persisted authentication state.

### Agent Authentication Service

The processor depends on `authenticate_initial()` to perform the initial authentication operation. The method is expected to complete the necessary initial exchange and leave the client ready for subsequent authenticated work when it returns successfully.

The processor does not inspect the resulting token, interpret authentication response fields, or persist credentials itself. Those operations remain encapsulated by the authentication service and its configuration collaborators.

## Lifecycle And Integration

The processor is intended for the initial client lifecycle, before operations that require an authenticated agent identity. A typical high-level lifecycle is:

```mermaid
flowchart TD
    Construct["Construct client services"] --> BuildProcessor["Construct Initial Authentication Processor"]
    BuildProcessor --> Authenticate["Run process"]
    Authenticate --> Authenticated["Authenticated client lifecycle"]
    Authenticated --> Refresh["Token refresh and ongoing services"]
    Authenticated --> Registration["Registration and agent operations"]
```

The diagram describes the processor's role, not a claimed exact call order for every client startup path. The provided implementation establishes the processor's input services and outcomes, while broader startup sequencing is owned by the OpenFrame client runtime.

## Operational Considerations

### Startup Availability

When no access token exists, a temporary authentication or connectivity problem keeps the processor waiting and retrying. This favors eventual startup over immediate process termination, but it also means a permanently invalid configuration can leave the client in an indefinite authentication state.

### Observability

The processor emits informational logs for:

- Detecting an existing access token.
- Starting the authentication loop.
- Completing initial authentication successfully.

It emits a warning for every failed attempt before the 60-second delay. The underlying error is included in that warning, and contextual errors identify whether the failure occurred while reading configuration or initializing authentication.

### Backoff Limitation

The fixed delay can produce repeated attempts at a steady rate during an outage. The source explicitly identifies exponential backoff as future work. Any change to retry behavior should preserve asynchronous waiting and should consider maximum delay, jitter, cancellation, and shutdown semantics.

### Cancellation And Shutdown

The processor has no explicit cancellation argument or shutdown callback. Cancellation therefore depends on the caller dropping or cancelling the `process` future. During the timer wait, Tokio cancellation can stop the future, but the module itself does not record a cancellation outcome.

## Testing Guidance

Tests for this module should focus on observable control flow and collaborator boundaries:

- A non-empty access token returns successfully without calling initial authentication.
- An empty access token causes initial authentication to be attempted.
- A successful initial authentication returns successfully.
- A failed authentication attempt is followed by another attempt after the retry delay.
- A configuration read error is returned with the expected context and does not invoke authentication.
- Authentication errors are logged and contextualized before retrying.

Because the production retry interval is 60 seconds, tests should inject or abstract time when possible rather than waiting for the real timer. If the surrounding service APIs do not support time injection, the retry loop should be tested through a focused collaborator or a controlled runtime configuration.

## Source And Ownership

The implementation documented here belongs to the OpenFrame OSS Library's OpenFrame client source tree. This repository consumes that client functionality through the `openframe_agent_lib` dependency. The authoritative implementation is [initial_authentication_processor.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_authentication_processor.rs).
