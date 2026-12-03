# Registration Client

The Registration Client module provides the OpenFrame client with the HTTP operations required to establish and remove a machine registration. It selects between first-time registration and reinstall flows, adds the credentials expected by the platform, serializes registration data as JSON, and normalizes selected HTTP responses into outcomes that higher-level client services can act on.

The implementation is part of the `openframe_agent_lib` client artifact supplied by OpenFrame OSS Library. In this repository, it runs as part of the OpenFrame client. The source implementation is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs).

## Purpose and Scope

Registration Client owns the transport-level contract for three related operations:

- Constructing a registration client from a platform base URL and a reusable HTTP client.
- Registering a new machine with an initial key.
- Reinstalling a previously known machine when persisted machine credentials are available.
- Reporting client uninstall so the platform can perform deletion processing.
- Distinguishing invalid saved credentials from general registration failures.
- Treating already-removed or unavailable deregistration targets as a non-retryable, successful terminal outcome.

It does not own credential persistence, machine identification, registration scheduling, or registration orchestration. Those responsibilities belong to surrounding client services and models. Registration Client receives those values as inputs and returns typed results or errors.

## Architectural Position

Registration Client sits between the OpenFrame client services and the platform's agent HTTP endpoints. The surrounding registration workflow supplies an initial key, optional persisted machine information, and a registration request. The client turns those values into an HTTP request and returns the decoded registration response or a classified result.

```mermaid
flowchart LR
    Service["Registration Orchestration"] --> Client["Registration Client"]
    Service --> Request["Agent Registration Request"]
    Service --> Persisted["Persisted Machine Information"]
    Client --> Http["HTTP Client"]
    Http --> Platform["Platform Agent Endpoints"]
    Platform --> Response["Agent Registration Response"]
    Response --> Client
    Client --> Service
```

The implementation is a library component rather than a standalone process. It depends on the HTTP client supplied to its constructor, so connection pooling, TLS behavior, proxy behavior, and lower-level request policy remain configurable outside this module.

## Public API

### RegistrationClient

`RegistrationClient` is a cloneable client object containing:

- `http_client`: the `reqwest::Client` used for requests.
- `base_url`: the platform URL prefix used to construct endpoint URLs.

The constructor is:

```rust
pub fn new(base_url: String, http_client: Client) -> Result<Self>
```

The current constructor performs no network operation and returns an initialized client. Its `Result` return type leaves room for constructor-time validation or setup without changing the caller-facing creation pattern.

### register

```rust
pub async fn register(
    &self,
    initial_key: &str,
    machine_info: Option<PersistedMachineInfo>,
    request: AgentRegistrationRequest,
) -> Result<AgentRegistrationResponse, RegistrationError>
```

The method chooses the endpoint based on whether persisted machine information is present:

| Input condition | Endpoint | Meaning |
|---|---|---|
| `machine_info` is absent | `/clients/api/agents/register` | First registration using the initial key |
| `machine_info` is present | `/clients/api/agents/reinstall` | Reinstall or re-associate a previously known machine |

Every registration request includes the `X-Initial-Key` header and a JSON body containing `AgentRegistrationRequest`. Reinstall requests additionally include `X-Client-Secret` and `X-Machine-Id` from `PersistedMachineInfo`.

A successful response is decoded into `AgentRegistrationResponse`, which contains the newly returned or confirmed `machine_id`, `client_id`, and `client_secret`.

### deregister

```rust
pub async fn deregister(
    &self,
    machine_info: &PersistedMachineInfo,
) -> Result<DeregistrationOutcome>
```

The method posts to `/clients/api/agents/uninstall` using the persisted machine ID and client secret. Although the backend contract does not require meaningful body fields, the implementation sends a JSON body containing a UTC `deletedAt` timestamp. This preserves compatibility with the load balancer, which rejects a body-less POST with HTTP 411.

Successful HTTP statuses return `DeregistrationOutcome::Deregistered`. HTTP 401, 403, 404, and 410 return `DeregistrationOutcome::AlreadyGone(status)`, because retrying cannot restore a machine that the platform has forgotten or an endpoint that is not deployed. Other failures are returned as errors with the status and response body.

## Data Contracts

### AgentRegistrationRequest

The registration payload contains the machine and client metadata needed by the platform:

- `hostname`: machine hostname.
- `agent_version`: installed client version.
- `organization_id`: optional organization association, omitted when empty.
- `user_id`: optional user association, omitted when empty.
- `os_type`: operating system type.
- `os_version`: optional structured operating system version.
- `os_build`: optional build identifier, omitted when empty.
- `tags`: optional device tags, omitted when empty.

