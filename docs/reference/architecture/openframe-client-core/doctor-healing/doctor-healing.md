# Doctor Healing

Doctor Healing is the remediation executor for the OpenFrame client’s diagnostic workflow. It receives diagnostic results, extracts the remediation actions requested by those results, removes duplicates while preserving first-seen order, and executes each remaining action asynchronously.

The module is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source is the verified [Doctor Healing implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/healing/mod.rs).

## Purpose And Scope

Doctor Healing separates diagnosis from repair:

- Diagnostic checks produce `CheckResult` values.
- Each result may optionally identify a `Remediation`.
- `pending` converts those optional remediation values into a unique, ordered work list.
- `heal` executes that work list and records one `HealResult` per attempted remediation.
- Each action is responsible for verifying its own fix and reports either `Healed` or `Failed`.

The current remediation vocabulary contains one action: `Remediation::InstallWebview2`. The design leaves the dispatcher open for additional remediation actions without changing the public result model.

## Position In The Doctor Workflow

Doctor Healing is a child of the OpenFrame client’s Doctor subsystem. The surrounding Doctor components define the diagnostic result and remediation types, while the WebView2 installer supplies the platform-specific action implementation.

```mermaid
flowchart LR
    Checks["Doctor Checks"] --> Results["CheckResult Values"]
    Results --> Pending["pending"]
    Pending --> Remediations["Unique Remediation List"]
    Remediations --> Heal["heal"]
    Heal --> Dispatcher["run_action"]
    Dispatcher --> Installer["WebView2 Installer"]
    Installer --> Outcomes["HealResult Values"]
```

The module does not perform checks itself, persist healing state, or decide whether a check should be run. Those responsibilities remain with the broader Doctor workflow and its callers.

## Public Components

### `HealOutcome`

`HealOutcome` describes the result of one healing action:

- `Healed` indicates that the action completed and verified its fix.
- `Failed(String)` contains a formatted error explanation when the action could not complete or verify successfully.

The error text is retained in the returned value, allowing callers to display or log the failure without losing the action-level context.

### `HealResult`

`HealResult` associates a remediation with its outcome:

| Field | Type | Meaning |
| --- | --- | --- |
| `remediation` | `Remediation` | The action that was attempted. |
| `outcome` | `HealOutcome` | Whether that action healed the issue or failed. |

The result is emitted even when the action fails. This gives callers a complete per-remediation report rather than an all-or-nothing operation result.

### `pending`

`pending(results: &[CheckResult]) -> Vec<Remediation>` collects remediation requests from diagnostic results.

Its behavior is deterministic:

1. Iterate through `results` in input order.
2. Ignore results whose `remediation` is `None`.
3. Add each remediation only once.
4. Preserve the position of its first occurrence.

This prevents multiple failing checks from triggering the same repair more than once. It also means that the order of the diagnostic results determines the order in which different remediations are later attempted.

### `heal`

`heal(results: &[CheckResult]) -> Vec<HealResult>` executes every remediation returned by `pending`.

For each remediation, it:

1. Logs that the remediation is starting at the informational level.
2. Dispatches the action through the private `run_action` function.
3. Logs success at the informational level or failure at the warning level.
4. Appends a `HealResult` to the output vector.

Actions are processed sequentially. A failed action is recorded, but it does not stop subsequent unique remediations from being attempted.

## Component Relationships

```mermaid
flowchart TD
    CheckResult["CheckResult"] -->|"remediation: Option<Remediation>"| Pending["pending"]
    Remediation["Remediation"] --> Pending
    Pending -->|"deduplicated actions"| Heal["heal"]
    Heal --> RunAction["run_action"]
    RunAction --> InstallWebview2["InstallWebview2"]
    InstallWebview2 --> Webview2Installer["webview2_installer::install"]
    Webview2Installer --> HealOutcome["HealOutcome"]
    HealOutcome --> HealResult["HealResult"]
```

The dependency direction is intentionally narrow. The public orchestration functions depend on the Doctor model types and the private dispatcher depends on action modules. The action module returns the healing outcome expected by the orchestration layer.

