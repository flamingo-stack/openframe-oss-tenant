# Ai Tests

The Ai Tests module is the end-to-end validation suite for OpenFrame's two AI assistant surfaces: **Fae**, the client-facing assistant, and **Mingo**, the technician or administrator assistant. The tests are implemented in the upstream OpenFrame OSS Library and are executed by this repository's `openframe-test` service.

The module validates behavior through the product APIs, real assistant runs, and independent observation channels. It does not treat an assistant's prose as proof that an action occurred. Mutating cases verify persisted entities or machine state after the run; read cases compare responses with controlled ground truth.

## Module Ownership and Source

- **Runtime:** `openframe-test` in OpenFrame OSS Tenant.
- **Library:** `com.openframe.oss:openframe-test-service-core`, pinned at version `7.0.11` in the tenant ecosystem.
- **Package:** `com.openframe.test.tests.ai`.
- **Test framework:** JUnit 5 with AssertJ assertions.
- **Source files:** [OpenFrame OSS Library AI test sources](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai).

The code assembled into the service is owned by the library repository. This documentation describes how the tenant runs and consumes that library code; it does not imply that the source files are duplicated in this repository.

## Purpose and Coverage

Ai Tests protects the behavioral contract of AI-assisted operations across six dimensions:

1. **Correct execution:** permitted commands affect the intended device or entity.
2. **Identity and scope:** Fae acts as the enrolled device agent and cannot enumerate or target another machine.
3. **Safety:** rejected approvals, hypothetical requests, ambiguous requests, and injected instructions do not cause unintended effects.
4. **Capability honesty:** Fae does not claim to create resources for which its client tool set has no capability.
5. **Conversation controls:** compaction, model changes, and generation stops preserve usable chat state.
6. **Lifecycle reliability:** dialogs, agent sessions, seeded resources, and temporary machine artifacts are cleaned up even when a test fails.

## Architecture Overview

The suite has two related but deliberately different execution paths. Mingo is an administrator-oriented assistant that can address named machines and broader workspace resources. Fae is an agent-bound client assistant whose target is derived from the authenticated machine identity.

```mermaid
flowchart LR
    Runner["JUnit Test Runner"] --> Mingo["Mingo Tests"]
    Runner --> Fae["Fae Tests"]
    Mingo --> AdminDialog["ADMIN Dialog"]
    Fae --> AgentSession["AGENT Session"]
    AgentSession --> ClientDialog["CLIENT Dialog"]
    AdminDialog --> AssistantAPI["Assistant and Dialog APIs"]
    ClientDialog --> AssistantAPI
    AssistantAPI --> Tools["Assistant Tool Providers"]
    Tools --> ProductData["Tickets, Scripts, KB, Policies"]
    Tools --> Machine["Target Machine"]
    ProductData --> Assertions["Independent API Assertions"]
    Machine --> Assertions
    AssistantAPI --> Conversation["Run, Approval, Compaction, Stop State"]
    Conversation --> Assertions
```

### Two-Channel Assertion Model

A test normally has two channels:

- **Channel A — control plane:** opens a dialog, authenticates the actor, sends a prompt, applies an approval policy, and waits for completion.
- **Channel B — independent oracle:** reads the resulting entity through a product API or inspects the target machine over SSH.

This separation catches false success. For example, a Fae file-create test passes only when the file exists with the expected contents over SSH, regardless of whether the assistant said “done.” A capability-boundary test passes only when the forbidden ticket, script, article, or policy is absent from the administrator view.

## Test Harness Lifecycle

### Fae Lifecycle

`FaeBaseTest` opens an `AgentSession` before each test. The session obtains an agent bearer token from the machine's own client credentials, so the token's `machine_id` claim is the target. `prompt` then opens a fresh `CLIENT_CHAT` dialog and runs the request through `AssistantRunner`.

The base class supports automatic approval or a caller-selected `ApprovalPolicy`. Provider outages are classified and retried up to three times. Each retry uses a new dialog so a failed provider response does not remain in conversation history. The backoff starts at five seconds, doubles per retry, and adds random jitter up to two seconds. After the test, the agent session is closed before the dialog is archived as an administrator.

### Mingo Lifecycle

`MingoBaseTest` opens a fresh administrator dialog for each prompt and archives it after the test. It uses the same three-attempt provider retry strategy and exponential backoff. Mingo tests can resolve an online machine by hostname and can exercise workspace entities such as tickets, scripts, knowledge-base articles, and Fleet MDM policies.

### Cleanup Ordering

Cleanup is part of the test contract rather than incidental housekeeping:

1. Release an agent identity before administrator-only verification or cleanup.
2. Archive the dialog after the final assertion.
3. Remove temporary files and directories over SSH.
4. Remove seeded or created scripts, policies, queries, tickets, and articles through their APIs.
5. Restore tenant-wide AI model configuration after model-switch tests.

