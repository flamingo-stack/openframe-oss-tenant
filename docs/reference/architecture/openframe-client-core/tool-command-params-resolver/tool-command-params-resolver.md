# Tool Command Params Resolver

The Tool Command Params Resolver module prepares installed-tool command arguments for execution on a managed machine. It replaces client-specific placeholders with runtime values such as the server URL, shared-token secret, token-file path, machine identifier, and tool asset paths. It also provides a preflight check that identifies the first referenced asset that is not present on disk.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the OpenFrame client. In this repository, the corresponding client artifact consumes the library's `openframe_agent_lib` implementation.

Source: [Tool Command Params Resolver implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_command_params_resolver.rs)

## Purpose And Scope

Tool definitions can contain arguments that are portable across machines but require client-local values at runtime. The Tool Command Params Resolver centralizes that substitution instead of requiring each tool handler to construct paths and credentials independently.

Its responsibilities are:

- Construct resolved command arguments without mutating the input vector.
- Resolve fixed client placeholders in every argument.
- Resolve dynamic asset placeholders relative to a specific tool agent.
- Build the filesystem path to the client's shared token file.
- Detect a missing referenced command asset before execution.

The module does not execute commands, download assets, authenticate with the server, or persist tool metadata. It delegates configuration and filesystem concerns to injected services.

## Architecture Overview

`ToolCommandParamsResolver` is a small service object with three injected collaborators:

- `DirectoryManager` supplies secured-directory, asset-path, and artifact-presence operations.
- `InitialConfigurationService` supplies the configured server host.
- `AgentConfigurationService` supplies the machine identifier.

The shared-token module supplies the token filename and the secret key constant used for placeholder substitution.

```mermaid
flowchart LR
    ToolDefinition["Installed Tool Command Arguments"] --> Resolver["Tool Command Params Resolver"]
    Resolver --> DirectoryManager["Directory Manager"]
    Resolver --> InitialConfig["Initial Configuration Service"]
    Resolver --> AgentConfig["Agent Configuration Service"]
    Resolver --> SharedToken["Shared Token Module"]
    DirectoryManager --> ResolvedArgs["Resolved Command Arguments"]
    InitialConfig --> ResolvedArgs
    AgentConfig --> ResolvedArgs
    SharedToken --> ResolvedArgs
```

The implementation belongs to the `openframe-oss-lib` repository rather than this tenant repository. The tenant's OpenFrame client consumes the library version recorded in the repository ecosystem metadata: `openframe_agent_lib` version `v0.0.5` for the Rust client path.

## Core Components

### Tool Command Params Resolver

`ToolCommandParamsResolver` is a cloneable service containing the dependencies required for command parameter resolution:

```rust
pub struct ToolCommandParamsResolver {
    pub directory_manager: DirectoryManager,
    pub initial_configuration_service: InitialConfigurationService,
    pub agent_configuration_service: AgentConfigurationService,
}
```

The fields are public, which allows the surrounding client composition code to inspect or construct the service state, while the operational behavior is exposed through `new`, `process`, and `missing_command_asset`.

### Constructor

`new` accepts a `DirectoryManager`, an `InitialConfigurationService`, and an `AgentConfigurationService`, then stores them in the resolver. Construction performs no I/O and does not validate configuration immediately.

### Process Method

`process` accepts a tool agent identifier and a vector of command arguments and returns either a new vector of resolved arguments or an error from the configuration services.

Its resolution sequence is:

1. Determine whether any argument uses the server URL placeholder.
2. If needed, read the configured server host and prefix it with `https://`.
3. Build the shared-token file path from the secured directory.
4. If needed, read the machine identifier.
5. Replace fixed placeholders in each argument.
6. Replace dynamic asset placeholders using the supplied tool agent identifier.
7. Return the transformed vector in its original argument order.

The server URL and machine identifier are read conditionally. This avoids requesting those values when no argument needs them. The token path is built for every call, although the resulting string is only observable when its placeholder occurs in an argument.

