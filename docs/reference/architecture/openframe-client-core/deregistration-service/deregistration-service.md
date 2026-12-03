# Deregistration Service

The Deregistration Service reports an OpenFrame client uninstall to the platform before local client data is removed. It is implemented in the OpenFrame OSS Library and runs as part of the `openframe-client` artifact consumed by OpenFrame OSS Tenant. The service is deliberately best effort: it attempts to notify the platform, preserves the credentials needed for a final retry, and never prevents the local uninstall from completing.

Source implementation: [Deregistration Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deregistration_service.rs) in the OpenFrame OSS Library.

## Purpose And Scope

The Deregistration Service coordinates the client-side portion of machine removal:

- Builds a registration client using the configured platform server.
- Loads registration credentials before an uninstall can wipe them from disk.
- Reports the machine deregistration through `RegistrationClient`.
- Retries transient failures with a bounded attempt count and delay.
- Treats a successful deregistration and an already-absent machine as terminal success.
- Performs a final retry after the wipe only when the platform has not accepted the report.
- Logs failures while allowing the uninstall to continue.

The service does not implement the platform endpoint itself. The HTTP request and response interpretation belong to `RegistrationClient` and its `DeregistrationOutcome` type.

## Module Context

Deregistration Service is a service within the Rust `openframe-client` runtime supplied by the OpenFrame OSS Library. It is adjacent to registration and configuration services rather than being a standalone tenant application. The tenant repository packages and deploys the client artifact as the `openframe-client` service image.

The service depends on the following runtime responsibilities:

| Dependency | Responsibility | Use In Deregistration Service |
| --- | --- | --- |
| `RegistrationClient` | Performs registration-related platform calls | Sends the deregistration request and returns `DeregistrationOutcome`. |
| `AgentConfigurationService` | Reads agent registration data | Provides the primary machine ID and client secret. |
| `InitialConfigurationService` | Reads initial client configuration | Supplies the platform server URL and identifies local mode. |
| `PersistedMachineInfo` | Holds machine registration data | Keeps the credentials required after a partial wipe. |
| `machine_info_persistence` | Reads persisted machine information | Provides the fallback credential source. |
| `DirectoryManager` | Provides client directory context | Initializes the two configuration services. |

## Architecture Overview

The service is a small orchestration layer. Configuration is read first, the HTTP client is configured with bounded behavior, and the registration client owns the platform call.

```mermaid
flowchart LR
    DirectoryManager["Directory Manager"] --> InitialConfig["Initial Configuration Service"]
    DirectoryManager --> AgentConfig["Agent Configuration Service"]
    InitialConfig --> HttpClient["Configured HTTP Client"]
    InitialConfig --> RegistrationClient["Registration Client"]
    AgentConfig --> CredentialLoader["Credential Loader"]
    CredentialLoader --> PersistedInfo["Persisted Machine Info"]
    PersistedInfo --> DeregistrationService["Deregistration Service"]
    RegistrationClient --> DeregistrationService
    DeregistrationService --> Platform["OpenFrame Platform"]
```

## Core Components

### `DeregistrationService`

`DeregistrationService` owns the registration client, a snapshot of credentials, and an atomic report flag:

| Field | Role |
| --- | --- |
| `registration_client` | Sends deregistration requests to the configured platform server. |
| `credentials` | Stores optional `PersistedMachineInfo` loaded during construction. |
| `reported` | Records whether the platform has accepted or already acknowledged the machine as absent. |

Credentials are loaded during `new`, not immediately before the request. This is important because the uninstall may remove the normal configuration files before the final retry occurs.

### `new`

`new` initializes the service from a `DirectoryManager`:

1. Creates `InitialConfigurationService` and `AgentConfigurationService`.
2. Builds a `reqwest` HTTP client.
3. Applies the service-specific HTTP settings.
4. Constructs the base URL as `https://` followed by the configured server name.
5. Creates `RegistrationClient` with that base URL and HTTP client.
6. Loads credentials from agent configuration, then falls back to persisted machine information.
7. Starts with `reported` set to `false`.

