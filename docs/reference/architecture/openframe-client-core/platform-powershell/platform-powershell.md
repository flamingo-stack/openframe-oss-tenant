# Platform Powershell

Platform Powershell provides the Windows-specific executable resolution used by the OpenFrame client when it launches Windows PowerShell. Its small API deliberately prefers the absolute System32 installation path and falls back to the executable name when the Windows directory cannot be resolved or the expected binary is absent.

The implementation is supplied by the `openframe_agent_lib` artifact in OpenFrame OSS Library and is used by the OpenFrame client included in OpenFrame OSS Tenant. The source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/powershell.rs).

## Purpose and Scope

Platform Powershell addresses two related requirements:

- **Deterministic executable selection:** locate Windows PowerShell beneath the Windows System32 directory instead of trusting `PATH`.
- **Operational fallback:** return `powershell.exe` when the Windows directory is unavailable or the expected file is not present.

The module contains no process execution, argument construction, policy evaluation, or script parsing. It only resolves a command path. Callers remain responsible for invoking the returned value and handling execution errors.

The public functions are compiled only for Windows. Other target platforms do not receive these functions from this module, so platform-specific callers must select an appropriate implementation or avoid the Windows path entirely.

## Architecture Overview

Platform Powershell is a leaf-level platform utility. The client asks for the PowerShell command, the module reads the Windows installation root, and the resolver returns either an absolute path or a bare executable name.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Request["Get PowerShell Path"]
    Request --> Resolver["Resolve System32 Executable"]
    Resolver --> Environment["WINDIR or SystemRoot"]
    Resolver --> FileCheck["System32 File Check"]
    FileCheck --> Absolute["Absolute powershell.exe Path"]
    FileCheck --> Fallback["Bare powershell.exe"]
```

### Artifact and Runtime Boundary

The implementation belongs to OpenFrame OSS Library, while the consuming runtime is the OpenFrame client shipped as part of OpenFrame OSS Tenant. The repository ecosystem pins the Rust client library at `v0.0.5` for the upstream agent library relationship.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Client["OpenFrame Client"]
    Client --> Artifact["openframe_agent_lib"]
    Artifact --> Module["Platform Powershell"]
    Module --> Windows["Windows Runtime"]
```

## Components

### `get_powershell_path`

`get_powershell_path` is the module's convenience entry point. On Windows, it calls `resolve_system32_exe` with:

- Relative executable path: `System32\\WindowsPowerShell\\v1.0\\powershell.exe`
- Fallback name: `powershell.exe`

The resulting value is intended to match the executable location used by RMM scripts. Selecting the absolute System32 path prevents an unrelated `PATH` entry from taking precedence and helps path-based security tooling recognize the intended executable.

### `resolve_system32_exe`

`resolve_system32_exe` is the reusable resolver. It accepts a System32-relative path and a fallback executable name, then applies this sequence:

1. Read `WINDIR`.
2. If `WINDIR` is unset, read `SystemRoot`.
3. If either variable yields a directory, append the supplied relative path.
4. Check whether the resulting path is a regular file.
5. Return the absolute path when the check succeeds.
6. Otherwise return the supplied bare executable name.

The function returns a `String`, uses `PathBuf` for path construction, and converts the selected path with loss-tolerant string conversion. It does not return an error for a missing environment variable or missing executable.

## Resolution Flow

```mermaid
flowchart TD
    Start["Request executable path"] --> Windir["Read WINDIR"]
    Windir --> WindirPresent{{"WINDIR available?"}}
    WindirPresent -->|"Yes"| Root["Use WINDIR"]
    WindirPresent -->|"No"| SystemRoot["Read SystemRoot"]
    SystemRoot --> SystemRootPresent{{"SystemRoot available?"}}
    SystemRootPresent -->|"Yes"| RootFallback["Use SystemRoot"]
    SystemRootPresent -->|"No"| Bare["Return bare name"]
    Root --> Join["Join Windows root and relative path"]
    RootFallback --> Join
    Join --> Exists{{"Path is a file?"}}
    Exists -->|"Yes"| Absolute["Return absolute path"]
    Exists -->|"No"| Bare
```

## Data and Configuration

Platform Powershell consumes only process environment state and the filesystem:

| Input | Role | Behavior |
| --- | --- | --- |
| `WINDIR` | Preferred Windows installation root | Used first when present. |
| `SystemRoot` | Alternate Windows installation root | Used only when `WINDIR` is absent. |
| System32-relative path | Requested executable location | Joined to the selected root. |
| Filesystem metadata | Existence validation | The absolute path is accepted only when it identifies a file. |
| Bare executable name | Fallback command | Returned when no valid absolute path is found. |

The module does not read application configuration, modify environment variables, create directories, or persist state. The supplied relative path and fallback name are function arguments in the generic resolver and are fixed by `get_powershell_path` for Windows PowerShell.

## Security and Reliability Considerations

### Avoiding `PATH` Shadowing

Returning the System32 path when possible reduces the chance that a different executable named `powershell.exe` is selected through `PATH`. This is especially relevant for remotely delivered scripts and environments where security controls allow or audit executables by their absolute path.

### Conservative Fallback

The fallback is intentionally a bare name rather than a fabricated absolute path. If both Windows-root variables are unavailable, or if the expected file is missing, the caller can still rely on normal operating-system command resolution. That behavior preserves compatibility with unusual installations but does not provide the same path-selection guarantee as the absolute result.

### Environment Variable Precedence

`WINDIR` has precedence over `SystemRoot`. If `WINDIR` is set to an invalid location while `SystemRoot` points to a valid installation, the implementation does not retry `SystemRoot`; it uses the first available variable and then falls back if the constructed file is absent. This makes the behavior predictable and avoids silently changing the meaning of a configured environment.

### Filesystem Check Semantics

The resolver uses a regular-file check. A directory, broken path, or other non-file filesystem entry does not qualify as the executable and results in the bare-name fallback.

## Integration With the Client

The module is intended to be consumed by platform-aware client code such as command execution, diagnostics, or RMM-related script handling. A typical integration pattern is:

1. Check that the current build and execution path are Windows-specific.
2. Call `get_powershell_path`.
3. Pass the returned command path to the client’s process or script execution layer.
4. Apply the caller’s existing privilege, timeout, environment, and output handling.
5. Treat a returned bare name as a fallback resolution request, not as proof that the executable exists.

Platform Powershell does not select shell flags, encode script content, elevate privileges, or determine whether a script is authorized. Those responsibilities belong to the surrounding execution and security layers.

## Operational Scenarios

### Standard Windows Installation

When `WINDIR` points to a normal Windows installation and the System32 PowerShell binary exists, the result is an absolute path equivalent to:

```text
C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe
```

The actual drive and directory are determined by the environment rather than being hard-coded.

### `WINDIR` Unavailable

When `WINDIR` is absent but `SystemRoot` is set, the resolver uses `SystemRoot` as the installation root. This supports environments that expose only the alternate standard variable.

### Expected Binary Missing

When the selected root exists but the requested executable is not a regular file, the function returns `powershell.exe`. The eventual command lookup and error reporting are deferred to the caller.

### Non-Windows Build

The functions are guarded with a Windows compilation condition. They are not part of the module’s non-Windows build surface, preventing accidental use of Windows-specific environment and filesystem assumptions on macOS or Linux.

## Testing and Diagnostics Guidance

Tests for this module should focus on observable path-selection behavior rather than process execution:

- A valid Windows root with an existing target file returns the joined absolute path.
- `WINDIR` takes precedence over `SystemRoot` when both are present.
- `SystemRoot` is used when `WINDIR` is absent.
- Missing roots return the supplied bare name.
- A missing target file returns the supplied bare name.
- A directory at the target path is treated as invalid because the resolver requires a regular file.
- The Windows-only entry point uses the expected System32 PowerShell relative path and fallback name.

Because environment variables and the filesystem are global process state, tests should isolate or serialize mutations and restore state after each case. Integration tests should additionally verify how the surrounding executor handles an absolute path versus the fallback name.

## API Summary

| Function | Availability | Inputs | Output | Main Responsibility |
| --- | --- | --- | --- | --- |
| `get_powershell_path` | Windows | None | `String` | Resolve the standard Windows PowerShell executable. |
| `resolve_system32_exe` | Windows | System32-relative path, fallback name | `String` | Resolve a System32 file under the Windows root with a fallback. |

## Source Reference

The implementation documented here is defined in [openframe-oss-lib `powershell.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/powershell.rs). Platform Powershell is therefore maintained as part of the upstream OpenFrame OSS Library artifact and consumed by the OpenFrame client runtime in this repository.
