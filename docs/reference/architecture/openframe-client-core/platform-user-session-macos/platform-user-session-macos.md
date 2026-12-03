# Platform User Session Macos

Platform User Session Macos provides the macOS-specific process and session primitives used by the OpenFrame client when it must interact with the currently logged-in graphical user. It identifies the console owner, checks whether the graphical desktop is ready, detects duplicate processes, and launches executables or application bundles in the user context.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the `openframe-client` component of OpenFrame OSS Tenant. Its source is [macos.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/user_session/macos.rs).

## Purpose and Scope

The module solves a platform boundary problem: the OpenFrame client can run as a service or privileged process, while GUI applications must be started for the regular macOS console user. It centralizes the following concerns:

- Discovering the regular user associated with `/dev/console`.
- Resolving that user's numeric UID for `launchctl` operations.
- Distinguishing a usable login account from `root`, setup accounts, and empty results.
- Checking whether the Dock and Finder indicate that the GUI session is ready.
- Checking process liveness before launching a GUI tool or client application.
- Launching `.app` bundles without taking focus, with a fallback for ordinary executables.
- Falling back from `launchctl asuser` to `sudo -u` when the preferred launch path fails.

The module does not manage user authentication, create macOS accounts, install services, or persist session state. Those responsibilities remain with the surrounding client services and platform modules.

## Position in the OpenFrame Client

Platform User Session Macos belongs to the platform layer of `openframe-client-core`, which is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. Higher-level services can use it when a tool, updater, or GUI application must run in the interactive desktop session rather than in the service's own context.

```mermaid
flowchart LR
    ClientService["OpenFrame Client Service"] --> SessionModule["Platform User Session Macos"]
    SessionModule --> Console["macOS Console"]
    SessionModule --> Launchctl["launchctl asuser"]
    SessionModule --> Sudo["sudo -u fallback"]
    SessionModule --> Gui["Interactive GUI Process"]
    SessionModule --> ProcessTable["macOS Process Table"]
```

The module is complementary to, rather than a replacement for, the client service and tool-runner layers. A caller is responsible for deciding when a GUI launch is needed, supplying the executable and arguments, and handling the returned child process.

## Architecture Overview

The implementation is intentionally small and separates discovery, readiness checks, liveness checks, and launch strategy.

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> Discovery["Console User Discovery"]
    Caller --> Readiness["GUI Session Readiness"]
    Caller --> Liveness["Process Liveness"]
    Caller --> Launch["User-Context Launch"]
    Discovery --> ConsoleUser["ConsoleUser: Username and UID"]
    Launch --> BundleDetect["Application Bundle Detection"]
    BundleDetect --> BundleLaunch["launchctl asuser + open -g"]
    BundleDetect --> ExecutableLaunch["launchctl asuser + executable"]
    BundleLaunch --> SudoFallback["sudo -u Fallback"]
    ExecutableLaunch --> SudoFallback
```

## Core Data Type

### ConsoleUser

`ConsoleUser` is a cloneable, debuggable value containing:

- `username`: the regular account name discovered from `/dev/console`.
- `uid`: the numeric user ID obtained from `id -u`.

The UID is required by `launchctl asuser`, while the username is required by the fallback `sudo -u` path. Keeping both values in one structure prevents callers from having to repeat account discovery between launch strategies.

## Console User Discovery

### get_console_user

`get_console_user` returns an optional `ConsoleUser` and performs two operating-system queries:

1. It invokes `stat -f %Su /dev/console` to obtain the owner of the console device.
2. It invokes `id -u <username>` to resolve the account's numeric UID.

The function returns `None` when a command cannot be started, command output cannot be parsed, or the console owner is not considered a regular login user. Successful discovery is logged with the username and UID.

The regular-user filter is deliberately conservative. The implementation rejects:

- An empty username.
- `root`.
- Names beginning with `_`, which represent system accounts and can occur while macOS is in Setup Assistant.

This means the login window and Setup Assistant do not produce a usable `ConsoleUser`. The caller must treat `None` as “do not launch into a regular user's GUI session.”

```mermaid
flowchart TD
    Start["Read /dev/console Owner"] --> Valid{{"Regular Login User?"}}
    Valid -->|"No"| NoneResult["Return None"]
    Valid -->|"Yes"| ReadUid["Run id -u"]
    ReadUid --> Parsed{{"UID Parsed?"}}
    Parsed -->|"No"| NoneResult
    Parsed -->|"Yes"| UserResult["Return ConsoleUser"]