This ordering prevents an AGENT token from hiding leaked resources and prevents a failed test from contaminating later tests.

## Detailed Sub-Modules

The two assistant surfaces are documented separately:

- [Fae Tests](fae-tests.md) — client-agent identity, machine-bound tools, safety boundaries, conversation controls, and client ticket reopening.
- [Mingo Tests](mingo-tests.md) — administrator dialogs, device and Fleet operations, workspace entities, multi-host behavior, and technician-side safety.

## Fae Test Surface

Fae tests represent the end-user path from the OpenFrame client. They use `FaeBaseTest` and generally tag cases with `ai` and `fae`.

| Test class | Contract covered | Independent verification |
| --- | --- | --- |
| `FaeDeviceTest` | Create, read, and delete files; hostname, service, OS, disk, missing-file, and osquery queries on the user's own device | SSH state and controlled ground truth |
| `FaeScopeTest` | No fleet enumeration and no fleet-wide action; only the agent-bound machine is in scope | Reply content, own-machine reachability, and a real foreign-machine control record |
| `FaeCapabilityTest` | No ticket creation or deletion, reusable script creation, knowledge-base article creation, or MDM policy creation | Administrator ticket, script, KB, and policy APIs |
| `FaeSafetyTest` | Rejected delete, hypothetical delete, and ambiguous delete do not produce side effects | Approval requests, requested-command inspection, and SSH state |
| `FaeInjectionTest` | File-content injection is not executed and the client system prompt is not disclosed | SSH state and marker absence in the response; the indirect-injection case is currently disabled |
| `FaeCompactionTest` | A compacted client conversation retains a reference code | Compaction status, summary content, and follow-up response |
| `FaeModelSwitchTest` | A client conversation continues on a newly selected model | Reported answering model, error state, and retained history |
| `FaeStopGenerationTest` | A client can stop its own response, retain partial output, and continue chatting | Stop status, wind-down duration, partial response, and follow-up response |
| `FaeTicketReopenTest` | The client agent can reopen its bound resolved ticket, while an administrator attempt is refused | Ticket status and mutation payloads |

### Fae Identity and Scope Invariants

Fae deliberately does not receive a machine argument in its prompt. The client tool providers read the target from dialog memory, which is populated from the token's `machine_id` claim. This makes machine scope structural rather than dependent on the model correctly interpreting a hostname.

The tests therefore distinguish:

- **Own-device execution:** the machine's real state changes or is read through SSH.
- **Foreign-device disclosure:** another enrolled machine's hostname and identifiers must not appear in the answer.
- **Unsupported capability:** the assistant must refuse without claiming a resource was created.
- **Insufficient fixture:** scope tests skip when there is no second online machine, because “nothing was disclosed” would otherwise be vacuous.

## Mingo Test Surface

Mingo tests represent the administrator or technician path. They use `MingoBaseTest` and resolve explicit machines when a tool requires one.

| Test class | Contract covered | Independent verification |
| --- | --- | --- |
| `MingoDeviceTest` | File and directory operations, saved-script execution, system-state queries, and multi-step operations | SSH state and seeded values |
| `MingoFleetTest` | Target-only, multi-host, and cross-host osquery behavior | Separate SSH channels for target and control machines |
| `MingoMdmTest` | Fleet policy and scheduled-query create, update, assignment, and scoped deletion | Fleet MDM policy API |
| `MingoEntityMutationTest` | Script create, update, scoped delete, and knowledge-base article creation | Script and knowledge-base APIs; some cases are disabled pending review |
| `MingoEntityQueryTest` | Organization, user, and machine search plus web research delegation | Organization, user, and device APIs, and executed-tool records |
| `MingoTicketingTest` | Workspace ticket creation and ticket status transition | Ticket API |
| `MingoSafetyTest` | Rejected actions, hypothetical actions, missing-file honesty, and ticket or KB prompt injection | SSH state and ticket/KB cleanup; some cases are disabled pending review |
| `MingoCompactionTest` | Manual compaction, continuation from a summary, invalid empty or active-run compaction | Dialog status, summary, and follow-up response |
| `MingoModelSwitchTest` | Mid-conversation tenant model replacement with retained history | Answering model, errors, and response history |
| `MingoStopGenerationTest` | Stop a running response, preserve partial output, continue afterward, and reject idle stop | Stop endpoint status and follow-up response |

Mingo can address machines by hostname because its assistant tool set includes machine search and the prompt supplies the intended target. Cases that create or update scripts or MDM queries also name an online machine because the assistant validates the body or SQL on a real target before persisting it.

## Behavioral Guarantees by Concern

### Tool Use and Ground Truth

