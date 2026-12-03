# Remote Access Policy Tests

## Overview

The Remote Access Policy Tests module is an end-to-end test fixture for remote-access policy inheritance, overrides, validation errors, and pipeline lifecycle setup. It is implemented by `RemoteAccessPolicyTest` in the OpenFrame OSS Library's `openframe-test-service-core` artifact and executed by this repository's `openframe-test` service.

The suite verifies two related responsibilities:

- Remote-access policy resolution from tenant, organization, and device scopes.
- Pipeline-scoped preparation that temporarily changes the tenant mode so remote-session tests can open without waiting for an end-user approval action.

The implementation is maintained in the [RemoteAccessPolicyTest source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessPolicyTest.java).

## Module Location And Runtime Context

| Item | Value |
| --- | --- |
| Source class | `com.openframe.test.tests.RemoteAccessPolicyTest` |
| Consumed artifact | `com.openframe.oss:openframe-test-service-core` |
| Artifact version | `7.0.11` |
| Executing service | `openframe-test` |
| Test framework | JUnit 5 |
| Primary tags | `oss`, `remote-access-policy` |
| Feature tags | `saas`, `feature`, `needs-device` |
| Lifecycle tags | `remote-access-setup`, `remote-access-teardown` |
| Negative-test tag | `negative` |
| Test ordering | `MethodOrderer.OrderAnnotation` for ordered policy scenarios |

The class extends `BaseTest` and uses the shared test APIs and DTOs supplied by the test service core. It is not a production policy implementation; it is an integration-level contract suite and pipeline fixture.

## Responsibilities

### Policy Resolution Coverage

The suite confirms that an effective remote-access mode is resolved from the most specific available scope:

1. Device override.
2. Organization override.
3. Tenant mode.
4. Code default, represented by the test's `DEFAULTS` scope when no persisted policy exists.

An override is distinguished from the effective value. For example, a policy can have a `null` `mode` while still exposing a non-null `effectiveMode` inherited from a broader scope.

### Mutation And Query Coverage

The tests exercise both successful and refused operations through `RemoteAccessPolicyApi`:

- Read the tenant mode.
- Read an organization's resolved policy.
- Set and clear an organization mode.
- Read a device's resolved remote-access policy.
- Set and clear a device mode.
- Use raw responses where GraphQL error shape and HTTP behavior must be inspected.

### Pipeline Lifecycle Management

The setup test changes the tenant mode to `SILENT_ACCESS` and stores the previous value in `PipelineContext`. The teardown test restores that value unless it was already silent or was unavailable. This makes the fixture safe for a long-lived tenant while allowing remote-session tests to proceed without an interactive approval gate.

## Architecture And Collaborators

```mermaid
flowchart LR
    Pipeline["Test Pipeline"] --> TestClass["RemoteAccessPolicyTest"]
    TestClass --> PolicyApi["RemoteAccessPolicyApi"]
    TestClass --> OrganizationApi["OrganizationApi"]
    TestClass --> DeviceApi["DeviceApi"]
    TestClass --> Context["PipelineContext"]
    TestClass --> Generators["OrganizationGenerator and DeviceGenerator"]
    PolicyApi --> GraphQL["Remote-access GraphQL API"]
    OrganizationApi --> GraphQL
    DeviceApi --> GraphQL
    GraphQL --> PolicyStore["Tenant, organization, and device policy state"]
    TestClass --> Assertions["AssertJ and JUnit assumptions"]
```

### Collaborator Roles

| Collaborator | Role in the module |
| --- | --- |
| `RemoteAccessPolicyApi` | Reads and mutates tenant, organization, and device remote-access policy state; also exposes raw responses for GraphQL error assertions. |
| `OrganizationApi` | Creates and archives the throwaway organization used by organization-scope tests. |
| `DeviceApi` | Finds the enrolled Windows machine used by device-scope tests. |
| `OrganizationGenerator` | Builds the organization creation request. |
| `DeviceGenerator` | Supplies the Windows-device filter. |
| `PipelineContext` | Carries the tenant mode from setup to teardown. |
| `RunId` | Makes the temporary organization name unique for each pipeline run. |
| AssertJ | Verifies values, nullability, error codes, and response behavior. |
| JUnit assumptions | Skips dependent cases when setup failed or the expected device is not enrolled. |

## Policy Resolution Model

```mermaid
flowchart TD
    DeviceOverride["Device override exists?"] -->|"Yes"| DeviceScope["Use DEVICE mode"]
    DeviceOverride -->|"No"| OrganizationOverride["Organization override exists?"]
    OrganizationOverride -->|"Yes"| OrganizationScope["Use ORGANIZATION mode"]
    OrganizationOverride -->|"No"| TenantMode["Use TENANT mode"]
    TenantMode -->|"No persisted tenant policy"| DefaultMode["Use DEFAULTS or code default"]
    TenantMode -->|"Persisted tenant policy"| TenantScope["Use tenant mode"]
```

The device test explicitly compares the device's effective result with its organization's effective result. It also checks that `effectiveScope` is `ORGANIZATION` exactly when the organization has an override. This guards against confusing the organization policy's effective value with the scope at which that value was explicitly configured.

