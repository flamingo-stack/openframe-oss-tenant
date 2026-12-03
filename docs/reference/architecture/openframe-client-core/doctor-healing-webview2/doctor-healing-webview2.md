# Doctor Healing Webview2

The Doctor Healing Webview2 module provides the Windows-specific remediation used when the OpenFrame client detects that the Microsoft Edge WebView2 Runtime is unavailable. It downloads Microsoft's Evergreen WebView2 bootstrapper, validates its Authenticode signature, runs it silently with elevated agent privileges, and polls the machine-wide runtime check before reporting whether healing succeeded.

The module is implemented in the OpenFrame OSS Library's Rust client and is consumed at runtime by the `openframe-client` in this repository. The implementation source is [`webview2_installer.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/webview2_installer.rs).

## Purpose And Scope

Doctor Healing Webview2 has one public operation:

```rust
pub async fn install() -> HealOutcome
```

Its responsibilities are deliberately narrow:

- On Windows, acquire the Evergreen WebView2 bootstrapper from Microsoft's permalink.
- Stage the installer in the agent's secured directory using a unique filename.
- Reject downloads that are not valid Microsoft-signed executables.
- Run the bootstrapper silently for a machine-wide installation.
- Allow delayed runtime registration by polling the existing WebView2 doctor check.
- Remove the staged installer on both successful and failed download or signature paths, and after installation verification.
- Return a healing result rather than exposing installer-specific errors to callers.

On non-Windows platforms, the operation does not attempt a download or installation. It immediately returns a failed outcome stating that WebView2 installation applies only to Windows.

## Position In The Doctor Healing Stack

The module is a leaf remediation component beneath the client doctor's healing subsystem. The surrounding doctor flow determines whether WebView2 is missing; this module performs the platform-specific repair and returns a `HealOutcome` to the broader healing coordinator.

```mermaid
flowchart TD
    DoctorChecks["Doctor Checks"] -->|"WebView2 check fails"| HealingCoordinator["Doctor Healing Coordinator"]
    HealingCoordinator -->|"invoke install()"| WebView2Installer["Doctor Healing Webview2"]
    WebView2Installer -->|"download and verify"| Microsoft["Microsoft WebView2 Bootstrapper"]
    WebView2Installer -->|"re-check registry state"| RuntimeCheck["WebView2 Runtime Check"]
    WebView2Installer -->|"return result"| HealingOutcome["HealOutcome"]
```

The module does not implement the detection logic itself. It reuses `check_webview2_runtime` from the doctor's checks module during post-install verification. It also relies on shared platform services for the secured directory and PowerShell path resolution.

## Architecture Overview

The implementation consists of one public function, one Windows-only orchestration function, and three Windows-only helpers:

| Component | Availability | Responsibility |
| --- | --- | --- |
| `install` | All platforms | Converts the platform-specific installation attempt into `HealOutcome::Healed` or `HealOutcome::Failed`. |
| `try_install` | Windows | Creates the staging path, downloads and validates the installer, runs it, verifies the runtime, and cleans up. |
| `download_bootstrapper` | Windows | Streams the HTTP response to disk with a timeout and maximum-size limit. |
| `verify_microsoft_signature` | Windows | Invokes PowerShell Authenticode validation and requires Microsoft Corporation as the signer. |
| `wait_for_machine_wide` | Windows | Repeatedly invokes the existing WebView2 runtime check while registration propagates. |

Compile-time platform gates keep Windows process, filesystem, and PowerShell behavior out of non-Windows builds. The public API remains available on every platform so callers do not need separate conditional dispatch, but non-Windows calls produce an explicit failure outcome.

## Installation Flow

The Windows path follows a staged and verified sequence rather than executing the downloaded response directly.

