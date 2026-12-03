# Program Correlation

## Overview

The Program Correlation module is the client-integration slice associated with the RMM software matching service. In this repository's module tree, it is assembled from the `openframe-client` implementation supplied by the OpenFrame OSS Library and executed by the tenant's client runtime.

The available core components establish three responsibilities:

- Construct an authenticated HTTP client with machine identity, timeout, TLS, and connection-management policy.
- Authenticate an agent with either client credentials or a refresh token.
- Register, reinstall, and deregister an agent while classifying recoverable machine-credential and already-removed conditions.

The implementation is Rust code from the `openframe_agent_lib` artifact. The tenant repository supplies the runtime context that consumes this library; the component definitions documented here come from the OpenFrame OSS Library at version `7.0.11` in the tenant dependency graph.

## Scope and Responsibilities

Program Correlation is not a standalone web server or database module. It is an outbound HTTP boundary used by an OpenFrame client to establish and maintain the relationship between a machine and the platform.

Its responsibilities are:

1. Build a reusable `reqwest::Client` with a machine identifier in the default headers.
2. Send OAuth token requests to the platform's client token endpoint.
3. Notify the deactivation service of gateway status results during authentication.
4. Register a new machine or reinstall an existing machine using the appropriate endpoint and headers.
5. Report uninstall activity to the platform.
6. Convert selected HTTP outcomes into domain-level results so callers can decide whether to retry, re-register, or continue shutdown.

Its responsibilities do not include token persistence, machine-information persistence, retry scheduling, UI behavior, or the implementation of the deactivation service. Those concerns are supplied by callers and collaborating services in the broader client runtime.

## Module Position

The module is nested under the RMM software matching area of the data and service hierarchy, but the supplied components are client transport and lifecycle primitives. The source implementation is shared library code rather than tenant-local Rust code.

```mermaid
flowchart TD
    TenantRuntime["Tenant Client Runtime"] --> ProgramCorrelation["Program Correlation"]
    ProgramCorrelation --> HttpFactory["HTTP Client Factory"]
    ProgramCorrelation --> AuthClient["Authentication Client"]
    ProgramCorrelation --> RegistrationClient["Registration Client"]
    HttpFactory --> Reqwest["reqwest HTTP Client"]
    AuthClient --> PlatformGateway["Platform Gateway"]
    RegistrationClient --> PlatformGateway
    AuthClient --> Deactivation["Deactivation Service"]
```

## Source Components

### HTTP Client Factory

Source: [HTTP client factory in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/http_client_factory.rs)

The `build_agent_http_client` function creates the shared `reqwest::Client` used by the other client objects.

Inputs:

- `machine_id`: value placed in the library's `MACHINE_ID_HEADER` default header.
- `timeout`: request timeout applied to the client.
- `accept_invalid_certs`: controls whether invalid TLS certificates are accepted.

Behavior:

- Parses the machine identifier as an HTTP header value and returns an error if it is invalid.
- Applies the machine identifier to every request through default headers.
- Disables proxy use with `no_proxy()`.
- Disables idle connection reuse by setting `pool_max_idle_per_host(0)`. The source comment states that this forces a fresh DNS lookup for each request.
- Returns a constructed `reqwest::Client` or an error from client construction.

The TLS bypass option is explicit and caller-controlled. It should be enabled only in environments where that behavior is intentional.

### Authentication Client

Source: [Authentication client in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs)

The `AuthClient` stores three dependencies:

- A shared `reqwest::Client`.
- A platform `base_url`.
- An `Arc<DeactivationService>` used to process gateway status codes.

It exposes two asynchronous authentication paths.

#### Client-Credential Authentication

`authenticate_with_secret` posts form data to:

```text
{base_url}/clients/oauth/token
```

The request uses `application/x-www-form-urlencoded` and sends:

- `grant_type=client_credentials`
- `client_id`
- `client_secret`

After receiving the response, the client passes the HTTP status to `DeactivationService::on_gateway_status`. A successful response is deserialized into `AgentTokenResponse`. A failed request returns an error containing the status and response body, while transport and JSON parsing failures are wrapped with context.

#### Refresh-Token Authentication

`authenticate_with_refresh_token` uses the same token endpoint and content type, but sends:

- `grant_type=refresh_token`
- `refresh_token`

The response status is also passed to the deactivation service. Non-success responses return an error containing the HTTP status; successful responses are deserialized into `AgentTokenResponse`.

### Registration Client

Source: [Registration client in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs)

The `RegistrationClient` combines a base URL with the shared HTTP client. It supports registration, reinstall, and uninstall reporting.

#### Registration and Reinstallation

The `register` method selects its endpoint based on whether persisted machine information is present:

- No persisted machine information: `{base_url}/clients/api/agents/register`
- Persisted machine information present: `{base_url}/clients/api/agents/reinstall`

Both requests are JSON POST requests and include `X-Initial-Key`. Reinstallation additionally includes:

- `X-Client-Secret`
- `X-Machine-Id`

A successful response is deserialized into `AgentRegistrationResponse`.

