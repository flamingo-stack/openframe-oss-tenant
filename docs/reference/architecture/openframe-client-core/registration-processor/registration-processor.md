# Registration Processor

The Registration Processor is the startup-time registration coordinator for the OpenFrame client agent. It determines whether the local agent already has a machine identity, repairs recoverable configuration corruption, and repeatedly attempts registration until the agent is accepted by the registration service.

The implementation is supplied by the `openframe_agent_lib` client library from the OpenFrame OSS Library and runs as part of this repository's OpenFrame client application. The documented source is [registration_processor.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/registration_processor.rs).

## Purpose and Scope

The Registration Processor has three responsibilities:

1. Read the locally persisted machine identifier.
2. Recover registration configuration when the primary configuration JSON is corrupt.
3. Register an unregistered agent and retry transient failures at a fixed 60-second interval.

It deliberately does not implement the registration protocol itself. That work belongs to `AgentRegistrationService`. It also does not own the persistence format; `AgentConfigurationService` and `AgentRegistrationService` provide the configuration and credential operations used during processing.

## Position in the Client

The module belongs to the `services.registration_processor` portion of the Rust OpenFrame client. It is a coordination layer between persisted agent configuration and the agent registration service.

```mermaid
flowchart LR
    Startup["OpenFrame Client Startup"] --> Processor["Registration Processor"]
    Processor --> Config["Agent Configuration Service"]
    Processor --> Registration["Agent Registration Service"]
    Config --> Identity["Persisted Machine Identity"]
    Registration --> Remote["Registration Backend"]
    Registration --> Response["Agent Registration Response"]
    Response --> Config
```

The processor is part of the client library artifact `openframe_agent_lib`, consumed by the OpenFrame client application. The repository ecosystem records this artifact at version `v0.0.5`; the processor source itself is maintained in the OpenFrame OSS Library.

## Main Components

### RegistrationProcessor

`RegistrationProcessor` is a clonable coordinator containing two service dependencies:

- `registration_service: AgentRegistrationService` — performs the actual agent registration request.
- `config_service: AgentConfigurationService` — reads, repairs, and updates local registration configuration.

The processor has no mutable state of its own. Each invocation of `process` derives its decision from the current configuration and delegates registration work to the injected services.

### Constructor

`RegistrationProcessor::new(registration_service, config_service) -> RegistrationProcessor` stores the supplied service instances and returns a processor ready to run.

The constructor does not perform I/O, validate configuration, or start a background task. Those operations begin only when `process` is called.

### Processing Entry Point

`RegistrationProcessor::process() -> anyhow::Result<()>` is the public asynchronous entry point. It performs the following sequence:

1. Read the machine identifier from `AgentConfigurationService`.
2. If the configuration is reported as corrupt JSON, load persisted credentials through `AgentRegistrationService::read_persisted_credentials`, replace the corrupt configuration, and read the machine identifier again.
3. Exit successfully if the machine identifier is non-empty.
4. Otherwise, begin registration attempts.
5. Retry failed attempts every 60 seconds until one succeeds.

### Registration Attempt

`attempt_registration()` is a private asynchronous helper. It calls `AgentRegistrationService::register_agent()` and adds the context message `Registration service returned an error` to failures. The helper returns the `AgentRegistrationResponse` from a successful registration, while `process` uses the success only as the signal to stop retrying.

## Processing Flow

```mermaid
flowchart TD
    Start["process() called"] --> ReadMachine["Read machine ID"]
    ReadMachine --> Corrupt{"Configuration is corrupt JSON?"}
    Corrupt -->|"Yes"| ReadCredentials["Read persisted credentials"]
    ReadCredentials --> Replace["Replace corrupt configuration"]
    Replace --> ReadAgain["Read machine ID again"]
    Corrupt -->|"No"| IdentityCheck{"Machine ID is non-empty?"}
    ReadAgain --> IdentityCheck
    IdentityCheck -->|"Yes"| AlreadyRegistered["Log already registered and return success"]
    IdentityCheck -->|"No"| Attempt["Attempt registration"]
    Attempt --> Registered{"Registration succeeds?"}
    Registered -->|"Yes"| Success["Log success and return"]
    Registered -->|"No"| Failure["Log error"]
    Failure --> Wait["Wait 60 seconds"]
    Wait --> Attempt
```

## Configuration Recovery

The first configuration read is special because the processor distinguishes a `CorruptJson` error from other failures.

When `get_machine_id()` returns `CorruptJson`, the processor:

1. Calls `AgentRegistrationService::read_persisted_credentials()`.
2. Passes the recovered credentials to `AgentConfigurationService::replace_corrupt()`.
3. Calls `get_machine_id()` again using the repaired configuration.

This recovery path is limited to the known corruption error. Any other error from the initial machine-ID read is propagated immediately. Errors while reading persisted credentials, replacing the corrupt configuration, or reading the repaired configuration are also returned rather than retried by the registration loop.

```mermaid
sequenceDiagram
    participant Processor as Registration Processor
    participant Config as Agent Configuration Service
    participant Registration as Agent Registration Service
    Processor->>Config: get_machine_id()
    Config-->>Processor: CorruptJson error
    Processor->>Registration: read_persisted_credentials()
    Registration-->>Processor: Persisted credentials
    Processor->>Config: replace_corrupt(credentials)
    Config-->>Processor: Configuration repaired
    Processor->>Config: get_machine_id()
    Config-->>Processor: Machine ID or error
```

