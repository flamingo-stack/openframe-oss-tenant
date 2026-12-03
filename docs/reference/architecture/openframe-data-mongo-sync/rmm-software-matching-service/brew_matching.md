# Brew Matching

## Overview

The Brew Matching module is the documentation leaf named `brew_matching` under the OpenFrame data and software-matching hierarchy. The supplied implementation components, however, come from the Rust OpenFrame client library rather than from a Homebrew-specific matcher. They cover client startup, command dispatch, terminal branding, and tenant authentication.

At runtime, these components provide the entry path through which an installed OpenFrame client can be started or administered and the authentication client used to obtain agent tokens. The matching hierarchy supplies the surrounding software-management context, while the supplied code establishes the client-side control and authentication boundary used by that context.

The implementation is assembled from the `openframe_agent_lib` artifact in the OpenFrame OSS Library at version `v0.0.5`. The source files are:

- [`banner.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/banner.rs), which defines terminal branding.
- [`cli.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/cli.rs), which defines command-line parsing and dispatch.
- [`auth_client.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/clients/auth_client.rs), which defines token acquisition and refresh.

## Scope And Responsibilities

The supplied Brew Matching components have three responsibilities:

1. **Client entry and command dispatch** — `cli::run` configures the console, parses the command line, creates a Tokio runtime, and selects the requested client operation.
2. **Authentication** — `AuthClient` sends OAuth client-credential or refresh-token requests to the tenant token endpoint and converts successful responses into `AgentTokenResponse` values.
3. **Operator presentation** — `banner::print` renders the OpenFrame banner using ANSI color sequences.

No Homebrew formula parser, package-name matcher, candidate-ranking algorithm, or package repository lookup is present in the supplied component set. Those concerns should not be inferred from this module’s name alone; the available evidence documents the client boundary that supports the broader software-management flow.

## Architectural Context

Brew Matching sits below the software-matching area of the repository’s module tree. The parent matching service is `rmm-software-matching-service`, with sibling areas for program correlation and package matchers. The supplied implementation is provided by the Rust client artifact and is invoked by the repository’s `clients/openframe-client` runtime.

```mermaid
flowchart TD
    Operator["Operator or Service Manager"] --> Cli["CLI Entry Point"]
    Cli --> Dispatch["Command Dispatch"]
    Dispatch --> Runtime["Tokio Runtime"]
    Dispatch --> Auth["Auth Client"]
    Dispatch --> Operations["Install, Doctor, Restart, or Service Operations"]
    Auth --> TokenEndpoint["Tenant OAuth Token Endpoint"]
    Auth --> TokenResponse["Agent Token Response"]
    Matching["Software Matching Context"] -.-> Operations
```

The dashed relationship is contextual: the supplied files do not show a direct matcher call. They show the client infrastructure through which authenticated client operations can be launched.

## Component Breakdown

### Banner Printing

The `banner::print` function writes a multi-line OpenFrame logo to standard output. It uses three ANSI escape-sequence constants:

- `F` sets the primary foreground color.
- `W` sets bold white text.
- `R` resets terminal formatting.

The function has no arguments, return value, network dependency, or mutable state. It is presentation-only and can be called during interactive client startup without affecting authentication or service behavior.

### CLI Entry Point

The `cli::run` function is the public command-line entry point. Its execution sequence is:

1. Call the platform console configuration hook.
2. Parse the process arguments with `clap`.
3. Create a Tokio runtime.
4. Dispatch the selected command.
5. Return success after the selected handler completes.

The command set includes:

| Command | Visibility | Purpose |
| --- | --- | --- |
| `install` | Public | Install the OpenFrame client as a system service. |
| `auth` | Public | Authenticate an installed client with its tenant. |
| `uninstall` | Public | Remove the OpenFrame client service. |
| `doctor` | Public | Run an environment health check. |
| `run-as-service` | Hidden | Run the client under a service manager. |
| `check-permissions` | Hidden | Check process permissions. |
| `restart-service` | Hidden | Stop and start the client service. |
| No command | Default | Run the legacy agent path. |

`InstallArgs` translates command-line options into `InstallConfigParams`. These options include the server URL, initial key, optional log key, organization and user identifiers, tags, and remote-access mode. The `local-mode` option is compiled conditionally and becomes `false` when that feature is not enabled.

The CLI also contains support functions for logging initialization and automatic healing. The healing path checks doctor results, runs asynchronous remediation, and reports whether WebView2 installation was fixed or failed.

### Authentication Client

`AuthClient` is a cloneable service object containing:

- A `reqwest::Client` for HTTP requests.
- A tenant `base_url`.
- An `Arc<DeactivationService>` used to react to gateway status results.

The constructor, `AuthClient::new`, stores these dependencies without performing I/O. Authentication occurs through two asynchronous methods:

- `authenticate_with_secret(client_id, client_secret)` uses the OAuth `client_credentials` grant.
- `authenticate_with_refresh_token(refresh_token)` uses the `refresh_token` grant.

Both methods post form-encoded data to `{base_url}/clients/oauth/token` with the content type `application/x-www-form-urlencoded`. Successful JSON responses are deserialized into `AgentTokenResponse`.

The secret-based flow includes the response body in its error message for non-success responses. The refresh flow reports the HTTP status without reading the response body. Both flows notify `DeactivationService` through `on_gateway_status` before deciding whether to return an error.

## Authentication Flow

```mermaid
sequenceDiagram
    participant CLI as CLI Entry Point
    participant AC as Auth Client
    participant HTTP as HTTP Client
    participant GW as Tenant OAuth Endpoint
    participant DS as Deactivation Service

    CLI->>AC: Authenticate with secret or refresh token
    AC->>HTTP: POST form data to /clients/oauth/token
    HTTP->>GW: Send OAuth token request
    GW-->>HTTP: HTTP status and JSON response
    HTTP-->>AC: Return response
    AC->>DS: Report gateway status
    alt Successful response
        AC->>AC: Deserialize AgentTokenResponse
        AC-->>CLI: Return token response
    else Failed response
        AC-->>CLI: Return authentication error
    end
```

The endpoint path is constructed by string concatenation. Therefore, the configured base URL must be suitable for appending `/clients/oauth/token`; the supplied implementation does not show URL normalization or endpoint discovery.

## Command Processing Flow

```mermaid
flowchart LR
    Start["Process Start"] --> Console["Configure Console"]
    Console --> Parse["Parse CLI Arguments"]
    Parse --> Runtime["Create Tokio Runtime"]
    Runtime --> Choice{"Command Selected?"}
    Choice -->|"Install"| Install["Install Handler"]
    Choice -->|"Auth"| AuthCommand["Authentication Handler"]
    Choice -->|"Doctor"| Doctor["Health Check Handler"]
    Choice -->|"Uninstall"| Uninstall["Uninstall Handler"]
    Choice -->|"Restart"| Restart["Restart Handler"]
    Choice -->|"Run as service"| Service["Service Handler"]
    Choice -->|"No command"| Legacy["Legacy Agent Handler"]
    AuthCommand --> Result["Return Result"]
    Install --> Result
    Doctor --> Result
    Uninstall --> Result
    Restart --> Result
    Service --> Result
    Legacy --> Result
```

The command parser hides service-oriented commands from normal help output while retaining them for service-manager or internally initiated workflows. The runtime is created once and passed to asynchronous handlers that need it.

## Data And Error Boundaries

### Inputs

The module accepts two categories of input:

- **Process arguments**, parsed into command variants and installation parameters.
- **Authentication credentials**, supplied as client credentials or a refresh token.

Installation tags are represented as a vector, while remote-access mode is parsed as a typed enum. The authentication methods receive owned strings, reducing lifetime coupling between the caller and request construction.

### Outputs

The module produces:

- Console output from the banner and healing-result reporting.
- `InstallConfigParams` for installation handling.
- `AgentTokenResponse` for successful authentication.
- `anyhow::Result` errors for runtime creation, request, status, and JSON-deserialization failures.

### Failure Handling

The authentication client attaches context to transport and JSON parsing failures. HTTP failures are converted into explicit errors after gateway status notification. CLI logging initialization failures are printed to standard error and terminate the process with exit code `1`.

The healing helper does not attempt remediation when no pending results exist. When remediation is needed, it blocks on the asynchronous healing operation using the already-created Tokio runtime and prints one outcome per remediation.

## Integration Points

| Integration point | Role | Evidence in supplied code |
| --- | --- | --- |
| `clap` | Command-line parsing and subcommand modeling | `cli.rs` derives parser and subcommand types. |
| Tokio | Async execution for command handlers and authentication | `cli.rs` creates a runtime; authentication methods are async. |
| `reqwest` | HTTP transport and form/JSON processing | `auth_client.rs` uses `Client`, headers, form data, and JSON deserialization. |
| `DeactivationService` | Gateway-status reaction | Both authentication methods call `on_gateway_status`. |
| `AgentTokenResponse` | Authentication response model | Both authentication methods deserialize this type. |
| `InstallConfigParams` | Installation configuration hand-off | `InstallArgs::to_params` creates it. |
| `RemoteAccessMode` | Typed installation option | `InstallArgs` accepts it as a value-enum argument. |

These types and services are referenced by the supplied source but their definitions were not included in the component set. Their behavior beyond the call sites should therefore be documented from their own modules when those sources are available.

## Operational Considerations

- The tenant base URL must be configured before authentication and must resolve to an endpoint exposing `/clients/oauth/token`.
- Secret-based authentication sends the client secret as form data over the configured HTTP client. Transport security and endpoint configuration are consequently deployment concerns.
- Gateway status is observed before authentication success or failure is returned, allowing deactivation behavior to react to the server response.
- The CLI supports both interactive administration and service-manager execution. Hidden commands should be treated as implementation interfaces rather than stable operator-facing commands.
- Automatic healing currently reports the `InstallWebview2` remediation explicitly. Other remediation types would require corresponding label handling in the CLI helper.

## Traceability

The implementation documented here is supplied by the OpenFrame OSS Library rather than defined locally in the OpenFrame OSS Tenant repository. The authoritative source links are the pinned upstream files listed in the overview. The artifact relationship recorded for this repository is `openframe_agent_lib` version `v0.0.5`.

Because the supplied core components do not include matching rules or package-candidate logic, this document intentionally does not describe a Homebrew matching algorithm. It describes the verified client entry, authentication, and operational support surface associated with the Brew Matching module.
