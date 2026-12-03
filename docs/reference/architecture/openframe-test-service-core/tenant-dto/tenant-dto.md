# Tenant Dto

## Overview

The Tenant Dto module defines the tenant classification values used by the OpenFrame test-service data layer. It provides two Java enums from the OpenFrame OSS Library's `openframe-test-service-core` artifact:

- `TenantPlan` describes a tenant's subscription or plan tier.
- `TenantStatus` describes whether a tenant is currently active.

The module is intentionally small and contains no persistence, transport, validation, or business-service logic. Its enums act as stable, type-safe vocabulary for test data, request fixtures, assertions, and other tenant-focused test flows.

## Source And Ownership

The module's source files are maintained in the OpenFrame OSS Library and consumed by this repository through the `openframe-test-service-core` artifact. The dependency is pinned to version `7.0.11` in the repository ecosystem metadata.

| Type | Source | Package |
| --- | --- | --- |
| `TenantPlan` | [TenantPlan.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/tenant/TenantPlan.java) | `com.openframe.test.data.dto.tenant` |
| `TenantStatus` | [TenantStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/tenant/TenantStatus.java) | `com.openframe.test.data.dto.tenant` |

## Architecture Overview

Tenant Dto sits at the boundary between tenant-oriented test scenarios and the values used to represent tenant state and commercial tier. The enums are supplied by the shared test-service library rather than implemented in the tenant application itself.

```mermaid
flowchart LR
    TestScenarios["Tenant Test Scenarios"] --> TenantDto["Tenant Dto"]
    TenantDto --> TenantPlan["TenantPlan"]
    TenantDto --> TenantStatus["TenantStatus"]
    TenantPlan --> Assertions["Test Data and Assertions"]
    TenantStatus --> Assertions
    Library["OpenFrame OSS Library"] --> TenantDto
```

## Components

### TenantPlan

`TenantPlan` is an enum representing subscription or plan tiers for tenants. It defines the following values:

| Value | Meaning |
| --- | --- |
| `FREE` | A tenant using the free tier. |
| `BASIC` | A tenant using the basic tier. |
| `PREMIUM` | A tenant using the premium tier. |
| `ENTERPRISE` | A tenant using the enterprise tier. |

The enum does not encode pricing, entitlements, limits, or ordering semantics. Consumers should treat the values as categorical labels unless a higher-level test or service explicitly defines additional behavior.

### TenantStatus

`TenantStatus` is an enum representing the lifecycle state of a tenant. It defines the following values:

| Value | Meaning |
| --- | --- |
| `ACTIVE` | The tenant is enabled or available for use. |
| `INACTIVE` | The tenant is disabled, unavailable, or otherwise not active. |

The enum does not define transitions or persistence behavior. Any activation, deactivation, or validation workflow belongs to the consuming test or service layer.

## Data Flow

The values are selected by a test scenario or fixture, carried as typed Java enum values, and then used by the relevant test data or assertion logic. Serialization details are not defined by these two enum declarations and therefore depend on the consuming framework or DTO.

```mermaid
flowchart TD
    Start["Tenant Test Begins"] --> SelectPlan["Select TenantPlan"]
    Start --> SelectStatus["Select TenantStatus"]
    SelectPlan --> BuildData["Build Tenant Test Data"]
    SelectStatus --> BuildData
    BuildData --> Execute["Execute Tenant Flow"]
    Execute --> Assert["Assert Tenant Behavior"]
    Assert --> End["End"]
```

## Integration Boundaries

The module has the following boundaries:

- **Upstream library:** `openframe-test-service-core` supplies both enums.
- **Test-service consumers:** tenant-related tests and fixtures can use the enums to avoid untyped strings for plan and status values.
- **Application behavior:** the enums do not themselves call APIs, access databases, publish messages, or manage tenant lifecycle transitions.

Because the enums are defined in a shared library, changes to their names or members must be coordinated with the library version consumed by the test service. Adding a value is generally a compatibility-sensitive change for exhaustive switches, parameterized tests, and serialized representations.

## Usage Considerations

- Prefer `TenantPlan` over string literals when expressing a plan tier in Java test code.
- Prefer `TenantStatus` over string literals when expressing tenant lifecycle state.
- Do not infer plan ordering from enum declaration order unless a consumer explicitly documents that contract.
- Do not infer lifecycle transitions from `ACTIVE` and `INACTIVE`; the enum only represents possible states.
- When validating serialized payloads, confirm the serializer's representation of Java enums before asserting on wire values.
- Keep tests resilient to the addition of future enum values where exhaustive branching is not required.

## Dependency Context

OpenFrame OSS Tenant consumes the OpenFrame OSS Library at version `7.0.11`, including the `openframe-test-service-core` artifact that contains this module. The test service is one of the repository's published Maven services, while Tenant Dto itself is not a separately published artifact.

```mermaid
flowchart LR
    TenantService["OpenFrame OSS Tenant Test Service"] -->|"uses 7.0.11"| TestCore["openframe-test-service-core"]
    TestCore --> TenantPlanNode["TenantPlan"]
    TestCore --> TenantStatusNode["TenantStatus"]
```

## Summary

Tenant Dto provides the minimal, shared vocabulary needed to describe tenant plan and status in OpenFrame test-service code. `TenantPlan` models four subscription tiers, and `TenantStatus` models active and inactive lifecycle states. All behavior around persistence, serialization, transitions, and assertions remains outside the module and belongs to its consumers.