```

### Account Home Helpers

The source also contains internal helpers for enumerating home folders below `/Users`:

- `user_homes` starts the scan at `/Users`.
- `homes_under` reads directory entries, excludes `Shared`, hidden entries, non-login names, and non-directory entries.
- `is_login_user` implements the regular-account rule shared by console discovery and home-folder filtering.

These helpers are crate-private and are not part of the public launch API. They provide a consistent interpretation of regular user accounts for macOS-specific code in the same crate.

## GUI Session Readiness

### is_gui_session_ready

`is_gui_session_ready` checks whether both `Dock` and `Finder` are running for the supplied UID. It invokes `pgrep -u <uid> -x <process>` once for each process and requires both commands to report success.

The result is `false` if either process is absent or if a `pgrep` invocation fails. This check is a readiness signal, not a complete guarantee that every GUI service or application is available. It indicates that the primary desktop session has started sufficiently for a user-context GUI launch to be reasonable.

```mermaid
flowchart LR
    UserUid["Console User UID"] --> DockCheck["pgrep Dock"]
    UserUid --> FinderCheck["pgrep Finder"]
    DockCheck --> Ready{{"Dock and Finder Present?"}}
    FinderCheck --> Ready
    Ready -->|"Yes"| ReadyResult["GUI Session Ready"]
    Ready -->|"No"| NotReady["GUI Session Not Ready"]
```

## Process Liveness

### is_process_running

`is_process_running` uses asynchronous `pgrep -f <executable_path>` to determine whether a process matching the supplied path is already running.

- A successful `pgrep` status returns `true`.
- Matching PIDs are logged when a process is found.
- Command execution errors return `false`.

The `-f` match operates on the full process command line. Callers should therefore pass a sufficiently specific executable path and should perform any required race-sensitive recheck immediately before launching. The function is a point-in-time observation and does not reserve the process name or prevent another process from starting concurrently.

## User-Context Launching

### launch_as_user

`launch_as_user` is the public asynchronous launch entry point. It accepts:

- `executable`: an executable path, potentially located inside a `.app` bundle.
- `args`: arguments to pass to the launched process.
- `user`: the previously resolved `ConsoleUser`.

The function first verifies that the executable path exists. If it does not, it returns an error without attempting either launch strategy.

It then tries `launchctl asuser` and falls back to `sudo -u` if the preferred strategy fails. Both strategies return a Tokio child process with stdout and stderr piped to the parent. This allows higher-level code to await or inspect the launched process and retain control over its lifecycle.

```mermaid
flowchart TD
    Input["Executable, Arguments, ConsoleUser"] --> Exists{{"Executable Exists?"}}
    Exists -->|"No"| Error["Return Error"]
    Exists -->|"Yes"| Launchctl["Try launchctl asuser"]
    Launchctl --> Success{{"Spawn Succeeded?"}}
    Success -->|"Yes"| Child["Return Tokio Child"]
    Success -->|"No"| Fallback["Try sudo -u Username"]
    Fallback --> FallbackSuccess{{"Spawn Succeeded?"}}
    FallbackSuccess -->|"Yes"| Child
    FallbackSuccess -->|"No"| LaunchError["Return Launch Error"]
```

### Application Bundle Handling

`extract_app_bundle_path` walks the executable path and its ancestors. The first ancestor whose name ends with `.app` is treated as the application bundle path.

For a bundle, `launch_via_launchctl` constructs an `open` command under the target user's launch session:

- `open -g -a <app-path>` launches the application without bringing it to the foreground or stealing focus.
- `--args` is appended only when caller arguments are present.
- The function intentionally does not use `-n`; a normal `open` invocation can coalesce onto an instance that is still starting, and liveness is expected to be checked immediately before launch.

For a non-bundle executable, the module invokes the executable directly through `launchctl asuser <uid>`. This supports command-line programs and binaries that are not packaged as macOS applications.

### Fallback Launch

When `launchctl asuser` cannot spawn the process, `launch_as_user` logs a warning and invokes `sudo -u <username> <executable>`. The fallback uses the username rather than the UID and preserves the supplied argument list.

The fallback is an availability measure, not an equivalence guarantee. Environment setup, launch-session integration, application activation, and permission behavior can differ between `launchctl asuser` and `sudo -u`. Callers should treat the returned child as the source of truth for whether the selected launch path completed successfully.

## End-to-End Interaction Flow

A typical GUI launch sequence combines the module's public operations with caller-side coordination:

```mermaid
sequenceDiagram
    participant Service as OpenFrame Client Service
    participant Session as Platform User Session Macos
    participant OS as macOS Commands
    participant App as GUI Application
    Service->>Session: get_console_user()
    Session->>OS: stat /dev/console
    OS-->>Session: username
    Session->>OS: id -u username
    OS-->>Session: uid
    Session-->>Service: ConsoleUser
    Service->>Session: is_gui_session_ready(uid)
    Session->>OS: pgrep Dock and Finder
    OS-->>Session: readiness status
    Session-->>Service: ready or not ready
    Service->>Session: is_process_running(executable)
    Session->>OS: pgrep -f executable
    OS-->>Session: liveness status
    Service->>Session: launch_as_user(executable, args, user)
    Session->>OS: launchctl asuser
    OS-->>Session: child process
    Session->>App: open bundle or execute binary
    App-->>Service: process output through child pipes
