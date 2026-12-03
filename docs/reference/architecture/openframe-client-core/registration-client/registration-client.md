# Registration Client

The Registration Client is the HTTP boundary used by the OpenFrame client to establish, restore, and remove a machine's registration with the platform. It is implemented in the upstream `openframe-oss-lib` repository and assembled into the OpenFrame client runtime consumed by this repository.

The module supports two registration paths:

- **Initial registration** for a machine without persisted registration credentials.
- **Reinstallation** for a machine with persisted machine information, including its machine identifier and client secret.

It also reports an uninstall event to the platform and classifies responses that indicate the machine is already absent. The implementation is asynchronous, uses `reqwest::Client` for transport, serializes request models as JSON, and returns strongly typed registration responses.

## Source And Ownership

The implementation is defined in the upstream OpenFrame OSS Library:

- [registration_client.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs)

The OpenFrame OSS Tenant consumes the client library as part of its OpenFrame client runtime. The repository ecosystem records the Rust artifact `openframe_agent_lib` at version `0.0.5`; the related OpenFrame OSS Library Maven dependencies are pinned to `7.0.11`.

## Responsibilities

The Registration Client has four primary responsibilities:

1. Store the platform base URL and an injected HTTP client.
2. Select the registration or reinstallation endpoint based on whether machine information is available.
3. Build authentication and identity headers from the initial key and persisted machine credentials.
4. Translate HTTP results into registration responses, retry-aware deregistration outcomes, or actionable errors.

It does not persist credentials itself, generate machine identity data, or implement registration business rules. Those concerns belong to the surrounding client services and model components.

## Architecture Overview

```mermaid
flowchart LR
    Processor["Registration Processor"] --> Client["Registration Client"]
    Config["Initial Configuration"] --> Client
    Machine["Persisted Machine Info"] --> Client
    Models["Registration Request And Response Models"] --> Client
    Client --> Platform["Platform Agent Endpoints"]
    Client --> Errors["Typed Outcomes And Errors"]
```

The client is intentionally narrow: callers provide the initial key, optional persisted machine information, and an `AgentRegistrationRequest`. The client supplies HTTP details and returns an `AgentRegistrationResponse` or an error classification.

## Core Types

### `RegistrationClient`

`RegistrationClient` is a clonable client object containing:

- A `reqwest::Client` used for outbound requests.
- A `base_url` string used to construct platform endpoint URLs.

Its constructor is:

```rust
pub fn new(base_url: String, http_client: Client) -> Result<Self>
```

The constructor currently stores the supplied values and returns the initialized client. HTTP client configuration, TLS behavior, proxy behavior, and connection policy are therefore established by the caller before construction.

### `DeregistrationOutcome`

`DeregistrationOutcome` captures the two non-error outcomes of an uninstall report:

- `Deregistered`: the platform accepted the request.
- `AlreadyGone(StatusCode)`: the platform reports that the machine is unknown, already removed, or that the endpoint is not available yet.

The status code is retained for the `AlreadyGone` case so higher-level services can log or diagnose whether the result was `401`, `403`, `404`, or `410`.

### `RegistrationError`

The registration operation distinguishes a saved-credential failure from other failures:

- `ClientSecretInvalid`: the reinstallation endpoint returned HTTP `401` with an API error code beginning with `CLIENT_SECRET_`.
- `Other(anyhow::Error)`: transport failures, malformed headers, unsuccessful responses that do not match the credential condition, and response-deserialization failures.

This distinction allows a caller to invalidate or repair persisted credentials without treating every registration failure as the same condition.

## Endpoint Selection

The `register` operation chooses its endpoint from the presence of `PersistedMachineInfo`:

| Input state | Endpoint | Headers added |
| --- | --- | --- |
| No persisted machine information | `/clients/api/agents/register` | `X-Initial-Key` and `Content-Type` |
| Persisted machine information available | `/clients/api/agents/reinstall` | `X-Initial-Key`, `X-Client-Secret`, `X-Machine-Id`, and `Content-Type` |

