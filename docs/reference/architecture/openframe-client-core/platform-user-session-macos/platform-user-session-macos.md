# Platform User Session Macos

The Platform User Session Macos module provides the macOS-specific bridge between the OpenFrame client, the currently logged-in graphical user, and processes that must run inside that user's GUI session. It discovers the console user, checks whether the desktop is ready, avoids duplicate launches, and starts executables or application bundles with a user-owned launch context.

The module is implemented in the upstream OpenFrame OSS Library and is executed by the Rust `openframe-client` supplied to this repository through the `openframe_agent_lib` artifact. The source is [macos.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/user_session/macos.rs).

## Purpose and Scope

Platform User Session Macos addresses a specific service-to-desktop boundary:

- A client service may run outside the interactive desktop session.
- GUI applications must be launched as the logged-in console user rather than as `root` or a service account.
- macOS may expose a console owner while the login window or Setup Assistant is still active.
- Application bundles and ordinary executables require different launch handling.
- Launch requests should not create duplicate processes or steal the user's focus.

The module is intentionally focused on local process and session management. It does not authenticate the user, persist client credentials, communicate with OpenFrame services, or define remote-access protocol messages.

## Position in the Client

Platform User Session Macos belongs to the platform layer of the upstream `openframe-client` crate. It works alongside client services and platform utilities that decide when a GUI process should start, but the provided implementation does not expose those callers directly. Its published behavior is summarized below.

```mermaid
flowchart LR
    ClientService["OpenFrame Client Service"] --> SessionModule["Platform User Session Macos"]
    SessionModule --> Console["macOS Console Session"]
    SessionModule --> Process["User-Owned Process"]
    SessionModule --> Launchctl["launchctl asuser"]
    SessionModule --> Sudo["sudo -u Fallback"]
```

The repository consumes the upstream client implementation through the pinned `openframe_agent_lib` dependency from OpenFrame OSS Library. The module therefore runs as part of the client process rather than as an independently deployed service.

## Architecture Overview

The module has four responsibilities:

1. **Console-user discovery** — identify the owner of `/dev/console`, reject system and pre-login identities, and resolve the user's numeric UID.
2. **GUI readiness detection** — verify that both `Dock` and `Finder` are running for the selected UID.
3. **Process liveness detection** — use `pgrep` to determine whether an executable path already appears in a running command line.
4. **User-context launch** — prefer `launchctl asuser`; use `open -g -a` for application bundles and direct execution for other binaries, then fall back to `sudo -u` if the preferred launch fails.

```mermaid
flowchart TD
    Discover["Discover Console User"] --> Validate["Validate Login Identity"]
    Validate --> Resolve["Resolve Username and UID"]
    Resolve --> Ready["Check Dock and Finder"]
    Ready --> Running["Check Existing Process"]
    Running --> Launch["Launch as Console User"]
    Launch --> Bundle{{"Application Bundle?"}}
    Bundle -->|"Yes"| Open["launchctl asuser plus open -g -a"]
    Bundle -->|"No"| Direct["launchctl asuser plus executable"]
    Open --> Started["Return Child Process"]
    Direct --> Started
    Launch --> Fallback["Fallback to sudo -u"]
    Fallback --> Started
```

## Core Data Types and Functions

### `ConsoleUser`

`ConsoleUser` is a cloneable, debuggable value containing:

- `username` — the account name associated with the macOS console.
- `uid` — the numeric user ID used by `launchctl asuser` and `pgrep`.

The type is the hand-off object between discovery and launch. Keeping both values avoids resolving the username again when the launch fallback needs `sudo -u`.

### `get_console_user`

`get_console_user() -> Option<ConsoleUser>` performs console-user discovery in two operating-system calls:

1. Runs `stat -f %Su /dev/console` to read the account that owns the console device.
2. Rejects the result unless it is a regular login account.
3. Runs `id -u <username>` to resolve the numeric UID.
4. Logs the selected account and returns `ConsoleUser`.

The function returns `None` when a command cannot be started, command output cannot be parsed, or the console owner is not a regular login account. It therefore treats an unavailable or transitional desktop session as an absence of a usable console user instead of producing a partially populated identity.

#### Login-user filtering

The private `is_login_user` predicate considers a name usable only when it is non-empty, is not `root`, and does not begin with `_`. This handles states where `/dev/console` is owned by `root` at the login window or by an underscore-prefixed system account during Setup Assistant.

The file also contains private helpers for enumerating ordinary home folders under `/Users` and mapping a session to the console user. The session argument is intentionally ignored because the module models macOS as having one relevant GUI console session; the console owner is the source of truth.

### `is_gui_session_ready`

`is_gui_session_ready(uid: u32) -> bool` checks for both of these processes under the supplied UID:

- `Dock`
- `Finder`

It invokes `pgrep -u <uid> -x <name>` for each process and returns `true` only when both commands succeed. Any command error is treated as `false`. This makes readiness conservative: discovering a console user is not enough to launch a GUI application while the desktop is still initializing.

### `is_process_running`

`is_process_running(executable_path: &str) -> bool` runs `pgrep -f <executable_path>` asynchronously. A successful `pgrep` status means that at least one matching process exists. When a match is found, the module logs the returned PIDs; command errors are treated as not running.

The function performs a path-oriented command-line search, not a process ownership or executable-inode comparison. Callers should therefore use a sufficiently specific executable path and should retain their own policy for handling ambiguous matches.

### `launch_as_user`

`launch_as_user(executable: &str, args: &[String], user: &ConsoleUser) -> Result<tokio::process::Child>` is the public launch entry point.

Its behavior is:

1. Verify that `executable` exists on disk. If it does not, return an error before spawning anything.
2. Try `launchctl asuser` using the user's UID.
3. If that attempt fails, log the failure and try `sudo -u <username>`.
4. Return the spawned asynchronous child process, or propagate the final spawn error.

Both launch paths pipe standard output and standard error. The caller owns the returned `Child` and can await or monitor it according to the surrounding client service's lifecycle policy.

## Launch Strategies

### Application bundles

The private `extract_app_bundle_path` helper walks the executable path and its ancestors until it finds a directory whose name ends in `.app`. This supports paths that point inside an application bundle, such as an executable below `Contents/MacOS`.

For a bundle, the module invokes an equivalent of:

```bash
launchctl asuser <uid> open -g -a <app-path> [--args <arguments>]
```

The `-g` option requests a background launch so a daemon-style application does not steal focus. The module intentionally does not use an option that forces a new instance. A normal `open` operation can coalesce with an instance that is already starting, while the separate liveness check helps avoid ordinary duplicate launches.

### Non-bundle executables

When no `.app` ancestor is found, the module invokes the executable directly through:

```bash
launchctl asuser <uid> <executable> [arguments]
```

This path is appropriate for command-line or helper binaries that do not need application-bundle opening semantics.

### Fallback launch

If `launchctl asuser` cannot spawn the child, `launch_as_user` falls back to:

```bash
sudo -u <username> <executable> [arguments]
```

The fallback preserves the account identity by username rather than UID. It does not duplicate the bundle-specific `open -g -a` behavior; it executes the supplied executable directly. The fallback is therefore primarily a resilience path for launch environments where `launchctl` is unavailable or rejects the requested launch.

```mermaid
sequenceDiagram
    participant Service as Client Service
    participant Module as Platform User Session Macos
    participant Launchctl as launchctl
    participant Desktop as macOS Desktop
    participant Sudo as sudo
    Service->>Module: launch_as_user(executable, args, user)
    Module->>Module: Verify executable exists
    Module->>Launchctl: Launch with UID
    alt Application bundle
        Launchctl->>Desktop: open -g -a bundle with args
    else Ordinary executable
        Launchctl->>Desktop: Execute binary with args
    end
    alt launchctl succeeds
        Launchctl-->>Module: Child process
    else launchctl fails
        Module->>Sudo: sudo -u username executable
        Sudo-->>Module: Child process or error
    end
    Module-->>Service: Return asynchronous child
```

## End-to-End Readiness and Launch Flow

The module exposes the primitives needed for a cautious GUI launch sequence. A surrounding service can use them in this order:

1. Call `get_console_user`.
2. Stop or defer if no regular login user is available.
3. Call `is_gui_session_ready` with the discovered UID.
4. Stop or defer while `Dock` or `Finder` is absent.
5. Call `is_process_running` with the target executable path.
6. Avoid a second launch when a matching process is already present.
7. Call `launch_as_user` for the target.
8. Monitor the returned child and capture its piped output as required.

```mermaid
stateDiagram-v2
    [*] --> NoConsoleUser
    NoConsoleUser --> ConsoleFound: Regular console user discovered
    ConsoleFound --> DesktopStarting: Dock or Finder absent
    DesktopStarting --> ConsoleFound: GUI processes become ready
    ConsoleFound --> AlreadyRunning: Target process found
    ConsoleFound --> Launching: Target process absent
    Launching --> Running: Child spawned
    Launching --> LaunchFallback: launchctl failed
    LaunchFallback --> Running: sudo spawn succeeds
    LaunchFallback --> Failed: Fallback spawn fails
    AlreadyRunning --> [*]
    Running --> [*]
    Failed --> [*]
```

This sequence is a usage pattern derived from the module's separate APIs, not an assertion that one specific caller always performs every step in this exact order.

## Error and Logging Behavior

The module uses `anyhow` for launch errors and `tracing` for operational diagnostics.

- Missing executables fail immediately with an explicit `Executable not found` error.
- Launch-spawn failures include the attempted command context.
- A failed `launchctl` attempt is logged at warning level before the `sudo` fallback.
- A detected console user is logged with its UID.
- A detected running process is logged with matching PIDs.
- Discovery, readiness, and liveness helpers generally convert command failures into `None` or `false` rather than returning an error.

This creates two classes of failure behavior: launch failures are actionable errors, while environmental probes are conservative negative results.

## Security and Operational Considerations

- The executable path and argument values are passed as separate process arguments through Rust's command builder; they are not assembled into a shell command string.
- The module rejects `root` and underscore-prefixed console owners before treating them as interactive users.
- `launchctl asuser` uses the resolved UID, while the fallback uses the discovered username. Both depend on the identity having an active or usable macOS account context.
- `is_process_running` uses command-line matching, so callers should avoid broad path fragments that could match unrelated processes.
- GUI readiness is deliberately stricter than console ownership. A user can own `/dev/console` before Finder and Dock are available.
- Standard output and standard error are piped rather than inherited, so the caller must consume or manage those streams to avoid lifecycle surprises for long-running children.

## Relationship to the Upstream Library

Platform User Session Macos is not implemented in this repository's application code. It comes from the OpenFrame OSS Library's Rust client source and is assembled into the client artifact consumed here. Changes to its behavior should therefore be reviewed against the pinned upstream client version and the client services that invoke platform launch facilities.

For the exact implementation, private helper behavior, and tests referenced by the source file, consult [the upstream macOS user-session source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/user_session/macos.rs).

## Summary

Platform User Session Macos provides a small but important operating-system boundary for the OpenFrame client. It identifies a real interactive macOS user, waits for the GUI session to become usable, checks for an existing process, and launches the requested application in that user's context. Its preferred `launchctl asuser` path handles both application bundles and ordinary executables, while `sudo -u` supplies a fallback when the preferred mechanism cannot spawn the child.
