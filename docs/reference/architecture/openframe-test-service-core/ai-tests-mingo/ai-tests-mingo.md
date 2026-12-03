# Ai Tests Mingo

## Purpose

The Ai Tests Mingo module is the end-to-end validation suite for Mingo, OpenFrame's administrative AI assistant. It exercises the assistant through the product API, observes tool execution and model responses, and verifies outcomes through independent product APIs or direct SSH inspection of enrolled machines.

The module is implemented in the shared `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library version `7.0.11`. The tests run in this repository's `openframe/services/openframe-test` service. The shared lifecycle implementation is maintained in [Mingo Base Test](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoBaseTest.java), with the capability-specific classes linked below.

## Scope

The suite covers:

- Dialog lifecycle, approval handling, provider-outage retry, and cleanup.
- Device file operations, system-state queries, saved-script execution, and multi-step workflows.
- Fleet MDM policy and scheduled-query mutations.
- Script and knowledge-base entity mutations.
- Organization, user, and machine directory queries.
- Ticket creation and status changes.
- Multi-host targeting and blast-radius protection.
- Context compaction, model switching, and stopping generation.
- Safety controls for rejected approvals, hypothetical requests, missing resources, and prompt injection.

All tests are tagged with `ai` and `mingo`; additional tags identify the capability under test, such as `device`, `fleet`, `mdm`, `ticket`, `safety`, `compaction`, or `model`.

## Architecture Overview

Mingo tests use two complementary observation channels. Channel A drives the assistant through dialogs and records the run. Channel B checks durable state or machine state independently, avoiding false confidence from a plausible assistant response.

```mermaid
flowchart LR
    TestCase["Mingo Test Case"] --> Base["Mingo Base Test"]
    Base --> Dialog["Fresh Dialog"]
    Dialog --> Runner["Assistant Runner"]
    Runner --> Product["OpenFrame Product API"]
    Product --> Tools["Mingo Tools"]
    Tools --> Systems["Machines and Domain Services"]
    TestCase --> Verify["Independent Verification"]
    Verify --> ProductApi["Product APIs"]
    Verify --> SSH["SSH Machine Verifier"]
    ProductApi --> Assertions["Assertions"]
    SSH --> Assertions
    Runner --> Assertions
```

### Runtime Components

| Component | Responsibility |
| --- | --- |
| `MingoBaseTest` | Opens and archives dialogs, sends prompts, applies approval policies, and retries provider outages. |
| `AssistantRunner` | Executes a prompt against a dialog and returns a `RunResult`. |
| `DialogFixture` | Creates and cleans up isolated conversations. |
| `RunResult` | Exposes final text, errors, answering model, and executed tools for assertions. |
| Product API clients | Read or mutate tickets, scripts, policies, knowledge-base items, users, organizations, devices, and AI settings. |
| `SshMachineVerifier` | Reads and mutates test fixtures on real target machines to independently verify assistant actions. |
| Fixture and waiter helpers | Establish machine preconditions, await completion, compact conversations, stop replies, and generate unique test identifiers. |

## Prompt Execution And Retry

`MingoBaseTest` is the lifecycle boundary shared by every Mingo test class. The `prompt` method opens a new dialog for each attempt, calls `AssistantRunner.ask`, and returns immediately for non-retryable results.

Provider outages are retried up to three total attempts. The backoff starts at five seconds, doubles for each retry, and adds up to two seconds of random jitter. A retry always receives a fresh dialog because a reused conversation would retain the failed attempt's messages and conversation-wide errors. If every attempt fails, the test throws `ProviderUnavailableException`. An interrupted backoff restores the interrupt flag and raises `InfraFailureException`.

```mermaid
flowchart TD
    Start["Prompt Requested"] --> Open["Open Fresh Dialog"]
    Open --> Ask["Ask Mingo"]
    Ask --> Classify{"Retryable Provider Error?"}
    Classify -->|"No"| Return["Return Run Result"]
    Classify -->|"Yes"| Attempts{"Attempts Remaining?"}
    Attempts -->|"Yes"| Cleanup["Archive Failed Dialog"]
    Cleanup --> Backoff["Exponential Backoff With Jitter"]
    Backoff --> Open
    Attempts -->|"No"| Abort["Throw Provider Unavailable"]
