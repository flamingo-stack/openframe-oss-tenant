# Remote Access Policy Tests

## Purpose

The Remote Access Policy Tests module is the policy and pipeline-fixture portion of Remote Access Tests. It is implemented by `RemoteAccessPolicyTest` from `com.openframe.oss:openframe-test-service-core:7.0.11`, executed by the tenant's `openframe-test` service.

Source: [RemoteAccessPolicyTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/RemoteAccessPolicyTest.java)

## Responsibilities

The suite verifies:

- Inheritance from tenant to a new organization and from organization to device.
- Organization and device overrides, including clearing and restoration.
- Effective mode, effective scope, author, and timestamp semantics.
- `ORGANIZATION_NOT_FOUND` and `DEVICE_NOT_FOUND` GraphQL failures.
- Pipeline setup that changes the tenant to `SILENT_ACCESS` and teardown that restores the prior mode.

## Policy Resolution

```mermaid
flowchart TD
    Device["Device Policy"] --> DeviceCheck{{"Device Override?"}}
    DeviceCheck -->|"Yes"| DeviceEffective["DEVICE Effective Mode"]
    DeviceCheck -->|"No"| Organization["Organization Policy"]
    Organization --> OrganizationCheck{{"Organization Override?"}}
    OrganizationCheck -->|"Yes"| OrganizationEffective["ORGANIZATION Effective Mode"]
    OrganizationCheck -->|"No"| Tenant["Tenant Mode"]
    Tenant --> Default["DEFAULTS or Code Default"]
```

An explicit `mode` is different from `effectiveMode`: a null explicit mode can inherit a non-null effective mode. The test accepts `ORGANIZATION`, `TENANT`, and `DEFAULTS` as inherited device scopes.

## Ordered Scenarios

1. Read the tenant mode and create a run-specific throwaway organization.
2. Assert the new organization has no override and inherits the tenant mode.
3. Set an opposite organization mode and verify audit metadata and effective resolution.
4. Clear the organization mode and verify inheritance returns.
5. Verify an unknown organization is refused while GraphQL may still return HTTP `200`.
6. Archive the throwaway organization.
7. Find the online Windows device `vm115982` and record its inherited policy.
8. Set a device override at the same effective mode and verify `DEVICE` scope.
9. Clear the device override and verify the previous scope and mode return.
10. Verify an unknown device returns `DEVICE_NOT_FOUND`.

Device cases use JUnit assumptions when the fixture is absent or already has an override owned by another test or operator.

## Pipeline Setup And Teardown

The `remote-access-setup` case calls `setTenantMode(SILENT_ACCESS)`, saves the returned previous mode in `PipelineContext`, and confirms the new mode. This prevents a remote session from waiting for a person at the device. The `remote-access-teardown` case restores the saved value unless it is absent or already `SILENT_ACCESS`.

```mermaid
sequenceDiagram
    participant Pipeline
    participant Policy as Remote Access Policy API
    participant Context as Pipeline Context
    Pipeline->>Policy: Set tenant mode to SILENT_ACCESS
    Policy-->>Pipeline: Return previous mode
    Pipeline->>Context: Store previous mode
    Pipeline->>Policy: Confirm SILENT_ACCESS
    Pipeline->>Context: Read previous mode during teardown
    Context-->>Pipeline: Previous mode
    Pipeline->>Policy: Restore previous mode when required
```

## Cleanup And Ownership

The `@AfterAll` hook uses raw API calls so partial failures can still be repaired. It clears a device override only when this suite may have set it, clears the organization override under the same condition, and archives the temporary organization if needed. It deliberately does not overwrite a pre-existing device override.

The run-specific organization name is built from `RunId`. The fixed hostname is an environment fixture, not a general discovery mechanism.

## Error Semantics

Successful mutations are checked through `userErrors`. Raw GraphQL responses are used for refusal cases so the suite can assert both transport and domain behavior: HTTP `200`, the expected `extensions.code`, and null data for non-null field failures.