### Missing Command Asset

`missing_command_asset` accepts an `InstalledTool` and scans both command-argument collections:

- `tool_agent_id_command_args`
- `run_command_args`

For every dynamic asset placeholder it derives the corresponding local path and asks `DirectoryManager::tool_artifact_present` whether the artifact exists. The method returns the first missing path, or `None` when all referenced assets are present. It is asynchronous because artifact presence is checked through the directory manager's asynchronous API.

### Internal Path Helpers

The private helpers keep path construction consistent:

- `build_token_path` joins the secured directory with `shared_token::FILE_NAME` and converts the result to a string.
- `command_asset_path` resolves an asset name below the tool's asset directory, with the directory manager's `true` option requesting the path form used for command execution.
- `process_assets_placeholders` replaces every asset placeholder in one argument, including multiple placeholders in the same argument.

## Supported Placeholders

The resolver recognizes the following fixed placeholders:

| Placeholder | Replacement | Source and behavior |
| --- | --- | --- |
| `${client.serverUrl}` | `https://` followed by the configured server host | Read from `InitialConfigurationService` only when used. |
| `${client.openframeSecret}` | `shared_token::KEY` | Replaced with the shared-token module's key constant. |
| `${client.openframeTokenPath}` | The secured-directory path joined with `shared_token::FILE_NAME` | Constructed by `DirectoryManager`. |
| `${client.machineId}` | The configured machine identifier | Read from `AgentConfigurationService` only when used. |
| `${client.assetPath.<name>}` | The local path for asset `<name>` under the current tool agent | Resolved through `DirectoryManager::get_asset_path`. |

The asset expression is matched by the regular expression `${client.assetPath.([^}]+)}`. The implementation uses the singular segment `assetPath`; callers using a different spelling are not resolved by this module.

A placeholder may appear as part of a larger argument, and fixed placeholders may occur more than once in the same argument. Asset replacement also uses a global replacement operation, so multiple asset placeholders in one argument are supported.

## Command Resolution Flow

```mermaid
flowchart TD
    Start["Receive Tool Agent ID And Command Arguments"] --> Scan["Scan Arguments For Fixed Placeholders"]
    Scan --> ServerCheck{{"Server URL Used?"}}
    ServerCheck -->|"Yes"| ReadServer["Read Server Host And Prefix HTTPS"]
    ServerCheck -->|"No"| TokenPath["Build Shared Token Path"]
    ReadServer --> TokenPath
    TokenPath --> MachineCheck{{"Machine ID Used?"}}
    MachineCheck -->|"Yes"| ReadMachine["Read Machine ID"]
    MachineCheck -->|"No"| ReplaceFixed["Replace Fixed Placeholders"]
    ReadMachine --> ReplaceFixed
    ReplaceFixed --> ReplaceAssets["Resolve Asset Paths For Tool Agent"]
    ReplaceAssets --> Finish["Return Resolved Arguments"]
```

The transformation preserves vector order and does not change the number of arguments. An argument with no recognized placeholder is returned unchanged.

## Asset Preflight Flow

```mermaid
flowchart TD
    AssetStart["Receive Installed Tool"] --> Collect["Collect Asset Placeholders From Both Argument Lists"]
    Collect --> Build["Build A Local Path For Each Asset"]
    Build --> Present{{"Artifact Present?"}}
    Present -->|"No"| Missing["Return First Missing Path"]
    Present -->|"Yes"| More{{"More Assets?"}}
    More -->|"Yes"| Build
    More -->|"No"| Complete["Return None"]
```

The check is intentionally ordered: the first missing path encountered is returned. The method does not aggregate all missing assets and does not download or repair them.

## Data And Error Behavior

### Inputs

`process` requires:

- A tool agent identifier used to scope asset paths.
- An owned vector of command-argument strings.
- A readable initial configuration when the server URL placeholder is used.
- A readable agent configuration when the machine identifier placeholder is used.

