# Ticket Toolagent

The Ticket Toolagent module defines the persisted vocabulary used to represent ticket ownership, ticket activity, requester matching, tool-agent installation tasks, local executable naming, session context, downloadable asset sources, and operating-system update severity. The module is part of `openframe-data-mongo-common` in the OpenFrame OSS Library and is consumed by OpenFrame OSS Tenant at version `7.0.11`.

This module is a data-model boundary rather than an independently deployable service. Its classes and enums are used by higher-level ticket, tool-agent, RMM, repository, API, and persistence components to exchange stable values and serialize MongoDB documents.

## Module Scope

The module contains eight core components:

- Three ticket-domain types: `EmailTicketOwner`, `TicketActivityState`, and `TicketRequesterMatch`.
- Four tool-agent and installation types: `IntegratedToolInstallationTaskStatus`, `LocalFilenameConfiguration`, `SessionType`, and `ToolAgentAssetSource`.
- One RMM operating-system-update type: `OsUpdateIncidentSeverity`.

The source types are supplied by the OpenFrame OSS Library. Their source files are maintained outside this repository, so the links below point to the library source at the referenced revision.

## Architecture Overview

Ticket Toolagent sits inside the shared MongoDB document-model layer. Applications and services consume its values through the library artifact instead of implementing separate representations for the same concepts.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"Maven dependency 7.0.11"| Library["OpenFrame OSS Library"]
    Library -->|"openframe-data-mongo-common"| Module["Ticket Toolagent"]
    Module --> Ticket["Ticket document model"]
    Module --> Agent["Tool-agent document model"]
    Module --> Rmm["RMM update model"]
    Ticket --> Persistence["MongoDB persistence and services"]
    Agent --> Persistence
    Rmm --> Persistence
```

The module does not define controllers, repositories, message publishers, schedulers, or network endpoints. Those responsibilities belong to consumers elsewhere in the platform. The module supplies the typed values and small value objects that those consumers persist or transport.

## Component Inventory

| Component | Kind | Domain | Primary Responsibility |
|---|---|---|---|
| `EmailTicketOwner` | Class | Tickets | Represents an email-based ticket owner and validates its address. |
| `TicketActivityState` | Enum | Tickets | Describes whether ticket work is being performed, waiting externally, or idle. |
| `TicketRequesterMatch` | Enum | Tickets | Records how an email sender was matched to a directory account. |
| `IntegratedToolInstallationTaskStatus` | Enum | Tool agents | Tracks the lifecycle of an integrated tool installation task. |
| `LocalFilenameConfiguration` | Data class | Tool agents | Associates a local filename with an operating system. |
| `SessionType` | Enum | Tool agents | Classifies the session under which an agent operates. |
| `ToolAgentAssetSource` | Enum | Tool agents | Identifies whether an agent asset comes from the Tool API or GitHub. |
| `OsUpdateIncidentSeverity` | Enum | RMM and OS updates | Classifies the severity of an operating-system update incident. |

## Ticket Domain

### Email Ticket Owner

`EmailTicketOwner` extends the ticket owner model and represents an owner identified by an email address. Its constructor:

1. Requires the address to contain non-whitespace text.
2. Sets the inherited owner type to `EMAIL`.
3. Stores the validated address.

The class is configured with Lombok-generated accessors, string conversion, equality, and a protected no-argument constructor for persistence frameworks. The source explicitly warns that the Java class name is stored in MongoDB as `owner._class`; renaming or moving the class therefore requires a data migration.

Source: [EmailTicketOwner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/EmailTicketOwner.java)

```mermaid
flowchart TD
    Input["Email address"] --> Validate{"Has text?"}
    Validate -->|"No"| Reject["Reject construction"]
    Validate -->|"Yes"| Create["Create EmailTicketOwner"]
    Create --> Type["Set owner type to EMAIL"]
    Create --> Store["Store address"]
