# Services Tool Url Params Resolver

The Services Tool Url Params Resolver module resolves the client server URL inside tool-related URL paths. It is implemented by the OpenFrame Client Core Rust library and is used at runtime by the client assembled in OpenFrame OSS Tenant. The resolver reads the configured server URL from `InitialConfigurationService`, replaces the `${client.serverUrl}` placeholder, and returns the resulting path without changing any other text.

## Purpose

The Services Tool Url Params Resolver module provides a small, configuration-backed URL interpolation boundary for tool services. Its responsibilities are intentionally narrow:

- Hold an `InitialConfigurationService` instance.
- Read the configured server URL when processing a path.
- Replace every occurrence of `${client.serverUrl}` with that server URL.
- Propagate configuration lookup failures through `anyhow::Result`.

The module does not perform HTTP requests, validate URL syntax, normalize slashes, or resolve placeholders other than `${client.serverUrl}`.

## Module Context

The module belongs to the `openframe-client-core` artifact in the OpenFrame OSS Library. OpenFrame OSS Tenant consumes the library's `openframe_agent_lib` Cargo artifact at version `v0.0.5`, so this module is library code executed by the tenant's OpenFrame Client rather than a standalone tenant-local service.

The resolver is adjacent to other client service modules, including the Tool API Client, tool connection processing, tool installation, tool execution, and tool run management components. Those neighboring modules own tool lifecycle and communication behavior; this module only transforms URL text before a caller uses it.

```mermaid
flowchart LR
    Config["Initial Configuration Service"] --> Resolver["Services Tool Url Params Resolver"]
    Input["URL Path With Placeholder"] --> Resolver
    Resolver --> Output["Resolved URL Path"]
    Resolver -.-> Error["Configuration Lookup Error"]
```

## Architecture Overview

`ToolUrlParamsResolver` is a cloneable value object containing one dependency:

- `initial_configuration_service: InitialConfigurationService` — the source of the configured server URL.

Its implementation defines one private constant, `SERVER_URL_PLACEHOLDER`, with the value `${client.serverUrl}`. The public constructor stores the configuration service, and the public `process` method performs resolution.

```mermaid
classDiagram
    class InitialConfigurationService {
        +get_server_url() Result~String~
    }
    class ToolUrlParamsResolver {
        -SERVER_URL_PLACEHOLDER: &static str
        +initial_configuration_service: InitialConfigurationService
        +new(initial_configuration_service) ToolUrlParamsResolver
        +process(url_path: &str) Result~String~
    }
    ToolUrlParamsResolver --> InitialConfigurationService : reads server URL
```

## Core Components

### `ToolUrlParamsResolver`

`ToolUrlParamsResolver` is a `Clone`-able struct that owns the configuration service required for resolution. The struct exposes its configuration-service field publicly, while the placeholder constant remains an implementation detail.

### `new`

`new(initial_configuration_service)` constructs a resolver by storing the supplied `InitialConfigurationService`. Construction does not read configuration and therefore does not fail.

### `process`

`process(url_path: &str) -> anyhow::Result<String>` performs the complete operation:

1. Calls `InitialConfigurationService::get_server_url()`.
2. Stops with the returned error if the server URL cannot be read.
3. Replaces all occurrences of `${client.serverUrl}` in `url_path` with the retrieved server URL.
4. Returns a newly allocated `String`.

Because the implementation uses Rust string replacement, an input with no placeholder is returned as an equivalent owned string, and an input with multiple placeholders resolves all of them.

## Processing Flow

```mermaid
flowchart TD
    Start["Receive URL Path"] --> Read["Read Configured Server URL"]
    Read --> Valid["Configuration Read Succeeds?"]
    Valid -->|"No"| Fail["Return Configuration Error"]
    Valid -->|"Yes"| Replace["Replace ${client.serverUrl} Occurrences"]
    Replace --> Return["Return Resolved String"]
```

## Data Flow

The resolver has no persistent state of its own and does not mutate the input. Configuration is read at processing time, not at construction time. This means a resolver can be constructed once and still observes the value returned by the configuration service whenever `process` is called.

```mermaid
sequenceDiagram
    participant Caller
    participant Resolver as Services Tool Url Params Resolver
    participant Config as Initial Configuration Service
    Caller->>Resolver: process(url_path)
    Resolver->>Config: get_server_url()
    Config-->>Resolver: server_url or error
    alt Configuration succeeds
        Resolver-->>Caller: URL with placeholders replaced
    else Configuration fails
        Resolver-->>Caller: anyhow error
    end
```

