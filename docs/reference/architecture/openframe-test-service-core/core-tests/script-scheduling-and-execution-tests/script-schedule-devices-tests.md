# Script Schedule Devices Tests

## Overview

The Script Schedule Devices Tests module is an end-to-end coverage suite for assigning devices to scheduled scripts. It validates the device-targeting contract exposed by the test APIs, including device discovery, incremental assignment and removal, bulk search operations, full replacement, criteria-based selection, and platform validation.

The suite is implemented by `ScriptScheduleDevicesTest` in the `openframe-test-service-core` artifact. It runs through the repository's `openframe-test` service and uses the shared test API and data-generator layers supplied by the OpenFrame OSS Library.

The test schedule is created for a future time slot. This prevents assignment coverage from dispatching a script while the tests are exercising targeting behavior. Each test run also removes its schedules and scripts during cleanup.

## Source And Ownership

- **Implementation:** `ScriptScheduleDevicesTest`
- **Package:** `com.openframe.test.tests`
- **Artifact:** `com.openframe.oss:openframe-test-service-core`
- **Repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Source file:** [ScriptScheduleDevicesTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleDevicesTest.java)
- **Execution tags:** `saas`, `needs-device`; feature cases additionally use `feature`, and the platform mismatch case uses `negative`

## Responsibilities

The module verifies that a script schedule can target devices through both explicit and rule-based mechanisms:

1. Discover a suitable enrolled device before the test sequence begins.
2. Create a script and future schedule compatible with the selected device's operating system.
3. Inspect the picker before and after assignment.
4. Confirm idempotent single-device assignment.
5. Remove a device and confirm repeated removal is harmless.
6. Assign or remove devices using search-based bulk operations.
7. Replace the complete device set using PUT-style semantics.
8. Resolve devices from operating-system and optional organization criteria.
9. Reject a device whose platform does not match the schedule.
10. Clean up schedules, assignments, and scripts even when individual cleanup actions fail.

## Test Architecture

The test is an ordered stateful workflow. The first test creates the shared script and schedule; later tests reuse that schedule through `requireSchedule()`. JUnit ordering is therefore part of the test design rather than an incidental execution detail.

```mermaid
flowchart TD
    Setup["BeforeAll: select enrolled device"] --> Assign["Order 1: assign device"]
    Assign --> Unassign["Order 2: unassign device"]
    Unassign --> Bulk["Order 3: assign and remove by search"]
    Bulk --> Replace["Order 4: replace device set"]
    Replace --> Criteria["Order 5: select by criteria"]
    Criteria --> Mismatch["Order 6: reject platform mismatch"]
    Mismatch --> Cleanup["AfterAll: clear and delete test data"]
```

### Shared State

The class stores the following state in static fields so that ordered test methods operate on the same test objects:

| State | Purpose |
| --- | --- |
| `device` | Enrolled machine selected for targeting assertions. |
| `script` | Primary script created for the selected device platform. |
| `otherScript` | Script created for the intentionally mismatched platform. |
| `schedule` | Primary future-dated schedule used by orders 1 through 5. |
| `mismatched` | Secondary schedule used by the negative platform test. |
| `RUN_ID` and `NAME` | Unique naming scope for parallel or repeated runs. |
| `PAGE` | Picker page size, fixed at 50. |

## Device Discovery And Preconditions

`pickDevice()` runs before all tests and calls `DeviceApi.getAnyDevice(...)`. The selection first prefers Windows devices and then applies the listed-status filter. The implementation allows the shared tenant to return a Mac when no preferred Windows device is available.

The method does not fail the entire suite when no enrolled device exists. Instead, `requireDevice()` uses a JUnit assumption. The device-dependent cases are aborted with a diagnostic message explaining that an enrolled machine is required. `requireSchedule()` first applies the same device assumption and then verifies that the ordered setup test created a schedule.

This behavior explains the `needs-device` tag: the test is meaningful only after a tenant contains an enrolled machine. The class comment notes that the `tenant` environment excludes this tag, while pipeline phases run after device enrollment.

