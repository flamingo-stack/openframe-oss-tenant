# Models Installed Tool

The Models Installed Tool module defines the persisted and message-ready representation of a tool installed by the OpenFrame client. It is implemented in the OpenFrame OSS Library and consumed by the client runtime in this repository through the `openframe_agent_lib` artifact.

The module models three installation strategies, the executable assets associated with a tool, and the lifecycle state of the tool record. Its types derive Serde serialization and deserialization so records can be stored, exchanged, and reconstructed across client operations.

Source implementation: [installed_tool.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/installed_tool.rs).

## Module Role

Models Installed Tool is a data-model module rather than an installer or process manager. It does not download binaries, start services, or execute commands. Instead, it supplies the typed state consumed by installation, update, execution, and inventory workflows in the OpenFrame client.

Its responsibilities are:

- Describe whether a tool uses a standard installation, a GUI application bundle, or a system service.
- Expose the executable path when the installation strategy provides one.
- Identify installed assets and whether each asset is executable.
- Store the tool agent identity, tool identity, tool type, version, and command arguments.
- Represent the transition between an installation in progress and an installed record.
- Preserve a stable snake_case wire representation for enum values and tagged installation variants.

## Architecture Overview

The module sits at the model boundary between client services and serialized tool records. The surrounding client services own behavior; Models Installed Tool supplies the values those services read and write.

```mermaid
flowchart LR
    InstallFlow["Installation And Update Workflows"] --> ToolModel["InstalledTool"]
    ExecutionFlow["Tool Execution Workflows"] --> ToolModel
    InventoryFlow["Installed Tool Inventory"] --> ToolModel
    ToolModel --> Installation["Installation"]
    ToolModel --> Assets["InstalledAsset List"]
    ToolModel --> State["ToolRecordState"]
    ToolModel --> Serde["Serde Serialization"]
    Serde --> Storage["Persisted Or Transmitted Record"]
```

The source file belongs to the OpenFrame OSS Library, while this repository runs the client code that consumes the resulting client library. The implementation is therefore an upstream library component used by the tenant's client applications rather than a tenant-local Rust source file.

## Core Types

### Installation

`Installation` is a tagged enum with the JSON or serialized discriminator `type`. Enum variant names are converted to snake_case.

| Variant | Required Data | Optional Data | Meaning |
|---|---|---|---|
| `Standard` | None | `executable_path` | A conventional installation whose executable path may be known. |
| `GuiApp` | `executable_path` | `bundle_id` | A GUI application installation with a required executable path and an optional application bundle identifier. |
| `Service` | `service_name` | `executable_path` | A service installation identified by its service name, with an optional executable path. |

`Installation` implements `Default` as `Standard` with no executable path. This allows an omitted installation field on `InstalledTool` to resolve to a conventional installation model.

The enum provides three classification helpers:

- `executable_path()` returns the path when one is available. A GUI application always returns its required path; standard and service installations may return no path.
- `is_standard()` identifies the `Standard` variant.
- `is_gui_app()` identifies the `GuiApp` variant.
- `is_service()` identifies the `Service` variant.

```mermaid
flowchart TD
    Input["Installation Value"] --> Kind{{"Installation Kind?"}}
    Kind -->|"standard"| Standard["Standard With Optional Executable Path"]
    Kind -->|"gui_app"| GuiApp["GuiApp With Executable Path And Optional Bundle ID"]
    Kind -->|"service"| Service["Service With Service Name And Optional Executable Path"]
    Standard --> Path["executable_path()"]
    GuiApp --> Path
    Service --> Path
```

### InstalledAsset

`InstalledAsset` describes one asset belonging to an installed tool.

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `String` | Empty string | Identifies the asset. |
| `version` | `String` | Empty string | Records the installed asset version. |
| `executable` | `bool` | `false` | Indicates whether the asset is executable. |

The `executable` field uses a Serde default, so older or partial records that omit it deserialize as non-executable. The type derives equality, which supports deterministic comparisons in state and inventory handling.

### ToolRecordState

`ToolRecordState` describes the lifecycle state of an installed-tool record:

- `Installing` indicates that installation has started but the final installed state has not been recorded.
- `Installed` indicates a completed installation and is the default state.

The enum uses snake_case serialization. Consequently, its wire values are `installing` and `installed`.

### InstalledTool

`InstalledTool` is the aggregate record that combines tool identity, execution metadata, installation details, assets, and lifecycle state.

| Field | Type | Serialization Behavior | Description |
|---|---|---|---|
| `tool_agent_id` | `String` | Always serialized | Identifies the tool agent instance or integration. |
| `tool_id` | `String` | Always serialized | Identifies the tool. |
| `tool_type` | `String` | Always serialized | Classifies the tool. |
| `version` | `String` | Always serialized | Records the installed tool version. |
| `run_command_args` | `Vec<String>` | Always serialized | Arguments used when running the tool. |
| `tool_agent_id_command_args` | `Vec<String>` | Always serialized | Arguments used to provide the tool agent identity. |
| `uninstallation_command_args` | `Option<Vec<String>>` | Omitted when absent | Optional arguments for uninstalling the tool. |
| `installation` | `Installation` | Defaulted when absent | Installation strategy and path metadata. |
| `assets` | `Vec<InstalledAsset>` | Defaulted when absent | Assets associated with the tool. |
| `state` | `ToolRecordState` | Defaulted when absent | Installation lifecycle state. |

