# Remote Access Policy Test

## Overview

The Remote Access Policy Test module is an ordered JUnit 5 integration-test suite for remote-access policy inheritance, overrides, validation, and pipeline lifecycle management. It runs from the `openframe-test-service-core` artifact supplied by OpenFrame OSS Library and is executed by this repository's OpenFrame test service.

The suite verifies two related concerns:

- Remote-access policy resolution from tenant, organization, and device scopes.
- Pipeline-safe setup and teardown so remote sessions can open silently during tests that require unattended access.

The implementation is defined in [`RemoteAccessPolicyTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessPolicyTest.java). The upstream artifact is consumed at version `7.0.11`.

## Module Responsibilities

Remote Access Policy Test owns the following behavior:

1. Captures the tenant's current remote-access mode.
2. Creates a throwaway organization and verifies tenant inheritance.
3. Sets, reads, and clears an organization-level override.
4. Exercises unknown-organization error handling.
5. Archives the throwaway organization.
6. Locates the enrolled Windows device used for device-scope checks.
7. Verifies device inheritance and device-level override precedence.
8. Exercises unknown-device error handling.
9. Temporarily changes the tenant mode to `SILENT_ACCESS` for unattended remote-session tests.
10. Restores the tenant mode and removes residual test data after the suite.

The suite deliberately owns tenant-scope policy changes and temporary organization and device state. It does not clear pre-existing device or organization overrides that it did not create.

## Architectural Context

The test is part of the remote-access tests within the OpenFrame test service. Its direct collaborators are API clients, test data generators, DTOs, pipeline context, and the inherited `BaseTest` fixture.

```mermaid
flowchart LR
    Runner["JUnit 5 Test Runner"] --> Test["Remote Access Policy Test"]
    Test --> Base["Base Test"]
    Test --> PolicyApi["Remote Access Policy API"]
    Test --> OrganizationApi["Organization API"]
    Test --> DeviceApi["Device API"]
    Test --> Generators["Organization and Device Generators"]
    Test --> Context["Pipeline Context"]
    PolicyApi --> GraphQL["Remote-Access GraphQL Operations"]
    OrganizationApi --> GraphQL
    DeviceApi --> GraphQL
```

The source file belongs to the upstream `openframe-test-service-core` library rather than this repository. This repository supplies the runtime service and consumes the library's test implementation as part of the OpenFrame OSS Tenant ecosystem.

## Policy Resolution Model

The assertions establish a precedence chain from the most specific scope to the fallback default:

```mermaid
flowchart TD
    Device["Device Override"] --> DeviceDecision{{"Override Present?"}}
    DeviceDecision -->|"Yes"| DeviceEffective["Effective Device Policy"]
    DeviceDecision -->|"No"| Organization["Organization Override"]
    Organization --> OrganizationDecision{{"Override Present?"}}
    OrganizationDecision -->|"Yes"| OrganizationEffective["Effective Organization Policy"]
    OrganizationDecision -->|"No"| Tenant["Tenant Mode"]
    Tenant --> TenantDecision{{"Mode Present?"}}
    TenantDecision -->|"Yes"| TenantEffective["Effective Tenant Policy"]
    TenantDecision -->|"No"| Default["Code Default"]
    Default --> DefaultEffective["Effective Default Policy"]
```

The test documents the following observable rules:

- A newly created organization has no stored organization override, so `mode` is null.
- The organization's `effectiveMode` resolves to the tenant mode.
- An organization override changes both the stored mode and the effective mode.
- Clearing the organization override returns the organization to tenant inheritance.
- A device without a device override resolves through its organization and tenant.
- A device override wins at `DEVICE` scope, even when it stores the same mode as the inherited result.
- Clearing the device override restores the mode and scope previously observed.
- The suite recognizes `ORGANIZATION`, `TENANT`, and `DEFAULTS` as possible inherited scopes.

## Test State and Fixtures

The class uses static state because ordered tests share the organization and device created or discovered by earlier cases.

| State | Purpose |
| --- | --- |
| `tenantMode` | Original tenant mode used for inheritance assertions and restoration. |
| `organization` | Throwaway organization created by the first ordered test. |
| `organizationArchived` | Prevents duplicate archive operations during cleanup. |
| `organizationOverrideMaySet` | Indicates that cleanup may need to clear an organization override. |
| `box` | Enrolled Windows machine selected for device-scope cases. |
| `inherited` | Device policy captured before applying a device override. |
| `deviceOverrideMaySet` | Indicates that cleanup may need to clear a device override. |
| `RUN_ID` | Unique suffix used in the temporary organization name. |

The device fixture is selected by the hostname `vm115982`, preferring an online device when multiple matching records exist. If that device is not enrolled, or already has a device override, the device-specific cases are skipped with JUnit assumptions rather than changing unrelated state.

## Ordered Feature Tests

### Organization Inheritance

`testOrganizationInheritsTenantMode` runs first at order 1. It reads the tenant mode, creates an organization with a unique name, and verifies that:

- The organization has a non-blank identifier.
- The returned policy belongs to that organization.
- `mode`, `updatedBy`, and `updatedAt` are null because no organization override exists.
- `effectiveMode` equals the captured tenant mode.

This establishes the baseline for subsequent organization cases.

### Organization Override

`testOverrideOrganizationMode` runs at order 2. It chooses the mode opposite to the current tenant mode so that the override is visible in the assertions. The test then verifies the mutation response and a subsequent query.

A successful override must:

- Return no `UserError` values.
- Return the target organization.
- Store the selected organization mode.
- Resolve the effective mode to the override.
- Populate `updatedBy` and `updatedAt`.
- Leave the tenant mode unchanged.

### Clearing the Organization Override

`testClearOrganizationOverride` runs at order 3 and sends a null organization mode. It verifies that the stored mode and author are cleared while the effective mode returns to the tenant mode. A follow-up query confirms persistence of the inherited state.

### Unknown Organization Validation

`testUnknownOrganizationIsRefused` runs at order 4 with a random UUID. It covers both mutation and query behavior:

- The mutation returns a `UserError` with code `ORGANIZATION_NOT_FOUND` and no policy.
- The query returns HTTP 200 with a GraphQL error whose extension code is `ORGANIZATION_NOT_FOUND`.
- The query data is null.

The test also accounts for the additional `NullValueInNonNullableField` error emitted by `graphql-java` when a refused query has a non-null field.

### Organization Archival

`testArchiveOrganization` runs at order 5 and archives the throwaway organization. The `organizationArchived` flag records that the normal lifecycle completed, allowing cleanup to avoid archiving it again.

### Device Inheritance

`testDeviceInheritsPolicy` runs at order 6 and is tagged `needs-device`. It finds the configured Windows device, captures its remote-access policy, and skips if the device is unavailable or already has a device override.

For an inheriting device, the test verifies that:

- The device has no stored mode.
- Its effective scope is one of `ORGANIZATION`, `TENANT`, or `DEFAULTS`.
- Its effective mode matches the effective organization mode.
- The effective scope is exactly `ORGANIZATION` when the organization has a stored override.
- No device-level author is present.

### Device Override

`testOverrideDeviceMode` runs at order 7. It writes the device's current effective mode as a device override, preserving session behavior while changing the policy scope. The returned machine and a follow-up policy query must show:

- The same machine identifier.
- The selected mode stored at device scope.
- `effectiveScope` equal to `DEVICE`.
- Non-blank audit fields for the override.

### Clearing the Device Override

`testClearDeviceOverride` runs at order 8. It clears the device mode and verifies that the device returns to the exact mode and scope captured before the override. Both the mutation response and a follow-up query are checked.

### Unknown Device Validation

`testUnknownDeviceIsRefused` runs at order 9 with a random UUID. It expects an HTTP 200 GraphQL response containing an error extension code of `DEVICE_NOT_FOUND` and null data. As with the organization query, the test tolerates the additional non-null-field error generated by `graphql-java`.

## Pipeline Setup And Teardown

The suite contains two unnumbered lifecycle tests for pipeline coordination.

```mermaid
sequenceDiagram
    participant Pipeline as Pipeline Runner
    participant Test as Remote Access Policy Test
    participant Policy as Remote Access Policy API
    participant Context as Pipeline Context
    Pipeline->>Test: Run setup case
    Test->>Policy: Set tenant mode to SILENT_ACCESS
    Policy-->>Test: Return previous mode
    Test->>Context: Store previous mode
    Test-->>Pipeline: Confirm silent access
    Pipeline->>Pipeline: Run unattended remote-session tests
    Pipeline->>Test: Run teardown case
    Test->>Context: Read previous mode
    Test->>Policy: Restore previous mode
    Policy-->>Test: Confirm restored mode
    Test-->>Pipeline: Finish with tenant state preserved
```

`allowSilentRemoteAccess` changes the tenant mode to `SILENT_ACCESS`, stores the previous value in `PipelineContext`, and asserts that the new mode is active. This avoids the end-user approval gate that would otherwise block unattended remote-session tests.

`restoreRemoteAccessMode` reads the saved value and restores it unless there is nothing to restore or the previous value was already `SILENT_ACCESS`. It then verifies that the tenant has returned to the state found at the beginning of the run.

The lifecycle design changes the tenant mode once per pipeline run instead of once per test class and keeps the original tenant state available across setup and teardown.

## Cleanup And Failure Recovery

The `@AfterAll` cleanup method uses raw API calls because raw calls do not throw and can therefore attempt recovery after an earlier assertion or API failure.

Cleanup behavior is conditional:

1. If `deviceOverrideMaySet` is true, clear the device override.
2. If an organization exists and `organizationOverrideMaySet` is true, clear the organization override.
3. If an organization exists and was not archived, archive it.

The flags are set before mutations and reset only after successful clearing. This means a failed mutation leaves enough information for cleanup to make a best-effort recovery attempt. The cleanup method does not restore the tenant mode; that responsibility belongs to the explicit pipeline teardown case using `PipelineContext`.

## API And Data Contracts Used

The test coordinates these upstream test-service types:

- `RemoteAccessPolicyApi` for tenant, organization, and device policy reads and writes, including raw GraphQL calls.
- `OrganizationApi` for creating and archiving the throwaway organization.
- `DeviceApi` for locating enrolled devices.
- `OrganizationGenerator` and `DeviceGenerator` for test input and device filtering.
- `OrganizationRemoteAccessPolicy` for organization stored and effective policy values.
- `OrganizationRemoteAccessPolicyPayload` for mutation results and user errors.
- `DeviceRemoteAccess` for device stored and effective policy values.
- `Machine` for the device returned by device mutations and queries.
- `UserError` for domain-level mutation errors.
- `GraphqlError` for transport-level GraphQL errors.
- `PipelineContext` for passing the previous tenant mode between pipeline phases.

The test uses AssertJ for state assertions, JUnit assumptions for environment-dependent skips, and SLF4J logging for policy and cleanup diagnostics.

## Tags And Execution Selection

The class is tagged `oss` and `remote-access-policy`. Most feature cases also carry `saas` and `feature`. The device cases add `needs-device`, and the invalid-input cases add `negative`.

The two lifecycle cases use dedicated tags:

- `remote-access-setup`
- `remote-access-teardown`

These tags allow pipeline orchestration to place silent-access setup before tests that need it and restoration after those tests. The ordered organization and device cases use `@Order`, while the lifecycle cases rely on the pipeline's phase selection.

## Operational Invariants

A successful run should leave these conditions true:

- The tenant mode equals the mode found before pipeline setup.
- The throwaway organization is archived.
- No organization override created by this suite remains.
- No device override created by this suite remains.
- Pre-existing overrides that belong to another test or environment are not modified.
- Unknown organization and device identifiers are rejected with their documented error codes.

Because the suite depends on a known enrolled Windows device, device cases can be skipped in environments without `vm115982`. A skip is intentional protection against mutating an unrelated device, not evidence that device policy behavior is invalid.

## Failure Diagnosis

When diagnosing a failure, inspect the phase and state involved:

- Failure at order 1: organization creation or tenant inheritance is unavailable.
- Failure at orders 2–4: organization policy mutation, clearing, or GraphQL validation is inconsistent.
- Failure at order 5: organization lifecycle cleanup may require the `@AfterAll` fallback.
- Skipped orders 6–8: the expected Windows device is absent or already has an override.
- Failure at orders 6–9: device policy resolution or device validation is inconsistent.
- Setup failure: tenant mode may not have changed to `SILENT_ACCESS`; unattended session tests can block.
- Teardown failure: compare `PipelineContext` with the tenant's current mode and verify that the saved value was not lost between pipeline phases.

The source implementation and its exact assertions are maintained in [OpenFrame OSS Library's `RemoteAccessPolicyTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessPolicyTest.java).