```mermaid
sequenceDiagram
    participant Caller as Doctor Healing Coordinator
    participant Installer as Doctor Healing Webview2
    participant Disk as Secured Directory
    participant Microsoft as Microsoft Bootstrapper URL
    participant PowerShell as PowerShell Authenticode Probe
    participant Runtime as WebView2 Runtime Check

    Caller->>Installer: install()
    Installer->>Disk: Create unique installer path
    Installer->>Microsoft: Download bootstrapper
    Microsoft-->>Installer: HTTP response body
    Installer->>Disk: Stream and flush capped file
    Installer->>PowerShell: Validate Authenticode signature
    PowerShell-->>Installer: Valid Microsoft signature
    Installer->>Disk: Run silent install
    Installer->>Runtime: Poll machine-wide registration
    Runtime-->>Installer: Pass or not detected
    Installer->>Disk: Remove staged installer
    Installer-->>Caller: Healed or Failed
```

### 1. Create A Protected Staging Path

`try_install` creates a filename in the platform `DirectoryManager` secured directory:

```text
MicrosoftEdgeWebView2Setup-{uuid}.exe
```

The UUID makes concurrent or repeated healing attempts use distinct paths. The parent directory is created if necessary. The secured directory is intended for agent-owned protected data and is appropriate for an executable that will be launched with elevated privileges.

### 2. Download The Bootstrapper

The installer URL is Microsoft's Evergreen WebView2 bootstrapper permalink:

```text
https://go.microsoft.com/fwlink/p/?LinkId=2124703
```

The HTTP client applies a 120-second download timeout and requires a successful HTTP status. The response is streamed in chunks directly to the staging file, avoiding an in-memory copy of the entire response. The accumulated size is capped at 32 MiB. If the cap is exceeded, the download fails and the staged file is removed by the caller.

The file is flushed before signature validation. Download failures include HTTP, response-body, file-creation, write, and flush errors through contextual error messages.

### 3. Verify The Microsoft Signature

Before execution, the module runs PowerShell with `-NoProfile` and `-NonInteractive` and calls `Get-AuthenticodeSignature` on the staged file. The signature must satisfy both conditions:

1. The Authenticode status is `Valid`.
2. The signer certificate subject contains `O=Microsoft Corporation`.

The probe has a 60-second timeout and is terminated if it hangs. A missing, invalid, or incorrectly signed file is never executed. The staged file is removed when validation fails.

### 4. Run The Silent Installation

The verified executable is launched with:

```text
/silent /install
```

The process is started without creating a visible console window. The client agent is expected to run elevated, commonly as `SYSTEM`; therefore the Evergreen bootstrapper installs the runtime machine-wide. The installation operation has a 600-second timeout and uses `kill_on_drop` so the bootstrapper is reaped if the timeout expires.

The implementation intentionally does not treat the bootstrapper's immediate exit as the only success signal. An updater child may continue finalizing the installation after the bootstrapper exits.

### 5. Verify Delayed Registration

After the installer process is started, `try_install` calls `wait_for_machine_wide`. This helper invokes `check_webview2_runtime` up to 12 times, waiting five seconds between attempts. A passing doctor check is sufficient to report success, even if the installer process has not yet returned successfully.

This ordering handles the case where machine-wide registry registration becomes visible shortly after the bootstrapper exits or its child process continues working.

### 6. Clean Up And Map The Result

The staged executable is removed after verification regardless of whether verification succeeds. The public `install` function maps outcomes as follows:

| Condition | Returned result |
| --- | --- |
| Runtime check passes during polling | `HealOutcome::Healed` |
| Download, signature, process, timeout, or verification error | `HealOutcome::Failed` containing formatted error context |
| Installer exits unsuccessfully and the runtime is not detected | `HealOutcome::Failed` with the exit status |
| Installer exits successfully but the runtime is not detected | `HealOutcome::Failed` stating that the runtime was not detected |
| Non-Windows target | `HealOutcome::Failed` stating that installation is Windows-only |

## Data And Control Boundaries

The module has no persistent database model and accepts no caller-supplied configuration. Its observable inputs and outputs are environmental:

```mermaid
flowchart LR
    CheckState["Existing WebView2 Check State"] --> Installer["Doctor Healing Webview2"]
    PlatformDirs["Secured Directory"] --> Installer
    PowerShellPath["System PowerShell Path"] --> Installer
    Network["Microsoft HTTPS Endpoint"] --> Installer
    Installer --> StagedFile["Temporary Signed Installer"]
    Installer --> RuntimeRegistry["Machine-Wide WebView2 Registration"]
    Installer --> Outcome["HealOutcome"]
```