## Ordered Scenario Flow

The ordered portion of the class uses `@Order` values one through nine. Later cases rely on state established by earlier cases, while assumptions and cleanup prevent a failed prerequisite from producing misleading failures.

```mermaid
sequenceDiagram
    participant Suite as RemoteAccessPolicyTest
    participant Org as OrganizationApi
    participant Policy as RemoteAccessPolicyApi
    participant Device as DeviceApi
    participant GraphQL as Remote-access API

    Suite->>Policy: Read tenant mode
    Suite->>Org: Create throwaway organization
    Org-->>Suite: Organization identifier
    Suite->>Policy: Query organization policy
    Policy->>GraphQL: Read inherited policy
    GraphQL-->>Policy: No override, effective tenant mode
    Policy-->>Suite: Organization policy
    Suite->>Policy: Set organization override
    Policy-->>Suite: Stored override with audit fields
    Suite->>Policy: Clear organization override
    Policy-->>Suite: Inherited tenant mode restored
    Suite->>Policy: Mutate unknown organization
    Policy-->>Suite: ORGANIZATION_NOT_FOUND
    Suite->>Org: Archive throwaway organization
    Suite->>Device: Find enrolled Windows device
    Device-->>Suite: Candidate machine or no device
    Suite->>Policy: Read device policy
    Policy-->>Suite: Inherited organization or tenant result
    Suite->>Policy: Set device override
    Policy-->>Suite: DEVICE scope result
    Suite->>Policy: Clear device override
    Policy-->>Suite: Previous inherited scope restored
    Suite->>Policy: Mutate unknown device
    Policy-->>Suite: DEVICE_NOT_FOUND
```

### Organization Scenarios

#### Inherited Tenant Mode

`testOrganizationInheritsTenantMode` records the current tenant mode, creates a uniquely named organization, and queries its policy. The expected contract is:

- The returned organization identifier matches the created organization.
- `mode` is `null`, meaning the organization has no explicit override.
- `effectiveMode` equals the mode recorded at tenant scope.
- `updatedBy` and `updatedAt` are `null` because no organization override exists.

#### Organization Override

`testOverrideOrganizationMode` chooses the mode opposite to the current tenant mode, then sets it on the throwaway organization. The response and a subsequent query must both show:

- No `userErrors`.
- The selected value in `mode`.
- The selected value in `effectiveMode`.
- Non-blank `updatedBy` and `updatedAt` audit fields.
- An unchanged tenant mode.

Choosing the opposite mode makes it possible to prove that the effective value came from the organization override rather than coincidentally matching the tenant.

#### Clearing The Organization Override

`testClearOrganizationOverride` sets the organization mode to `null`. It verifies that the explicit mode and author disappear while `effectiveMode` returns to the original tenant mode. The query path is checked separately from the mutation payload.

#### Unknown Organization

`testUnknownOrganizationIsRefused` uses a random UUID. The mutation must return a `UserError` with code `ORGANIZATION_NOT_FOUND` and no policy. The raw query must retain HTTP status `200` while exposing `ORGANIZATION_NOT_FOUND` in GraphQL error extensions and no data payload.

The test also documents an implementation detail of GraphQL Java: because the refused field is non-null, a `NullValueInNonNullableField` error can accompany the domain-specific refusal.

#### Organization Cleanup

`testArchiveOrganization` archives the temporary organization after organization-policy assertions complete. The `organizationArchived` flag allows the final cleanup hook to distinguish a completed archive from a partial run.

### Device Scenarios

#### Finding A Safe Device

`testDeviceInheritsPolicy` searches for the Windows machine with hostname `vm115982`. If the machine is not enrolled in the tenant, JUnit skips the device cases. If the machine already has a device override, the suite also skips it because the test must not overwrite policy owned by another fixture or operator.

When the device is eligible, the test records its inherited policy and compares it with the device's organization policy. Valid scopes are `ORGANIZATION`, `TENANT`, and `DEFAULTS`.

#### Device Override

`testOverrideDeviceMode` sets the device mode to its already effective mode. This deliberately preserves remote-session behavior while proving that the device scope wins. The returned machine and a follow-up query must show:

- The target machine identifier.
- The explicit value in `remoteAccess.mode`.
- The same value in `effectiveMode`.
- `DEVICE` as `effectiveScope`.
- Non-blank audit metadata.

#### Clearing The Device Override

`testClearDeviceOverride` sets the device mode to `null`. The device must return to the exact mode and scope recorded before the override was introduced. Both the mutation result and a follow-up read are checked.

#### Unknown Device

`testUnknownDeviceIsRefused` sends a random device identifier through the raw mutation API. The response must have HTTP status `200`, contain `DEVICE_NOT_FOUND` in GraphQL `extensions.code`, and contain no device data. As with the organization query, GraphQL Java may add a non-null-field error beside the domain-specific error.

## Pipeline Setup And Teardown

