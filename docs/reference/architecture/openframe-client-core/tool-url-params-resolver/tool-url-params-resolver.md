# Tool Url Params Resolver

The Tool Url Params Resolver module resolves the OpenFrame client server URL inside tool-related URL paths. It is a small service-layer adapter that reads the currently configured server address from the Initial Configuration Service and substitutes the `${client.serverUrl}` placeholder wherever it appears in an input path.

The implementation is supplied by the `openframe_agent_lib` client library in the OpenFrame OSS Library and runs as part of the OpenFrame client. Source: [Tool Url Params Resolver implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_url_params_resolver.rs).

## Purpose And Scope

Tool Url Params Resolver provides one focused operation:

1. Obtain the configured server URL from the Initial Configuration Service.
2. Replace every occurrence of the `${client.serverUrl}` placeholder in a caller-provided URL path.
3. Return the resolved string or propagate the configuration lookup error.

The module does not perform HTTP requests, normalize URL syntax, validate the resulting URL, or persist configuration. Those responsibilities remain outside this resolver.

## Position In The Client Architecture

The module belongs to the OpenFrame client's service layer. It depends on configuration state but has no direct dependency on a network client, tool process, message broker, or operating-system adapter.

```mermaid
flowchart LR
    Caller["Tool URL Consumer"] --> Resolver["Tool Url Params Resolver"]
    Resolver --> Config["Initial Configuration Service"]
    Config --> Stored["Persisted Initial Configuration"]
    Resolver --> Result["Resolved URL Path"]
```

The resolver is constructed with an Initial Configuration Service instance. This keeps configuration access behind the service abstraction and allows the resolver to be cloned when the surrounding client service graph requires cloneable components.

## Core Components

### Tool Url Params Resolver

`ToolUrlParamsResolver` is a cloneable service object containing an `InitialConfigurationService` field. Its only module-specific constant is the placeholder token `${client.serverUrl}`.

### New

`new(initial_configuration_service: InitialConfigurationService) -> ToolUrlParamsResolver` constructs the resolver and stores the supplied configuration service.

Construction does not read configuration. A server URL is requested only when `process` is called.

### Process

`process(&self, url_path: &str) -> anyhow::Result<String>` resolves a URL path as follows:

- Calls `InitialConfigurationService::get_server_url`.
- Replaces all occurrences of `${client.serverUrl}` with the returned server URL.
- Returns an owned `String` containing the result.
- Returns the configuration error unchanged when the server URL cannot be read.

Because the implementation uses string replacement, the input is treated as text. A path with no placeholder is returned as an equivalent copied string, while a path with multiple placeholders receives the same configured server URL at each occurrence.

## Resolution Flow

```mermaid
sequenceDiagram
    participant Consumer as Tool URL Consumer
    participant Resolver as Tool Url Params Resolver
    participant Config as Initial Configuration Service
    participant File as Persisted Configuration
    Consumer->>Resolver: process(url path)
    Resolver->>Config: get_server_url()
    Config->>File: Read initial configuration
    File-->>Config: Configuration data
    Config-->>Resolver: Server URL or error
    alt Server URL available
        Resolver->>Resolver: Replace all placeholder occurrences
        Resolver-->>Consumer: Resolved URL path
    else Configuration read fails
        Resolver-->>Consumer: Propagated error
    end
```

## Data Flow

The input and output are strings, while the configured server URL is obtained from the initial configuration state. The resolver does not mutate either the caller's input or the stored configuration.

```mermaid
flowchart TD
    Input["Input URL Path"] --> Lookup["Read Configured Server URL"]
    Lookup --> Decision{{"Configuration Read Successful?"}}
    Decision -->|"No"| Error["Return Configuration Error"]
    Decision -->|"Yes"| Substitute["Replace Placeholder Occurrences"]
    Substitute --> Output["Return Resolved URL Path"]
```

### Input

`url_path` is an arbitrary string supplied by the caller. It may contain zero, one, or multiple instances of the placeholder. The implementation does not require the placeholder to occupy the complete string.

