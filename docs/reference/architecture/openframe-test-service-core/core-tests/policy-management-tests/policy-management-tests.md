# Policy Management Tests

## Purpose

The Policy Management Tests module is a focused integration-test suite for Fleet policy lifecycle and compliance behavior. It runs as part of the OpenFrame test service in this repository, while the test implementations are supplied by the pinned `openframe-test-service-core` artifact from the OpenFrame OSS Library.

The suite verifies three related capabilities:

- Creating policies from representative policy definitions.
- Assigning a policy to a suitable Fleet device.
- Deleting policies both with and without assigned devices.
- Re-evaluating policy targets and validating freshly aggregated compliance counts.

The tests use JUnit 5 and AssertJ. They interact with the system through `MonitoringApi` and `DeviceApi`, rather than asserting UI state. This keeps the checks close to the policy API and makes asynchronous Fleet behavior explicit.

## Module Location and Ownership

The module is a child of the test service's core tests. The executable test classes are defined in the OpenFrame OSS Library and consumed by this repository through `com.openframe.oss:openframe-test-service-core` version `7.0.11`.

| Component | Responsibility | Source |
| --- | --- | --- |
| `CreatePolicyTest` | Seeds empty and Windows-version policies and verifies optional device selection. | [CreatePolicyTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/CreatePolicyTest.java) |
| `DeletePolicyTest` | Removes an empty policy and a policy assigned to devices. | [DeletePolicyTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/DeletePolicyTest.java) |
| `TriggerPolicyTest` | Forces host re-evaluation and Fleet aggregation, then validates policy counts. | [TriggerPolicyTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/TriggerPolicyTest.java) |

## Architecture Overview

The module is an integration boundary around three kinds of dependencies:

1. Test fixtures and assertions supplied by the test service core.
2. OpenFrame API clients that create, read, assign, delete, and trigger policy operations.
3. Fleet devices and scheduled aggregation, which provide the asynchronous state used by compliance assertions.

```mermaid
flowchart LR
    TestRunner["OpenFrame Test Runner"] --> Create["CreatePolicyTest"]
    TestRunner --> Delete["DeletePolicyTest"]
    TestRunner --> Trigger["TriggerPolicyTest"]
    Create --> Monitoring["MonitoringApi"]
    Create --> Devices["DeviceApi"]
    Delete --> Monitoring
    Trigger --> Monitoring
    Trigger --> Devices
    Trigger --> Wait["FleetWait"]
    Monitoring --> Fleet["Fleet Policy API"]
    Devices --> Fleet
    Wait --> Fleet
    Fleet --> Policy["Policy State and Counts"]
```

## Test Lifecycle

The intended lifecycle is create, target, evaluate, and delete. `CreatePolicyTest` establishes the named policies expected by the later tests. `TriggerPolicyTest` consumes those seeded policies and validates their compliance after producing fresh host and aggregation state. `DeletePolicyTest` removes the seeded records at the end of the policy lifecycle.

```mermaid
sequenceDiagram
    participant Runner as "Test Runner"
    participant PCreate as "CreatePolicyTest"
    participant Monitor as "MonitoringApi"
    participant Device as "DeviceApi"
    participant Fleet as "Fleet"
    participant PTrigger as "TriggerPolicyTest"
    participant PDelete as "DeletePolicyTest"

    Runner->>PCreate: Create Empty policy
    PCreate->>Monitor: createPolicy(request)
    Monitor->>Fleet: Create policy
    Fleet-->>PCreate: Policy with id
    Runner->>PCreate: Create Windows version policy
    PCreate->>Device: Find online Windows device
    Device->>Fleet: Query devices and Fleet metadata
    Fleet-->>PCreate: Device and Fleet id
    PCreate->>Monitor: selectPolicyDevices(policyId, fleetId)
    Runner->>PTrigger: Re-evaluate seeded policies
    PTrigger->>Device: Refetch each assigned host
    Device->>Fleet: Request host policy evaluation
    Fleet-->>PTrigger: Updated host policy timestamp
    PTrigger->>Monitor: Trigger cleanup and aggregation
    Monitor->>Fleet: Start accepted cron run
    Fleet-->>PTrigger: Updated host count timestamp and counts
    Runner->>PDelete: Delete seeded policies
    PDelete->>Monitor: deletePolicy(policyId)
    Monitor->>Fleet: Remove policy
    Fleet-->>PDelete: Deleted policy ids
```