## Processing Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Pending as pending
    participant Heal as heal
    participant Dispatcher as run_action
    participant Installer as WebView2 Installer
    Caller->>Pending: Provide diagnostic results
    Pending-->>Caller: Ordered unique remediations
    Caller->>Heal: Provide diagnostic results
    Heal->>Dispatcher: Dispatch one remediation
    Dispatcher->>Installer: Install and verify WebView2
    Installer-->>Dispatcher: Healed or Failed
    Dispatcher-->>Heal: HealOutcome
    Heal-->>Caller: Append HealResult
```

The sequence illustrates the two public entry points. Callers may inspect `pending` before running repairs, while `heal` repeats that derivation internally so it always executes the correct deduplicated set for the supplied results.

## Remediation Dispatch

The private `run_action` function is the module’s action boundary. It maps each `Remediation` variant to an asynchronous implementation:

```text
Remediation::InstallWebview2
    -> webview2_installer::install()
    -> HealOutcome
```

The WebView2 installer converts its internal success or error result into the public `HealOutcome` type. The healing module therefore exposes a stable action result without leaking installer-specific error types into its callers.

When another remediation is added, the implementation needs a corresponding `Remediation` variant and a dispatcher branch. The existing deduplication, sequential execution, logging, and result aggregation behavior can remain unchanged.

## Failure And Continuation Semantics

Doctor Healing is best understood as a best-effort remediation pass:

- No remediation requests produce an empty vector from both `pending` and `heal`.
- Duplicate requests produce one attempt and one result.
- A successful action produces `HealOutcome::Healed`.
- An unsuccessful action produces `HealOutcome::Failed` with formatted diagnostic text.
- A failure does not abort the loop, so later unique actions still receive an attempt.
- The returned vector preserves remediation execution order.

The module logs each attempt and its final state using `tracing`. Callers should use the returned `HealResult` values for programmatic decisions and treat logs as operational diagnostics.

## Data Contracts

The core input and output relationship is:

```text
&[CheckResult]
    -> pending
    -> Vec<Remediation>
    -> run_action for each item
    -> Vec<HealResult>
```

A `CheckResult` can carry a category, status, name, optional hint, and optional remediation. Doctor Healing only consumes the remediation field; it does not reinterpret the check category, status, name, or hint. This keeps diagnostic presentation and repair execution independent.

## Operational Considerations

### Ordering

Remediations are ordered by the first diagnostic result that requests each action. This makes behavior reproducible and avoids nondeterministic scheduling between actions.

### Idempotence And Verification

The module invokes each unique action once per healing pass. The action implementation, rather than the orchestrator, owns fix verification. Re-running Doctor Healing is therefore safe only to the extent that each remediation implementation is safe to repeat.

### Observability

The module emits informational logs when an action starts and succeeds, and warning logs when it fails. The failure string in `HealOutcome::Failed` should be preserved when presenting a remediation report because it contains the action’s formatted error context.

### Platform Behavior

The currently registered action installs WebView2, so the practical platform behavior is determined by `webview2_installer`. Doctor Healing itself remains platform-neutral at the dispatch level and does not contain platform-specific installation logic.

## Example Execution

The following conceptual example shows how duplicate diagnostic findings are handled:

```text
Input results:
  Check A -> InstallWebview2
  Check B -> no remediation
  Check C -> InstallWebview2

pending(results):
  [InstallWebview2]

heal(results):
  [HealResult {
      remediation: InstallWebview2,
      outcome: Healed or Failed(error),
  }]
```

The two checks requesting WebView2 installation lead to one installer invocation and one result.

## Testing Implications

The source module includes a test module through `healing_tests.rs`. The most important behavioral cases for this module are:

- Remediation extraction ignores `None` values.
- Duplicate remediations are removed.
- First-seen order is preserved.
- Empty input produces no work.
- Healing returns one result per unique remediation.
- An action failure is represented as `HealOutcome::Failed`.
- Processing continues after an individual action failure.

These cases protect the orchestration contract independently of the platform-specific WebView2 installation details.

## Summary

Doctor Healing is a small, deterministic remediation layer for the OpenFrame client Doctor subsystem. Its key responsibilities are to derive unique remediation work, execute that work sequentially, log progress, and return structured outcomes. In the current implementation, the only action is WebView2 installation, but the `Remediation` enum and `run_action` dispatcher provide a clear extension point for future self-healing actions.