The serde configuration omits empty optional collections and strings. Consequently, callers can pass default values without producing unnecessary JSON fields.

### PersistedMachineInfo

Persisted machine information supplies credentials for reinstall and uninstall operations:

- `machine_id`: platform machine identifier.
- `client_secret`: machine credential used in the `X-Client-Secret` header.
- `user_id`: optional persisted user identifier.
- `local_machine_id`: optional local identifier.

Only `machine_id` and `client_secret` are used directly by Registration Client. The remaining fields remain part of the broader persisted model and are available to the services that manage registration state.

### AgentRegistrationResponse

A successful registration response supplies the credentials and identifiers that a surrounding configuration service can persist:

- `machine_id`
- `client_id`
- `client_secret`

Registration Client does not write these values to disk. Persistence is intentionally left to the caller.

### DeregistrationOutcome

`DeregistrationOutcome` has two variants:

- `Deregistered`: the platform accepted the uninstall notification.
- `AlreadyGone(StatusCode)`: the machine is already unknown to the platform, or the endpoint is unavailable. The original status is retained for diagnostics and policy decisions.

## Registration Flow

The registration path is selected before the request is sent. Header parsing occurs before network I/O, so malformed credential values fail locally with contextual errors.

```mermaid
flowchart TD
    Start["Receive registration inputs"] --> HasInfo{{"Persisted machine information present?"}}
    HasInfo -->|"No"| NewUrl["Build register endpoint"]
    HasInfo -->|"Yes"| ReinstallUrl["Build reinstall endpoint"]
    ReinstallUrl --> SavedHeaders["Add client secret and machine ID headers"]
    NewUrl --> InitialHeader["Add initial key header"]
    SavedHeaders --> InitialHeader
    InitialHeader --> Body["Serialize registration request as JSON"]
    Body --> Send["Send HTTP POST"]
    Send --> Status{{"HTTP status successful?"}}
    Status -->|"Yes"| Decode["Decode registration response"]
    Status -->|"No"| ErrorBody["Read response body"]
    ErrorBody --> SecretError{{"401 with CLIENT_SECRET code?"}}
    SecretError -->|"Yes"| Invalid["Return ClientSecretInvalid"]
    SecretError -->|"No"| Other["Return contextual failure"]
    Decode --> Done["Return AgentRegistrationResponse"]
```

### Request Construction

The implementation constructs headers as follows:

| Header | Source | Registration | Reinstall | Deregistration |
|---|---|---:|---:|---:|
| `X-Initial-Key` | `initial_key` argument | Yes | Yes | No |
| `X-Client-Secret` | `PersistedMachineInfo.client_secret` | No | Yes | Yes |
| `X-Machine-Id` | `PersistedMachineInfo.machine_id` | No | Yes | Yes |
| `Content-Type` | Static JSON value | Yes | Yes | Supplied by JSON request builder |

Header values are parsed through the HTTP library before they are inserted. A value that cannot be represented as a valid HTTP header produces a contextual error instead of sending a malformed request.

## Deregistration Flow

Deregistration is deliberately best-effort from the perspective of an uninstall workflow. A successful response confirms that the platform accepted the notification. A response proving that the record or endpoint is absent is represented as `AlreadyGone`, allowing callers to finish cleanup without retrying indefinitely.

```mermaid
sequenceDiagram
    participant Caller as "Uninstall Service"
    participant Client as "Registration Client"
    participant Platform as "Platform API"
    Caller->>Client: "deregister(machine_info)"
    Client->>Client: "Build uninstall URL and headers"
    Client->>Client: "Create deletedAt JSON body"
    Client->>Platform: "POST /clients/api/agents/uninstall"
    alt "Successful status"
        Platform-->>Client: "2xx response"
        Client-->>Caller: "Deregistered"
    else "Already gone status"
        Platform-->>Client: "401, 403, 404, or 410"
        Client-->>Caller: "AlreadyGone(status)"
    else "Other failure"
        Platform-->>Client: "Other error response"
        Client-->>Caller: "Error with status and body"
    end
```

## Error Classification

Registration uses a specialized error type so callers can distinguish a recoverable registration decision from an ordinary failure:

- `RegistrationError::ClientSecretInvalid` is returned only for HTTP 401 responses whose JSON body contains an `code` value beginning with `CLIENT_SECRET_`. This identifies a server rejection of saved machine credentials during reinstall.
- `RegistrationError::Other` wraps network failures, invalid header values, non-success responses that do not match the client-secret rule, and response deserialization failures.

