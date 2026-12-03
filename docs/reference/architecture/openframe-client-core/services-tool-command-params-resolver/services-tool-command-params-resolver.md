# Services Tool Command Params Resolver

The Services Tool Command Params Resolver module prepares installed-tool command arguments for execution on an OpenFrame client. It converts client-specific placeholders into runtime values such as the tenant server URL, the OpenFrame shared-token name, the secured token-file path, the machine identifier, and tool asset paths.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library. In this repository, it runs as part of the `openframe-client` client service. The source of truth for the implementation is [`tool_command_params_resolver.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_command_params_resolver.rs).

## Responsibilities

The Services Tool Command Params Resolver has two closely related responsibilities:

- Resolve command-line placeholders immediately before a tool is launched.
- Detect whether a tool references an asset that has not yet been downloaded or installed.

It does not execute commands, download assets, persist tool records, or validate arbitrary command syntax. Those responsibilities remain with the surrounding tool execution, installation, and tool-record services.

## Position in the Client Architecture

The resolver sits between persisted tool metadata and the process that eventually executes a tool. A tool record supplies command arguments and its `tool_agent_id`; configuration services supply client identity and endpoint values; the directory manager supplies secured and asset paths.

```mermaid
flowchart LR
    ToolRecord["Installed tool metadata"] --> Resolver["Services Tool Command Params Resolver"]
    InitialConfig["Initial configuration"] --> Resolver
    AgentConfig["Agent configuration"] --> Resolver
    Directories["Directory manager"] --> Resolver
    SharedToken["Shared-token constants"] --> Resolver
    Resolver --> ResolvedArgs["Resolved command arguments"]
    Resolver --> MissingAsset["Missing asset path or none"]
    ResolvedArgs --> Executor["Tool execution service"]
```

The implementation belongs to the upstream OpenFrame OSS Library, pinned by this repository through the `openframe_agent_lib` dependency. The tenant repository supplies the runtime environment and client deployment, while the library supplies the resolver behavior.

## Core Components

### `ToolCommandParamsResolver`

`ToolCommandParamsResolver` is a cloneable service object containing three dependencies:

- `DirectoryManager`, used to construct the secured shared-token path and tool asset paths.
- `InitialConfigurationService`, used to obtain the configured server host.
- `AgentConfigurationService`, used to obtain the machine identifier.

The resolver is intentionally state-light. It does not maintain a cache of resolved values; each call reads the configuration required by the placeholders present in the command arguments.

### `new`

`new` constructs a resolver from the directory, initial-configuration, and agent-configuration services. It stores those services without transforming their values.

### `process`

`process` accepts a tool-agent identifier and a vector of command arguments, then returns a new vector with supported placeholders replaced. The input vector is consumed and transformed in argument order.

Its signature is conceptually:

```rust
fn process(
    &self,
    tool_agent_id: &str,
    command_args: Vec<String>,
) -> anyhow::Result<Vec<String>>
```

The result is fallible because resolving the server URL or machine identifier can fail when the corresponding configuration service cannot read or provide its value.

### `missing_command_asset`

`missing_command_asset` inspects an `InstalledTool` asynchronously and returns the first missing asset path, or `None` when all referenced assets are present.

Its signature is conceptually:

```rust
async fn missing_command_asset(
    &self,
    tool: &InstalledTool,
) -> Option<std::path::PathBuf>
```

The method checks both `tool_agent_id_command_args` and `run_command_args`. It does not inspect uninstallation arguments or the tool's general asset list unless those assets are referenced by one of the two command-argument vectors.

## Supported Placeholders

The resolver recognizes the following exact standard placeholders:

| Placeholder | Replacement | Source and behavior |
| --- | --- | --- |
| `${client.serverUrl}` | `https://` followed by the configured server host | Read from `InitialConfigurationService::get_server_url`; read only when the placeholder is present. |
| `${client.openframeSecret}` | The shared-token key constant | Replaced with `openframe_common::auth::shared_token::KEY`. |
| `${client.openframeTokenPath}` | The filesystem path to the shared-token file | Built from `DirectoryManager::secured_dir()` and `shared_token::FILE_NAME`. |
| `${client.machineId}` | The client machine identifier | Read from `AgentConfigurationService::get_machine_id`; read only when the placeholder is present. |
| `${client.assetPath.<asset-name>}` | The resolved path for a tool asset | `<asset-name>` is captured by the asset-placeholder regular expression and resolved for the supplied tool-agent identifier. |

The asset placeholder uses the exact `assetPath` spelling shown above. Text that resembles a different placeholder, such as `assetsPath`, is not matched by the implementation.

Unknown placeholders are left unchanged. Supported placeholders can occur inside larger arguments, and multiple occurrences are replaced because the implementation applies string replacement to each argument.

## Resolution Flow

```mermaid
flowchart TD
    Start["Receive tool-agent ID and command arguments"] --> Detect["Detect standard placeholders"]
    Detect --> Server{{"Server URL used?"}}
    Server -->|"yes"| ReadServer["Read configured server host and prefix https://"]
    Server -->|"no"| NoServer["Skip server configuration read"]
    ReadServer --> Standard["Replace standard placeholders"]
    NoServer --> Standard
    Standard --> Token["Build secured shared-token path"]
    Token --> Machine{{"Machine ID used?"}}
    Machine -->|"yes"| ReadMachine["Read machine identifier"]
    Machine -->|"no"| NoMachine["Skip machine configuration read"]
    ReadMachine --> Assets["Replace asset-path placeholders"]
    NoMachine --> Assets
    Assets --> Result["Return resolved arguments"]
```

The implementation first checks whether server URL and machine ID placeholders occur anywhere in the argument vector. This avoids unnecessary configuration reads. It then maps each argument through standard replacements and a second pass for dynamic asset paths.

The shared-token path is built for every `process` call, even when no token-path placeholder is present. This path is a local filesystem value; the resolver does not read the token file or expose its contents.

## Asset Path Handling

### Placeholder Matching

Dynamic asset placeholders are matched by a lazily initialized regular expression equivalent to:

```text
${client.assetPath.<one or more characters other than }>
```

The captured asset name is passed to `DirectoryManager::get_asset_path` together with the current `tool_agent_id` and the directory-manager flag used by the implementation. Every matching occurrence in an argument is replaced.

### Missing-Asset Detection

The missing-asset check follows this process:

```mermaid
flowchart TD
    Begin["Inspect installed tool"] --> Collect["Scan tool-agent and run command arguments"]
    Collect --> Match["Extract asset placeholders"]
    Match --> Build["Build each tool asset path"]
    Build --> Present{{"Artifact present?"}}
    Present -->|"no"| ReturnPath["Return first missing path"]
    Present -->|"yes"| More{{"More asset paths?"}}
    More -->|"yes"| Build
    More -->|"no"| ReturnNone["Return none"]
```

The method preserves discovery order: tool-agent command arguments are scanned first, followed by run command arguments, and each argument is scanned from left to right by the regular-expression iterator. Duplicate references are checked independently. The first path reported as absent ends the search.

Presence is delegated to `DirectoryManager::tool_artifact_present`. The resolver therefore does not duplicate platform-specific artifact checks or decide how an asset should be repaired. A caller can use the returned path to coordinate installation or downloading through the appropriate tool-installation workflow.

## Detailed Processing Semantics

For each call to `process`:

1. A local `uses` predicate searches every argument for a requested placeholder.
2. If `${client.serverUrl}` is used, the configured server host is read and prefixed with `https://`.
3. If `${client.machineId}` is used, the machine ID is read from agent configuration.
4. A token path is constructed from the secured directory and shared-token filename.
5. Each argument replaces the four standard placeholders.
6. Each transformed argument is scanned for `${client.assetPath.<asset-name>}` occurrences.
7. Each asset occurrence is replaced with the path returned by the directory manager.
8. The transformed vector is returned in its original order.

The replacement operations are textual. The resolver does not split shell expressions, quote arguments, escape path separators, or interpret operating-system-specific command syntax. Callers must therefore store command arguments as separate strings when that is required by the eventual executor.

## Error and Edge-Case Behavior

- Configuration failures from `get_server_url` or `get_machine_id` are propagated through `anyhow::Result`; the method does not return partially resolved arguments.
- Server URL and machine ID reads are conditional on placeholder usage.
- The server replacement always adds `https://` to the value returned by initial configuration. The configured value is therefore expected to be a host or server value in the format expected by the client configuration contract.
- The shared-token secret replacement inserts the shared-token key identifier, not the secret value stored in the token file.
- The shared-token path is returned as a lossy UTF-8 string using `PathBuf::to_string_lossy`.
- Asset paths also use lossy UTF-8 conversion before insertion into command arguments.
- An argument without supported placeholders is returned unchanged.
- A missing asset check returns `None` when no matching asset is missing, including when neither command-argument vector contains an asset placeholder.
- Asset presence checks are asynchronous, allowing the directory manager to perform filesystem or platform operations without blocking the caller's async runtime.

## Integration With Neighboring Client Services

The resolver is most closely related to the following client subsystems:

- Tool execution uses the output of `process` as the command argument vector supplied to the platform executor.
- Tool installation and asset-download flows can use `missing_command_asset` before starting a command that depends on a referenced asset.
- Installed-tool state supplies the tool-agent identifier and the command-argument vectors examined by the resolver.
- Initial configuration supplies the server host used for client-facing command parameters.
- Agent configuration supplies the machine identifier used for tool integrations.
- Directory management centralizes secured locations and per-tool asset locations, keeping platform-specific path rules outside the resolver.
- Shared-token authentication defines the token key constant and token filename used by the standard replacements.

These relationships describe runtime responsibilities rather than additional implementations in this module. The resolver coordinates values from those services but does not own their persistence, authentication, installation, or process-lifecycle behavior.

## Security Considerations

The `${client.openframeSecret}` name can be misleading if treated as a credential value. The implementation substitutes the shared-token key constant, while `${client.openframeTokenPath}` supplies a path to the secured token file. Command consumers must protect both the resolved argument list and the secured directory because command-line arguments and diagnostic logs may expose values to other processes or operators.

The resolver itself does not log resolved arguments, validate access permissions, or redact values. Logging and execution layers should avoid recording complete resolved command lines when they may contain authentication-related parameters.

## Operational Guidance

When adding or changing a command template:

1. Use the exact placeholder spelling from the supported-placeholder table.
2. Use `${client.assetPath.<asset-name>}` for tool-local assets that are resolved relative to the tool agent.
3. Ensure the referenced asset is made present by the installation workflow before execution.
4. Treat the returned command arguments as already tokenized arguments, not as a shell script.
5. Test both the normal resolution path and the missing-asset path.
6. Verify that diagnostics do not print resolved token paths or authentication-related arguments unnecessarily.

When troubleshooting a command, first determine whether the placeholder is standard, dynamic, or unsupported. Then verify the relevant configuration service and directory-manager paths. An unchanged placeholder generally indicates a spelling or pattern mismatch rather than a configuration read failure.

## Source and Version Context

This documentation describes the implementation in the OpenFrame OSS Library source revision referenced above. This tenant repository consumes the library's `openframe_agent_lib` artifact at version `v0.0.5`; behavior can change when that upstream artifact or source revision changes.
