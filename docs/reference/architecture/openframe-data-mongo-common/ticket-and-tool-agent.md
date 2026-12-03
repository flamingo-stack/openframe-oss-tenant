# Ticket And Tool Agent

## Overview

The Ticket And Tool Agent module is a shared data-vocabulary area of `openframe-data-mongo-common`. It defines the ticket-owner, ticket-activity, requester-matching, tool-agent installation, local-file, session, and asset-source values used by the OpenFrame platform.

The module is intentionally small and declarative. It does not contain controllers, persistence repositories, schedulers, network clients, or agent execution logic. Instead, it supplies stable Java enums and value objects that can be embedded in MongoDB documents, exchanged between service layers, and interpreted by ticketing and tool-agent workflows.

The implementation is provided by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-common`, consumed by this repository at version `7.0.11`.

## Purpose And Scope

Ticket And Tool Agent provides two related vocabularies:

- **Ticket vocabulary** identifies an email owner, tracks the activity state of a ticket, and records how a requester was matched to a directory account.
- **Tool-agent vocabulary** represents installation-task progress, local filenames by operating system, the kind of session used by a tool agent, and where an agent asset was obtained.

These types are domain contracts rather than workflow implementations. Services that create or update tickets and tool-agent records use the values to make state explicit and serializable.

## Architecture Overview

The module sits below application and service modules. Its types are supplied by the shared Mongo document model and can be consumed by API, repository, agent, ticket, and test layers.

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] --> Vocabulary["Ticket And Tool Agent"]
    Vocabulary --> TicketTypes["Ticket Domain Types"]
    Vocabulary --> AgentTypes["Tool-Agent Domain Types"]
    TicketTypes --> TicketDocs["Ticket Documents And Services"]
    AgentTypes --> AgentDocs["Tool-Agent Documents And Services"]
    TicketDocs --> ApiLayer["API And Integration Layers"]
    AgentDocs --> ClientLayer["OpenFrame Client And Agent Workflows"]
    Vocabulary --> Mongo["MongoDB Document Serialization"]
```

The module is a contract boundary, not an independently deployed service. Its runtime behavior comes from the consumers that interpret the values and from the persistence and API layers that serialize them.

## Component Inventory

| Component | Kind | Responsibility |
| --- | --- | --- |
| `EmailTicketOwner` | Java class | Stores an email-based ticket owner and assigns the `EMAIL` owner type. |
| `TicketActivityState` | Java enum | Describes whether ticket work is active, waiting on an external party, or idle. |
| `TicketRequesterMatch` | Java enum | Records how an email sender was associated with a directory account. |
| `IntegratedToolInstallationTaskStatus` | Java enum | Tracks processing, completion, and failure of an integrated-tool installation task. |
| `LocalFilenameConfiguration` | Java data class | Maps an operating-system identifier to a local filename. |
| `SessionType` | Java enum | Identifies whether a tool-agent session is a service, console, or user session. |
| `ToolAgentAssetSource` | Java enum | Identifies whether an agent asset came from the Tool API or GitHub. |

## Ticket Domain Types

### Email Ticket Owner

`EmailTicketOwner` is a Mongo document value type in the `com.openframe.data.document.ticket` package. It extends the shared `TicketOwner` base type and adds an email `address`.

Its public constructor enforces two invariants:

1. The address must contain non-whitespace text.
2. The inherited owner type is set to `TicketOwnerType.EMAIL`.

The protected no-argument constructor supports persistence frameworks. Lombok supplies getters, string conversion, and equality behavior consistent with the base type.

The class comment identifies the serialized class name as stored data in `owner._class`. Consequently, renaming or moving this class is a data-migration concern rather than a source-only refactor.

Source: [EmailTicketOwner.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/EmailTicketOwner.java)

### Ticket Activity State

`TicketActivityState` expresses the current activity posture of a ticket:

| Value | Meaning |
| --- | --- |
| `AI_WORKING` | Automated or AI-assisted work is currently being performed. |
| `AWAITING_EXTERNAL` | Progress is waiting for an external person, system, or dependency. |
| `IDLE` | No active ticket work is currently represented by the state. |

The enum is deliberately descriptive. It does not start or stop work itself; ticket services and user interfaces decide when to transition between values.

Source: [TicketActivityState.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketActivityState.java)

### Ticket Requester Match

`TicketRequesterMatch` records how the sender of an email ticket was tied to a directory account:

- `EMAIL` means the sender matched the account's primary email address.
- `ALIAS` means the sender matched one of the account's alternate addresses.
- `MANUAL` means a technician selected the account manually.

This value preserves matching provenance. That distinction is useful for auditing, support workflows, and later correction of an automatically selected requester.

Source: [TicketRequesterMatch.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketRequesterMatch.java)

## Tool-Agent Domain Types

### Integrated Tool Installation Task Status

`IntegratedToolInstallationTaskStatus` models the lifecycle of an integrated-tool installation task:

```mermaid
stateDiagram-v2
    [*] --> PROCESSING
    PROCESSING --> PROCESSED
    PROCESSING --> FAILED
    PROCESSED --> [*]
    FAILED --> [*]
```

- `PROCESSING` indicates that installation work has started or is still underway.
- `PROCESSED` indicates successful completion.
- `FAILED` indicates that the task could not complete successfully.

The enum does not prescribe retry behavior. A higher-level task processor or service must decide whether a failed task is retried, reported, or placed into a terminal state.

Source: [IntegratedToolInstallationTaskStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/IntegratedToolInstallationTaskStatus.java)

### Local Filename Configuration

`LocalFilenameConfiguration` is a mutable value object with two fields:

| Field | Role |
| --- | --- |
| `filename` | The local filename or path-related name used by an agent installation or update operation. |
| `os` | The operating-system identifier for which the filename applies. |

Because the type stores an operating-system-specific mapping, consumers can select a platform-appropriate local asset without embedding operating-system branching into document schemas.

Source: [LocalFilenameConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/LocalFilenameConfiguration.java)

### Session Type

`SessionType` identifies the execution context associated with a tool-agent session:

| Value | Interpretation |
| --- | --- |
| `SERVICE` | A background operating-system service session. |
| `CONSOLE` | A console or terminal-oriented session. |
| `USER` | A session associated with an interactive user context. |

This distinction lets consumers reason about permissions, process lifetime, and availability without inferring session semantics from a free-form string.

Source: [SessionType.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/SessionType.java)

### Tool-Agent Asset Source

`ToolAgentAssetSource` identifies the origin of an agent asset:

- `TOOL_API` indicates that the asset was obtained through the tool API.
- `GITHUB` indicates that the asset was obtained from GitHub.

The value supports provenance-aware download, validation, and update logic. It does not itself perform the download.

Source: [ToolAgentAssetSource.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/ToolAgentAssetSource.java)

## Data And Control Flows

### Ticket Ingestion Flow

The ticket types participate in a conceptual ingestion flow in which an inbound email is normalized, matched to a directory account, and assigned an activity state.

```mermaid
flowchart LR
    Email["Inbound Email"] --> Owner["Email Ticket Owner"]
    Owner --> Match["Requester Match"]
    Match --> Ticket["Ticket Document"]
    Ticket --> Activity["Ticket Activity State"]
    Activity --> Workflow["Ticket Workflow"]
```

`EmailTicketOwner` validates the address at construction time. `TicketRequesterMatch` preserves the matching method, while `TicketActivityState` communicates the ticket's current work posture to downstream workflow and presentation layers.

### Tool-Agent Installation Flow

The tool-agent vocabulary supports a platform-aware installation flow:

```mermaid
sequenceDiagram
    participant Task as Installation Task
    participant Status as Task Status
    participant Config as Local Filename Configuration
    participant Source as Asset Source
    participant Session as Session Context
    Task->>Source: Select asset origin
    Task->>Config: Select operating-system filename
    Task->>Session: Determine execution context
    Task->>Status: Mark PROCESSING
    Task->>Status: Mark PROCESSED or FAILED
```

