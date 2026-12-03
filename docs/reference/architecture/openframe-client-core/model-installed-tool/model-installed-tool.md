# Model Installed Tool

The Model Installed Tool module defines the durable representation of a tool installed and managed by the OpenFrame client. It is implemented in the `openframe_agent_lib` Rust artifact supplied by OpenFrame OSS Library and consumed by the `openframe-client-core` client.

The model captures the tool identity, release version, command-line configuration, installation shape, installed assets, and lifecycle state. It is a data-contract module rather than an installer or process manager: installation and update services consume these records, while the model itself provides serialization, classification, and path-access helpers.

Source implementation: [installed_tool.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/installed_tool.rs)

## Module Role

Model Installed Tool sits in the client model layer. It provides the shared record used by tool lifecycle services, command handlers, update workflows, and persistence code to describe what is installed on a machine.

The module has four responsibilities:

1. Represent installation topology through the `Installation` enum.
2. Represent individual downloaded or installed files through `InstalledAsset`.
3. Represent the record lifecycle through `ToolRecordState`.
4. Aggregate those values in `InstalledTool` and expose small classification helpers.

It also defines `CHAT_TOOL_AGENT_ID`, the reserved identifier `openframe-chat` used for the chat tool agent.

## Architecture Overview

The following diagram shows the model's position in the client. The relationships are conceptual at the module boundary: the listed services are the client components that operate on installed-tool records.

```mermaid
flowchart LR
    Commands["Command Handlers"] --> Record["InstalledTool"]
    Installer["Tool Installation Service"] --> Record
    Updater["Tool Update Services"] --> Record
    Record --> Store["Installed Tools Service"]
    Store --> Reports["Installed Version Reports"]
    Record --> Runtime["Tool Run Manager"]
    Record --> Wire["Serde JSON Contract"]
```

The source file is part of the upstream OpenFrame OSS Library, while the record is run by this repository's client application. The dependency is the `openframe_agent_lib` artifact at the library revision identified by the source link above.

## Core Types

### Installation

`Installation` is a tagged enum describing how the tool is installed. Serde emits the variant discriminator as a `type` field using snake case.

| Variant | Wire value | Required data | Optional data | Meaning |
|---|---|---|---|---|
| `Standard` | `standard` | None | `executable_path` | A conventional installation that may expose an executable path. |
| `GuiApp` | `gui_app` | `executable_path` | `bundle_id` | A graphical application with a known executable and optional platform bundle identifier. |
| `Service` | `service` | `service_name` | `executable_path` | A system service identified by its service name and optionally by an executable path. |

`Installation` defaults to `Standard` with no executable path. This makes omitted installation metadata backward-compatible with the ordinary installation form.

The helper methods provide a consistent view across variants:

- `executable_path()` returns the configured path, or no value when the installation does not provide one.
- `is_standard()` identifies the `Standard` variant.
- `is_gui_app()` identifies the `GuiApp` variant.
- `is_service()` identifies the `Service` variant.

For `GuiApp`, the executable path is mandatory and therefore always returned by `executable_path()`. For `Standard` and `Service`, the result can be absent.

### InstalledAsset

`InstalledAsset` describes one asset belonging to a tool installation.

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | `String` | Empty string | Asset identifier. |
| `version` | `String` | Empty string | Asset version recorded by the client. |
| `executable` | `bool` | `false` | Whether the asset is executable. |

The `executable` field uses a default when it is absent from incoming data. This permits older records that only contain an asset identifier and version to remain readable.

### ToolRecordState

`ToolRecordState` describes the lifecycle state of an installed-tool record.

| Variant | Wire value | Meaning |
|---|---|---|
| `Installing` | `installing` | The record represents an installation still in progress. |
| `Installed` | `installed` | The installation is complete. |

The default is `Installed`. Consequently, records that omit `state` are treated as installed, preserving compatibility with records created before explicit state tracking existed.

### InstalledTool

`InstalledTool` is the aggregate record persisted and exchanged by the client.