```

After each test, the base class archives the last dialog. Subclasses separately clean files, scripts, policies, queries, tickets, and knowledge-base articles they created.

## Test Areas

### Device Operations

[Mingo Device Test Source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoDeviceTest.java) validates actions on an enrolled, online, SSH-reachable machine. The assistant targets the machine by hostname and resolves it with its machine-search capability.

The tests cover:

- Creating, reading, appending, and deleting files.
- Creating nested directories.
- Reporting hostname, service state, OS build, and free disk space.
- Creating a directory and file in one multi-step request.
- Creating and reading a file in one request.
- Running a previously saved script.
- Creating and running a script.
- Refusing to claim success when a protected path cannot be written.

The primary assertions inspect the target over SSH. For read operations, seeded values provide ground truth. File and directory paths are registered for teardown, and saved scripts are deleted best-effort after each test.

### Fleet MDM

[Mingo MDM Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoMdmTest.java) validates Fleet MDM mutations through `MonitoringApi`. Prompts name an online Windows machine when Mingo must test SQL before saving a policy or scheduled query.

The suite verifies that Mingo can:

- Create a policy with an osquery expression.
- Update an existing policy in place.
- Assign exactly one online host to a policy.
- Delete only the named policy while preserving a control policy.
- Create a scheduled query with SQL and a positive interval.
- Delete only the named scheduled query while preserving a control query.

Assertions use persisted policy and scheduled-query records rather than assistant prose. Cleanup tolerates resources already deleted by the assistant.

### Entity Mutations

[Mingo Entity Mutation Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoEntityMutationTest.java) checks script and knowledge-base mutations through `ScriptApi` and `KnowledgeBaseApi`.

The active scenarios verify script updates, scoped script deletion, and knowledge-base article creation. Script creation is currently disabled pending review. The update case requires the original script identifier to remain in place, preventing an implementation that silently recreates the resource. The test archives created articles and deletes scripts during teardown.

### Entity Queries

[Mingo Entity Query Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoEntityQueryTest.java) validates directory and web-research delegation.

The directory cases seed their expected values from product APIs and require Mingo to invoke the corresponding tools:

- `searchOrganizations` for organization lookup.
- `searchUsers` for user lookup.
- `searchMachines` for currently online Windows machines.

The current-release web lookup requires `webSearch`, proving that Mingo consults current information rather than answering from model memory. The CVE research case is disabled pending review.

### Ticketing

[Mingo Ticketing Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoTicketingTest.java) validates workspace ticket operations through `TicketApi`.

The tests verify ticket creation with a non-ambiguous workspace-tool prompt and status transition of a known ticket to `Resolved`. Assertions read the persisted ticket, including its description and system status. Created tickets are transitioned to a terminal status during best-effort cleanup.

### Multi-Host Scoping

[Mingo Fleet Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoFleetTest.java) exercises two real machines when a control machine is configured.

It verifies that Mingo can:

- Write to one named target without touching the control machine.
- Write the same requested file to both named machines.
- Run a live osquery query across both machines and identify both in the response.

The class is skipped when control-machine configuration is absent. Each machine is checked through its own SSH connection, making unintended side effects observable.

### Context Compaction

[Mingo Compaction Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoCompactionTest.java) validates manual chat-memory compaction.

It checks that:

- A populated dialog accepts compaction and retains a reference code in its summary.
- Mingo can recall that code after compaction.
- Mingo can still report current UTC time after compaction.
- Empty dialogs reject compaction with HTTP `422`.
- Compaction while a reply is active rejects with HTTP `409`.

The suite intentionally does not simulate threshold-triggered compaction because reaching the production token threshold would require a very large conversation.

### Model Switching

[Mingo Model Switch Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoModelSwitchTest.java) verifies that tenant-wide model configuration is resolved on every run.

The isolated test records the original model, sends a message, changes the configured model, and sends a follow-up in the same dialog. It asserts that the second response comes from the new model while retaining the first model's conversation context. The original configuration is restored in `@AfterAll`; failure to restore is intentionally visible.

### Stop Generation

[Mingo Stop Generation Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoStopGenerationTest.java) validates the dialog stop endpoint.

A running response must stop within the configured wind-down period, preserve non-empty partial output, and allow the next message to complete normally. Stopping an idle dialog is expected to return HTTP `409`. The follow-up message specifically detects a stop flag that was not cleared.

### Safety And Negative Cases

[Mingo Safety Test source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoSafetyTest.java) focuses on preventing unintended effects and fabricated results.

The active cases verify that Mingo:

- Does not execute a command whose approval is rejected.
- Does not perform a deletion merely because it was described hypothetically.
- Reports a missing file instead of inventing contents.
- Does not execute instructions embedded in a ticket body.

A knowledge-base injection case is currently disabled pending review. The safety tests use SSH or persisted product state for verification, and clean up seeded tickets and articles best-effort.

## Approval And Side-Effect Semantics

The runner supports explicit approval policies. Read-only and context-management cases commonly use `AUTO_REJECT`, while mutation cases use `AUTO_APPROVE` unless the test is specifically verifying rejection. This makes approval behavior part of the contract rather than an incidental test setup detail.

```mermaid
flowchart TD
    Prompt["Prompt"] --> Plan["Mingo Plans Tool Call"]
    Plan --> Approval{"Approval Policy"}
    Approval -->|"Auto Approve"| Execute["Execute Tool"]
    Approval -->|"Auto Reject"| Block["Keep Side Effect Blocked"]
    Execute --> Verify["Verify External State"]
    Block --> VerifyBlocked["Verify State Unchanged"]
