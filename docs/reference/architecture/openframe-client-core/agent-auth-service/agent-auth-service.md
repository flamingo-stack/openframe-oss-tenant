# Agent Auth Service

The Agent Auth Service is the authentication orchestration component for the OpenFrame client agent. It obtains OAuth tokens from the OpenFrame authorization endpoint, persists the resulting access and refresh tokens, and publishes the current access token to the client’s secured shared-token store.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs as part of this repository’s `openframe-client` application. The source file is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_auth_service.rs).

## Purpose And Scope

Agent Auth Service centralizes the agent’s two authentication paths:

- **Initial authentication** uses the configured client ID and client secret.
- **Reauthentication** first attempts the persisted refresh token and falls back to client credentials when the refresh token is rejected or otherwise unusable.

The service does not construct HTTP requests directly. It delegates token exchange to `AuthClient`, reads and persists credentials through `AgentConfigurationService`, and stores the active access token through `SharedTokenService`.

## Module Position

Agent Auth Service belongs to the service layer of `openframe-client-core`. Its immediate runtime collaborators are the authentication client, persisted agent configuration, and encrypted shared-token storage.

```mermaid
flowchart LR
    AgentRuntime["OpenFrame Client Runtime"] --> AuthService["Agent Auth Service"]
    AuthService --> AuthClient["Auth Client"]
    AuthService --> ConfigService["Agent Configuration Service"]
    AuthService --> SharedToken["Shared Token Service"]
    AuthClient --> TokenEndpoint["/clients/oauth/token"]
    ConfigService --> ConfigFile["Agent Configuration File"]
    SharedToken --> SecureStore["Secured Shared-Token File"]
```

The service is implemented by the `AgentAuthService` struct in the OpenFrame OSS Library. The library is consumed by this repository through the `openframe_agent_lib` client artifact.

## Core Components

### `AgentAuthService`

`AgentAuthService` is a clonable service object containing three dependencies:

- `AuthClient` for OAuth token requests.
- `AgentConfigurationService` for reading client credentials and refresh tokens and for persisting new tokens.
- `SharedTokenService` for securely publishing the current access token to other local client processes or components.

The constructor, `new`, stores these collaborators without performing I/O or authentication.

### `authenticate_initial`

`authenticate_initial` performs the first client authentication:

1. Reads the client ID and client secret from the agent configuration.
2. Calls `AuthClient::authenticate_with_secret`.
3. Persists both returned tokens through `AgentConfigurationService::update_tokens`.
4. Writes the returned access token to the shared-token store.
5. Returns the complete `AgentTokenResponse`.

This path uses the OAuth `client_credentials` grant. It is appropriate when the agent has client credentials but does not yet have a usable refresh token.

### `reauthenticate`

`reauthenticate` is the resilient authentication entry point. It tries refresh-token authentication first. If that attempt returns an error, it invokes the client-credentials fallback.

The refresh-token attempt is intentionally isolated in the private `try_refresh_token_authentication` method. A successful response is saved immediately and returned. A failure is either returned as-is, to trigger fallback, or enriched with the context `Refresh token flow failed` when the failure is not a recognized authorization rejection.

### `save_tokens_to_config`

`save_tokens_to_config` is the common post-authentication path. It updates both token destinations in sequence:

1. The access token and refresh token are written to the agent configuration.
2. The access token is encrypted and atomically written to the secured shared-token file.

A failure in either operation causes the authentication operation to fail. This prevents callers from treating an authentication response as fully usable when local token persistence did not complete.

## Authentication Flows

### Initial Client-Credentials Flow

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Service as Agent Auth Service
    participant Config as Agent Configuration Service
    participant Auth as Auth Client
    participant Endpoint as Authorization Endpoint
    participant Shared as Shared Token Service

    Runtime->>Service: authenticate_initial()
    Service->>Config: get_client_credentials()
    Config-->>Service: client_id and client_secret
    Service->>Auth: authenticate_with_secret(credentials)
    Auth->>Endpoint: POST /clients/oauth/token
    Endpoint-->>Auth: AgentTokenResponse
    Auth-->>Service: AgentTokenResponse
    Service->>Config: update_tokens(access_token, refresh_token)
    Service->>Shared: update(access_token)
    Service-->>Runtime: AgentTokenResponse
```

The request sent by `AuthClient` uses form encoding with the following grant and credentials:

```text
grant_type=client_credentials
client_id=<configured client identifier>
client_secret=<configured client secret>
```

The authorization endpoint is formed by appending `/clients/oauth/token` to the configured service base URL. The response is deserialized into `AgentTokenResponse`.

### Refresh-Token Reauthentication Flow

```mermaid
flowchart TD
    Start["Reauthentication requested"] --> ReadRefresh["Read persisted refresh token"]
    ReadRefresh --> RefreshRequest["Request token with refresh token"]
    RefreshRequest --> RefreshResult{{"Refresh succeeds?"}}
    RefreshResult -->|"Yes"| PersistRefresh["Persist access and refresh tokens"]
    PersistRefresh --> PublishRefresh["Publish access token securely"]
    PublishRefresh --> ReturnRefresh["Return token response"]
    RefreshResult -->|"No"| ErrorClass{{"HTTP 401 or 403?"}}
    ErrorClass -->|"Yes"| Credentials["Read client credentials"]
    ErrorClass -->|"No"| ContextError["Return contextual refresh error"]
    Credentials --> CredentialRequest["Request token with client credentials"]
    CredentialRequest --> PersistCredentials["Persist access and refresh tokens"]
    PersistCredentials --> PublishCredentials["Publish access token securely"]
    PublishCredentials --> ReturnCredentials["Return token response"]
