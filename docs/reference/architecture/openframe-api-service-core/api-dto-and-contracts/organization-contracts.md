# Organization Contracts

## Overview

The Organization Contracts module defines the typed sorting contract used by the organizations GraphQL query. It is a focused part of the API data-transfer and contract layer in `openframe-api-service-core`.

The module currently exposes one enum value, `LAST_ACTIVITY`, representing the canonical last-activity timestamp by which organizations may be sorted. Keeping this value in an enum gives the API a constrained, discoverable sorting vocabulary while leaving room for additional supported fields in the future.

The implementation is supplied by the OpenFrame OSS Library and consumed at runtime by the OpenFrame API service in this repository.

## Module Position

Organization Contracts is a child of the API DTO and Contracts area within the API service core. Its responsibility is intentionally narrower than organization persistence, GraphQL resolver behavior, or query execution:

- **Contract definition:** Declares the accepted organization sort field.
- **API typing:** Prevents callers from supplying arbitrary sort-field strings where the enum is used.
- **Future evolution:** Provides a stable extension point for additional organization sort fields.

```mermaid
flowchart TD
    ApiService["OpenFrame API Service"] --> ApiContracts["API DTO and Contracts"]
    ApiContracts --> OrganizationContracts["Organization Contracts"]
    OrganizationContracts --> OrganizationSortField["OrganizationSortField"]
    OrganizationSortField --> OrganizationsQuery["Organizations Query"]
```

## Source Component

The module contains one core component:

| Component | Type | Purpose |
| --- | --- | --- |
| `OrganizationSortField` | Java enum | Defines the sortable fields accepted by the organizations query. |

Source implementation: [`OrganizationSortField.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/organization/OrganizationSortField.java)

## Data Contract

### OrganizationSortField

`OrganizationSortField` is a Java enum in the `com.openframe.api.dto.organization` package.

```java
package com.openframe.api.dto.organization;

public enum OrganizationSortField {
    LAST_ACTIVITY
}
```

The enum documents the intended semantics directly: organization results can currently be ordered by their canonical last-activity timestamp. The enum does not itself implement sorting, load organization records, or select a persistence index. Those concerns remain with the API and data-access layers that interpret the contract.

## Request Processing Flow

The contract participates in request processing when an organizations query accepts a sort specification. The API layer receives the typed value, passes it to the query-processing path, and the data-access implementation applies the corresponding ordering behavior.

```mermaid
sequenceDiagram
    participant Caller as API Caller
    participant Query as Organizations Query
    participant Contract as OrganizationSortField
    participant Data as Organization Data Access
    Caller->>Query: Request organizations sorted by LAST_ACTIVITY
    Query->>Contract: Validate typed sort field
    Contract-->>Query: Accept LAST_ACTIVITY
    Query->>Data: Apply canonical last-activity ordering
    Data-->>Query: Return ordered organizations
    Query-->>Caller: Return organization results
```

The enum is a validation and vocabulary boundary. It does not guarantee that every transport or persistence implementation uses the same physical field name; the downstream query implementation is responsible for mapping `LAST_ACTIVITY` to its canonical activity representation.

## Architecture And Responsibilities

```mermaid
flowchart LR
    Request["Organizations Query Request"] --> Contract["OrganizationSortField"]
    Contract --> Mapping["Sort Mapping"]
    Mapping --> Repository["Organization Query or Repository"]
    Repository --> Storage["Organization Data Store"]
    Storage --> Repository
    Repository --> Response["Organizations Query Response"]
```

### Contract Boundary

The enum provides a finite set of supported values. This is preferable to accepting an unconstrained string because it makes unsupported sort fields explicit and allows compile-time validation in Java callers.

### Query Mapping

A query or service layer must translate `LAST_ACTIVITY` into the organization activity field used by the underlying data source. That mapping is outside this module because the supplied component contains no query resolver, service, repository, or persistence code.

### Persistence Execution

The persistence layer performs the actual ordering. Organization repositories and storage configuration are separate concerns and should not be inferred from this contract alone.

### Response Construction

The enum affects result ordering only. It does not define the organization response shape, pagination model, filtering behavior, or authorization policy.

## Current Supported Value

| Enum value | Meaning | Expected usage |
| --- | --- | --- |
| `LAST_ACTIVITY` | The canonical timestamp representing the organization’s most recent activity. | Use when an organizations query needs results ordered by last activity. |

No other sort fields are declared by the current implementation. A caller requesting a different field should be rejected or handled according to the validation behavior of the surrounding API contract.

## Extension Guidance

When introducing another organization sort field:

1. Add a new enum constant with a stable, descriptive name.
2. Define the mapping from that constant to the canonical query or persistence field in the consuming API layer.
3. Update API schema or generated contract definitions if the enum is exposed through GraphQL or another typed transport.
4. Add validation coverage for accepted and rejected values.
5. Verify that the underlying data source can apply the ordering efficiently.
6. Document the semantics of the new field, especially null handling and tie-breaking behavior.

Adding an enum constant alone does not implement end-to-end sorting. The query mapping and data-access layers must support the new value as well.

## Operational And Compatibility Considerations

- **Compatibility:** Existing clients using `LAST_ACTIVITY` remain compatible as long as the enum value and its semantics are preserved.
- **Validation:** The enum narrows the supported vocabulary and helps prevent arbitrary field selection.
- **Ordering semantics:** The surrounding query implementation should define ascending versus descending order, null placement, and tie-breaking behavior.
- **Performance:** The data-access layer should ensure that the canonical last-activity field is suitable for the expected query volume.
- **Security:** This contract does not authorize access to organizations. Authorization remains the responsibility of the API and security layers.

## Testing Considerations

Tests around this module should verify the contract at the boundary where it is consumed:

- `LAST_ACTIVITY` is available as a supported sort value.
- Unsupported sort values do not bypass validation.
- The query layer maps `LAST_ACTIVITY` to the canonical activity field.
- Ascending and descending ordering produce deterministic results.
- Records with missing activity timestamps follow the documented null-ordering policy.
- Additional enum values, when introduced, are wired through query mapping and persistence execution.

Because the provided module contains only a Java enum, behavior such as ordering, authorization, pagination, and persistence cannot be verified from this component alone. Those behaviors require tests in the consuming API and data-access modules.

## Summary

Organization Contracts is a small, strongly typed API contract module centered on `OrganizationSortField`. Its current purpose is to expose `LAST_ACTIVITY` as the only supported organization sort field. The enum establishes the public vocabulary; the surrounding API query and persistence layers are responsible for validation integration, field mapping, ordering execution, and response behavior.
