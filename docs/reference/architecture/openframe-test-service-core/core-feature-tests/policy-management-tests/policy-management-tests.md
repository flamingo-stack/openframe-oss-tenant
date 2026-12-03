# Policy Management Tests

## Purpose

The Policy Management Tests module validates the lifecycle and runtime evaluation of Fleet monitoring policies in the OpenFrame test service. It is implemented in the `com.openframe.oss:openframe-test-service-core` artifact and is executed by this repository's `openframe/services/openframe-test` service.

The module covers three complementary concerns:

- Creating policies and verifying that the persisted definition matches the request.
- Assigning a policy to a real online Windows device and verifying the resulting host selection.
- Deleting policies both before and after device assignment.
- Forcing policy re-evaluation and aggregation, then asserting compliance counts from the persisted policy rather than relying on a UI status badge.

The test classes are supplied by the OpenFrame OSS Library at version `7.0.11`. The source files are:

- [CreatePolicyTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/CreatePolicyTest.java)
- [DeletePolicyTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DeletePolicyTest.java)
- [TriggerPolicyTest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TriggerPolicyTest.java)

## Module Context

Policy Management Tests is a child of the core feature test suite in `openframe-test-service-core`. It uses the shared test foundation represented by `BaseTest`, the Fleet-facing `MonitoringApi`, the device-facing `DeviceApi`, and the asynchronous polling helper `FleetWait`.

The module does not define the policy API, policy DTOs, device DTOs, or Fleet aggregation implementation. Those responsibilities belong to the test-service support code and the Fleet system under test. These tests verify the observable contract exposed through those support APIs.

## Architecture Overview

The tests are organized as a lifecycle-oriented suite. Creation establishes named seed policies, device selection adds a real target to one policy, triggering verifies asynchronous compliance evaluation, and deletion removes both policy variants.

```mermaid
flowchart LR
    TestRunner["JUnit Test Runner"] --> Create["CreatePolicyTest"]
    TestRunner --> Trigger["TriggerPolicyTest"]
    TestRunner --> Delete["DeletePolicyTest"]
    Create --> Monitoring["MonitoringApi"]
    Trigger --> Monitoring
    Delete --> Monitoring
    Create --> Devices["DeviceApi"]
    Trigger --> Devices
    Trigger --> Wait["FleetWait"]
    Monitoring --> Fleet["Fleet Monitoring Service"]
    Devices --> Fleet
    Fleet --> PolicyStore["Policy State and Host Counts"]
```

### Core Components

| Component | Responsibility |
| --- | --- |
| `CreatePolicyTest` | Creates an empty policy, creates a Windows-version policy, and assigns the latter to a qualifying device fleet. |
| `DeletePolicyTest` | Deletes the seeded empty policy and the seeded policy with devices, asserting that each identifier is returned as deleted. |
| `TriggerPolicyTest` | Re-fetches assigned hosts, triggers Fleet's cleanup-and-aggregation schedule, waits for a new aggregation timestamp, and verifies pass/fail counts. |
| `MonitoringApi` | Test-service API facade used to create, list, read, select devices for, delete, refetch, and aggregate policies. |
| `DeviceApi` | Test-service API facade used to find suitable online devices and read Fleet host state. |
| `FleetWait` | Polling abstraction used to wait for host policy timestamps and policy aggregation timestamps to advance. |
| `BaseTest` | Shared test base inherited by all three policy test classes. Its implementation is outside the supplied module components. |

## Test Lifecycle

The intended data lifecycle is represented below. The tests use stable policy names and generator-provided definitions to identify the records created by the suite.

```mermaid
flowchart TD
    Start["Suite Starts"] --> CreateEmpty["Create Empty Policy"]
    CreateEmpty --> CreateWindows["Create Windows Version Policy"]
    CreateWindows --> SelectDevice["Select Online Windows Device"]
    SelectDevice --> Reevaluate["Refetch Hosts and Aggregate"]
    Reevaluate --> AssertCounts["Assert Passing and Failing Counts"]
    AssertCounts --> DeleteEmpty["Delete Empty Policy"]
    DeleteEmpty --> DeleteWindows["Delete Policy With Devices"]
    DeleteWindows --> EndState["Policy Records Removed"]
```

This is a logical lifecycle rather than a guaranteed JUnit execution order. The tests have data dependencies: `TriggerPolicyTest` expects the named policies and device assignment established by `CreatePolicyTest`, while `DeletePolicyTest` expects those same named policies to exist. The test runner or pipeline must therefore provide the fixture setup and ordering policy required by the suite.

## Policy Creation

### Empty Policy

