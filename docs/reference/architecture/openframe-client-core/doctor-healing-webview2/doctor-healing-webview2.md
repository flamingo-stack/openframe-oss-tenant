# Doctor Healing Webview2

## Overview

The Doctor Healing Webview2 module repairs a missing or unusable Microsoft WebView2 Runtime on Windows machines. It implements the `install` healing action used by the OpenFrame client’s doctor subsystem and returns a healing outcome rather than exposing installer details to the caller.

The implementation is provided by the OpenFrame OSS Library’s `openframe_agent_lib` artifact and is executed by this repository’s OpenFrame client. The source file is [`webview2_installer.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/webview2_installer.rs).

At a high level, the module:

1. Creates a uniquely named staging path in the client’s secured directory.
2. Downloads Microsoft’s Evergreen WebView2 bootstrapper with a bounded response size.
3. Verifies the downloaded executable with a Microsoft Authenticode signature check.
4. Runs the installer silently and without creating a console window.
5. Polls the existing WebView2 runtime check until machine-wide registration is visible.
6. Removes the temporary installer and maps success or failure to `HealOutcome`.

The module is intentionally Windows-specific. On other operating systems, `install` returns a failed outcome explaining that WebView2 installation is only applicable on Windows.

## Module Position

Doctor Healing Webview2 is a leaf action beneath the OpenFrame client’s doctor healing subsystem. The surrounding doctor layers provide the check and remediation model; this module supplies the concrete remediation for the WebView2 runtime check.

```mermaid
flowchart TD
    DoctorCore["Doctor Core"] --> DoctorHealing["Doctor Healing"]
    DoctorHealing --> WebviewHealing["Doctor Healing Webview2"]
    WebviewHealing --> RuntimeCheck["WebView2 Runtime Check"]
    WebviewHealing --> DirectoryManager["Secured Directory"]
    WebviewHealing --> PowerShell["PowerShell Authenticode Probe"]
    WebviewHealing --> Bootstrapper["Microsoft WebView2 Bootstrapper"]
```

The module does not implement the diagnostic check itself. Verification is delegated to `check_webview2_runtime`, which supplies the final machine-wide runtime state after installation.

## Responsibilities

### Installation Orchestration

The public `install` function is asynchronous and is the module’s only exposed operation. On Windows, it delegates to the internal installation sequence and converts the result as follows:

- A completed installation followed by a successful runtime verification returns `HealOutcome::Healed`.
- Any error is formatted into a diagnostic string and returned as `HealOutcome::Failed`.

On non-Windows targets, the function immediately returns `HealOutcome::Failed` with the message `WebView2 install is only applicable on Windows`.

### Secure Staging

The Windows implementation creates an installer path below `DirectoryManager::new().secured_dir()`. The filename contains a generated UUID, for example `MicrosoftEdgeWebView2Setup-{uuid}.exe`, which avoids collisions between concurrent or repeated attempts and makes the staging name difficult to predict.

The parent directory is created before downloading. If setup, download, verification, or execution fails, the temporary executable is removed on the relevant failure path. The normal path also removes it after the verification poll completes.

### Bounded Download

The bootstrapper is fetched from Microsoft’s Evergreen permalink:

`https://go.microsoft.com/fwlink/p/?LinkId=2124703`

The downloader uses a `reqwest` client with a 120-second request timeout, requires a successful HTTP status, and streams response chunks directly to disk. It tracks the number of bytes written and rejects a response larger than 32 MiB. This prevents an unexpectedly large response from exhausting agent memory or leaving an unbounded installer artifact on disk.

### Authenticity Verification

Before execution, the module invokes the system PowerShell executable returned by `get_powershell_path`. The PowerShell probe calls `Get-AuthenticodeSignature` and accepts the file only when:

- The signature status is `Valid`.
- The signer certificate subject contains `O=Microsoft Corporation`.

The probe runs with `-NoProfile` and `-NonInteractive`, has a 60-second timeout, and is configured to terminate the probe process if the timeout future drops it. A failed status, missing signature, unexpected signer, or probe error prevents installer execution.

### Silent Machine-Wide Installation

The bootstrapper is started with `/silent /install`. The client is expected to run elevated, including as `SYSTEM`, so the bootstrapper installs the runtime machine-wide without requiring interactive user input. The process is created with the Windows `CREATE_NO_WINDOW` flag to avoid displaying a console window.

The installation operation has a 600-second timeout. The process is configured with `kill_on_drop(true)`, but the implementation explicitly accounts for a possible child updater that may continue after the bootstrapper exits by polling the runtime registration separately.

### Post-Installation Verification

The module does not treat a successful process exit as sufficient. After the installer operation is started, it calls `wait_for_machine_wide`, which invokes `check_webview2_runtime` up to 12 times with a five-second interval between attempts. A pass result from the check is the authoritative indication that the runtime is available machine-wide.

This design handles the delay between bootstrapper completion and registry registration. If the runtime becomes visible during polling, installation is considered healed even if the bootstrapper’s final process status is not yet the primary success signal.

## Architecture

```mermaid
flowchart LR
    Install["install()"] --> PlatformGate{{"Windows?"}}
    PlatformGate -->|"No"| Unsupported["Failed: Windows only"]
    PlatformGate -->|"Yes"| TryInstall["try_install()"]
    TryInstall --> Stage["Create secured UUID path"]
    Stage --> Download["Stream bootstrapper to disk"]
    Download --> Signature["Verify Microsoft signature"]
    Signature --> Execute["Run silent installer"]
    Execute --> Poll["Poll machine-wide runtime check"]
    Poll -->|"Pass"| Healed["Healed"]
    Poll -->|"No pass"| Status["Inspect installer result"]
    Status --> Failed["Failed with diagnostic"]
    Healed --> Cleanup["Remove staged executable"]
    Failed --> Cleanup
```

The platform gate is implemented with conditional compilation. Windows-only constants and helper functions are excluded from non-Windows builds, while the public function remains available so callers can receive a consistent failure outcome on unsupported platforms.

## Processing Flow

```mermaid
sequenceDiagram
    participant D as Doctor Healing
    participant W as WebView2 Installer
    participant F as Secured File System
    participant M as Microsoft Download
    participant P as PowerShell
    participant I as Bootstrapper
    participant R as Runtime Registry Check

    D->>W: install()
    W->>F: Create UUID-named staging path
    W->>M: Download Evergreen bootstrapper
    M-->>W: Stream response chunks
    W->>F: Write and flush executable
    W->>P: Verify Authenticode signature
    P-->>W: Valid Microsoft signature
    W->>I: Run /silent /install
    loop Up to 12 verification attempts
        W->>R: Check machine-wide WebView2 registration
        R-->>W: Pass or not yet registered
    end
    W->>F: Remove temporary executable
    W-->>D: Healed or Failed
```

The sequence deliberately separates download, trust validation, execution, and verification. A file that downloads successfully is not trusted until the signature probe passes, and a process that exits successfully is not considered sufficient until the runtime check passes.

## Public API

### `install`

```rust
pub async fn install() -> HealOutcome
```

`install` is the module boundary used by the doctor healing layer. It has no input parameters because the target runtime, download source, installer arguments, and verification policy are fixed by the implementation.

Possible outcomes:

| Outcome | Meaning |
| --- | --- |
| `HealOutcome::Healed` | The WebView2 runtime was detected machine-wide after the installation attempt. |
| `HealOutcome::Failed(message)` | The platform was unsupported or one of the installation stages failed. The message contains the formatted error context. |

The exact `HealOutcome` type is defined by the parent doctor healing module. This module consumes it to report the result and does not define a separate WebView2-specific result type.

## Constants And Operational Limits

| Constant | Value | Purpose |
| --- | ---: | --- |
| `BOOTSTRAPPER_URL` | Microsoft Evergreen permalink | Selects the WebView2 bootstrapper source. |
| `DOWNLOAD_TIMEOUT` | 120 seconds | Bounds the HTTP download operation. |
| `MAX_BOOTSTRAPPER_BYTES` | 32 MiB | Caps the streamed installer response. |
| `SIGNATURE_TIMEOUT` | 60 seconds | Bounds the PowerShell signature probe. |
| `INSTALL_TIMEOUT` | 600 seconds | Allows the bootstrapper to download and install the full runtime. |
| `VERIFY_ATTEMPTS` | 12 | Maximum registry verification checks. |
| `VERIFY_POLL_INTERVAL` | 5 seconds | Delay between verification checks. |
| `CREATE_NO_WINDOW` | `0x0800_0000` | Prevents a Windows console window for child processes. |

The verification window is at most approximately 55 seconds of polling delay after the first check, excluding the check execution time. The installer itself is allowed up to 10 minutes.

## Failure Behavior

Failures are intentionally collapsed into `HealOutcome::Failed` at the public boundary, while internal `anyhow` contexts preserve the stage that failed. Relevant failure cases include:

- The secured staging directory cannot be created.
- The HTTP client cannot be built.
- The download cannot be completed or returns a non-success status.
- The streamed response exceeds 32 MiB.
- The installer cannot be written or flushed.
- The executable fails the Microsoft Authenticode check.
- PowerShell cannot be started or the signature probe times out.
- The bootstrapper times out or cannot be started.
- The installer exits unsuccessfully.
- The installer exits successfully but the machine-wide runtime is still not detected.

When download or signature verification fails, the temporary file is removed before the error is returned. After execution, the module removes the staged file whether verification succeeds or the installation result must be inspected.

## Security And Reliability Considerations

### Trust Before Execution

The downloaded executable is never run before the Authenticode probe confirms both a valid signature and the expected Microsoft organization subject. This protects the elevated installation path from executing an unsigned or unexpectedly signed response.

### Resource Bounds

The HTTP response is streamed to disk rather than collected in memory. The 32 MiB limit, download timeout, signature timeout, and installer timeout provide independent bounds for the main external operations.

### Least-Lifetime Artifact

The bootstrapper is placed in the secured directory, given an unguessable name, and removed after the attempt. The implementation does not retain the downloaded installer as a reusable cache.

### Asynchronous Verification

The separate registry polling phase compensates for delayed runtime registration and for bootstrapper child processes that may finish their work after the parent process status is available.

### Non-Interactive Execution

Both PowerShell and the installer are launched without interactive profiles or visible windows. This is necessary because the doctor healing path is intended to run unattended as part of an agent process.

## Dependencies And Collaborators

The module’s direct collaborators are:

- **Doctor healing outcome model**: Supplies `HealOutcome`, including healed and failed states.
- **Directory manager**: Supplies the secured directory used for staging the executable.
- **PowerShell path resolver**: Supplies the platform-appropriate PowerShell executable.
- **WebView2 runtime check**: Determines whether machine-wide registration is present after installation.
- **Rust asynchronous runtime**: Provides filesystem access, process execution, timeouts, and polling delays through Tokio.
- **HTTP client**: Downloads the bootstrapper and validates the HTTP response through `reqwest`.

At the repository level, the implementation is consumed through the `openframe_agent_lib` dependency supplied by the OpenFrame OSS Library. The repository’s ecosystem metadata records that the corresponding Rust library dependency is pinned to version `v0.0.5`.

## Maintenance Guidance

Changes to this module should preserve the following invariants:

1. Do not execute a downloaded installer before authenticity verification.
2. Keep download, signature, installer, and verification operations bounded by timeouts or attempt limits.
3. Keep the response-size cap in place when changing the downloader.
4. Preserve cleanup on every path after a staged file is created.
5. Continue verifying machine-wide runtime registration rather than relying only on process exit status.
6. Keep unsupported platforms represented by a normal failed healing outcome.
7. Treat changes to the Microsoft permalink, signer predicate, installer arguments, or staging location as security-sensitive.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library:

- [`clients/openframe-client/src/doctor/healing/webview2_installer.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/webview2_installer.rs)
