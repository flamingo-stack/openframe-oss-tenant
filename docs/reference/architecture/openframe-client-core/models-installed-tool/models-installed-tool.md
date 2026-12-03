# Models Installed Tool

The Models Installed Tool module defines the durable representation of a tool installed by the OpenFrame client. It describes how a tool is identified, which version and assets are present, how the tool is installed on the host, which commands operate it, and whether its installation record is still being created or is ready for use.

The implementation is supplied by the OpenFrame OSS Library and consumed at runtime by the OpenFrame client. The source file is [`installed_tool.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/installed_tool.rs). In this tenant, the model is part of the `openframe_agent_lib` client artifact.

## Purpose And Scope

Models Installed Tool is a serialization-focused model layer rather than an installation engine. It provides:

- A tagged installation strategy through `Installation`.
- Asset-level identity, version, and executability through `InstalledAsset`.
- A small lifecycle state machine through `ToolRecordState`.
- The aggregate `InstalledTool` record used by client services that install, update, run, report, and uninstall tools.
- Convenience predicates and accessors for platform-specific installation behavior.

The module does not download binaries, execute commands, manage processes, or persist records itself. Those responsibilities belong to surrounding client services such as the installed-tools service, tool installation service, tool run manager, tool uninstall service, and tool-agent update service.

## Architectural Position

The model sits between tool-management workflows and serialized state. Commands and services produce or modify an `InstalledTool`; persistence and messaging layers serialize it; execution and lifecycle services read its installation and asset details.

```mermaid
flowchart LR
    Workflow["Tool Management Workflows"] --> Model["Models Installed Tool"]
    Model --> Persistence["Installed Tools Persistence"]
    Model --> Reporting["Installed Version Reporting"]
    Model --> Execution["Tool Execution And Restart"]
    Model --> Uninstall["Tool Uninstallation"]
    Model --> Wire["JSON Wire Representation"]
```

The surrounding workflows named in the module tree include `services-installed-tools`, `services-tool-installation`, `services-tool-run-manager`, `services-tool-uninstall`, `services-tool-agent-update`, and `services-tool-kill`. They are consumers of the model boundary; the model itself remains independent of those service implementations.

## Core Data Types

### Installation

`Installation` identifies how the tool is installed on the host. It is serialized as a tagged object using the `type` field and snake-case variant names.

| Variant | Required Fields | Optional Fields | Meaning |
| --- | --- | --- | --- |
| `Standard` | None | `executable_path` | A conventional executable or package installation. |
| `GuiApp` | `executable_path` | `bundle_id` | A graphical application with a known executable path and optionally an application bundle identifier. |
| `Service` | `service_name` | `executable_path` | A system service identified by its service name, with an optional executable path. |

`Installation::default()` returns `Standard` with no executable path. This makes older or minimally populated records deserialize safely as a standard installation.

The `executable_path()` accessor normalizes the three variants into one result:

- `Standard` returns its optional path.
- `GuiApp` always returns its required path.
- `Service` returns its optional path.

The `is_standard()`, `is_gui_app()`, and `is_service()` predicates provide non-destructive variant checks for callers that need specialized platform behavior.

### InstalledAsset

`InstalledAsset` represents one asset belonging to an installed tool.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `String` | Empty string | Asset identifier. |
| `version` | `String` | Empty string | Version associated with the asset. |
| `executable` | `bool` | `false` | Whether the asset is executable. |

The `executable` field uses a serde default, allowing records written before the field existed to deserialize as non-executable assets. The vector of assets on `InstalledTool` also defaults to an empty list.

### ToolRecordState

`ToolRecordState` expresses the persistence lifecycle of an installed-tool record:

- `Installing` means the record represents work in progress.
- `Installed` means installation has completed and is the default state.

The enum uses snake-case serialization, so its wire values are `installing` and `installed`. `Installed` is the Rust default, which avoids treating an omitted state as an unfinished installation.

### InstalledTool

`InstalledTool` is the aggregate record.

| Field | Type | Default Or Encoding | Description |
| --- | --- | --- | --- |
| `tool_agent_id` | `String` | Empty string | Identifier of the tool agent associated with the tool. |
| `tool_id` | `String` | Empty string | Stable tool identifier. |
| `tool_type` | `String` | Empty string | Tool category or type. |
| `version` | `String` | Empty string | Installed tool version. |
| `run_command_args` | `Vec<String>` | Empty vector | Arguments used when running the tool. |
| `tool_agent_id_command_args` | `Vec<String>` | Empty vector | Arguments used to obtain or pass the tool-agent identity. |
| `uninstallation_command_args` | `Option<Vec<String>>` | Omitted when absent | Optional arguments for uninstalling the tool. |
| `installation` | `Installation` | `Standard` without a path | Host installation details. |
| `assets` | `Vec<InstalledAsset>` | Empty vector | Assets currently associated with the tool. |
| `state` | `ToolRecordState` | `Installed` | Installation-record lifecycle state. |

The aggregate derives `Serialize` and `Deserialize`, so it can cross persistence and messaging boundaries. It also derives `Default`, which supplies empty identifiers and command lists, a standard installation, no assets, and the installed state.

## Serialized Representation

A typical installed standard tool can be represented as follows:

```json
{
  "tool_agent_id": "agent-42",
  "tool_id": "monitoring-tool",
  "tool_type": "monitoring",
  "version": "3.2.1",
  "run_command_args": ["--config", "client.yml"],
  "tool_agent_id_command_args": ["--agent-id"],
  "installation": {
    "type": "standard",
    "executable_path": "/opt/openframe/tools/monitoring-tool"
  },
  "assets": [
    {
      "id": "monitoring-tool-linux-amd64",
      "version": "3.2.1",
      "executable": true
    }
  ],
  "state": "installed"
}
```

A graphical application uses a different tagged installation object:

```json
{
  "type": "gui_app",
  "executable_path": "/Applications/Support Tool.app/Contents/MacOS/Support Tool",
  "bundle_id": "com.example.support-tool"
}
```

A service installation identifies the service independently of its executable path:

```json
{
  "type": "service",
  "service_name": "support-tool",
  "executable_path": "C:\\Program Files\\Support Tool\\support-tool.exe"
}
```

Optional fields are omitted when they are absent. In particular, `uninstallation_command_args`, optional installation paths, and an optional GUI bundle identifier do not appear as `null` in serialized output.

## Lifecycle And Data Flow

The record is useful throughout the tool lifecycle. The state transition is intentionally small: a record begins in `Installing` when a workflow needs to expose an in-progress installation, then becomes `Installed` after the operation succeeds. The model does not define failure or rollback states; those outcomes are represented by the surrounding workflow and result models.

```mermaid
flowchart TD
    Request["Installation Or Update Request"] --> Create["Create InstalledTool Record"]
    Create --> Installing["state = installing"]
    Installing --> Assets["Resolve Assets And Installation Details"]
    Assets --> Success{{"Installation Succeeds?"}}
    Success -->|"yes"| Installed["state = installed"]
    Success -->|"no"| WorkflowResult["Workflow Reports Failure"]
    Installed --> Save["Save Or Publish Installed Record"]
    Save --> Run["Run, Report, Update, Or Uninstall"]
```

The `ToolRecordState` value should be interpreted together with the operation that produced the record. A caller should not infer that a tool process is running merely because the record is `Installed`; process state is managed elsewhere.

## Component Interactions

The primary interactions are data-oriented:

1. The tool installation workflow creates or updates the aggregate.
2. `Installation` records whether the host uses a standard executable, a GUI application, or a service.
3. `InstalledAsset` entries describe the concrete downloadable or executable units belonging to the tool.
4. The installed-tools service persists the aggregate and can retrieve it by tool-agent identifier.
5. Reporting and update workflows read the version and assets to publish installed versions or reconcile changes.
6. Execution, restart, kill, and uninstall workflows use the command arguments and installation accessors without changing the model's semantics.

```mermaid
sequenceDiagram
    participant Installer as Tool Installation Service
    participant Record as InstalledTool
    participant Store as Installed Tools Service
    participant Runner as Tool Run Manager
    participant Reporter as Installed Agent Publisher
    Installer->>Record: Create installation record
    Installer->>Record: Add assets and command arguments
    Installer->>Store: Save record with installing state
    Installer->>Record: Set installed state after success
    Store->>Reporter: Read installed record
    Reporter-->>Reporter: Publish installed version information
    Runner->>Store: Load installed record
    Store-->>Runner: Return installation and run details
```

## Serialization And Compatibility Rules

The model uses serde attributes to keep the wire format stable and tolerant of older records:

- `Installation` uses an explicit `type` discriminator and snake-case variant names.
- `ToolRecordState` uses snake-case values.
- Missing `installation`, `assets`, or `state` fields use their Rust defaults through `serde(default)`.
- Missing `InstalledAsset.executable` values deserialize as `false`.
- Optional command arguments and optional installation metadata are omitted rather than serialized as empty or null values.
- The model derives equality for `Installation`, `InstalledAsset`, and `ToolRecordState`, which supports deterministic comparisons in tests and reconciliation logic.

These defaults make the model suitable for records written across client versions, but callers should still validate required business identifiers such as `tool_id` and `tool_agent_id` before attempting an installation or update.

## Operational Guidance

### Selecting An Installation Variant

Use `Standard` when the tool is represented by an ordinary executable or package. Use `GuiApp` when the application bundle is meaningful to launch or manage, and use `Service` when the operating system service identity is the authoritative handle.

Prefer `executable_path()` when a caller only needs a path. Use the variant predicates when the caller must select GUI-specific or service-specific behavior.

### Handling Assets

Treat each `InstalledAsset` as independently identifiable. The `id` and `version` fields support version reporting and reconciliation, while `executable` tells execution workflows which assets can be launched. An empty asset list is valid at the type level but may indicate incomplete installation data at the workflow level.

### Handling State

Do not use `ToolRecordState` as a process-health signal. `Installing` and `Installed` describe the installed-record lifecycle only. Running, stopped, restart-pending, locked, and failed conditions are handled by tool operation and service modules.

## Testing Considerations

The source file includes a dedicated test module at `installed_tool_tests.rs`. Tests for this module should cover:

- Serialization and deserialization of all three `Installation` variants.
- Omission of optional fields when they are absent.
- Correct results from `executable_path()` for each variant.
- Correct behavior of the three installation predicates.
- Default values for `InstalledAsset`, `ToolRecordState`, and `InstalledTool`.
- Backward-compatible deserialization when optional fields or defaulted fields are missing.
- Round-trip preservation of command arguments, assets, and lifecycle state.

## Summary

Models Installed Tool provides the stable data contract for installed-tool inventory in the OpenFrame client. Its tagged installation model captures host-specific installation forms, its asset model captures versioned tool components, and its record state distinguishes in-progress installation from a completed record. Surrounding services own side effects and lifecycle operations, while this module supplies the serializable, default-tolerant structure they exchange.
