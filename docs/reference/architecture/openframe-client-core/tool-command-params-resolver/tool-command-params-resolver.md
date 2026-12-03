# Tool Command Params Resolver

The Tool Command Params Resolver prepares installed-tool command arguments immediately before execution. It replaces client-runtime placeholders with values known by the OpenFrame client, expands tool asset references into local paths, and detects asset files that must be provisioned before a tool can run.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and is run by this repository's OpenFrame client. The source file is [tool_command_params_resolver.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_command_params_resolver.rs).

## Module Position

The module belongs to the OpenFrame client service layer. It is a narrow translation boundary between persisted client configuration, installed-tool metadata, and the argument vector consumed by the platform-specific execution layer.

```mermaid
flowchart LR
    Config["Persisted Client Configuration"] --> Resolver["Tool Command Params Resolver"]
    Tool["Installed Tool Metadata"] --> Resolver
    Resolver --> Args["Resolved Command Arguments"]
    Args --> Executor["Tool Execution"]
    Resolver --> AssetCheck["Missing Asset Check"]
    AssetCheck --> Installer["Asset Provisioning"]
```

In this repository, the module is consumed through the client runtime supplied by the pinned OpenFrame OSS Library dependency. The tenant repository consumes the library's Maven components at version `7.0.11` and the Rust client artifact `openframe_agent_lib` at version `v0.0.5`, as recorded by the repository ecosystem metadata. The source shown here is the library implementation that the client assembles at runtime.

## Responsibilities

The Tool Command Params Resolver has four responsibilities:

1. Construct a resolver with the directory and configuration services it needs.
2. Resolve standard client placeholders in command arguments.
3. Resolve dynamic asset placeholders relative to the current tool agent.
4. Inspect an installed tool's command arguments and report the first missing asset.

It does not execute commands, download assets, mutate installed-tool state, or decide whether a command is authorized. Those concerns remain with the surrounding client services.

## Architecture Overview

`ToolCommandParamsResolver` is a cloneable service object with three dependencies:

- `DirectoryManager` supplies secured directories and tool asset paths, and verifies whether an artifact is present.
- `InitialConfigurationService` supplies the configured server host.
- `AgentConfigurationService` supplies the machine identifier.

The resolver also uses the shared-token module from `openframe_common` for the secret key name and token filename.

```mermaid
classDiagram
    class ToolCommandParamsResolver {
        +DirectoryManager directory_manager
        +InitialConfigurationService initial_configuration_service
        +AgentConfigurationService agent_configuration_service
        +new(directory_manager, initial_configuration_service, agent_configuration_service)
        +process(tool_agent_id, command_args)
        +missing_command_asset(tool)
        -build_token_path()
        -command_asset_path(tool_agent_id, asset_name)
        -process_assets_placeholders(arg, tool_agent_id)
    }
    class DirectoryManager {
        +secured_dir()
        +get_asset_path(tool_agent_id, asset_name, create)
        +tool_artifact_present(path, include_metadata)
    }
    class InitialConfigurationService {
        +get_server_url()
    }
    class AgentConfigurationService {
        +get_machine_id()
    }
    class InstalledTool {
        +tool_agent_id
        +tool_agent_id_command_args
        +run_command_args
    }
    ToolCommandParamsResolver --> DirectoryManager
    ToolCommandParamsResolver --> InitialConfigurationService
    ToolCommandParamsResolver --> AgentConfigurationService
    ToolCommandParamsResolver ..> InstalledTool
```

The dependency methods above describe the interactions visible in this module. Their broader persistence, lifecycle, and platform behavior is owned by the corresponding client services.

## Placeholder Model

The resolver recognizes these standard placeholders:

| Placeholder | Replacement | Resolution behavior |
| --- | --- | --- |
| `${client.serverUrl}` | `https://` plus the configured server host | The server configuration is read only when an argument contains this placeholder. |
| `${client.openframeSecret}` | `openframe_common::auth::shared_token::KEY` | Replaced with the shared-token key constant. |
| `${client.openframeTokenPath}` | A path under the secured directory | Combines `DirectoryManager.secured_dir()` with the shared-token file name. |
| `${client.machineId}` | The configured machine identifier | The agent configuration is read only when an argument contains this placeholder. |
| `${client.assetPath.<name>}` | The resolved local path for the named asset | Resolves relative to the supplied tool agent identifier. |

