# Tenant Dto

## Overview

The Tenant Dto module defines the tenant-level vocabulary used by the OpenFrame test service. It provides two Java enums that represent a tenant's commercial subscription tier and operational status:

- `TenantPlan` describes the subscription tier assigned to a tenant.
- `TenantStatus` describes whether a tenant is active or inactive.

The module is part of the `openframe-test-service-core` artifact from the OpenFrame OSS Library. In this repository, that library is consumed by the OpenFrame test service and contributes reusable test data-transfer objects and test support types. The dependency is pinned to version `7.0.11` in the repository ecosystem.

## Module Position

Tenant Dto is a small leaf module under the test-service DTO area. It has no child modules and contains no persistence, transport, validation, or service-layer behavior. Its enums provide stable categorical values for test fixtures, request or response models, assertions, and tenant-oriented test flows.

```mermaid
flowchart TD
    TestService["OpenFrame Test Service"] --> TestCore["openframe-test-service-core"]
    TestCore --> TenantDto["Tenant Dto"]
    TenantDto --> TenantPlan["TenantPlan"]
    TenantDto --> TenantStatus["TenantStatus"]
```

## Architecture Overview

The module follows a simple value-definition pattern:

1. A test scenario or fixture needs to describe a tenant.
2. The scenario selects a `TenantPlan` value for subscription behavior.
3. The scenario selects a `TenantStatus` value for lifecycle or availability behavior.
4. The resulting enum values are consumed by higher-level test models, builders, API flows, or assertions.

Neither enum owns tenant identity, organization membership, persistence identifiers, or lifecycle transitions. Those concerns remain with the surrounding test-service and domain components.

```mermaid
flowchart LR
    Fixture["Tenant Fixture or Test"] --> Plan["TenantPlan"]
    Fixture --> Status["TenantStatus"]
    Plan --> Assertions["Scenario Assertions"]
    Status --> Assertions
    Assertions --> Service["OpenFrame Test Service"]
```

## Core Components

### Tenant Plan

`TenantPlan` is an enum representing subscription or plan tiers for tenants. It defines the following values:

| Value | Meaning |
| --- | --- |
| `FREE` | A tenant using the free subscription tier. |
| `BASIC` | A tenant using the basic subscription tier. |
| `PREMIUM` | A tenant using the premium subscription tier. |
| `ENTERPRISE` | A tenant using the enterprise subscription tier. |

The enum is declared in `com.openframe.test.data.dto.tenant` and contains no fields, methods, or custom conversion logic. Consumers should treat the constant names as the serialized or assertion vocabulary unless an enclosing model applies an explicit mapping.

Source: [TenantPlan.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/tenant/TenantPlan.java)

### Tenant Status

`TenantStatus` is an enum representing the operational status of a tenant. It defines the following values:

| Value | Meaning |
| --- | --- |
| `ACTIVE` | The tenant is enabled or operational for the scenario. |
| `INACTIVE` | The tenant is disabled, unavailable, or otherwise not operational for the scenario. |

The enum is declared in `com.openframe.test.data.dto.tenant` and contains no transition methods or additional metadata. Any rules governing when a tenant changes status belong to the consuming test flow or service behavior.

Source: [TenantStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/tenant/TenantStatus.java)

## Data Flow And Usage

Tenant Dto values are intended to travel as typed categorical data rather than as free-form strings. This keeps test inputs and assertions constrained to the supported plan and status vocabulary.

```mermaid
sequenceDiagram
    participant Test as "Test Scenario"
    participant Fixture as "Tenant Fixture"
    participant Dto as "Tenant Dto Enums"
    participant Assert as "Assertions"

    Test->>Fixture: Build tenant test data
    Fixture->>Dto: Select TenantPlan and TenantStatus
    Dto-->>Fixture: Return typed enum values
    Fixture-->>Test: Provide tenant context
    Test->>Assert: Verify tenant behavior
    Assert-->>Test: Report scenario result
```

## Design Characteristics

### Strongly Typed Categories

Both concepts are represented as Java enums, preventing arbitrary values from being introduced where a fixed vocabulary is expected. This is especially useful in test code, where invalid combinations should be visible at compile time or during explicit scenario construction.

### No Embedded Business Logic

The enums only define values. They do not determine entitlements, enforce status transitions, call APIs, or access databases. This keeps the module reusable across test cases and avoids coupling DTO vocabulary to a particular execution path.

### Independent Dimensions

Plan and status describe different dimensions of a tenant:

- A plan expresses commercial or feature-tier classification.
- A status expresses operational availability.

They can therefore be combined independently in a test scenario, such as an active enterprise tenant or an inactive basic tenant. Whether a particular combination is valid is decided by the consuming test or domain workflow, not by these enums.

## Integration Boundaries

The Tenant Dto module sits at the boundary between test data construction and the behaviors under test. It does not publish a network endpoint or define a database schema. Its integration surface consists of the two enum types and their constants.

The source types are supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact. The consuming OpenFrame OSS Tenant repository packages and runs the test service as part of its broader service set; the enum implementations themselves remain owned by the library repository.

## Maintenance Guidance

When extending this module:

- Add a new enum constant only when the corresponding tenant concept is supported by the tested system or fixture contract.
- Review all switch expressions, parameterized tests, fixture builders, and assertions that consume the affected enum.
- Preserve the existing constant names unless a deliberate compatibility change is intended.
- Keep business rules outside the enums unless the rule is intrinsic to value representation.
- Update test scenarios that depend on exhaustive enum coverage when adding a value.

## Summary

Tenant Dto is a compact, dependency-light vocabulary module for tenant-oriented testing. `TenantPlan` models four subscription tiers, while `TenantStatus` models active and inactive operational states. Together they give the OpenFrame test service a consistent, type-safe representation of tenant classification without embedding lifecycle, persistence, or entitlement logic.