The endpoint is constructed by appending the path to the configured `base_url`. The implementation does not normalize a trailing slash, so callers should provide a base URL whose form does not produce an unintended double slash.

## Registration Flow

```mermaid
flowchart TD
    Start["Caller invokes register"] --> HasInfo{{"Persisted machine info present?"}}
    HasInfo -->|"No"| RegisterUrl["Use agents/register"]
    HasInfo -->|"Yes"| ReinstallUrl["Use agents/reinstall"]
    RegisterUrl --> Headers["Build request headers"]
    ReinstallUrl --> Headers
    Headers --> Request["POST JSON AgentRegistrationRequest"]
    Request --> Response{{"HTTP success?"}}
    Response -->|"Yes"| Decode["Deserialize AgentRegistrationResponse"]
    Response -->|"No"| ErrorBody["Read response body"]
    ErrorBody --> Secret{{"401 with CLIENT_SECRET_* code?"}}
    Secret -->|"Yes"| Invalid["Return ClientSecretInvalid"]
    Secret -->|"No"| Other["Return Other error"]
    Decode --> Result["Return registration response"]
```

### Request Construction

The client creates a `HeaderMap` and inserts:

- `X-Initial-Key`, parsed from the `initial_key` argument.
- `X-Client-Secret`, parsed from `PersistedMachineInfo.client_secret` during reinstallation.
- `X-Machine-Id`, parsed from `PersistedMachineInfo.machine_id` during reinstallation.
- `Content-Type: application/json`.

Header parsing failures are returned before the HTTP request is sent. The registration request is serialized with the `reqwest` JSON helper and sent as a `POST` request.

### Successful Response

Any HTTP status for which `StatusCode::is_success()` is true is treated as successful. The response body is deserialized into `AgentRegistrationResponse`. A successful HTTP status with an invalid or incompatible JSON body is still an error because the client cannot produce the typed result required by its caller.

### Failed Response

For unsuccessful registration responses, the client reads the response body and checks whether the response is the specific invalid-client-secret condition:

- Status must be `401 Unauthorized`.
- The body must deserialize into an object containing a `code` string.
- The code must start with `CLIENT_SECRET_`.

All other unsuccessful responses become an `Other` error containing the status and response body. This preserves server diagnostics for logging and troubleshooting.

## Deregistration Flow

The `deregister` operation reports an uninstall for a machine using the endpoint `/clients/api/agents/uninstall`.

```mermaid
sequenceDiagram
    participant Caller
    participant Client as Registration Client
    participant Platform
    Caller->>Client: deregister(machine_info)
    Client->>Client: Build machine identity headers
    Client->>Client: Create deletedAt timestamp body
    Client->>Platform: POST agents/uninstall
    Platform-->>Client: HTTP response
    alt Success status
        Client-->>Caller: Deregistered
    else 401, 403, 404, or 410
        Client-->>Caller: AlreadyGone(status)
    else Other failure
        Client-->>Caller: Error with status and body
    end
```

The request includes:

- `X-Machine-Id` from persisted machine information.
- `X-Client-Secret` from persisted machine information.
- A JSON body containing `deletedAt`, generated as a UTC RFC 3339 timestamp with microsecond precision.

Although the backend contract does not require the body, the implementation sends one because the GCP load balancer rejects body-less `POST` requests with HTTP `411`.

## Retry Semantics

The helper `is_already_gone` classifies these deregistration statuses as non-retryable absence conditions:

- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `410 Gone`

They produce `DeregistrationOutcome::AlreadyGone` rather than an error. This is useful during uninstall because the desired end state is already satisfied when the platform no longer recognizes the machine. A `404` also covers an endpoint that has not been deployed yet, according to the implementation's documented behavior.

Other unsuccessful deregistration statuses remain errors and include the response status and body. Transport failures, header parsing failures, and request failures are also returned as errors with contextual messages.