## API And Data Flow

The test coordinates API clients, generators, and DTOs rather than calling GraphQL directly. The API layer performs the transport and error handling; the generator layer builds platform-aware request data; DTOs expose the resulting schedule, device, and error state to assertions.

```mermaid
flowchart LR
    Test["ScriptScheduleDevicesTest"] --> DeviceApi["DeviceApi"]
    Test --> ScriptApi["ScriptApi"]
    Test --> ScheduleApi["ScriptScheduleApi"]
    Test --> Generators["Device, script, and schedule generators"]
    DeviceApi --> Tenant["Tenant device data"]
    ScriptApi --> Tenant
    ScheduleApi --> Tenant
    ScheduleApi --> ScheduleDtos["Schedule and picker DTOs"]
    ScheduleDtos --> Assertions["AssertJ assertions"]
```

The principal data types are:

- `Machine`: selected device identity, hostname, operating-system type, and optional organization ID.
- `Script`: created script identity used by schedules.
- `ScriptSchedule`: schedule identity, device count, selection mode, and criteria.
- `ScheduleDevices`: assigned and available picker results plus selection metadata.
- `ScheduleDeviceEdge`: picker entry containing the device and its assigned state.
- `ScheduleDeviceCriteriaInput`: operating-system and optional organization filters.
- `GraphqlError`: error returned when an invalid assignment is attempted.

## Test Cases

### Assign A Device To A Script Schedule

`testAssignDevice()` establishes the primary fixture and validates the picker lifecycle:

1. Require an enrolled device.
2. Create a script for the device's operating-system type.
3. Create a date-time schedule for the next day, with the device platform as the supported platform.
4. Confirm the new schedule has zero assigned devices.
5. Query the device picker using the device hostname.
6. Confirm the device is absent from `assignedDevices` but offered in `availableDevices` with `assigned=false`.
7. Add the device and confirm `deviceCount` becomes one.
8. Query the picker again and confirm the device is assigned and its edge changes to `assigned=true`.
9. Add the same device again and confirm the count remains one.

This case covers initial picker visibility, persistence, response counts, and idempotency.

### Unassign A Device From A Script Schedule

`testUnassignDevice()` removes the device created by the first test and verifies that the assignment disappears from both the schedule count and the assigned-device listing. A second removal is expected to be a no-op, leaving the count at zero.

### Assign And Unassign Every Device Matching A Search

`testAssignAllBySearch()` exercises bulk operations. It calls `addAllDevices()` with the selected hostname, confirms that at least the selected device is assigned, and then calls `removeAllDevices()` without filters. The unfiltered removal must clear the complete assignment set.

### Replace The Device Set Of A Script Schedule

`testReplaceDeviceSet()` verifies replacement semantics through `setDevices()`:

- Replacing with a singleton list produces exactly one assignment.
- Replacing with an empty list clears all assignments.

The second assertion distinguishes full replacement from incremental add or remove operations.

### Select Devices By Criteria

`testSelectByCriteria()` creates a criteria rule containing the selected device's operating-system type. When the device has an organization, its organization ID is included as an additional constraint.

The test confirms that:

- The schedule changes to `CRITERIA` selection mode.
- The criteria are returned and persisted.
- The operating-system rule is stored exactly.
- The live rule resolves to at least one device.
- A subsequent picker query resolves the selected device into `assignedDevices`.

This validates both configuration persistence and runtime resolution of criteria-based targeting.

### Reject A Device Outside The Schedule's Platforms

`testRejectsPlatformMismatch()` is the negative case. It creates a second script and schedule for the platform returned by `ScriptScheduleGenerator.otherPlatform(...)`, then attempts to add the original device.

The expected behavior is:

1. The API returns at least one `GraphqlError`.
2. The first error has a non-blank message.
3. The mismatched schedule remains at zero devices.
4. The picker does not offer the wrong-platform device as available.

The test deliberately verifies both server-side rejection and picker-side filtering.

## Process Flows

### Explicit Assignment Flow

