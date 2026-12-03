# Services Deregistration

## Overview

The Services Deregistration module performs the client-side portion of uninstall cleanup. It reports the managed machine's uninstall to the OpenFrame platform so the backend can remove or deactivate the corresponding machine record. The operation is deliberately best-effort: network or platform failures are logged, but they never prevent the local uninstall and wipe from continuing.

This module is implemented by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs as part of the tenant's `openframe-client` service. The tenant consumes that Rust artifact at version `v0.0.5`. The implementation source is [`deregistration_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deregistration_service.rs).

## Responsibilities

The Services Deregistration module is responsible for:

- Loading registration credentials before local files may be removed.
- Building a registration client with a bounded HTTP timeout.
- Reporting an uninstall through the registration client.
- Retrying transient failures a bounded number of times.
- Performing one final retry after the local wipe when the platform has not accepted the report.
- Treating a machine that is already absent, or a platform response indicating that the uninstall endpoint is unavailable, as a successful terminal condition.
- Logging outcomes without turning remote cleanup into a prerequisite for local uninstall.

It does not own local service removal, tool uninstall, directory deletion, or backend machine deletion. Those operations are performed by surrounding client and platform services; this module only submits the uninstall report and tracks whether that report has been accepted.

## Architecture Overview

The module coordinates four concerns: persisted configuration, durable machine identity fallback, HTTP registration communication, and uninstall lifecycle control.

```mermaid
flowchart LR
    Lifecycle["Uninstall Lifecycle"] --> Service["DeregistrationService"]
    Service --> Config["AgentConfigurationService"]
    Service --> Initial["InitialConfigurationService"]
    Config --> Credentials["Registration Credentials"]
    Config --> Persisted["Persisted Machine Info Fallback"]
    Initial --> Server["Configured Server URL"]
    Service --> Client["RegistrationClient"]
    Client --> Platform["OpenFrame Platform"]
    Service --> Reported["Atomic Reported State"]
```

### Component Roles

| Component | Role in deregistration |
| --- | --- |
| `DeregistrationService` | Owns credentials, registration client, retry policy, and the accepted-report flag. |
| `InitialConfigurationService` | Supplies the configured server name and identifies local mode for TLS behavior. |
| `AgentConfigurationService` | Provides the machine ID and client secret from agent configuration. |
| `machine_info_persistence` | Supplies a persisted machine-information fallback when agent configuration is unavailable or incomplete. |
| `RegistrationClient` | Performs the actual deregistration request and returns a `DeregistrationOutcome`. |
| `DirectoryManager` | Provides the directory context needed to initialize configuration services. |

## Lifecycle And State

A `DeregistrationService` instance is created before the uninstall can erase configuration. Its constructor eagerly loads credentials and stores them in memory. This design allows the final retry to proceed even if the on-disk configuration has already been wiped.

The service has two externally relevant states:

- **Unreported**: no accepted deregistration outcome has been observed.
- **Reported**: the platform confirmed deregistration, or returned an outcome treated as equivalent because the machine is already gone or the endpoint is unavailable.

The `reported` field is an `AtomicBool`. A successful terminal outcome is published with release ordering, and the final retry checks it with acquire ordering. This prevents unnecessary post-wipe work while keeping the retry decision safe when lifecycle operations are asynchronous.

```mermaid
stateDiagram-v2
    [*] --> Unreported
    Unreported --> Attempting: deregister_best_effort
    Attempting --> Reported: Deregistered
    Attempting --> Reported: AlreadyGone
    Attempting --> Unreported: retryable failure
    Unreported --> FinalAttempt: retry_if_unreported
    FinalAttempt --> Reported: accepted or already gone
    FinalAttempt --> Unreported: final failure
    Reported --> [*]
    Unreported --> [*]: uninstall continues
```

## Construction And Credential Loading

`DeregistrationService::new` performs the following steps:

1. Creates an `InitialConfigurationService` from the supplied `DirectoryManager`.
2. Creates an `AgentConfigurationService` from the same directory context.
3. Builds a `reqwest` HTTP client with a 15-second request timeout.
4. Enables acceptance of invalid certificates only when the initial configuration reports local mode.
5. Disables proxy use with `no_proxy()` and avoids retaining idle connections for the target host.
6. Builds the platform base URL from the configured server name using HTTPS.
7. Creates a `RegistrationClient` with that base URL and HTTP client.
8. Loads credentials immediately and stores them in the service.

Construction errors are returned because the service cannot perform its intended operation without configuration or a registration client. In contrast, errors during the later deregistration request are handled as best-effort operational failures.

### Credential Precedence

The private `load_credentials` helper uses this order:

1. Read registration credentials from `AgentConfigurationService`.
2. Accept them only when both machine ID and client secret are non-empty after trimming.
3. If the configuration is absent, incomplete, or cannot be read, read persisted machine information from `machine_info_persistence`.
4. If neither source yields usable information, return no credentials and skip remote deregistration.

The fallback creates or returns `PersistedMachineInfo` containing the machine ID and client secret required by the registration client. Optional user and local-machine identifiers are not required for this uninstall report and are left unset when credentials come from agent configuration.

```mermaid
flowchart TD
    Start["Construct Service"] --> ReadConfig["Read Agent Registration Credentials"]
    ReadConfig --> Valid{{"Machine ID and Secret Valid?"}}
    Valid -->|"Yes"| Keep["Keep Credentials In Memory"]
    Valid -->|"No"| ReadPersisted["Read Persisted Machine Info"]
    ReadConfig -->|"Read Error"| ReadPersisted
    ReadPersisted --> Found{{"Persisted Info Available?"}}
    Found -->|"Yes"| Keep
    Found -->|"No"| None["No Credentials"]
    Keep --> Ready["Service Ready"]
    None --> Ready
```

## Deregistration Flow

`deregister_best_effort` is the normal entry point. If no credentials were loaded, it logs that deregistration is being skipped and returns. Otherwise it invokes the common attempt loop.

The attempt loop allows at most three requests. A request can produce one of three meaningful outcomes:

- `Deregistered`: the platform accepted the uninstall report. The service marks itself reported and stops.
- `AlreadyGone(status)`: the platform indicates that the machine is already forgotten or that the uninstall endpoint is not available. The service treats this as terminal success, logs the status, marks itself reported, and stops.
- An error: if attempts remain, the service logs the failure, waits five seconds, and tries again. After the third failure, it logs the failure and returns without failing the uninstall.

```mermaid
sequenceDiagram
    participant Lifecycle as Uninstall Lifecycle
    participant Service as DeregistrationService
    participant Client as RegistrationClient
    participant Platform as OpenFrame Platform

    Lifecycle->>Service: deregister_best_effort()
    Service->>Service: Check in-memory credentials
    Service->>Client: deregister(machine_info)
    Client->>Platform: Submit uninstall report
    alt accepted
        Platform-->>Client: Deregistered
        Client-->>Service: DeregistrationOutcome::Deregistered
        Service->>Service: Set reported to true
    else already absent or unsupported
        Platform-->>Client: AlreadyGone(status)
        Client-->>Service: DeregistrationOutcome::AlreadyGone
        Service->>Service: Set reported to true
    else request failure
        Platform-->>Client: Error
        Client-->>Service: Error
        Service->>Service: Wait five seconds when attempts remain
        Service->>Client: Retry up to three total attempts
    end
    Service-->>Lifecycle: Return without blocking uninstall indefinitely
```

## Post-Wipe Retry

`retry_if_unreported` is intended for the last stage of uninstall. It first checks the atomic `reported` flag. If the report was already accepted or treated as terminal, it returns immediately. Otherwise, it reuses the credentials captured during construction and runs the same bounded attempt loop once more.