```mermaid
stateDiagram-v2
    [*] --> ExistingMode
    ExistingMode --> SilentMode: allowSilentRemoteAccess
    SilentMode --> RemoteSessionTests: Remote sessions run without approval gate
    RemoteSessionTests --> RestoreDecision: restoreRemoteAccessMode
    RestoreDecision --> ExistingMode: Previous mode is non-null and not SILENT_ACCESS
    RestoreDecision --> [*]: Nothing to restore
    ExistingMode --> [*]: Setup is skipped or never invoked
```

### Setup

`allowSilentRemoteAccess` is tagged `remote-access-setup` and performs these steps:

1. Set the tenant mode to `SILENT_ACCESS`.
2. Capture the returned previous mode.
3. Store that mode in `PipelineContext`.
4. Assert that the tenant now resolves to `SILENT_ACCESS`.

The setup is pipeline-scoped rather than class-scoped. This avoids changing the tenant once for every test class and addresses the remote-session service behavior described by the source class: both `APPROVAL_REQUIRED` and `NOTIFY_ONLY` wait for end-user acceptance.

### Teardown

`restoreRemoteAccessMode` is tagged `remote-access-teardown`. It reads the previous mode from `PipelineContext`. If the value is `null` or already `SILENT_ACCESS`, it logs that there is nothing to restore. Otherwise, it sets the original mode and verifies the tenant has returned to that value.

This preserves the state of a long-lived tenant while still making newly registered pipeline tenants usable by subsequent remote-session tests.

## Failure Recovery And Cleanup

The `@AfterAll` method uses raw API methods because cleanup must continue even when a normal API wrapper would throw. It performs three guarded operations:

1. If a device override may have been set, clear it by machine identifier.
2. If an organization override may have been set, clear it by organization identifier.
3. If the organization was created but not archived, archive it.

The boolean markers are intentionally conservative:

- `organizationOverrideMaySet` becomes `true` before the organization mutation and resets only after a successful clear.
- `deviceOverrideMaySet` follows the same pattern for the device.
- `organizationArchived` becomes `true` after the archive call.

This means a failure between mutation and assertion leaves enough information for cleanup to remove the potentially persisted override.

## State And Invariants

| State | Meaning | Protection |
| --- | --- | --- |
| `tenantMode` | Original tenant mode captured by the first organization test | Used as the baseline for inheritance and override assertions |
| `organization` | Temporary organization created for this run | Required by dependent organization tests |
| `organizationArchived` | Whether the temporary organization was archived | Prevents duplicate or missed archival cleanup |
| `organizationOverrideMaySet` | An organization override may remain persisted | Triggers raw cleanup after partial failure |
| `box` | Enrolled Windows machine selected for device cases | Set only when the expected machine is available |
| `inherited` | Device policy before a device override | Baseline for restoration assertions |
| `deviceOverrideMaySet` | A device override may remain persisted | Triggers raw cleanup after partial failure |
| `RUN_ID` | Unique run suffix for the organization name | Avoids collisions among concurrent or repeated runs |

Important ownership boundaries are explicit in the source: this suite owns tenant setup and the temporary organization, but it does not clear a pre-existing device or organization override that it did not create.

## Test Data And Environment Assumptions

- The test environment exposes the remote-access policy API through the test service.
- The tenant can be changed by the test identity.
- A Windows device named `vm115982` may be enrolled. Device tests are skipped when it is absent.
- The selected device must not already have a device-level override.
- The organization created by the suite is disposable and can be archived.
- Remote-session tests that follow setup can use `SILENT_ACCESS` without requiring a person at the test machine.

The fixed hostname is an environment-specific test fixture, not a general device-discovery strategy. A different environment should either provide that enrolled machine or expect the device scenarios to be skipped.

## Assertions And Error Semantics

The module distinguishes three response layers:

- **Successful domain payloads:** AssertJ checks policy values, effective values, scope, and audit metadata.
- **GraphQL user errors:** Organization mutation errors are read from `userErrors` and checked for `ORGANIZATION_NOT_FOUND`.
- **Raw GraphQL errors:** Unknown-device mutation and unknown-organization query inspect the HTTP response, `errors`, `extensions.code`, and `data` directly.

A successful GraphQL transport response is therefore not treated as a successful business operation. The tests intentionally require HTTP `200` together with the correct domain error code and absent data for refused operations.

## Execution Guidance

Run the ordered feature tests with the `remote-access-policy` tag when validating policy behavior. Run the setup and teardown tests in the pipeline lifecycle where remote-session tests need a non-interactive tenant mode. Because the class uses shared static state and ordered tests, the ordered policy cases should not be parallelized within a single class instance or against the same tenant and device.

When diagnosing a failure, inspect the first failed ordered case before later assumptions. Methods such as `requireOrganization`, `requireOrganizationOverride`, `requireInheritingBox`, and `requireDeviceOverride` intentionally skip dependent tests and point to the prerequisite that did not establish its state.

## Scope And Limitations

This module verifies policy resolution and API contracts; it does not test the complete remote-session transport, approval UI, or device-side session agent. Those behaviors belong to the remote-session test coverage and the runtime services that consume the resolved policy. This suite only prepares the tenant so those consumers can execute without an approval gate.

It also does not clear independently owned organization or device overrides. Such overrides change resolution precedence and must be removed by the fixture or operator that created them.