Asset placeholders use the exact `assetPath` spelling shown above. The regular expression captures every non-`}` character after the prefix, so an asset name may contain characters accepted by the path resolver but must not contain a closing brace.

Replacement is textual and applies to every occurrence within each argument. Arguments that do not contain a placeholder are retained, apart from the asset-placeholder pass, which is harmless when no asset reference exists.

## Command Argument Resolution

The primary operation is `process(tool_agent_id, command_args)`, which returns a new `Vec<String>` or an error from configuration lookup.

```mermaid
flowchart TD
    Start["Receive Tool Agent ID and Arguments"] --> Detect["Detect Server URL and Machine ID Placeholders"]
    Detect --> Server["Read Server URL When Needed"]
    Detect --> Machine["Read Machine ID When Needed"]
    Server --> Token["Build Secured Token Path"]
    Machine --> Token
    Token --> Standard["Replace Standard Placeholders"]
    Standard --> Assets["Replace Asset Path Placeholders"]
    Assets --> Result["Return Resolved Arguments"]
```

The processing sequence is:

1. Scan the argument vector to determine whether the server URL or machine ID is needed.
2. If needed, read the server host and prefix it with `https://`.
3. If needed, read the machine ID.
4. Build the shared-token path from the secured directory and shared-token file name. This path is built for every call, even if the argument vector does not use the token-path placeholder.
5. Replace all standard placeholders in each argument.
6. Replace all matching asset placeholders using the current `tool_agent_id`.
7. Return the transformed argument vector while preserving argument order.

### Resolution Properties

- The input vector is consumed and a new vector is returned; the resolver does not mutate the caller's original vector in place.
- Multiple placeholders can occur in one argument and are resolved in the same pass.
- Repeated occurrences of a placeholder are all replaced.
- A server value is formatted as `https://<configured-host>`. The implementation does not add a path, normalize an existing scheme, or validate the resulting URL in this module.
- Configuration failures from `get_server_url()` or `get_machine_id()` are propagated through `anyhow::Result`.
- The asset path conversion uses lossy string conversion, so the final command argument is always valid UTF-8 even if the operating system path contains non-UTF-8 bytes.

## Asset Path Resolution

Asset references are resolved by `process_assets_placeholders`. For each `${client.assetPath.<name>}` match, the resolver calls `DirectoryManager.get_asset_path(tool_agent_id, asset_name, true)` and substitutes the resulting path.

```mermaid
sequenceDiagram
    participant Runner as Tool Runner
    participant Resolver as Params Resolver
    participant Directory as Directory Manager
    participant Config as Configuration Services

    Runner->>Resolver: process(tool_agent_id, command_args)
    Resolver->>Config: Read server URL or machine ID when referenced
    Config-->>Resolver: Configuration value
    Resolver->>Directory: secured_dir()
    Directory-->>Resolver: Secured directory
    Resolver->>Directory: get_asset_path(tool_agent_id, asset_name, true)
    Directory-->>Resolver: Local asset path
    Resolver-->>Runner: Resolved command arguments
```

The `true` argument is passed unchanged to the directory manager. The source does not document that flag locally; its meaning, including whether it creates or prepares a directory, belongs to the `DirectoryManager` implementation.

## Missing Asset Detection

`missing_command_asset(tool)` checks whether an installed tool has all assets required by its command arguments. It scans both:

- `tool.tool_agent_id_command_args`
- `tool.run_command_args`

Every asset placeholder is converted to a local path using the tool's own `tool_agent_id`. The resolver then asks `DirectoryManager.tool_artifact_present(path, false)` whether the artifact exists. The first path reported as absent is returned. If every referenced asset is present, or no asset placeholders are present, the method returns `None`.