The sequence describes how consumers may combine the values. The module itself only defines the data types and does not orchestrate these steps.

## Serialization And Compatibility

Most components are simple enums or JavaBean-style values, which makes them suitable for document and API serialization. The following compatibility considerations are important:

- Enum names are persisted or transmitted as symbolic values by consuming frameworks. Renaming an enum constant can break existing documents or clients.
- `EmailTicketOwner` participates in Mongo polymorphism through the stored `_class` value. Its package and class name should be treated as persisted schema.
- The `EmailTicketOwner` constructor rejects blank addresses, so deserialization paths using the protected no-argument constructor should still be followed by valid document data.
- `LocalFilenameConfiguration` uses free-form strings for `filename` and `os`; validation and normalization remain responsibilities of the consuming configuration or service layer.
- Adding enum values is generally less disruptive than renaming or removing values, but all consumers should define behavior for unknown or newly introduced values where external data is possible.

## Dependency And Ownership Boundaries

The module is owned by the shared OpenFrame OSS Library data model and consumed by this tenant repository through the pinned `openframe-data-mongo-common` artifact. The repository ecosystem records the dependency at version `7.0.11`.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Artifact["openframe-data-mongo-common 7.0.11"]
    Artifact --> TicketVocabulary["Ticket Vocabulary"]
    Artifact --> ToolVocabulary["Tool-Agent Vocabulary"]
    TicketVocabulary --> MongoDocuments["Mongo Ticket Documents"]
    ToolVocabulary --> AgentDocuments["Mongo Tool-Agent Documents"]
```

This boundary means changes to these classes should be reviewed as shared schema changes. A modification can affect API serialization, Mongo documents, ticket workflows, agent installation workflows, and integration tests even when the source change is limited to an enum or value object.

## Operational Considerations

### State Handling

Consumers should treat `TicketActivityState` and `IntegratedToolInstallationTaskStatus` as explicit state values rather than log messages. State transitions should be made by the owning workflow and persisted atomically with related business changes where consistency is required.

### Provenance And Auditability

`TicketRequesterMatch` and `ToolAgentAssetSource` preserve provenance. They should not be replaced with derived labels in application code because their values explain how a requester or asset was selected.

### Platform Selection

`LocalFilenameConfiguration.os` and `SessionType` support platform-specific behavior. Consumers should normalize operating-system identifiers at their boundary and avoid assuming that a filename mapping exists for every platform.

### Persistence Changes

The stored class identity of `EmailTicketOwner` is part of the Mongo data format. Any package move, class rename, or inheritance change should include a migration strategy and compatibility testing.

## Testing Guidance

Tests for consumers of Ticket And Tool Agent should cover:

- Construction of `EmailTicketOwner` with valid, blank, and whitespace-only addresses.
- Preservation of `TicketOwnerType.EMAIL` for email owners.
- Serialization and deserialization of every ticket and tool-agent enum value.
- Ticket requester matching for primary email, alias, and manual selection.
- Installation task transitions from `PROCESSING` to both successful and failed outcomes.
- Operating-system filename selection using representative `LocalFilenameConfiguration` values.
- Behavior differences between `SERVICE`, `CONSOLE`, and `USER` sessions.
- Asset handling for both `TOOL_API` and `GITHUB` sources.
- Backward compatibility for existing Mongo documents containing the `EmailTicketOwner` class name.

## Summary

Ticket And Tool Agent is the shared vocabulary layer for ticket ownership and tool-agent metadata. Its seven components encode validation, provenance, lifecycle state, platform-specific filenames, session context, and asset origin. The types are small, but they form persisted and exchanged contracts across ticket ingestion, MongoDB documents, API boundaries, and agent installation workflows. Changes should therefore be treated as schema and compatibility changes, not merely local implementation details.
