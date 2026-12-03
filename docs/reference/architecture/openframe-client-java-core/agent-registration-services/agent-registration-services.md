# Agent Registration Services

## Purpose

The Agent Registration Services module contains the registration-time services used by the OpenFrame client. It runs in the `openframe-client` service and is supplied by the `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library.

The module prepares a newly registered machine for normal operation by:

- Sending the tenant's current client feature flags to the machine.
- Sending the tenant's current client update configuration to the machine.
- Starting installation of all enabled integrated tool agents.
- Generating machine identifiers and agent secrets.
- Resolving a requested organization to a valid organization or the tenant default.
- Creating and assigning device tags supplied during registration.

Registration is deliberately resilient. Feature-flag and client-update delivery failures are logged without failing registration, while tool installation runs asynchronously so the registration path is not blocked by installation work.

## Ownership and Runtime Context

All eight core components are defined in the OpenFrame OSS Library source tree under `openframe-client-core`, version 7.0.11 as consumed by this repository. The source files are linked below using their upstream source locations:

- [AgentRegistrationClientFeatureFlagsService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationClientFeatureFlagsService.java)
- [AgentRegistrationClientUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationClientUpdateService.java)
- [AgentRegistrationToolInstallationService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationToolInstallationService.java)
- [AgentSecretGenerator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentSecretGenerator.java)
- [MachineIdGenerator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/MachineIdGenerator.java)
- [OrganizationIdResolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/OrganizationIdResolver.java)
- [RegistrationTagAssignmentService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/RegistrationTagAssignmentService.java)

The module is invoked as part of the broader registration processor and uses shared client configuration, delivery, persistence, audit, and tool-installation services. Those surrounding modules are not duplicated here because their implementations are outside the supplied component set.

## Architecture Overview

```mermaid
flowchart LR
    Registration["Agent Registration"] --> Identity["Identity Preparation"]
    Registration --> Configuration["Registration Configuration"]
    Registration --> Tools["Tool Installation"]
    Registration --> Tags["Tag Assignment"]

    Identity --> MachineId["Machine ID Generator"]
    Identity --> Secret["Agent Secret Generator"]
    Identity --> Organization["Organization ID Resolver"]

    Configuration --> Flags["Feature Flags Service"]
    Configuration --> Update["Client Update Service"]
    Flags --> ConfigStore["Client Configuration Service"]
    Update --> ConfigStore
    Flags --> Delivery["Delivery Router"]
    Update --> Delivery

    Tools --> ToolCatalog["Enabled Tool Agents"]
    Tools --> Installer["Tool Installation Service"]
    Tools --> Audit["Audit Context and Recorder"]

    Tags --> TagStore["Tag and Assignment Repositories"]
    Tags --> Audit
```

## Component Responsibilities

### Registration Configuration

#### Agent Registration Client Feature Flags Service

`AgentRegistrationClientFeatureFlagsService` exposes `process(String machineId)`. It first checks whether `CLIENT_FEATURE_FLAGS` delivery is enabled. When enabled, it reads the current `OpenFrameClientConfiguration`, treats a missing feature-flag map as empty, creates a machine-specific `ClientFeatureFlagsDeliverySeed`, and dispatches it through `DeliveryRouter`.

A delivery failure is caught and logged with the machine identifier. This prevents an optional configuration delivery from making the registration itself fail. The delivery seed represents the current state at registration time, so a machine that did not exist when an earlier rollout ran can still receive the current flags.

#### Agent Registration Client Update Service

`AgentRegistrationClientUpdateService` follows the same resilience pattern for client updates. It checks the `CLIENT_UPDATE` delivery switch, loads the current client configuration, creates a `ClientUpdateDeliverySeed` for the machine, and dispatches it through `DeliveryRouter`.

The service catches runtime failures and logs them instead of propagating them into registration. The current configuration is sent to the registering machine regardless of whether a previous rollout occurred before that machine existed.

```mermaid
sequenceDiagram
    participant Processor as "Registration Processor"
    participant Flags as "Feature Flags Service"
    participant Update as "Client Update Service"
    participant Config as "Client Configuration Service"
    participant Router as "Delivery Router"

    Processor->>Flags: process(machineId)
    Flags->>Config: get current configuration
    Config-->>Flags: feature flags
    Flags->>Router: dispatch feature flag seed
    Router-->>Flags: delivery accepted or failure logged
    Processor->>Update: process(machineId)
    Update->>Config: get current configuration
    Config-->>Update: client update configuration
    Update->>Router: dispatch client update seed
    Router-->>Update: delivery accepted or failure logged
```

### Tool Installation

#### Agent Registration Tool Installation Service

`AgentRegistrationToolInstallationService` exposes an asynchronous `process(String machineId, AuditContext registration)` method. It runs on the `AsyncConfig.TOOL_INSTALL_EXECUTOR` executor, obtains all enabled `IntegratedToolAgent` records, and invokes `ToolInstallationService.process` once for each agent.

The supplied registration audit context is restored through `AuditRecorder.runInContext`, ensuring that installation work retains the registration's audit context even though it executes outside the caller's thread. Because the method is asynchronous, registration can complete without waiting for every tool installation to finish.

```mermaid
flowchart TD
    Start["Registration completes initial setup"] --> Async["Submit tool installation task"]
    Async --> Catalog["Load enabled integrated tool agents"]
    Catalog --> Each["Process each enabled tool agent"]
    Each --> Install["Tool Installation Service"]
    Each --> AuditContext["Run with registration audit context"]
    Install --> Result["Tool installation result"]
```

### Identity and Tenant Resolution

#### Agent Secret Generator

`AgentSecretGenerator` creates a 32-byte secret using `SecureRandom`. It encodes the bytes with an unpadded URL-safe Base64 encoder and returns the resulting string. The use of a cryptographically strong random source makes this component suitable for generating a non-deterministic agent secret.

#### Machine ID Generator

`MachineIdGenerator` returns a random UUID string for a machine identifier. The implementation currently generates an independent UUID and contains a TODO to add an organization prefix in the future. Consumers should therefore treat the identifier as an opaque value and should not rely on an organization-prefixed format today.

#### Organization ID Resolver

`OrganizationIdResolver` resolves an optional requested organization ID using `OrganizationService`:

1. If the request has text and the organization exists, return the requested ID.
2. If text was supplied but the organization does not exist, log a warning.
3. Resolve the tenant's default organization.
4. Throw an `IllegalStateException` if no default organization exists.

This provides a safe fallback for registration requests while still surfacing a missing tenant bootstrap condition as a hard configuration error.

```mermaid
flowchart TD
    Request["Requested organization ID"] --> Present{{"Has text?"}}
    Present -->|"No"| Default["Resolve default organization"]
    Present -->|"Yes"| Exists["Look up requested organization"]
    Exists --> Valid{{"Organization exists?"}}
    Valid -->|"Yes"| ReturnRequested["Return requested ID"]
    Valid -->|"No"| Warn["Log fallback warning"]
    Warn --> Default
    Default --> Found{{"Default exists?"}}
    Found -->|"Yes"| ReturnDefault["Return default ID"]
    Found -->|"No"| Fail["Throw configuration error"]
