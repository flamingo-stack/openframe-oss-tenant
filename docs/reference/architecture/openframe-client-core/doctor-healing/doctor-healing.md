# Doctor Healing

Doctor Healing is the remediation layer of the OpenFrame client diagnostic subsystem. It converts failed or warning diagnostic results into a deduplicated sequence of remediation actions, executes those actions one at a time, and returns a per-remediation outcome for reporting or follow-up.

The module currently supports one remediation: installing the Microsoft Edge WebView2 Runtime. The implementation belongs to the `openframe_agent_lib` client library and is run by this repository's OpenFrame client.

Source: [doctor/healing/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/mod.rs)

## Purpose and Scope

Doctor Healing separates diagnosis from repair:

- Diagnostic checks produce `CheckResult` values.
- A result may optionally identify a `Remediation`.
- `pending` extracts those remediations and removes duplicates while preserving first-seen order.
- `heal` executes every pending remediation sequentially.
- Each action is represented by a `HealResult`, which retains the remediation and its `HealOutcome`.

The module does not decide whether a condition is unhealthy, own the diagnostic report, or render the report. Those responsibilities remain with the surrounding Doctor subsystem. Doctor Healing consumes the results already produced by the checks.

## Position in the Doctor Pipeline

```mermaid
flowchart LR
    Checks["Doctor checks"] --> Results["CheckResult values"]
    Results --> Pending["pending(results)"]
    Pending --> Actions["Unique Remediation values"]
    Actions --> Heal["heal(results)"]
    Heal --> Installer["WebView2 installer"]
    Installer --> Outcomes["HealResult values"]
    Outcomes --> Consumer["Doctor caller or report handler"]
```

The current diagnostic producer for the supported remediation is the WebView2 runtime check. It reports a remediation when WebView2 is absent or available only per user, because the client requires a machine-wide runtime for reliable operation across accounts.

## Architecture Overview

```mermaid
flowchart TD
    Report["Doctor report input"] --> CheckResult["CheckResult"]
    CheckResult --> RemediationField["Optional Remediation"]
    RemediationField --> Dedup["First-seen deduplication"]
    Dedup --> Dispatcher["Remediation dispatcher"]
    Dispatcher --> WebView2["WebView2 installer"]
    WebView2 --> HealOutcome["HealOutcome"]
    Dispatcher --> HealResult["HealResult"]
    HealOutcome --> HealResult
```

### Main Types

#### `Remediation`

`Remediation` is defined by the parent Doctor module. The current variant is:

- `InstallWebview2`: install or repair the machine-wide WebView2 Runtime.

Doctor Healing treats remediation values as comparable identifiers during deduplication. If multiple checks request the same remediation, only the first request is executed.

#### `HealOutcome`

`HealOutcome` describes the result of one action:

- `Healed`: the action completed successfully.
- `Failed(String)`: the action could not complete; the string contains the formatted error context.

A failed action does not abort the remaining remediation loop because each remediation is processed independently and its result is collected.

#### `HealResult`

`HealResult` associates a `Remediation` with its `HealOutcome`. The returned vector therefore preserves execution order and makes it possible for callers to distinguish successful and failed actions without reconstructing the original checks.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `pending` | Select optional remediations from check results, deduplicate them, and preserve first-seen order. |
| `heal` | Log, dispatch, and collect the result of every pending remediation. |
| `run_action` | Map a remediation variant to its concrete implementation. |
| `webview2_installer::install` | Execute the WebView2 installation operation and convert its success or error into `HealOutcome`. |
| `check_webview2_runtime` | Detect machine-wide and per-user WebView2 installations and attach `InstallWebview2` when repair is appropriate. |

## Remediation Selection

`pending` scans the supplied `CheckResult` slice from left to right. For each result, it examines the optional `remediation` field. Present values are appended only when they have not already been seen.

```mermaid
flowchart TD
    Start["Start with CheckResult list"] --> Read["Read next result"]
    Read --> HasRemediation{{"Has remediation?"}}
    HasRemediation -->|"No"| More["More results?"]
    HasRemediation -->|"Yes"| Seen{{"Already selected?"}}
    Seen -->|"Yes"| More
    Seen -->|"No"| Append["Append remediation"]
    Append --> More
    More -->|"Yes"| Read
    More -->|"No"| Return["Return unique remediations"]
```

This behavior has two important consequences:

1. A remediation is run at most once per `heal` invocation, even if several checks request it.
2. Ordering is deterministic relative to the input results, which makes logs and returned outcomes easier to correlate with a diagnostic report.

## Healing Execution Flow

`heal` first calls `pending`, then processes the resulting remediations in order. It logs the action before dispatch. After dispatch, it logs either a successful healing message or a warning containing the error, then appends a `HealResult` to the output.

