# Agent Registration Services

## Purpose

The Agent Registration Services module contains the registration-time operations that prepare a newly registered OpenFrame client for normal operation. It is implemented in the OpenFrame OSS Library's `openframe-client-core` artifact and runs inside this repository's `openframe-client` service.

The module performs five related responsibilities:

- Sends the tenant's current client feature flags to the registering machine.
- Sends the tenant's current client update configuration to the registering machine.
- Starts installation of all enabled integrated tool agents.
- Generates cryptographically strong agent secrets and unique machine identifiers.
- Resolves the organization for registration and creates or assigns device tags.

The registration path is deliberately tolerant of post-registration work. Feature-flag and client-update delivery failures are logged without failing registration, while tool installation is explicitly asynchronous. This keeps a machine's initial enrollment independent from optional rollout and tooling work.

## Runtime Context

The module is supplied by `com.openframe.oss:openframe-client-core`, pinned by this repository to version `7.0.11`. The documented source files are maintained in the OpenFrame OSS Library:

- [AgentRegistrationClientFeatureFlagsService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationClientFeatureFlagsService.java)
- [AgentRegistrationClientUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationClientUpdateService.java)
- [AgentRegistrationToolInstallationService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationToolInstallationService.java)
- [AgentSecretGenerator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentSecretGenerator.java)
- [MachineIdGenerator](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/MachineIdGenerator.java)
- [OrganizationIdResolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/OrganizationIdResolver.java)
- [RegistrationTagAssignmentService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/RegistrationTagAssignmentService.java)

## Architecture Overview

The services use Spring dependency injection. Registration-related collaborators provide tenant configuration, delivery routing, integrated-tool definitions, persistence, and audit recording.

```mermaid
flowchart LR
    Registration["Agent Registration"] --> Identity["Identity and Organization"]
    Registration --> Rollouts["Registration-Time Rollouts"]
    Registration --> Tools["Integrated Tool Installation"]
    Registration --> Tags["Device Tag Assignment"]

    Identity --> MachineId["MachineIdGenerator"]
    Identity --> Secret["AgentSecretGenerator"]
    Identity --> Organization["OrganizationIdResolver"]

    Rollouts --> Flags["AgentRegistrationClientFeatureFlagsService"]
    Rollouts --> Update["AgentRegistrationClientUpdateService"]
    Flags --> Config["OpenFrameClientConfigurationService"]
    Update --> Config
    Flags --> Router["DeliveryRouter"]
    Update --> Router
    Router --> Delivery["Client Delivery Pipeline"]

    Tools --> ToolService["AgentRegistrationToolInstallationService"]
    ToolService --> ToolDefinitions["IntegratedToolAgentService"]
    ToolService --> Installer["ToolInstallationService"]
    ToolService --> Audit["AuditRecorder"]

    Tags --> TagService["RegistrationTagAssignmentService"]
    TagService --> TagRepository["TagRepository"]
    TagService --> AssignmentRepository["TagAssignmentRepository"]
    TagService --> Audit
```

## Registration Flow

The following flow shows the responsibilities exposed by the module. The caller that coordinates registration is outside the supplied component set, so the diagram models that caller as the registration orchestrator rather than inventing a concrete class.

```mermaid
sequenceDiagram
    participant Orchestrator as "Registration Orchestrator"
    participant Identity as "Identity Services"
    participant Rollouts as "Rollout Services"
    participant Tools as "Tool Installation Service"
    participant Tags as "Tag Assignment Service"
    participant Router as "Delivery Router"

    Orchestrator->>Identity: Generate or resolve registration identity
    Identity-->>Orchestrator: Machine ID, secret, organization ID
    Orchestrator->>Rollouts: Process current client rollouts
    Rollouts->>Router: Dispatch feature flags and client update seeds
    Router-->>Rollouts: Delivery accepted or failure observed
    Orchestrator->>Tools: Start enabled tool installation
    Tools-->>Orchestrator: Return without waiting for installation
    Orchestrator->>Tags: Assign requested device tags
    Tags-->>Orchestrator: Return assigned tag keys
```

## Registration-Time Rollouts

### Client Feature Flags

`AgentRegistrationClientFeatureFlagsService` sends the current tenant feature-flag state to a machine immediately after registration.

The service:

1. Checks `DeliveryProperties` for the `CLIENT_FEATURE_FLAGS` delivery type.
2. Returns immediately when that delivery type is disabled.
3. Reads the current `OpenFrameClientConfiguration` through `OpenFrameClientConfigurationService`.
4. Treats a missing feature-flag map as an empty map.
5. Creates a machine-specific `ClientFeatureFlagsDeliverySeed`.
6. Dispatches the seed through `DeliveryRouter`.
7. Logs any runtime failure and allows registration to continue.

The machine-specific seed ensures that a machine registering after an earlier rollout still receives the current state. The receiving agent can also answer completion immediately when its existing flags already match the delivered state.

### Client Update Configuration

`AgentRegistrationClientUpdateService` follows the same non-blocking failure policy for client updates:

1. Checks whether `DeliveryType.CLIENT_UPDATE` is enabled.
2. Reads the current tenant configuration.
3. Creates a `ClientUpdateDeliverySeed` for the machine.
4. Dispatches it with `DeliveryRouter`.
5. Logs failures without rejecting registration.

The update seed represents the current client version configuration rather than replaying historical rollout events. This allows newly registered machines to converge on the current desired version.

```mermaid
flowchart TD
    Start["Registration rollout processing"] --> FlagGate{"Feature flags enabled?"}
    FlagGate -->|"No"| UpdateGate{"Client update enabled?"}
    FlagGate -->|"Yes"| ReadFlags["Read client configuration"]
    ReadFlags --> BuildFlags["Build machine feature-flag seed"]
    BuildFlags --> DispatchFlags["Dispatch feature-flag seed"]
    DispatchFlags --> UpdateGate
    UpdateGate -->|"No"| RolloutEnd["Rollout processing complete"]
    UpdateGate -->|"Yes"| ReadUpdate["Read client configuration"]
    ReadUpdate --> BuildUpdate["Build machine update seed"]
    BuildUpdate --> DispatchUpdate["Dispatch client-update seed"]
    DispatchUpdate --> RolloutEnd
    ReadFlags -.->|"Runtime failure is logged"| UpdateGate
    ReadUpdate -.->|"Runtime failure is logged"| RolloutEnd
```

## Integrated Tool Installation

`AgentRegistrationToolInstallationService` installs enabled integrated tool agents for the newly registered machine.

Its `process` method is annotated with `@Async(AsyncConfig.TOOL_INSTALL_EXECUTOR)`. The registration caller therefore does not wait for the complete installation set. The asynchronous task:

1. Loads all enabled `IntegratedToolAgent` definitions from `IntegratedToolAgentService`.
2. Reuses the registration `AuditContext` with `AuditRecorder.runInContext`.
3. Invokes `ToolInstallationService.process` once for each enabled tool agent and the machine ID.

Preserving the audit context is important because tool installation is detached from the initiating registration thread. It keeps installation activity attributable to the registration operation while allowing slow or unavailable tools to be handled independently.

The supplied implementation does not define retry, ordering, or per-tool error handling. Those policies, if present, belong to the delegated `ToolInstallationService` or to surrounding infrastructure.

## Identity and Organization Resolution

### Agent Secret Generation

`AgentSecretGenerator` creates a 32-byte secret with `SecureRandom`. It encodes the bytes using unpadded URL-safe Base64. The result is suitable for transport in URL- and token-oriented contexts without introducing padding characters.

The generator creates a new random value for every `generate()` call. Secret persistence, rotation, and association with a machine are outside this component's responsibility.

### Machine ID Generation

`MachineIdGenerator` returns a new UUID string for every `generate()` call. The current implementation does not include an organization prefix; its source contains a TODO noting that an organization prefix may be added later. Callers should therefore treat the generated value as an opaque identifier and should not depend on a prefixed format.

### Organization Resolution

`OrganizationIdResolver` selects the organization associated with a registration request:

1. If the requested organization ID has text and exists, it is returned.
2. If a non-empty requested ID does not exist, a warning is logged.
3. Otherwise, the default organization is loaded and its organization ID is returned.
4. If no default organization exists, an `IllegalStateException` is raised with a message directing operators to tenant registration.

The resolver uses `OrganizationService` for both explicit lookup and default-organization lookup. An explicit but invalid organization does not fail immediately; it falls back to the default organization.

## Device Tag Assignment

`RegistrationTagAssignmentService` applies tags supplied in the registration request to the newly registered device. It works directly with `TagRepository` and `TagAssignmentRepository`, rather than a higher-level tag service, because the client-core artifact does not depend on the API library.

### Assignment Algorithm

For each `AgentRegistrationTagInput`, the service:

1. Validates the tag key with `TagValidation.validateKey`.
2. Validates the values with `TagValidation.validateValues`.
3. Finds a tag by key and `TagEntityType.DEVICE`.
4. Creates the device-scoped tag if it does not exist.
5. Merges newly supplied values into an existing tag's option list, deduplicating values.
6. Creates a `TagAssignment` for the machine with entity type `DEVICE`.
7. Saves the assignment and records the tag key as successfully assigned.

When a tag is created, the service records a successful `TAG_CREATE` audit event. When new values are appended to an existing tag, it records a `TAG_UPDATE` event containing the previous and updated values. The assignment itself is also persisted so downstream device-tag processing can observe it.

```mermaid
flowchart TD
    TagStart["Tag list received"] --> Empty{"Tags empty?"}
    Empty -->|"Yes"| NoAssignments["Return empty assignment list"]
    Empty -->|"No"| Validate["Validate key and values"]
    Validate --> Existing{"Device tag exists?"}
    Existing -->|"No"| Create["Create device tag"]
    Existing -->|"Yes"| Merge{"New values to merge?"}
    Merge -->|"Yes"| Update["Merge values and audit update"]
    Merge -->|"No"| Assign["Create device tag assignment"]
    Create --> AuditCreate["Audit tag creation"]
    AuditCreate --> Assign
    Update --> Assign
    Assign --> Save["Save assignment"]
    Save --> Added["Add key to assigned results"]
    Validate -.->|"Invalid or duplicate"| Skip["Warn and skip this tag"]
    Save -.->|"Unexpected failure"| Log["Log error and continue"]
    Added --> More{"More tags?"}
    Skip --> More
    Log --> More
    More -->|"Yes"| Validate
    More -->|"No"| Complete["Return assigned keys"]
```

### Failure Isolation

The method handles each tag independently:

- `IllegalArgumentException` and `DuplicateKeyException` produce a warning and exclude only the affected tag.
- Other exceptions produce an error log and processing continues with the next tag.
- An empty or null tag collection returns an immutable empty list.

This behavior favors partial success during registration. A malformed or concurrently created tag does not prevent other valid tags from being assigned.

## Dependency Responsibilities

| Collaborator | Used by | Responsibility |
| --- | --- | --- |
| `OpenFrameClientConfigurationService` | Feature flags and client updates | Reads current tenant client configuration. |
| `DeliveryProperties` | Feature flags and client updates | Enables or disables delivery categories. |
| `DeliveryRouter` | Feature flags and client updates | Dispatches machine-specific delivery seeds. |
| `IntegratedToolAgentService` | Tool installation | Lists enabled integrated tool agents. |
| `ToolInstallationService` | Tool installation | Performs installation for a machine and tool definition. |
| `AuditRecorder` | Tool installation and tags | Preserves registration context and records audit events. |
| `OrganizationService` | Organization resolution | Looks up requested and default organizations. |
| `TagRepository` | Tag assignment | Finds, creates, and updates device-scoped tags. |
| `TagAssignmentRepository` | Tag assignment | Persists the relationship between a machine and a tag. |

## Operational Characteristics

- **Spring lifecycle:** The service classes are Spring components, with constructor injection generated by Lombok's `@RequiredArgsConstructor`.
- **Delivery gating:** Feature-flag and update delivery are independently controlled by `DeliveryProperties`.
- **Registration resilience:** Rollout delivery exceptions are logged and suppressed so they do not fail registration.
- **Asynchronous work:** Integrated tool installation uses the configured tool-install executor.
- **Audit continuity:** Tool installation runs under the registration audit context, and tag creation or value changes create explicit audit entries.
- **Tenant scoping:** Feature flags and update configuration come from the tenant configuration; tags are explicitly scoped to the `DEVICE` entity type.
- **Identifier opacity:** Machine IDs and generated secrets should be treated as opaque strings. The machine ID is currently UUID-shaped, while the secret is unpadded URL-safe Base64.

## Boundaries and Extension Points

The module coordinates registration side effects but does not own the complete registration transaction. In particular, the supplied components do not show:

- The registration controller or processor that invokes these services.
- Persistence of the generated machine secret.
- The receiving-side handling of delivery seeds.
- Retry behavior for tool installation.
- The implementation of delivery routing, tag propagation, or audit storage.

Those behaviors should be documented with their owning modules when their source components are available. Changes to the delivery types, registration DTOs, organization fallback rules, or tag entity semantics should be reviewed together with this module because they directly affect registration compatibility.