`InstalledTool` derives `Default`. Its default value contains empty strings and vectors, a standard installation with no executable path, an empty asset list, and the `Installed` state.

## Serialization Contract

The module uses `serde::{Serialize, Deserialize}` for all public model types.

### Installation Encoding

`Installation` uses an internally tagged representation:

```json
{
  "type": "standard",
  "executable_path": "/opt/example/bin/tool"
}
```

A GUI application can include a bundle identifier:

```json
{
  "type": "gui_app",
  "executable_path": "/Applications/Example.app/Contents/MacOS/example",
  "bundle_id": "com.example.tool"
}
```

A service includes its service name:

```json
{
  "type": "service",
  "service_name": "example-service",
  "executable_path": "/usr/local/bin/example"
}
```

Optional fields annotated with `skip_serializing_if = "Option::is_none"` are omitted when absent. This applies to installation paths where they are optional, the GUI bundle identifier, and uninstall command arguments.

### Compatibility Defaults

The model is tolerant of incomplete records in several places:

- Missing `installation` on `InstalledTool` becomes `Installation::Standard`.
- Missing `assets` becomes an empty vector.
- Missing `state` becomes `ToolRecordState::Installed`.
- Missing `InstalledAsset.executable` becomes `false`.
- Missing optional fields remain absent rather than being serialized as null values.

These defaults support records created by earlier clients or by workflows that do not yet know all installation details. They should not be interpreted as proof that a tool was actively verified after deserialization.

## Data Flow

The typical model flow is a state transition from an installation request to an installed record. The model itself does not perform the transition; it represents the values produced by the surrounding client workflow.

```mermaid
sequenceDiagram
    participant Workflow as "Tool Workflow"
    participant Record as "InstalledTool"
    participant Install as "Installation"
    participant Asset as "InstalledAsset"
    participant Store as "Record Storage Or Transport"
    Workflow->>Record: Create or load tool record
    Workflow->>Install: Select installation strategy
    Workflow->>Asset: Associate installed assets
    Workflow->>Record: Set metadata and lifecycle state
    Record->>Store: Serialize record
    Store-->>Record: Deserialize record
    Record-->>Workflow: Provide typed tool state
```

## Installation Strategy Semantics

### Standard Installations

A standard installation is the default representation. It may contain an executable path, but the path is not mandatory. This is appropriate when the tool is identified by conventional installation behavior or when the path is resolved later by a platform-specific workflow.

### GUI Application Installations

A GUI application requires an executable path. It may also carry a bundle identifier, which can distinguish the application at the platform level. The `is_gui_app()` helper provides a direct classification check without requiring callers to inspect the enum manually.

### Service Installations

A service requires a service name and may include an executable path. The service name is the primary service-oriented identifier, while the optional path can support executable inspection or process management.

## Relationship To Client Workflows

The module's fields align with the responsibilities represented elsewhere in the OpenFrame client tree:

- Installation and update workflows can use `Installation`, `InstalledAsset`, and `ToolRecordState` to describe what is being installed and whether the record is complete.
- Tool execution workflows can use `run_command_args`, `tool_agent_id_command_args`, and the executable path accessor.
- Tool inventory and reporting workflows can serialize `InstalledTool` together with its assets and version.
- Uninstallation workflows can use the optional `uninstallation_command_args` when a tool supplies explicit removal arguments.
- Platform-specific workflows can branch on `is_standard()`, `is_gui_app()`, and `is_service()` without depending on serialized representation details.

These relationships describe the role implied by the model fields and helper methods. The source module does not itself invoke those workflows.

## Invariants And Edge Cases

- `GuiApp` always has a non-optional executable path at the type level.
- `Standard` and `Service` may have no executable path, so callers must handle `None` from `executable_path()`.
- `Service` always has a service name, even when its executable path is unknown.
- `InstalledTool` does not enforce non-empty identifiers, versions, or command arguments. Validation of those values belongs to the consuming workflow.
- `InstalledAsset` does not enforce a relationship between `id`, `version`, and `executable`.
- `ToolRecordState` has only `Installing` and `Installed`; failure, removal, or rollback states are not represented by this enum.
- The constant `CHAT_TOOL_AGENT_ID` provides the reserved tool-agent identifier `openframe-chat` for the client model ecosystem.

## Testing And Maintenance

The source file includes a conditional Rust test module at `installed_tool_tests.rs`. The visible model implementation establishes the expected maintenance focus:

- Preserve the tagged installation representation and snake_case wire names.
- Keep default behavior compatible with records that omit installation, assets, state, or executable flags.
- Maintain the distinction between required and optional fields for each installation variant.
- Update equality or serialization tests whenever fields or enum variants change.
- Treat changes to serialized field names and defaults as compatibility changes for persisted records and client-server exchanges.

## Summary

Models Installed Tool is the typed contract for installed-tool metadata in the OpenFrame client. `InstalledTool` is the aggregate record, `Installation` captures platform-relevant installation strategy, `InstalledAsset` describes tool files or components, and `ToolRecordState` captures the installation lifecycle. Together, these types let surrounding client services persist and exchange tool state without embedding platform-specific installation logic in the model layer.