```mermaid
sequenceDiagram
    participant Caller
    participant Healing as Doctor Healing
    participant Dispatcher as Action Dispatcher
    participant Installer as WebView2 Installer

    Caller->>Healing: heal(results)
    Healing->>Healing: pending(results)
    loop Each unique remediation
        Healing->>Healing: Log action start
        Healing->>Dispatcher: run_action(remediation)
        Dispatcher->>Installer: install()
        Installer-->>Dispatcher: HealOutcome
        Dispatcher-->>Healing: HealOutcome
        Healing->>Healing: Log success or warning
        Healing->>Healing: Append HealResult
    end
    Healing-->>Caller: Vec<HealResult>
```

The loop is sequential. There is no parallel dispatch, retry policy, or automatic rerun in the module shown. A caller that needs to retry can invoke healing again after obtaining a new diagnostic report.

## WebView2 Remediation

The WebView2 check inspects both machine-wide and current-user installation locations:

- A machine-wide installation produces a passing check and no remediation.
- A per-user-only installation produces a warning and `InstallWebview2` remediation.
- No installation produces a warning and `InstallWebview2` remediation.

The check explains that a per-user installation may not be available to other accounts and cannot be reliably verified by the OpenFrame agent. The expected repair is therefore a machine-wide Evergreen WebView2 installation.

The healing adapter is intentionally small:

1. Call the asynchronous WebView2 installer.
2. Convert success to `HealOutcome::Healed`.
3. Convert an installer error to `HealOutcome::Failed` with formatted error details.

The implementation of the platform-specific installation attempt is contained in the WebView2 installer module. Doctor Healing does not expose its internal installation commands or platform branching.

## Failure Isolation and Observability

Each remediation produces an outcome, so a failure is represented as data rather than propagated as an immediate function error. This allows the caller to:

- report all attempted remediations;
- distinguish repaired conditions from unresolved conditions;
- preserve the original remediation identity;
- inspect the formatted failure message; and
- correlate action start and completion messages in client logs.

The module uses the `info` level for action start and successful completion, and the `warn` level when an action fails. The warning includes both the remediation variant and the formatted error string.

## API Reference

### `pending`

```rust
pub fn pending(results: &[CheckResult]) -> Vec<Remediation>
```

Returns the unique remediation values found in `results`, ordered by their first appearance. Results without a remediation are ignored.

### `heal`

```rust
pub async fn heal(results: &[CheckResult]) -> Vec<HealResult>
```

Runs every unique remediation selected from `results` and returns one `HealResult` per attempted action. Actions are awaited sequentially.

### `HealOutcome`

```rust
pub enum HealOutcome {
    Healed,
    Failed(String),
}
```

Represents success or failure for one remediation attempt.

### `HealResult`

```rust
pub struct HealResult {
    pub remediation: Remediation,
    pub outcome: HealOutcome,
}
```

Pairs a remediation with the result of its execution.

## Integration Contract

Doctor Healing expects the parent Doctor subsystem to supply `CheckResult` values whose `remediation` field is populated when a check can be repaired automatically. It returns plain Rust values and does not mutate the diagnostic results in place.

A typical integration sequence is:

```rust
let report = run_healthcheck().await;
let healing_results = openframe_client::doctor::healing::heal(&report.results).await;
```

The exact caller and command wiring are outside the provided Doctor Healing implementation. Consumers should use a fresh health check after healing to verify the overall system state, because the healing result reports action completion while the diagnostic checks remain the authoritative view of current health.

## Extension Model

To add another automatic repair:

1. Add a comparable `Remediation` variant in the parent Doctor module.
2. Attach it from the relevant diagnostic check using `CheckResult` construction.
3. Implement the action in a focused healing submodule.
4. Add a dispatch arm in `run_action`.
5. Return `Healed` only when the action's own verification succeeds; otherwise return `Failed` with actionable context.
6. Add tests for selection, deduplication, successful execution, and failure isolation.

Because `pending` already deduplicates remediation values, multiple checks can safely request the same repair without causing repeated work in one invocation.

## Testing Considerations

The module declares a dedicated test module at `healing_tests.rs`. Tests should validate behavior at the Doctor Healing boundary rather than relying only on installer internals:

- no remediation yields an empty list from `pending` and `heal`;
- duplicate remediation requests produce one action in first-seen order;
- multiple distinct remediations preserve input order;
- successful actions produce `HealOutcome::Healed`;
- installer errors become `HealOutcome::Failed`; and
- one failed action does not prevent later actions from being attempted.

The source file and its related implementation are maintained in the OpenFrame OSS Library at the pinned source revision linked above.