### Inputs

- The target operating system, selected at compile time.
- The secured directory returned by `DirectoryManager::new().secured_dir()`.
- The PowerShell executable returned by `get_powershell_path()`.
- Network access to Microsoft's bootstrapper permalink.
- The current result of the shared `check_webview2_runtime` doctor check.

### Outputs And Side Effects

- A temporary executable file while healing is in progress.
- A machine-wide WebView2 Runtime installation on Windows when successful.
- A final `HealOutcome` for the healing coordinator.
- Informational tracing messages for download and installation stages.

The temporary installer is not intended to remain as an application asset. Cleanup is attempted after download failure, signature failure, and installation verification. Cleanup errors are deliberately ignored so they do not obscure the primary healing result.

## Safety And Reliability Controls

### Supply-Chain Validation

The module does not execute an arbitrary downloaded file. It first requires a valid Authenticode signature and a signer subject matching Microsoft Corporation. This is the main trust boundary between the network response and elevated process execution.

### Resource Limits

The download is streamed to disk and limited to 32 MiB. Separate timeouts bound the download, signature probe, and installer execution:

| Operation | Limit |
| --- | ---: |
| Bootstrapper download | 120 seconds |
| Authenticode probe | 60 seconds |
| Installer execution | 600 seconds |
| Runtime verification | 12 attempts, five seconds between attempts |

### Process Isolation

PowerShell is run without a user profile and without interactive input. Both PowerShell and the installer suppress a console window. The installer process is configured to be killed on timeout, preventing the parent task from waiting indefinitely.

### Delayed Completion Handling

The verification poll is intentionally independent of the install process status. This accommodates bootstrapper child processes and delayed registry visibility. Conversely, an installer exit code alone is not enough to report healing success: the machine-wide runtime check must pass.

## Failure Behavior And Diagnostics

Failures are returned as `HealOutcome::Failed(String)`. The error text from the Windows orchestration path is formatted with its context chain, so callers and logs can distinguish common stages such as:

- Creating the secured staging directory.
- Downloading or reading the bootstrapper response.
- Writing or flushing the staged file.
- Authenticode verification timeout or rejection.
- Installer timeout or process-launch failure.
- Non-success installer exit status.
- Successful installer exit without a passing runtime check.

The module does not retry the HTTP download or restart the installation internally. A higher-level doctor or healing flow can decide whether a later healing attempt is appropriate.

## Platform Behavior

| Target | Behavior |
| --- | --- |
| Windows | Performs the complete download, signature validation, silent installation, and polling workflow. |
| Non-Windows | Returns a failed outcome immediately; Windows-only constants and helpers are excluded at compile time. |

The module should therefore be treated as a Windows remediation, not as a cross-platform WebView abstraction. Other platforms may use different runtime checks or healing implementations elsewhere in the client.

## Operational Considerations

Successful healing requires all of the following:

- The agent has sufficient privileges for a machine-wide installation.
- The secured directory can be created and written.
- PowerShell is available at the path resolved by the platform helper.
- The host can reach Microsoft's bootstrapper endpoint within the download timeout.
- The downloaded file carries the expected Microsoft Authenticode signature.
- The WebView2 runtime becomes visible to the shared machine-wide doctor check within the polling window.

A failure in any prerequisite is surfaced as a failed healing outcome. Because the implementation uses Microsoft's Evergreen bootstrapper, the installed runtime version is selected by Microsoft's installer rather than by a version parameter in this module.

## Maintenance Notes

Changes to this module should preserve the ordering of download, signature verification, execution, and runtime verification. In particular:

- Do not execute the staged file before signature validation.
- Keep the download size cap and operation-specific timeouts bounded.
- Preserve cleanup on every path after a temporary installer is created.
- Keep the final success condition tied to `check_webview2_runtime`, not only to the process exit code.
- Reassess the signer-matching rule if Microsoft's certificate subject format changes.

The module's only public contract is `install`; the helper functions and Windows constants are implementation details guarded by conditional compilation.
