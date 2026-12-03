# Doctor Healing Webview2

The Doctor Healing Webview2 module provides the Windows-specific remediation used when the OpenFrame client cannot detect the Microsoft WebView2 Runtime. It downloads Microsoft's Evergreen WebView2 bootstrapper, validates its Authenticode signature, runs it silently with machine-wide privileges, and polls the runtime check until registration is visible.

The module is implemented in the OpenFrame OSS Library and executed by the `openframe-client` shipped by OpenFrame OSS Tenant. The implementation source is [`webview2_installer.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/webview2_installer.rs).

## Purpose and Scope

Doctor Healing Webview2 is intentionally narrow:

- It repairs a missing or unregistered WebView2 Runtime on Windows.
- It uses the Microsoft Evergreen bootstrapper rather than embedding a runtime package.
- It prevents untrusted or unexpectedly large downloads from being executed.
- It verifies installation through the existing WebView2 doctor check instead of trusting the installer exit status alone.
- It reports the result through the shared `HealOutcome` type.

On non-Windows platforms, the module does not attempt a download or installation. It immediately returns a failed outcome stating that WebView2 installation is only applicable on Windows.

## Position in the Client

The module is a child of the OpenFrame client doctor healing subsystem. The surrounding doctor flow identifies a failed WebView2 runtime check, while the healing layer selects this installer as the remediation. The installer itself delegates runtime detection back to the WebView2 doctor check after the bootstrapper completes.

```mermaid
flowchart TD
    DoctorCheck["WebView2 Runtime Check"] --> Healing["Doctor Healing"]
    Healing --> Installer["Doctor Healing Webview2 install()"]
    Installer --> Bootstrapper["Microsoft Evergreen Bootstrapper"]
    Installer --> Verification["WebView2 Runtime Check"]
    Verification --> Outcome["HealOutcome"]
```

The implementation belongs to the `openframe_agent_lib` Rust artifact at version `v0.0.5`, consumed by this repository's client service. The tenant repository packages and deploys the resulting OpenFrame client as part of the broader OpenFrame service environment; the actual installer logic remains in the upstream library source linked above.

## Architecture Overview

The module has one public operation and several Windows-only internal stages. Compile-time configuration keeps the Windows implementation out of non-Windows builds while preserving a stable asynchronous `install` entry point.

```mermaid
flowchart LR
    Entry["install()"] --> Platform["Platform Selection"]
    Platform -->|"Windows"| TryInstall["try_install()"]
    Platform -->|"Non-Windows"| Unsupported["Failed Outcome"]
    TryInstall --> Stage["Secured Staging"]
    Stage --> Download["Download Bootstrapper"]
    Download --> Signature["Verify Authenticode Signature"]
    Signature --> Execute["Run Silent Installer"]
    Execute --> Poll["Poll Machine-Wide Runtime"]
    Poll --> Healed["Healed Outcome"]
    Poll --> Failed["Failed Outcome"]
```

### Public Entry Point

`install()` is asynchronous and returns `HealOutcome`:

- On Windows, it awaits `try_install()` and maps success to `HealOutcome::Healed`.
- Any error is formatted into `HealOutcome::Failed` so callers receive a diagnostic string rather than an uncaught installation error.
- On non-Windows platforms, it returns `HealOutcome::Failed` with an applicability message.

### Internal Stages

The Windows path is split into focused operations:

1. `try_install()` chooses a randomized executable path in the secured directory and coordinates the complete remediation.
2. `download_bootstrapper()` streams the response to disk with a total-size cap.
3. `verify_microsoft_signature()` invokes PowerShell's Authenticode probe and requires a valid Microsoft signer.
4. The bootstrapper is launched with silent installation arguments.
5. `wait_for_machine_wide()` repeatedly invokes `check_webview2_runtime()` and accepts the repair only when the registry-backed check passes.

## Installation Flow

```mermaid
sequenceDiagram
    participant D as Doctor Healing
    participant I as Installer
    participant S as Secured Directory
    participant M as Microsoft Download
    participant P as PowerShell
    participant W as WebView2 Bootstrapper
    participant R as Runtime Check

    D->>I: install()
    I->>S: Create randomized installer path
    I->>M: Download Evergreen bootstrapper
    M-->>I: Stream executable bytes
    I->>P: Verify Authenticode signature
    P-->>I: Valid Microsoft signature
    I->>W: Run /silent /install
    I->>R: Check machine-wide runtime
    R-->>I: Pass or retry
    I->>S: Remove staged installer
    I-->>D: Healed or Failed
```

The verification phase runs after the installer process is started and is not limited to the process exit status. This accounts for the bootstrapper's updater child and for registry registration that may complete shortly after the parent process exits.

## Download and Staging

The bootstrapper is downloaded from Microsoft's documented Evergreen permalink:

```text
https://go.microsoft.com/fwlink/p/?LinkId=2124703
```

The staging behavior is designed for an elevated Windows service:

- The path is created below `DirectoryManager::new().secured_dir()`.
- The filename includes a UUID, reducing collisions and making the staged name difficult to guess.
- Parent directories are created asynchronously when necessary.
- The response body is streamed directly to the file rather than accumulated in memory.
- The file is flushed before validation and execution.
- Download failures trigger best-effort removal of the partial file.
- The staged executable is removed after verification and installation handling, whether the runtime is detected or the installation fails.

The download has a 120-second request timeout. The total response is capped at 32 MiB. This is substantially larger than the expected approximately 2 MiB bootstrapper, while preventing an unexpectedly large response from consuming unbounded storage or memory resources.

## Signature Verification

The downloaded file is never executed until it passes the Windows Authenticode probe. The module resolves the system PowerShell path through the platform abstraction and runs a non-interactive, profile-free command.

The probe requires both conditions below:

1. The Authenticode status is `Valid`.
2. The signer certificate subject contains `O=Microsoft Corporation`.

If either condition fails, the module returns an error containing the reported signature status and subject when available. The probe is bounded by a 60-second timeout and uses process cleanup on timeout. The PowerShell process is created without a visible console window.

This check provides provenance validation for the executable retrieved from the network. It does not replace transport security, endpoint availability checks, or the final runtime registration check.

## Installer Execution

After signature validation, the executable is launched with:

```text
/silent /install
```

The agent is expected to run elevated, commonly as `SYSTEM`, so the Evergreen bootstrapper installs the runtime machine-wide. The process is created with the Windows `CREATE_NO_WINDOW` flag to avoid presenting UI from a service context.

The installer process has a 600-second timeout. `kill_on_drop` ensures the bootstrapper process is reaped if the timeout expires. The implementation explicitly allows for a child updater to continue briefly: the subsequent verification polling can still observe a successful runtime registration after the parent process has exited.

## Runtime Verification

`wait_for_machine_wide()` calls the existing `check_webview2_runtime()` doctor check up to 12 times. Between attempts it waits five seconds, resulting in a maximum polling window of approximately one minute after the first check.

The result is considered healed only when the check returns a result whose status is `CheckStatus::Pass`. The module therefore distinguishes among these cases:

| Condition | Result |
| --- | --- |
| Runtime check passes during polling | `HealOutcome::Healed` |
| Installer times out and runtime is not detected | `HealOutcome::Failed` |
| Installer cannot be started and runtime is not detected | `HealOutcome::Failed` |
| Installer exits unsuccessfully and runtime is not detected | `HealOutcome::Failed` |
| Installer exits successfully but runtime is not detected | `HealOutcome::Failed` |
| Non-Windows execution | `HealOutcome::Failed` with an applicability message |

A successful process exit alone is deliberately insufficient. If the installer reports success but the machine-wide runtime remains undetected, the module returns a failure explaining that registration was not observed.

## Error Handling and Cleanup

The implementation uses contextual errors for filesystem, HTTP, process, timeout, and validation failures. `install()` converts these errors into the shared healing result so the doctor subsystem can present or record the failure consistently.

Cleanup is best effort:

- A failed download removes the incomplete staged file.
- A failed signature check removes the downloaded executable.
- The normal installation path removes the executable after verification.
- Cleanup errors do not hide the primary installation result.

The staged executable is not retained as a diagnostic artifact. Operational diagnostics come from the returned failure message and the tracing messages emitted while downloading and starting the installer.

## Security and Reliability Properties

### Security Properties

- The executable is placed in the secured directory rather than an arbitrary temporary location.
- The filename uses a random UUID.
- The download is size-limited.
- Authenticode validation occurs before execution.
- The signer must identify Microsoft Corporation.
- PowerShell runs without a user profile and without interactive prompts.
- The installer runs without creating a visible console window.

### Reliability Properties

- Network download, signature verification, installation, and verification each have bounded time.
- Streaming avoids buffering the complete response in agent memory.
- Verification polling handles delayed runtime registration.
- The final result is based on observed runtime availability, not only a child-process exit code.
- Non-Windows builds retain a deterministic, explicit failure behavior.

## Configuration and Constants

The module has no user-facing configuration surface. Its behavior is governed by compile-time Windows constants:

| Constant | Value | Role |
| --- | --- | --- |
| `BOOTSTRAPPER_URL` | Microsoft's Evergreen permalink | Download source |
| `DOWNLOAD_TIMEOUT` | 120 seconds | HTTP request limit |
| `INSTALL_TIMEOUT` | 600 seconds | Bootstrapper process limit |
| `MAX_BOOTSTRAPPER_BYTES` | 32 MiB | Download size limit |
| `SIGNATURE_TIMEOUT` | 60 seconds | PowerShell probe limit |
| `VERIFY_ATTEMPTS` | 12 | Maximum runtime checks |
| `VERIFY_POLL_INTERVAL` | 5 seconds | Delay between checks |
| `CREATE_NO_WINDOW` | `0x0800_0000` | Windows process creation flag |

These values are intentionally conservative because the bootstrapper downloads the full runtime during installation and may complete registration asynchronously.

## Operational Sequence

When diagnosing a failed healing attempt, the expected sequence is:

1. Confirm the doctor check identifies the WebView2 Runtime as missing or unusable.
2. Confirm the client is running on Windows with sufficient elevation for a machine-wide installation.
3. Inspect client logs for download, signature, process, or verification diagnostics.
4. If the download fails, check outbound access to Microsoft's Evergreen permalink.
5. If signature validation fails, do not bypass the check; investigate the downloaded response and endpoint security controls.
6. If the installer succeeds but verification fails, check whether the machine permits runtime registration and whether the verification window is sufficient for the host.
7. Re-run the doctor flow after correcting the underlying condition.

The module does not expose a separate command-line interface, persistence layer, retry queue, or custom WebView2 registry implementation. It relies on the existing doctor check and platform directory and PowerShell abstractions supplied by the OpenFrame client library.

## Source Reference

- [OpenFrame OSS Library WebView2 installer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/webview2_installer.rs)