## Create Policy Tests

`CreatePolicyTest` covers both the minimal policy path and a policy that targets a real device.

### Empty Policy

`testAddPolicy` builds an empty policy with `MonitoringGenerator.emptyPolicy()`, creates it through `MonitoringApi.createPolicy`, and verifies that Fleet returns:

- A non-null policy identifier.
- The expected name.
- The expected description.
- The expected query.

This is the basic contract test for policy creation and confirms that the API does not silently rewrite the submitted definition.

### Device Selection

`testSelectPolicyDevice` creates the Windows-version policy and then locates an online Windows device using `DeviceApi.getDevices` with `osAndStatusDevicesFilter("WINDOWS", DeviceStatus.ONLINE)`. It verifies that the selected machine has tool connections and a Fleet identifier before calling `MonitoringApi.selectPolicyDevices`.

The test re-reads the policy and asserts that the selected device's host representation is present in `hostsIncludeAny`. This verifies the complete assignment path rather than only the request status.

```mermaid
flowchart TD
    Start["Create Windows policy"] --> Find["Find online Windows device"]
    Find --> HasAgent{"Has tool connections?"}
    HasAgent -->|"No"| Fail["Fail test"]
    HasAgent -->|"Yes"| FleetId["Resolve Fleet id"]
    FleetId --> Select["Select policy device"]
    Select --> Reload["Reload policy"]
    Reload --> Assigned{"Host is assigned?"}
    Assigned -->|"Yes"| Pass["Assignment verified"]
    Assigned -->|"No"| Fail
```

## Trigger and Compliance Tests

`TriggerPolicyTest` does not rely on a pre-existing UI badge or on an hourly schedule eventually occurring. It deliberately produces the state that it asserts:

1. Resolve a seeded policy by name.
2. Verify that its query still matches the expected fixture.
3. Refetch every assigned host.
4. Wait for each host's policy-update timestamp to advance.
5. Trigger Fleet's cleanup-and-aggregation schedule.
6. Wait for `host_count_updated_at` to advance.
7. Assert passing and failing host counts.

This sequencing separates a policy failure from stale or missing aggregation data.

### Windows-Version Policy

The Windows-version case expects every assigned host to pass. It asserts that:

- The policy has at least one assigned host.
- `failingHostCount` is zero.
- `passingHostCount` equals the number of assigned hosts.

The test uses `FleetWait` because host check-in and server-side aggregation are asynchronous.

### Empty Policy

The empty-policy case represents an intentionally untargeted policy. Fleet can expose `hosts_include_any` as `null` for this state, so the test normalizes `null` to an empty list before asserting that no hosts are assigned. After aggregation it expects both passing and failing counts to be zero.

### Timestamp Semantics

The test intentionally observes `host_count_updated_at`, not `updated_at`:

- `updated_at` describes edits to the policy record.
- `host_count_updated_at` changes when Fleet recomputes host compliance counts.
- A null `host_count_updated_at` means the policy has not yet been aggregated or its results were reset.

The test treats a null initial timestamp as `Instant.EPOCH`, then requires the post-trigger timestamp to be newer. This prevents an old aggregation result from satisfying the test.

## Delete Policy Tests

`DeletePolicyTest` is tagged `archive` and contains two deletion scenarios based on seeded policy names:

- `testDeleteEmptyPolicy` finds the `Empty` policy and verifies that its identifier appears in the deletion response.
- `testDeletePolicyWithDevices` finds the `Windows version` policy and verifies deletion after device assignment.

