# Services Agent Auth

The Services Agent Auth module authenticates an OpenFrame client agent and keeps the resulting token state available to the rest of the client process. It coordinates three collaborators:

- `AuthClient`, which performs authentication requests.
- `AgentConfigurationService`, which supplies client credentials and refresh tokens and persists newly issued tokens.
- `SharedTokenService`, which publishes the current access token to in-process consumers.

The module is implemented by `AgentAuthService` in the OpenFrame OSS Library client and is consumed at runtime by this repository's OpenFrame client. The implementation source is available in [agent_auth_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_auth_service.rs).

## Module Scope

Services Agent Auth owns authentication orchestration and token propagation. It does not implement the underlying authentication protocol, define credential storage formats, or expose a network endpoint. Those responsibilities are delegated to the collaborators supplied to `AgentAuthService::new`.

The module supports two operational paths:

1. **Initial authentication** uses the configured client ID and client secret.
2. **Reauthentication** prefers the persisted refresh token and falls back to client credentials when the refresh flow is unavailable or rejected with an authorization failure.

The client artifact that contains this service is the `openframe_agent_lib` Cargo artifact. In this tenant's dependency graph, that artifact is consumed at version `v0.0.5`; the OpenFrame OSS Library Maven dependencies are pinned separately at version `7.0.11`.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client Lifecycle Caller"] --> AuthService["AgentAuthService"]
    AuthService --> AuthClient["AuthClient"]
    AuthService --> ConfigService["AgentConfigurationService"]
    AuthService --> SharedToken["SharedTokenService"]
    AuthClient --> AuthBackend["Authentication Backend"]
    ConfigService --> CredentialStore["Agent Configuration Store"]
    SharedToken --> TokenConsumers["In-Process Token Consumers"]
```

`AgentAuthService` is a thin orchestration layer. It obtains the input needed for a selected flow, delegates the authentication operation, persists the returned token pair, and updates the shared access-token view.

## Core Components

### AgentAuthService

`AgentAuthService` is cloneable and stores one instance of each dependency required for authentication. Its public methods are:

- `new(auth_client, config_service, shared_token_service) -> Self`: constructs the service from already-configured collaborators.
- `authenticate_initial() -> Result<AgentTokenResponse>`: performs the first client-credential authentication.
- `reauthenticate() -> Result<AgentTokenResponse>`: attempts refresh-token authentication, then falls back to client credentials when appropriate.

The implementation also contains private helpers that isolate the two reauthentication strategies and the common token-save operation:

- `try_refresh_token_authentication()` attempts the refresh flow.
- `authenticate_with_client_credentials()` performs the credential fallback.
- `save_tokens_to_config()` updates durable configuration and the shared in-memory token.

### AuthClient

`AuthClient` is responsible for the actual authentication calls. Services Agent Auth uses two operations:

- `authenticate_with_secret(client_id, client_secret)` for initial authentication and fallback authentication.
- `authenticate_with_refresh_token(refresh_token)` for normal reauthentication.

The service does not construct HTTP requests directly and does not interpret successful response fields beyond forwarding the `access_token` and `refresh_token` values in the returned `AgentTokenResponse`.

### AgentConfigurationService

`AgentConfigurationService` supplies authentication inputs and persists outputs. Services Agent Auth calls:

- `get_client_credentials()` to retrieve the client ID and client secret.
- `get_refresh_token()` to retrieve the persisted refresh token.
- `update_tokens(access_token, refresh_token)` to persist the latest token pair.

Credential retrieval errors are returned to the caller. Token persistence is part of the authentication operation: a successful remote response is not considered a completed service operation if its tokens cannot be saved.

### SharedTokenService

`SharedTokenService::update(access_token)` replaces the process-wide or shared access-token value used by other client components. The update occurs after configuration persistence succeeds, so the shared token is not advanced when durable token storage fails.

## Authentication Flows

### Initial Authentication

`authenticate_initial` is intended for the first authentication of an agent or for an explicit initial-authentication path. It follows this sequence:

1. Read the client ID and client secret from `AgentConfigurationService`.
2. Send those credentials through `AuthClient::authenticate_with_secret`.
3. Persist the returned access token and refresh token.
4. Update `SharedTokenService` with the returned access token.
5. Return the complete `AgentTokenResponse`.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Service as AgentAuthService
    participant Config as AgentConfigurationService
    participant Auth as AuthClient
    participant Shared as SharedTokenService
    Caller->>Service: authenticate_initial()
    Service->>Config: get_client_credentials()
    Config-->>Service: client ID and client secret
    Service->>Auth: authenticate_with_secret(credentials)
    Auth-->>Service: AgentTokenResponse
    Service->>Config: update_tokens(access token, refresh token)
    Config-->>Service: persisted
    Service->>Shared: update(access token)
    Shared-->>Service: updated
    Service-->>Caller: AgentTokenResponse
```

### Reauthentication With a Refresh Token

`reauthenticate` first calls `try_refresh_token_authentication`. That helper reads the refresh token and passes it to `AuthClient`. When authentication succeeds, the new token pair is saved and the new access token is shared before the response is returned.

This path supports token rotation because both the returned access token and returned refresh token are persisted, rather than retaining only the original refresh token.

### Reauthentication Fallback

If the refresh-token attempt returns an error, `reauthenticate` invokes client-credential authentication. The fallback reads the current client credentials, authenticates with them, persists the new token pair, updates the shared token, and returns the resulting response.

The implementation logs that it is using client credentials for the fallback path. It does not expose the client secret or token values in these log messages.

