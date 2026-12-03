# Package Matchers

## Overview

The Package Matchers module is the currently indexed module beneath the OpenFrame OSS Library's software-matching area. Its supplied implementation is the Rust `RegistrationClient` and its public registration error type, both defined in the shared `openframe_agent_lib` artifact.

Despite its package-matching placement, the available code does not implement package-name or package-version matching. It implements the agent lifecycle HTTP boundary used to register, reinstall, and deregister a machine. This distinction is important when extending the module: package-catalog matching behavior is not represented by the supplied components.

The module has two core components:

- `RegistrationClient`, which builds authenticated HTTP requests and interprets responses.
- `RegistrationError`, which distinguishes invalid saved machine credentials from other registration failures.

The implementation is consumed by the OpenFrame client process in this repository through the `openframe_agent_lib` library. The source is maintained in the [OpenFrame OSS Library registration client](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs).

## Module Placement and Scope

The module tree places Package Matchers under the synchronous MongoDB data layer's software-matching service. The indexed source, however, comes from the OpenFrame client library:

```mermaid
flowchart TD
    TenantRepo["OpenFrame OSS Tenant"] --> ClientRuntime["OpenFrame client runtime"]
    ClientRuntime --> AgentLib["openframe_agent_lib"]
    AgentLib --> RegistrationClient["RegistrationClient"]
    AgentLib --> RegistrationError["RegistrationError"]
    RegistrationClient --> PlatformApi["Client lifecycle API"]
```

This documentation therefore describes the behavior evidenced by the supplied source rather than inferring additional package-matching algorithms from the module name.

## Responsibilities

### RegistrationClient

`RegistrationClient` owns the client-side HTTP protocol for machine lifecycle operations:

- Selects the registration endpoint based on whether persisted machine information is available.
- Adds the initial key required for both new registration and reinstall.
- Adds the persisted client secret and machine ID for reinstall and deregistration.
- Serializes registration and deregistration request bodies as JSON.
- Converts successful registration responses into `AgentRegistrationResponse`.
- Classifies invalid reinstall credentials as `RegistrationError::ClientSecretInvalid`.
- Treats machine-already-absent responses as a successful, terminal deregistration outcome.
- Preserves network, header, parsing, validation, and unexpected server failures as errors.

### RegistrationError

`RegistrationError` gives registration callers a stable branch for credential recovery:

- `ClientSecretInvalid` means the server rejected saved credentials during the reinstall flow.
- `Other(anyhow::Error)` contains all other failures, including request construction, transport, response parsing, and non-classified HTTP failures.

Deregistration does not use `RegistrationError`; it returns a general `Result<DeregistrationOutcome>` because the caller needs to distinguish successful deletion reporting from an already-gone machine.

## Architecture

The client receives a base URL and an existing `reqwest::Client`. It does not create or manage the HTTP client's transport configuration. Callers are responsible for constructing the client and supplying the base URL.

```mermaid
flowchart LR
    Caller["OpenFrame client caller"] --> RegistrationClient["RegistrationClient"]
    RegistrationClient --> RequestBuilder["reqwest request builder"]
    RequestBuilder --> LifecycleApi["Agent lifecycle API"]
    LifecycleApi --> ResponseClassifier["Status and body classifier"]
    ResponseClassifier --> RegistrationResponse["AgentRegistrationResponse"]
    ResponseClassifier --> RegistrationError["RegistrationError"]
    ResponseClassifier --> DeregistrationOutcome["DeregistrationOutcome"]
```

The design keeps protocol concerns in one boundary object. Higher-level services can decide whether to retry, remove stale persisted credentials, or continue uninstall processing without duplicating endpoint and header rules.

## Data and Authentication Inputs

### Constructor Inputs

`RegistrationClient::new` accepts:

- `base_url: String`, the service root used to construct lifecycle paths.
- `reqwest::Client`, the reusable asynchronous HTTP client.

The constructor returns `Result<Self>`, although the shown implementation only stores the inputs and returns the constructed client.

### Registration Inputs

`register` accepts:

- `initial_key: &str`, sent as `X-Initial-Key`.
- `machine_info: Option<PersistedMachineInfo>`.
- `AgentRegistrationRequest`, serialized as the JSON request body.

The presence of `PersistedMachineInfo` is the protocol switch between first registration and reinstall. When present, its `client_secret` and `machine_id` values are sent as `X-Client-Secret` and `X-Machine-Id`.

### Deregistration Inputs

