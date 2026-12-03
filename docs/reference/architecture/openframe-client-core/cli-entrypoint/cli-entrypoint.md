# Cli Entrypoint

The Cli Entrypoint module is the command-line boundary for the OpenFrame client. It parses process arguments, configures the console, creates the Tokio runtime used by asynchronous commands, and dispatches each supported command to the corresponding client operation. It also contains shared logging and doctor-healing helpers used by the CLI implementation.

The module is implemented by `run` in the OpenFrame OSS Library's `clients/openframe-client/src/cli.rs`. The library artifact is consumed by this repository's OpenFrame client application.

## Purpose and Responsibilities

The Cli Entrypoint module is responsible for:

- Defining the executable name, version, author metadata, and command-line grammar.
- Translating installation arguments into `InstallConfigParams`.
- Supporting installation, authentication, health checks, uninstallation, service execution, permission checks, and service restart operations.
- Configuring the platform console before argument parsing.
- Creating one Tokio runtime for command handlers that require asynchronous execution.
- Preserving the legacy behavior of running the client when no subcommand is supplied.
- Providing logging initialization and automatic doctor-healing helpers for CLI flows.

It is intentionally a dispatcher rather than a business-logic layer. The command-specific modules own the details of installation, authentication, health checks, service management, permissions, restart, and uninstallation.

## Source And Ownership

The implementation is supplied by the `openframe_agent_lib` Cargo artifact from OpenFrame OSS Library version `v0.0.5` as recorded by the repository ecosystem metadata.