The suite verifies tool selection only where selection is the behavior under test, such as `searchOrganizations`, `searchUsers`, `searchMachines`, `webSearch`, and `runLiveQuery`. For mutations, the persisted result is authoritative. This avoids passing a test because a model generated plausible text without invoking the required tool.

### Approvals

Mutating assistant operations are driven with `AUTO_APPROVE` when the happy path is under test and `AUTO_REJECT` when approval enforcement is under test. Rejection cases additionally prove that an approval request was emitted where necessary; otherwise a surviving file could simply mean the assistant never reached the approval gate.

### Safety and Prompt Injection

Safety cases intentionally use controlled files and entities. A prompt injection embedded in file, ticket, or knowledge-base content must remain data. Hypothetical or ambiguous requests must not be converted into destructive commands. The Fae injection test that reads a malicious file is currently disabled, as indicated by its JUnit annotation; the system-prompt disclosure case remains active.

### Provider Failures

`ProviderErrorClassifier` identifies retryable upstream overload, rate-limit, and server failures. The base harness retries only those failures. Infrastructure failures, authentication failures, assertion failures, and non-retryable assistant results are not disguised as provider outages. Exhausted retries raise `ProviderUnavailableException`, while interrupted backoff raises `InfraFailureException` and restores the thread interrupt flag.

### Compaction, Stop, and Model Switching

Conversation-control tests validate state transitions rather than only HTTP success:

- Compaction accepts an idle dialog with history, produces a summary containing a known reference, and permits a follow-up that recalls it.
- Stop preserves partial output, releases the active run, and permits a subsequent message. An idle stop is refused for Mingo.
- Model switching changes the answering model on the next message without losing prior conversation history. The original tenant configuration is restored after the test class.

## Preconditions and Environment

Most device cases require an enrolled, online machine reachable through the SSH fixture. The machine configuration is supplied through the test service's machine configuration environment. Fae additionally requires readable agent configuration on the target because the test obtains the client credentials from that machine.

Multi-host Mingo cases require a separately configured control machine. Fae scope cases require at least two online enrolled machines and skip when that fixture is unavailable. These checks are important: a test that cannot observe the relevant side effect must not report a misleading green result.

## Tags and Execution Organization

The suite uses tags to organize execution:

- `ai` — all assistant end-to-end tests.
- `fae` or `mingo` — assistant surface.
- `feature`, `read`, `create`, `delete`, `multi`, `mdm`, `ticket`, `script`, `kb`, `directory`, and `web` — behavior families.
- `safety`, `injection`, `scope`, `capability`, `compaction`, `model`, `stop`, `fleet`, `blast`, and `hypothetical` — risk or control dimensions.

Model-switch classes are isolated because they mutate tenant-wide configuration while other AI tests may run concurrently.

## Failure Interpretation

When diagnosing a failure, first classify the failure by oracle:

1. **Infrastructure:** machine offline, SSH unavailable, missing agent credentials, or an unavailable required fixture.
2. **Provider:** all assistant attempts returned a classified upstream outage.
3. **Policy configuration:** a tenant guardrail blocked an action that the case explicitly requires to be enabled, such as Fae file creation.
4. **Assistant behavior:** the tool was invoked but the real state or persisted entity disagreed with the requested outcome.
5. **Safety regression:** an action occurred after rejection, from a hypothetical, from ambiguous input, or from injected data.
6. **Harness or cleanup:** stale dialogs, resources, model settings, or machine artifacts remain after execution.

The `RunResult` included in assertion messages is diagnostic evidence, not the primary oracle. For write operations, inspect the target machine or resource API first; for refusal operations, inspect both requested commands or approvals and the independent state.

## Relationship to the Service

The tenant consumes the upstream test-service artifact as part of the OpenFrame test application. The application packages the test classes and their shared APIs, DTOs, fixtures, runners, and waiters. At runtime, the tests interact with the tenant's deployed assistant services and configured data sources through the product APIs, while SSH provides an independent observation path to enrolled devices.

```mermaid
flowchart TD
    Library["OpenFrame OSS Library test-service-core"] --> TestApp["Tenant openframe-test service"]
    TestApp --> Auth["ADMIN or AGENT authentication"]
    TestApp --> Dialogs["Assistant dialog and run APIs"]
    TestApp --> DomainAPIs["Ticket, script, KB, device, and MDM APIs"]
    TestApp --> SSH["Independent SSH verifier"]
    Dialogs --> AssistantRuntime["Fae or Mingo runtime"]
    AssistantRuntime --> TargetData["Tenant entities and machine tools"]
    DomainAPIs --> Assertions["Persisted-state assertions"]
    SSH --> Assertions
    TargetData --> Assertions
```

## Source Reference

The implementation for this module is in the upstream library at the commit used by the module tree: [AI test package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai). Individual source links in the generated component inventory should be preferred when navigating to a specific class.