`CreatePolicyTest.testAddPolicy` obtains an empty policy request from `MonitoringGenerator.emptyPolicy()` and sends it through `MonitoringApi.createPolicy`.

The test verifies that:

- The service assigns a non-null policy identifier.
- The persisted name equals the request name.
- The persisted description equals the request description.
- The persisted query equals the request query.

The resulting policy is intentionally unassigned. It becomes the fixture used by the empty-policy compliance and deletion cases.

### Windows Version Policy

`CreatePolicyTest.testSelectPolicyDevice` obtains a Windows-version request from `MonitoringGenerator.windowsVersionPolicy()`. It first verifies the same persisted-field invariants as the empty-policy case.

It then selects a device through the following checks:

1. Query devices using `DeviceApi.getDevices` with an operating-system and status filter for Windows and online devices.
2. Assert that at least one matching device exists.
3. Read the first device by machine identifier.
4. Assert that the device has tool connections, indicating that an agent is present.
5. Derive the Fleet identifier with `DeviceGenerator.getFleetId` and assert that it is available.
6. Call `MonitoringApi.selectPolicyDevices` with the policy identifier and Fleet identifier.
7. Re-read the policy and assert that the selected device host appears in `hostsIncludeAny`.

```mermaid
sequenceDiagram
    participant Test as "CreatePolicyTest"
    participant Mon as "MonitoringApi"
    participant Dev as "DeviceApi"
    participant Fleet as "Fleet Monitoring Service"

    Test->>Mon: Create Windows version policy
    Mon-->>Test: Policy with identifier and definition
    Test->>Dev: Find online Windows devices
    Dev-->>Test: Matching devices
    Test->>Dev: Read selected device
    Dev-->>Test: Device with agent and Fleet identifier
    Test->>Mon: Select policy device
    Mon->>Fleet: Assign host to policy
    Fleet-->>Mon: Assignment accepted
    Test->>Mon: Read policy details
    Mon-->>Test: Policy containing selected host
```

## Policy Triggering and Compliance

`TriggerPolicyTest` replaces UI-oriented compliance checks with direct state production and verification. A policy status badge can remain pending until Fleet's aggregation process runs, so the test explicitly causes the state it intends to assert.

### Seed Resolution

`resolveSeededPolicy` locates a policy by name using `MonitoringGenerator.findPolicyByName`, then reads its details through `MonitoringApi.getPolicy`. It also compares the stored query with the expected query generated by `emptyPolicy()` or `windowsVersionPolicy()`.

This query comparison is important because editing a policy resets its pass/fail results. Without the guard, a changed fixture could produce an ambiguous compliance failure.

### Assigned Host Normalization

`assignedHosts` treats a null `hostsIncludeAny` value as an empty list. Fleet uses null for an untargeted policy rather than returning an empty collection, so this normalization allows the empty-policy case to assert that no hosts are assigned without dereferencing null.

### Re-evaluation Algorithm

`reEvaluate` performs these steps:

1. Capture the current `host_count_updated_at` value, using the Unix epoch when the policy has never been aggregated.
2. For every assigned host, read its current policy-update timestamp.
3. Request a host refetch with `MonitoringApi.refetchFleetHost`.
4. Poll with `FleetWait` until the host's policy-update timestamp is newer than the captured value.
5. Trigger `MonitoringApi.CLEANUPS_THEN_AGGREGATION` through `MonitoringApi.triggerCronSchedule`.
6. Require an HTTP-like status of `200`, represented by `TRIGGER_STARTED`, meaning Fleet accepted and started this run. A `409` indicates that another run is already in flight and is not accepted as evidence for this test.
7. Poll the policy until `host_count_updated_at` is newer than the timestamp captured at the start.
8. Return the freshly read policy for count assertions.

The aggregation timeout is 180 seconds. Trigger acceptance is retried for up to 60 seconds. These values reflect that host check-in and server-wide policy aggregation are asynchronous and have different completion times.

```mermaid
flowchart TD
    ReadPolicy["Read Policy and Previous Aggregation Time"] --> Hosts["Enumerate Assigned Hosts"]
    Hosts --> Refetch["Request Host Refetch"]
    Refetch --> HostWait["Wait for Host Policy Timestamp"]
    HostWait --> Trigger["Trigger Cleanup and Aggregation"]
    Trigger --> Accepted{{"Trigger Accepted?"}}
    Accepted -->|"No"| Retry["Retry Until Trigger Timeout"]
    Retry --> Trigger
    Accepted -->|"Yes"| AggregateWait["Wait for New host_count_updated_at"]
    AggregateWait --> Counts["Assert Passing and Failing Counts"]
```

### Windows Policy Assertion