```

### Ticket Activity State

`TicketActivityState` provides the activity vocabulary for ticket processing:

- `AI_WORKING`: an AI-driven workflow is actively working on the ticket.
- `AWAITING_EXTERNAL`: progress is waiting for an external person, system, or event.
- `IDLE`: no active ticket work is represented.

The enum records state; it does not implement transitions or enforce which actor may change a state.

Source: [TicketActivityState.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketActivityState.java)

### Ticket Requester Match

`TicketRequesterMatch` records how the sender of an email ticket was associated with a directory account:

- `EMAIL`: matched through the account's primary email address.
- `ALIAS`: matched through one of the account's additional email addresses.
- `MANUAL`: selected by a technician.

This value preserves the provenance of requester resolution. It distinguishes an automatic primary-address match from an alias match and from an operator decision.

Source: [TicketRequesterMatch.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketRequesterMatch.java)

## Tool-Agent Domain

### Integrated Tool Installation Task Status

`IntegratedToolInstallationTaskStatus` models the lifecycle of an installation task for an integrated tool:

- `PROCESSING`: the task has started and is not complete.
- `PROCESSED`: the task completed successfully.
- `FAILED`: the task completed unsuccessfully.

The enum does not contain timestamps, error details, retry counts, or task identifiers. Those details must be carried by the surrounding document or service workflow.

Source: [IntegratedToolInstallationTaskStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/IntegratedToolInstallationTaskStatus.java)

```mermaid
stateDiagram-v2
    [*] --> PROCESSING
    PROCESSING --> PROCESSED
    PROCESSING --> FAILED
    PROCESSED --> [*]
    FAILED --> [*]
```

The source defines the three states but does not enforce transition rules. The state diagram describes the natural workflow implied by the names; consumers remain responsible for enforcing valid transitions and retry behavior.

### Local Filename Configuration

`LocalFilenameConfiguration` is a mutable data object with two fields:

- `filename`: the local executable or asset filename.
- `os`: the operating-system identifier associated with that filename.

Lombok's `@Data` annotation supplies accessors, mutators, equality, string conversion, and required-object behavior. The source does not add validation, normalization, or an operating-system enum, so consumers must define those policies.

Source: [LocalFilenameConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/LocalFilenameConfiguration.java)

### Session Type

`SessionType` classifies the execution context associated with a tool agent:

- `SERVICE`: the agent runs as an operating-system service.
- `CONSOLE`: the agent runs in a console-oriented context.
- `USER`: the agent runs in a user session.

The enum is a classification value only. Platform-specific startup, permissions, and lifecycle behavior are implemented by the consuming client and service modules.

Source: [SessionType.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/SessionType.java)

### Tool-Agent Asset Source

`ToolAgentAssetSource` identifies the origin of an agent asset:

- `TOOL_API`: supplied by the tool API.
- `GITHUB`: supplied from GitHub.

The enum allows downstream installation and update workflows to preserve the source selected for an asset. It does not perform downloading, URL construction, checksum verification, or authentication.

Source: [ToolAgentAssetSource.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/ToolAgentAssetSource.java)

## RMM Operating-System Update Domain

### Operating-System Update Incident Severity

`OsUpdateIncidentSeverity` classifies the impact of an operating-system update incident:

- `LOW`
- `MEDIUM`
- `HIGH`
- `CRITICAL`

The type belongs to the RMM OS-update document package rather than the ticket or tool-agent packages, but it is included in this module grouping because Ticket Toolagent consumes the shared document-model component set. Severity is descriptive; escalation, notification, remediation, and reporting policies are owned by higher-level RMM workflows.

Source: [OsUpdateIncidentSeverity.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/rmm/osupdate/OsUpdateIncidentSeverity.java)

## Cross-Domain Relationships

The components support several independent but related workflows. Ticket ownership and requester matching support identity resolution. Tool-agent values support installation and execution context. OS-update severity supports incident prioritization.

```mermaid
flowchart TD
    TicketEmail["Incoming ticket email"] --> Owner["EmailTicketOwner"]
    TicketEmail --> Match["TicketRequesterMatch"]
    Owner --> TicketRecord["Ticket record"]
    Match --> TicketRecord
    TicketRecord --> Activity["TicketActivityState"]
    Asset["Agent asset"] --> Source["ToolAgentAssetSource"]
    Asset --> Filename["LocalFilenameConfiguration"]
    Install["Installation task"] --> Status["IntegratedToolInstallationTaskStatus"]
    Session["Agent runtime"] --> SessionClass["SessionType"]
    Incident["OS update incident"] --> Severity["OsUpdateIncidentSeverity"]
