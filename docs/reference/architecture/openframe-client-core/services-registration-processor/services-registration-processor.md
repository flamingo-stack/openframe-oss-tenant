# Services Registration Processor

The Services Registration Processor coordinates the OpenFrame client’s startup registration decision. It determines whether the local agent already has a machine identity, repairs a corrupted agent configuration when a persisted machine record is available, and repeatedly attempts registration until the agent receives valid credentials.

This module is implemented in the upstream `openframe_agent_lib` artifact used by the OpenFrame client in this repository. The source file is [registration_processor.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/registration_processor.rs).

## Purpose And Scope

The Services Registration Processor owns the control flow around registration, not the registration protocol itself. Its responsibilities are:

- Read the current machine identifier from `AgentConfigurationService`.
- Detect and recover from a corrupt agent configuration file.
- Skip registration when a non-empty machine identifier is already configured.
- Delegate fresh-install or reinstall behavior to `AgentRegistrationService`.
- Retry failed registration attempts every 60 seconds.
- Return successfully only after registration has completed or when registration was not required.

The processor does not construct registration payloads, call the remote API directly, or persist registration credentials itself. Those operations are delegated to the services injected into `RegistrationProcessor`.

## Module Context

The module is part of the `openframe-client-core` client library supplied by OpenFrame OSS Library. In this repository, that library is consumed as the `openframe_agent_lib` Cargo artifact at version `v0.0.5`. The processor therefore runs inside the client process rather than as an independent tenant service.

At runtime, the processor sits between client startup orchestration and two service abstractions:

- `AgentConfigurationService` provides the current local registration state and repairs configuration state when needed.
- `AgentRegistrationService` performs the actual agent registration or reinstallation flow and saves the resulting credentials.

```mermaid
flowchart LR
    Startup["OpenFrame Client Startup"] --> Processor["Services Registration Processor"]
    Processor --> Config["Agent Configuration Service"]
    Processor --> Registration["Agent Registration Service"]
    Registration --> Client["Registration Client"]
    Registration --> Device["Device Data Fetcher"]
    Config --> ConfigFile["Secured Agent Configuration"]
    Registration --> Credentials["Persisted Machine Credentials"]
```

## Architecture Overview

`RegistrationProcessor` is a small cloneable coordinator with two dependencies:

| Component | Role | Relevant Operations |
| --- | --- | --- |
| `RegistrationProcessor` | Decides whether registration is needed and manages retries | `new`, `process` |
| `AgentConfigurationService` | Reads and updates the secured agent configuration | `get_machine_id`, `replace_corrupt` |
| `AgentRegistrationService` | Performs fresh registration or reinstall registration | `register_agent` |
| `AgentRegistrationService::read_persisted_credentials` | Reads a machine record that can restore identity after configuration corruption | Used during recovery |
| `CorruptJson` | Identifies a configuration parse failure that is safe to handle specially | Matched by `process` |

The processor receives already constructed service instances. This keeps file locations, registration clients, device data collection, and persistence policies outside the orchestration layer.

## Public API

### `RegistrationProcessor::new`

Constructs a processor from an `AgentRegistrationService` and an `AgentConfigurationService`.

```rust
pub fn new(
    registration_service: AgentRegistrationService,
    config_service: AgentConfigurationService,
) -> Self
```

The returned processor owns clones of both service handles and can be shared wherever the client startup lifecycle requires it.

### `RegistrationProcessor::process`

Runs the complete registration decision and retry workflow.

```rust
pub async fn process(&self) -> anyhow::Result<()>
```

The method is asynchronous because recovery may write configuration asynchronously, registration performs asynchronous network work, and retry waits use Tokio timers.

## Processing Flow

The normal path begins by reading `machine_id`. A non-empty value means the agent is already registered and the method returns immediately. An empty value starts the registration loop.

```mermaid
flowchart TD
    Start["Start Processing"] --> ReadId["Read Machine ID"]
    ReadId --> Corrupt{"Configuration Is Corrupt?"}
    Corrupt -->|"No"| HasId{"Machine ID Is Non-Empty?"}
    Corrupt -->|"Yes"| ReadSaved["Read Persisted Machine Credentials"]
    ReadSaved --> Repair["Replace Corrupt Configuration"]
    Repair --> ReadRecovered["Read Recovered Machine ID"]
    ReadRecovered --> HasId
    HasId -->|"Yes"| Already["Log Already Registered"]
    Already --> Finish["Return Success"]
    HasId -->|"No"| Attempt["Attempt Registration"]
    Attempt --> Registered{"Registration Succeeded?"}
    Registered -->|"Yes"| Success["Log Registration Succeeded"]
    Success --> Finish
    Registered -->|"No"| Wait["Log Error And Wait 60 Seconds"]
    Wait --> Attempt
```

## Configuration Recovery

A configuration read can fail with `CorruptJson`. The processor treats this error differently from other configuration failures:

1. It reads persisted machine credentials through `AgentRegistrationService::read_persisted_credentials`.
2. It asks `AgentConfigurationService::replace_corrupt` to quarantine the corrupt configuration and rebuild it when a saved machine record exists.
3. It reads the machine identifier again from the repaired configuration.

`replace_corrupt` rebuilds the essential configuration fields from the persisted record. In particular, it restores the machine identifier and client secret and derives the client identifier using the `agent_` prefix. The configuration service also protects the read-modify-write operation with its internal write lock.

If no persisted machine record exists, the configuration service writes a default configuration and reports that a new registration is required. The processor then continues with the normal registration path.