## Resolution Semantics

| Input condition | Result |
|---|---|
| Input contains `${client.serverUrl}` | Every occurrence is replaced with the configured server URL. |
| Input contains no recognized placeholder | The text is returned unchanged in content. |
| Input contains another placeholder | The other placeholder remains unchanged. |
| Server URL lookup fails | The error is returned and no resolved string is produced. |
| Input is empty | An empty string is returned if configuration lookup succeeds. |

The implementation does not add or remove separators. For example, whether a slash is required between the configured server URL and the remaining path is determined entirely by the input template and configured value.

## Integration With Tool Services

The module tree places this resolver alongside the client’s tool-facing services:

- The **Tool API Client** retrieves tool assets and represents the HTTP-facing client boundary.
- The **Tool Connection** and **Tool Connection Processing Manager** manage tool connection state and processing.
- The **Tool Installation** and **Tool Run Manager** coordinate installation and execution lifecycles.
- The **Tool Command Params Resolver** resolves command-oriented parameters, which is a separate concern from URL placeholder substitution.

The provided implementation does not show direct callers, so the exact call site and the specific URL templates used by those services should be verified in the upstream OpenFrame OSS Library before documenting a more specific invocation path.

```mermaid
flowchart TD
    Client["OpenFrame Client"] --> ToolApi["Tool API Client"]
    Client --> Connection["Tool Connection Services"]
    Client --> Installation["Tool Installation Services"]
    Client --> Runs["Tool Run Manager"]
    ToolApi --> Resolver["Services Tool Url Params Resolver"]
    Connection --> Resolver
    Installation --> Resolver
    Runs --> Resolver
    Resolver --> Config["Initial Configuration Service"]
```

The diagram shows architectural neighbors and a possible integration boundary, not a claim that every listed component directly invokes `process`. The supplied core file establishes the resolver's dependency on `InitialConfigurationService`; it does not establish direct callers among the neighboring modules.

## Error Handling

`process` returns `anyhow::Result<String>`. The resolver does not catch, wrap, log, or classify errors from `get_server_url`. Callers therefore retain responsibility for deciding whether a configuration failure should abort a tool operation, trigger remediation, or be reported through the client’s broader service and logging layers.

Successful replacement itself is infallible at the Rust operation level: `str::replace` produces a new string. URL validity is not checked by this module.

## Lifecycle And State

The resolver is lightweight and synchronous:

- Construction stores a cloneable configuration-service handle.
- Processing performs one configuration read and one string transformation.
- No cache, retry loop, network connection, file write, or background task is created.
- The input `&str` is borrowed only for the duration of the call.
- The returned `String` owns the resolved content.

```mermaid
stateDiagram-v2
    [*] --> Constructed
    Constructed --> Resolving: process called
    Resolving --> Resolved: configuration read succeeds
    Resolving --> Failed: configuration read fails
    Resolved --> [*]
    Failed --> [*]
```

## Configuration Considerations

The server URL is obtained through `InitialConfigurationService::get_server_url()`. Consumers should therefore ensure that initial client configuration has been established before relying on successful resolution. This module does not define where the value is stored, how it is provisioned, or whether it is local or remote; those concerns belong to the Initial Configuration service.

When constructing templates, callers should preserve the exact placeholder spelling `${client.serverUrl}`. Placeholder matching is literal and case-sensitive. A differently cased or differently punctuated token is not recognized.

## Testing And Verification Guidance

Useful verification cases for this module include:

1. A path containing one placeholder resolves to the configured server URL plus the surrounding text.
2. A path containing multiple placeholders replaces each occurrence.
3. A path without the placeholder remains unchanged.
4. An unknown placeholder remains unchanged.
5. An empty path returns an empty string when configuration is available.
6. A configuration lookup error is propagated to the caller.
7. Leading and trailing slashes are preserved exactly as supplied.

These cases test the observable contract without assuming URL normalization behavior that the implementation does not provide.

## Source Reference

The implementation is provided by the OpenFrame OSS Library and is consumed by OpenFrame OSS Tenant through the `openframe_agent_lib` artifact:

- [tool_url_params_resolver.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_url_params_resolver.rs)

The tenant repository publishes the surrounding OpenFrame Client artifacts and packages the client into its deployed service images. The resolver itself remains upstream library code, so changes to its implementation should be coordinated with the pinned library version and the client consumers that supply URL templates.
