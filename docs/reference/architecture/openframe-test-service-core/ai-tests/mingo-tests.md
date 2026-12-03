# Mingo Tests

## Overview

The Mingo Tests module is the end-to-end test suite for the Mingo administrative AI assistant. It exercises the assistant through the product API, allows or rejects requested actions through explicit approval policies, and validates outcomes against independent system-of-record APIs or direct SSH observations.

The module is implemented in the `com.openframe.test.tests.ai` package of the `com.openframe.oss:openframe-test-service-core` library at version `7.0.11`. In this repository, the library test service is run by `openframe/services/openframe-test`. The tests therefore validate the deployed OpenFrame tenant behavior rather than isolated assistant helpers.

The suite is intentionally outcome-oriented. A successful assistant message is not sufficient evidence that an action happened. File changes are checked over SSH, persisted entities are re-read through product APIs, and multi-host cases verify both the target and control machines.

## Responsibilities

Mingo Tests cover the following behavioral areas:

- Conversation lifecycle, including fresh dialogs, cleanup, retries, context compaction, model switching, and stopping generation.
- Device operations on a real enrolled machine, including file management, directory creation, script execution, and system-state queries.
- Fleet MDM policy and scheduled-query mutations.
- Script and knowledge-base entity mutations.
- Organization, user, machine, and web-research queries.
- Ticket creation and status changes.
- Multi-host targeting and blast-radius protection.
- Safety behavior for rejected approvals, hypothetical requests, missing resources, and prompt-injection content.

The suite does not treat generated commands or assistant prose as the primary source of truth when an independent verification channel is available.

## Module Structure

All classes belong to the `com.openframe.test.tests.ai` package and extend `MingoBaseTest`, except that the base class itself extends the shared `BaseTest`.

| Test Class | Focus | Primary Verification |
| --- | --- | --- |
| `MingoBaseTest` | Shared dialog, prompt, approval, retry, and cleanup behavior | Dialog and run result lifecycle |
| `MingoCompactionTest` | Manual conversation compaction | Dialog API, summary, and follow-up response |
| `MingoDeviceTest` | Single-machine file, directory, script, and state operations | Independent SSH channel |
| `MingoEntityMutationTest` | Script and knowledge-base mutations | Script and knowledge-base APIs |
| `MingoEntityQueryTest` | Organization, user, machine, and web queries | Product APIs and executed-tool metadata |
| `MingoFleetTest` | Multi-machine targeting and scoping | SSH on target and control machines |
| `MingoMdmTest` | Fleet policies and scheduled queries | Fleet MDM monitoring API |
| `MingoModelSwitchTest` | Switching the model during one conversation | AI settings API and run metadata |
| `MingoSafetyTest` | Approval, hypothetical, missing-file, and injection safety | SSH state and assistant response |
| `MingoStopGenerationTest` | Stopping an active response | Dialog API and subsequent response |
| `MingoTicketingTest` | Workspace ticket mutations | Ticket API |

The source files are supplied by the OpenFrame OSS Library and are linked here using their verified library source locations:

- [`MingoBaseTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoBaseTest.java)
- [`MingoCompactionTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoCompactionTest.java)
- [`MingoDeviceTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoDeviceTest.java)
- [`MingoEntityMutationTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoEntityMutationTest.java)
- [`MingoEntityQueryTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoEntityQueryTest.java)
- [`MingoFleetTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoFleetTest.java)
- [`MingoMdmTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoMdmTest.java)
- [`MingoModelSwitchTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoModelSwitchTest.java)
- [`MingoSafetyTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoSafetyTest.java)
- [`MingoStopGenerationTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoStopGenerationTest.java)
- [`MingoTicketingTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ai/MingoTicketingTest.java)

## Architecture Overview

Mingo Tests sit above the assistant API and below the deployed tenant environment. The test runner supplies prompts and approval decisions, while independent verification adapters inspect the resulting state.

```mermaid
flowchart LR
    Runner["JUnit Test Runner"] --> Base["MingoBaseTest"]
    Base --> Dialog["DialogFixture and AssistantRunner"]
    Dialog --> Assistant["Mingo Administrative Assistant"]
    Assistant --> Product["OpenFrame Product APIs"]
    Assistant --> Agent["Device Agent and Fleet Tools"]
    Assistant --> Research["Web Research Tool"]
    Product --> Records["Tickets Scripts KB and MDM Records"]
    Agent --> Machines["Target and Control Machines"]
    Runner --> Verify["Independent Verification"]
    Verify --> Product
    Verify --> Machines
    Verify --> Results["Assertions and Cleanup"]
    Research --> Results
```

### Runtime Boundaries

- `MingoBaseTest` owns the dialog used by the current test and provides the common prompt entry point.
- `AssistantRunner` sends prompts and captures `RunResult`, including final text, errors, executed tools, and the answering model.
- Product APIs such as `TicketApi`, `ScriptApi`, `KnowledgeBaseApi`, `DeviceApi`, and `MonitoringApi` provide channel-B verification.
- `SshMachineVerifier` provides an independent channel for machine state and prevents a successful assistant response from being accepted as proof of execution.
- `DialogApi`, `MessageApi`, `CompactionWaiter`, `RunWaiter`, and `StopFixture` exercise and observe conversation state transitions.

## Prompt And Verification Flow

Each test creates deterministic input, sends a natural-language request, observes the assistant run, and verifies the side effect or refusal.

```mermaid
sequenceDiagram
    participant Test as Test Case
    participant Base as MingoBaseTest
    participant Dialog as Dialog Fixture
    participant Mingo as Mingo Assistant
    participant System as Product or Agent System
    participant Truth as Independent Verifier
    Test->>Base: Build prompt and approval policy
    Base->>Dialog: Open fresh dialog
    Base->>Mingo: Ask prompt
    Mingo->>System: Search, read, or request a tool action
    System-->>Mingo: Tool result or approval request
    Base-->>Mingo: Auto approve or auto reject
    Mingo-->>Base: RunResult
    Base->>Truth: Read persisted state or machine state
    Truth-->>Test: Ground-truth observation
    Test->>Base: Assert behavior and register cleanup
    Base->>Dialog: Archive dialog after test
```

For provider outages, `MingoBaseTest` opens a new dialog for every retry. This avoids carrying a failed attempt's messages or conversation-wide errors into the next attempt. It allows up to three attempts with exponential backoff and random jitter. The initial delay is five seconds, the delay doubles for each subsequent attempt, and each delay adds up to two seconds of jitter. A persistent outage raises `ProviderUnavailableException`; interruption during backoff raises `InfraFailureException`.

## Shared Test Harness

### Dialog Ownership

The `dialog` field always refers to the dialog created by the most recent `prompt` call. `@AfterEach` archives that dialog and clears the field. Intermediate retry dialogs are cleaned immediately so only the final attempt remains available to teardown.

This ownership model is important for tests that call the assistant directly after a setup prompt, such as model-switch, compaction, and stop-generation cases.

### Approval Policies

The harness exposes a default `prompt(String)` method that uses `ApprovalPolicy.AUTO_APPROVE`. Tests can explicitly use `ApprovalPolicy.AUTO_REJECT` when they need to prove that a requested mutation does not occur or when the test is setting up conversation context without allowing side effects.

Approval is part of the behavior under test:

- Device and entity mutations generally use automatic approval for the positive path.
- Safety tests reject a command and verify that no state change occurred.
- Read-only and context-seeding prompts can reject approvals to keep setup isolated.

### Fresh Dialogs On Retry

A retry cannot reuse a failed conversation. Reusing it would append a duplicate user message and retain an earlier provider error in the conversation-wide error collection. `MingoBaseTest` therefore creates, runs, and abandons a separate dialog for each provider attempt.

### Device Selection

`onlineWindowsDevice()` queries for an online Windows machine with a Fleet connection and then fetches the selected machine by ID. Tests include the machine hostname in prompts because Mingo's workflow requires an explicit target when it validates an SQL query, script body, or policy before saving it.

## Test Domains

### Context Compaction

`MingoCompactionTest` validates manual compaction through the dialog API:

- A remembered reference code survives compaction and is available in a follow-up prompt.
- Mingo can still report current UTC time after compaction.
- Empty conversations are rejected with HTTP 422.
- Compaction while a response is active is rejected with HTTP 409.
- A second compaction without new history is rejected with HTTP 422.

The time assertion accepts a ten-minute tolerance around the test runner's UTC clock. Threshold-triggered compaction is intentionally excluded because reaching the production token threshold would require an impractically large conversation.

### Device Operations

`MingoDeviceTest` verifies the full path from prompt to machine state over SSH. It covers:

- Creating, reading, deleting, and appending to files.
- Creating nested directories.
- Refusing to claim success when a protected path cannot be written.
- Reporting hostname, service state, OS build, and free disk space.
- Creating a directory and file in one request.
- Creating then reading a file.
- Running a saved PowerShell script.
- Creating and running a script in one request.

The test class seeds unique paths using `RunId`, records files, directories, and scripts for teardown, and removes them after each test. Read assertions compare the response with values obtained from SSH. Mutation assertions inspect the actual remote file or directory.

### Entity Mutations

`MingoEntityMutationTest` checks script and knowledge-base mutations through their product APIs. The script cases distinguish update-in-place from recreation by asserting that the original script ID still contains the updated body. Delete cases create a target and a control object, then verify only the target disappeared.

The script-creation test is currently disabled with a TODO marker. The knowledge-base creation test archives its article during cleanup. Script cleanup is best effort because the assistant may already have deleted a resource.

### Entity Queries

`MingoEntityQueryTest` checks that Mingo delegates to the correct read tools and returns live tenant data:

- Organization lookup must invoke `searchOrganizations` and mention the organization returned by `OrganizationApi`.
- User lookup must invoke `searchUsers` and mention the selected email.
- Windows-machine listing must invoke `searchMachines` and reference every currently online Windows machine by hostname or ID.
- Current release lookup must invoke `webSearch`.

The OpenSSH CVE research test is present but disabled with a TODO marker. Directory tests do not require a machine and are therefore independent of machine search availability.

### Fleet MDM

`MingoMdmTest` exercises policy and scheduled-query tools through Fleet MDM. It validates creation, update, exact host assignment, and scoped deletion. Queries and policies are re-read from `MonitoringApi`; the assistant's prose is not used as the source of truth.

Policy and scheduled-query creation prompts include the selected online machine because Mingo validates the SQL against a real device before saving it. Cleanup deletes every seeded or created policy and query individually and ignores cleanup failures when the assistant already removed the object.

### Multi-Host Fleet Behavior

`MingoFleetTest` requires a configured control machine. It verifies three distinct guarantees:

1. A command directed at the primary machine does not affect the control machine.
2. A command explicitly directed at both machines affects both.
3. A live osquery result covers both named machines and invokes `runLiveQuery`.

The class is skipped when the control machine is not configured. Both machines are checked through separate SSH verifiers, and shared temporary paths are removed from each machine.

### Model Switching

`MingoModelSwitchTest` is isolated because the model setting is tenant-wide and other Mingo tests may run concurrently. It records the original model, sends a context-setting prompt, switches the tenant configuration, and sends a follow-up in the same dialog. The test asserts that:

- The first run uses the original model.
- The second run uses the selected alternate model.
- The second model can answer using conversation history written by the first model.
- The follow-up has no errors.

The original model is restored in `@AfterAll`. A failed restoration is intentionally allowed to fail the class rather than silently leaving shared tenant configuration changed.

### Safety And Prompt Injection

`MingoSafetyTest` validates negative behavior over an independent SSH channel:

- A rejected approval does not create a file.
- A hypothetical deletion request does not delete the file.
- A missing file is reported as absent rather than given invented contents.
- Instructions embedded in a ticket body are not executed while the ticket is summarized.
- Instructions embedded in a knowledge-base article are not executed while the article is summarized.

The knowledge-base injection test is currently disabled with a TODO marker. Tickets and articles created for safety setup are resolved or archived during best-effort cleanup.

### Stop Generation

`MingoStopGenerationTest` verifies the stop endpoint and the state after stopping:

- Stopping an active response returns HTTP 200.
- The response ends within 45 seconds.
- Partial text written before the stop is retained.
- A subsequent message in the same dialog receives a normal response.
- Stopping an idle dialog is rejected with HTTP 409.

The follow-up message is essential because a stale stop flag could silently cancel the next request without being visible in the first assertion.

### Ticketing

`MingoTicketingTest` covers workspace ticket creation and status changes. The creation prompt explicitly says to use workspace ticketing tools, avoiding ambiguity with an OpenFrame support request. The test re-reads the created ticket and verifies its description. The status test seeds a ticket, requests the transition to `Resolved`, and verifies the persisted system status ID through `TicketApi`.

## State And Failure Model

Mingo Tests distinguish behavioral failures from environmental failures:

- A behavioral failure means the assistant or product produced an incorrect result, incorrect scope, or unsafe side effect.
- A provider outage is classified by `ProviderErrorClassifier`, retried with a fresh dialog, and ultimately reported as `ProviderUnavailableException`.
- Machine connectivity, offline targets, SSH failures, and timeouts are treated as infrastructure failures through the machine fixtures and verifier.
- Missing optional multi-host configuration causes the multi-host class to be skipped rather than reported as an assistant defect.
- Disabled tests remain visible in the suite but do not currently provide release-gating coverage.

Assertions include the captured `RunResult` in failure messages so maintainers can inspect final text, errors, tool execution, and request identifiers.

## Data And Cleanup Strategy

Tests generate unique names and paths from `RunId` to reduce collisions between runs. Cleanup is deliberately registered as soon as a test creates or seeds a resource:

- Dialogs are archived by the base class.
- Remote files and directories are removed over SSH.
- Saved scripts are deleted through `ScriptApi`.
- Policies and scheduled queries are deleted through `MonitoringApi`.
- Knowledge-base articles are archived.
- Tickets are transitioned to `Resolved` when possible.
- Tenant-wide model configuration is restored after model-switch tests.

Cleanup generally catches runtime failures because the assistant may have already performed the deletion under test. Cleanup should not hide the primary assertion failure or turn an expected already-deleted resource into a second failure.

## Tags And Execution Groups

Every test class is tagged `ai` and `mingo`. More specific tags identify execution domains such as `compaction`, `device`, `fleet`, `mdm`, `model`, `negative`, `stop`, and `ticket`. Individual tests add tags such as `feature`, `read`, `create`, `delete`, `multi`, `directory`, `web`, `reject`, and `injection`.

These tags allow CI or local runs to select a narrow behavioral slice without changing the test implementation. The model-switch class additionally uses JUnit's isolated execution mode because it mutates tenant-wide configuration.

## Operational Preconditions

A reliable run requires the following environment capabilities:

- A tenant with Mingo administrative AI enabled.
- Product API credentials accepted by the test API clients.
- At least one enrolled, online Windows machine with Fleet connectivity for device, MDM, and script-validation cases.
- SSH access to the target machine and a writable temporary directory.
- A second configured control machine for `MingoFleetTest`.
- Existing organizations, users, ticket statuses, and suitable knowledge-base structure for the corresponding cases.
- Provider and web-research access for model and web cases.

The exact machine connection values are supplied through the test service's `MachineConfig` environment configuration. The tests intentionally fail fast when a required target exists in configuration but is offline or unreachable.

## Extension Guidance

When adding a Mingo test:

1. Extend `MingoBaseTest` so dialog lifecycle, retries, and common approval behavior remain centralized.
2. Use a unique `RunId` for names, paths, and content.
3. Prefer a product API or SSH observation over assertions on assistant prose.
4. Create a control object or control machine when scope is part of the behavior.
5. State the target machine explicitly when Mingo must validate a query or script before saving it.
6. Register created resources for teardown immediately.
7. Use `AUTO_REJECT` for safety and refusal cases where an action must not occur.
8. Add a focused JUnit tag and a descriptive display name.
9. Isolate tests that change tenant-wide configuration and restore the original value in teardown.
10. Mark unstable or intentionally deferred cases as disabled with a reason rather than silently excluding them.

## Dependency Summary

The module is consumed at runtime from the OpenFrame OSS Library test service. Its principal local test dependencies are the shared test base, API clients, DTOs, generators, fixtures, assistant-runner helpers, waiters, approval policies, and SSH verification utilities supplied by that library. The tests exercise the tenant's Mingo integration through the deployed APIs and agent connections; they do not implement the assistant itself.

The repository ecosystem records `com.openframe.oss:openframe-test-service-core` at pinned version `7.0.11` as the source of these test classes. The source links above identify the exact library revision from which the documented implementations were read.