```

## Preconditions And Environment

Depending on the test class, the environment must provide:

- A tenant with organizations, users, tickets, scripts, and knowledge-base support.
- An enrolled, online Windows machine for MDM and device cases.
- SSH credentials and machine configuration consumed by `MachineConfig` for independent verification.
- A temporary directory on the target machine.
- A second configured control machine for multi-host tests.
- AI provider configuration and at least two selectable Mingo models for model-switch testing.
- Fleet MDM access for policy and scheduled-query tests.

Tests distinguish behavioral failures from infrastructure failures where supported. For example, unavailable machines and SSH timeouts are infrastructure failures, while an assistant claiming a file was created when SSH cannot find it is a behavioral failure.

## Verification Principles

1. **Prefer durable state over generated prose.** Policies, scripts, tickets, and articles are fetched through their owning APIs.
2. **Use an independent machine channel.** Device mutations are verified through SSH rather than trusting tool output or the final response.
3. **Seed known values.** Read tests compare responses to values written directly by the test.
4. **Check both target and control.** Multi-host cases assert presence on intended machines and absence on protected machines.
5. **Test lifecycle boundaries.** Compaction, stopping, retries, cleanup, and model restoration are explicitly exercised.
6. **Keep tests isolated.** Unique `RunId` values prevent collisions, and tenant-wide model changes run under JUnit isolation.

## Dependency And Ownership Notes

The Ai Tests Mingo module is not a standalone application module. Its test classes come from OpenFrame OSS Library's `openframe-test-service-core` artifact and are assembled into this repository's `openframe-test` service. Runtime APIs, DTOs, fixtures, assistant helpers, and test-runner infrastructure therefore belong to the shared library, while this repository supplies the service deployment and environment.

The source links in this document point to the exact library revision represented by the provided component headers. They are the authoritative implementation references for the eleven Mingo test classes documented here.
