# Agent Auth Service

The Agent Auth Service coordinates authentication for the OpenFrame client agent. It selects an authentication flow, obtains an `AgentTokenResponse` through the OpenFrame authentication client, persists the resulting access and refresh tokens through the agent configuration service, and publishes the current access token to the shared token service.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository's OpenFrame client. The source file is [`agent_auth_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_auth_service.rs).

## Module Scope

Agent Auth Service is a coordination layer rather than an HTTP protocol implementation. Its responsibilities are:

- Obtain initial credentials from `AgentConfigurationService`.
- Authenticate with client credentials when no authenticated token session exists.
- Prefer refresh-token authentication during reauthentication.
- Fall back to client-credentials authentication when the refresh flow cannot be used.
- Persist both tokens after every successful authentication.
- Update `SharedTokenService` with the latest access token.
- Return the complete `AgentTokenResponse` to the caller.

The lower-level `AuthClient` owns the token request details. Agent Auth Service supplies credentials and decides which flow to invoke.

## Architecture Overview

```mermaid
flowchart LR
    AgentRuntime["OpenFrame Client Runtime"] --> AgentAuth["Agent Auth Service"]
    AgentAuth --> AuthClient["Auth Client"]
    AgentAuth --> ConfigService["Agent Configuration Service"]
    AgentAuth --> SharedToken["Shared Token Service"]
    AuthClient --> TokenEndpoint["Clients OAuth Token Endpoint"]
    AuthClient --> Deactivation["Deactivation Service"]
    ConfigService --> ConfigFile["Agent Configuration File"]
    SharedToken --> SharedState["Shared Access Token State"]
```

Agent Auth Service is constructed with three collaborators:

| Collaborator | Role in authentication |
| --- | --- |
| `AuthClient` | Sends client-credentials and refresh-token requests to the token endpoint and decodes the response. |
| `AgentConfigurationService` | Reads client credentials and refresh tokens, then persists new access and refresh tokens. |
| `SharedTokenService` | Receives the current access token for other client subsystems that need authenticated access. |

## Core Components

### `AgentAuthService`

`AgentAuthService` is a clonable service object containing the three collaborators required to perform authentication and token propagation. Its public methods are asynchronous and return `anyhow::Result` values.

### `new`

`new` accepts an `AuthClient`, an `AgentConfigurationService`, and a `SharedTokenService`, then stores them in the service. Construction does not perform network I/O or read credentials.

### `authenticate_initial`

`authenticate_initial` performs the initial client-credentials flow:

1. Reads the client ID and client secret from `AgentConfigurationService`.
2. Calls `AuthClient::authenticate_with_secret`.
3. Persists the returned access and refresh tokens.
4. Updates the shared access-token state.
5. Returns the complete token response.

This method is intended for the first successful authentication of an agent or for callers that explicitly require client credentials.

### `reauthenticate`

`reauthenticate` is the normal recovery or renewal entry point. It first attempts refresh-token authentication. If that attempt returns an error, it logs the fallback decision and tries client credentials instead.

The method does not expose which flow succeeded in its return type. Both successful paths return an `AgentTokenResponse` and update local token state in the same way.

### Internal Authentication Helpers

The implementation separates the two reauthentication branches into private helpers:

- `try_refresh_token_authentication` reads the stored refresh token and calls `AuthClient::authenticate_with_refresh_token`.
- `authenticate_with_client_credentials` reads the client ID and client secret and calls `AuthClient::authenticate_with_secret`.
- `save_tokens_to_config` performs the two post-authentication propagation steps shared by every successful flow.

## Authentication Flows

### Initial Client-Credentials Flow

```mermaid
sequenceDiagram
    participant Runtime as Agent Runtime
    participant Service as Agent Auth Service
    participant Config as Agent Configuration Service
    participant Auth as Auth Client
    participant Endpoint as Token Endpoint
    participant Shared as Shared Token Service

    Runtime->>Service: authenticate_initial()
    Service->>Config: get_client_credentials()
    Config-->>Service: client ID and client secret
    Service->>Auth: authenticate_with_secret(credentials)
    Auth->>Endpoint: POST /clients/oauth/token
    Endpoint-->>Auth: AgentTokenResponse
    Auth-->>Service: AgentTokenResponse
    Service->>Config: update_tokens(access, refresh)
    Service->>Shared: update(access)
    Service-->>Runtime: AgentTokenResponse
```

The token request uses the OAuth token endpoint path `/clients/oauth/token` and submits form data with `grant_type=client_credentials`, `client_id`, and `client_secret`. The exact base URL is configured inside `AuthClient` and is not selected by Agent Auth Service.

### Refresh-First Reauthentication

```mermaid
flowchart TD
    Start["Reauthenticate"] --> ReadRefresh["Read Stored Refresh Token"]
    ReadRefresh --> RefreshRequest["Request Token With Refresh Token"]
    RefreshRequest --> RefreshSuccess{"Refresh Succeeds?"}
    RefreshSuccess -->|"Yes"| SaveRefresh["Persist Tokens and Update Shared Token"]
    RefreshSuccess -->|"No"| Credentials["Read Client Credentials"]
    Credentials --> CredentialRequest["Request Token With Client Credentials"]
    CredentialRequest --> CredentialSuccess{"Credentials Succeed?"}
    CredentialSuccess -->|"Yes"| SaveCredentials["Persist Tokens and Update Shared Token"]
    CredentialSuccess -->|"No"| Failure["Return Error"]
```