```mermaid
flowchart TD
    Start["Reauthenticate"] --> ReadRefresh["Read Refresh Token"]
    ReadRefresh --> RefreshCall["Authenticate With Refresh Token"]
    RefreshCall --> RefreshResult{{"Refresh Succeeds?"}}
    RefreshResult -->|"Yes"| SaveRefresh["Save Returned Tokens"]
    SaveRefresh --> UpdateRefresh["Update Shared Access Token"]
    UpdateRefresh --> ReturnRefresh["Return Token Response"]
    RefreshResult -->|"No"| CredentialFallback["Read Client Credentials"]
    CredentialFallback --> CredentialCall["Authenticate With Client Credentials"]
    CredentialCall --> SaveCredential["Save Returned Tokens"]
    SaveCredential --> UpdateCredential["Update Shared Access Token"]
    UpdateCredential --> ReturnCredential["Return Token Response"]
```

## Error And Fallback Behavior

The service uses `anyhow::Result` throughout its public and private operations. Errors from credential retrieval, authentication, configuration persistence, and shared-token updates are propagated to the caller.

Refresh-token errors receive special treatment:

- If the error text contains `401` or `403`, the service logs that the refresh token was rejected and returns the error to `reauthenticate`, which triggers the client-credential fallback.
- Other refresh errors are augmented with the context `Refresh token flow failed` and also cause the current implementation to proceed to the fallback through `reauthenticate`.

This means the current public reauthentication behavior is intentionally resilient: any unsuccessful refresh attempt leads to a client-credential attempt. The distinction between authorization rejection and other refresh failures is retained in logging and error context, but it does not prevent fallback.

If the fallback fails, its error is augmented with `Failed to authenticate using client credentials`. If token persistence fails, the error is augmented with `Failed to update configuration with new tokens`. If shared-token propagation fails, the error is augmented with `Failed to update shared token`.

## Token State Invariants

The implementation establishes the following state rules:

1. A returned `AgentTokenResponse` has passed remote authentication.
2. The service attempts to persist both returned token fields before completing successfully.
3. The shared access token is updated only after configuration persistence succeeds.
4. Refresh-token rotation is preserved because the newly returned refresh token replaces the previous persisted value.
5. A failure in persistence or shared-token propagation turns an otherwise successful authentication response into an error.

These rules reduce the chance that different parts of the client use different generations of an access token after authentication.

## Dependency Relationships

The direct dependency direction is intentionally one-way: the service depends on lower-level authentication and state services, while those services do not need to know about the orchestration policy implemented here.

```mermaid
flowchart TD
    AgentAuth["AgentAuthService"] -->|"reads credentials"| AgentConfig["AgentConfigurationService"]
    AgentAuth -->|"calls authentication"| AuthClientNode["AuthClient"]
    AgentAuth -->|"persists token pair"| AgentConfig
    AgentAuth -->|"publishes access token"| SharedTokenNode["SharedTokenService"]
    AuthClientNode -->|"returns token response"| AgentAuth
```

The broader client service layer contains related responsibilities such as agent registration, initial authentication processing, token refresh scheduling, and configuration management. Those components may invoke or coordinate with Services Agent Auth, but the provided implementation does not define their call graph or lifecycle policy. This document therefore describes them as adjacent responsibilities rather than asserting a specific caller.

## Lifecycle And Concurrency Considerations

`AgentAuthService` exposes asynchronous authentication methods, so network and configuration operations can be awaited without blocking the calling thread. The service itself contains no mutex, retry loop, timer, or cancellation policy. Scheduling and serialization of reauthentication are responsibilities of the caller or of the surrounding client services.

Because authentication updates shared state, callers should avoid overlapping token updates unless the surrounding lifecycle guarantees ordering. In particular, concurrent refresh and credential flows could otherwise allow an older response to overwrite a newer token pair. No synchronization mechanism is visible in this module.

## Observability

The service emits informational tracing messages for the major reauthentication decisions:

- successful refresh-token authentication,
- refresh-token rejection with authorization status,
- transition to client-credential fallback.

The implementation does not log credential values, refresh-token values, access-token values, or the complete authentication response. Error contexts identify the failed stage without adding secret material.

## Security Considerations

- Client credentials and token values are passed between collaborators but are not included in the informational log messages shown in the implementation.
- The refresh token is used preferentially during reauthentication, reducing unnecessary client-credential exchanges during normal operation.
- Authorization failures from the refresh flow cause a fallback rather than repeated use of a rejected refresh token.
- Token persistence and shared-token propagation are both treated as required post-authentication steps.
- The service does not itself define storage encryption, access control, TLS configuration, or token expiry handling. Those concerns belong to the configuration, HTTP, and scheduling layers that provide its collaborators.

## Testing Guidance

Tests for Services Agent Auth should verify behavior through mocked or test implementations of the three collaborators:

1. `authenticate_initial` reads client credentials, invokes secret authentication, saves both returned tokens, updates the shared access token, and returns the response.
2. `reauthenticate` uses the refresh token when that operation succeeds.
3. A refresh failure causes a client-credential attempt.
4. A rotated refresh token is persisted along with the new access token.
5. Credential retrieval failures stop the flow before an authentication request.
6. Authentication failures do not update configuration or shared token state.
7. Configuration-update failures prevent the shared token from being updated.
8. Shared-token failures are returned with the expected error context.
9. Errors from the refresh path preserve the distinction between authorization rejection and other failures in their context or observable logging, while both still exercise the fallback behavior.

Tests should use non-sensitive placeholder values and should assert collaborator calls and ordering rather than inspecting implementation-private fields.

## Operational Summary

Services Agent Auth is the client-side authentication boundary for an OpenFrame agent. It offers a reliable two-stage reauthentication policy, centralizes token persistence, and synchronizes the current access token with in-process consumers. Its correctness depends on the supplied `AuthClient`, `AgentConfigurationService`, and `SharedTokenService` implementations, while its scheduling, retry timing, and lifecycle integration remain outside the module.
