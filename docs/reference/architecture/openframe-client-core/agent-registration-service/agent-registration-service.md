# Agent Registration Service

The Agent Registration Service coordinates the first registration of an OpenFrame client and the restoration of an existing machine identity during reinstall. It gathers local device and installation metadata, chooses between fresh registration and credential-based re-registration, persists the server-issued identity, and updates the client configuration used by later services.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is executed by this repository's OpenFrame client. The source is available in the [Agent Registration Service implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_registration_service.rs).

## Scope and Runtime Context

Agent Registration Service is a client-side orchestration service. It does not expose a server endpoint itself. Instead, it uses the registration client to communicate with the OpenFrame backend and coordinates local configuration, machine identity, and device-information services.

The service is part of the `openframe-client-core` module and is consumed at runtime through the `openframe_agent_lib` Cargo artifact. The tenant repository pins the corresponding OpenFrame OSS Library dependencies to version `7.0.11`; the source link above identifies the exact implementation snapshot represented by the supplied component.

Its responsibilities are deliberately narrow:

- Validate that an installation key is still available.
- Read credentials persisted by an earlier installation.
- Preserve the configured user association when possible.
- Build a registration request from local machine data.
- Perform a fresh registration or a reinstall registration.
- Recover from an invalid persisted client secret by registering a new machine.
- Persist the resulting machine credentials and save registration data for the rest of the client.

It does not own authentication token refresh, ongoing session management, deregistration, or periodic device reporting. Those concerns belong to adjacent client services.

## Architecture Overview

The service is constructed with five collaborators. `RegistrationClient` performs the remote registration operation. `DeviceDataFetcher` supplies host and client metadata. `InitialConfigurationService` supplies installation-time values. `MachineIdService` manages the local machine identifier when a restored identity must be replaced. `AgentConfigurationService` stores the successful registration result for subsequent client operations.

```mermaid
flowchart LR
    Caller["Client startup or installation flow"] --> RegistrationService["Agent Registration Service"]
    RegistrationService --> RegistrationClient["Registration Client"]
    RegistrationClient --> Backend["OpenFrame registration backend"]
    RegistrationService --> DeviceData["Device Data Fetcher"]
    RegistrationService --> InitialConfig["Initial Configuration Service"]
    RegistrationService --> MachineId["Machine ID Service"]
    RegistrationService --> PersistedInfo["Persisted machine information"]
    RegistrationService --> AgentConfig["Agent Configuration Service"]
    DeviceData --> RegistrationService
    InitialConfig --> RegistrationService
    MachineId --> RegistrationService
    Backend --> RegistrationClient
```

### Component Responsibilities

| Component | Role in registration |
| --- | --- |
| `AgentRegistrationService` | Orchestrates validation, credential selection, request construction, registration, fallback, and persistence. |
| `RegistrationClient` | Sends the registration request with the installation key and, for reinstalls, previously persisted machine credentials. |
| `DeviceDataFetcher` | Provides hostname, agent version, and operating-system type. |
| `InitialConfigurationService` | Provides the initial key, organization ID, optional user ID, and tags. |
| `MachineIdService` | Provides the local machine ID and renews it when restored server credentials are rejected. |
| `AgentConfigurationService` | Saves the returned machine ID, client ID, and client secret for later authentication and service startup. |
| Machine information persistence | Reads and writes the machine ID, client secret, user association, and local machine ID across installation cycles. |

## Construction and Dependencies

`AgentRegistrationService::new` receives all runtime dependencies explicitly and stores them in a cloneable service value. This keeps orchestration separate from transport and platform-specific data collection.

```rust
pub fn new(
    registration_client: RegistrationClient,
    device_data_fetcher: DeviceDataFetcher,
    config_service: AgentConfigurationService,
    initial_configuration_service: InitialConfigurationService,
    machine_id_service: MachineIdService,
) -> Self
```

The constructor performs no registration and no I/O. Registration starts only when `register_agent` is called.

## Registration Lifecycle

`register_agent` is the public entry point. Its sequence is:

1. Read the installation-time initial key.
2. Reject an empty key. The implementation treats an empty key as evidence that the device has already completed the relevant installation state and needs a fresh install command before another registration can occur.
3. Read persisted machine information with bounded retry delays.
4. Resolve the user ID, preferring the current installation configuration and then falling back to the persisted value.
5. Select fresh registration or reinstall registration.
6. Persist the returned server identity and local machine association.
7. Save registration data in `AgentConfigurationService`.
8. Return the `AgentRegistrationResponse` to the caller.

