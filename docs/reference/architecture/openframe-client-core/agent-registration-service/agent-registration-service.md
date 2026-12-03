# Agent Registration Service

The Agent Registration Service coordinates first-time agent enrollment and reinstall recovery for the OpenFrame client. It collects machine and installation metadata, submits that data through the Registration Client, preserves the credentials returned by the server, and keeps the local machine identity stable when an installation is restored.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of this repository's OpenFrame client. The documented source is [agent_registration_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_registration_service.rs).

## Purpose And Scope

Agent Registration Service has four responsibilities:

- Validate that registration is still authorized by an available initial key.
- Decide whether the operation is a fresh installation or a reinstall.
- Build an `AgentRegistrationRequest` from local device and installation configuration.
- Persist the returned machine credentials for subsequent authentication and reinstall recovery.

It does not implement the transport protocol itself. The Registration Client performs the remote registration call, while Agent Configuration Service stores the resulting client credentials in the agent configuration.

## Position In The Client

The service sits between local configuration and device-information providers on one side and the registration transport on the other. It also bridges the server-issued identity with local persistence and the machine-ID service.

```mermaid
flowchart LR
    InitialConfig["Initial Configuration Service"] --> Registration["Agent Registration Service"]
    DeviceData["Device Data Fetcher"] --> Registration
    MachineId["Machine ID Service"] --> Registration
    Persisted["Persisted Machine Info"] --> Registration
    Registration --> Client["Registration Client"]
    Client --> Server["Registration Server"]
    Registration --> AgentConfig["Agent Configuration Service"]
    Registration --> Persisted
```

The source module imports the following collaborators:

| Collaborator | Role In Registration |
| --- | --- |
| `RegistrationClient` | Sends the registration request and distinguishes an invalid saved client secret from other failures. |
| `DeviceDataFetcher` | Supplies the hostname, agent version, and operating-system type. |
| `InitialConfigurationService` | Supplies the initial key, organization ID, optional install-time user ID, and tags. |
| `AgentConfigurationService` | Stores the returned machine ID, client ID, and client secret. |
| `MachineIdService` | Reads the local machine ID and renews it when restored credentials are rejected. |
| Machine-info persistence | Reads and writes reinstall credentials, including the server machine ID and client secret. |
| OS-version provider | Supplies the current operating-system version and build. |

## Core Types And Data

### Registration Request

`AgentRegistrationRequest` contains the metadata sent for both fresh registration and reinstall attempts:

- `hostname`: the resolved device hostname, or an empty string when resolution fails.
- `agent_version`: the locally reported OpenFrame client version.
- `organization_id`: the configured organization, omitted during serialization when empty.
- `user_id`: the install-time or restored user association, omitted when empty.
- `os_type`: the operating-system type reported by the device-data provider.
- `os_version`: the current operating-system version when available.
- `os_build`: the current operating-system build, omitted when empty.
- `tags`: configured device tags, omitted when empty.

The request model is defined in [agent_registration_request.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_request.rs).

### Registration Response

A successful call returns `AgentRegistrationResponse` with:

- `machine_id`: the server-side machine identity.
- `client_id`: the client credential identifier.
- `client_secret`: the secret used by later client authentication.

The response model is defined in [agent_registration_response.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_response.rs).

### Persisted Machine Information

`PersistedMachineInfo` stores the values needed to attempt a reinstall:

- `machine_id` and `client_secret` are required.
- `user_id` is optional and preserves the original user association when a reinstall command does not provide a new user ID.
- `local_machine_id` is optional and lets the service coordinate renewal of the local identity if the server no longer accepts the saved secret.

The persistence model is defined in [machine_info_persistence.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs).

## Service Construction

`AgentRegistrationService::new` receives all operational dependencies and stores them in a cloneable service value:

```rust
pub fn new(
    registration_client: RegistrationClient,
    device_data_fetcher: DeviceDataFetcher,
    config_service: AgentConfigurationService,
    initial_configuration_service: InitialConfigurationService,
    machine_id_service: MachineIdService,
) -> Self
```

