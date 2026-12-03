# Registration Client

The Registration Client module is the HTTP boundary used by the OpenFrame client to establish, restore, and remove an agent's registration with the platform. It is implemented in the `openframe_agent_lib` client library and consumed at runtime by this repository's OpenFrame client application.

The module provides one client type, `RegistrationClient`, and two lifecycle operations:

- **Registration**: chooses a first-time registration or reinstall request based on whether persisted machine credentials are available.
- **Deregistration**: reports an uninstall and distinguishes successful deletion from states where retrying cannot help.

The implementation is located in [`registration_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs) in OpenFrame OSS Library.

## Role in the Client Architecture

Registration Client sits between the client services that manage agent lifecycle and the platform's agent registration API. It does not persist credentials, construct machine identity, or decide when lifecycle processing should run. Those responsibilities belong to the surrounding client services and models identified in the module tree, including Agent Registration Service, Registration Processor, Agent Configuration Service, Initial Configuration Service, Agent Registration Request, Agent Registration Response, and Persisted Machine Info.

Its responsibilities are deliberately narrow:

1. Build the registration or uninstall URL from a configured base URL.
2. Translate persisted identity and secret values into HTTP headers.
3. Serialize request bodies and deserialize successful responses.
4. Convert selected HTTP responses into caller-actionable outcomes.
5. Preserve useful status and response-body context for failures.

```mermaid
flowchart LR
    Lifecycle["Client lifecycle service"] --> Registration["Registration Client"]
    Registration --> Models["Registration request and response models"]
    Registration --> Persisted["Persisted machine information"]
    Registration --> Platform["Platform agent API"]
    Platform --> Registration
```

## Core Components

### RegistrationClient

`RegistrationClient` owns a configured `reqwest::Client` and a platform `base_url`. It is cloneable, so the same transport configuration can be shared by asynchronous client services.

#### `new`

`RegistrationClient::new(base_url, http_client)` constructs the client. The method returns `anyhow::Result<Self>`, although the current constructor only stores the supplied values and does not perform network access or additional validation.

#### `register`

`RegistrationClient::register(initial_key, machine_info, request)` performs an agent registration operation and returns an `AgentRegistrationResponse` on success.

The presence of `machine_info` selects the protocol path:

| Persisted machine information | Operation | Endpoint path |
|---|---|---|
| Absent | First-time registration | `/clients/api/agents/register` |
| Present | Reinstall or restoration | `/clients/api/agents/reinstall` |

Every request includes the `X-Initial-Key` header and an `application/json` content type. Reinstall requests additionally include `X-Client-Secret` and `X-Machine-Id`, taken from `PersistedMachineInfo`. The supplied `AgentRegistrationRequest` is encoded as JSON.

The method treats any HTTP success status as a successful registration and deserializes the response body into `AgentRegistrationResponse`. A successful HTTP status with an incompatible response body is still an error because response deserialization fails.

#### `deregister`

`RegistrationClient::deregister(machine_info)` sends a POST request to `/clients/api/agents/uninstall`. It authenticates with `X-Machine-Id` and `X-Client-Secret` from the persisted machine information.

The request includes a JSON body containing `deletedAt`, generated at call time as a UTC RFC 3339 timestamp with microsecond precision. The body is intentionally present even though the backend contract does not require application data from it: the configured Google Cloud load balancer rejects a body-less POST with HTTP 411.

The method returns a `DeregistrationOutcome` for successful or non-retryable states and returns an error for other failures.

### DeregistrationOutcome

`DeregistrationOutcome` communicates whether uninstall reporting completed or whether the platform had already forgotten the machine:

- `Deregistered`: the platform accepted the uninstall request with a success status.
- `AlreadyGone(StatusCode)`: the platform returned a status proving that retrying the same credentials is not useful.

`AlreadyGone` retains the original status code so callers can log or report whether the condition was unauthorized, forbidden, not found, or gone.

### RegistrationError

The source file also defines `RegistrationError`, which lets registration callers branch on invalid saved credentials:

- `ClientSecretInvalid`: the reinstall endpoint returned HTTP 401 with an API error code beginning with `CLIENT_SECRET_`.
- `Other(anyhow::Error)`: network failures, invalid header values, unexpected server responses, serialization problems, and response parsing failures.

This distinction is important for recovery. A client-secret rejection can trigger replacement or repair of persisted registration data, while unrelated errors should follow normal failure handling and retry policy.

## Registration Flow

```mermaid
flowchart TD
    Start["Registration request"] --> HasInfo{{"Persisted machine information?"}}
    HasInfo -->|"No"| FirstUrl["POST /clients/api/agents/register"]
    HasInfo -->|"Yes"| ReinstallUrl["POST /clients/api/agents/reinstall"]
    FirstUrl --> InitialHeaders["Add initial key and JSON headers"]
    ReinstallUrl --> ReinstallHeaders["Add initial key, client secret, machine ID, and JSON headers"]
    InitialHeaders --> Send["Send JSON request"]
    ReinstallHeaders --> Send
    Send --> Status{{"HTTP success?"}}
    Status -->|"Yes"| Decode["Decode AgentRegistrationResponse"]
    Status -->|"No"| SecretCheck{{"401 with CLIENT_SECRET_* code?"}}
    SecretCheck -->|"Yes"| Invalid["Return ClientSecretInvalid"]
    SecretCheck -->|"No"| Other["Return Other error with status and body"]
    Decode --> Complete["Return registration response"]
```

### Header Construction

Header parsing is performed before the request is sent:

- `X-Initial-Key` is always parsed from `initial_key`.
- `X-Client-Secret` is parsed only for reinstall requests.
- `X-Machine-Id` is parsed only for reinstall requests.
- Parsing failures are wrapped with context indicating which header could not be parsed.

Because these values are inserted through `HeaderMap`, malformed values fail locally rather than being sent as ambiguous credentials. The client does not log header values or include them in returned error messages.

### Registration Error Classification

For non-success registration responses, the client reads the response body and applies one special classification. Only HTTP 401 responses whose JSON body contains an `ApiError.code` beginning with `CLIENT_SECRET_` become `ClientSecretInvalid`. The body must be valid JSON with a string `code`; malformed or differently shaped bodies follow the generic error path.

All other non-success responses include the HTTP status and response body in an `anyhow` error. Network send failures and response decoding failures are also contextualized, allowing higher-level services to distinguish transport, server, and contract failures when logging or deciding whether to retry.

## Deregistration Flow

```mermaid
sequenceDiagram
    participant Service as Client lifecycle service
    participant Client as Registration Client
    participant API as Platform agent API
    Service->>Client: deregister persisted machine information
    Client->>Client: Build uninstall URL and deletedAt body
    Client->>API: POST uninstall with machine ID and client secret
    API-->>Client: HTTP response
    alt Success status
        Client-->>Service: Deregistered
    else 401, 403, 404, or 410
        Client-->>Service: AlreadyGone with status
    else Other failure
        Client-->>Service: Error with status and body
    end
```

The statuses classified as `AlreadyGone` are:

| Status | Meaning in this module |
|---|---|
| 401 Unauthorized | The platform no longer accepts the stored credentials. |
| 403 Forbidden | The platform refuses the operation and retrying the same request is not expected to help. |
| 404 Not Found | The uninstall endpoint is not available or the resource is not exposed. |
| 410 Gone | The platform explicitly reports that the machine is gone. |

This classification is implemented by the private `is_already_gone` helper. Other non-success statuses, including rate limiting or server failures, remain errors so an outer deregistration service can apply its own retry behavior.

## Data And Security Boundaries

Registration Client handles three sensitive identity values: the initial key, the client secret, and the machine ID. The values are used only to construct request headers. The client does not store them, refresh them, or modify the persisted machine record.

The request and response payload schemas are supplied by the client model layer:

- `AgentRegistrationRequest` is the JSON request submitted to the register or reinstall endpoint.
- `AgentRegistrationResponse` is the JSON response returned after successful registration.
- `PersistedMachineInfo` supplies the machine ID and client secret used for reinstall and uninstall.

The module therefore depends on callers to provide correctly sourced credentials and on the platform API to enforce their meaning. It also depends on the caller to protect returned errors because generic server errors may contain response bodies from the platform.

## Failure Handling And Retry Semantics

Registration Client exposes enough information for higher-level services to make lifecycle decisions without embedding retry policy in the transport layer.

- **Retryable candidates**: network errors, many server errors, and other failures returned through `Other` may be retried by the caller according to its backoff policy.
- **Credential repair candidate**: `ClientSecretInvalid` specifically identifies rejected saved machine credentials during reinstall.
- **Non-retryable deregistration states**: `AlreadyGone` indicates that the uninstall request should be treated as complete from the local client's perspective.
- **Response contract failure**: a successful status with an invalid registration response is returned as a parsing error and should not be treated as a valid registration.

The client itself does not retry requests. This prevents duplicate lifecycle operations and keeps policy in the agent registration and deregistration services that own the broader workflow.

## Operational Considerations

### Base URL Composition

The constructor accepts a base URL and the operation methods append fixed platform paths. The configured value must therefore be suitable for direct concatenation with those paths. Callers should provide the platform URL in the format expected by the surrounding client configuration.

### Uninstall Timestamp

`deletedAt` is generated immediately before the uninstall request. It records the client-side reporting time, not a persisted uninstall event time. The timestamp uses UTC and includes microseconds.

### Observability

This module does not emit metrics or perform structured logging directly. Higher-level services and the client logging layer should record:

- Whether the operation was registration, reinstall, or deregistration.
- The resulting outcome or error category.
- The HTTP status for failed requests and `AlreadyGone` outcomes.
- Retry and credential-repair decisions.

Credential values should not be included in logs, diagnostics, or telemetry.

## Component Contract Summary

| Component | Input | Output | Primary Responsibility |
|---|---|---|---|
| `RegistrationClient::new` | Base URL and HTTP client | `RegistrationClient` | Configure the transport boundary. |
| `RegistrationClient::register` | Initial key, optional machine info, registration request | Registration response or registration error | Register a new machine or reinstall an existing one. |
| `RegistrationClient::deregister` | Persisted machine information | Deregistration outcome or error | Report uninstall and classify already-removed machines. |
| `DeregistrationOutcome` | HTTP result classification | `Deregistered` or `AlreadyGone` | Represent uninstall completion semantics. |
| `RegistrationError` | Registration failure | `ClientSecretInvalid` or `Other` | Expose credential rejection separately from other failures. |

## Scope And Limitations

Registration Client is an HTTP adapter, not a complete lifecycle manager. It does not define the registration payload fields, persist registration credentials, refresh access tokens, manage NATS connectivity, or install and remove the client service. Those concerns remain in the surrounding OpenFrame client modules listed in the module tree.

The implementation also does not retry, redact response bodies, validate endpoint configuration beyond request construction, or interpret successful registration fields beyond deserializing them. Consumers should apply their own lifecycle orchestration, persistence, logging, and retry policies around this boundary.
