# Cli Entrypoint

The Cli Entrypoint module is the command-line boundary for the OpenFrame client. It parses user and service-manager arguments, initializes the Tokio runtime used by asynchronous handlers, selects the requested operation, and delegates execution to the command-specific modules in the OpenFrame client library.

The implementation is provided by the `openframe_agent_lib` artifact consumed by this repository. Its source is [`clients/openframe-client/src/cli.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/cli.rs).

## Purpose And Scope

Cli Entrypoint has four primary responsibilities:

- Configure the process console before command execution.
- Parse the `openframe-client` command line with `clap`.
- Create one Tokio runtime for asynchronous command handlers.
- Dispatch each command to the corresponding client subsystem.

It is intentionally a thin orchestration layer. Installation, authentication, health checks, service control, permissions, and uninstallation are implemented by the command modules declared at the top of `cli.rs`.

## Position In The Client

The client binary is used in two modes:

1. **Interactive or administrative mode**, where an operator invokes commands such as `install`, `auth`, `doctor`, or `uninstall`.
2. **Service-managed mode**, where a platform service manager starts the hidden `run-as-service` command, or the client starts its legacy behavior when no subcommand is supplied.

The command line therefore connects platform startup concerns with the long-running client agent and its installation lifecycle.

```mermaid
flowchart LR
    User["Operator or Service Manager"] --> Console["Console Configuration"]
    Console --> Parser["Clap Parser"]
    Parser --> Runtime["Tokio Runtime"]
    Runtime --> Dispatch["Command Dispatch"]
    Dispatch --> Install["Install"]
    Dispatch --> Auth["Auth"]
    Dispatch --> Doctor["Doctor"]
    Dispatch --> Uninstall["Uninstall"]
    Dispatch --> Service["Run As Service"]
    Dispatch --> Permissions["Check Permissions"]
    Dispatch --> Restart["Restart Service"]
    Dispatch --> Legacy["Legacy Agent Mode"]
```

## Architecture Overview

The module is organized around a private `Commands` enum and a public `run` function.

- `Cli` is the top-level parser and contains an optional `Commands` value.
- `InstallArgs` represents the shared installation and tenant-authentication options.
- `Commands` defines the supported subcommands and marks operational commands that should remain hidden from normal help output.
- `run` performs process setup, parsing, runtime creation, and dispatch.
- The command modules own the actual side effects.

```mermaid
flowchart TD
    Entry["run()"] --> Console["platform::configure_console()"]
    Console --> Parse["Cli::parse()"]
    Parse --> Runtime["Runtime::new()"]
    Runtime --> Match["Match Commands"]
    Match --> InstallHandler["install::run()"]
    Match --> AuthHandler["auth::run()"]
    Match --> DoctorHandler["healthcheck::run()"]
    Match --> UninstallHandler["uninstall::run()"]
    Match --> AgentHandler["agent::run_as_service()"]
    Match --> PermissionHandler["permissions::run()"]
    Match --> RestartHandler["restart::run()"]
    Match --> LegacyHandler["agent::run_legacy()"]
```

## Command Model

### Visible Commands

| Command | Purpose | Arguments or behavior |
| --- | --- | --- |
| `install` | Install the OpenFrame client as a system service. | Accepts `InstallArgs`. |
| `auth` | Authenticate an already installed client with its tenant. | Accepts `InstallArgs`; intended as the second step after a parameterless installation. |
| `doctor` | Run an environment health check using the installed agent configuration. | Takes no command-specific arguments. |
| `uninstall` | Remove the OpenFrame client service. | Takes no command-specific arguments. |

### Hidden Operational Commands

| Command | Purpose | Visibility |
| --- | --- | --- |
| `run-as-service` | Start the client under the operating system service manager. | Hidden from normal CLI help. |
| `check-permissions` | Check whether the current process has required permissions. | Hidden from normal CLI help. |
| `restart-service` | Stop and start the client service, typically to apply feature flags. | Hidden from normal CLI help and exposed through the `RESTART_SERVICE_SUBCOMMAND` constant. |

When no command is supplied, `run` selects `agent::run_legacy(&rt)`. This preserves the client’s legacy startup path rather than treating an empty command line as an error.

## Installation And Authentication Arguments

`InstallArgs` is shared by `install` and `auth`. The `to_params` method converts parsed command-line values into `InstallConfigParams`, which is the configuration model used by the installation-initial-configuration service.

| Option | Internal field | Meaning |
| --- | --- | --- |
| `--serverUrl` | `server_url` | Tenant or server URL used during setup. |
| `--initialKey` | `initial_key` | Initial enrollment key. |
| `--logKey` | `log_key` | Log-stream key. When omitted, the key can be fetched after registration. |
| `--orgId` | `org_id` | Organization identifier. |
| `--userId` | `user_id` | User identifier. |
| `--tag` | `tags` | Repeated device tags. |
| `--remote-access-mode` | `remote_access_mode` | Remote-access mode applied after registration; parsed as a `RemoteAccessMode` enum. |
| `--localMode` | `local_mode` | Enables local mode when the `local-mode` Cargo feature is compiled in. |

The `local_mode` field is deliberately normalized in `to_params`: it carries the parsed flag when the feature is enabled and is always `false` in builds without that feature. This keeps the downstream parameter shape stable across feature configurations.

```mermaid
flowchart LR
    Args["InstallArgs"] --> Convert["InstallArgs::to_params()"]
    Convert --> Params["InstallConfigParams"]
    Params --> Install["Installation Configuration Service"]
    Params --> Auth["Authentication Flow"]
    Tags["Repeated --tag values"] --> Args
    Mode["RemoteAccessMode"] --> Args
```

## Dispatch Behavior

The `run` function executes the following sequence:

1. Calls `crate::platform::configure_console()` so console behavior is prepared for the current platform.
2. Calls `Cli::parse()`, which reads process arguments and terminates through `clap` behavior for invalid input or help/version requests.
3. Creates a Tokio `Runtime` with `Runtime::new()`.
4. Matches the parsed command.
5. Delegates to the selected handler, passing the runtime to asynchronous operations.
6. Returns `Ok(())` after dispatch in the shown implementation.

```mermaid
sequenceDiagram
    participant Process as Client Process
    participant Cli as Cli Entrypoint
    participant Clap as Clap Parser
    participant Tokio as Tokio Runtime
    participant Handler as Command Handler

    Process->>Cli: run()
    Cli->>Cli: Configure console
    Cli->>Clap: Parse arguments
    Clap-->>Cli: Cli with optional command
    Cli->>Tokio: Create runtime
    Tokio-->>Cli: Runtime
    Cli->>Handler: Dispatch selected command
    Handler-->>Cli: Complete command work
    Cli-->>Process: Return success result
```

## Command Interaction Details

### Install

`install::run(args, &rt)` receives the parsed installation options and the shared runtime. The command is responsible for turning the options into installation configuration, registering or configuring the client, and installing it as a system service. The entrypoint does not perform validation or persistence itself.

### Auth

`auth::run(args, &rt)` uses the same argument structure as installation. This supports the documented two-step flow in which a parameterless installation is followed by tenant authentication.

### Doctor

`healthcheck::run(&rt)` runs an environment check using configuration already present in the installed agent. The CLI file imports doctor result and remediation types because the health-check path can also support automatic healing in the broader module implementation.

### Uninstall

`uninstall::run(&rt)` handles removal of the client service. The entrypoint only selects the operation and supplies the runtime.

### Service Startup And Legacy Startup

`agent::run_as_service()` is selected explicitly by the hidden service-manager command. If no command is present, `agent::run_legacy(&rt)` is selected instead. These are distinct startup paths: one is an explicit service invocation, while the other preserves compatibility with the historical no-subcommand invocation.

### Permissions

`permissions::run()` performs the hidden permission check. It does not receive the Tokio runtime because the command is dispatched as a synchronous operation in this layer.

### Restart Service

`restart::run(&rt)` handles the hidden `restart-service` command. The named constant prevents the command string from being duplicated and documents that the command is used by the client when a service restart is required.

## Runtime And Error Boundaries

The entrypoint has two explicit setup operations that can fail before command dispatch:

- `Cli::parse()` handles malformed arguments, help, and version output through `clap`.
- `Runtime::new()?` propagates failure to construct the Tokio runtime through the `anyhow::Result` returned by `run`.

The displayed implementation invokes each selected handler and then returns `Ok(())`. Consequently, command-specific error handling and process termination policy belong to the delegated modules rather than to the `match` statement itself. Changes to handler return types or error propagation should be reviewed carefully because adding `?` would change the entrypoint’s observable failure behavior.

## Logging And Healing Helpers

The file also defines private helper functions used by the CLI implementation and its health-check path:

- `init_logging()` initializes normal logging and exits the process with status `1` if initialization fails.
- `init_file_logging()` initializes file-only logging and applies the same fail-fast policy.
- `heal_if_needed(results, rt)` checks for pending doctor remediations, runs asynchronous healing through the supplied runtime, and prints the outcomes.
- `print_heal_outcomes(heals)` renders each remediation as fixed or failed. The currently recognized remediation label is `WebView2 Runtime install`.

The healing flow is deliberately conditional. If `pending(results)` is empty, no user-facing healing message is printed and no asynchronous healing work is started.

```mermaid
flowchart TD
    Results["Doctor Check Results"] --> Pending["Find Pending Remediations"]
    Pending --> Decision{{"Pending fixes?"}}
    Decision -->|"No"| Return["Return Without Healing"]
    Decision -->|"Yes"| Notice["Print Automatic Fix Notice"]
    Notice --> Heal["Run Healing Through Tokio"]
    Heal --> Outcomes["Print Heal Outcomes"]
    Outcomes --> Done["Continue Command Flow"]
```

Although these helpers are in the CLI source file, they are adapters around the doctor and logging modules. They do not implement logging backends, health-check logic, or remediation logic themselves.

## Dependencies And Integration Points

The module’s direct integration points are:

- `crate::platform::configure_console` for platform-specific console preparation.
- `crate::installation_initial_config_service::InstallConfigParams` for normalized installation parameters.
- `crate::models::RemoteAccessMode` for typed remote-access selection.
- `crate::doctor` and `crate::doctor::healing` for health-check results, remediation selection, and automatic fixes.
- `crate::logging` for process and file logging initialization.
- `tokio::runtime::Runtime` for asynchronous command handlers.
- `clap` for parser, argument, and subcommand definitions.
- `anyhow::Result` for the public entrypoint result type.

At the repository level, this code is assembled from the OpenFrame OSS Library’s `openframe_agent_lib` artifact. The tenant repository publishes the `openframe_client` Cargo artifact, while the Rust source shown here is maintained in the library repository. The entrypoint should therefore be treated as an integration boundary whose behavior depends on the version of the library selected by the client build.

## Process Flows

### Parameterless Startup

```mermaid
flowchart LR
    Start["openframe-client"] --> NoCommand["No Subcommand"]
    NoCommand --> Legacy["agent::run_legacy()"]
    Legacy --> Client["Legacy Client Startup"]
```

### Administrative Command

```mermaid
flowchart LR
    Start["openframe-client command"] --> Parse["Parse Command"]
    Parse --> Build["Build Runtime"]
    Build --> Select["Select Handler"]
    Select --> Work["Handler Performs Operation"]
    Work --> Exit["Entrypoint Completes"]
```

### Service-Manager Invocation

```mermaid
flowchart LR
    Manager["Operating System Service Manager"] --> Binary["openframe-client run-as-service"]
    Binary --> Parse["Parse Hidden Command"]
    Parse --> Service["agent::run_as_service()"]
    Service --> LongRunning["Client Service Lifecycle"]
```

## Operational Considerations

- Use the visible commands for operator workflows; hidden commands are implementation hooks for service management and internal lifecycle operations.
- Keep option spelling stable because the public flags use camel-case names such as `--serverUrl`, `--initialKey`, `--logKey`, `--orgId`, and `--userId`.
- Treat `--tag` as repeatable input rather than a single comma-separated value.
- Preserve the feature-gated behavior of `--localMode` when changing installation arguments.
- Pass the existing runtime into handlers rather than creating additional runtimes inside the entrypoint.
- Keep automatic healing conditional on pending remediations to avoid unnecessary work during successful health checks.
- When changing command names, update both the `Commands` definition and any service-manager or updater integration that invokes hidden commands.

## Testing Considerations

The source includes a test module through `cli_tests.rs`. Tests for this module should focus on observable command-line behavior and dispatch contracts, including:

- Parsing each visible command.
- Parsing hidden command names used by service management.
- Defaulting to legacy startup when no command is supplied.
- Mapping all installation options into `InstallConfigParams`.
- Preserving repeated tags and typed remote-access modes.
- Verifying feature-dependent handling of local mode.
- Handling runtime-construction failures and command-specific failure behavior.
- Confirming that healing is skipped when no remediation is pending.

## API Reference

### `run() -> anyhow::Result<()>`

Public entrypoint for the OpenFrame client command line. It configures the console, parses arguments, creates a Tokio runtime, dispatches the selected command, and returns the entrypoint result.

### `RESTART_SERVICE_SUBCOMMAND`

Public string constant whose value is `restart-service`. It is used as the canonical external name for the hidden service restart command.

### `InstallArgs::to_params()`

Private conversion from parsed CLI options to `InstallConfigParams`. It clones user-supplied values, preserves repeated tags, carries the selected remote-access mode, and normalizes local-mode behavior according to the compiled feature set.

### `init_logging()` And `init_file_logging()`

Private fail-fast adapters around the client logging subsystem. They report initialization errors to standard error and terminate the process with exit code `1`.

### `heal_if_needed()` And `print_heal_outcomes()`

Private doctor-healing presentation helpers. The first detects pending remediations and runs them on the Tokio runtime; the second converts remediation outcomes into concise console messages.

## Source And Ownership

The implementation documented here belongs to the OpenFrame OSS Library rather than to a local Java or Kubernetes service in the tenant repository. The tenant’s OpenFrame client packaging and runtime integration consume that library implementation. Consult the linked source file for exact signatures and implementation changes when updating this documentation.