Both cases first retrieve policies with `MonitoringApi.getPolicies`, locate the expected record with `findPolicyByName`, and fail with a descriptive assertion if the fixture is absent. The second scenario is important because it verifies deletion of a policy with device relationships, not only an unused record.

## Shared APIs and Fixtures

| Dependency | Use in this module |
| --- | --- |
| `BaseTest` | Common test superclass for the policy test classes. |
| `MonitoringApi` | Policy creation, lookup, assignment, deletion, host refetch, and aggregation-trigger operations. |
| `DeviceApi` | Device filtering, device lookup, Fleet identifier lookup, and host policy state reads. |
| `MonitoringGenerator` | Reusable empty and Windows-version policy requests, host matching, and policy lookup helpers. |
| `DeviceGenerator` | Fleet identifier extraction and operating-system/status device filters. |
| `FleetWait` | Polling asynchronous host evaluation, trigger acceptance, and aggregation completion. |
| `Policy` and `CreatePolicyRequest` | Policy request and response models, including assigned hosts and compliance counts. |

These helpers are imported from the upstream `openframe-test-service-core` artifact. Their implementation is therefore versioned with the library release rather than duplicated in this repository.

## Preconditions and Environment Assumptions

The suite expects an integration environment with:

- Fleet policy APIs reachable through the configured test-service client.
- At least one online Windows device with tool connections and a Fleet identifier.
- A test fixture that permits creation of the `Empty` and `Windows version` policies.
- Fleet support for host refetch and the `CLEANUPS_THEN_AGGREGATION` cron trigger.
- A test runner configured to allow the asynchronous waits used by `FleetWait`.

The trigger tests are sensitive to Fleet-wide scheduling. A trigger response of `409` means a run is already in flight; the test retries until Fleet accepts a run with status `200`. If Fleet never accepts a run within the configured 60-second window, the failure indicates an environment or Fleet scheduling problem rather than a policy assertion failure.

## Failure Diagnosis

| Failure symptom | Likely cause |
| --- | --- |
| No `Empty` or `Windows version` policy | The creation fixture did not run, cleanup ran too early, or the test environment has stale data. |
| No online Windows device | Fleet inventory is unavailable, the device is offline, or the environment lacks the required fixture. |
| Device has no tool connections or Fleet id | Device registration or Fleet integration is incomplete. |
| Host policy timestamp does not advance | The host did not check in after refetch, or Fleet did not process the refetch request. |
| Aggregation timestamp does not advance | Fleet rejected or did not complete the scheduled aggregation. |
| Windows policy has failing hosts | The host does not satisfy the seeded query, its reported state is stale, or policy data changed outside the test. |
| Empty policy has assigned hosts | The fixture was modified or a previous test left relationships behind. |
| Query mismatch | A seeded policy was edited, so compliance results no longer represent the intended fixture. |

## Execution Order and Isolation

The classes are logically dependent on named seeded policies. A normal end-to-end run should create the policies before triggering compliance checks and should delete them after validation. Because deletion tests use fixed names, parallel execution against the same Fleet tenant can cause races: one worker may delete a policy while another worker is still evaluating it.

For reliable execution, isolate the test tenant or serialize policy-management cases that share the `Empty` and `Windows version` fixtures. The trigger tests should also be given enough time for host check-in and Fleet aggregation; reducing their timeouts can turn infrastructure latency into false failures.

## Scope Summary

Policy Management Tests validates the policy lifecycle at the API and Fleet integration boundary:

- **Creation:** policy fields are preserved and identifiers are returned.
- **Assignment:** a real online device can be selected and appears in policy details.
- **Evaluation:** host results are refreshed and aggregate counts are freshly stamped.
- **Compliance:** targeted and untargeted policies produce the expected counts.
- **Deletion:** both unassigned and assigned policies can be removed.

The module is therefore a behavioral contract for policy management, device targeting, and asynchronous compliance aggregation rather than a unit test of individual helper methods.
