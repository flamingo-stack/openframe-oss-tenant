# Deregistration Service

The Deregistration Service reports an uninstalling OpenFrame client to the platform before local client data is removed. It is implemented in the OpenFrame OSS Library and run by the `openframe-client` service consumed by OpenFrame OSS Tenant. The service is deliberately best effort: registration failures are logged and do not prevent the local uninstall from continuing.

Source implementation: [Deregistration Service Source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deregistration_service.rs).

## Purpose And Scope

The Deregistration Service:

1. Builds a registration client from the configured platform server.
2. Loads registration credentials before the uninstall can remove them.
3. Submits an uninstall report with bounded retries.
4. Performs a last-chance retry before process exit when no successful report has been recorded.

It does not own local deletion, service shutdown, or tool cleanup. Those operations belong to the surrounding client lifecycle. Deregistration is the coordination step that allows the backend to remove or forget the machine record.

## Runtime Context

The service is part of the Rust `openframe-client` implementation supplied by the `openframe_agent_lib` artifact. In the tenant deployment, that client is assembled from the OpenFrame OSS Library at version `7.0.11`.

The service depends on:

- `RegistrationClient` for HTTP transport and response classification.
- `AgentConfigurationService` for the primary registration credential lookup.
- `InitialConfigurationService` for the platform server address and local-mode TLS behavior.
- `DirectoryManager` to initialize configuration services.
- `PersistedMachineInfo` and the machine-info persistence store as a fallback credential source.
- `reqwest`, `tokio`, `tracing`, and `anyhow` for transport, timing, logging, and error context.

```mermaid
flowchart LR
    Uninstall["Client Uninstall"] --> Service["Deregistration Service"]
    Service --> Config["Configuration Services"]
    Service --> Credentials["Persisted Machine Credentials"]
    Service --> Client["Registration Client"]
    Client --> Endpoint["Platform Uninstall Endpoint"]
    Endpoint --> Backend["Platform Machine Record"]
```

## Service Structure

`DeregistrationService` contains three pieces of state:

- `registration_client`: a `RegistrationClient` configured with the platform base URL and a dedicated HTTP client.
- `credentials`: an optional `PersistedMachineInfo` loaded during construction.
- `reported`: an `AtomicBool` that records whether the platform has accepted the deregistration or has already forgotten the machine.

Loading credentials in `new` is important. The final retry may occur after the on-disk configuration has been wiped, so the service retains the required machine ID and client secret in memory.

### Construction

`DeregistrationService::new` performs these steps:

1. Clones the supplied `DirectoryManager` into `InitialConfigurationService` and `AgentConfigurationService`.
2. Reads whether the client is running in local mode.
3. Creates a `reqwest` client with a 15-second request timeout.
4. Enables invalid-certificate acceptance only when local mode requires it.
5. Disables proxy use with `no_proxy()`.
6. Prevents reuse of idle connections across hosts by setting the idle pool size to zero.
7. Builds a base URL in the form `https://` followed by the configured server address.
8. Creates the `RegistrationClient`.
9. Loads registration credentials from configuration, then falls back to persisted machine information.

Any failure while initializing configuration, the HTTP client, or the registration client is returned with contextual error information. Credential-read failures are logged and treated as missing credentials instead.

## Credential Resolution

The private `load_credentials` function checks sources in a deliberate order:

1. `AgentConfigurationService::get_registration_credentials`.
2. `machine_info_persistence::read`.

The configuration result is accepted only when both the machine ID and client secret are non-empty after trimming. When accepted, the values are wrapped in `PersistedMachineInfo`; optional user and local-machine identifiers are not needed for deregistration and are left unset.

If configuration credentials are unavailable, malformed, or empty, the fallback persistence store is read. Failure to read either source is logged, but does not make construction fail. This preserves the best-effort behavior of the uninstall path.

```mermaid
flowchart TD
    Start["Load Credentials"] --> Config["Read Agent Configuration"]
    Config --> Valid{{"Machine ID and Secret Valid?"}}
    Valid -->|"Yes"| Memory["Keep Credentials In Memory"]
    Valid -->|"No"| Persisted["Read Persisted Machine Info"]
    Config -->|"Read Error"| Persisted
    Persisted --> Found{{"Machine Info Available?"}}
    Found -->|"Yes"| Memory
    Found -->|"No"| Missing["Continue Without Credentials"]
```

## Deregistration Request

The registration client sends a `POST` request to:

```text
https://<configured-server>/clients/api/agents/uninstall
```

The request includes these headers:

- `X-Machine-Id`: the persisted machine identifier.
- `X-Client-Secret`: the persisted client secret.