```mermaid
flowchart TD
    Start["register_agent called"] --> InitialKey["Read initial key"]
    InitialKey --> KeyValid{"Initial key present?"}
    KeyValid -->|"No"| Fail["Return validation error"]
    KeyValid -->|"Yes"| ReadCredentials["Read persisted credentials"]
    ReadCredentials --> CredentialsFound{"Credentials found?"}
    CredentialsFound -->|"No"| Fresh["Perform fresh registration"]
    CredentialsFound -->|"Yes"| Reinstall["Attempt reinstall registration"]
    Reinstall --> SecretValid{"Saved secret accepted?"}
    SecretValid -->|"Yes"| Persist["Persist returned identity"]
    SecretValid -->|"No"| Renew["Renew restored local machine ID"]
    Renew --> Fresh
    Fresh --> Persist
    Persist --> SaveConfig["Save registration data"]
    SaveConfig --> ReturnResponse["Return registration response"]
```

## Registration Request Data

The private `build_registration_request` method assembles an `AgentRegistrationRequest`. Values are collected independently so an unavailable optional local value does not prevent the request from being constructed.

| Request field | Source | Fallback or behavior |
| --- | --- | --- |
| `hostname` | `DeviceDataFetcher::get_hostname` | Empty string when hostname resolution fails, with a warning. |
| `agent_version` | `DeviceDataFetcher::get_agent_version` | Empty string when the version cannot be resolved. |
| `organization_id` | `InitialConfigurationService::get_org_id` | Empty string when not configured. |
| `user_id` | Resolved installation or persisted user ID | Empty string when neither source contains a value. |
| `os_type` | `DeviceDataFetcher::get_os_type` | Taken from the platform data fetcher. |
| `os_version` | Current platform OS version | Uses the current version value. |
| `os_build` | Current platform OS version | Uses the current build value. |
| `tags` | `InitialConfigurationService::get_tags` | Empty or default collection when no tags are configured. |

The method logs the hostname selected for registration. It warns when no hostname is available, but it does not fail solely because the hostname is empty.

## Fresh Registration

`fresh_install` builds a request and calls `RegistrationClient::register` with:

- The current initial key.
- No prior machine credentials.
- The collected registration request.

In this path, the server is responsible for generating the machine ID and client secret. Transport or server failures are returned with the context `Failed to register agent`.

```mermaid
sequenceDiagram
    participant Service as Agent Registration Service
    participant Data as Device Data Fetcher
    participant Client as Registration Client
    participant Server as Registration backend
    Service->>Data: Collect device metadata
    Service->>Service: Build registration request
    Service->>Client: register(initial key, no saved credentials, request)
    Client->>Server: Submit fresh registration
    Server-->>Client: Agent registration response
    Client-->>Service: Return machine identity and client credentials
```

## Reinstall Registration

When persisted machine information is available, `reinstall` sends the saved machine ID and client secret along with a newly built request. This allows the backend to associate the reinstall with the existing machine identity.

The result is handled in three ways:

- Successful registration returns the server response unchanged.
- `RegistrationError::ClientSecretInvalid` is treated as a recoverable identity conflict. The service renews the restored local machine ID when possible, then executes the fresh-registration path.
- Any other registration error is returned with the context `Failed to reinstall agent`.

The fallback is intentionally limited to an invalid saved secret. Other failures remain errors so network failures, malformed requests, and unexpected server responses are not silently converted into new machine registrations.

```mermaid
flowchart TD
    Begin["Saved machine information available"] --> Submit["Submit machine ID and client secret"]
    Submit --> Result{"Registration result"}
    Result -->|"Success"| Existing["Keep returned identity"]
    Result -->|"Client secret invalid"| RenewLocal["Renew restored local machine ID"]
    RenewLocal --> NewRegistration["Run fresh registration"]
    Result -->|"Other error"| ReinstallError["Return reinstall error"]
```

## Persisted Credential Reading

`read_persisted_credentials` reads platform-persisted machine information before choosing the registration path. A read failure is retried with the following delays:

| Retry transition | Delay |
| --- | ---: |
| First retry | 1 second |
| Second retry | 3 seconds |
| Third retry | 5 seconds |

After the retry schedule is exhausted, the service logs the failure and returns `Ok(None)`. That behavior intentionally treats unreadable persisted information as a signal to perform fresh registration rather than preventing the client from registering at all.

A successful read can produce either a credential record or no record. No record selects the fresh-install path. A record containing a previous machine ID and client secret selects the reinstall path.

