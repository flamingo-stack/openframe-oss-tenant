# Platform Windows Path Migration

## Introduction

The Platform Windows Path Migration module performs a one-time, repeatable repair of the machine-wide Windows `PATH` registry value. It addresses a compatibility regression in which a previous implementation wrote the value as `REG_SZ` instead of preserving `REG_EXPAND_SZ`. When that happens, variables such as `%SystemRoot%` are no longer expanded and standard Windows tools can become unreachable through `PATH`.

The module is implemented by the `run` function in the OpenFrame OSS Library's `openframe_agent_lib` artifact. The tenant repository runs that library through its OpenFrame client. The source implementation is available in [windows_path_migration.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_path_migration.rs).

## Purpose and Scope

Platform Windows Path Migration has a deliberately narrow responsibility:

- Open the machine environment registry key with read and write access.
- Read the raw `Path` registry value, including its registry type.
- Detect a `REG_SZ` value that still contains percent-delimited environment variables.
- Re-encode the existing path as UTF-16LE and write it back as `REG_EXPAND_SZ`.
- Leave already-correct values and non-expandable values unchanged.
- Log a successful repair at info level.
- Convert any failure into a warning rather than propagating an error from `run`.

It does not construct a new `PATH`, normalize path separators, remove duplicate entries, expand variables into literal paths, or repair user-scope environment variables. The implementation targets the machine-scope value only.

## Position in the OpenFrame Client

The module belongs to the platform layer of the Rust OpenFrame client. It is adjacent in the module tree to Windows cleanup, Windows update scripts, Windows updater launching, permissions, directories, service management, and PowerShell integration. Those neighboring modules provide the surrounding Windows lifecycle capabilities, but this module only repairs the registry representation of the machine `PATH` value.

The available component list identifies `run` as the module's only public core component. No caller is included in the supplied component code, so the exact startup call site is not established here. The function is explicitly designed to be safe when invoked during repeated client starts.

```mermaid
flowchart LR
    Client["OpenFrame Client Startup"] --> Migration["Platform Windows Path Migration"]
    Migration --> Registry["Windows Machine Environment Registry"]
    Registry --> Tools["Windows Tools Using PATH"]
    Migration -.-> Logging["Tracing Logs"]
```

## Registry Target

The function opens `HKEY_LOCAL_MACHINE` and then accesses this subkey:

```text
SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Environment
```

Within that key, it reads the raw value named `Path`. Reading the raw value is important because a typed registry read would not by itself expose the distinction the migration needs to repair. The relevant registry types are:

| Registry type | Meaning in this module | Action |
| --- | --- | --- |
| `REG_SZ` | Plain string. This can be incorrect when the string contains environment-variable references. | Inspect the text for `%`; repair when found. |
| `REG_EXPAND_SZ` | Expandable string, appropriate for references such as `%SystemRoot%`. | Leave unchanged. |
| Any other type | Not a migration target. | Leave unchanged. |

The code uses `KEY_READ | KEY_WRITE`, so the process must have sufficient permission to modify the machine environment key. Permission errors are handled by the function's warning path.

## Processing Flow

The migration is guarded by several checks. Each early return makes the operation idempotent and limits changes to the known compatibility case.

```mermaid
flowchart TD
    Start["run()"] --> Open["Open HKLM machine environment key"]
    Open --> Read["Read raw Path value"]
    Read --> Type{{"Value type is REG_SZ?"}}
    Type -->|"No"| Noop["Return without changes"]
    Type -->|"Yes"| Decode["Decode UTF-16LE bytes"]
    Decode --> Variable{{"Path contains %?"}}
    Variable -->|"No"| Noop
    Variable -->|"Yes"| Encode["Encode path as UTF-16LE with terminator"]
    Encode --> Write["Write Path as REG_EXPAND_SZ"]
    Write --> Success["Log successful repair"]
    Open -.-> Failure["Warn and return"]
    Read -.-> Failure
    Write -.-> Failure
```

### 1. Open the Machine Environment Key

`run` obtains the predefined `HKEY_LOCAL_MACHINE` handle and opens the Session Manager environment subkey with both read and write flags. If the key cannot be opened, processing stops and a warning is emitted.

### 2. Read the Raw `Path` Value

The function calls `get_raw_value("Path")`. The returned `RegValue` supplies both the raw bytes and the registry type. If the type is anything other than `REG_SZ`, the function returns successfully without changing the value.

This check prevents the migration from rewriting values that are already expandable or that use a type outside the migration's intended compatibility boundary.

### 3. Decode the Existing String

For a `REG_SZ` value, the bytes are interpreted as little-endian UTF-16 code units. The implementation:

1. Groups the byte sequence into two-byte chunks.
2. Converts each chunk with little-endian ordering.
3. Builds a UTF-16 string using loss-tolerant decoding.
4. Removes trailing null characters.

The decoded string is retained as text rather than reconstructed from individual path entries. Consequently, the migration preserves the existing ordering, separators, variable references, and other content.

### 4. Detect Expandable Content

The function checks whether the decoded path contains `%`. A percent sign is used as the migration's practical indicator that the value may contain an environment-variable reference such as `%SystemRoot%`.

If no percent sign is present, the function returns without changing the registry value. This avoids changing plain `REG_SZ` paths that do not exhibit the compatibility problem.

### 5. Rewrite Only the Registry Type

When the type and content meet the migration criteria, the function logs the transition and re-encodes the unchanged path text as UTF-16LE. It appends a two-byte null terminator and writes a new raw registry value with type `REG_EXPAND_SZ`.

The path text is not expanded during migration. The operation changes the registry metadata so Windows can expand variables when the value is subsequently consumed.

### 6. Report the Outcome