The error classifier is intentionally narrow. A generic 401 response, a malformed JSON error body, or an error code with another prefix remains a general failure rather than being treated as an invalid saved secret.

Deregistration returns the standard `anyhow::Result` style instead of `RegistrationError`, because its important policy distinction is represented by `DeregistrationOutcome`. The helper classification recognizes these statuses as already gone:

```text
401 Unauthorized
403 Forbidden
404 Not Found
410 Gone
```

All other unsuccessful deregistration statuses include the response status and body in the returned error.

## Component Interaction

The following interaction shows the responsibility boundary around Registration Client. The service layer owns lifecycle decisions and persistence, while this module owns request construction and response classification.

```mermaid
flowchart TD
    RegistrationService["Agent Registration Service"] -->|"initial key and request"| RegistrationClient["Registration Client"]
    RegistrationService -->|"optional saved credentials"| RegistrationClient
    RegistrationClient -->|"POST register or reinstall"| AgentApi["Agent API"]
    AgentApi -->|"registration credentials"| RegistrationClient
    RegistrationClient -->|"decoded response"| RegistrationService
    RegistrationService -->|"persist returned credentials"| ConfigurationStore["Configuration Store"]
    UninstallService["Deregistration Service"] -->|"saved credentials"| RegistrationClient
    RegistrationClient -->|"POST uninstall"| AgentApi
    AgentApi -->|"status"| RegistrationClient
    RegistrationClient -->|"Deregistered or AlreadyGone"| UninstallService
```

## Operational Considerations

### Base URL Handling

`base_url` is used as a string prefix and endpoint paths are appended directly. The caller should provide the base URL in the format expected by the client so that the resulting URL does not contain an unintended duplicate or missing slash.

### Authentication Material

Initial keys and client secrets are transmitted through HTTP headers. Persisted machine information therefore represents sensitive material and should be supplied only through the client configuration and persistence paths intended for protected credentials. Registration Client does not log those header values.

### Retry Policy

The module does not implement retry loops. Callers can apply policy appropriate to the lifecycle operation:

- A network error or unexpected server response may be retried by the surrounding service.
- `ClientSecretInvalid` should normally trigger re-registration or credential repair rather than repeating the same reinstall request.
- `AlreadyGone` should normally terminate deregistration retries.

### Load Balancer Compatibility

Deregistration always includes a JSON body, even though the application contract does not require a meaningful payload. This is a transport compatibility requirement and should be preserved if the request implementation changes.

### Response Body Handling

For unsuccessful responses, the implementation reads the body when possible and includes it in the general error. If body reading fails, it uses an empty body. Successful registration responses must deserialize into `AgentRegistrationResponse`; malformed success payloads are reported as parse failures.

## Testing Focus

The source file declares a dedicated test module at `registration_client_tests.rs`. Tests for this module should preserve the following behavioral contract:

1. A request without persisted machine information targets `/clients/api/agents/register`.
2. A request with persisted machine information targets `/clients/api/agents/reinstall`.
3. The initial key is sent on both registration variants.
4. Reinstall sends the persisted client secret and machine ID.
5. A successful registration response is decoded into the expected identifiers and secret.
6. A 401 response with an error code beginning with `CLIENT_SECRET_` maps to `ClientSecretInvalid`.
7. Other registration failures remain general errors.
8. Successful uninstall returns `Deregistered`.
9. Uninstall statuses 401, 403, 404, and 410 return `AlreadyGone` with the original status.
10. Other uninstall failures include status and response content.
11. Malformed header values fail before a request is sent.
12. Deregistration sends a JSON body containing an RFC 3339 UTC deletion timestamp.

## Source Components

The module is centered on the following definitions from OpenFrame OSS Library:

| Component | Responsibility |
|---|---|
| `RegistrationClient` | Stores the base URL and HTTP client used for registration operations |
| `RegistrationClient::new` | Creates a registration client |
| `RegistrationClient::register` | Performs first registration or reinstall and decodes the response |
| `RegistrationClient::deregister` | Reports uninstall and classifies terminal absence statuses |
| `DeregistrationOutcome` | Represents accepted or already-gone deregistration results |
| `AgentRegistrationRequest` | Defines the JSON registration payload |
| `AgentRegistrationResponse` | Defines returned machine and client credentials |
| `PersistedMachineInfo` | Supplies saved credentials for reinstall and uninstall |

The source of truth for the implementation is [registration_client.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs).