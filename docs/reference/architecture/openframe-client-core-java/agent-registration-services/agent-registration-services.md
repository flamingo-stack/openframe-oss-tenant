# Agent Registration Services

## Purpose

The Agent Registration Services module coordinates the work performed when an OpenFrame client registers a machine with its tenant. It is implemented in the OpenFrame OSS Library's `openframe-client-core` artifact and runs inside this repository's `openframe/services/openframe-client` service.

Registration has two responsibilities in this module:

- Establish registration identity and tenant context by generating machine credentials and resolving the target organization.
- Start post-registration work, including delivery of the current client configuration, asynchronous tool installation, and device tag assignment.

The module is deliberately tolerant of optional post-registration failures. Client feature flags and client-update delivery errors are logged without failing registration, while tag failures are isolated to the individual tag being processed.

## Source and Runtime Context

The implementation is supplied by the pinned `com.openframe.oss:openframe-client-core` library. The component source is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration).

The module is a Spring-managed service boundary:

- `@Service` classes coordinate registration side effects.
- `@Component` classes provide small identity and lookup utilities.
- Lombok constructor injection supplies repositories and domain services.
- Spring's asynchronous executor isolates tool installation from the registration request.

## Architecture Overview

```mermaid
flowchart LR
    Registration["Agent Registration"] --> Identity["Identity and Tenant Context"]
    Registration --> Delivery["Registration Deliveries"]
    Registration --> Tools["Tool Installation"]
    Registration --> Tags["Tag Assignment"]

    Identity --> MachineId["Machine ID Generator"]
    Identity --> Secret["Agent Secret Generator"]
    Identity --> Organization["Organization ID Resolver"]

    Delivery --> Flags["Feature Flags Delivery"]
    Delivery --> Update["Client Update Delivery"]
    Flags --> Configuration["Client Configuration Service"]
    Update --> Configuration
    Flags --> Router["Delivery Router"]
    Update --> Router

    Tools --> ToolCatalog["Enabled Tool Agents"]
    Tools --> Installer["Tool Installation Service"]
    Tools --> Audit["Audit Context"]

    Tags --> TagRepository["Tag Repository"]
    Tags --> AssignmentRepository["Tag Assignment Repository"]
    Tags --> Audit
```

## Components

### Agent Registration Client Feature Flags Service

`AgentRegistrationClientFeatureFlagsService` sends the tenant's current client feature flags to a newly registered machine.

The `process(machineId)` operation:

1. Checks whether `DeliveryType.CLIENT_FEATURE_FLAGS` is enabled in `DeliveryProperties`.
2. Reads the current `OpenFrameClientConfiguration` through `OpenFrameClientConfigurationService`.
3. Treats a missing feature-flag map as empty.
4. Creates a machine-scoped `ClientFeatureFlagsDeliverySeed`.
5. Dispatches the seed through `DeliveryRouter`.

Any runtime exception is logged with the machine identifier and suppressed so that feature-flag delivery cannot make registration fail. This makes registration converge on the current state without replaying historical rollouts to a machine that did not exist when they ran.

### Agent Registration Client Update Service

`AgentRegistrationClientUpdateService` applies the same registration-time convergence pattern to the client version.

The `process(machineId)` operation checks `DeliveryType.CLIENT_UPDATE`, loads the current client configuration, creates a `ClientUpdateDeliverySeed` for the machine, and dispatches it through `DeliveryRouter`. Delivery failures are logged and suppressed. A client that already runs the configured version can complete the delivery immediately, while a newly registered client receives the current version regardless of when a rollout began.

### Agent Registration Tool Installation Service

`AgentRegistrationToolInstallationService` installs all currently enabled integrated tool agents for the new machine.

Its `process(machineId, registration)` method is annotated with `@Async(AsyncConfig.TOOL_INSTALL_EXECUTOR)`, so installation does not block the registration request. It:

1. Retrieves enabled `IntegratedToolAgent` definitions from `IntegratedToolAgentService`.
2. Re-enters the supplied `AuditContext` through `AuditRecorder.runInContext`.
3. Passes each tool agent to `ToolInstallationService.process` for machine-specific installation.

The audit context is preserved across the asynchronous boundary, allowing tool installation activity to remain associated with the registration that initiated it.

### Agent Secret Generator

`AgentSecretGenerator` creates a 32-byte secret using `SecureRandom`. It encodes the result with URL-safe Base64 without padding. The output is suitable for transport in URL- and configuration-oriented contexts while retaining cryptographic randomness.

The generator owns one `SecureRandom` instance and exposes a single `generate()` operation. It does not persist the generated value; persistence and association with an agent are responsibilities of the surrounding registration flow.

### Machine ID Generator

`MachineIdGenerator` produces a machine identifier using `UUID.randomUUID()`.

The current identifier is a UUID string. The implementation contains a TODO indicating that an organization prefix may be added in the future, so consumers should treat the identifier as an opaque value rather than depending on a particular textual layout.

### Organization ID Resolver

`OrganizationIdResolver` chooses the organization associated with registration.

Resolution follows this order:

1. If a requested organization identifier has text and exists, return it.
2. If a non-empty requested identifier does not exist, log a warning and continue.
3. Resolve the tenant's default organization through `OrganizationService`.
4. Throw `IllegalStateException` if no default organization exists.

This prevents an invalid requested organization from silently becoming a valid but unintended organization while still allowing registration to use the tenant default when no valid organization was supplied.

### Registration Tag Assignment Service