The recovery logic treats persisted registration credentials as the source from which a damaged configuration can be reconstructed. It does not silently ignore corruption and does not start registration until the repaired configuration can be read successfully.

## Registration Retry Behavior

If the machine identifier is empty, the processor enters an unbounded retry loop:

- It calls `register_agent()` once.
- On success, it logs `Registration succeeded` and returns `Ok(())`.
- On failure, it logs the error with context and waits 60 seconds.
- It then tries again.

There is no maximum attempt count, cancellation policy, exponential backoff, or retry classification in this module. Consequently, an unavailable registration backend keeps the processing task alive and causes a new attempt every minute until cancellation occurs outside the processor or registration succeeds.

```mermaid
stateDiagram-v2
    [*] --> InspectingConfiguration
    InspectingConfiguration --> Registered: Non-empty machine ID
    InspectingConfiguration --> AttemptingRegistration: Empty machine ID
    AttemptingRegistration --> Registered: Registration succeeds
    AttemptingRegistration --> WaitingToRetry: Registration fails
    WaitingToRetry --> AttemptingRegistration: 60-second delay elapsed
    Registered --> [*]
```

## Data and Error Boundaries

| Boundary | Operation | Behavior |
|---|---|---|
| Local configuration | `get_machine_id()` | Determines whether registration is required; most errors are returned immediately. |
| Corrupt configuration recovery | `read_persisted_credentials()` | Supplies data used to reconstruct the damaged configuration. |
| Configuration repair | `replace_corrupt(...)` | Replaces the corrupt configuration before a second identity read. |
| Registration service | `register_agent()` | Performs one registration attempt and returns an `AgentRegistrationResponse` on success. |
| Retry timer | `sleep(Duration::from_secs(60))` | Delays the next attempt after a registration failure. |

The processor returns `anyhow::Result<()>`, so callers receive the original error chain for unrecoverable setup failures. Registration failures are intentionally consumed by the retry loop after being logged; they are not returned while retrying.

## Component Interaction

```mermaid
classDiagram
    class RegistrationProcessor {
        -AgentRegistrationService registration_service
        -AgentConfigurationService config_service
        +new(registration_service, config_service) RegistrationProcessor
        +process() Result
        -attempt_registration() Result
    }
    class AgentRegistrationService {
        +read_persisted_credentials() Credentials
        +register_agent() AgentRegistrationResponse
    }
    class AgentConfigurationService {
        +get_machine_id() String
        +replace_corrupt(credentials) Result
    }
    class AgentRegistrationResponse
    RegistrationProcessor --> AgentRegistrationService : delegates registration
    RegistrationProcessor --> AgentConfigurationService : reads and repairs configuration
    AgentRegistrationService --> AgentRegistrationResponse : produces
```

The diagram describes the responsibilities visible from the processor's dependencies. The registration response is returned by the private attempt helper but is not persisted directly by the processor; successful registration is expected to update the configuration through the registration service and its associated client services.

## Operational Characteristics

### Idempotent Startup Check

A non-empty machine identifier short-circuits processing. Re-running `process` for an already registered agent does not issue another registration request.

### Startup Blocking

For an unregistered agent, `process` does not return until registration succeeds or the task is externally cancelled. This makes registration a gate for any caller that awaits the processor during startup.

### Fixed Retry Interval

The retry interval is a constant 60 seconds. The delay occurs after logging a failed attempt and before the next call to `attempt_registration`.

### Logging

The processor emits informational messages when it detects an existing registration, starts registration, and completes registration. Failed attempts are logged at error level with the complete error chain and the retry interval.

## Failure Scenarios

| Scenario | Result |
|---|---|
| Machine ID is present | Log that the client is already registered and return success. |
| Configuration JSON is corrupt but persisted credentials are readable | Rebuild the configuration, re-read the machine ID, and continue. |
| Configuration JSON is corrupt and credential recovery fails | Return the recovery error. |
| Configuration read fails for a non-corruption reason | Return the original configuration error. |
| Machine ID remains empty | Start the registration loop. |
| Registration service fails | Log the failure, wait 60 seconds, and retry indefinitely. |
| Registration succeeds | Log success and return success. |

## Maintenance Guidance

Changes to this module should preserve the distinction between setup failures and registration-attempt failures. Configuration recovery errors should remain visible to the caller, while failures from an individual registration attempt should continue through the retry policy unless the surrounding product requirements change.

When changing retry behavior, consider the startup implications of an awaited infinite loop. Any new cancellation, backoff, or maximum-attempt policy should be documented together with its effect on service availability and registration traffic.

When changing the persisted configuration format, update the coordination between `get_machine_id`, `read_persisted_credentials`, and `replace_corrupt` so that corruption recovery remains explicit and cannot overwrite valid configuration accidentally.

## Source and Ownership

- Implementation: [OpenFrame OSS Library registration processor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/registration_processor.rs)
- Runtime consumer: OpenFrame client application in this repository
- Library artifact: `openframe_agent_lib`
