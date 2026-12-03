# Tool Url Params Resolver

The Tool Url Params Resolver module expands the client server URL placeholder in tool-related URL paths. It is a small, synchronous service in the OpenFrame client runtime that obtains the configured server URL and substitutes it into an input path before the path is used by a downstream tool or client operation.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs as part of the OpenFrame client. Its source is [Tool Url Params Resolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_url_params_resolver.rs).

## Purpose And Scope

Tool definitions can contain URLs that are portable across environments by using the `${client.serverUrl}` placeholder. The Tool Url Params Resolver turns that logical URL into a concrete URL using the server URL stored by the Initial Configuration Service.

The module has three responsibilities:

- Hold an `InitialConfigurationService` instance.
- Read the configured server URL for each resolution request.
- Replace every occurrence of `${client.serverUrl}` in the supplied string.

It does not perform HTTP requests, validate URL syntax, persist configuration, or resolve any placeholders other than `${client.serverUrl}`.

## Module Context

The module belongs to the OpenFrame client service layer. It depends directly on the Initial Configuration Service, whose `get_server_url` operation is the source of the configured server endpoint. The resolver is therefore a boundary between persisted client configuration and URL-bearing tool operations.

```mermaid
flowchart LR
    ToolOperation["Tool Operation"] --> Resolver["Tool Url Params Resolver"]
    Resolver --> InitialConfig["Initial Configuration Service"]
    InitialConfig --> ServerUrl["Configured Server URL"]
    Resolver --> ResolvedUrl["Resolved URL Path"]
```

The implementation is part of the `openframe-client-core` module in the OpenFrame OSS Library. In this repository, that library is consumed as the `openframe_agent_lib` Cargo dependency at version `v0.0.5`; the client runtime assembles the library services into the tenant-facing OpenFrame client.

## Architecture

`ToolUrlParamsResolver` is a lightweight value-bearing service. It stores a cloneable Initial Configuration Service and exposes a constructor plus one operation method.

```mermaid
classDiagram
    class ToolUrlParamsResolver {
        +InitialConfigurationService initial_configuration_service
        -SERVER_URL_PLACEHOLDER: string
        +new(initial_configuration_service) ToolUrlParamsResolver
        +process(url_path: string) Result~string~
    }

    class InitialConfigurationService {
        +get_server_url() Result~string~
    }

    ToolUrlParamsResolver --> InitialConfigurationService : reads configured URL
```

### Core Components

#### `ToolUrlParamsResolver`

The `ToolUrlParamsResolver` struct owns the configuration-service handle required to resolve URLs. It derives `Clone`, allowing the service to be copied into components that need to resolve tool URLs without introducing shared mutable state in the resolver itself.

#### `new`

`new` accepts an `InitialConfigurationService` and stores it in a new resolver instance. Construction does not read configuration and does not perform validation.

#### `process`

`process` accepts a string slice named `url_path` and returns `anyhow::Result<String>`:

1. It calls `InitialConfigurationService::get_server_url`.
2. If configuration retrieval fails, it returns that error.
3. If retrieval succeeds, it replaces `${client.serverUrl}` with the returned server URL.
4. It returns the resulting owned string.

The replacement uses Rust string replacement semantics, so all occurrences of the placeholder are replaced, not only the first occurrence.

## Resolution Flow

```mermaid
sequenceDiagram
    participant Caller as Tool Caller
    participant Resolver as Tool Url Params Resolver
    participant Config as Initial Configuration Service

    Caller->>Resolver: process(url_path)
    Resolver->>Config: get_server_url()
    Config-->>Resolver: server URL or error
    alt Configuration is available
        Resolver-->>Caller: URL with placeholders replaced
    else Configuration retrieval fails
        Resolver-->>Caller: Propagated error
    end
```

## Data Flow

The resolver transforms one input string using one configuration value. No intermediate data model is introduced.

```mermaid
flowchart TD
    Input["Input URL Path"] --> Detect["Find ${client.serverUrl} Placeholder"]
    Config["Initial Configuration Service"] --> Read["Read Server URL"]
    Read --> Replace["Replace All Placeholder Occurrences"]
    Detect --> Replace
    Replace --> Output["Resolved URL Path"]
    Read -->|"Failure"| Error["Return Configuration Error"]
```

For example, an input such as `${client.serverUrl}/api/tools` is conceptually transformed into `https://tenant.example/api/tools` when the configured server URL is `https://tenant.example`. The resolver does not add or remove path separators, so callers and configuration must agree on whether the server URL ends with `/`.

## Behavioral Contract

