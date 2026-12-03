# Platform Apps Entry

## Overview

The Platform Apps Entry module manages the Windows **Apps & Features** registration for the installed OpenFrame Client binary. It creates, refreshes, and removes the uninstall registry entry used by Windows to present the client in the installed-applications list.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's OpenFrame Client. Its source is [`apps_entry.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/apps_entry.rs).

The public operations are:

- `register`: creates or updates the Windows registry entry.
- `refresh`: updates the entry after a client update when the supplied path is the installed executable.
- `unregister`: removes the entry and treats an already-absent entry as success.

## Role in the Client

Platform Apps Entry is a narrow Windows integration boundary. It does not install or remove the client binary itself. Instead, it publishes installation metadata and uninstall commands to the Windows registry so that the operating system can identify the client and invoke its uninstall flow.

The module uses the following runtime inputs:

- The executable path supplied to `register` or `refresh`.
- The compile-time `OPENFRAME_VERSION` value used as the displayed version.
- The Windows `SystemRoot` environment variable, with `C:\\Windows` as the fallback, to locate PowerShell.
- The current executable path, used by `refresh` to ensure that only the installed binary's entry is refreshed.

## Architecture Overview

```mermaid
flowchart LR
    ClientLifecycle["Client Lifecycle"] --> AppsEntry["Platform Apps Entry"]
    AppsEntry --> Registry["HKLM Uninstall Registry Key"]
    AppsEntry --> PowerShell["Windows PowerShell"]
    Registry --> AppsFeatures["Windows Apps and Features"]
    PowerShell --> ElevatedUninstall["Elevated Client Uninstall"]
```

The client lifecycle invokes the module during installation, update, or removal. Platform Apps Entry writes under the machine-wide uninstall location, while Windows uses the resulting metadata to render the Apps & Features record and launch uninstall commands.

## Registry Contract

The module writes the following key under `HKEY_LOCAL_MACHINE`:

```text
SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall\\com.openframe.client
```

The registration record contains these values:

| Value | Purpose |
| --- | --- |
| `DisplayName` | Shows `OpenFrame Client` in Apps & Features. |
| `DisplayVersion` | Shows the compile-time `OPENFRAME_VERSION`. |
| `Publisher` | Identifies `Flamingo AI, Inc.` as the publisher. |
| `URLInfoAbout` | Points to the OpenFrame product website. |
| `InstallLocation` | Stores the parent directory of the supplied executable path. |
| `DisplayIcon` | Uses the supplied executable as the displayed icon path. |
| `UninstallString` | Starts the client uninstall command through elevated PowerShell. |
| `QuietUninstallString` | Invokes the executable with the `uninstall` argument without the PowerShell elevation wrapper. |
| `NoModify` | Set to `1`, indicating that modification is not supported. |
| `NoRepair` | Set to `1`, indicating that repair is not supported. |

The key name is stable across updates, so a later registration replaces the values for the same client entry instead of creating a second record.

## Component Responsibilities

### Registration

`register(install_path)` opens the predefined `HKEY_LOCAL_MACHINE` root and delegates to the internal registry writer. The writer creates the uninstall subkey if necessary and writes every value returned by `entry_values`.

The version is read from `env!("OPENFRAME_VERSION")`, making the displayed version a build-time property rather than a value inferred from the executable at runtime. Registry failures are returned with contextual error messages identifying whether key creation or an individual value write failed.

```mermaid
sequenceDiagram
    participant Lifecycle as Client Lifecycle
    participant Entry as Platform Apps Entry
    participant Registry as Windows Registry
    Lifecycle->>Entry: register(install path)
    Entry->>Entry: Read OPENFRAME_VERSION
    Entry->>Entry: Build registry values
    Entry->>Registry: Create or open uninstall key
    Entry->>Registry: Write metadata and uninstall commands
    Registry-->>Entry: Success or contextual error
    Entry-->>Lifecycle: Result
```

### Refresh

`refresh(install_path)` is intentionally best effort. It first calls `is_installed_binary`:

1. Resolve and canonicalize the current process executable.
2. Canonicalize the supplied installation path.
3. Continue only when both canonical paths are equal.

If the path does not identify the currently installed executable, refresh returns without touching the registry. If registration fails, the error is logged as a warning rather than returned to the caller. This behavior prevents a version-refresh problem from interrupting the broader update flow.

```mermaid
flowchart TD
    Refresh["refresh(install path)"] --> Validate["Compare canonical installed path with current executable"]
    Validate -->|"Different or unavailable"| Skip["Return without registry changes"]
    Validate -->|"Same path"| Register["Register current version and metadata"]
    Register -->|"Success"| Done["Log successful registration"]
    Register -->|"Failure"| Warn["Log warning and continue"]
```

### Unregistration