The method classifies an HTTP 401 response with a JSON error code beginning with `CLIENT_SECRET_` as `RegistrationError::ClientSecretInvalid`. This gives callers a precise signal that saved credentials should not be treated as valid. Other transport, validation, server, and parsing failures are represented as `RegistrationError::Other` through the wrapped error.

#### Deregistration

The `deregister` method posts to:

```text
{base_url}/clients/api/agents/uninstall
```

It authenticates with `X-Machine-Id` and `X-Client-Secret`. The request includes a JSON object with a UTC `deletedAt` timestamp formatted with microsecond precision. The source notes that a body is required because the load balancer rejects body-less POST requests with HTTP 411, although the backend contract does not otherwise require the body.

The result is classified as:

- `Deregistered` for any successful status.
- `AlreadyGone(status)` for 401, 403, 404, or 410, meaning the platform already forgot the machine or the endpoint is not deployed.
- An error for all other failures.

## Architecture

```mermaid
flowchart LR
    Runtime["OpenFrame Client Runtime"] --> Factory["build_agent_http_client"]
    Factory --> SharedClient["Configured reqwest Client"]
    SharedClient --> Auth["AuthClient"]
    SharedClient --> Registration["RegistrationClient"]
    Auth --> TokenEndpoint["/clients/oauth/token"]
    Registration --> RegisterEndpoint["/clients/api/agents/register"]
    Registration --> ReinstallEndpoint["/clients/api/agents/reinstall"]
    Registration --> UninstallEndpoint["/clients/api/agents/uninstall"]
    Auth --> DeactivationService["DeactivationService"]
```

The architecture deliberately separates transport construction from endpoint-specific behavior. This allows authentication and registration clients to share machine identity, timeout, TLS, proxy, and connection-pool policy without duplicating HTTP client setup.

## End-to-End Data Flow

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Factory as HTTP Client Factory
    participant Auth as AuthClient
    participant Registration as RegistrationClient
    participant Gateway as Platform Gateway
    participant Deactivation as Deactivation Service

    Runtime->>Factory: Build client with machine ID and policy
    Factory-->>Runtime: Configured reqwest client
    Runtime->>Registration: Register or reinstall with machine data
    Registration->>Gateway: POST registration endpoint
    Gateway-->>Registration: Registration response or error
    Registration-->>Runtime: Registration response or classified error
    Runtime->>Auth: Authenticate with secret or refresh token
    Auth->>Gateway: POST OAuth token endpoint
    Gateway-->>Auth: Token response or failure
    Auth->>Deactivation: Process gateway status
    Auth-->>Runtime: Agent token response or error
    Runtime->>Registration: Report uninstall
    Registration->>Gateway: POST uninstall with deletion timestamp
    Gateway-->>Registration: HTTP status
    Registration-->>Runtime: Deregistered, already gone, or error
```

## Process Flows

### Authentication Flow

```mermaid
flowchart TD
    Start["Authentication Requested"] --> Mode{"Credential Mode"}
    Mode -->|"Client credentials"| SecretForm["Build Client Credentials Form"]
    Mode -->|"Refresh token"| RefreshForm["Build Refresh Token Form"]
    SecretForm --> TokenRequest["POST OAuth Token Endpoint"]
    RefreshForm --> TokenRequest
    TokenRequest --> Status["Read HTTP Status"]
    Status --> DeactivationCheck["Notify Deactivation Service"]
    DeactivationCheck --> Success{"Successful Response?"}
    Success -->|"Yes"| ParseToken["Deserialize Agent Token Response"]
    Success -->|"No"| AuthError["Return Authentication Error"]
    ParseToken --> Complete["Return Token Response"]
```

### Registration Flow

```mermaid
flowchart TD
    RegistrationStart["Registration Requested"] --> Existing{"Persisted Machine Info?"}
    Existing -->|"No"| NewEndpoint["Use Register Endpoint"]
    Existing -->|"Yes"| ReinstallEndpoint["Use Reinstall Endpoint"]
    NewEndpoint --> Headers["Add Initial Key and JSON Headers"]
    ReinstallEndpoint --> ExistingHeaders["Add Initial Key, Client Secret, and Machine ID"]
    Headers --> Send["POST Registration Request"]
    ExistingHeaders --> Send
    Send --> Response{"HTTP Response"}
    Response -->|"Success"| RegistrationResult["Deserialize Registration Response"]
    Response -->|"401 with CLIENT_SECRET Code"| InvalidSecret["Return ClientSecretInvalid"]
    Response -->|"Other Failure"| OtherError["Return Other Error"]
```

### Deregistration Flow

```mermaid
flowchart TD
    UninstallStart["Uninstall Reporting Requested"] --> BuildBody["Build UTC deletedAt Body"]
    BuildBody --> SendUninstall["POST Uninstall Endpoint"]
    SendUninstall --> UninstallStatus{"HTTP Status"}
    UninstallStatus -->|"2xx"| Removed["Return Deregistered"]
    UninstallStatus -->|"401, 403, 404, or 410"| Gone["Return AlreadyGone"]
    UninstallStatus -->|"Other"| Failed["Return Error"]