The request also includes a JSON body containing `deletedAt`, an RFC 3339 UTC timestamp with microsecond precision. The body is required by the load balancer even though the backend contract does not require a body semantically.

A successful HTTP response becomes `DeregistrationOutcome::Deregistered`. Responses classified by `RegistrationClient` as already gone become `DeregistrationOutcome::AlreadyGone`. Other responses are converted into errors that include the HTTP status and response body when available.

## Best-Effort Execution

`deregister_best_effort` is the normal entry point during uninstall:

- If no credentials were loaded, it logs that deregistration is being skipped and returns.
- If credentials exist, it logs the start of reporting and invokes the bounded attempt loop.
- It never propagates a deregistration failure to the uninstall caller.

The attempt loop allows up to three requests. Failed attempts before the last one are separated by a five-second asynchronous delay. Each failure is logged with its attempt number. After the final failure, the service logs the error and allows uninstall to continue.

```mermaid
flowchart TD
    Begin["Begin Best-Effort Report"] --> Credentials{{"Credentials Loaded?"}}
    Credentials -->|"No"| Skip["Log Skip and Return"]
    Credentials -->|"Yes"| Attempt["Send Deregistration Request"]
    Attempt --> Outcome{{"Request Outcome"}}
    Outcome -->|"Deregistered"| Accepted["Mark Reported"]
    Outcome -->|"Already Gone"| Accepted
    Outcome -->|"Error and Attempts Remain"| Wait["Wait Five Seconds"]
    Wait --> Attempt
    Outcome -->|"Final Error"| Continue["Log Failure and Continue Uninstall"]
```

## Last-Chance Retry

`retry_if_unreported` is intended to run after the local wipe or near process exit. It first reads `reported` with acquire ordering:

- If the flag is already set, it returns without another request.
- If credentials were never available, it also returns.
- Otherwise, it logs that the report is still unreported and invokes the same three-attempt loop.

The retry method is therefore idempotent at the service level: a successful or already-gone result prevents later retry work, while an unsuccessful result remains non-fatal.

## Outcome And State Semantics

The service treats two remote outcomes as terminal success:

| Outcome | Meaning | Local state change |
|---|---|---|
| `Deregistered` | The platform accepted the uninstall report. | `reported` becomes `true`. |
| `AlreadyGone` | The platform no longer has the machine, or the endpoint reports an equivalent already-removed condition. | `reported` becomes `true`. |
| Error | The request could not be completed or returned an unrecognized failure status. | `reported` remains unchanged. |

The atomic flag uses release ordering when written and acquire ordering when read. This makes the accepted result visible to a later `retry_if_unreported` call without requiring a mutex.

## Timing And Failure Boundaries

The configured limits are intentionally small because deregistration must not hold up the local wipe:

| Setting | Value | Effect |
|---|---:|---|
| HTTP timeout | 15 seconds | Bounds an individual HTTP request. |
| Attempts per run | 3 | Limits the request loop for both public methods. |
| Retry delay | 5 seconds | Separates failed attempts before the final attempt. |

A worst-case run can therefore include three request timeouts and two five-second delays, subject to transport behavior. The code does not introduce an unbounded retry loop or a persistent background retry worker.

## Operational Observability

The service uses structured tracing messages for the main branches:

- Missing credentials are reported as an informational skip.
- A report begins with an informational message.
- Successful deregistration and already-gone responses are informational.
- Intermediate failures include the current attempt, total attempts, error, and retry delay.
- Final failure includes the total attempt count and explicitly states that uninstall continues.
- Credential persistence read failures are warnings.

Operators should distinguish a final deregistration warning from an uninstall failure. The warning means the platform may retain the machine record until another cleanup mechanism removes it; it does not mean that the local uninstall was aborted.

## Design Invariants

The implementation preserves several important invariants:

- **Uninstall is not blocked indefinitely.** Both transport and retry counts are bounded.
- **Credentials survive partial wipes.** They are captured during service construction and may also be recovered from the persisted machine-info store.
- **Already-removed machines are not retried.** The registration client maps that condition to a terminal outcome.
- **Deregistration failure is non-fatal.** The service logs the failure and returns control to uninstall.
- **Local-mode TLS behavior is scoped.** Acceptance of invalid certificates is enabled only when the initial configuration reports local mode.
- **No proxy is used for this security-sensitive cleanup request.** The dedicated HTTP client calls `no_proxy()`.

## Maintenance Notes

Changes to this module should preserve the ordering of the uninstall lifecycle: construct the service and load credentials before wiping configuration, call `deregister_best_effort` during uninstall, and call `retry_if_unreported` before the process exits. Changes to the endpoint, headers, body, or `DeregistrationOutcome` classification must remain compatible with the `RegistrationClient` implementation and the platform uninstall contract.