```mermaid
flowchart TD
    Tool["Installed Tool"] --> Collect["Scan Agent ID and Run Command Arguments"]
    Collect --> Extract["Extract Asset Names with Regex"]
    Extract --> Paths["Build Tool Asset Paths"]
    Paths --> Present{"Artifact Present?"}
    Present -->|"No"| Missing["Return First Missing Path"]
    Present -->|"Yes"| More{"More Assets?"}
    More -->|"Yes"| Present
    More -->|"No"| Complete["Return None"]
```

Detection is intentionally ordered: it returns on the first missing path rather than collecting all missing assets. Callers that need to provision dependencies can use the returned path as the next asset to fetch or install.

## Public API

### `ToolCommandParamsResolver::new`

Constructs a resolver from the three services required for path and configuration lookup. The constructor stores those values without performing I/O.

### `ToolCommandParamsResolver::process`

```text
process(&self, tool_agent_id: &str, command_args: Vec<String>) -> anyhow::Result<Vec<String>>
```

Resolves standard and asset placeholders and returns the resulting arguments. The tool agent identifier is used only for dynamic asset paths; standard placeholders do not depend on it.

### `ToolCommandParamsResolver::missing_command_asset`

```text
missing_command_asset(&self, tool: &InstalledTool) -> Option<PathBuf>
```

Asynchronously checks the asset references in the installed tool's command arguments and returns the first missing local path.

### Internal Helpers

- `build_token_path` joins the secured directory with `shared_token::FILE_NAME`.
- `command_asset_path` centralizes the call to `DirectoryManager.get_asset_path`.
- `process_assets_placeholders` performs regex-based replacement for asset paths.

## Integration With Tool Execution

The resolver is most relevant when a tool command is about to be run or when an installed tool is being validated. A typical integration separates preflight from execution:

```mermaid
flowchart LR
    Metadata["Installed Tool Metadata"] --> Check["missing_command_asset"]
    Check -->|"Missing"| Provision["Provision Required Asset"]
    Provision --> Resolve["process"]
    Check -->|"Complete"| Resolve
    Resolve --> Run["Execute Resolved Command"]
```

This separation matters because `missing_command_asset` checks availability but does not resolve or download the asset, while `process` produces command-line strings but does not verify that every referenced asset exists.

## Error Handling And Operational Boundaries

The module has two different failure surfaces:

- Synchronous configuration lookup errors are returned by `process` as `anyhow::Result` errors.
- Missing assets are represented as an optional path by `missing_command_asset`, not as an exception.

The source does not perform shell escaping, argument splitting, command execution, URL validation, token-file creation, or asset downloading. Consumers should pass arguments as discrete vector elements and should treat the resolved values as data for the platform executor rather than as a shell command string.

Because the shared secret replacement uses a library constant and the token-path replacement exposes a filesystem location, callers must preserve the existing client security model. This resolver itself does not redact values or restrict where resolved arguments may be logged.

## Testing Considerations

Tests for integrations around the Tool Command Params Resolver should cover:

- Replacement of every standard placeholder.
- Multiple occurrences in one argument and across multiple arguments.
- Arguments with no placeholders.
- Asset references in both command-argument collections.
- Multiple asset references with the first missing path returned.
- No asset references and all-assets-present cases returning `None`.
- Propagation of server URL and machine ID lookup failures.
- Server URL formatting with the `https://` prefix.
- Token paths built below the secured directory.
- Tool-specific asset paths produced from the supplied tool agent identifier.

The implementation is in the upstream OpenFrame OSS Library source linked at the beginning of this document. Consult the `DirectoryManager`, `InitialConfigurationService`, and `AgentConfigurationService` implementations in that library for platform-specific path, persistence, and configuration semantics.

## Summary

The Tool Command Params Resolver is a focused client-side interpolation service. It converts declarative command templates into executable argument values using persisted tenant configuration, shared-token metadata, machine identity, and tool-specific asset locations. Its companion preflight method identifies the first unavailable asset without conflating asset availability with command construction or execution.