Source: [OpenFrame OSS Library `cli.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/cli.rs)

The OpenFrame OSS Tenant repository packages the resulting client as the `openframe-client` service image. The CLI itself is therefore a runtime entrypoint for the client process, not an HTTP endpoint or a server-side Spring module.

## Architecture Overview

The module sits between the operating-system process invocation and the client subsystems that perform each operation.

```mermaid
flowchart TD
    Process["Operating System Process"] --> Console["Platform Console Configuration"]
    Console --> Parser["Clap Argument Parser"]
    Parser --> Runtime["Tokio Runtime"]
    Runtime --> Dispatcher["CLI Dispatcher"]
    Dispatcher --> Install["Install Handler"]
    Dispatcher --> Auth["Auth Handler"]
    Dispatcher --> Doctor["Healthcheck Handler"]
    Dispatcher --> Uninstall["Uninstall Handler"]
    Dispatcher --> Service["Service Runner"]
    Dispatcher --> Permissions["Permission Handler"]
    Dispatcher --> Restart["Restart Handler"]
    Dispatcher --> Legacy["Legacy Agent Runner"]
```

### Component Responsibilities

| Component | Responsibility | Invocation |
| --- | --- | --- |
| `Cli` | Defines the top-level parser and optional subcommand | Internal parser state |
| `InstallArgs` | Captures install and authentication parameters | `install` and `auth` commands |
| `Commands` | Enumerates supported operations | Parsed by `Cli` |
| `run` | Configures the console, parses arguments, creates the runtime, and dispatches | Public entrypoint |
| `install::run` | Performs installation | `install` |
| `auth::run` | Authenticates an installed client | `auth` |
| `healthcheck::run` | Runs the environment doctor flow | `doctor` |
| `uninstall::run` | Removes the client service | `uninstall` |
| `agent::run_as_service` | Starts the client under a service manager | Hidden `run-as-service` |
| `agent::run_legacy` | Runs the legacy no-subcommand path | No command |
| `permissions::run` | Checks required process permissions | Hidden `check-permissions` |
| `restart::run` | Stops and starts the client service | Hidden `restart-service` |

The handler implementations are separate from the dispatcher. This separation keeps command parsing stable while allowing service, installation, and diagnostic behavior to evolve independently.

## Command Model

The parser uses Clap's `Parser`, `Args`, and `Subcommand` derives. The top-level command is optional, which is significant: invoking the executable without a subcommand does not produce a usage error. Instead, it enters the legacy agent path.

```mermaid
flowchart LR
    Invocation["Client Invocation"] --> HasCommand{"Subcommand Present?"}
    HasCommand -->|"Yes"| Known["Parse Commands"]
    HasCommand -->|"No"| Legacy["Run Legacy Agent"]
    Known --> Install["Install"]
    Known --> Auth["Auth"]
    Known --> Doctor["Doctor"]
    Known --> Uninstall["Uninstall"]
    Known --> RunService["Run As Service"]
    Known --> CheckPermissions["Check Permissions"]
    Known --> Restart["Restart Service"]
```

The visible commands are:

| Command | Visibility | Purpose |
| --- | --- | --- |
| `install` | Public | Installs the OpenFrame client as a system service. |
| `auth` | Public | Authenticates an installed client with its tenant, typically after a parameterless install. |
| `uninstall` | Public | Uninstalls the OpenFrame client service. |
| `doctor` | Public | Runs an environment health check using the installed agent configuration. |
| `run-as-service` | Hidden | Runs the client as directed by the service manager. |
| `check-permissions` | Hidden | Checks whether the current process has required permissions. |
| `restart-service` | Hidden | Stops and starts the service so changes such as feature flags can take effect. |

The hidden commands remain part of the parser because service managers and internal client flows invoke them directly. They are not intended as the primary user-facing interface.

## Installation And Authentication Arguments

`InstallArgs` is shared by `install` and `auth`. Its `to_params` method copies parsed values into `InstallConfigParams`, preserving the command-line representation as the installation configuration service's input.

| CLI option | Stored field | Meaning |
| --- | --- | --- |
| `--serverUrl` | `server_url` | Tenant or server URL used by the client. |
| `--initialKey` | `initial_key` | Initial key used during setup or authentication. |
| `--logKey` | `log_key` | Log-stream key. When absent, the key can be fetched after registration. |
| `--localMode` | `local_mode` | Enables local mode when the `local-mode` feature is compiled in. |
| `--orgId` | `org_id` | Organization identifier. |
| `--userId` | `user_id` | User identifier. |
| `--tag` | `tags` | Repeated device tags. |
| `--remote-access-mode` | `remote_access_mode` | Remote-access mode to apply after device registration. Clap validates it as a `RemoteAccessMode` value. |

`--tag` is represented as a vector, so callers can provide the option more than once. The local-mode field is compile-time conditional: builds without the `local-mode` feature always pass `false` to `InstallConfigParams`.

```mermaid
flowchart TD
    Args["InstallArgs"] --> Copy["Clone Parsed Values"]
    Copy --> Params["InstallConfigParams"]
    Params --> InstallFlow["Installation Or Authentication Flow"]
    Tags["Repeated --tag Options"] --> Params
    Mode["Remote Access Mode"] --> Params
```

## Runtime And Dispatch Flow

The public `run` function performs a consistent sequence:

1. Calls `crate::platform::configure_console()` so console behavior is prepared for the host platform.
2. Calls `Cli::parse()` to read and validate process arguments.
3. Creates a Tokio runtime with `Runtime::new()`.
4. Matches the parsed command.
5. Passes the runtime to asynchronous handlers, or invokes synchronous handlers directly where appropriate.
6. Returns `Ok(())` after the selected handler returns.

The runtime is created before command dispatch even for commands whose visible handler does not require asynchronous work. This gives the dispatch boundary one consistent runtime contract and allows the service and diagnostic paths to call asynchronous operations.

```mermaid
sequenceDiagram
    participant OS as Operating System
    participant CLI as Cli Entrypoint
    participant Clap as Clap Parser
    participant RT as Tokio Runtime
    participant Handler as Command Handler

    OS->>CLI: Invoke executable
    CLI->>CLI: Configure platform console
    CLI->>Clap: Parse arguments
    Clap-->>CLI: Parsed command or no command
    CLI->>RT: Create runtime
    CLI->>Handler: Dispatch selected operation
    Handler-->>CLI: Return result
    CLI-->>OS: Return success or error
```

## Error And Exit Behavior

`run` returns `anyhow::Result<()>`. The command handlers' errors therefore propagate through the entrypoint to the executable caller rather than being converted into command-specific result types in this module.

The logging helpers have a different failure policy:

- `init_logging` calls `crate::logging::init(None, None)`.
- `init_file_logging` calls `crate::logging::init_file_only(None, None)`.
- If either initialization call fails, the helper writes an error to standard error and terminates the process with exit code `1`.

This distinction is deliberate. A command operation can return an error to its caller, while failure to initialize required logging is treated as fatal by the helper functions.

## Doctor Healing Support

The module includes helpers that support automatic remediation after diagnostic checks:

- `heal_if_needed` checks whether any `CheckResult` contains a pending remediation.
- If no remediation is pending, it returns without output or asynchronous work.
- If remediation is pending, it prints a progress message, runs `crate::doctor::healing::heal` on the Tokio runtime, and prints each result.
- `print_heal_outcomes` currently maps `Remediation::InstallWebview2` to a human-readable label.
- A healed remediation is reported with `[+]`; a failed remediation is reported with `[x]` and the associated error.

```mermaid
flowchart TD
    Results["Doctor Check Results"] --> Pending["Find Pending Remediations"]
    Pending -->|"None"| Return["Return Without Healing"]
    Pending -->|"One Or More"| Start["Print Healing Notice"]
    Start --> Heal["Run Healing On Tokio Runtime"]
    Heal --> Outcomes["Print Healing Outcomes"]
    Outcomes --> Fixed["Healed"]
    Outcomes --> Failed["Failed With Error"]
```

The provided entrypoint code does not define the individual diagnostic checks or the remediation implementation. Those responsibilities remain in the doctor and healing subsystems; this module coordinates their use and presents concise command-line feedback.

## Legacy And Service Execution

The optional command design supports two operational modes:

- **Managed mode:** a service manager invokes the hidden `run-as-service` command, which delegates to `agent::run_as_service()`.
- **Legacy mode:** an invocation without a subcommand delegates to `agent::run_legacy(&rt)`.

This preserves compatibility with existing client installations while exposing explicit commands for installation, authentication, diagnostics, and lifecycle operations.

## Configuration And Dependency Boundaries

The module depends on the following boundaries:

- **Platform boundary:** `crate::platform::configure_console()` prepares host-specific console behavior.
- **Installation boundary:** `InstallConfigParams` receives normalized install and auth arguments.
- **Doctor boundary:** `CheckResult`, `Remediation`, `HealOutcome`, and `HealResult` represent diagnostics and remediation outcomes.
- **Logging boundary:** `crate::logging::init` and `crate::logging::init_file_only` own logging setup.
- **Runtime boundary:** Tokio supplies the executor used by asynchronous handlers.
- **Command boundaries:** the private `agent`, `auth`, `healthcheck`, `install`, `permissions`, `restart`, and `uninstall` modules implement the selected operation.

```mermaid
flowchart LR
    Entrypoint["Cli Entrypoint"] --> Platform["Platform Console"]
    Entrypoint --> Config["Install Configuration"]
    Entrypoint --> Doctor["Doctor And Healing"]
    Entrypoint --> Logging["Logging"]
    Entrypoint --> Tokio["Tokio Runtime"]
    Entrypoint --> Commands["Command Implementations"]
```

## Operational Considerations

- Use `install` for a new service installation and `auth` when a previously parameterless installation needs tenant authentication.
- Treat `run-as-service`, `check-permissions`, and `restart-service` as internal integration commands because Clap hides them from normal help output.
- Preserve the no-subcommand behavior when changing the parser; removing the optional command would break the legacy agent path.
- Keep option names stable because installation automation depends on the camel-case spellings such as `--serverUrl` and `--initialKey`.
- When adding a new remediation variant, update the label mapping in `print_heal_outcomes` so command-line output remains understandable.
- When changing asynchronous handler behavior, keep the single runtime creation and dispatch contract in mind.

## Summary

Cli Entrypoint is the OpenFrame client's process-level adapter. It turns command-line input into typed command arguments, establishes the runtime and console environment, and delegates execution to the appropriate client subsystem. Its most important compatibility behavior is the optional subcommand: explicit commands support modern lifecycle operations, while an empty command line continues to launch the legacy client agent.