A successful write produces an info-level message indicating that the `PATH` registry type was repaired successfully. Any error from opening, reading, decoding-related processing, or writing is captured by the outer result expression and reported with a warning:

```text
Failed to check/repair PATH registry type: <error>
```

The `run` function does not return a result, so callers do not receive a failure value from this operation.

## Data Transformation

The transformation preserves the path string while changing its registry representation.

```mermaid
flowchart LR
    Raw["REG_SZ raw bytes"] --> Decode["UTF-16LE decode"]
    Decode --> Inspect["Check for percent-delimited variables"]
    Inspect --> Preserve["Preserve path text"]
    Preserve --> Encode["UTF-16LE encode"]
    Encode --> Metadata["Set registry type to REG_EXPAND_SZ"]
    Metadata --> Expand["Windows expands variables when consumed"]
```

Conceptually, the operation is:

```text
Before: registry type = REG_SZ
        value        = %SystemRoot%\\system32;C:\\Windows\\System32\\...

After:  registry type = REG_EXPAND_SZ
        value        = %SystemRoot%\\system32;C:\\Windows\\System32\\...
```

The example illustrates the type change only. The module does not guarantee a particular path ordering or exact value contents.

## Idempotency and Safety Properties

The function is safe to call on every startup because its state transitions are one-way for the targeted condition:

- A value already stored as `REG_EXPAND_SZ` exits before decoding or writing.
- A `REG_SZ` value without `%` exits without modification.
- After a matching value is repaired, the next invocation observes `REG_EXPAND_SZ` and exits.
- The original path text is preserved rather than rebuilt from a platform-specific list.
- No user-scope registry key is touched.
- No process environment is broadcast or refreshed by this function; processes that already loaded environment variables may require the normal Windows restart or environment-refresh behavior to observe changes.

The migration is therefore best understood as a registry metadata repair, not as a general environment refresh utility.

## Failure Behavior

Failures are intentionally non-fatal to the caller. The function wraps the complete operation in an `anyhow::Result` closure and logs a warning if the result is an error. This behavior allows the client to continue its startup path even when:

- The machine environment key cannot be opened.
- The process lacks permission to read or write the key.
- The `Path` value is missing.
- The raw value cannot be decoded or written.
- Windows rejects the requested registry update.

This design favors client availability over making PATH repair a hard startup prerequisite. Operators should treat the warning as an environmental remediation signal, especially if later startup operations depend on executables resolved through `PATH`.

## Logging and Observability

The implementation uses the Rust `tracing` macros `info!` and `warn!`:

| Event | Level | Meaning |
| --- | --- | --- |
| `Repairing PATH registry type: REG_SZ -> REG_EXPAND_SZ` | Info | A matching migration was detected and the write is about to occur. |
| `PATH registry type repaired successfully` | Info | The registry write completed. |
| `Failed to check/repair PATH registry type: ...` | Warn | The operation failed and no error was returned to the caller. |

There is no metric, return enum, or structured migration status in the supplied implementation. Operational verification therefore relies on the tracing output and inspection of the machine registry value.

## Security and Permission Considerations

The target is under `HKEY_LOCAL_MACHINE`, which is machine-wide and potentially affects every user and service. The write operation should therefore run only in a context authorized to modify system environment configuration. The implementation requests write access directly and relies on Windows registry permissions to enforce authorization.

The migration does not accept a path or registry location from external input. Its fixed key and fixed value name reduce the risk of redirecting the operation to an unintended registry location. It also preserves the existing value instead of accepting or injecting new executable directories.

## Operational Verification

A maintainer diagnosing a Windows client can verify the behavior by checking the following conditions in sequence:

1. The machine environment key exists.
2. The `Path` value is present.
3. The value contains references such as `%SystemRoot%` when variable expansion is expected.
4. The registry type is `REG_EXPAND_SZ` after the client invokes the migration.
5. The client log contains the success message, or a warning that explains why the repair was skipped or failed.
6. A newly started process can resolve expected system tools through its environment.

The module does not itself verify that `ping.exe`, `ipconfig.exe`, or another executable can be launched. Such checks belong to broader client diagnostics and execution components.

## Relationship to Other Client Responsibilities

Platform Windows Path Migration supports, but does not replace, the broader Windows client platform responsibilities represented in the supplied module tree:

- Windows permissions and service modules govern administrative access and service lifecycle.
- Windows PowerShell and executor modules provide command execution mechanisms.
- Windows update scripts and updater launchers manage binary update workflows.
- Windows cleanup and uninstall modules remove obsolete files and installations.
- Platform directories and binary-writing modules manage installation and executable paths.
- Doctor checks can expose environmental problems, but the supplied code does not establish a direct caller relationship to this migration.

These relationships describe the functional neighborhood of the module. The supplied component code proves the registry repair behavior, but not the exact ordering of these modules at runtime.

## API Summary

### `run`

- **Module path:** `openframe-oss-lib.clients.openframe-client.src.platform.windows_path_migration`
- **Signature:** `pub fn run()`
- **Inputs:** None
- **Output:** Unit `()`
- **Platform:** Windows registry environment
- **Side effect:** Conditionally rewrites the machine `Path` value's registry type
- **Repeatability:** Safe to invoke repeatedly
- **Error model:** Logs a warning and returns normally when the operation fails

## Design Rationale

The implementation addresses a subtle but consequential Windows distinction: `REG_SZ` and `REG_EXPAND_SZ` can contain similar visible text, but Windows treats environment-variable references differently based on the registry type. Correcting the type rather than replacing the value minimizes risk and makes the migration compatible with existing installations.

The narrow detection rule, early exits, and non-fatal error handling make the operation suitable for an upgrade or startup compatibility hook. The trade-off is that malformed or unusual values are not comprehensively repaired; the function intentionally handles only the known regression pattern.