### Successful Resolution

When the Initial Configuration Service returns a server URL, `process` returns a new `String` containing the input with every `${client.serverUrl}` occurrence replaced by that value.

If the placeholder is absent, the input is returned as an equivalent owned string. This makes the method safe for URL paths that are already absolute or do not require environment-specific expansion.

### Configuration Failure

If `get_server_url` returns an error, `process` stops before replacement and propagates the error through `anyhow::Result`. The resolver does not provide a fallback URL and does not silently return the original path.

### Replacement Semantics

The placeholder is defined as the exact string `${client.serverUrl}`. Matching is literal and case-sensitive. Similar strings, including `${client.serverurl}` or `${client.serverUrl }`, are not resolved.

The implementation performs textual replacement rather than URL parsing. Consequently, it can resolve the placeholder wherever it appears in the supplied string, but it does not normalize schemes, hosts, ports, query parameters, or fragments.

## Integration With Client Services

The resolver is adjacent to several client services that manage tool lifecycle and communication. The most relevant integration points are:

- The Initial Configuration Service supplies the server URL and owns the configured client endpoint.
- The Tool API Client is responsible for tool asset retrieval and is a likely consumer of resolved tool URL data when a tool operation requires a concrete endpoint.
- Tool installation, update, and connection services manage tool lifecycle but are not implemented by this resolver.
- The NATS connection and message publisher services handle asynchronous client messaging and are outside the resolver's synchronous substitution path.

These relationships establish a narrow design boundary: configuration retrieval belongs to the Initial Configuration Service, while placeholder expansion belongs to the Tool Url Params Resolver.

```mermaid
flowchart TD
    Configuration["Initial Configuration Service"] --> Resolver["Tool Url Params Resolver"]
    Resolver --> ToolApi["Tool API Client"]
    ToolApi --> Assets["Tool Assets or Endpoints"]
    ToolInstall["Tool Installation Service"] --> Assets
    ToolUpdate["Tool Agent Update Service"] --> Assets
```

## Error And Edge-Case Handling

The implementation intentionally leaves several concerns to its callers:

- **Missing configuration:** returned as an error from `process`.
- **Empty configured server URL:** accepted as returned by the configuration service. Replacement may produce a relative or malformed result, depending on the input.
- **Trailing slash differences:** not normalized. A server URL ending in `/` combined with a path beginning in `/` can produce a double slash.
- **Multiple placeholders:** all exact matches are replaced.
- **No placeholder:** the original content is preserved in a new owned string.
- **Malformed URL text:** not parsed or rejected by this module.
- **Credentials or secrets in the input:** not redacted or transformed; callers should avoid passing sensitive values in URL strings unless that is explicitly required.

## Lifecycle And Performance

The resolver has no internal mutable state beyond its stored configuration-service value. Each call obtains the current server URL from the Initial Configuration Service, so the result reflects configuration available at call time rather than a server URL cached during construction.

Resolution is synchronous and performs one configuration lookup followed by string replacement. Its memory cost is proportional to the output string length because the result is returned as an owned `String`. It does not create background tasks, open network connections, write files, or publish messages.

## Testing Considerations

Tests for this module should focus on the observable contract:

1. A normal placeholder is replaced with the configured server URL.
2. Multiple placeholders are all replaced.
3. An input without the placeholder remains unchanged.
4. Placeholder matching is case-sensitive and literal.
5. Configuration errors are propagated to the caller.
6. Server URLs with and without trailing slashes preserve the implementation's textual behavior.
7. Empty server URLs are handled according to the configuration service's returned value rather than being silently replaced with a default.

Because the resolver delegates configuration access, tests can isolate replacement behavior with a controlled Initial Configuration Service and separately verify error propagation.

## Operational Guidance

When defining tool URLs:

- Use `${client.serverUrl}` only when the URL should follow the client's configured OpenFrame server.
- Keep path separators consistent between the configured server URL and the suffix supplied to the resolver.
- Treat the resolved value as text until a downstream component performs any required URL validation.
- Handle the `anyhow::Result` error before attempting a network or tool operation.
- Do not assume that constructing the resolver validates configuration; validation occurs only when `process` calls `get_server_url`.

## Source And Ownership

The module is implemented in the OpenFrame OSS Library and consumed by this repository through the OpenFrame client artifact. The source implementation and its defining symbols are:

- `ToolUrlParamsResolver`
- `ToolUrlParamsResolver::new`
- `ToolUrlParamsResolver::process`

For the authoritative implementation, see the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_url_params_resolver.rs).