```

These relationships are conceptual. No direct references between all eight types are shown in the supplied source, and the enums do not themselves invoke one another.

## Data And Persistence Considerations

### MongoDB Type Identity

`EmailTicketOwner` is the only supplied component with an explicit persistence-identity warning. Its class name is stored in the `owner._class` field. A refactor that changes its package or class name can make existing documents difficult to deserialize unless a migration or compatible type mapping is provided.

### Enum Compatibility

The enum values are persisted or transported as symbolic values by consuming components. Adding a value is generally safer than renaming or removing one, but every consumer that switches on the enum must be reviewed. Unknown-value handling should be considered when documents can outlive the version of the service that created them.

### Validation Boundaries

Only `EmailTicketOwner` validates input in the supplied code, using Spring's `Assert.hasText`. The remaining data types accept or expose values without local validation. Validation of filenames, operating-system identifiers, state transitions, asset availability, and severity policy belongs to the surrounding application layer.

## Runtime Flow Examples

### Ticket Intake And Activity Tracking

```mermaid
sequenceDiagram
    participant Intake as Ticket intake
    participant Owner as Ticket owner model
    participant Match as Requester matching
    participant Activity as Activity workflow
    participant Store as MongoDB persistence
    Intake->>Owner: Create email owner
    Owner-->>Intake: Validate address and set EMAIL type
    Intake->>Match: Resolve sender identity
    Match-->>Intake: Record EMAIL, ALIAS, or MANUAL
    Intake->>Activity: Set ticket activity state
    Activity->>Store: Persist ticket document
```

The supplied module defines the values used in this flow, while ticket intake, identity resolution, activity orchestration, and persistence are implemented by other components.

### Tool-Agent Installation

```mermaid
sequenceDiagram
    participant Workflow as Installation workflow
    participant Source as Asset source
    participant File as Local filename configuration
    participant Session as Session classification
    participant Task as Installation task
    Workflow->>Source: Select TOOL_API or GITHUB
    Workflow->>File: Resolve filename for operating system
    Workflow->>Session: Select SERVICE, CONSOLE, or USER
    Workflow->>Task: Mark PROCESSING
    Task-->>Workflow: Mark PROCESSED or FAILED
```

The module provides the state and configuration vocabulary; download, installation, process startup, and failure recovery remain outside the module.

## Dependency And Delivery Context

OpenFrame OSS Tenant consumes the OpenFrame OSS Library's `openframe-data-mongo-common` artifact at version `7.0.11`. The tenant publishes and deploys multiple application services that can use the shared document types, including API, client, external API, management, gateway, and stream services. The supplied component list does not establish which individual service reads each type, so this documentation does not assign ownership beyond the shared model boundary.

The module has no independently listed endpoint or deployment unit. It is delivered transitively as library code within the applications that depend on it.

## Maintenance Guidance

- Preserve the fully qualified class identity of `EmailTicketOwner` unless a MongoDB migration is planned.
- Treat enum renames and removals as data and contract migrations, not simple refactors.
- Add validation at the service boundary when introducing new fields or interpreting existing values.
- Keep platform-specific behavior out of the shared value types.
- When adding an enum value, review persistence readers, API serializers, event consumers, and switch statements in the consuming modules.
- Keep asset-source handling separate from the asset-source classification so download policy remains configurable.

## Source References

All component implementations documented here come from the OpenFrame OSS Library:

- [EmailTicketOwner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/EmailTicketOwner.java)
- [TicketActivityState.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketActivityState.java)
- [TicketRequesterMatch.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketRequesterMatch.java)
- [IntegratedToolInstallationTaskStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/IntegratedToolInstallationTaskStatus.java)
- [LocalFilenameConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/LocalFilenameConfiguration.java)
- [SessionType.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/SessionType.java)
- [ToolAgentAssetSource.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/ToolAgentAssetSource.java)
- [OsUpdateIncidentSeverity.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/rmm/osupdate/OsUpdateIncidentSeverity.java)
