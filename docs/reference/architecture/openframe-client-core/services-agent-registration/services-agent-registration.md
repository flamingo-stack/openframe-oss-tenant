# Services Agent Registration

## Overview

The Services Agent Registration module coordinates first-time agent enrollment and reinstall recovery for the OpenFrame client. It collects install-time configuration and device facts, submits them through the registration client, preserves the returned machine credentials, and updates the agent configuration used by later authentication and service startup.

The implementation is supplied by the `openframe_agent_lib` Cargo artifact from OpenFrame OSS Library, consumed by OpenFrame OSS Tenant at version `v0.0.5`. The module is implemented in `agent_registration_service.rs` in that library.

[View the source implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_registration_service.rs)

## Responsibilities

The Services Agent Registration module is responsible for:

- Rejecting registration when the one-time initial key has already been cleared.
- Reading credentials persisted by an earlier installation.
- Choosing between fresh registration and reinstall registration.
- Preserving the install-time user association, including across uninstall and reinstall cycles.
- Building a registration request from hostname, agent version, operating-system information, organization, user, and tags.
- Recovering from an invalid persisted client secret by renewing the local machine identity and registering as a new machine.
- Persisting the server response in both machine-info storage and the agent configuration service.

It does not own the transport protocol or server-side registration policy. Those concerns are delegated to `RegistrationClient` and the service endpoint behind its configured base URL.

## Architecture Overview

The service is an orchestration layer over five collaborators. Configuration services provide install metadata and durable credentials, device services provide runtime facts, the registration client performs the remote operation, and machine identity services preserve local identity continuity.

```mermaid
flowchart LR
    Caller["Client Startup or Registration Processor"] --> Registration["Agent Registration Service"]
    Registration --> Initial["Initial Configuration Service"]
    Registration --> Persisted["Persisted Machine Info"]
    Registration --> Device["Device Data Fetcher"]
    Registration --> Machine["Machine ID Service"]
    Registration --> Client["Registration Client"]
    Client --> Server["Registration Server"]
    Registration --> Config["Agent Configuration Service"]
```

### Main Collaborators

| Collaborator | Role in Registration |
| --- | --- |
| `InitialConfigurationService` | Supplies the initial key, organization ID, optional user ID, and device tags. |
| `DeviceDataFetcher` | Supplies hostname, agent version, and operating-system type. |
| `MachineIdService` | Provides the local machine ID and can renew it when restored credentials are rejected. |
| `RegistrationClient` | Sends fresh or reinstall registration requests to the configured remote service. |
| Machine-info persistence | Reads and writes the machine ID, client secret, persisted user ID, and local machine ID. |
| `AgentConfigurationService` | Stores the returned machine ID, client ID, and client secret for subsequent client operation. |
| OS-version provider | Supplies the current operating-system version and build. |

## Service API

### `AgentRegistrationService::new`

Constructs the service with its registration, device-data, configuration, initial-configuration, and machine-ID collaborators. The service is cloneable, so callers can retain or pass service handles without duplicating these collaborators.

### `AgentRegistrationService::register_agent`

Runs the complete registration workflow and returns an `AgentRegistrationResponse` containing:

- `machine_id`: the server-assigned or restored machine identity.
- `client_id`: the client identifier used by later client operations.
- `client_secret`: the credential associated with the client identifier.

The method fails if the initial key is empty, if request construction or registration fails, or if the returned registration data cannot be saved through `AgentConfigurationService`. Failure to write the auxiliary persisted machine-info record is logged but does not by itself fail registration.

### `AgentRegistrationService::read_persisted_credentials`

Reads `PersistedMachineInfo` from local storage. Read failures are retried after one, three, and five seconds. After those retries are exhausted, the method logs the failure and returns `None`, allowing the caller to proceed with fresh registration instead of treating unreadable prior state as a permanent registration failure.

## Registration Data Model

The request is represented by `AgentRegistrationRequest` and includes the following values:

| Field | Source | Serialization behavior |
| --- | --- | --- |
| `hostname` | `DeviceDataFetcher` | Always serialized, including when unresolved as an empty string. |
| `agent_version` | `DeviceDataFetcher` | Always serialized, with an empty fallback if unavailable. |
| `organization_id` | `InitialConfigurationService` | Omitted when empty. |
| `user_id` | Install-time configuration or persisted credentials | Omitted when empty. |
| `os_type` | `DeviceDataFetcher` | Always serialized. |
| `os_version` | Current OS-version provider | Omitted when unavailable. |
| `os_build` | Current OS-version provider | Omitted when empty. |
| `tags` | `InitialConfigurationService` | Omitted when empty. |

The response is represented by `AgentRegistrationResponse` and contains the three server-issued registration credentials. The persisted record intentionally stores only the machine ID, client secret, optional user ID, and optional local machine ID. The client ID is instead saved in the agent configuration record after registration succeeds.

## Registration Flow

```mermaid
flowchart TD
    Start["Start Registration"] --> Key["Read Initial Key"]
    Key --> Valid{{"Initial Key Present?"}}
    Valid -->|"No"| Reject["Fail and Require Fresh Install Command"]
    Valid -->|"Yes"| Read["Read Persisted Credentials"]
    Read --> Found{{"Credentials Found?"}}
    Found -->|"No"| Fresh["Build Request and Register Fresh Machine"]
    Found -->|"Yes"| Reinstall["Build Request and Register with Saved Credentials"]
    Reinstall --> Secret{{"Client Secret Accepted?"}}
    Secret -->|"Yes"| Response["Receive Registration Response"]
    Secret -->|"No, Secret Invalid"| Renew["Renew Local Machine ID if Restored"]
    Renew --> Fresh
    Secret -->|"Other Error"| Fail["Return Registration Error"]
    Fresh --> Response
    Response --> Persist["Persist Machine Info"]
    Persist --> Save["Save Registration Data"]
    Save --> Done["Return Registration Response"]
```

## Fresh Installation

A fresh installation follows these steps:

1. Read the initial key and verify that it is non-empty.
2. Attempt to read persisted machine information.
3. If no usable record is available, resolve the configured user ID and build a request from current device data.
4. Call `RegistrationClient::register` without prior machine credentials.
5. Receive the server-generated machine ID and client secret, together with the client ID.
6. Persist machine information and save registration data in the agent configuration.

The server therefore owns generation of the machine ID and client secret for the initial enrollment.

## Reinstallation

When persisted credentials are available, the service sends the saved machine ID and client secret with the new registration request. The persisted user ID is used only when the current install-time configuration does not provide a user ID. This gives a new installation an explicit user association when one is supplied while preserving the original association when it is not.

A successful reinstall follows the same persistence sequence as a fresh installation. If the server reports `ClientSecretInvalid`, the service:

1. Logs that the saved credentials were rejected.
2. Calls `MachineIdService::renew_if_restored` with the previously persisted local machine ID.
3. Performs a fresh registration without the invalid persisted credentials.
4. Persists the newly returned credentials.

Other registration errors are wrapped with reinstall context and returned to the caller.

## Persistence And Recovery

The module uses two persistence destinations with different purposes:

- **Machine-info persistence** supports reinstall recovery. It records the server machine ID, client secret, optional user ID, and local machine ID. A write failure is logged as an auxiliary persistence problem.
- **Agent configuration persistence** stores the machine ID, client ID, and client secret needed by the running client. A failure here fails the overall registration operation because later client authentication depends on this record.

The persisted-read retry policy is deliberately bounded:

| Attempt phase | Delay before retry |
| --- | ---: |
| First read failure | 1 second |
| Second read failure | 3 seconds |
| Third read failure | 5 seconds |
| After the final failure | Fall back to fresh registration |

This policy treats transient filesystem availability problems differently from invalid server credentials. A local read problem permits fresh enrollment, while an explicit invalid-secret response triggers local identity renewal before fresh enrollment.

## Initial-Key Guard