```

### Tag Assignment

#### Registration Tag Assignment Service

`RegistrationTagAssignmentService` creates or updates tenant-wide device tags and assigns them to the newly registered machine. It uses `TagRepository` and `TagAssignmentRepository` directly because the client core does not depend on the API library's tag service.

For an empty or null tag list, `assignTags` returns an empty list. Otherwise, each tag is handled independently:

1. Validate the tag key and values with `TagValidation`.
2. Find an existing tag by key and `DEVICE` entity type.
3. If no tag exists, create and save a device tag.
4. If the tag exists and new values are provided, merge and deduplicate those values, then save the updated tag.
5. Create a `TagAssignment` for the machine with entity type `DEVICE`.
6. Record successful tag creation or value updates through `AuditRecorder`.
7. Return the keys that were successfully assigned.

Invalid input and duplicate-key failures are logged as warnings and omitted from the returned list. Unexpected failures are logged as errors, but processing continues with the next requested tag. Assignment persistence may trigger the broader device-data publication pipeline described by the component's class documentation.

```mermaid
flowchart TD
    Input["Registration tag inputs"] --> Empty{{"Any tags?"}}
    Empty -->|"No"| EmptyResult["Return empty list"]
    Empty -->|"Yes"| Validate["Validate key and values"]
    Validate --> Find["Find DEVICE tag by key"]
    Find --> Existing{{"Tag exists?"}}
    Existing -->|"No"| Create["Create and save tag"]
    Existing -->|"Yes"| Merge["Merge new values and save if changed"]
    Create --> Assign["Save DEVICE tag assignment"]
    Merge --> Assign
    Assign --> Audit["Record relevant audit event"]
    Audit --> Added["Add key to assigned results"]
    Validate -->|"Invalid or duplicate"| Skip["Warn and skip tag"]
    Assign -->|"Unexpected failure"| Error["Log error and continue"]
```

## Registration Flow

The module's services are intended to be coordinated by the registration processor rather than called as a single internal pipeline. A typical registration sequence is:

1. Generate or load the machine identity and agent secret.
2. Resolve the organization associated with the registration.
3. Persist the registering agent and its initial state through the surrounding client services.
4. Dispatch current feature flags and client update configuration when the corresponding delivery types are enabled.
5. Assign requested device tags.
6. Start asynchronous installation of enabled integrated tool agents.

The exact ordering and transaction boundaries are owned by the registration processor and the surrounding service layer. The components supplied for this module establish the behavior of each registration-time operation, including which failures are recoverable.

## Failure and Consistency Behavior

| Area | Failure behavior | Registration impact |
| --- | --- | --- |
| Feature-flag delivery | Runtime failure is logged | Does not fail registration |
| Client-update delivery | Runtime failure is logged | Does not fail registration |
| Tool installation | Runs asynchronously under the registration audit context | Does not block the caller |
| Requested organization | Missing request falls back to default | Continues when a default exists |
| Missing default organization | Throws `IllegalStateException` | Fails organization resolution |
| Invalid tag input | Warning is logged and tag is skipped | Other tags continue |
| Duplicate tag save | Warning is logged and tag is skipped | Other tags continue |
| Unexpected tag failure | Error is logged and tag is skipped | Other tags continue |
| Secret generation | Uses local `SecureRandom` | Produces a new secret value |

## Configuration and Integration Points

- `DeliveryProperties` controls whether client feature-flag and client-update deliveries are enabled.
- `OpenFrameClientConfigurationService` supplies the current tenant-level client configuration.
- `DeliveryRouter` dispatches machine-specific delivery seeds.
- `IntegratedToolAgentService` supplies enabled tool agents.
- `ToolInstallationService` performs per-machine tool installation.
- `AuditRecorder` preserves registration context and records tag-related audit events.
- `OrganizationService` validates requested organizations and resolves the default organization.
- `TagRepository` and `TagAssignmentRepository` persist tag definitions and device associations.
- `AsyncConfig.TOOL_INSTALL_EXECUTOR` determines the executor used for asynchronous tool installation.

## Operational Notes

- Client configuration delivery is state-oriented: the registering machine receives the current state rather than relying on historical rollout timing.
- Delivery failures should be monitored through the service logs because they are intentionally isolated from registration success.
- Tool installation is eventual. A successful registration does not imply that every enabled tool agent has already been installed.
- The default organization must exist before registrations that do not resolve to an existing requested organization can succeed.
- Tag assignment is partially successful by design. Callers should use the returned assigned-key list rather than assuming every requested tag was persisted.
- Agent secrets are URL-safe unpadded Base64 values generated from 32 random bytes.

## Source and Version

This documentation describes the supplied components from `com.openframe.oss:openframe-client-core` version 7.0.11, consumed by the `openframe-client` service in OpenFrame OSS Tenant. The implementation source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).