`missing_command_asset` requires an `InstalledTool` whose command argument collections may contain asset placeholders. It also requires the directory manager to be able to evaluate artifact presence.

### Outputs

`process` returns `Result<Vec<String>>`:

- `Ok` contains the resolved arguments.
- `Err` propagates failures from reading the server URL or machine identifier.

`missing_command_asset` returns `Option<PathBuf>`:

- `Some(path)` identifies the first missing referenced asset.
- `None` means no referenced asset was found to be missing.

The code does not report malformed asset names separately. A string that matches the asset regular expression is treated as an asset name and passed to the directory manager.

## Integration Boundaries

The resolver sits between tool metadata and the execution path. It prepares arguments but leaves execution to other client services. Its direct boundaries are:

```mermaid
sequenceDiagram
    participant Tool as Installed Tool Metadata
    participant Resolver as Tool Command Params Resolver
    participant Config as Configuration Services
    participant Dirs as Directory Manager
    participant Runner as Tool Execution Path
    Tool->>Resolver: Provide tool ID and command arguments
    Resolver->>Config: Read server host or machine ID when required
    Config-->>Resolver: Return configured value
    Resolver->>Dirs: Resolve secured and asset paths
    Dirs-->>Resolver: Return local paths
    Resolver-->>Runner: Return resolved argument vector
```

The module is therefore complementary to the client services that install, run, update, or manage tools. Those services remain responsible for lifecycle and process operations; this module only makes command parameters concrete for the current client and tool agent.

## Security Considerations

The resolver can place a shared secret directly into a command argument through `${client.openframeSecret}`. Callers should treat the returned vector as sensitive and avoid logging it before or after process creation. The token path is derived from the secured directory rather than exposed as an embedded token value, allowing commands that support file-based credentials to read the shared token from its managed location.

The module does not validate whether a command is trusted or whether an argument is safe for a shell. Consumers should pass the returned strings using an argument-preserving process API rather than concatenating them into a shell command.

## Operational Characteristics

- Resolution is synchronous and returns an owned vector.
- Configuration lookups for the server host and machine ID are lazy with respect to placeholder usage.
- Asset placeholders are resolved per argument and may occur multiple times.
- Asset existence checking is asynchronous and stops at the first missing path.
- No network operation is performed by this module.
- No command process is launched by this module.
- The resolver is cloneable, so it can be stored or passed into client components that require shared service configuration.

## Example Transformation

The following example illustrates the substitution contract. The exact asset path is platform- and configuration-dependent, so it is shown symbolically.

```text
Input arguments:
  --endpoint=${client.serverUrl}/agent
  --machine=${client.machineId}
  --token-file=${client.openframeTokenPath}
  --secret=${client.openframeSecret}
  --helper=${client.assetPath.helper}

Resolved arguments:
  --endpoint=https://configured-server.example
  --machine=machine-identifier-from-agent-configuration
  --token-file=<secured-directory>/shared-token-file
  --secret=<shared-token-key>
  --helper=<tool-agent-asset-directory>/helper
```

The resolver performs string replacement inside each argument. It does not split arguments, normalize unrelated text, or remove unresolved placeholder text that does not match one of the supported forms.

## Maintenance Notes

When changing this module, preserve the following contracts:

- Keep the tool agent identifier in the asset-path calculation so identical asset names from different tools cannot be conflated.
- Keep fixed-placeholder replacement independent from asset-placeholder replacement.
- Preserve argument order and cardinality.
- Continue propagating configuration errors from `process` rather than silently substituting an empty value when a required lookup fails.
- Update the asset regular expression and documentation together if the placeholder syntax changes.
- Treat changes to the shared-token constants as compatibility-sensitive because command definitions may depend on their current names.

The authoritative implementation and its surrounding type definitions are maintained in the linked OpenFrame OSS Library source file.