This method addresses a partial-wipe or shutdown race in which the initial request may have failed while local cleanup proceeds. It does not reload credentials from disk, because the disk copy may no longer exist. It also does not make uninstall success dependent on the remote service: if the final attempts fail, the caller can still exit normally.

```mermaid
flowchart TD
    Wipe["Local Wipe Completes"] --> Retry["retry_if_unreported"]
    Retry --> Accepted{{"Reported Flag Set?"}}
    Accepted -->|"Yes"| Exit["Return"]
    Accepted -->|"No"| Credentials{{"Credentials In Memory?"}}
    Credentials -->|"No"| Exit
    Credentials -->|"Yes"| Attempts["Run Bounded Attempts"]
    Attempts --> Success{{"Terminal Outcome?"}}
    Success -->|"Yes"| Exit
    Success -->|"No"| Exit
```

## Timing And Failure Boundaries

The module uses explicit bounds to keep uninstall responsive:

| Setting | Value | Effect |
| --- | --- | --- |
| HTTP timeout | 15 seconds | Bounds each registration request. |
| Maximum attempts per run | 3 | Prevents an unbounded retry loop. |
| Retry delay | 5 seconds | Separates failed attempts. |
| Final retry entry point | `retry_if_unreported` | Allows a later lifecycle stage to make another bounded attempt. |

A single invocation of `run_attempts` can therefore spend time in request timeouts and retry delays, but it always terminates after the configured number of attempts. The implementation intentionally favors completing local cleanup over guaranteeing remote acknowledgement.

## Integration With Adjacent Client Services

The module fits into the broader client service layer as a narrow lifecycle participant:

- The service and configuration layers provide the directory context, server URL, and registration credentials.
- The registration client owns the wire-level registration and deregistration protocol.
- The uninstall and service-management layers control local process and service removal.
- The persisted machine-information layer protects the identity needed for cleanup across partial configuration wipes.
- Logging records skipped, accepted, already-gone, retrying, and exhausted outcomes for diagnostics.

The module does not directly coordinate tool removal, agent authentication refresh, NATS messaging, or result-outbox delivery. Those concerns remain separate from the HTTP deregistration request.

## Operational Behavior

### Successful Deregistration

A successful `Deregistered` response marks the report as complete. Subsequent calls to `retry_if_unreported` return without another request.

### Already Removed Machine

An `AlreadyGone` response is not treated as an error. This supports idempotent uninstall behavior when the backend has already removed the machine or does not expose the uninstall endpoint expected by this client version.

### Missing Credentials

If neither agent configuration nor persisted machine information contains usable credentials, the service logs the condition and skips remote deregistration. Local uninstall continues.

### Temporary Network Failure

Request failures are retried with a five-second delay until the three-attempt limit is reached. The final failure is logged, then control returns to the uninstall flow.

### Initialization Failure

Failures while creating configuration services, the HTTP client, or the registration client are returned from `new`. Callers should handle this as an inability to initialize the optional remote-cleanup component rather than as evidence that local uninstall itself should be blocked.

## Design Properties

- **Best effort:** remote cleanup is valuable but not a local uninstall prerequisite.
- **Bounded:** request timeout, retry count, and retry delay are fixed in the implementation.
- **Idempotent:** already-removed machines are treated as complete.
- **Wipe-resistant:** credentials are captured before local cleanup and can fall back to persisted machine information.
- **Proxy-independent:** the deregistration HTTP client explicitly bypasses configured proxies.
- **TLS-aware for local mode:** local mode can accept invalid certificates, while the normal path retains standard certificate validation behavior.
- **Observable:** every terminal and retry path emits an informational or warning log.

## Source And Ownership

The implementation belongs to the OpenFrame OSS Library's OpenFrame client and is consumed by the OpenFrame OSS Tenant through the `openframe_agent_lib` Cargo artifact. Refer to the verified source file for exact signatures and implementation details: [`deregistration_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deregistration_service.rs).