`unregister()` opens `HKEY_LOCAL_MACHINE` and removes the complete uninstall subkey. A missing key is treated as a successful no-op, which makes the operation idempotent and safe to call during repeated cleanup attempts.

Other registry errors are returned with the context `Failed to remove Apps & Features registry key`. On success, the module logs that the Apps & Features entry was removed.

## Uninstall Command Behavior

The module publishes two uninstall forms with different intended contexts.

### Interactive Uninstall

`UninstallString` is built by `elevated_uninstall_command`. It invokes the PowerShell executable with:

- `-NoProfile`, avoiding user profile scripts.
- `-WindowStyle Hidden`, avoiding an additional visible PowerShell window.
- `Start-Process`, launching the client executable.
- The `uninstall` argument, selecting the client's uninstall mode.
- `-Verb RunAs`, requesting elevation.
- `-Wait`, keeping the wrapper process attached until uninstall completes.

The executable path is escaped for the single-quoted PowerShell argument by doubling single quotes. This is important when the installation path contains a quote character.

### Quiet Uninstall

`QuietUninstallString` directly invokes the executable with the `uninstall` argument. The module does not add the PowerShell elevation wrapper to this value, leaving quiet-uninstall behavior to the caller and the client process.

```mermaid
flowchart TD
    AppsFeature["Windows Apps and Features"] --> Interactive["UninstallString"]
    Interactive --> PowerShell["PowerShell without profile"]
    PowerShell --> StartProcess["Start-Process with RunAs"]
    StartProcess --> Client["OpenFrame Client uninstall"]
    AppsFeature --> Quiet["QuietUninstallString"]
    Quiet --> Client
```

## Internal Data Construction

The private `EntryValue` enum represents the two registry value types emitted by the module:

- `Text(String)` for display metadata and command strings.
- `Flag(u32)` for the `NoModify` and `NoRepair` flags.

`entry_values` centralizes the registry contract. It derives `InstallLocation` from the executable's parent directory, uses the executable path for `DisplayIcon`, and constructs both uninstall command variants. `register_at` then maps each value to the appropriate `winreg` setter.

The PowerShell path is resolved independently for each registry write through `powershell_path`. `SystemRoot` is preferred, and the conventional `C:\\Windows` location is used when the environment variable is unavailable.

## State Transitions

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Registered: register
    Registered --> Registered: register or refresh
    Registered --> Absent: unregister
    Absent --> Absent: unregister missing key
    Registered --> Registered: refresh non-installed path is ignored
```

The `refresh` transition is conditional: it updates the record only when the supplied path resolves to the executable currently running. The `unregister` transition is idempotent when the key is already absent.

## Error Handling And Observability

The module distinguishes between operation types:

- `register` returns errors to its caller. Key-creation and value-write failures include contextual messages.
- `refresh` suppresses registration errors after logging a warning, because refreshing metadata is not treated as a fatal update operation.
- `unregister` returns unexpected deletion errors but ignores `NotFound`.
- Successful registration and removal emit informational log messages.

Path canonicalization failures in `is_installed_binary` are converted into a `false` result. Consequently, refresh safely skips when either path cannot be resolved.

## Security And Platform Considerations

- The registry location is machine-wide, so registration and removal require permissions appropriate for `HKEY_LOCAL_MACHINE`.
- The interactive uninstall command explicitly requests elevation with PowerShell's `RunAs` verb.
- The executable path is inserted into a PowerShell command and receives single-quote escaping before interpolation.
- The module is Windows-specific because it depends on the Windows registry, Windows PowerShell, and Apps & Features conventions.
- `NoModify` and `NoRepair` prevent Windows from presenting unsupported modification and repair actions for this client entry.

## Operational Scenarios

### Initial Installation

The installer or client setup flow calls `register` with the installed executable path. The module creates the machine-wide uninstall key and publishes the current build version and command paths.

### Client Update

After an update, the client can call `refresh` with the installed executable path. If the process is running from that installed path, the registry record is rewritten with the current compile-time version. If the process is running from a temporary, staging, or alternate path, no registry update occurs.

### Uninstallation

The Windows Apps & Features flow uses `UninstallString`, which launches the client with elevation. Cleanup code can call `unregister` afterward; repeated calls remain successful when the key has already been deleted.

## Testing Focus

The source file includes a dedicated `apps_entry_tests.rs` test module. Tests for this module should preserve the following behavioral guarantees:

- Registry values contain the expected display metadata and executable paths.
- Interactive uninstall commands use the resolved PowerShell path and request elevation.
- Paths containing single quotes are escaped in the PowerShell command.
- Registration writes both text and numeric registry values.
- Unregistration treats a missing registry key as success.
- Refresh does not modify the registry for a path that is not the current installed executable.

## Source Reference

The implementation and its adjacent tests are maintained in the OpenFrame OSS Library:

- [`apps_entry.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/apps_entry.rs)