```

## HTTP Contract Summary

| Operation | Method | Endpoint | Authentication or identity | Success result |
| --- | --- | --- | --- | --- |
| Client-credential authentication | POST | `/clients/oauth/token` | Form client ID and client secret | `AgentTokenResponse` |
| Refresh-token authentication | POST | `/clients/oauth/token` | Form refresh token | `AgentTokenResponse` |
| Initial registration | POST | `/clients/api/agents/register` | `X-Initial-Key` | `AgentRegistrationResponse` |
| Reinstallation | POST | `/clients/api/agents/reinstall` | `X-Initial-Key`, `X-Client-Secret`, `X-Machine-Id` | `AgentRegistrationResponse` |
| Uninstall reporting | POST | `/clients/api/agents/uninstall` | `X-Client-Secret`, `X-Machine-Id` | `DeregistrationOutcome` |

The authentication requests use form encoding. Registration and deregistration requests use JSON. The shared HTTP client also supplies the machine identity default header created by `build_agent_http_client`.

## Error Handling and Recovery Semantics

The module distinguishes failures that callers can act on from generic failures.

### Transport and Serialization Errors

Network failures, invalid header values, client construction failures, and response deserialization failures are returned as contextual errors. The context identifies the failed operation, such as sending a token request or parsing a token response.

### Invalid Saved Credentials

Registration treats a 401 response with an API error code beginning with `CLIENT_SECRET_` as `ClientSecretInvalid`. This is more actionable than exposing only the status code: a caller can discard or repair persisted machine credentials and choose a fresh registration path.

### Already-Removed Machines

Deregistration treats 401, 403, 404, and 410 as `AlreadyGone`. These statuses indicate that retrying the uninstall request is not useful because the platform has already forgotten the machine or the endpoint is not available. The original status is preserved in the outcome for logging and diagnostics.

### Gateway Deactivation Signals

Both authentication paths notify the deactivation service with the received status. This means authentication responses can participate in client deactivation behavior without coupling the authentication methods to the deactivation policy itself.

## Configuration and Operational Considerations

The module receives configuration through constructor and factory arguments rather than reading environment variables directly.

- `base_url` determines the platform host and is used to build every endpoint URL.
- `machine_id` is validated before being installed as a default request header.
- `timeout` bounds request duration for the shared client.
- `accept_invalid_certs` changes TLS validation behavior and should be controlled by an explicit environment policy.
- `no_proxy()` means requests bypass configured proxies.
- `pool_max_idle_per_host(0)` favors fresh DNS resolution over idle connection reuse, which may help environments where service addresses change but can increase connection overhead.

The source does not define retry loops. Retry and backoff decisions belong to the calling services. In particular, callers should respect `AlreadyGone` and should not blindly retry `ClientSecretInvalid`.

## Security Considerations

- Client secrets and refresh tokens are submitted only through the token request body; callers remain responsible for protecting them in memory and logs.
- Registration and deregistration credentials are sent in headers. Request and error logging must avoid recording those headers.
- Authentication failures may include response bodies in the client-credential error path. Logging such errors should be reviewed to prevent accidental exposure of sensitive server details.
- Accepting invalid certificates disables an important TLS verification control. It should be restricted to controlled development or bootstrap scenarios.
- The machine identifier is installed as a default header on all requests made by the shared client, so the client must not be reused across machines.

## Component Relationships

| Component | Role | Collaborators | Main output |
| --- | --- | --- | --- |
| `build_agent_http_client` | Shared transport construction | `reqwest`, machine ID constant | Configured HTTP client |
| `AuthClient::new` | Authentication client construction | HTTP client, `DeactivationService` | `AuthClient` |
| `authenticate_with_secret` | Client-credential authentication | Platform token endpoint, deactivation service | `AgentTokenResponse` or error |
| `authenticate_with_refresh_token` | Refresh-token authentication | Platform token endpoint, deactivation service | `AgentTokenResponse` or error |
| `RegistrationClient::new` | Registration client construction | HTTP client, base URL | `RegistrationClient` |
| `register` | Initial registration or reinstall | Registration endpoints, persisted machine information | `AgentRegistrationResponse` or classified error |
| `deregister` | Uninstall reporting | Uninstall endpoint, persisted machine information | `DeregistrationOutcome` or error |

## Maintenance Guidance

When changing this module, preserve the boundary between transport policy and lifecycle behavior:

1. Update the shared client factory when machine-wide HTTP behavior changes.
2. Update authentication methods when the OAuth contract changes, including form field names and token response shape.
3. Update registration logic when endpoint selection, headers, or API error codes change.
4. Preserve domain-level outcome classification so higher-level services can make deterministic recovery decisions.
5. Keep source and runtime versions aligned with the OpenFrame OSS Library dependency used by the tenant.
6. Add or update tests for status classification, endpoint selection, header construction, and response parsing when behavior changes.

## Summary

Program Correlation provides the outbound client boundary for associating an OpenFrame client machine with the platform. It centralizes HTTP construction, supports two authentication mechanisms, selects registration versus reinstallation based on persisted machine state, and reports uninstall activity with explicit outcome classification. Its most important design property is the conversion of low-level HTTP responses into lifecycle-aware results that the surrounding client runtime can use safely.