```

The readiness and liveness checks are optional caller-side gates. `launch_as_user` itself validates only that the executable path exists; it does not automatically discover the console user, wait for Finder or Dock, or suppress duplicate launches.

## Error Handling and Observability

The module uses `anyhow::Result` for launch operations and `Option` for console-user discovery:

- Missing executables produce an immediate error containing the path.
- Failed `launchctl` startup is logged at warning level before fallback.
- Failed `sudo` startup is returned as an error with contextual information.
- Discovery failures are represented by `None`, allowing callers to avoid launching when no regular console user is available.
- Successful discovery and process launches are logged at info level.
- Existing process matches include the executable path and matching PIDs in the log message.

Because child stdout and stderr are piped, callers should consume or drain those streams when appropriate. Otherwise, a child that writes enough output can block on a full pipe even though spawning succeeded.

## Security and Platform Considerations

- The module passes the executable and arguments as separate process arguments rather than constructing a shell command string. This avoids shell parsing as part of the launch path.
- The `sudo -u` fallback requires the process environment and host policy to permit that operation. It may fail when privilege delegation is unavailable.
- Console ownership is used as the source of the interactive user. A service should not infer the GUI account from its own process identity.
- Names beginning with `_` and the `root` account are intentionally excluded from regular-user discovery.
- Process matching with `pgrep -f` can match more than one command line if the supplied path is not specific. Callers should use a canonical, specific executable path where possible.
- A successful spawn means the operating system accepted the launch request; it does not necessarily mean the application completed initialization.

## Platform Dependencies

The implementation relies on standard macOS command-line facilities:

| Facility | Use |
| --- | --- |
| `stat` | Reads the owner of `/dev/console`. |
| `/dev/console` | Identifies the active console account. |
| `id` | Resolves a username to a numeric UID. |
| `pgrep` | Checks GUI readiness and process liveness. |
| `launchctl asuser` | Starts a process in the selected user's launch session. |
| `open` | Opens a `.app` bundle without taking focus. |
| `sudo -u` | Fallback for user-context process creation. |

These commands are invoked directly through process APIs. The module does not require a shell, a network service, or a persistent local data store.

## Testing and Maintenance Guidance

The source declares a dedicated `macos_tests` test module, but the supplied component excerpt does not include its test cases. Changes should preserve the observable contracts described here:

- Return no console user for `root`, empty, and underscore-prefixed accounts.
- Ignore `Shared`, hidden entries, system accounts, and non-directory entries when enumerating `/Users` homes.
- Require both Dock and Finder for GUI readiness.
- Return `false` rather than propagating process-query failures from `is_process_running`.
- Reject missing executable paths before invoking launch tools.
- Detect `.app` ancestors even when the supplied path points to an executable nested within the bundle.
- Preserve argument forwarding for both bundle and non-bundle launches.
- Keep the `.app` launch behavior non-foregrounding by retaining `open -g`.
- Preserve the `launchctl`-then-`sudo` fallback order.

When modifying this module, validate behavior on macOS accounts in at least these states: login window, Setup Assistant, a ready desktop session, and a session where one of Dock or Finder has not started. Also test both nested `.app` executable paths and standalone executables.

## Summary

Platform User Session Macos is the OpenFrame client's macOS adapter for interactive-user discovery and GUI process execution. It turns `/dev/console` ownership into a validated `ConsoleUser`, uses Dock and Finder as a practical desktop-readiness signal, checks for existing processes, and launches applications through `launchctl asuser` with a `sudo -u` fallback. The surrounding client services retain responsibility for scheduling, deduplication policy, retries, process supervision, and user-facing error handling.