## User Association Preservation

`resolve_user_id` applies an explicit precedence rule:

1. Use the user ID supplied by the current installation configuration when it is non-empty.
2. Otherwise use the user ID persisted with the earlier machine information.
3. Otherwise use an empty user ID.

This preserves the original user association during uninstall and reinstall cycles when a new installation command does not provide a user ID.

## Persistence and Configuration Handoff

After either registration path returns an `AgentRegistrationResponse`, the service creates a `PersistedMachineInfo` record containing:

- The returned machine ID.
- The returned client secret.
- The resolved user ID when it is non-empty.
- The local machine ID when `MachineIdService::get` returns a non-empty value.

The machine information persistence write is best effort. A write failure is logged, but it does not replace a successful registration response with an error.

The subsequent `AgentConfigurationService::save_registration_data` call is required for the normal client configuration flow. Its failure is propagated, so callers can distinguish a registration that could not be made available to the running client from one that completed fully.

```mermaid
flowchart LR
    Response["Agent registration response"] --> Record["Build PersistedMachineInfo"]
    Record --> Disk["Write machine information"]
    Record --> Config["Save machine ID, client ID, and client secret"]
    Disk --> NextInstall["Available to a later reinstall"]
    Config --> Runtime["Available to runtime client services"]
```

## Error and Recovery Behavior

| Condition | Behavior |
| --- | --- |
| Initial key is empty | Return an error immediately and do not contact the registration backend. |
| Persisted information read fails temporarily | Retry after 1, 3, and 5 seconds. |
| Persisted information remains unreadable | Log the failure and continue as a fresh registration. |
| Hostname or agent version is unavailable | Use an empty value and continue building the request. |
| Fresh registration fails | Return an error with fresh-registration context. |
| Saved client secret is invalid | Renew the restored local machine ID and retry as a fresh registration. |
| Reinstall fails for another reason | Return an error with reinstall context. |
| Machine information write fails | Log the error and continue. |
| Configuration save fails | Propagate the error after registration and persistence handling. |

## Operational Considerations

### Identity Continuity

The preferred reinstall path keeps the server-side machine identity stable by reusing the persisted machine ID and client secret. The invalid-secret fallback intentionally breaks that continuity and creates a new registration. The local machine ID renewal prevents a stale restored local identity from being reused after that transition.

### Safe Retry Boundaries

The service retries only local persisted-information reads. Registration requests themselves are not retried inside this service except for the specific invalid-secret recovery path. This avoids creating uncontrolled duplicate registrations for unknown transport or server failures.

### Logging

The implementation emits informational logs for the selected registration mode and hostname, warnings for recoverable conditions, and errors for persistence-read exhaustion or machine-information write failures. Secrets are not included in the messages shown by the supplied implementation.

### Idempotence Expectations

A repeated call with valid persisted credentials attempts reinstall registration. A repeated call without usable credentials performs fresh registration. Therefore, callers should invoke registration as part of a controlled startup or installation lifecycle and should not treat arbitrary repeated calls as inherently idempotent.

## Public API Summary

### `AgentRegistrationService::new`

Creates a service from the registration, data-collection, configuration, initial-configuration, and machine-ID collaborators. It performs no network or file operations.

### `AgentRegistrationService::register_agent`

Asynchronously executes the complete registration lifecycle and returns an `AgentRegistrationResponse` on success. It may return validation, persistence, transport, or configuration errors.

### `AgentRegistrationService::read_persisted_credentials`

Asynchronously reads persisted machine information with bounded retries. It returns `Some` for usable saved credentials, `None` when no credentials exist or reading ultimately fails, and an error only for failures outside the handled read path.

## Related Data Contracts

The service directly coordinates these supplied contracts:

- `AgentRegistrationRequest` represents the local metadata sent to the registration client.
- `AgentRegistrationResponse` contains the server-issued machine identity and client credentials returned from registration.
- `PersistedMachineInfo` stores the values needed to recognize a reinstall and preserve local association data.
- `RegistrationError::ClientSecretInvalid` identifies the one registration failure that triggers new-machine recovery.

The detailed definitions of these contracts are maintained by their owning modules in the OpenFrame OSS Library. This document describes only how Agent Registration Service uses them.

## Source and Ownership

- Implementation: [openframe-oss-lib Agent Registration Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_registration_service.rs)
- Runtime artifact: `openframe_agent_lib`
- Executing client module: `openframe-client-core`
- Tenant-pinned OpenFrame OSS Library dependency line: `7.0.11`