`RegistrationTagAssignmentService` creates and assigns tenant-wide device tags supplied with registration. It uses tag repositories directly because `openframe-client-core` does not depend on `openframe-api-lib`.

For each requested tag, `assignTags(machineId, tags)`:

1. Returns an empty list when the request contains no tags.
2. Validates the tag key and values with `TagValidation`.
3. Finds an existing tag by key and `TagEntityType.DEVICE`, or creates one.
4. If an existing tag receives new values, merges and deduplicates those values, then records a tag-update audit event.
5. Creates a `TagAssignment` for the machine with entity type `DEVICE`.
6. Records a tag-create audit event when a new tag is persisted.
7. Returns the keys successfully assigned.

Invalid input and duplicate-key errors are logged and skipped for the affected tag. Unexpected failures are also logged, allowing other requested tags to continue processing. Assignment timestamps use one `Instant` captured at the start of the operation, providing a consistent registration-time timestamp for the batch.

The assignment repository's device-tag persistence path may trigger downstream data publication through the repository/domain infrastructure. This module itself is responsible for validation, persistence, and audit recording rather than for directly publishing analytics events.

## Registration Flow

```mermaid
sequenceDiagram
    participant Client as "OpenFrame Client"
    participant Registration as "Registration Flow"
    participant Identity as "Identity Services"
    participant Delivery as "Delivery Services"
    participant Tools as "Tool Installation"
    participant Tags as "Tag Assignment"

    Client->>Registration: Register machine
    Registration->>Identity: Generate machine ID and secret
    Identity-->>Registration: Registration identity
    Registration->>Identity: Resolve organization ID
    Identity-->>Registration: Organization ID
    Registration->>Delivery: Process feature flags and client update
    Delivery-->>Registration: Dispatch accepted or failure logged
    Registration->>Tools: Start asynchronous tool installation
    Tools-->>Registration: Work scheduled with audit context
    Registration->>Tags: Validate and assign requested tags
    Tags-->>Registration: Assigned tag keys
    Registration-->>Client: Registration response
```

## Failure and Consistency Behavior

### Optional Delivery Work

Feature-flag and client-update delivery are best-effort registration side effects. A disabled delivery type returns immediately. A runtime failure is logged with the machine identifier and does not propagate to the registration caller. The next applicable release or configuration delivery can still reach the machine.

### Asynchronous Installation

Tool installation is intentionally decoupled from the registration response. The executor configured by `AsyncConfig.TOOL_INSTALL_EXECUTOR` owns scheduling and execution. The registration audit context is explicitly restored inside the asynchronous task.

### Per-Tag Isolation

Tag processing is independent per input item. Validation failures, duplicate-key conflicts, and unexpected persistence failures do not prevent subsequent tags from being attempted. The returned list is therefore a success list, not a copy of the request.

### Organization Safety

An explicitly requested organization is accepted only when it exists. Otherwise, the resolver falls back to the default organization, and it fails loudly if tenant initialization did not create one.

## Dependencies and Data Boundaries

The module consumes the following domain boundaries from the OpenFrame platform:

| Boundary | Role |
| --- | --- |
| `OpenFrameClientConfigurationService` | Reads current client version and feature flags. |
| `DeliveryProperties` | Enables or disables registration-time delivery types. |
| `DeliveryRouter` | Dispatches machine-scoped delivery seeds. |
| `IntegratedToolAgentService` | Lists enabled integrated tool agents. |
| `ToolInstallationService` | Performs installation work for a machine and tool agent. |
| `OrganizationService` | Validates requested organizations and obtains the default organization. |
| `TagRepository` | Finds and persists tenant-wide device tags. |
| `TagAssignmentRepository` | Persists machine-to-tag associations. |
| `AuditRecorder` | Records tag changes and carries registration context into async work. |

The module's immediate outputs are delivery dispatches, asynchronous installation tasks, organization selection, generated identity values, audit entries, tag records, and device-tag assignments. It does not own the HTTP registration endpoint or the complete registration response model; those are assembled by the surrounding client service and related registration-processing components.

## Configuration and Operational Notes

- Configure delivery enablement for `CLIENT_FEATURE_FLAGS` and `CLIENT_UPDATE` through the application's delivery properties.
- Ensure a default organization exists before accepting registrations that do not specify a valid organization.
- Ensure the tool-install executor is configured with capacity appropriate for the number of integrated agents and expected registration bursts.
- Preserve audit context when invoking asynchronous installation so installation events remain attributable to the originating registration.
- Monitor logs for messages beginning with `Failed to send the client feature flags on registration`, `Failed to send the client update on registration`, and tag-assignment warnings or errors.

## Related Module Boundaries

The broader `openframe-client-core` tree contains adjacent registration processors and agent-ID transformers. They are separate from this module: this module provides reusable registration services and side effects, while processors coordinate registration handling and transformers adapt IDs from external tools. The Java client service also contains authentication, configuration, lifecycle, listener, and delivery components that consume the identity and registration results produced here.

## Source Files

- [AgentRegistrationClientFeatureFlagsService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationClientFeatureFlagsService.java)
- [AgentRegistrationClientUpdateService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationClientUpdateService.java)
- [AgentRegistrationToolInstallationService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentRegistrationToolInstallationService.java)
- [AgentSecretGenerator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/AgentSecretGenerator.java)
- [MachineIdGenerator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/MachineIdGenerator.java)
- [OrganizationIdResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/OrganizationIdResolver.java)
- [RegistrationTagAssignmentService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/agentregistration/RegistrationTagAssignmentService.java)