The initial key is treated as a one-time installation capability. `register_agent` rejects an empty key with a message explaining that the key is cleared once the device holds a log key and that another registration requires a fresh install command. This prevents an already-configured client from silently attempting an unsupported re-registration path.

## Error Handling And Observability

The module uses structured logging at the registration boundary:

- `info` records whether the operation is fresh or reinstall-based and records the hostname selected for the request.
- `warn` records retryable persisted-read failures, an empty hostname, and invalid saved credentials.
- `error` records exhausted persisted-read attempts and auxiliary machine-info persistence failures.
- `anyhow::Context` adds operation context to fresh-registration, reinstall, and configuration-save failures.

An empty hostname, agent version, organization ID, or tag set does not automatically abort request construction. The service supplies empty or absent values according to each field's model semantics, allowing the server to apply its own validation policy.

## Component Interaction

```mermaid
sequenceDiagram
    participant Startup as Client Startup
    participant Service as Agent Registration Service
    participant Initial as Initial Configuration Service
    participant Store as Machine Info Store
    participant Device as Device Data Fetcher
    participant Client as Registration Client
    participant Server as Registration Server
    participant Config as Agent Configuration Service

    Startup->>Service: register_agent()
    Service->>Initial: get_initial_key()
    Service->>Store: read persisted credentials
    Store-->>Service: credentials or no record
    Service->>Initial: resolve user, organization, and tags
    Service->>Device: collect hostname, version, and OS type
    Service->>Client: register(initial key, optional saved credentials, request)
    Client->>Server: submit registration
    Server-->>Client: registration response or error
    Client-->>Service: response
    Service->>Store: write machine info
    Service->>Config: save registration data
    Config-->>Service: save result
    Service-->>Startup: registration response
```

## Security Considerations

Registration handles the initial key, client secret, and machine identity. Implementations and operators should therefore treat the following as sensitive:

- The initial key, because it authorizes enrollment.
- The client secret, because it authenticates the registered client.
- Persisted machine-info storage, because it can restore an installation's server identity.
- Registration logs, which identify machines and may include operational details about recovery decisions.

The module does not expose the secret in its documented request model beyond passing it to the registration client and persistence layers. Transport security, endpoint authentication, and server-side validation remain responsibilities of the configured registration client and service infrastructure.

## Operational Scenarios

### First Enrollment

No persisted machine record exists. The service submits device metadata with no prior credentials, receives new server credentials, and saves them locally.

### Reinstall With Valid Credentials

A persisted machine record exists and its client secret remains valid. The service restores the server identity and preserves the persisted user association when no new user ID is supplied.

### Reinstall With Invalid Credentials

A persisted record exists but the server rejects its client secret. The service renews the restored local machine identity, performs fresh registration, and replaces the stored registration data.

### Temporarily Unavailable Machine-Info Storage

Reads fail transiently. The service waits through the bounded retry schedule. If all attempts fail, it proceeds as a fresh registration rather than blocking indefinitely.

### Missing Initial Key

The initial key is empty. The service stops before reading credentials or contacting the registration service and reports that a fresh install command is required.

## Integration Boundaries

The Services Agent Registration module sits between installation/bootstrap services and the broader client runtime:

- `InitialConfigurationService` supplies installation inputs.
- `DeviceDataFetcher` and the OS-version provider supply enrollment metadata.
- `RegistrationClient` defines the remote registration transport boundary.
- `AgentConfigurationService` makes the result available to authentication and other client services.
- Machine-ID persistence and `MachineIdService` provide reinstall continuity.
- The authentication, token-refresh, deregistration, and registration-processing services consume the resulting state during later lifecycle phases.

The module tree identifies these neighboring services, but no additional local documentation links are created here because their documentation files were not verified in the current generation run.

## Source And Artifact Information

- **Owning library:** OpenFrame OSS Library.
- **Library artifact:** `openframe_agent_lib`.
- **Consumed version:** `v0.0.5`.
- **Source file:** `clients/openframe-client/src/services/agent_registration_service.rs`.
- **Repository role:** The OpenFrame OSS Tenant runs this client library as part of its deployed OpenFrame services.