The refresh request uses the same token endpoint path with form data containing `grant_type=refresh_token` and the stored refresh token. A successful refresh immediately saves the returned tokens and returns. It does not continue to the client-credentials fallback.

## Fallback And Error Handling

The refresh helper treats all refresh errors as unsuccessful for the purpose of the outer fallback decision. In particular:

- HTTP 401 and 403 errors are recognized as token rejection and are logged as reasons to try client credentials.
- Other errors are enriched with the context `Refresh token flow failed` before being returned to the fallback decision.
- Because `reauthenticate` falls back on any error from the refresh helper, failures such as configuration-read errors or transport errors also lead to a client-credentials attempt.

The client-credentials fallback adds the context `Failed to authenticate using client credentials` when the token request fails. Token persistence errors are also contextualized:

- Configuration persistence failures use `Failed to update configuration with new tokens`.
- Shared-token update failures use `Failed to update shared token`.

A failure while saving tokens means authentication is not reported as successful, even if the remote token request itself succeeded. This prevents callers from receiving a successful authentication result when local token state could not be updated.

## Token State And Persistence

`AgentTokenResponse` contains the following fields:

| Field | Purpose |
| --- | --- |
| `access_token` | Short-lived or otherwise active token used by authenticated client operations. |
| `refresh_token` | Token used by the refresh-token authentication flow. |
| `token_type` | Token type returned by the authorization service. |
| `expires_in` | Optional lifetime value returned by the authorization service. |

After either authentication flow succeeds, `save_tokens_to_config` performs these operations in order:

1. Calls `AgentConfigurationService::update_tokens` with cloned access and refresh token values.
2. Calls `SharedTokenService::update` with a cloned access token.
3. Returns success only if both operations succeed.

The service does not itself calculate expiration, rotate credentials, or write configuration files directly. Those concerns belong to the configuration and shared-token services.

## HTTP Boundary

The `AuthClient` implementation used by Agent Auth Service performs the following protocol operations:

| Flow | Method | Path | Content type | Form fields |
| --- | --- | --- | --- | --- |
| Client credentials | `POST` | `/clients/oauth/token` | `application/x-www-form-urlencoded` | `grant_type`, `client_id`, `client_secret` |
| Refresh token | `POST` | `/clients/oauth/token` | `application/x-www-form-urlencoded` | `grant_type`, `refresh_token` |

After receiving the response, `AuthClient` reports the HTTP status to `DeactivationService`. Non-success responses become errors, and successful responses are decoded as `AgentTokenResponse` values.

Agent Auth Service therefore depends on the HTTP client for status handling and response parsing, while retaining responsibility for flow selection and local token propagation.

## Operational Sequence

The following state model summarizes the service's externally visible behavior:

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> InitialCredentials: authenticate_initial
    Ready --> RefreshAttempt: reauthenticate
    InitialCredentials --> Persisting: token received
    RefreshAttempt --> Persisting: refresh accepted
    RefreshAttempt --> CredentialFallback: refresh failed
    CredentialFallback --> Persisting: credentials accepted
    InitialCredentials --> Failed: request or configuration error
    CredentialFallback --> Failed: request or configuration error
    Persisting --> Authenticated: configuration and shared update succeed
    Persisting --> Failed: token propagation error
    Authenticated --> [*]
    Failed --> [*]
```

The service does not maintain an explicit in-memory authentication state machine. The states shown above describe the control-flow outcomes of each invocation.

## Integration Guidance

Callers should use `authenticate_initial` when client credentials are the required source of authority. Callers should use `reauthenticate` for normal token renewal because it preserves the refresh-token preference and automatically recovers through client credentials when refresh authentication fails.

Callers should treat a returned error as an incomplete authentication operation. In particular, they should not assume that a remote token was usable unless the local configuration and shared-token updates also completed successfully.

The service is asynchronous, so callers must await the returned future. The service is clonable, but the underlying configuration service is responsible for coordinating concurrent configuration writes.

## Security Considerations

- Client credentials and refresh tokens are read through `AgentConfigurationService` and are not assembled or persisted directly by Agent Auth Service.
- Access and refresh tokens are copied into request, persistence, and shared-state operations. Implementations that log surrounding errors should avoid including credential values.
- The shared-token update is required for the authenticated client runtime to observe the new access token.
- A rejected refresh token does not terminate the reauthentication attempt immediately; the service deliberately tries client credentials as a recovery path.
- The service does not validate token claims or independently enforce expiration. Those behaviors are outside the shown implementation.

## Dependency Summary

Agent Auth Service belongs to the `openframe-client-core` client library area of the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. Its direct functional dependencies are:

- `AuthClient` for remote OAuth token exchange.
- `AgentConfigurationService` for credential retrieval and token persistence.
- `SharedTokenService` for access-token distribution.
- `AgentTokenResponse` as the authentication result contract.

The implementation source is maintained in the OpenFrame OSS Library at the versioned location linked in the introduction. This document describes the behavior visible in that source and does not infer additional endpoints or authentication routes.