### Configuration Value

`InitialConfigurationService::get_server_url` loads the initial configuration and returns its `server_host` value. The resolver uses that value exactly as returned.

### Output

The successful result is a new `String`. Every exact occurrence of `${client.serverUrl}` is replaced by the configured server URL. Text that does not match the placeholder remains unchanged.

## Behavioral Characteristics

### Replacement Semantics

Replacement is literal and global for the input string. For example, given a configured server URL of `https://tenant.example.test`, the following transformation occurs:

```text
Input:  ${client.serverUrl}/api/tools/${client.serverUrl}/assets
Output: https://tenant.example.test/api/tools/https://tenant.example.test/assets
```

The example illustrates the string operation only. Callers are responsible for supplying a path shape for which repeated substitution produces a meaningful URL.

### Error Propagation

`process` returns `anyhow::Result<String>`. If `get_server_url` cannot load or parse the initial configuration, `process` does not create a fallback URL and does not return a partially resolved path. It propagates the failure to its caller.

### Evaluation Timing

The server URL is resolved at processing time rather than construction time. A long-lived resolver therefore reads the current configuration whenever `process` runs, subject to the behavior of the Initial Configuration Service.

### Side Effects

The resolver has no direct write side effects. Its operation consists of reading configuration and creating a transformed string.

## Integration Boundaries

The module sits between URL-producing client logic and configuration management:

- **Upstream caller:** supplies a URL path containing a known placeholder.
- **Configuration boundary:** Initial Configuration Service supplies the configured server URL through `get_server_url`.
- **Downstream caller:** receives the resolved string and decides how to use it.
- **Excluded concerns:** transport, authentication, URL parsing, escaping, persistence, and tool lifecycle management.

```mermaid
flowchart LR
    Producer["URL-Producing Client Logic"] -->|"URL path with placeholder"| Resolver["Tool Url Params Resolver"]
    Config["Initial Configuration Service"] -->|"Configured server URL"| Resolver
    Resolver -->|"Resolved string"| Consumer["Tool Operation or Request Builder"]
```

## Configuration And Security Considerations

The resolved server URL is configuration-controlled. Operators and callers should therefore treat the configured server address as trusted deployment input and protect the initial configuration file according to the client installation's permissions model.

The resolver performs no validation or sanitization. In particular, it does not verify the scheme, authority, path boundaries, or trailing slash behavior of the configured value. URL validity and safe composition must be established by the configuration process or by the caller that consumes the result.

The placeholder is a literal application token. It should be written exactly as `${client.serverUrl}` when a caller expects this module to resolve it.

## Failure And Diagnostic Guidance

When resolution fails, investigate the Initial Configuration Service and the initial configuration state rather than the replacement operation itself. Useful checks include:

- Whether the client has completed initial configuration.
- Whether the configured server address is present and readable.
- Whether the configuration file is accessible to the client process.
- Whether configuration parsing or deserialization reported an error.

When resolution succeeds but a resulting URL is unusable, inspect the original path and the configured server URL together. This module intentionally performs textual substitution and does not correct malformed separators or encode values.

## API Summary

| Component | Signature | Responsibility |
|---|---|---|
| `ToolUrlParamsResolver` | `struct ToolUrlParamsResolver` | Holds the configuration service used for resolution. |
| `new` | `new(initial_configuration_service: InitialConfigurationService) -> Self` | Creates a resolver without performing I/O. |
| `process` | `process(&self, url_path: &str) -> anyhow::Result<String>` | Reads the server URL and replaces all placeholder occurrences. |

## Design Summary

Tool Url Params Resolver is intentionally narrow. Its value is the explicit boundary between a URL template and the client's persisted server configuration:

- Configuration lookup is delegated to Initial Configuration Service.
- Substitution is deterministic and literal.
- Configuration failures remain visible to the caller.
- No network or tool lifecycle behavior is hidden inside the resolver.

This design keeps URL parameter resolution reusable while leaving validation, request construction, and operational policy to the surrounding OpenFrame client components.
