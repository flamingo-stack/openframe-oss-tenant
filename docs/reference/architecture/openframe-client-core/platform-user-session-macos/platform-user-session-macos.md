# Platform User Session Macos

## Overview

The Platform User Session Macos module provides macOS-specific user-session and process-launching primitives for the OpenFrame client. It identifies the regular user associated with `/dev/console`, determines whether that user’s graphical session is ready, checks whether an executable is already running, and launches an executable in the console user’s context.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client included in OpenFrame OSS Tenant. Its source is [`macos.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/user_session/macos.rs). The library artifact represented by this code is `openframe_agent_lib` version `v0.0.5`.

## Purpose And Scope

The Platform User Session Macos module bridges privileged or service-oriented client processes and the interactive macOS desktop session. Its responsibilities are deliberately narrow:

- Resolve the current console user and numeric user ID.
- Reject login-window, root, and underscore-prefixed system accounts as interactive users.
- Detect whether the Dock and Finder processes indicate a usable graphical session.
- Detect an existing process by matching its executable path through `pgrep`.
- Launch applications and executables as the console user.
- Prefer `launchctl asuser` and fall back to `sudo -u` when the preferred launch path fails.

The module does not manage user authentication, create accounts, install services, or persist session state. It also does not provide a general multi-user session abstraction: on macOS, it treats the console owner as the relevant graphical session user.

## Position In The Client

The module belongs to the `platform.user_session.macos` area of the OpenFrame client core. It is a platform adapter used by higher-level client services that need to start or inspect user-facing applications while the client itself may be running as a service.

```mermaid
flowchart LR
    ClientService["OpenFrame Client Service"] --> SessionAdapter["Platform User Session Macos"]
    SessionAdapter --> Console["/dev/console"]
    SessionAdapter --> ProcessTools["stat, id, pgrep"]
    SessionAdapter --> Launchctl["launchctl asuser"]
    SessionAdapter --> Sudo["sudo -u fallback"]
    Launchctl --> Desktop["macOS Graphical Session"]
    Sudo --> Desktop
```

## Architecture Overview

The implementation is a small, stateless functional adapter with one public data structure and five public operations:

- `ConsoleUser` carries the resolved username and UID.
- `get_console_user` obtains the console owner and validates that it is a regular login user.
- `is_gui_session_ready` checks for both Dock and Finder under a specified UID.
- `is_process_running` checks for a matching running process.
- `launch_as_user` validates the executable and coordinates the launch strategy.

The launch operation delegates to private helpers for application bundles, ordinary executables, and fallback execution. Tokio is used for asynchronous process spawning, while synchronous standard-library commands are used for quick console-user and GUI checks.

```mermaid
flowchart TD
    Resolve["get_console_user"] --> Stat["stat /dev/console"]
    Stat --> Validate["Validate regular login user"]
    Validate --> Id["id -u username"]
    Id --> ConsoleUser["ConsoleUser username and UID"]
    Ready["is_gui_session_ready"] --> PgrepDesktop["pgrep Dock and Finder"]
    Running["is_process_running"] --> PgrepProcess["pgrep executable path"]
    Launch["launch_as_user"] --> Exists["Executable exists"]
    Exists --> Preferred["launchctl asuser"]
    Preferred --> Bundle[".app bundle via open -g -a"]
    Preferred --> Executable["Non-bundle executable"]
    Preferred --> Fallback["sudo -u username"]
```

## Public API

### ConsoleUser

`ConsoleUser` is a cloneable, debuggable value containing:

| Field | Type | Meaning |
| --- | --- | --- |
| `username` | `String` | The regular account owning `/dev/console`. |
| `uid` | `u32` | The numeric user ID returned by `id -u`. |

The structure is returned only after both console-owner validation and UID parsing succeed.

### get_console_user

`get_console_user() -> Option<ConsoleUser>` resolves the user currently associated with the physical console.

The operation runs:

1. `stat -f %Su /dev/console` to obtain the console owner.
2. `is_login_user` to reject empty names, `root`, and names beginning with `_`.
3. `id -u username` to resolve the numeric UID.
4. A `ConsoleUser` construction when all steps succeed.

Command failures, invalid UTF-8-to-value conversion, invalid usernames, and UID parse failures result in `None`. Successful resolution is logged with the username and UID. Rejected owners are logged as warnings.

A macOS login window may own the console as `root`, and Setup Assistant may use an underscore-prefixed system account. Both cases intentionally produce no console user.

### is_gui_session_ready

`is_gui_session_ready(uid: u32) -> bool` checks whether both `Dock` and `Finder` are running for the supplied UID. It invokes `pgrep -u UID -x Dock` and `pgrep -u UID -x Finder`, returning `true` only when both commands succeed.

This is a readiness heuristic rather than a full WindowServer or session-state query. A missing process, failed command, or non-success exit status makes the result `false`.

### is_process_running

`is_process_running(executable_path: &str) -> bool` invokes `pgrep -f executable_path` asynchronously. A successful `pgrep` status means a matching process exists. When a process is found, the matching PIDs are logged.

The argument is passed as a `pgrep` pattern rather than being interpreted by a shell. Callers should therefore provide a stable executable-path pattern and account for `pgrep -f` matching the complete command line.

### launch_as_user

`launch_as_user(executable: &str, args: &[String], user: &ConsoleUser) -> Result<tokio::process::Child>` starts a process in the console user’s context.

Before launching, it verifies that the executable path exists. It then attempts `launchctl asuser` and falls back to `sudo -u` if the preferred route returns an error. The returned child owns piped standard output and standard error, allowing the caller to supervise or collect process output.

An absent executable produces an error immediately and does not invoke either launch strategy.

## Launch Strategy

### Application Bundles

If the executable path is located inside an ancestor whose name ends in `.app`, the module extracts that ancestor as the application bundle path. It launches the bundle with:

```bash
launchctl asuser UID open -g -a APP_PATH
```

When arguments are present, it appends `--args` followed by the supplied argument list. The `-g` option prevents the daemon launch from stealing focus. The implementation intentionally omits `-n`, allowing a normal `open` operation to coalesce with an instance that is already starting.

### Non-Bundle Executables

For paths that are not inside an application bundle, the module launches the executable directly:

```bash
launchctl asuser UID EXECUTABLE ARGUMENTS
```

Both bundle and non-bundle launches use Tokio’s process API and pipe standard output and standard error.

### Fallback Launch

If `launchctl asuser` cannot spawn successfully, the module logs a warning and tries:

```bash
sudo -u USERNAME EXECUTABLE ARGUMENTS
```

The fallback uses the resolved username rather than the UID. It is a process-launch fallback only; the module does not attempt to merge or reinterpret errors from the preferred and fallback paths.

```mermaid
flowchart TD
    Start["Launch request"] --> Check["Executable exists?"]
    Check -->|"No"| Error["Return error"]
    Check -->|"Yes"| BundleCheck["Path contains .app ancestor?"]
    BundleCheck -->|"Yes"| AppLaunch["launchctl asuser with open -g -a"]
    BundleCheck -->|"No"| DirectLaunch["launchctl asuser with executable"]
    AppLaunch --> Result["Return child"]
    DirectLaunch --> Result
    AppLaunch -->|"Spawn failure"| Sudo["sudo -u username"]
    DirectLaunch -->|"Spawn failure"| Sudo
    Sudo --> Result
```

## Console User Resolution Flow

The console-user lookup is intentionally conservative. The owner of `/dev/console` is not automatically treated as an interactive user because macOS can assign that device to system identities during boot, the login window, or Setup Assistant.

```mermaid
sequenceDiagram
    participant Client as Client Service
    participant Mac as macOS
    participant Stat as stat
    participant Id as id
    Client->>Mac: get_console_user
    Mac->>Stat: stat -f %Su /dev/console
    Stat-->>Mac: Console owner
    Mac->>Mac: Reject root or underscore-prefixed account
    Mac->>Id: id -u username
    Id-->>Mac: Numeric UID
    Mac-->>Client: ConsoleUser or None
```

## Process And Session Readiness

The module separates three related but distinct questions:

1. **Who is the interactive user?** `get_console_user` answers this through `/dev/console`.
2. **Is the desktop ready?** `is_gui_session_ready` requires both Dock and Finder for a UID.
3. **Is a target already running?** `is_process_running` searches the process list using the executable path.

This separation lets callers avoid launching a duplicate application and avoid launching too early during login. The module does not itself sequence these checks; callers decide whether to resolve the user, wait for GUI readiness, check liveness, and then launch.

## Error Handling And Observability

The module uses `anyhow::Result` for asynchronous launch operations and `Option` for best-effort discovery operations.

- Missing executables fail fast with an explicit error.
- `launchctl` failures are logged as warnings before fallback to `sudo`.
- Successful launches log the selected mechanism and child process ID when available.
- Console-user discovery logs successful resolution and warns when the console owner is not a regular login user.
- Process detection logs matching PIDs only when a process is found.
- Discovery commands that cannot execute generally return `None` or `false` rather than propagating an error.

This distinction reflects the expected use: user and process discovery are probes, while launching a requested executable is an actionable operation that must report failure.

## Security And Operational Considerations

- The module executes operating-system commands by argument vectors, not through a shell, which avoids shell parsing of supplied arguments.
- `launch_as_user` depends on the caller having sufficient authority to use `launchctl asuser` or `sudo -u`.
- The executable path is checked for existence, but this is not a complete authorization or integrity check. Callers remain responsible for selecting trusted executable paths.
- `pgrep -f` uses pattern matching over the full command line. A broad path or pattern can match more than one process.
- `open -g` avoids moving focus to a newly launched application, which is important when the client is operating as a background service.
- The module identifies one console user at a time. It is not intended to coordinate multiple simultaneous graphical accounts.

## Integration Guidance

A typical higher-level flow is:

1. Call `get_console_user`.
2. If no regular console user exists, defer the user-facing operation.
3. Call `is_gui_session_ready` with the resolved UID when desktop readiness matters.
4. Call `is_process_running` before starting a long-lived or GUI application.
5. Call `launch_as_user` with the executable, arguments, and resolved `ConsoleUser`.
6. Supervise the returned Tokio child and capture its piped output as required by the caller.

The module should remain macOS-specific. Platform-neutral services should depend on an abstraction or dispatch to the corresponding platform implementation rather than invoking macOS commands directly.

## Testing Surface

The source declares a platform-local test module through `macos_tests.rs`. The provided implementation does not expose the test cases in this module, so behavior that depends on actual `/dev/console`, `stat`, `id`, `pgrep`, `launchctl`, `open`, or `sudo` should be validated in a macOS environment or through controlled command-boundary tests.

Important scenarios include:

- Root or underscore-prefixed console owners.
- A regular console user with a valid UID.
- Missing or invalid console-owner output.
- A GUI session with Dock and Finder both present.
- A GUI session missing either process.
- An executable outside an application bundle.
- An executable nested inside a `.app` bundle.
- An existing process match and a non-match.
- `launchctl asuser` success, failure, and `sudo -u` fallback.
- Argument forwarding for both bundle and non-bundle launches.

## Dependencies And Ownership

The Platform User Session Macos module is supplied by the OpenFrame OSS Library and assembled into the OpenFrame client runtime. The tenant repository consumes the library’s `openframe_agent_lib` artifact; the module itself is not implemented in the tenant repository.

The direct operating-system dependencies are macOS command-line facilities:

| Facility | Use |
| --- | --- |
| `/dev/console` | Identify the account associated with the physical console. |
| `stat` | Read the console owner name. |
| `id` | Convert the username to a numeric UID. |
| `pgrep` | Check GUI processes and executable-path liveness. |
| `launchctl` | Launch in the target user’s launch/session context. |
| `open` | Open `.app` bundles without taking focus. |
| `sudo` | Fallback user-context launch mechanism. |

The module uses Rust standard-library process and filesystem APIs for synchronous probes, Tokio process APIs for asynchronous child creation, `anyhow` for launch errors and context, and `tracing` for operational logs.

## Source Reference

- [OpenFrame OSS Library macOS user-session implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/user_session/macos.rs)