The constructor performs no I/O. Validation, persistence reads, metadata collection, and registration begin only when `register_agent` is called.

## Registration Lifecycle

`register_agent` is the public orchestration method. Its normal path is:

1. Read the initial key from Initial Configuration Service.
2. Reject the operation if the initial key is empty.
3. Read persisted machine information with bounded retries.
4. Resolve the effective user ID.
5. Select the fresh-install or reinstall path.
6. Persist the successful server response as machine information.
7. Save registration credentials in Agent Configuration Service.
8. Return the server response to the caller.

```mermaid
flowchart TD
    Start["register_agent"] --> Key["Read initial key"]
    Key --> ValidKey{{"Initial key present?"}}
    ValidKey -->|"No"| Reject["Return validation error"]
    ValidKey -->|"Yes"| Read["Read persisted credentials"]
    Read --> Credentials{{"Credentials found?"}}
    Credentials -->|"No"| Fresh["Build request and perform fresh registration"]
    Credentials -->|"Yes"| Reinstall["Build request and attempt reinstall"]
    Reinstall --> Secret{{"Saved secret accepted?"}}
    Secret -->|"No"| Renew["Renew restored local machine identity"]
    Renew --> Fresh
    Secret -->|"Yes"| Persist["Persist successful response"]
    Fresh --> Persist
    Persist --> Config["Save registration data"]
    Config --> Done["Return registration response"]
```

## Initial-Key Guard

Before reading persisted credentials, the service obtains the initial key and requires it to be non-empty. An empty key is treated as a configuration-state error rather than as a registration attempt. The error explains that the key is cleared once a device has a log key and that another registration requires a fresh install command.

This guard prevents a client that has completed its initial setup from silently attempting to re-register without the installation authorization material expected by the server.

## Persisted-Credential Recovery

`read_persisted_credentials` reads machine information through the platform persistence layer. A read failure is retried with fixed delays of one, three, and five seconds. These delays provide a short window for transient file or startup conditions without making registration wait indefinitely.

If all retries fail, the method logs the failure and returns `None`. The caller then follows the fresh-registration path. This is deliberately different from propagating a persistence-read error: an unreadable prior record is treated as insufficient evidence for a safe reinstall, so the service recovers by asking the server to create a new registration.

A successful read can still return no credentials. That case also selects fresh registration.

## User Association Resolution

The effective user ID is resolved in this order:

1. Use the user ID supplied by the current installation configuration when it is non-empty.
2. Otherwise use the optional user ID persisted during the original installation.
3. Otherwise use an empty value.

This ordering allows an explicit install-time association to override stale state while preserving the original association across uninstall and reinstall cycles when no new user ID is supplied.

## Fresh Registration

The fresh-install path builds a request and calls the Registration Client without previous machine information. The server is responsible for generating the machine ID and client secret in this path.

The operation is wrapped with the context `Failed to register agent`, so callers receive a meaningful failure boundary while retaining the underlying error details.

```mermaid
sequenceDiagram
    participant Service as Agent Registration Service
    participant Data as Device Data Fetcher
    participant Config as Initial Configuration Service
    participant Client as Registration Client
    participant Server as Registration Server
    Service->>Config: Read initial key and registration metadata
    Service->>Data: Read hostname, version, and OS type
    Service->>Service: Read current OS version and build
    Service->>Client: Register with initial key and no saved credentials
    Client->>Server: Submit registration request
    Server-->>Client: Return machine ID and client credentials
    Client-->>Service: Return registration response
```

## Reinstall Registration

When persisted credentials are available, the service sends them with a newly built metadata request. The saved machine ID and client secret allow the server to associate the reinstall with the existing machine.

Two outcomes are handled distinctly:

- **Success:** return the server response and continue with normal persistence.
- **Invalid client secret:** log a warning, renew the local machine ID if a restored local ID exists, and retry as a fresh registration.
- **Other registration error:** propagate the error with the context `Failed to reinstall agent`.

