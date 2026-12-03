# Initial Authentication Processor

The Initial Authentication Processor is the startup authentication coordinator used by the OpenFrame client. It checks whether an access token has already been persisted and, when no token is available, repeatedly invokes the client authentication service until authentication succeeds.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library version `7.0.11`. In this repository, the processor runs as part of the OpenFrame client service rather than as an independently deployed application.

## Purpose

The Initial Authentication Processor provides a small, explicit state transition between two client startup conditions:

- **Already authenticated:** a non-empty access token is available, so no initial authentication request is made.
- **Not authenticated:** the access token is empty, so the processor starts an authentication loop.

The processor owns retry orchestration and logging. The injected authentication and configuration services own the authentication mechanism and token storage respectively.

## Source And Ownership

The implementation is defined in the OpenFrame OSS Library source file [`initial_authentication_processor.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_authentication_processor.rs).

| Item | Value |
| --- | --- |
| Runtime artifact | `openframe_agent_lib` |
| Library version consumed by this repository | `v0.0.5` for the Cargo artifact, with the listed OpenFrame OSS Library modules aligned to `7.0.11` |
| Source module | `clients.openframe-client.src.services.initial_authentication_processor` |
| Primary type | `InitialAuthenticationProcessor` |
| Async entry point | `process()` |
| Constructor | `new(auth_service, config_service)` |

## Architecture Overview

`InitialAuthenticationProcessor` is an orchestration service with two dependencies:

- `AgentConfigurationService` reads the persisted access token.
- `AgentAuthService` performs the initial authentication operation.

The processor does not directly handle credentials, construct HTTP requests, persist tokens, or select an authentication protocol. Those responsibilities remain behind the injected services.

```mermaid
flowchart TD
    Startup["OpenFrame Client Startup"] --> Processor["Initial Authentication Processor"]
    Processor --> Config["Agent Configuration Service"]
    Config --> Token["Persisted Access Token"]
    Processor --> Auth["Agent Authentication Service"]
    Auth --> Credentials["Initial Authentication Mechanism"]
    Auth --> Config
```

## Component Structure

### InitialAuthenticationProcessor

`InitialAuthenticationProcessor` is a clonable Rust service object containing:

- `auth_service: AgentAuthService`
- `config_service: AgentConfigurationService`

Its public surface is intentionally narrow:

| Component | Role |
| --- | --- |
| `new` | Creates a processor from the authentication and configuration services. |
| `process` | Checks the current access-token state and ensures initial authentication completes. |
| `attempt_authentication` | Internal helper that delegates one authentication attempt to `AgentAuthService`. |

### AgentConfigurationService

The processor calls `get_access_token()` before attempting authentication. A successful read returns a token string that is used only as a presence check in this module:

- A non-empty value means authentication is considered complete for this startup pass.
- An empty value means authentication must be attempted.
- A failure to read the value stops processing immediately with contextual error information.

Token creation and persistence are outside this module. They are handled by the configuration and authentication services supplied to the processor.

### AgentAuthService

The processor calls `authenticate_initial()` for each authentication attempt. The processor treats a successful return as completion and treats any returned error as retryable at this orchestration layer.

The authentication service therefore defines the actual initial-authentication behavior, while the processor defines when to call it and how long to wait after failure.

## Authentication Decision Flow

The first operation is always an access-token read. This prevents unnecessary authentication work when the client has already completed initial authentication.

```mermaid
flowchart TD
    Begin["process() starts"] --> ReadToken["Read access token"]
    ReadToken --> ReadFailure{{"Token read failed?"}}
    ReadFailure -->|"Yes"| ReturnReadError["Return contextual error"]
    ReadFailure -->|"No"| TokenPresent{{"Token is non-empty?"}}
    TokenPresent -->|"Yes"| SkipAuth["Log skip message and return success"]
    TokenPresent -->|"No"| StartLoop["Start authentication loop"]
    StartLoop --> Attempt["Call authenticate_initial()"]
    Attempt --> AuthSuccess{{"Authentication succeeded?"}}
    AuthSuccess -->|"Yes"| ReturnSuccess["Log success and return"]
    AuthSuccess -->|"No"| LogRetry["Log warning"]
    LogRetry --> Wait["Wait 60 seconds"]
    Wait --> Attempt
```

## Processing Behavior

### Construction

The constructor accepts already-created service instances:

```rust
let processor = InitialAuthenticationProcessor::new(auth_service, config_service);
```

The constructor performs no I/O and does not validate the access token. Validation begins when `process()` is called.

### Access-Token Check

`process()` awaits `config_service.get_access_token()` and adds the context `Failed to read existing access token` if the read fails. The resulting error is returned to the caller; it is not retried by the processor.

If the returned string is not empty, the processor logs that an existing access token was detected and returns `Ok(())`. This is the fast path for a previously authenticated client.

### Authentication Loop

When the access-token string is empty, the processor logs that it is starting the authentication loop. Each iteration calls the private `attempt_authentication()` helper, which:

1. Awaits `auth_service.authenticate_initial()`.
2. Adds the context `Authentication service init returned an error` if that call fails.
3. Returns success when the authentication service completes successfully.

A successful attempt causes `process()` to log `Initial authentication succeeded` and return `Ok(())`.

### Retry Policy

An authentication failure is logged as a warning and followed by a fixed 60-second asynchronous delay. The loop then retries indefinitely.

The implementation contains a TODO for exponential backoff. Therefore, the current policy is:

- fixed delay: 60 seconds,
- no maximum retry count,
- no cancellation or deadline implemented in this module,
- no exponential backoff,
- no distinction between transient and permanent authentication errors.

Because the delay uses Tokio's asynchronous timer, the retry wait does not synchronously block the executor thread.

## Sequence Of Interactions

```mermaid
sequenceDiagram
    participant Caller as Client Startup
    participant Processor as Initial Authentication Processor
    participant Config as Agent Configuration Service
    participant Auth as Agent Authentication Service

    Caller->>Processor: process()
    Processor->>Config: get_access_token()
    Config-->>Processor: Token or read error
    alt access token is present
        Processor-->>Caller: Ok()
    else access token is empty
        loop until authentication succeeds
            Processor->>Auth: authenticate_initial()
            alt authentication succeeds
                Auth-->>Processor: Success
                Processor-->>Caller: Ok()
            else authentication fails
                Auth-->>Processor: Error
                Processor-->>Processor: Wait 60 seconds
            end
        end
    end
```

## Error Handling

The processor exposes two error classes to its caller:

| Failure point | Behavior | Retry status |
| --- | --- | --- |
| `get_access_token()` | Adds a read-specific context and returns the error. | Not retried here. |
| `authenticate_initial()` | Adds authentication-specific context, logs a warning, waits 60 seconds, and tries again. | Retried indefinitely. |

The distinction is important operationally. A configuration read failure prevents the processor from determining whether authentication is needed, while an authentication failure is assumed to be recoverable by a later attempt.

## State Model

The processor does not maintain an explicit enum or persisted state machine. Its effective state is derived from the access-token read and the outcome of the current authentication attempt.

```mermaid
stateDiagram-v2
    [*] --> CheckingToken
    CheckingToken --> Authenticated: Non-empty token
    CheckingToken --> Authenticating: Empty token
    CheckingToken --> ReadFailed: Token read error
    Authenticating --> Authenticated: Authentication succeeds
    Authenticating --> Waiting: Authentication fails
    Waiting --> Authenticating: 60 second delay completes
    Authenticated --> [*]
    ReadFailed --> [*]
```

## Dependencies And Boundaries

The Initial Authentication Processor sits inside the client service layer and is closely related to the following responsibilities represented in the module tree:

- **Agent configuration:** supplies the persisted access-token lookup and receives token state through the injected configuration service.
- **Agent authentication:** performs the initial authentication operation through `AgentAuthService`.
- **Client configuration models:** define the broader client configuration and security context used by the client, but are not accessed directly by this processor.
- **Registration and runtime services:** may depend on authentication being complete before they can make authenticated operations, but no direct call relationship is shown in the provided processor source.

The processor should remain an orchestration boundary. Changes to token formats, credential handling, transport, or persistence should be implemented in the corresponding service rather than embedded in this module.

## Observability

The module emits three meaningful log events:

| Condition | Level | Meaning |
| --- | --- | --- |
| Existing token found | Info | Initial authentication is skipped. |
| No token found | Info | The retrying authentication phase has started. |
| Authentication succeeds | Info | The client can continue past initial authentication. |
| Authentication attempt fails | Warn | The attempt failed and another attempt will occur after 60 seconds. |

The retry warning includes the error returned by the authentication service. Operators should use these messages together with the client authentication and configuration-service logs to determine whether failures are caused by credentials, connectivity, server availability, or local state.

## Operational Considerations

### Startup Availability

When no access token exists, `process()` does not return until authentication succeeds or the task is externally cancelled or terminated. Any startup path that awaits this method should account for this potentially unbounded duration.

### Retry Load

The fixed 60-second interval limits request frequency, but a large fleet of clients starting simultaneously may still create synchronized retry waves. The source identifies exponential backoff as a future improvement; introducing jitter would also help avoid synchronized retries if the retry policy is changed.

### Token Presence Semantics

The decision is based on whether the returned string is empty. This module does not inspect token structure, expiration, issuer, or scopes. Token validity beyond presence must be enforced by the authentication or token-refresh layers.

### Cancellation

The delay and service calls are asynchronous, but this module does not define a dedicated shutdown branch. Normal Tokio task cancellation is the mechanism available to the caller when startup must stop.

## Testing Guidance

Tests for this module should verify the observable orchestration contract rather than duplicate authentication-service internals:

1. A non-empty access token causes `process()` to return success without calling initial authentication.
2. An empty access token causes initial authentication to be attempted.
3. A successful initial authentication returns success.
4. A configuration read error is returned with the access-token context.
5. An authentication error is logged and retried after the configured delay.
6. Repeated authentication errors do not cause `process()` to return prematurely.
7. Cancellation during the retry delay allows the surrounding task to stop according to the caller's cancellation policy.

The retry-delay behavior may require a controllable clock, a test seam, or an integration test strategy so tests do not wait for a real 60-second interval.

## Extension Points And Constraints

Potential future changes should preserve the current separation of concerns:

- Keep token persistence in `AgentConfigurationService`.
- Keep credential exchange and authentication protocol details in `AgentAuthService`.
- Keep retry scheduling and startup policy in `InitialAuthenticationProcessor`.
- Add bounded retries, cancellation-aware policy, exponential backoff, or jitter here if startup requirements evolve.
- Preserve contextual errors so failures remain distinguishable in logs and diagnostics.

## Summary

The Initial Authentication Processor is a startup gate for the OpenFrame client. It performs one persisted-token check, skips work when authentication is already established, and otherwise delegates authentication to `AgentAuthService` in an indefinite 60-second retry loop. Its narrow design makes the authentication decision and retry policy visible while leaving credentials, network operations, and token persistence to the injected services.