`testWindowsVersionPolicyIsCompliant` resolves the `Windows version` policy and requires at least one assigned host. After re-evaluation, it asserts that:

- `failingHostCount` is zero.
- `passingHostCount` equals the number of assigned hosts.

This verifies both the result and the completeness of the aggregation.

### Empty Policy Assertion

`testEmptyPolicyIsCompliant` resolves the `Empty` policy and requires that it have no assigned hosts. After aggregation, it asserts that both passing and failing counts are zero. This distinguishes an intentionally untargeted policy from a policy whose assigned hosts have not yet reported results.

## Policy Deletion

`DeletePolicyTest` is tagged `archive` and contains two deletion scenarios:

- `testDeleteEmptyPolicy` lists policies, locates the policy named `Empty`, deletes it, and verifies that the returned deleted identifiers contain its identifier.
- `testDeletePolicyWithDevices` lists policies, locates the policy named `Windows version`, deletes it, and verifies the same identifier contract.

The second case verifies deletion of a policy after device selection, while the first verifies deletion of an unassigned policy. Both cases assert that the fixture exists before deletion, so a missing fixture is reported as setup or lifecycle failure rather than silently treated as a successful delete.

## Tags and Test Classification

| Test Class or Case | Tags | Meaning |
| --- | --- | --- |
| `CreatePolicyTest.testAddPolicy` | `feature`, `device` | Policy creation contract. |
| `CreatePolicyTest.testSelectPolicyDevice` | `feature`, `device` | Policy-to-device assignment contract. |
| `DeletePolicyTest` | `archive` | Cleanup and deletion scenarios. |
| `TriggerPolicyTest.testWindowsVersionPolicyIsCompliant` | `mdm`, `scheduled` | Compliance after host refetch and scheduled aggregation. |
| `TriggerPolicyTest.testEmptyPolicyIsCompliant` | `mdm`, `scheduled` | Compliance semantics for an untargeted policy. |

## Dependencies and External Boundaries

The module depends on the following library-provided concepts:

- `com.openframe.test.api.MonitoringApi` for policy operations and schedule triggering.
- `com.openframe.test.api.DeviceApi` for device discovery, device reads, and Fleet host state.
- `com.openframe.test.data.dto.policy.Policy` and `CreatePolicyRequest` for policy state and creation input.
- `com.openframe.test.data.dto.device.Machine` and `DeviceStatus` for device selection.
- `com.openframe.test.data.generator.MonitoringGenerator` for canonical policy definitions and policy lookup.
- `com.openframe.test.data.generator.DeviceGenerator` for Fleet identifiers, device filters, and host names.
- `com.openframe.test.helpers.FleetWait` for bounded polling of asynchronous Fleet state.

The system boundary is Fleet. The tests do not directly manipulate its database or invoke its internal aggregation implementation. They request public operations through the test API facade and verify returned policy and host state.

## Failure Interpretation

The assertions intentionally separate different classes of failure:

- A missing policy name indicates fixture creation, ordering, or environment setup failure.
- A changed query indicates fixture drift and invalidates downstream compliance assertions.
- No matching online Windows device indicates insufficient device or agent inventory.
- A device without tool connections indicates that the selected machine is not ready for Fleet policy evaluation.
- A host timestamp that does not advance indicates that refetch or host check-in did not complete.
- A trigger that never returns `200` indicates that Fleet could not accept a new aggregation run within the trigger window.
- An unchanged `host_count_updated_at` indicates that aggregation did not complete within the aggregation timeout.
- Non-zero failing counts for the Windows policy indicate a policy or host compliance issue after fresh evaluation.
- Non-zero counts for the empty policy indicate incorrect handling of an untargeted policy.

## Operational Preconditions

To run the module reliably, the environment should provide:

1. A reachable Fleet-backed OpenFrame test environment.
2. At least one online Windows device with an installed agent and a resolvable Fleet identifier.
3. Permission for the test identity to create, read, assign, trigger, and delete policies.
4. A scheduler endpoint that accepts the cleanup-and-aggregation trigger.
5. Sufficient time for host check-in and server-wide aggregation, subject to the 60-second trigger-acceptance and 180-second aggregation waits.
6. Fixture execution that creates the `Empty` and `Windows version` policies before trigger and deletion cases consume them.

## Summary

Policy Management Tests verifies more than CRUD responses. It validates policy definitions, device targeting, asynchronous host evaluation, server-side aggregation, compliance counts, and deletion behavior. Its most important design choice is to create fresh observable state before asserting compliance: hosts are refetched, aggregation is explicitly triggered, and `host_count_updated_at` is used to prove that the counts being asserted were produced by the current run.
