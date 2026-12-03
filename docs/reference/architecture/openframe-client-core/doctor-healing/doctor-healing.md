# Doctor Healing

Doctor Healing is the remediation coordinator for the OpenFrame client’s diagnostic workflow. It converts failed or warning checks that carry a remediation into a deduplicated work list, runs each remediation exactly once in first-seen order, and records whether each action healed the condition or failed with an explanation.

The module is implemented in the `openframe_agent_lib` client library and is consumed at runtime by the OpenFrame client. Its current remediation catalog contains one action: installing the WebView2 runtime on supported Windows environments.

## Responsibilities

Doctor Healing has four focused responsibilities:

1. **Select pending work** by extracting optional remediations from diagnostic results.
2. **Deduplicate work** so the same remediation is not attempted repeatedly when multiple checks identify it.
3. **Execute work sequentially** through the remediation dispatcher.
4. **Report outcomes** as structured `HealResult` values while logging progress and failures.

The module does not perform the diagnostic checks itself. It receives `CheckResult` values from the Doctor workflow and delegates platform-specific repair logic to the WebView2 installer.

## Module Location

The implementation is provided by OpenFrame OSS Library at [`clients/openframe-client/src/doctor/healing/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/mod.rs).

The tenant repository consumes the library’s `openframe_agent_lib` artifact at version `v0.0.5`, as recorded in the repository ecosystem metadata.

## Architecture Overview

Doctor Healing sits between diagnostic results and platform-specific remediation implementations. The Doctor core owns the report and check model, while Doctor Healing owns remediation selection, dispatch, and outcome aggregation.

```mermaid
flowchart LR
    Checks["Doctor Checks"] --> Results["CheckResult Values"]
    Results --> Pending["pending() Deduplication"]
    Pending --> Heal["heal() Sequential Coordinator"]
    Heal --> Dispatch["run_action() Dispatcher"]
    Dispatch --> WebView["WebView2 Installer"]
    WebView --> Outcomes["HealResult Values"]
    Outcomes --> Report["Doctor Workflow"]
```

### Component Boundaries

| Component | Responsibility | Relationship to Doctor Healing |
| --- | --- | --- |
| `CheckResult` | Describes a diagnostic result and an optional remediation | Input to `pending` and `heal` |
| `Remediation` | Enumerates repair actions | Selects the action dispatched by `run_action` |
| `pending` | Extracts and deduplicates remediation requests | Prepares the healing plan |
| `heal` | Executes the plan and aggregates results | Public orchestration entry point |
| `run_action` | Maps a remediation to its implementation | Private dispatch boundary |
| `webview2_installer::install` | Attempts the WebView2 repair | Current platform-specific action |
| `HealOutcome` | Represents success or failure | Describes one action’s result |
| `HealResult` | Pairs a remediation with its outcome | Returned to the caller |

## Input Model

A `CheckResult` contains a diagnostic category, status, display name, optional hint, and optional remediation. Doctor Healing only uses the `remediation` field. Results without a remediation are ignored.

The current remediation enum contains `Remediation::InstallWebview2`. This means the healing module is intentionally extensible: adding a new repair requires extending the remediation enum and adding a corresponding branch to `run_action`.

```text
CheckResult {
    category: CheckCategory,
    status: CheckStatus,
    name: String,
    hint: Option<String>,
    remediation: Option<Remediation>,
}
```

## Pending Remediation Selection

`pending(results)` scans the supplied results from left to right. For each result, it checks whether a remediation is present and appends that remediation only if it has not already been collected.

This produces two important guarantees:

- Results without a remediation do not create work.
- Repeated remediation requests are collapsed while preserving the first occurrence’s order.

For example, a sequence containing `InstallWebview2`, no remediation, and `InstallWebview2` produces one pending action: `InstallWebview2`.

```mermaid
flowchart TD
    Start["Input CheckResult Values"] --> Scan["Scan Results In Order"]
    Scan --> HasRemediation{{"Has Remediation?"}}
    HasRemediation -->|"No"| Next["Continue To Next Result"]
    HasRemediation -->|"Yes"| Seen{{"Already Collected?"}}
    Seen -->|"Yes"| Next
    Seen -->|"No"| Add["Append To Pending List"]
    Add --> Next
    Next --> More{{"More Results?"}}
    More -->|"Yes"| Scan
    More -->|"No"| Return["Return Ordered, Deduplicated List"]
```

The implementation uses equality comparison on `Remediation` values and a linear membership check. This is simple and preserves ordering, which is useful when the healing plan is displayed or audited. The current remediation set is small, so the approach avoids introducing a separate set type or ordering policy.

## Healing Execution

`heal(results)` is asynchronous and returns a vector of `HealResult` values. It first calls `pending(results)`, then processes each unique remediation in order. Each action is awaited before the next action begins.

The sequential behavior provides deterministic execution and prevents multiple remediation operations from running concurrently. It also ensures that every requested action gets an outcome entry, even when an earlier action fails.

```mermaid
sequenceDiagram
    participant Caller as Doctor Workflow
    participant Healing as Doctor Healing
    participant Installer as WebView2 Installer

    Caller->>Healing: heal(results)
    Healing->>Healing: pending(results)
    loop Each unique remediation
        Healing->>Healing: Log action start
        Healing->>Installer: install()
        Installer-->>Healing: HealOutcome
        Healing->>Healing: Log healed or failed outcome
        Healing->>Healing: Append HealResult
    end
    Healing-->>Caller: Vec<HealResult>
```

### Execution Properties

- **Asynchronous:** `heal` and the delegated installer are async functions.
- **Sequential:** actions run one at a time in first-seen order.
- **Best-effort aggregation:** a failed action is recorded, and the coordinator continues to later actions.
- **Structured reporting:** callers receive the remediation and its outcome rather than parsing log messages.
- **Observable behavior:** the coordinator logs the start and final status of every attempted remediation through `tracing`.

## Outcome Types

### `HealOutcome`

`HealOutcome` represents the result of one healing action:

- `Healed` indicates that the delegated action completed successfully.
- `Failed(String)` contains a formatted error description from the delegated action.

The failure string is intended for diagnostics and logging. The type does not expose a separate error taxonomy, retry policy, or remediation-specific metadata.

### `HealResult`

`HealResult` associates the attempted `Remediation` with its `HealOutcome`. Returning this pair allows callers to determine which action failed when multiple remediation types are eventually supported.

```text
HealResult {
    remediation: Remediation,
    outcome: HealOutcome,
}
```

## WebView2 Remediation

The private `run_action` dispatcher currently maps `Remediation::InstallWebview2` to `webview2_installer::install().await`. The installer owns the platform-specific installation attempt and converts its internal success or error into `HealOutcome`.

The healing coordinator therefore does not contain installer commands, paths, download handling, or Windows-specific process logic. Those concerns remain isolated in the WebView2 installer child module. This separation keeps the orchestration layer stable while allowing the installer implementation to evolve independently.

```mermaid
flowchart TD
    Result["CheckResult With InstallWebview2"] --> Pending["pending()"]
    Pending --> Heal["heal()"]
    Heal --> Action["run_action(InstallWebview2)"]
    Action --> Installer["webview2_installer::install()"]
    Installer --> Attempt["try_install()"]
    Attempt --> Success["HealOutcome::Healed"]
    Attempt --> Failure["HealOutcome::Failed(error)"]
```

## Failure Handling

Failure handling is deliberately non-panicking at the coordinator boundary:

1. The delegated installer returns a failure outcome instead of propagating an error from `heal`.
2. `heal` logs the failure with the remediation and error text.
3. `heal` appends the failed action to the result vector.
4. Processing continues with the next unique remediation, if one exists.
5. The caller decides whether the overall Doctor workflow should be considered unsuccessful.

This behavior is appropriate for a diagnostic repair pass where one unavailable fix should not prevent independent fixes from being attempted.

## Operational Flow

The complete flow from checks to caller-visible outcomes is:

```mermaid
flowchart TD
    Checks["Diagnostic Checks"] --> CheckResults["CheckResult Values"]
    CheckResults --> Select["Select Optional Remediations"]
    Select --> Deduplicate["Deduplicate In First-Seen Order"]
    Deduplicate --> Execute["Execute One Action At A Time"]
    Execute --> Verify["Delegated Action Produces Outcome"]
    Verify --> Record["Record HealResult"]
    Record --> Continue{{"More Actions?"}}
    Continue -->|"Yes"| Execute
    Continue -->|"No"| Return["Return All HealResult Values"]
```

## Extension Guidance

To add another healing action, keep the existing orchestration contract and extend the action boundary in a controlled way:

1. Add a new variant to `Remediation` in the Doctor core model.
2. Implement the platform-specific action in a dedicated child module when the action has substantial platform logic.
3. Return `HealOutcome::Healed` on verified success and `HealOutcome::Failed` with actionable context on failure.
4. Add a `run_action` match arm for the new remediation.
5. Preserve idempotence where possible, because the same remediation can be requested by multiple checks and may be retried by an outer workflow.
6. Add tests for pending-list ordering, deduplication, dispatch, and failure aggregation.

The current `pending` implementation means new remediation values must support equality comparison so duplicate requests can be detected.

## Testing Considerations

The implementation declares a colocated test module at `healing_tests.rs`. Tests for this module should focus on observable contracts rather than installer internals:

- an empty result list produces no healing results;
- results without remediations are ignored;
- duplicate remediations are returned once;
- first-seen ordering is preserved;
- each pending remediation produces one `HealResult`;
- a failed action is represented as `HealOutcome::Failed` rather than aborting the whole pass;
- logging distinguishes successful and failed actions.

Platform-specific installation behavior belongs in the WebView2 installer tests and should not be duplicated in coordinator tests.

## Limitations And Non-Responsibilities

Doctor Healing does not:

- run checks or decide whether a check passed;
- select remediations based on check names or hints;
- retry failed actions;
- execute actions concurrently;
- expose a command-line route by itself;
- persist healing results;
- define the WebView2 installation procedure;
- guarantee that unrelated checks become healthy after healing.

Those policies belong to the surrounding Doctor workflow, platform installer, or client service layers.

## Source Reference

The authoritative implementation is [Doctor Healing in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/mod.rs).