```

The refresh request uses form encoding with the following values:

```text
grant_type=refresh_token
refresh_token=<persisted refresh token>
```

When the refresh endpoint responds with HTTP 401 or 403, the service treats the refresh token as rejected and falls back to client credentials. Other errors retain their original failure while adding refresh-flow context. This distinction makes authorization rejection recoverable while preserving diagnostic information for transport, parsing, or infrastructure failures.

## Component Responsibilities

| Component | Responsibility | Interaction With Agent Auth Service |
| --- | --- | --- |
| `AgentAuthService` | Selects the authentication strategy and coordinates token persistence | Owns the authentication workflow |
| `AuthClient` | Sends OAuth form requests and parses token responses | Performs client-credentials and refresh-token exchanges |
| `AgentConfigurationService` | Reads credentials and persists token fields | Supplies input credentials and stores access and refresh tokens |
| `SharedTokenService` | Encrypts and atomically writes the active access token | Makes the current access token available through secured local storage |
| `AgentTokenResponse` | Represents the authorization response | Carries access token, refresh token, token type, and optional expiry |
| Deactivation handling in `AuthClient` | Observes gateway response status | Receives each token endpoint status through the authentication client |

## Data And State Transitions

```mermaid
flowchart LR
    Credentials["Client ID and Secret"] --> ClientGrant["Client-Credentials Grant"]
    Refresh["Persisted Refresh Token"] --> RefreshGrant["Refresh-Token Grant"]
    ClientGrant --> Response["Agent Token Response"]
    RefreshGrant --> Response
    Response --> ConfigTokens["Configuration Access and Refresh Tokens"]
    Response --> ActiveAccess["Active Access Token"]
    ActiveAccess --> Encrypted["Encrypted Shared Token"]
    Encrypted --> LocalConsumers["Local Client Consumers"]
```

`AgentTokenResponse` contains:

- `access_token`: the bearer token used for authenticated client operations.
- `refresh_token`: the token used to obtain a replacement access token.
- `token_type`: the token scheme returned by the authorization service.
- `expires_in`: an optional lifetime in seconds.

The service persists the access and refresh tokens in the agent configuration and writes only the access token to the shared-token store. `SharedTokenService::update` encrypts the access token before using an atomic write, so the shared-token file is not intentionally exposed as plaintext and readers do not observe a partially written value.

## Error Handling And Recovery

Agent Auth Service propagates failures using `anyhow::Result` and adds context at persistence boundaries:

- Failure to read client credentials or a refresh token is returned from the configuration service.
- Failure during the refresh exchange can trigger client-credentials fallback.
- HTTP 401 and 403 from the refresh flow are interpreted as refresh-token rejection.
- Other refresh errors receive the `Refresh token flow failed` context.
- Failure to persist configuration tokens receives the `Failed to update configuration with new tokens` context.
- Failure to update the secured shared token receives the `Failed to update shared token` context.
- Failure in the client-credentials fallback receives the `Failed to authenticate using client credentials` context.

The fallback is therefore limited to errors from the refresh attempt. A failure after a successful token exchange, such as a configuration write failure or shared-token write failure, is not silently converted into another authentication attempt.

## Security Considerations

- Client credentials are read from the agent configuration service and passed only to the authentication client for the token exchange.
- Refresh tokens are used as authentication input but are not written to the shared-token store.
- The access token written by `SharedTokenService` is encrypted using the service’s shared-token mechanism.
- Shared-token persistence uses an atomic file write.
- The configuration service serializes token updates with a write lock, reducing the risk that concurrent read-modify-write operations overwrite unrelated configuration fields.
- Authentication responses are not considered complete until both configuration persistence and shared-token publication succeed.

## Operational Sequence

The expected operational sequence for an agent is:

1. Agent configuration contains client credentials.
2. Initial authentication obtains an access token and refresh token.
3. Both tokens are persisted to configuration.
4. The access token is published to secured shared storage.
5. Later reauthentication attempts the refresh token first.
6. If the authorization server rejects the refresh token with 401 or 403, client credentials establish a new token pair.
7. The newly issued tokens replace the persisted values and the shared access token is refreshed.

## Dependency And Integration Boundary

Agent Auth Service is a client-side service, not an HTTP controller or standalone server. Its network boundary is the authorization endpoint exposed through the configured OpenFrame service base URL. Its local boundaries are the agent configuration file and secured shared-token storage.

The implementation comes from the OpenFrame OSS Library’s `openframe_agent_lib` artifact, pinned by this repository according to the repository dependency graph. The service is assembled into the `openframe-client` runtime alongside the broader client service layer, including registration, session, token refresh, and connection-management services.

## Implementation Reference

The complete implementation is maintained in the OpenFrame OSS Library:

- [Agent Auth Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_auth_service.rs)

The source reference is external because Agent Auth Service is provided by the upstream library and consumed by this repository’s client application.
