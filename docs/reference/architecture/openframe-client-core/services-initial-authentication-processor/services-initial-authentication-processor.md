# Services Initial Authentication Processor

## Overview

The Services Initial Authentication Processor coordinates the first authentication attempt made by the OpenFrame client. It is implemented in the `openframe_agent_lib` Rust client library and runs as part of this repository's OpenFrame client runtime.

Its responsibility is intentionally narrow:

- Read the persisted access token through `AgentConfigurationService`.
- Skip initial authentication when a non-empty access token already exists.
- Delegate authentication to `AgentAuthService` when no token is available.
- Keep retrying failed authentication attempts at a fixed 60-second interval until one succeeds.

The processor does not itself construct credentials, persist tokens, or make protocol-specific requests. Those concerns belong to the injected configuration and authentication services.

## Source And Runtime Ownership

The implementation comes from the OpenFrame OSS Library at [`clients/openframe-client/src/services/initial_authentication_processor.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_authentication_processor.rs). This repository consumes the library's `openframe_agent_lib` artifact and executes the processor through the OpenFrame client.

The module is therefore an orchestration component rather than a tenant-side Java service. The surrounding tenant deployment supplies the client runtime and its configuration, while the library supplies the processor implementation and its collaborating client services.

## Architectural Role

`InitialAuthenticationProcessor` sits between persisted client state and the authentication service. Its constructor receives both collaborators, which keeps the processor independent of storage and authentication implementations and makes the control flow straightforward to test.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Processor["InitialAuthenticationProcessor"]
    Processor --> Config["AgentConfigurationService"]
    Config --> TokenStore["Persisted Client Configuration"]
    Processor --> Auth["AgentAuthService"]
    Auth --> AuthEndpoint["Authentication Endpoint"]
    Auth --> Config
```

### Collaboration Boundaries

| Component | Responsibility in this flow |
| --- | --- |
| `InitialAuthenticationProcessor` | Decides whether initial authentication is needed and controls retry timing. |
| `AgentConfigurationService` | Reads the current access token. The authentication service is also responsible for the authentication-side configuration updates it performs. |
| `AgentAuthService` | Performs the initial authentication operation through `authenticate_initial()`. |
| Persisted client configuration | Holds the access token consulted by the processor. The exact persistence format is owned by the configuration service. |
| Authentication endpoint | Remote system reached indirectly by `AgentAuthService`; endpoint details are not defined in this processor. |

## Public API

### `InitialAuthenticationProcessor`

`InitialAuthenticationProcessor` is a cloneable service object containing two private collaborators:

- `auth_service: AgentAuthService`
- `config_service: AgentConfigurationService`

The private fields prevent callers from changing the orchestration dependencies after construction.

### `new`

```rust
pub fn new(
    auth_service: AgentAuthService,
    config_service: AgentConfigurationService,
) -> Self
```

`new` stores the supplied authentication and configuration services and returns a processor ready to run. It performs no I/O and does not authenticate during construction.

### `process`

```rust
pub async fn process(&self) -> anyhow::Result<()>
```

`process` is the entry point for the initial-authentication phase. It is asynchronous because reading configuration, authenticating, and waiting between attempts are asynchronous operations.

Its result is successful when either:

1. A non-empty access token was already present, or
2. A later authentication attempt succeeded.

It returns an error immediately only when reading the existing access token fails. Authentication failures are logged and retried rather than returned to the caller.

## Processing Flow

```mermaid
flowchart TD
    Start["process() starts"] --> ReadToken["Read access token"]
    ReadToken --> ReadFailed{{"Token read failed?"}}
    ReadFailed -->|"Yes"| ReturnReadError["Return contextual error"]
    ReadFailed -->|"No"| HasToken{{"Access token non-empty?"}}
    HasToken -->|"Yes"| Skip["Log skip and return success"]
    HasToken -->|"No"| Attempt["Call authenticate_initial()"]
    Attempt --> AuthSucceeded{{"Authentication succeeded?"}}
    AuthSucceeded -->|"Yes"| ReturnSuccess["Log success and return"]
    AuthSucceeded -->|"No"| Warn["Log warning"]
    Warn --> Wait["Sleep for 60 seconds"]
    Wait --> Attempt
```

### Existing-Token Path

The processor first awaits `config_service.get_access_token()`. If the call succeeds and returns any non-empty string, it logs that an existing token was detected and returns `Ok(())`. This makes the operation idempotent for an already authenticated client and avoids unnecessary authentication traffic.

The check is based only on whether the returned value is empty. Token validity, expiry, or revocation checks are outside this module's responsibility.

### Initial Authentication Path

When the access token is empty, the processor logs that it is starting the authentication loop and invokes the private `attempt_authentication` helper. That helper delegates to `auth_service.authenticate_initial()` and adds the context `Authentication service init returned an error` if the delegated operation fails.

A successful delegated call is treated as completion. The processor does not independently read the token again after authentication; it relies on `AgentAuthService` and its collaborating configuration service to complete the authentication-side state update.

### Retry Path

Every authentication error is handled as a retryable failure. The processor:

1. Logs the error with a warning-level message.
2. Announces a 60-second retry delay.
3. Awaits `tokio::time::sleep` for 60 seconds.
4. Starts another authentication attempt.

The source includes a TODO to add exponential backoff. The current behavior is a constant delay with no maximum attempt count, cancellation policy, or terminal authentication-failure state represented in this module.

## Interaction Sequence

```mermaid
sequenceDiagram
    participant Runtime as OpenFrame Client Runtime
    participant Processor as InitialAuthenticationProcessor
    participant Config as AgentConfigurationService
    participant Auth as AgentAuthService
    participant Remote as Authentication Endpoint

    Runtime->>Processor: process()
    Processor->>Config: get_access_token()
    Config-->>Processor: access token or read error
    alt token read fails
        Processor-->>Runtime: contextual error
    else token is non-empty
        Processor-->>Runtime: success, authentication skipped
    else token is empty
        loop until authentication succeeds
            Processor->>Auth: authenticate_initial()
            Auth->>Remote: authenticate
            Remote-->>Auth: success or failure
            Auth-->>Processor: result
            alt authentication succeeds
                Processor-->>Runtime: success
            else authentication fails
                Processor-->>Processor: log warning and wait 60 seconds
            end
        end
    end
```

## State Model

The processor is effectively a small state machine. It has no explicit enum for these states; the states below describe the control flow implemented by `process`.

```mermaid
stateDiagram-v2
    [*] --> ReadingToken
    ReadingToken --> Failed: read error
    ReadingToken --> Authenticated: non-empty token
    ReadingToken --> Authenticating: empty token
    Authenticating --> Authenticated: authentication succeeds
    Authenticating --> Waiting: authentication fails
    Waiting --> Authenticating: 60-second delay expires
    Authenticated --> [*]
    Failed --> [*]
```

## Error And Failure Semantics

### Configuration Read Failure

A failure from `get_access_token()` is wrapped with `Failed to read existing access token` and returned. This preserves the underlying error while identifying the processor operation that failed. Because the processor cannot determine whether authentication is necessary, it does not enter the retry loop in this case.

### Authentication Failure

A failure from `authenticate_initial()` is wrapped inside `attempt_authentication` and then handled by `process` as a retryable event. The error is emitted in the warning log, but it is not returned to the caller during the retry loop.

### Cancellation And Shutdown

The processor awaits both the authentication call and the 60-second timer. As an asynchronous Rust task, it can be cancelled by the task that owns it, but this module does not expose a dedicated shutdown method or cancellation token. Shutdown behavior is consequently determined by the surrounding client runtime.

## Logging And Observability

The module uses the `tracing` crate with two levels:

- `info`: an existing token caused authentication to be skipped, the authentication loop started, or authentication succeeded.
- `warn`: an authentication attempt failed and will be retried.

The warning includes the delegated error text. No metrics, attempt counter, token value, endpoint, or credential is logged by this module. In particular, the access token itself is never included in the messages shown here.

## Security Considerations

- The access token is read only to make the skip-or-authenticate decision; its value is not logged.
- Token validity is not established by the non-empty check. A stale or revoked token may cause the processor to skip initial authentication if the configuration service returns it.
- Authentication credentials and network security are delegated to `AgentAuthService` and its underlying client configuration.
- Operators should treat warning logs as potentially sensitive because delegated errors may contain implementation or remote-service details.
- The fixed retry loop can keep a client attempting authentication indefinitely. Deployment-level supervision should account for this behavior during shutdown and outage handling.

## Configuration And Deployment Context

This module has no direct environment-variable, file-path, URL, or timeout configuration. The only timing value in the implementation is the fixed 60-second delay. Runtime configuration is supplied through the injected `AgentConfigurationService` and `AgentAuthService` instances.

In the tenant deployment, the OpenFrame client is one of the published client services and is configured alongside the gateway, authorization server, API, and supporting data services. The processor itself does not define gateway routes or tenant-facing API endpoints. It participates in client startup by ensuring that an unauthenticated client does not proceed past this phase until initial authentication succeeds or the owning task is cancelled.

## Lifecycle And Integration Guidance

A typical owner of the processor should:

1. Construct or obtain an `AgentAuthService` and `AgentConfigurationService`.
2. Pass both services to `InitialAuthenticationProcessor::new`.
3. Await `process()` during the client initialization sequence.
4. Start later client activities only after `process()` returns successfully.

The surrounding startup sequence should avoid launching duplicate processors for the same client state unless concurrent authentication is explicitly supported by the authentication service. Because the processor retries internally, a caller should not add an additional tight retry loop around `process()` without considering duplicate work and log volume.

## Testing Considerations

The processor's behavior can be tested around its two injected collaborators and the observable result or log behavior:

- Existing non-empty token: verify that authentication is not invoked and processing succeeds.
- Empty token followed by success: verify that authentication is invoked and processing completes.
- Token read failure: verify that the returned error contains `Failed to read existing access token`.
- Authentication failure: verify that the attempt is treated as retryable and does not immediately return.
- Cancellation during the retry delay: verify that the owning task can stop the processor without requiring a module-specific shutdown API.

A practical test suite should control or abstract the retry delay if it needs to exercise failures without waiting for the production 60-second interval. The current implementation uses `tokio::time::sleep` directly, so timer pausing or a test runtime with controlled time may be needed.

## Source Reference

For the authoritative implementation and exact dependency imports, see the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/initial_authentication_processor.rs).
