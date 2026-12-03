# Platform Powershell

Platform Powershell is the Windows-specific executable-resolution module used by the OpenFrame client. It identifies the Windows PowerShell binary in the same way that RMM scripts invoke it: by preferring the absolute `System32` path and falling back to the bare executable name when the expected installation cannot be found.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client distributed by OpenFrame OSS Tenant. Its source is [`clients/openframe-client/src/platform/powershell.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/powershell.rs).

## Purpose And Scope

Platform Powershell provides two small, focused operations:

- `get_powershell_path` returns the preferred Windows PowerShell executable path.
- `resolve_system32_exe` resolves any executable relative to the Windows `System32` directory and provides a caller-supplied fallback name.

The module does not execute commands, parse PowerShell scripts, manage process lifetime, or validate PowerShell policy. Those responsibilities belong to the client’s execution and platform layers. This module only determines which executable identifier should be passed to those layers.

## Position In The Client Architecture

The module is part of the Rust `openframe_agent_lib` artifact, version `v0.0.5` in the tenant’s dependency graph. The client’s platform code uses this resolution boundary so higher-level execution code does not need to duplicate Windows directory discovery or fallback behavior.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Platform["Platform Powershell"]
    Platform --> Resolver["System32 Executable Resolver"]
    Resolver --> Environment["WINDIR or SystemRoot"]
    Resolver --> FileSystem["Windows File System"]
    Platform --> Result["PowerShell Executable Path"]
```

### Architectural Responsibilities

| Responsibility | Behavior |
|---|---|
| Platform selection | Compiled only for Windows through conditional compilation. |
| Environment discovery | Reads `WINDIR`, then `SystemRoot` if `WINDIR` is unavailable. |
| Path construction | Joins the discovered Windows directory with a caller-provided System32-relative path. |
| File validation | Accepts the constructed path only when it identifies an existing file. |
| Fallback | Returns the caller-provided bare executable name when the environment or file check fails. |
| Security alignment | Prefers an absolute system path so a `PATH` entry cannot shadow the intended executable. |

## Public Components

### `get_powershell_path`

`get_powershell_path() -> String` returns the path used for Windows PowerShell execution.

On Windows, it calls `resolve_system32_exe` with:

- Relative path: `System32\\WindowsPowerShell\\v1.0\\powershell.exe`
- Fallback: `powershell.exe`

When the expected file exists beneath the Windows directory, the result is an absolute path such as `C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe`. If the Windows directory cannot be discovered or the file is absent, the function returns `powershell.exe`.

The function is guarded by `cfg(windows)`, so it is not compiled as a public implementation on non-Windows targets.

### `resolve_system32_exe`

`resolve_system32_exe(system32_rel: &str, bare: &str) -> String` is the reusable resolver behind the PowerShell-specific helper.

Its algorithm is:

1. Read the `WINDIR` environment variable.
2. If `WINDIR` is not present, read `SystemRoot`.
3. Convert the selected value to a path.
4. Append `system32_rel`.
5. Return the resulting path if it is an existing file.
6. Otherwise, return `bare` unchanged.

This helper is also Windows-only. It accepts arbitrary relative executable paths under the discovered Windows directory, which keeps the environment lookup and existence-checking logic independent from the particular executable being resolved.

## Resolution Flow

```mermaid
flowchart TD
    Start["Request PowerShell Path"] --> Select["Read WINDIR"]
    Select --> HasWindir{{"WINDIR Available?"}}
    HasWindir -->|"Yes"| UseWindir["Use WINDIR"]
    HasWindir -->|"No"| SelectRoot["Read SystemRoot"]
    SelectRoot --> HasRoot{{"SystemRoot Available?"}}
    HasRoot -->|"Yes"| UseRoot["Use SystemRoot"]
    HasRoot -->|"No"| Fallback["Return powershell.exe"]
    UseWindir --> Join["Join Windows Directory and System32 Path"]
    UseRoot --> Join
    Join --> Exists{{"Resolved Path Is A File?"}}
    Exists -->|"Yes"| Absolute["Return Absolute Path"]
    Exists -->|"No"| Fallback
```

## Data And Control Flow

The module has no persistent state and does not write to disk. Its inputs are process environment variables and a relative path supplied by the caller. Its output is an owned `String`, allowing the caller to retain the resolved value independently of the temporary `PathBuf` used during resolution.

```mermaid
sequenceDiagram
    participant Caller as OpenFrame Client
    participant Helper as get_powershell_path
    participant Resolver as resolve_system32_exe
    participant Env as Process Environment
    participant FS as Windows File System
    Caller->>Helper: Request executable path
    Helper->>Resolver: Provide System32 relative path and fallback
    Resolver->>Env: Read WINDIR
    alt WINDIR is absent
        Resolver->>Env: Read SystemRoot
    else WINDIR is present
        Resolver->>Resolver: Keep WINDIR
    end
    Resolver->>FS: Check constructed path
    alt File exists
        FS-->>Resolver: Existing file
        Resolver-->>Helper: Absolute path
    else File is missing or directory is unavailable
        FS-->>Resolver: Failed check
        Resolver-->>Helper: Bare fallback name
    end
    Helper-->>Caller: String path
```

## Environment And Path Semantics

### Environment Precedence

`WINDIR` has priority over `SystemRoot`. `SystemRoot` is a compatibility fallback for environments where `WINDIR` is not defined. The resolver does not merge, normalize, or otherwise modify either value before constructing the path.

### Relative Path Handling

The PowerShell helper supplies a path relative to the Windows directory. Because the relative value begins with `System32`, the resulting path targets the system executable location rather than relying on command lookup through `PATH`.

The generic resolver uses `PathBuf::join`, so path separators are handled by the target platform’s path implementation. It then uses `is_file`, which rejects a directory with the same name and only accepts a regular file-like filesystem entry supported by the operating system.

### Fallback Semantics

The fallback is deliberately returned as provided. For PowerShell, that value is `powershell.exe`. The fallback does not guarantee that the executable can be launched; it delegates final command lookup and launch errors to the caller’s execution layer.

## Security And Reliability Considerations

The absolute-path preference supports two operational requirements:

1. **Avoiding `PATH` shadowing:** a malicious or unintended `powershell.exe` earlier in `PATH` cannot replace the explicitly resolved system binary when the absolute path is available.
2. **Matching execution policy allowlists:** security tools that permit PowerShell by its known system path can recognize the same path used by RMM scripts.

The fallback is necessary for resilience. Some restricted, damaged, or unusual Windows environments may not expose the expected environment variable or filesystem path. In those cases, returning the conventional executable name allows the higher-level execution path to attempt normal Windows command resolution and report the actual launch result.

The module does not treat an environment variable as proof that the file exists. It always checks the joined path before returning it.

## Platform Boundary

Both functions are compiled under `cfg(windows)`. This keeps Windows-specific environment and filesystem behavior out of non-Windows builds. The surrounding OpenFrame client can still expose cross-platform execution abstractions, while selecting this implementation only when the target is Windows.

```mermaid
flowchart LR
    Build["Client Build"] --> Target{{"Windows Target?"}}
    Target -->|"Yes"| Include["Compile Platform Powershell"]
    Target -->|"No"| Exclude["Exclude Windows Resolver"]
    Include --> Runtime["Windows PowerShell Resolution"]
    Exclude --> Other["Use Other Platform Implementation"]
```

## Integration With The OpenFrame Client

Platform Powershell sits below client behaviors that need to invoke Windows PowerShell, including platform execution and operational script flows. The integration pattern is intentionally narrow:

1. A higher-level client component requests the PowerShell executable path.
2. `get_powershell_path` applies the standard Windows PowerShell relative path and fallback.
3. The returned string is supplied to the client’s command execution machinery.
4. The execution machinery is responsible for arguments, privilege requirements, process creation, output capture, and exit-status handling.

This separation means callers do not need to know whether the selected executable came from the absolute `System32` path or from the bare fallback name.

## Failure Modes

| Condition | Resolver result | Responsibility after return |
|---|---|---|
| `WINDIR` exists and the PowerShell file exists | Absolute path under `WINDIR` | Caller launches the selected path. |
| `WINDIR` is absent and `SystemRoot` plus the file exists | Absolute path under `SystemRoot` | Caller launches the selected path. |
| Both environment variables are absent | `powershell.exe` | Caller handles command lookup or launch failure. |
| Windows directory is present but the file is absent | `powershell.exe` | Caller handles fallback resolution or launch failure. |
| Environment value is unusable for the constructed path | `powershell.exe` | Caller records or reports the execution error. |

The module returns no `Result` or structured diagnostic. This is appropriate for its small contract, but it also means callers that need diagnostics must log the selected value and capture failures from the subsequent execution operation.

## Testing And Maintenance Guidance

Changes to this module should preserve the following behavioral invariants:

- Prefer `WINDIR` over `SystemRoot`.
- Verify the candidate with a file existence check before returning it.
- Preserve the caller’s fallback string exactly.
- Keep the PowerShell-specific relative path anchored under `System32`.
- Keep Windows-only behavior behind conditional compilation.
- Avoid moving command execution concerns into the resolver.

Useful test scenarios include an existing `WINDIR` candidate, a `SystemRoot` fallback candidate, missing environment variables, and a missing candidate file. Tests should also verify that a directory named like the executable does not qualify as the resolved file.

## Source And Version Context

The implementation documented here comes from the OpenFrame OSS Library source file at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. The tenant consumes the related Rust client artifact as `openframe_agent_lib` version `v0.0.5`.
