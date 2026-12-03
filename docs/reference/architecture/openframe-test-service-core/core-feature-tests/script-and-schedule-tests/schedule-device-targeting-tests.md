# Schedule Device Targeting Tests

## Overview

The Schedule Device Targeting Tests module verifies device targeting for script schedules in the OpenFrame test service. It is implemented by `ScriptScheduleDevicesTest` in the OpenFrame OSS Library test-service artifact and runs against a tenant with an enrolled device.

The test suite validates the complete targeting lifecycle:

- Discovering eligible devices through the schedule device picker.
- Assigning and unassigning individual devices.
- Assigning and removing devices in bulk with optional search filters.
- Replacing the complete device set with PUT-style semantics.
- Selecting devices through platform and organization criteria.
- Rejecting a device whose operating system does not match the schedule platforms.
- Cleaning up schedules and scripts after the suite finishes.

The source implementation is [`ScriptScheduleDevicesTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/ScriptScheduleDevicesTest.java).

## Module Context

Schedule Device Targeting Tests is a child of the script and schedule feature tests within OpenFrame Test Service Core. It focuses on the relationship between three domain objects:

- **Device** — an enrolled machine selected for targeting.
- **Script** — the executable content associated with a schedule.
- **Script schedule** — a future execution definition with supported platform constraints and a device-selection mode.

The test uses the test-service API clients and data generators rather than calling GraphQL directly. The API clients create and query resources, while the generators create platform-compatible scripts, schedules, and device filters.

## Architecture Overview

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Suite["ScriptScheduleDevicesTest"]
    Suite --> DeviceApi["DeviceApi"]
    Suite --> ScriptApi["ScriptApi"]
    Suite --> ScheduleApi["ScriptScheduleApi"]
    Suite --> Generators["Device, Script, and Schedule Generators"]
    Suite --> Assertions["AssertJ Assertions"]
    Suite --> Assumptions["JUnit Assumptions"]
    DeviceApi --> Tenant["OpenFrame Test Tenant"]
    ScriptApi --> Tenant
    ScheduleApi --> Tenant
```

`ScriptScheduleDevicesTest` is the orchestration layer. It obtains a device, creates resources, performs ordered mutations, reads the resulting state, and removes the resources. The tenant is the system under test; the test class does not implement targeting behavior itself.

## Test Fixture Lifecycle

The fixture is shared by all ordered tests in the class:

1. `pickDevice()` runs before the test methods and searches for a preferred Windows device, falling back to any listed device.
2. `testAssignDevice()` creates a script for the selected device platform and creates a schedule one day in the future.
3. Tests two through six reuse that schedule through `requireSchedule()`.
4. `cleanup()` removes all device assignments, deletes schedules, and then deletes scripts.

The schedule is intentionally placed in a future slot. This prevents assigning a real device during the test from dispatching the script while the targeting assertions are running.

```mermaid
stateDiagram-v2
    [*] --> DeviceDiscovery
    DeviceDiscovery --> DeviceAvailable: enrolled device found
    DeviceDiscovery --> Skipped: no enrolled device
    DeviceAvailable --> ScheduleCreated: ordered test 1
    ScheduleCreated --> IndividualAssignment
    IndividualAssignment --> IndividualRemoval
    IndividualRemoval --> BulkAssignment
    BulkAssignment --> SetReplacement
    SetReplacement --> CriteriaSelection
    CriteriaSelection --> PlatformMismatch
    PlatformMismatch --> Cleanup
    Cleanup --> [*]
    Skipped --> [*]
```

### Device Preconditions

The class is tagged with `saas` and `needs-device`. Every case requires an enrolled machine. If `DeviceApi.getAnyDevice(...)` cannot find a usable device, `requireDevice()` aborts the test through a JUnit assumption rather than treating the environment limitation as a product failure.

Device discovery uses two pipeline-scoped filters:

- A Windows operating-system filter is preferred.
- A listed-status filter provides the fallback eligibility set.

The Windows preference is important because the test can construct an OS-compatible script and schedule deterministically when a Windows machine is available. The fallback supports shared tenants whose first eligible device may be a Mac.

## Test Cases

### Assign a Device to a Script Schedule

`testAssignDevice()` establishes the fixture and verifies the individual assignment path.

The test:

1. Creates a script for the selected device operating system.
2. Creates a date-time schedule for the next slot, with the selected operating system as its supported platform.
3. Confirms that a new schedule has a device count of zero.
4. Queries schedule devices using the device hostname and a page size of 50.
5. Confirms that the device is absent from assigned devices but present in the available-device picker.
6. Confirms that the picker edge reports `assigned=false`.
7. Assigns the device with `addDevices(...)`.
8. Confirms the persisted count, assigned-device membership, and picker state.
9. Repeats the assignment and verifies idempotency: the count remains one.

```mermaid
sequenceDiagram
    participant T as Test Suite
    participant D as Device API
    participant S as Script API
    participant A as Schedule API
    participant O as OpenFrame Tenant
    T->>D: Select an enrolled device
    T->>S: Create platform-compatible script
    T->>A: Create future schedule
    A->>O: Persist schedule with no devices
    T->>A: Query assigned and available devices
    A-->>T: Device is available and unassigned
    T->>A: Add selected device
    A->>O: Persist assignment
    A-->>T: Schedule device count is one
    T->>A: Add the same device again
    A-->>T: Assignment remains idempotent
```

### Unassign a Device

`testUnassignDevice()` removes the device assigned by the first test. It verifies that:

- The returned schedule has a device count of zero.
- The device is removed from `assignedDevices`.
- Removing the same device again is a no-op.

This test depends on JUnit order because it uses the schedule and device created by the first test.

### Assign and Unassign Every Device Matching a Search

`testAssignAllBySearch()` exercises bulk operations:

- `addAllDevices(...)` receives the device hostname as a search term and must assign at least the selected device.
- A subsequent device query confirms that the selected device is assigned.
- `removeAllDevices(...)` with no filter clears the entire assignment and returns a zero device count.

The assertion uses “at least one” for the search result because a hostname search may match more than one device in a shared tenant.

### Replace the Device Set

`testReplaceDeviceSet()` verifies complete replacement semantics through `setDevices(...)`:

- Replacing the set with one device yields exactly one assignment.
- Replacing the set with an empty list clears the assignment.

The empty-list assertion documents the expected PUT-style behavior: the requested set becomes the complete persisted set, rather than being interpreted as an incremental no-op.

### Select Devices by Criteria

`testSelectByCriteria()` switches the schedule from explicit device assignment to criteria-based selection.

The criteria always includes the selected device operating system. When the selected device has an organization identifier, that identifier is also included. The test then verifies that:

- The schedule reports `selectionMode=CRITERIA`.
- The criteria object is returned.
- The operating-system rule is persisted exactly.
- The resolved device count is at least one.
- A subsequent device query resolves the selected device as assigned.

This distinguishes a live rule from a static list: the schedule stores selection criteria and resolves matching devices when the schedule is queried.

### Reject a Device Outside the Schedule Platforms

`testRejectsPlatformMismatch()` is the negative case. It creates a second script and schedule for the other platform, then attempts to assign the original device.

The test expects:

- At least one `GraphqlError` from the attempted assignment.
- A nonblank rejection message.
- A persisted device count of zero.
- The mismatched device to be absent from the available-device picker.

The platform constraint is validated at both mutation and discovery boundaries: the assignment is rejected, and the picker does not offer the incompatible device.

```mermaid
flowchart TD
    Start["Selected device"] --> DevicePlatform["Read device platform"]
    DevicePlatform --> SchedulePlatform["Read schedule platform"]
    SchedulePlatform --> Compatible{"Platforms match?"}
    Compatible -->|"yes"| Offered["Device may be offered and assigned"]
    Compatible -->|"no"| Hidden["Device is excluded from picker"]
    Hidden --> Rejected["Assignment returns GraphQL error"]
    Rejected --> Unchanged["Schedule device count remains zero"]
```

## Data and State Assertions

The suite checks both aggregate and relational views of targeting:

| State or field | How it is validated | Purpose |
|---|---|---|
| `deviceCount` | Read from mutation responses and schedule-device queries | Confirms persisted assignment cardinality. |
| `assignedDevices` | Extracted device identifiers | Confirms membership in the assigned collection. |
| `availableDevices` | Searches for a `ScheduleDeviceEdge` | Confirms picker visibility and assignment state. |
| `ScheduleDeviceEdge.assigned` | Checked before and after assignment | Confirms the picker edge changes state without losing the device. |
| `selectionMode` | Checked after criteria selection | Confirms the schedule switched to criteria mode. |
| `deviceCriteria` | Checks OS and optional organization identifiers | Confirms the rule was stored and echoed. |
| `GraphqlError` | Checks nonempty list and nonblank message | Confirms invalid platform assignments fail explicitly. |

The combination of these assertions prevents a false positive in which a mutation reports success but the picker, schedule count, or resolved assignment state is inconsistent.

## Component Responsibilities

### `ScriptScheduleDevicesTest`

Owns test ordering, shared fixture state, feature and negative test tags, precondition assumptions, and cleanup. It defines the behavioral contract for device targeting but delegates all service interaction to API clients.

### `DeviceApi`

Provides device discovery for fixture setup. The test supplies pipeline-scoped operating-system and listed-status filters.

### `ScriptApi`

Creates scripts compatible with the selected device platform and deletes the scripts during cleanup. A second script is created for the platform-mismatch scenario.

### `ScriptScheduleApi`

Provides the schedule operations under test:

- Create and retrieve schedules.
- Read assigned and available devices.
- Add and remove individual devices.
- Add and remove all devices with optional filters.
- Replace the device set.
- Store and resolve device criteria.
- Delete schedules.
- Capture errors for expected negative mutations.

### Data Transfer Objects

The test consumes `Machine`, `Script`, `ScriptSchedule`, `ScheduleDevices`, `ScheduleDeviceEdge`, `ScheduleDeviceCriteriaInput`, and `GraphqlError`. These types represent the device, script, schedule, picker, criteria, and error contracts used by the API clients.

### Generators

`DeviceGenerator` supplies device filters. `ScriptGenerator` creates scripts for a requested operating system. `ScriptScheduleGenerator` creates future date-time schedules and determines the opposite platform for the negative test.

### Test Utilities

`RunId` makes the schedule and script name unique for the test run. `BaseTest` supplies shared test behavior such as pipeline scoping and tenant suffix information. AssertJ provides fluent state assertions, while JUnit assumptions handle missing-environment prerequisites.

## Ordering and Isolation

The class uses `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` because later cases intentionally reuse the fixture from the first case. This gives the suite a compact lifecycle but also means an early failure can cause later tests to be skipped by `requireSchedule()`.

The resource names include a generated run identifier in the form `E2E-<run-id> targeting`. The future schedule slot avoids execution side effects, and `@AfterAll` attempts best-effort cleanup even when an earlier assertion or API call fails.

Cleanup is defensive:

- It first removes all devices from each created schedule.
- It then deletes the schedule.
- Finally, it deletes each created script.
- Failures are logged with `warn` and do not prevent cleanup of the remaining resources.

## Execution and Tagging

The class carries the following tags and display metadata:

- `saas` identifies the SaaS integration suite.
- `needs-device` identifies the enrolled-machine prerequisite.
- `feature` marks the five positive behaviors.
- `negative` marks the platform-mismatch rejection.
- The display name is `Script schedule devices`.

The source comment notes that development suites without an enrolled agent will abort these cases through `requireDevice()`, while pipeline phases run after a device is enrolled. The effective test selection therefore depends on the environment and tag configuration.

## Coverage Boundaries

This module verifies API-visible targeting behavior, not script execution itself. In particular, it does not assert:

- That a scheduled script is eventually dispatched.
- The contents or result of script execution.
- Device enrollment behavior.
- Persistence internals or database indexes.
- Authorization rules beyond what is exercised by the API client context.

Execution history and broader schedule lifecycle behavior belong to the neighboring test areas in the OpenFrame Test Service Core module. This module should remain focused on selection, assignment, resolution, and platform validation.

## Failure Diagnosis

Use the failing assertion to identify the affected contract:

- **No device to target** — the tenant lacks an enrolled device matching the discovery filters, or the test is running before enrollment.
- **Picker does not offer the device** — device status, platform compatibility, or picker filtering may be incorrect.
- **Count differs from expected** — assignment persistence or replacement semantics may be incorrect.
- **Assigned collection is inconsistent with the count** — schedule projection or device-resolution behavior may be stale or incorrect.
- **Criteria resolves no devices** — criteria persistence or live resolution may not match the selected device.
- **Platform mismatch is accepted** — schedule validation is allowing an incompatible device.
- **Platform mismatch device appears in the picker** — available-device filtering is not enforcing schedule platforms.
- **Cleanup warning** — the test may have left a schedule or script in the tenant; the warning includes the affected resource identifier.

## Summary

Schedule Device Targeting Tests provides end-to-end coverage for script-schedule device selection. It starts with an enrolled device, creates a platform-compatible future schedule, verifies individual and bulk assignment semantics, switches to criteria-based selection, and confirms that incompatible devices are both hidden and rejected. Its ordered lifecycle and defensive cleanup make the suite suitable for pipeline execution while preserving clear failure signals for targeting regressions.