```mermaid
sequenceDiagram
    participant Test as Test
    participant API as ScriptScheduleApi
    participant Tenant as Tenant API
    Test->>API: Query schedule devices
    API->>Tenant: Load assigned and available devices
    Tenant-->>API: Picker state
    API-->>Test: ScheduleDevices
    Test->>API: Add device IDs
    API->>Tenant: Persist assignment
    Tenant-->>API: Updated schedule
    API-->>Test: ScriptSchedule with deviceCount
    Test->>API: Query schedule devices again
    API-->>Test: Device appears assigned
```

### Criteria Resolution Flow

```mermaid
flowchart TD
    Rule["Build OS and organization criteria"] --> Save["Persist criteria on schedule"]
    Save --> Resolve["Resolve matching tenant devices"]
    Resolve --> Count["Calculate deviceCount"]
    Resolve --> Picker["Populate assignedDevices"]
    Count --> Verify["Assert persisted and resolved state"]
    Picker --> Verify
```

### Platform Rejection Flow

```mermaid
flowchart TD
    WrongSchedule["Create schedule for another platform"] --> Attempt["Attempt to assign selected device"]
    Attempt --> Error["Return GraphQL error"]
    Attempt --> NoMutation["Keep deviceCount at zero"]
    Attempt --> Filter["Exclude wrong-platform device from picker"]
    Error --> Verify["Assert rejection contract"]
    NoMutation --> Verify
    Filter --> Verify
```

## Ordering And Isolation

The class uses `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` and explicit `@Order` values from 1 through 6. This creates a deliberate dependency chain:

- Order 1 creates `script` and `schedule`.
- Orders 2 through 5 mutate and inspect `schedule`.
- Order 6 creates and validates `mismatched`.
- `requireSchedule()` prevents later tests from producing misleading failures if the primary fixture was not created.

The unique name prefix combines `E2E-` with `RunId.next()`. This reduces collisions between runs while keeping the schedule recognizable in tenant data if cleanup is interrupted.

## Cleanup And Failure Handling

`cleanup()` runs after all tests and processes both schedules and both scripts when they were created. For each schedule it first attempts to remove all devices, then attempts deletion. For each script it attempts deletion directly.

Cleanup operations are isolated with `try` blocks. A failed removal or deletion is logged as a warning and does not prevent cleanup of the remaining objects. If deletion fails, the warning includes the object ID and states that the object remains in the tenant. This makes cleanup best-effort while preserving diagnostic evidence.

## Coverage Boundaries

This module focuses on schedule-to-device targeting. It does not validate:

- Script contents or script CRUD behavior beyond creating and deleting fixture scripts.
- Schedule timing execution or dispatch results, because the slot is deliberately in the future.
- Script execution history.
- Device enrollment itself.
- Authentication or transport internals of the test API clients.
- Cross-service persistence implementation details.

Those concerns belong to the neighboring script, schedule, execution-history, device, and shared test infrastructure modules in the broader test-service suite. This document intentionally links only to the verified source file because no local documentation files were provided as link targets.

## Maintenance Guidance

When changing this module, preserve the following invariants:

1. Keep the fixture schedule future-dated so targeting tests do not dispatch scripts unexpectedly.
2. Keep the script platform aligned with the selected device for positive cases.
3. Retain ordered setup or replace it with an equivalent fixture strategy before removing `requireSchedule()`.
4. Assert both persisted counts and picker contents when changing assignment behavior.
5. Keep the negative case focused on platform mismatch and verify that rejected assignments do not mutate state.
6. Preserve best-effort cleanup so failed assertions do not leave avoidable tenant data.
7. Update the `needs-device` execution assumptions if the test pipeline's enrollment lifecycle changes.

## Summary

The Script Schedule Devices Tests module provides a focused contract suite for device targeting on script schedules. Its six ordered cases cover the complete targeting lifecycle: discover a usable device, assign it, remove it, operate on search results, replace the assignment set, resolve criteria, and reject incompatible platforms. By combining API-level operations with picker-state and persistence assertions, the module verifies both what the server stores and what the scheduling UI would be allowed to offer.