The invalid-secret branch is the recovery boundary for stale or revoked credentials. It does not retry the same invalid secret indefinitely.

## Metadata Collection

`build_registration_request` collects metadata on a best-effort basis:

- Hostname lookup failures become an empty hostname and produce a warning.
- Agent-version lookup failures become an empty version.
- Operating-system type is obtained from the device-data provider.
- Operating-system version and build come from the current platform OS-version provider.
- Organization ID and tags come from initial configuration, defaulting to empty values when unavailable.

The method itself returns a request result, leaving the service API consistent with other fallible registration operations even though the individual metadata lookups are generally degraded to defaults.

## Credential Persistence After Success

After either fresh registration or successful reinstall, the service writes two forms of state:

1. **Machine-info persistence:** writes the server machine ID, client secret, effective user ID when non-empty, and the current local machine ID when available.
2. **Agent configuration:** calls `save_registration_data` with the server machine ID, client ID, and client secret.

Failure to write machine-info persistence is logged but does not abort the registration response. Failure while saving registration data is returned to the caller. This distinction reflects the roles of the two stores: machine-info persistence supports future reinstall recovery, while Agent Configuration Service is part of the active client credential configuration.

```mermaid
flowchart LR
    Response["Registration response"] --> MachineRecord["Persist machine ID and secret"]
    Response --> ActiveConfig["Save machine ID, client ID, and secret"]
    MachineRecord --> Future["Future reinstall recovery"]
    ActiveConfig --> Authentication["Subsequent client authentication"]
```

## Failure And Recovery Semantics

| Condition | Behavior |
| --- | --- |
| Initial key is empty | Return an immediate validation error. |
| Persisted-info read fails temporarily | Retry after one, three, and five seconds. |
| Persisted-info read remains unavailable | Log the failure and use fresh registration. |
| No persisted credentials exist | Use fresh registration. |
| Hostname cannot be resolved | Warn and submit an empty hostname. |
| Saved client secret is rejected | Renew the restored local machine identity and perform fresh registration. |
| Reinstall fails for another reason | Return the error with reinstall context. |
| Machine-info write fails after success | Log the error and continue returning the registration response. |
| Active configuration save fails | Return the error after the response has been received. |

## State And Identity Invariants

The service maintains several important invariants:

- An actual registration call requires a non-empty initial key.
- A reinstall uses saved credentials only when they can be read successfully.
- A current install-time user ID takes precedence over persisted user state.
- A rejected saved secret causes a fresh server registration rather than repeated reuse of invalid credentials.
- The response's machine ID, client ID, and client secret are saved together in active configuration.
- A local machine ID is preserved when possible and renewed when restored server credentials are no longer valid.

## Operational Considerations

Agent Registration Service is asynchronous because persistence retries, registration transport, and configuration writes may perform blocking or network-backed work. Its retry policy is intentionally small and deterministic: it handles transient startup races but does not implement a general network retry loop. Broader transport retry behavior, if any, belongs to Registration Client and is outside the supplied service implementation.

The service logs registration milestones and failure conditions, including the machine ID used for reinstall attempts and metadata fallback warnings. Secrets are not included in the service's log messages.

## Testing Focus

The source module includes a dedicated test module in `agent_registration_service_tests.rs`. Tests for this service should cover at least:

- Empty initial-key rejection.
- Fresh registration when no persisted credentials exist.
- Reinstall with valid persisted credentials.
- User-ID precedence for current versus persisted configuration.
- Fallback to fresh registration after an invalid saved client secret.
- Renewal of a restored local machine ID during that fallback.
- Retry exhaustion when persisted machine information cannot be read.
- Persistence of the response and propagation of active-configuration failures.
- Best-effort handling of missing hostname or other device metadata.

## Source And Ownership

Agent Registration Service is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client in this repository. The source file is pinned here for reference:

- [Agent Registration Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/agent_registration_service.rs)
- [Registration Request model](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_request.rs)
- [Registration Response model](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_response.rs)
- [Machine-info persistence model](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs)
