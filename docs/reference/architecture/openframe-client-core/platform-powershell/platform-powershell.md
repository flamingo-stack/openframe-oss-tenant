# Platform Powershell

Platform Powershell is the Windows-specific executable-resolution module used by the OpenFrame client. It selects the same Windows PowerShell executable that remote-management scripts are expected to use, preferring an absolute path beneath the Windows System32 directory and falling back to the executable name when the absolute path cannot be resolved.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client. Its source is [`clients/openframe-client/src/platform/powershell.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/powershell.rs).

## Purpose And Scope

Platform Powershell has two narrowly defined responsibilities:

- Resolve the Windows PowerShell command path through `get_powershell_path`.
- Resolve an arbitrary Windows System32 executable through `resolve_system32_exe`.

The module does not start processes, validate command arguments, configure PowerShell policy, or implement script execution. Those concerns belong to the client executor and service layers that consume the resolved path.

## Position In The Client

The module sits at the platform boundary of the Rust OpenFrame client. Higher-level execution, health-check, update, and service code can request a stable executable identifier without duplicating Windows environment lookup logic.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> PlatformResolver["Platform Powershell"]
    PlatformResolver --> Windir["WINDIR or SystemRoot"]
    PlatformResolver --> System32["System32 PowerShell Binary"]
    PlatformResolver --> Fallback["powershell.exe Fallback"]
    ClientRuntime --> Executor["Platform Executor"]
    Executor --> PlatformResolver
```

## Public API

### `get_powershell_path`

`get_powershell_path` returns the preferred Windows PowerShell executable path.

Behavior:

1. Build the relative path `System32\\WindowsPowerShell\\v1.0\\powershell.exe`.
2. Resolve the Windows directory from `WINDIR`; if it is unavailable, try `SystemRoot`.
3. Delegate existence checking to `resolve_system32_exe`.
4. Return the absolute executable path when it identifies a file.
5. Otherwise return the bare command name `powershell.exe`.

The function is compiled only for Windows through `cfg(windows)`.

### `resolve_system32_exe`

`resolve_system32_exe(system32_rel, bare)` resolves a supplied executable relative to the Windows directory.

- `system32_rel`: Relative path beneath the directory supplied by `WINDIR` or `SystemRoot`.
- `bare`: Fallback executable name returned when the Windows directory is unavailable or the target is not a file.
- Return value: An owned `String` containing either the absolute path or the fallback name.

This helper is generic enough to resolve other System32 executables, while `get_powershell_path` supplies the PowerShell-specific constants.

## Resolution Algorithm

```mermaid
flowchart TD
    Start["Request PowerShell Path"] --> Build["Build System32 Relative Path"]
    Build --> ReadWindir["Read WINDIR"]
    ReadWindir --> HasWindir{{"WINDIR Present?"}}
    HasWindir -->|"Yes"| UseWindir["Use WINDIR"]
    HasWindir -->|"No"| ReadRoot["Read SystemRoot"]
    ReadRoot --> HasRoot{{"SystemRoot Present?"}}
    HasRoot -->|"Yes"| UseRoot["Use SystemRoot"]
    HasRoot -->|"No"| ReturnBare["Return powershell.exe"]
    UseWindir --> JoinPath["Join Windows Directory and Relative Path"]
    UseRoot --> JoinPath
    JoinPath --> IsFile{{"Target Is A File?"}}
    IsFile -->|"Yes"| ReturnAbsolute["Return Absolute Path"]
    IsFile -->|"No"| ReturnBare
```

## Security And Predictability

The module prefers the absolute System32 path for two operational reasons:

- **Avoiding PATH shadowing:** A bare `powershell.exe` lookup can select a different executable earlier on the process `PATH`. An absolute path removes that ambiguity when the standard binary is present.
- **Matching security allowlists:** Security controls that permit PowerShell by its known Windows path can recognize the same path used by remote-management scripts.

The fallback is intentionally conservative in scope: it returns the caller-provided bare name and does not attempt additional directory searches. Therefore, fallback resolution is left to the eventual process-launching mechanism and the host environment.

## Platform And Environment Handling

The implementation uses two conventional Windows environment variables:

| Variable | Role |
| --- | --- |
| `WINDIR` | Primary source of the Windows installation directory. |
| `SystemRoot` | Secondary source used when `WINDIR` is not defined. |

The lookup uses the operating system's native environment representation before converting the selected directory into a path. The resulting path is joined with the relative executable path and checked with a filesystem file test.

The code does not normalize, canonicalize, or resolve symbolic links. It also does not verify that the executable is digitally signed or that it is the Microsoft-supplied binary. Its guarantee is narrower: use the expected System32 location when that location contains a regular file.

## Component Interaction

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Resolver as Platform Powershell
    participant Env as Windows Environment
    participant FileSystem as File System
    Caller->>Resolver: get_powershell_path()
    Resolver->>Resolver: Select PowerShell relative path
    Resolver->>Env: Read WINDIR
    alt WINDIR is unavailable
        Resolver->>Env: Read SystemRoot
    end
    Resolver->>FileSystem: Check candidate path with is_file()
    alt Candidate exists as a file
        FileSystem-->>Resolver: File exists
        Resolver-->>Caller: Absolute executable path
    else Candidate is unavailable
        FileSystem-->>Resolver: Missing or not a file
        Resolver-->>Caller: powershell.exe
    end
```

## Runtime Data Flow

The module has no persistent state and does not communicate over the network. Its data flow is limited to an input relative path, environment lookup, filesystem inspection, and a returned string.

```mermaid
flowchart LR
    Input["Relative Executable Path"] --> Join["PathBuf Join"]
    Environment["WINDIR or SystemRoot"] --> Join
    Join --> Candidate["Candidate Absolute Path"]
    Candidate --> Check["Filesystem File Check"]
    Check -->|"Existing File"| Absolute["Absolute Path Result"]
    Check -->|"Missing File"| Bare["Bare Name Result"]
    BareInput["Fallback Name"] --> Bare
```

## Failure And Fallback Behavior

The resolver treats all of the following as fallback conditions:

- Neither `WINDIR` nor `SystemRoot` is available.
- The selected Windows directory does not contain the requested relative path.
- The candidate path exists but is not recognized as a file by `is_file()`.

There are no exceptions, result types, retries, logging calls, or diagnostic messages in this module. Callers receive a usable string in every handled environment state. If callers need stronger guarantees, they must validate the returned path or handle process-launch errors at a higher layer.

## Relationship To Execution Components

Platform Powershell is complementary to the client execution components listed in the module tree:

- The platform-specific executor is responsible for launching a script or command.
- Permission and service layers determine whether execution is allowed and how the client runs.
- Doctor checks can assess host readiness, but this resolver itself performs no health check.
- Configuration and service modules provide runtime context, while this module only supplies executable-path selection.

Keeping path selection separate makes the Windows-specific behavior reusable by any caller that needs the canonical PowerShell executable without coupling that caller to process-spawning details.

## Operational Considerations

### PATH Shadowing

When the standard binary exists, callers should preserve the absolute result returned by `get_powershell_path` rather than replacing it with `powershell.exe`. Replacing it forfeits the module's path-selection guarantee.

### Missing Environment Variables

A minimal or unusual Windows process environment may omit both `WINDIR` and `SystemRoot`. In that case, the function still returns `powershell.exe`, but successful execution depends on the later launcher resolving that name.

### Non-Windows Builds

Both functions are guarded with `cfg(windows)`. They are not part of non-Windows builds, so Unix and macOS callers must use their platform-specific process and shell abstractions instead of expecting this module to provide a fallback there.

## Testing And Verification Guidance

Tests or diagnostics for this module should cover:

1. `WINDIR` points to a directory containing the expected PowerShell file, yielding an absolute path.
2. `WINDIR` is absent and `SystemRoot` points to a valid directory, yielding an absolute path.
3. Both variables are absent, yielding `powershell.exe`.
4. The selected directory exists but the candidate executable is missing, yielding the bare fallback.
5. The candidate path is not a regular file, yielding the bare fallback.
6. A valid absolute path is preferred over any executable with the same name found through `PATH`.

Because environment variables and filesystem state are process-wide inputs, tests should isolate or restore those inputs to avoid cross-test interference.

## Summary

Platform Powershell provides a small but security-relevant Windows boundary: it locates the standard PowerShell binary beneath the Windows System32 directory whenever possible and otherwise returns a caller-defined bare executable name. The implementation is stateless, Windows-only, and deliberately limited to path construction and file existence checking. Process execution, permissions, diagnostics, and recovery remain responsibilities of the surrounding OpenFrame client components.
