# Platform Apps Entry

The Platform Apps Entry module maintains the Windows Apps & Features entry for the installed OpenFrame Client. It writes the client identity, installed version, executable location, icon, and uninstall commands to the machine-wide Windows registry. It also refreshes the recorded version after an update and removes the entry during uninstall.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and is run by this repository's `clients/openframe-client` application. The source is [apps_entry.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/apps_entry.rs).

## Purpose And Scope

Platform Apps Entry provides a small, Windows-specific integration boundary between the OpenFrame Client installer lifecycle and **Apps & Features**:

- Creates or updates the machine-level uninstall record.
- Keeps the displayed client version aligned with the binary version compiled into the client.
- Generates a hidden, elevated uninstall command for interactive removal.
- Provides a quiet uninstall command for automation.
- Removes the complete registry record during uninstall.
- Treats an already-missing registry record as a successful unregister operation.

The module does not perform the uninstall itself. It records commands that Windows or an operator can invoke, while the client service and the broader platform lifecycle own the actual uninstall behavior.

## Position In The Client Architecture

Platform Apps Entry is one of the platform integration modules in the `openframe-client-core` module tree. It works alongside the client installation, update, directory, permission, and uninstall services, but it has a deliberately narrow responsibility: registry metadata for Windows application discovery and removal.

```mermaid
flowchart LR
    ClientLifecycle["OpenFrame Client Lifecycle"] --> AppsEntry["Platform Apps Entry"]
    AppsEntry --> Registry["Windows Registry HKLM"]
    AppsEntry --> PowerShell["Windows PowerShell"]
    PowerShell --> Elevation["User Account Control Elevation"]
    Elevation --> ClientBinary["Installed Client Binary"]
    ClientLifecycle --> InstalledBinary["Installed Binary Path"]
    ClientLifecycle --> Version["Compiled OpenFrame Version"]
```

The module is implemented upstream and consumed by the tenant's client application through the OpenFrame client library. The tenant repository publishes an `openframe_client` Cargo artifact at version `0.1.0`; the supplied implementation itself is identified in the source header as part of the upstream `openframe_agent_lib` artifact.

## Registry Contract

The module uses the following machine-level registry key:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\com.openframe.client
```

The fixed identity values are:

| Registry value | Meaning | Value or source |
|---|---|---|
| `DisplayName` | Product name shown to users | `OpenFrame Client` |
| `DisplayVersion` | Installed client version | Compile-time `OPENFRAME_VERSION` |
| `Publisher` | Product publisher | `Flamingo AI, Inc.` |
| `URLInfoAbout` | Product information URL | `https://openframe.ai/` |
| `InstallLocation` | Parent directory of the installed executable | Derived from `install_path` |
| `DisplayIcon` | Icon and executable path | `install_path` |
| `UninstallString` | Interactive uninstall command | PowerShell command with elevation |
| `QuietUninstallString` | Non-interactive uninstall command | Executable followed by `uninstall` |
| `NoModify` | Disables modification in Apps & Features | `1` |
| `NoRepair` | Disables repair in Apps & Features | `1` |

`InstallLocation` uses the executable's parent directory. If the supplied path has no parent, the value is an empty string. `DisplayIcon` and the quiet uninstall command use the supplied executable path as rendered by Rust's path display implementation.

## Public Operations

### `register`

`register(install_path: &Path) -> Result<()>` creates or updates the uninstall key under `HKEY_LOCAL_MACHINE`. Registry subkey creation is idempotent, so the same operation supports both first installation and metadata refresh.

The operation obtains the current client version from the compile-time `OPENFRAME_VERSION` environment value, computes all registry values, writes each value, and logs successful registration. A failure to create the key or write any value is returned with contextual error information.

Because the target is `HKEY_LOCAL_MACHINE`, the caller must have sufficient Windows permissions. The module does not elevate `register` itself.

### `refresh`

`refresh(install_path: &Path)` keeps the Apps & Features version current after a platform update.

Before writing anything, it compares the canonicalized supplied path with the canonicalized path of the currently running executable. If either executable lookup or canonicalization fails, or the paths differ, the function returns without changing the registry. This prevents an arbitrary binary path from rewriting the installed client's entry.

Registration errors are intentionally logged as warnings rather than returned. Refresh is therefore best-effort and does not make an otherwise successful update fail solely because registry metadata could not be refreshed.

### `unregister`

`unregister() -> Result<()>` deletes the complete uninstall subkey from `HKEY_LOCAL_MACHINE`. A missing key is treated as success, making the operation safe to repeat during cleanup or recovery. Other registry errors are returned with context.

## Registration Flow

```mermaid
flowchart TD
    Start["Registration requested"] --> OpenRoot["Open HKEY_LOCAL_MACHINE"]
    OpenRoot --> CreateKey["Create or open uninstall subkey"]
    CreateKey --> BuildValues["Build product and uninstall values"]
    BuildValues --> WriteValues["Write each registry value"]
    WriteValues --> Written{{"All writes succeeded?"}}
    Written -->|"Yes"| LogSuccess["Log registration success"]
    Written -->|"No"| ReturnError["Return contextual registry error"]
    LogSuccess --> Finish["Registration complete"]
```

The helper that writes the key is separated from the public operation so the platform-specific registry mechanics remain localized. The helper that writes each value distinguishes text values from numeric flags and attaches the value name to write failures.

## Refresh Flow