`deregister` accepts `PersistedMachineInfo` and sends its machine ID and client secret as headers. It also creates a JSON body containing a UTC `deletedAt` timestamp with microsecond precision and an explicit UTC suffix. The body is required because the GCP load balancer rejects a body-less POST with HTTP 411, even though the backend contract does not require body content.

## Endpoint Contract

The client derives all paths by appending them to `base_url`:

| Operation | HTTP method | Path | Selection rule |
| --- | --- | --- | --- |
| Initial registration | POST | `/clients/api/agents/register` | Used when persisted machine information is absent |
| Reinstall registration | POST | `/clients/api/agents/reinstall` | Used when persisted machine information is present |
| Deregistration | POST | `/clients/api/agents/uninstall` | Always used by `deregister` |

The implementation does not normalize or validate a trailing slash on `base_url`. Callers should provide a base URL whose concatenation with these paths produces the intended endpoint.

## Registration Flow

Registration uses the same method for first registration and reinstall, but the endpoint and headers differ according to persisted state.

```mermaid
flowchart TD
    Start["Registration requested"] --> HasMachineInfo{{"Persisted machine information available?"}}
    HasMachineInfo -->|"No"| RegisterPath["POST /clients/api/agents/register"]
    HasMachineInfo -->|"Yes"| ReinstallPath["POST /clients/api/agents/reinstall"]
    RegisterPath --> InitialHeader["Add X-Initial-Key"]
    ReinstallPath --> InitialHeader
    ReinstallPath --> SavedHeaders["Add X-Client-Secret and X-Machine-Id"]
    InitialHeader --> JsonRequest["Serialize AgentRegistrationRequest"]
    SavedHeaders --> JsonRequest
    JsonRequest --> Send["Send asynchronous POST"]
    Send --> Status["Inspect HTTP status"]
    Status -->|"Success"| ParseResponse["Parse AgentRegistrationResponse"]
    Status -->|"401 with CLIENT_SECRET_* code"| InvalidSecret["Return ClientSecretInvalid"]
    Status -->|"Other failure"| OtherError["Return Other error"]
    ParseResponse --> Complete["Return registration response"]
```

### Request Construction

For every registration request, the client:

1. Creates a header map.
2. Parses and inserts `X-Initial-Key`.
3. For reinstall, parses and inserts the saved client secret and machine ID.
4. Sets `Content-Type` to `application/json`.
5. Serializes the registration request with `reqwest` and sends it asynchronously.

Header parsing failures are contextualized and returned before the request is sent.

### Response Handling

A successful HTTP status causes the response body to be deserialized as `AgentRegistrationResponse`. A successful status with an invalid response body is still an error because response parsing fails.

For non-success statuses, the body is read as text. The implementation recognizes a credential failure only when both conditions hold:

- The status is HTTP 401 Unauthorized.
- The JSON body contains a `code` beginning with `CLIENT_SECRET_`.

Examples include the documented `CLIENT_SECRET_EMPTY` and `CLIENT_SECRET_INVALID` codes. All other non-success responses become an `anyhow` error containing the status and response body.

## Deregistration Flow

Deregistration reports that the machine is being uninstalled so the platform can execute its deletion logic.

```mermaid
sequenceDiagram
    participant Caller as Client caller
    participant Client as RegistrationClient
    participant Api as Lifecycle API
    Caller->>Client: deregister(PersistedMachineInfo)
    Client->>Client: Build uninstall URL and auth headers
    Client->>Client: Add deletedAt JSON timestamp
    Client->>Api: POST /clients/api/agents/uninstall
    Api-->>Client: HTTP response
    alt Success status
        Client-->>Caller: Deregistered
    else Already-gone status
        Client-->>Caller: AlreadyGone(status)
    else Other failure
        Client-->>Caller: Error with status and body
    end
```

The client returns `DeregistrationOutcome::Deregistered` for any successful status. It returns `DeregistrationOutcome::AlreadyGone(status)` for HTTP 401, 403, 404, or 410. These statuses indicate that retrying cannot restore the target machine: the platform may already have forgotten it, or the endpoint may not yet be deployed.

All other failures are returned as errors after reading the response body when possible.

## State and Error Semantics

The module uses response classification to preserve meaningful lifecycle state:

```mermaid
stateDiagram-v2
    [*] --> Requesting
    Requesting --> Registered: success registration response
    Requesting --> ClientSecretInvalid: 401 with CLIENT_SECRET code
    Requesting --> Failed: other registration failure
    Requesting --> Deregistered: successful uninstall response
    Requesting --> AlreadyGone: 401, 403, 404, or 410 uninstall response
    Requesting --> Failed: other uninstall failure
    ClientSecretInvalid --> [*]
    Registered --> [*]
    Failed --> [*]
    Deregistered --> [*]
    AlreadyGone --> [*]
```

The `AlreadyGone` result is deliberately not an error. An uninstall operation is complete from the client's perspective when the platform confirms deletion or confirms that the machine is no longer present. Callers can log the original status while avoiding futile retries.

## Dependencies and Collaborating Types

The supplied implementation relies on the following external or neighboring types:

| Dependency | Role |
| --- | --- |
| `reqwest::Client` | Executes asynchronous HTTP requests |
| `reqwest::StatusCode` | Classifies HTTP responses |
| `serde::Deserialize` | Deserializes API error and registration response bodies |
| `anyhow` | Adds context and carries non-classified failures |
| `thiserror` | Defines `RegistrationError` display and source behavior |
| `chrono` | Generates the deregistration timestamp |
| `AgentRegistrationRequest` | Registration request payload |
| `AgentRegistrationResponse` | Successful registration payload |
| `PersistedMachineInfo` | Saved machine identity and client secret |

The module tree also contains package catalog, software repository, and package-manager services. No supplied core component establishes a direct call relationship from those services to `RegistrationClient`; they should not be treated as collaborators of this implementation without additional source evidence.

## Operational Considerations

### Retry Behavior

`RegistrationClient` does not retry requests. Retry policy belongs to its caller. In particular:

- `RegistrationError::ClientSecretInvalid` should normally trigger a credential-recovery or re-registration path rather than an immediate blind retry.
- `DeregistrationOutcome::AlreadyGone` should normally be treated as terminal success.
- Transport failures and unexpected HTTP failures may be retryable according to the caller's lifecycle policy.

### Credential Handling

The client places the initial key, machine ID, and client secret into HTTP headers. Callers and surrounding logging must avoid emitting these headers or the complete request configuration. The implementation itself includes response bodies in generic error messages, so callers should consider whether upstream services can return sensitive data in those bodies before exposing errors verbatim.

### URL and Response Assumptions

The implementation assumes:

- `base_url` is suitable for direct path concatenation.
- The service accepts JSON requests for all three POST operations.
- Successful registration responses match `AgentRegistrationResponse`.
- Credential-specific 401 responses use a JSON `code` field.

Changing any of these contracts requires coordinated changes in the client and service API.

## Testing Guidance

The source includes a colocated test module through `registration_client_tests.rs`, although the test source is not part of the supplied core component content. Tests for this module should cover:

- Initial registration selecting `/clients/api/agents/register`.
- Reinstall selecting `/clients/api/agents/reinstall` and adding saved machine headers.
- Successful registration response deserialization.
- Invalid initial-key, client-secret, or machine-ID header values.
- HTTP 401 responses with `CLIENT_SECRET_EMPTY` and `CLIENT_SECRET_INVALID` codes.
- HTTP 401 responses with malformed or unrelated JSON bodies.
- Deregistration success.
- Deregistration statuses 401, 403, 404, and 410 returning `AlreadyGone`.
- Other deregistration failures retaining status and body context.
- Inclusion of `deletedAt` in the uninstall request body.

Tests should assert observable request method, path, headers, body, and returned classification rather than relying on implementation-private details.

## Extension Boundaries

When adding behavior to Package Matchers, first determine whether the change belongs to this registration boundary or to the actual package/software matching services. Registration changes should remain focused on lifecycle API protocol concerns. Package identity comparison, version selection, package catalog lookup, and update planning should be implemented in the corresponding package-management or software-matching components when their source contracts are available.

Potential changes to the lifecycle protocol include:

- Adding a new server error classification with an explicit enum variant.
- Introducing a typed endpoint or URL builder to avoid base URL concatenation ambiguity.
- Adding structured response diagnostics without exposing credentials.
- Moving retry decisions into a higher-level service that understands registration state.

Each change should preserve the distinction between recoverable credential invalidation, terminal already-gone deregistration, and unexpected failures.

## Source Reference

The documented implementation is in the OpenFrame OSS Library at [`clients/openframe-client/src/clients/registration_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/registration_client.rs). The artifact is consumed by the OpenFrame OSS Tenant's OpenFrame client runtime.