## Component Interaction

```mermaid
flowchart TD
    RegistrationService["Agent Registration Service"] --> RegistrationClient["Registration Client"]
    DeregistrationService["Deregistration Service"] --> RegistrationClient
    InitialConfig["Initial Configuration Service"] --> RegistrationService
    MachineInfo["Persisted Machine Information"] --> RegistrationClient
    RegistrationRequest["Agent Registration Request"] --> RegistrationClient
    RegistrationClient --> RegistrationResponse["Agent Registration Response"]
    RegistrationClient --> DeregistrationOutcome["Deregistration Outcome"]
```

The module tree identifies the closest surrounding components as the agent registration service, registration processor, initial configuration service, persisted machine information model, and registration request and response models. The supplied implementation confirms the direct data dependencies on `AgentRegistrationRequest`, `AgentRegistrationResponse`, and `PersistedMachineInfo`. Higher-level orchestration is expected to determine when registration or deregistration should occur and how returned credentials are persisted.

## Data And Error Contracts

### Registration Inputs

`register` accepts:

```rust
pub async fn register(
    &self,
    initial_key: &str,
    machine_info: Option<PersistedMachineInfo>,
    request: AgentRegistrationRequest,
) -> Result<AgentRegistrationResponse, RegistrationError>
```

The optional machine information is the mode switch between initial registration and reinstallation. When present, its machine ID and client secret are sent as headers and are not included in the registration JSON body by this module.

### Deregistration Inputs

`deregister` accepts persisted machine information by reference:

```rust
pub async fn deregister(
    &self,
    machine_info: &PersistedMachineInfo,
) -> Result<DeregistrationOutcome>
```

This operation therefore requires both the machine ID and client secret. It does not require the initial key.

### Error Preservation

The implementation uses contextual errors for failures in these stages:

1. Parsing request headers.
2. Sending the HTTP request.
3. Reading an unsuccessful response body.
4. Deserializing a successful registration response.

For non-special HTTP failures, the status and response body are retained in the error message. Callers should avoid exposing these messages directly to end users if response bodies can contain sensitive server details.

## Operational Considerations

- **Base URL:** Configure the client with the platform URL that serves the `/clients/api/agents/*` routes.
- **Credential handling:** Initial keys, client secrets, and machine IDs are transmitted in HTTP headers. Use the configured HTTP client's TLS and certificate settings appropriate for the deployment.
- **Reinstallation:** A persisted machine record changes both the endpoint and authentication headers; it is not equivalent to a fresh registration.
- **Uninstall idempotency:** `AlreadyGone` is a successful terminal interpretation for cleanup workflows, even though it indicates that the platform did not accept a new deletion operation.
- **Diagnostics:** Preserve status codes and contextual errors in service logs, while applying the repository's normal secret-redaction policy.
- **Response compatibility:** Registration depends on the server returning JSON compatible with `AgentRegistrationResponse`; a successful status alone is insufficient.

## Testing Surface

The source file declares a colocated Rust test module through `registration_client_tests.rs`. The implementation's most important test cases should cover:

- Initial registration endpoint selection.
- Reinstallation endpoint selection and credential headers.
- Invalid header-value handling.
- Successful response deserialization.
- `CLIENT_SECRET_*` detection only for HTTP `401` responses.
- Non-special registration failures preserving status and body.
- Successful deregistration.
- `401`, `403`, `404`, and `410` mapping to `AlreadyGone`.
- Other deregistration failures remaining errors.
- Inclusion of the uninstall `deletedAt` JSON body.

## Limitations And Boundaries

The Registration Client is a transport and response-classification component. It does not define:

- The schema or business meaning of registration model fields.
- Credential persistence or repair policy.
- Retry scheduling or backoff.
- Machine identity generation.
- Platform-side device deletion behavior.
- Authentication flows unrelated to agent registration.

Those concerns should remain in the surrounding services so that this client stays focused on HTTP protocol behavior and stable outcome classification.
