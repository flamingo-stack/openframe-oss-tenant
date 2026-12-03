# Registration Processor

The Registration Processor is the client-side orchestration component responsible for ensuring that an OpenFrame agent has a usable machine identity. It belongs to the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs as part of the OpenFrame client supplied by this repository.

The processor has two primary responsibilities:

- Detect whether registration has already completed.
- Recover from corrupt persisted configuration and retry registration until it succeeds.

The implementation is intentionally small. It delegates credential creation and server interaction to `AgentRegistrationService`, while `AgentConfigurationService` supplies and repairs the locally persisted machine identity.

## Scope and Ownership

| Item | Value |
| --- | --- |
| Runtime component | OpenFrame client |
| Library | `openframe_agent_lib` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | [`registration_processor.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/registration_processor.rs) |
| Language | Rust |
| Main type | `RegistrationProcessor` |
| Public operations | `new`, `process` |
| Registration response | `AgentRegistrationResponse` |

The source is consumed by the OpenFrame OSS Tenant client at the pinned `openframe_agent_lib` version `v0.0.5`.

## Responsibilities

### Registration State Detection

`process` reads the machine identifier through `AgentConfigurationService::get_machine_id`. A non-empty machine identifier is treated as proof that the agent is already registered. The processor logs this state and returns successfully without contacting the registration endpoint.

### Corrupt Configuration Recovery

If reading the machine identifier fails with `CorruptJson`, the processor does not immediately enter the retry loop. Instead, it:

1. Reads persisted registration credentials through `AgentRegistrationService::read_persisted_credentials`.
2. Replaces the corrupt configuration using `AgentConfigurationService::replace_corrupt`.
3. Reads the machine identifier again.

Errors that are not `CorruptJson` are propagated immediately.

### Registration Retry

When the machine identifier is empty, the processor calls `AgentRegistrationService::register_agent`. A successful attempt ends processing. Any error is logged with context, followed by a fixed 60-second delay before the next attempt.

The retry loop has no maximum attempt count and no terminal failure state in this component. It is therefore intended for long-running client operation where transient service, network, or startup failures should be retried without losing the process.

## Architecture Overview

The processor is an orchestration layer rather than an implementation of registration protocol details. It coordinates configuration state, persisted credential recovery, and the registration service.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Processor["RegistrationProcessor"]
    Processor --> Config["AgentConfigurationService"]
    Processor --> Registration["AgentRegistrationService"]
    Config --> MachineId["Persisted Machine Identity"]
    Registration --> Credentials["Persisted Registration Credentials"]
    Registration --> Server["Registration Service"]
    Server --> Response["AgentRegistrationResponse"]
```

### Component Relationships

- `RegistrationProcessor` owns the control flow and retry policy.
- `AgentConfigurationService` provides the machine identifier and repairs corrupt local configuration.
- `AgentRegistrationService` performs registration and exposes persisted credential recovery.
- `AgentRegistrationResponse` represents the successful registration result returned by the registration service.
- `CorruptJson` distinguishes recoverable configuration corruption from other configuration errors.

## Construction

### `RegistrationProcessor::new`

```rust
pub fn new(
    registration_service: AgentRegistrationService,
    config_service: AgentConfigurationService,
) -> Self
```

The constructor stores the two service dependencies by value and returns a cloneable processor. It performs no I/O, validation, registration, or configuration repair.

The dependency-injection design keeps the processor focused on policy. Service construction, endpoint configuration, persistence locations, and authentication details remain outside this component.

## Processing Flow

### `RegistrationProcessor::process`

```rust
pub async fn process(&self) -> Result<()>
```

The method follows this decision sequence:

1. Read the machine identifier.
2. If the configuration contains corrupt JSON, recover it from persisted registration credentials and read the identifier again.
3. If the identifier is non-empty, report an already-registered state and return.
4. Otherwise, repeatedly attempt registration.
5. Return after the first successful registration.
6. On failure, log the error, wait 60 seconds, and retry.

```mermaid
flowchart TD
    Start["Start process"] --> ReadId["Read machine ID"]
    ReadId --> Corrupt{"Configuration is corrupt?"}
    Corrupt -->|"Yes"| ReadCredentials["Read persisted credentials"]
    ReadCredentials --> ReplaceConfig["Replace corrupt configuration"]
    ReplaceConfig --> ReadIdAgain["Read machine ID again"]
    ReadIdAgain --> HasId{"Machine ID is non-empty?"}
    Corrupt -->|"No"| ReadError{"Read succeeded?"}
    ReadError -->|"No"| ReturnError["Return error"]
    ReadError -->|"Yes"| HasId
    HasId -->|"Yes"| AlreadyRegistered["Log already registered and return"]
    HasId -->|"No"| Attempt["Attempt registration"]
    Attempt --> Success{"Registration succeeded?"}
    Success -->|"Yes"| Registered["Log success and return"]
    Success -->|"No"| LogFailure["Log failure"]
    LogFailure --> Wait["Wait 60 seconds"]
    Wait --> Attempt
```

## Registration Attempt

The private `attempt_registration` method isolates the actual registration call:

```rust
async fn attempt_registration(&self) -> Result<AgentRegistrationResponse>
```

It delegates directly to `AgentRegistrationService::register_agent` and adds the context string `Registration service returned an error` to failures. This context preserves the original error while making failures easier to identify in logs and higher-level diagnostics.

```mermaid
sequenceDiagram
    participant Runtime as OpenFrame Client Runtime
    participant Processor as RegistrationProcessor
    participant Config as AgentConfigurationService
    participant Registration as AgentRegistrationService
    participant Server as Registration Service

    Runtime->>Processor: process()
    Processor->>Config: get_machine_id()
    Config-->>Processor: machine ID or error
    alt machine ID is non-empty
        Processor-->>Runtime: Ok
    else machine ID is empty
        Processor->>Registration: register_agent()
        Registration->>Server: registration request
        Server-->>Registration: AgentRegistrationResponse or error
        Registration-->>Processor: result
        alt registration succeeds
            Processor-->>Runtime: Ok
        else registration fails
            Processor-->>Processor: wait 60 seconds
            Processor->>Registration: register_agent()
        end
    end
```

## Error Handling

### Recoverable Configuration Corruption

Only errors identified as `CorruptJson` trigger the recovery path. The processor obtains credentials from the registration service and asks the configuration service to replace the corrupt state. If recovery or the second machine identifier read fails, the error leaves `process` immediately.

This behavior prevents the retry loop from masking local persistence problems that cannot be repaired by the available recovery mechanism.

### Non-Corruption Configuration Errors

Any other error from `get_machine_id` is propagated. Examples may include filesystem failures, permission failures, or unavailable configuration state. The processor does not classify or retry these errors.

### Registration Errors

Errors returned by `register_agent` are treated as retryable by this component. They are logged at error level with formatted error context. The processor then sleeps for exactly 60 seconds before trying again.

Because the loop is unbounded, callers should run `process` within an application lifecycle that can cancel the task when shutdown is requested.

## State Model

The processor does not maintain an explicit state enum. Its effective states are derived from configuration and the current registration attempt.

```mermaid
stateDiagram-v2
    [*] --> ReadingIdentity
    ReadingIdentity --> RecoveringConfiguration: Corrupt JSON
    RecoveringConfiguration --> ReadingIdentity: Configuration replaced
    ReadingIdentity --> Registered: Non-empty machine ID
    ReadingIdentity --> AttemptingRegistration: Empty machine ID
    AttemptingRegistration --> Registered: Registration succeeds
    AttemptingRegistration --> WaitingToRetry: Registration fails
    WaitingToRetry --> AttemptingRegistration: 60-second delay expires
    Registered --> [*]
```

## Dependencies and Data Boundaries

| Dependency | Used by | Role in Registration Processor |
| --- | --- | --- |
| `AgentRegistrationService` | `new`, `process`, `attempt_registration` | Registers the agent and reads persisted credentials for recovery |
| `AgentConfigurationService` | `new`, `process` | Reads the machine ID and replaces corrupt configuration |
| `AgentRegistrationResponse` | `attempt_registration` | Return type for one registration attempt |
| `CorruptJson` | `process` | Identifies configuration corruption that can be repaired |
| Tokio timer | `process` | Enforces the 60-second retry delay |
| `anyhow` | `process`, `attempt_registration` | Propagates errors and adds operation context |
| `tracing` | `process` | Emits informational and error logs |

The processor does not directly access a database, HTTP client, NATS connection, filesystem path, or authentication token. Those concerns are encapsulated by its service dependencies.

## Operational Behavior

### Already Registered

When a machine identifier is present, startup registration is idempotent from the processor's perspective. The processor emits an informational log containing the identifier and completes without making a new registration request.

### First Registration

When the machine identifier is empty, the processor remains active until registration succeeds. This supports deployments where the registration service or network may become available after the client starts.

### Temporary Registration Outage

A failed attempt produces an error log and a 60-second delay. The next attempt starts automatically, with no attempt counter or exponential backoff in this component.

### Persistent Configuration Corruption

If credential recovery cannot repair the configuration, `process` returns the error rather than repeatedly attempting registration. This makes unrecoverable local state visible to the surrounding client lifecycle.

### Shutdown Considerations

The retry delay is implemented with Tokio's asynchronous `sleep`, so it does not block an operating-system thread. The surrounding runtime should cancel the task during shutdown if registration is still retrying.

## Observability

The processor emits the following log events:

| Situation | Level | Message pattern |
| --- | --- | --- |
| Machine identity exists | Info | `Already registered (machine_id: ...)` |
| Registration begins | Info | `Starting registration` |
| Registration succeeds | Info | `Registration succeeded` |
| Registration fails | Error | `Registration failed: ... Retrying in 60s` |

The error context added by `attempt_registration` is `Registration service returned an error`. This context should appear in formatted error chains when the underlying registration service fails.

## Concurrency and Reuse

`RegistrationProcessor` derives `Clone`, and `process` takes `&self`, allowing the same value to be shared according to the ownership and synchronization guarantees of its service dependencies. The component itself contains no mutable fields, counters, or cached registration state.

The implementation does not provide an internal guard against multiple concurrent calls to `process`. Application code should ensure that only one registration processor is responsible for a given client identity at a time, unless the delegated services explicitly provide duplicate-registration protection.

## Implementation Notes for Maintainers

- Preserve the distinction between `CorruptJson` and other configuration errors. It defines the recovery boundary.
- Keep the non-empty machine ID fast path before entering the retry loop.
- Preserve the error context around `register_agent` so logs retain operation-level meaning.
- Treat changes to the retry interval as an operational behavior change. The current fixed delay is 60 seconds.
- If introducing cancellation, backoff, or a retry limit, document the new lifecycle semantics because callers currently rely on eventual retry behavior.
- Registration protocol details should remain in `AgentRegistrationService`, not in this orchestration component.

## Summary

Registration Processor provides a resilient startup gate for agent identity. It first validates locally persisted registration state, repairs a narrowly defined corrupt-JSON condition, skips redundant registration when a machine ID is present, and retries registration every 60 seconds when the machine is not yet registered. Its small surface area and injected services keep registration policy separate from persistence, authentication, transport, and server-side behavior.