| Field | Type | Default or omission behavior | Description |
|---|---|---|---|
| `tool_agent_id` | `String` | Empty string | Identifier of the tool agent instance. |
| `tool_id` | `String` | Empty string | Logical tool identifier. |
| `tool_type` | `String` | Empty string | Tool category or implementation type. |
| `version` | `String` | Empty string | Installed tool version. |
| `run_command_args` | `Vec<String>` | Empty list | Arguments used to launch the tool. |
| `tool_agent_id_command_args` | `Vec<String>` | Empty list | Arguments used to provide the tool-agent identifier. |
| `uninstallation_command_args` | `Option<Vec<String>>` | Omitted when absent | Optional arguments used to uninstall the tool. |
| `installation` | `Installation` | `Standard` | Installation topology and path metadata. |
| `assets` | `Vec<InstalledAsset>` | Empty list | Assets included in the installation. |
| `state` | `ToolRecordState` | `Installed` | Installation lifecycle state. |

`InstalledTool` derives `Default`, so a new value contains empty identity and command fields, a standard installation, no assets, and the installed state.

## Serialized Contract

All four model types derive Serde serialization and deserialization. The contract is designed for JSON-like storage and message transport.

The installation discriminator is emitted as `type`. Enum names are snake case, so the variant names are stable as `standard`, `gui_app`, and `service`. `ToolRecordState` also uses snake case.

Optional fields are intentionally omitted in two places:

- `Installation::Standard.executable_path`
- `Installation::GuiApp.bundle_id`
- `Installation::Service.executable_path`
- `InstalledTool.uninstallation_command_args`

By contrast, `assets`, `state`, `installation`, and `InstalledAsset.executable` have defaults during deserialization. This gives the client a defined interpretation for records produced by older versions.

### Standard Installation Example

```json
{
  "tool_agent_id": "agent-42",
  "tool_id": "remote-support",
  "tool_type": "remote_access",
  "version": "4.2.1",
  "run_command_args": ["--listen"],
  "tool_agent_id_command_args": ["--agent-id", "agent-42"],
  "installation": {
    "type": "standard",
    "executable_path": "/opt/openframe/tools/remote-support"
  },
  "assets": [
    {
      "id": "remote-support-linux-amd64",
      "version": "4.2.1",
      "executable": true
    }
  ],
  "state": "installed"
}
```

### GUI Application Example

```json
{
  "tool_agent_id": "agent-42",
  "tool_id": "desktop-assist",
  "tool_type": "remote_access",
  "version": "2.8.0",
  "run_command_args": [],
  "tool_agent_id_command_args": [],
  "installation": {
    "type": "gui_app",
    "executable_path": "/Applications/Desktop Assist.app/Contents/MacOS/Desktop Assist",
    "bundle_id": "com.example.desktop-assist"
  },
  "assets": [],
  "state": "installing"
}
```

The examples illustrate the wire shape only. The model does not validate whether a path exists, whether a bundle identifier is registered, or whether a command can be executed.

## Data Flow

An installation or update workflow creates or changes an `InstalledTool` record. The record is then persisted by the installed-tools service and can be consumed by runtime, reporting, and command-processing components.

```mermaid
sequenceDiagram
    participant Command as Command Handler
    participant Install as Installation Service
    participant Model as InstalledTool Model
    participant Store as Installed Tools Service
    participant Run as Tool Run Manager
    participant Report as Version Publisher
    Command->>Install: Request tool installation
    Install->>Model: Create record with Installing state
    Install->>Store: Save record
    Install->>Model: Set assets and installation metadata
    Install->>Model: Set Installed state
    Install->>Store: Save completed record
    Run->>Store: Read installed tool
    Store-->>Run: Return tool record
    Report->>Store: Read installed tools
    Store-->>Report: Return versions and assets
```

The model is passive in this flow. It does not perform persistence, downloads, process startup, state transitions, or reporting. Those responsibilities belong to the surrounding client services.

## Lifecycle Semantics

The expected lifecycle is:

1. A tool operation identifies the logical tool and agent identifiers.
2. The operation creates an `InstalledTool`, commonly with `state` set to `Installing`.
3. Installation metadata records whether the tool is standard, a GUI application, or a service.
4. Downloaded or generated files are represented by `InstalledAsset` values.
5. Launch and uninstall arguments are retained as part of the record.
6. After successful completion, the record is represented with `Installed` state.
7. Consumers use the record to locate executables, determine how the tool runs, publish installed versions, or coordinate later updates.

The enum itself does not enforce transition order. A caller can construct any valid enum or record value; workflow services are responsible for applying operational policy.

## Integration Points

### Installation And Uninstallation

Tool installation and uninstallation services use the record's command arguments and installation metadata. `executable_path()` provides a common path accessor without requiring callers to match every installation variant. The optional uninstallation arguments allow tools without a dedicated uninstall command to omit that data.

### GUI Applications And Services

The `GuiApp` and `Service` variants preserve platform-specific information without forcing every tool to carry it. GUI applications can expose a bundle identifier for platform registration and an executable path for launching. Services can expose a service name for service-manager operations and optionally retain the executable path for diagnostics or direct management.

### Tool Execution

The tool run manager and command-processing components can inspect `Installation` classification before launching or stopping a tool. The model does not start a process; it supplies the metadata needed by those components to choose the appropriate platform behavior.

### Persistence And Reporting

The installed-tools service is responsible for saving, retrieving, listing, and deleting records. Reporting components can use `tool_id`, `version`, and `assets` to publish installed-tool inventory. Because the record derives `Serialize`, it can also be encoded for persistence or transport by those services.

### Reserved Chat Tool Agent

`CHAT_TOOL_AGENT_ID` is the reserved value `openframe-chat`. Code handling the integrated chat tool can use this constant instead of duplicating the literal identifier. The constant is not a field default and does not automatically alter `InstalledTool` values.

## Compatibility Considerations

- Treat missing `installation` as `Standard`.
- Treat missing `assets` as an empty list.
- Treat missing `state` as `Installed`.
- Treat missing `InstalledAsset.executable` as `false`.
- Do not assume that every installation has an executable path.
- Do not assume that `uninstallation_command_args` is present.
- Preserve the `type` discriminator and snake-case enum values when producing external data.
- Treat `GuiApp.executable_path` and `Service.service_name` as required when constructing those variants.

These defaults make the model tolerant of older serialized records, but they do not establish that a defaulted path or asset is operationally valid.

## Operational Boundaries

Model Installed Tool deliberately has no filesystem, network, process, or operating-system integration. In particular, it does not:

- Download or extract assets.
- Confirm that an executable exists.
- Start, stop, or restart a tool.
- Install or remove a system service.
- Persist itself.
- Publish NATS messages.
- Compare versions or select update packages.

Those actions belong to the surrounding client installation, update, execution, storage, and messaging services. Keeping the model side-effect free allows the same contract to be used by local workflows, persistence, and transport code.

## Testing Guidance

Tests for this module should focus on contract behavior and value semantics:

- Serialize and deserialize every `Installation` variant.
- Verify discriminator values `standard`, `gui_app`, and `service`.
- Verify omission of optional fields when they are absent.
- Verify default deserialization for `installation`, `assets`, `state`, and `executable`.
- Verify `executable_path()` for each installation variant.
- Verify `is_standard()`, `is_gui_app()`, and `is_service()` return mutually appropriate results.
- Verify equality and cloning for records and assets.
- Verify that a default `InstalledTool` has the documented empty collections and `Installed` state.

The source file includes a test module declaration for `installed_tool_tests.rs`; implementation-specific assertions should remain aligned with the serialized contract described here.

## Summary

Model Installed Tool is the client-side contract for installed-tool inventory. `Installation` captures how a tool is deployed, `InstalledAsset` captures its files, `ToolRecordState` captures installation progress, and `InstalledTool` combines those values with identity and command metadata. Its defaults and optional-field rules support rolling compatibility, while its side-effect-free design keeps installation, execution, persistence, and reporting concerns in their respective services.