```mermaid
flowchart TD
    RefreshRequested["Refresh requested"] --> ResolveCurrent["Resolve and canonicalize current executable"]
    ResolveCurrent --> SameBinary{{"Current binary matches install path?"}}
    SameBinary -->|"No or resolution failed"| Skip["Return without changes"]
    SameBinary -->|"Yes"| RegisterEntry["Register current version and metadata"]
    RegisterEntry --> RefreshResult{{"Registration succeeded?"}}
    RefreshResult -->|"Yes"| RefreshDone["Log success"]
    RefreshResult -->|"No"| Warn["Log warning and continue"]
```

This identity check is the main safety property of `refresh`: update-related code can pass an intended installation path, but only the path representing the running installed binary can modify the entry through this operation.

## Uninstall Command Construction

The module records two distinct commands:

1. **Interactive command** — launches the client executable through the system PowerShell path with `-NoProfile` and a hidden window. PowerShell invokes the executable with the `uninstall` argument using `Start-Process`, `-Verb RunAs`, and `-Wait`. This requests elevation and waits for uninstall completion.
2. **Quiet command** — invokes the client executable directly with the `uninstall` argument. This is suitable for callers that already control elevation or need a non-interactive command line.

The PowerShell executable path is derived from the `SystemRoot` environment variable and falls back to `C:\Windows` when that variable is unavailable. It then appends `System32\WindowsPowerShell\v1.0\powershell.exe`.

The executable path is escaped for the PowerShell single-quoted argument by doubling embedded single quotes. The resulting command is intended for the Windows uninstall metadata contract, not as a general-purpose command shell API.

```mermaid
sequenceDiagram
    participant Apps as Apps And Features
    participant PS as Windows PowerShell
    participant UAC as User Account Control
    participant Client as OpenFrame Client

    Apps->>PS: Run UninstallString
    PS->>UAC: Start client with uninstall and RunAs
    UAC->>Client: Launch elevated process
    Client-->>UAC: Complete uninstall
    UAC-->>PS: Process exits
    PS-->>Apps: Return after wait
```

## Error And Idempotency Behavior

| Operation | Condition | Behavior |
|---|---|---|
| `register` | Registry key creation fails | Returns an error with key-creation context |
| `register` | A value write fails | Returns an error naming the failed value |
| `refresh` | Supplied path is not the running installed binary | Returns without modifying the registry |
| `refresh` | Current executable cannot be resolved | Returns without modifying the registry |
| `refresh` | Registration fails | Logs a warning and returns |
| `unregister` | Key exists and deletion succeeds | Logs successful removal and returns success |
| `unregister` | Key does not exist | Returns success |
| `unregister` | Another registry error occurs | Returns an error with deletion context |

The behavior makes registration suitable for install and update paths, refresh safe to call opportunistically, and unregister safe to call during repeated cleanup attempts.

## Security Considerations

- **Machine-wide write scope:** Registration and removal target `HKEY_LOCAL_MACHINE`, so callers need administrative or equivalent registry permissions.
- **Explicit elevation:** The interactive uninstall string requests elevation through PowerShell's `RunAs` verb rather than assuming the Apps & Features host is already elevated.
- **Path validation for refresh:** Refresh requires the path to resolve to the current executable, reducing the chance that unrelated binaries can replace the product metadata.
- **Command quoting:** The executable path is escaped for the PowerShell command construction path. Changes to this logic should preserve the distinction between PowerShell quoting and Windows executable argument parsing.
- **Hidden PowerShell window:** The interactive command uses a hidden window and `-NoProfile`, reducing UI noise and avoiding profile-dependent command behavior.

## Lifecycle Integration

A typical client lifecycle uses the operations as follows:

```mermaid
flowchart TD
    Install["Install client"] --> Register["register installed binary"]
    Register --> Listed["Client appears in Apps And Features"]
    Listed --> Update["Update client binary"]
    Update --> Refresh["refresh installed entry"]
    Refresh --> Current["Displayed version matches binary"]
    Current --> Remove["Uninstall requested"]
    Remove --> Unregister["unregister registry entry"]
    Unregister --> Removed["Client entry removed"]
```

The module does not own binary replacement, service management, directory cleanup, or process shutdown. Those responsibilities belong to the surrounding client lifecycle. Platform Apps Entry only publishes and removes the Windows application metadata that points those lifecycle operations back to the installed client.

## Testing And Maintenance Notes

The source includes a dedicated `apps_entry_tests.rs` test module. The test boundary is colocated with the implementation, which allows private helpers such as command construction and registry value assembly to be tested without expanding the public API.

When modifying this module, preserve the following invariants:

- Keep the uninstall key stable so existing installations remain discoverable.
- Keep `DisplayVersion` sourced from `OPENFRAME_VERSION` so the registry reflects the built artifact.
- Keep `refresh` guarded by installed-binary identity.
- Keep missing-key deletion successful for idempotent cleanup.
- Preserve contextual errors for individual registry operations.
- Treat the Windows registry and PowerShell behavior as Windows-only concerns; avoid introducing platform-neutral assumptions into this module.

## Source And Ownership

Platform Apps Entry is not implemented in the tenant repository. Its implementation is assembled from the OpenFrame OSS Library dependency and executed as part of the OpenFrame client. For implementation-level details, consult the verified upstream source: [OpenFrame OSS Library `apps_entry.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/apps_entry.rs).
