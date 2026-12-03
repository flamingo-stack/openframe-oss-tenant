# Platform Apps Entry

## Overview

The Platform Apps Entry module maintains the Windows **Apps & Features** (also known as **Add/Remove Programs**) registration for the installed OpenFrame Client binary. It creates, refreshes, and removes the client’s uninstall entry in the machine-wide Windows Registry.

The module is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository’s OpenFrame Client. Its source is [`clients/openframe-client/src/platform/apps_entry.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/apps_entry.rs).

The public operations are:

- `register`: creates or updates the machine-wide Apps & Features entry.
- `refresh`: updates the entry after a platform update, but only when the supplied path identifies the currently running installed binary.
- `unregister`: removes the entry and treats an already-missing entry as success.

## Role In the Client

Platform Apps Entry is a narrow integration boundary between the OpenFrame Client installer or updater and Windows package-management conventions. It does not install or remove the binary itself. Instead, it publishes the metadata Windows uses to display the client and invoke its uninstall flow.

The module relies on the following runtime inputs and platform facilities:

| Input or facility | Purpose |
| --- | --- |
| `install_path` | Identifies the client executable and supplies the icon, install location, and uninstall command. |
| `OPENFRAME_VERSION` | Compile-time version embedded in the registry’s `DisplayVersion` value. |
| `HKEY_LOCAL_MACHINE` | Stores the machine-wide uninstall registration. |
| Windows PowerShell | Starts the uninstall command with elevation when launched from Apps & Features. |
| Filesystem canonicalization | Prevents `refresh` from updating an entry for a binary other than the installed executable currently running. |

## Architecture Overview

The module is intentionally small: public lifecycle functions delegate registry work to private helpers, while value construction and uninstall command construction remain deterministic and testable.

```mermaid
flowchart TD
    Caller["OpenFrame Client lifecycle caller"] --> Operation{{"Register, refresh, or unregister?"}}
    Operation --> Register["register"]
    Operation --> Refresh["refresh"]
    Operation --> Unregister["unregister"]
    Register --> RegistryWriter["Registry registration helper"]
    Refresh --> InstalledCheck["Compare canonical executable paths"]
    InstalledCheck -->|"Matches current executable"| RegistryWriter
    InstalledCheck -->|"Does not match"| Skip["Return without changing registry"]
    Unregister --> RegistryRemover["Registry removal helper"]
    RegistryWriter --> Hklm["HKEY_LOCAL_MACHINE"]
    RegistryRemover --> Hklm
    Hklm --> AppsFeatures["Windows Apps & Features"]
```

## Registry Entry

The module uses the fixed uninstall key:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\com.openframe.client
```

`register` creates the key when necessary and writes the complete set of values on every call. The entry identifies the product as follows:

| Registry value | Value or derivation |
| --- | --- |
| `DisplayName` | `OpenFrame Client` |
| `DisplayVersion` | The compile-time `OPENFRAME_VERSION` value |
| `Publisher` | `Flamingo AI, Inc.` |
| `URLInfoAbout` | `https://openframe.ai/` |
| `InstallLocation` | The parent directory of `install_path`, or an empty string when no parent exists |
| `DisplayIcon` | The supplied `install_path` |
| `UninstallString` | A hidden, no-profile PowerShell command that starts the client with the `uninstall` argument and requests elevation |
| `QuietUninstallString` | The client executable followed by the `uninstall` argument, without the PowerShell elevation wrapper |
| `NoModify` | `1` |
| `NoRepair` | `1` |

`NoModify` and `NoRepair` tell Windows that the product does not expose separate modify or repair operations through this entry.

## Registration Flow

The `register` operation opens the predefined `HKEY_LOCAL_MACHINE` root and delegates to the registry writer. The writer creates the fixed subkey, computes all entry values, and writes each value with contextual error messages.

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Module as Platform Apps Entry
    participant Registry as Windows Registry
    participant Windows as Apps and Features
    Client->>Module: register(install_path)
    Module->>Module: Read OPENFRAME_VERSION
    Module->>Module: Resolve PowerShell path
    Module->>Module: Build display and uninstall values
    Module->>Registry: Create or open HKLM uninstall key
    Module->>Registry: Write product metadata
    Registry-->>Module: Success or registry error
    Module-->>Client: Result
    Registry-->>Windows: Expose OpenFrame Client entry
```

Registration is suitable for both initial installation and correction of stale metadata because creating the same subkey again updates its values rather than creating a duplicate product entry.

## Refresh Behavior

`refresh` is intended for platform updates where the executable’s version changes but the uninstall registration remains in place. Before writing anything, it calls `is_installed_binary` to compare:

1. The canonical path of the current process executable.
2. The canonical path of the supplied `install_path`.

If either path cannot be resolved, or the paths differ, `refresh` returns without logging a failure or changing the registry. If they match, it calls `register` so the version and path-related metadata are rewritten.

A registration failure during refresh is logged as a warning rather than returned to the caller. This makes metadata refresh best effort and avoids making an otherwise successful platform update fail solely because Apps & Features could not be updated.

```mermaid
flowchart TD
    Start["refresh(install_path)"] --> Current["Canonicalize current executable"]
    Current -->|"Unavailable"| Stop["Return"]
    Current --> Installed["Canonicalize install_path"]
    Installed -->|"Unavailable"| Stop
    Installed --> Compare{{"Paths are equal?"}}
    Compare -->|"No"| Stop
    Compare -->|"Yes"| Register["Register current metadata"]
    Register --> Outcome{{"Registration succeeds?"}}
    Outcome -->|"Yes"| Done["Return"]
    Outcome -->|"No"| Warn["Log warning and return"]
```

## Uninstall Command Construction

The module derives PowerShell from the `SystemRoot` environment variable and falls back to `C:\Windows` when that variable is unavailable. The resulting path is:

```text
<SystemRoot>\System32\WindowsPowerShell\v1.0\powershell.exe
```

The normal `UninstallString` uses PowerShell with these properties:

- `-NoProfile` avoids user profile scripts affecting the uninstall operation.
- `-WindowStyle Hidden` keeps the helper PowerShell window hidden.
- `Start-Process` launches the client executable.
- The executable receives the `uninstall` argument.
- `-Verb RunAs` requests elevation.
- `-Wait` keeps the PowerShell process attached until the uninstall process finishes.

Before embedding the executable path in the PowerShell command, single quotes are doubled. This is the module’s escaping strategy for paths containing single-quote characters.

`QuietUninstallString` intentionally uses the executable directly and does not include the PowerShell elevation wrapper:

```text
"<installed-client-path>" uninstall
```

## Removal Flow

`unregister` opens `HKEY_LOCAL_MACHINE` and deletes the entire fixed uninstall subkey. A missing subkey is treated as a successful no-op, which makes removal idempotent and safe to call during cleanup or repeated uninstall attempts.

```mermaid
flowchart LR
    Caller["Uninstall or cleanup caller"] --> Remove["unregister"]
    Remove --> Key["Open HKLM uninstall root"]
    Key --> Delete["Delete com.openframe.client and descendants"]
    Delete -->|"Deleted"| Success["Return success"]
    Delete -->|"Not found"| Success
    Delete -->|"Other registry error"| Failure["Return contextual error"]
```

## Error Handling And Observability

The module uses `anyhow::Result` and adds operation-specific context to failures:

- Failure to create the Apps & Features key reports that key creation failed.
- Failure to write a particular registry value identifies the value name.
- Failure to remove the key reports that registry removal failed.
- `refresh` converts registration errors into a warning with the formatted error chain.
- Successful registration and removal emit informational log messages.

The module does not suppress errors from `register` or `unregister`. Only the refresh path is explicitly best effort.

## Security And Permissions

Writing under `HKEY_LOCAL_MACHINE` generally requires administrative privileges. The module does not elevate the caller while registering or removing the key; callers must provide the required process permissions. Elevation is requested only in the generated interactive `UninstallString`, allowing a user who launches uninstall from Apps & Features to start the client’s uninstall action with administrator privileges.

The generated command uses the executable path supplied by the caller. Callers should therefore pass the trusted installed client path, and registration should occur only in a controlled installation or update flow.

## Platform Scope

This module is Windows-specific. Its registry types, registry root, PowerShell path, and Apps & Features key are all Windows conventions. The source file does not define an alternative implementation for macOS or Linux.

## Testing Considerations

The source includes a dedicated test module through `apps_entry_tests.rs`. The private helper boundaries indicate the key behaviors that should remain covered:

- Registry value construction and expected product metadata.
- Version propagation from `OPENFRAME_VERSION`.
- PowerShell path fallback and uninstall command formatting.
- Escaping of single quotes in executable paths.
- Idempotent handling of a missing registry key during removal.
- Refresh gating based on canonical executable-path equality.
- Distinct handling of registration errors during direct registration versus best-effort refresh.

Tests that exercise real `HKEY_LOCAL_MACHINE` writes require an appropriately isolated Windows environment and administrative permissions. Pure value-generation tests can validate command and metadata behavior without mutating the machine registry.

## Operational Summary

| Operation | Registry effect | Failure behavior | Typical lifecycle use |
| --- | --- | --- | --- |
| `register` | Creates or updates the complete machine-wide entry | Returns an error | Initial installation or explicit repair of metadata |
| `refresh` | Rewrites metadata only when `install_path` matches the running installed binary | Logs a warning and returns on registration failure | Post-update version refresh |
| `unregister` | Removes the complete entry | Missing entry succeeds; other errors are returned | Uninstallation and cleanup |

Platform Apps Entry therefore provides the client with a stable Windows discovery and uninstall surface while keeping version refreshes guarded and non-blocking.