Initialization errors are returned with context. A failure to initialize the service is therefore distinguishable from a failed deregistration request.

### `deregister_best_effort`

`deregister_best_effort` is the normal uninstall-time entry point. If no usable credentials are available, it logs that deregistration is being skipped and returns. Otherwise, it invokes the bounded attempt loop.

The method intentionally has no error return for request failures. Its contract is to log the outcome and preserve uninstall progress.

### `retry_if_unreported`

`retry_if_unreported` is the last-chance entry point. It checks the atomic `reported` flag before doing any work. When the platform has not yet acknowledged the machine and credentials remain available, it invokes the same attempt loop once more.

The method does not maintain a separate retry algorithm. It reuses `run_attempts`, which keeps success handling, retry delays, and logging consistent between the pre-wipe and post-wipe phases.

### `deregister_best_effort` And `retry_if_unreported` Internal Flow

The private `run_attempts` method makes up to three calls to `RegistrationClient::deregister`:

- `Deregistered` is terminal success and sets `reported` to `true`.
- `AlreadyGone(status)` is also terminal success. It covers a machine the platform has already forgotten or a platform response indicating that the uninstall operation is unavailable. The status is logged and `reported` is set to `true`.
- An error before the final attempt is logged, followed by a five-second asynchronous delay.
- An error on the final attempt is logged and the method returns without failing the uninstall.

## Request And Retry Flow

```mermaid
sequenceDiagram
    participant Uninstall as Uninstall Flow
    participant Service as Deregistration Service
    participant Config as Configuration Services
    participant Client as Registration Client
    participant Platform as OpenFrame Platform

    Uninstall->>Service: new(directory_manager)
    Service->>Config: Load server URL and registration credentials
    Config-->>Service: Configuration and credential snapshot
    Service->>Client: Create client with bounded HTTP settings
    Uninstall->>Service: deregister_best_effort()
    Service->>Client: deregister(machine_info)
    Client->>Platform: Submit deregistration request
    alt Platform accepts or machine is already absent
        Platform-->>Client: Deregistered or AlreadyGone
        Client-->>Service: Terminal success
        Service-->>Uninstall: Mark reported and continue
    else Request fails before final attempt
        Client-->>Service: Error
        Service->>Service: Wait five seconds
        Service->>Client: Retry, up to three attempts
    else All attempts fail
        Client-->>Service: Error after final attempt
        Service-->>Uninstall: Log warning and continue
    end
    Uninstall->>Service: retry_if_unreported()
    Service->>Client: Optional last-chance deregistration
```

## Credential Resolution

The credential loader prefers the agent configuration service. It accepts the result only when both the machine ID and client secret are non-empty after trimming. When that source is missing, incomplete, or cannot be read, the loader reads persisted machine information from the machine-info persistence store.

The fallback is specifically designed for partial wipes: persisted machine information can survive longer than the primary agent configuration. If neither source yields credentials, deregistration is skipped rather than attempted with incomplete data.

```mermaid
flowchart TD
    Start["Load registration credentials"] --> AgentConfig["Read agent configuration"]
    AgentConfig --> Valid{{"Machine ID and client secret usable?"}}
    Valid -->|"Yes"| Snapshot["Create credential snapshot"]
    Valid -->|"No"| Persisted["Read persisted machine information"]
    Persisted --> Found{{"Persisted credentials available?"}}
    Found -->|"Yes"| Snapshot
    Found -->|"No"| None["Return no credentials"]
    Snapshot --> Ready["Service can attempt deregistration"]
    None --> Skip["Log and skip deregistration"]
```

## HTTP Client Configuration

The constructor creates a dedicated `reqwest` client with the following behavior:

| Setting | Value | Reason |
| --- | --- | --- |
| Request timeout | 15 seconds | Prevents an individual request from blocking uninstall indefinitely. |
| Invalid TLS certificates | Accepted only in local mode | Supports the configured local-mode behavior without weakening normal TLS validation. |
| Proxy usage | Disabled with `no_proxy()` | Keeps the uninstall notification on a direct connection. |
| Idle connection pool | Zero idle connections per host | Avoids retaining idle HTTP connections during teardown. |
| Base URL scheme | HTTPS | Combines `https://` with the configured server URL. |

The three-attempt loop and five-second delay add a bounded retry window around the per-request timeout. The service does not expose these values as runtime configuration in the shown implementation.

## Lifecycle And State

The report state is represented by `reported`, an `AtomicBool`:

- It starts as `false`.
- It becomes `true` after `Deregistered`.
- It also becomes `true` after `AlreadyGone`.
- It remains `false` after request errors.
- `retry_if_unreported` reads it with acquire ordering, and successful completion stores it with release ordering.

This state is an in-memory acknowledgement guard. It does not persist a result to disk and does not replace the platform's own machine lifecycle state.

```mermaid
stateDiagram-v2
    [*] --> NotReported
    NotReported --> Reported: Deregistered
    NotReported --> Reported: AlreadyGone
    NotReported --> NotReported: Request error and retry remains
    NotReported --> FinalRetry: Post-wipe retry requested
    FinalRetry --> Reported: Deregistered or AlreadyGone
    FinalRetry --> NotReported: Final attempt fails
    Reported --> [*]
    NotReported --> [*]: Uninstall continues
```

## Failure Handling And Operational Semantics

Deregistration is intentionally non-blocking at the uninstall workflow level:

- Construction failures are returned because the service cannot be initialized safely.
- Missing credentials cause a clean skip.
- Credential read failures are logged, then the fallback store is tried.
- Request failures are retried only within the bounded loop.
- A failed final attempt is logged as a warning and does not propagate as an uninstall failure.
- A successful report stops the loop immediately.
- An `AlreadyGone` result is treated as success because no further platform-side deletion is required from this client.

The implementation therefore prioritizes local cleanup over guaranteed remote notification. Operators should interpret a final warning as an indication that the platform may retain the machine until another reconciliation or administrative process removes it.

## Public API Summary

| Component | Purpose | Result behavior |
| --- | --- | --- |
| `DeregistrationService::new` | Construct the service and preload configuration and credentials. | Returns an initialization error when required setup fails. |
| `DeregistrationService::deregister_best_effort` | Perform the normal uninstall notification. | Logs outcomes and returns without failing uninstall requests. |
| `DeregistrationService::retry_if_unreported` | Make a final retry when no terminal acknowledgement was recorded. | Returns immediately when already reported or when credentials are absent. |
| `deregister_best_effort` | Module-level service operation represented by the public method. | Uses the bounded retry policy. |
| `retry_if_unreported` | Module-level final retry operation represented by the public method. | Reuses the same bounded retry policy. |

## Integration Boundaries

The Deregistration Service should be understood through its boundaries:

1. **Configuration boundary**: reads the server identity and credentials but does not own their persistent format.
2. **Transport boundary**: delegates the request to `RegistrationClient` and does not define the remote route in this module.
3. **Persistence boundary**: reads machine information as a fallback but does not write or delete the persisted record here.
4. **Uninstall boundary**: reports status to the caller through logs and control flow while allowing the local wipe to proceed.

No endpoint path, request schema, or platform response body should be inferred from this module alone; those details belong to the registration client and the platform contract.

## Maintenance Considerations

When changing this module, preserve the following invariants:

- Load credentials before the uninstall can remove their primary on-disk source.
- Keep deregistration bounded so local cleanup cannot wait indefinitely.
- Continue treating `AlreadyGone` as terminal success.
- Do not turn request failure into an uninstall failure without revisiting the service's best-effort contract.
- Keep the final retry guarded by the report state to avoid unnecessary duplicate requests.
- Preserve normal TLS verification outside local mode.
- Keep logs useful without exposing client secrets.

The authoritative implementation and surrounding registration behavior are maintained in the OpenFrame OSS Library source linked above.