Other configuration errors are not treated as recoverable corruption. They are propagated from `process`, allowing the surrounding client lifecycle to decide how to handle an unavailable or inaccessible configuration store.

```mermaid
sequenceDiagram
    participant P as Processor
    participant C as Config Service
    participant R as Registration Service
    participant F as Secured Files
    P->>C: get_machine_id()
    C-->>P: CorruptJson
    P->>R: read_persisted_credentials()
    R->>F: Read persisted machine record
    F-->>R: Optional machine credentials
    R-->>P: Saved credentials
    P->>C: replace_corrupt(saved)
    C->>F: Quarantine corrupt configuration
    C->>F: Write repaired configuration
    C-->>P: Repair result
    P->>C: get_machine_id()
    C-->>P: Recovered machine ID
```

## Registration Delegation

The private `attempt_registration` method delegates to `AgentRegistrationService::register_agent` and adds the context `Registration service returned an error` to failures.

`register_agent` then owns the protocol-specific behavior:

- It reads the initial registration key.
- It rejects an empty initial key because the key is cleared after the device receives a log key.
- It loads persisted credentials to distinguish reinstall from fresh installation.
- It resolves the user identifier when available.
- It performs the appropriate reinstall or fresh-install flow.
- It persists machine information and saves registration data to the agent configuration.
- It returns an `AgentRegistrationResponse` after successful persistence.

This separation means the processor only needs to interpret success or failure. It does not need to know whether the attempt was a fresh registration or a reinstall.

```mermaid
flowchart TD
    Processor["Registration Processor"] --> Attempt["attempt_registration"]
    Attempt --> Register["Agent Registration Service"]
    Register --> InitialKey["Initial Configuration Service"]
    Register --> Saved["Persisted Credentials"]
    Register --> Fresh["Fresh Install Flow"]
    Register --> Reinstall["Reinstall Flow"]
    Fresh --> Save["Save Machine And Client Credentials"]
    Reinstall --> Save
    Save --> Response["Agent Registration Response"]
    Response --> Processor
```

## Retry Behavior

Registration failures are deliberately retried indefinitely:

- The error is logged with structured error context.
- The processor logs that it will retry in 60 seconds.
- Tokio sleeps for `Duration::from_secs(60)`.
- The registration attempt starts again.

There is no maximum retry count, exponential backoff, cancellation token, or alternate terminal failure state in this module. Consequently, the caller should run `process` in a lifecycle context where an indefinitely pending registration task is acceptable and where task cancellation can be applied during client shutdown.

A successful registration exits the loop and returns `Ok(())`. A previously registered agent also returns `Ok(())` without contacting the registration service.

## State And Persistence

The processor uses two related forms of local state:

| State | Source | Use |
| --- | --- | --- |
| Current agent configuration | Secured `agent_config.json` managed by `AgentConfigurationService` | Fast check for an existing machine identifier and storage for active client credentials |
| Persisted machine information | Machine information persistence managed by the registration service | Recovery source when the current configuration is corrupt and reinstall continuity is possible |

The current configuration is authoritative when it can be read. Persisted machine information is a recovery input only. The processor does not independently merge or reconcile the two stores.

## Error Handling And Observability

The module uses `anyhow::Result` for operation-level failures and `tracing` for lifecycle visibility.

Notable log events include:

- `Already registered (machine_id: ...)` when registration is skipped.
- `Starting registration` before the retry loop begins.
- `Registration succeeded` after a successful attempt.
- `Registration failed: ... Retrying in 60s` after a failed attempt.

The processor adds context to registration errors but intentionally absorbs those errors inside the retry loop. Only failures encountered before the loop, such as unrecoverable configuration errors or inability to read persisted credentials, are returned immediately.

## Operational Considerations

### Startup With Existing Credentials

When the machine identifier is present and non-empty, startup does not perform network registration. This avoids duplicate registration and preserves the existing agent identity.

### Startup With Missing Credentials

An empty machine identifier enters the registration loop. The loop remains active until the registration service succeeds, so transient backend, network, or dependency outages do not permanently prevent the client from registering.

### Corrupt Configuration

A corrupt configuration is recoverable when a persisted machine record exists. The original configuration is copied to a quarantine path by `AgentConfigurationService` when possible, and the configuration is rebuilt before the machine identifier is checked again.

If the corrupt configuration cannot be rebuilt from a saved record, the default configuration leaves the machine unregistered. The next registration attempt requires the initial installation credentials to still be available.

### Shutdown And Cancellation

Because the retry loop has no internal cancellation condition, shutdown behavior depends on the task owner. The owner should cancel or drop the task during client shutdown rather than waiting for the 60-second timer to complete.

## Testing Guidance

Tests around this module should cover the observable decisions rather than implementation details:

1. A non-empty machine identifier returns successfully without invoking registration.
2. An empty machine identifier invokes registration and returns after success.
3. A failed registration is retried after the configured delay.
4. A corrupt configuration with saved credentials is repaired and then evaluated again.
5. A non-corruption configuration error is returned immediately.
6. A registration service error includes the `Registration service returned an error` context.
7. A successful registration exits the retry loop and does not issue another attempt.

The retry delay should be made controllable by the test harness if the surrounding code provides a clock or sleep abstraction. The implementation shown here uses Tokio’s concrete 60-second sleep directly.

## Source And Version Context

- Implementation: [`registration_processor.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/registration_processor.rs)
- Runtime library: `openframe_agent_lib` from OpenFrame OSS Library
- Consumed version recorded for this repository: `v0.0.5`
- Local module name: `services-registration-processor`
