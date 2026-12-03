# Invitation Contracts

The Invitation Contracts module defines the API request shape used to change the status of an invitation. It is a focused data-transfer contract in the OpenFrame API service layer, rather than a service, controller, persistence component, or workflow implementation.

The module currently contains one contract: `UpdateInvitationStatusRequest`. The contract is supplied by the OpenFrame OSS Library's `openframe-api-service-core` artifact and is used at runtime by this repository's OpenFrame API service.

## Module Scope

Invitation Contracts is responsible for expressing the input required to update an invitation's status:

- It exposes a single `status` field.
- It requires `status` to be non-null during Jakarta Bean Validation.
- It provides generated data-access methods through Lombok's `@Data` annotation.
- It does not define invitation persistence, authorization, status-transition rules, notification behavior, or an HTTP route.

The implementation is maintained in the upstream library at [UpdateInvitationStatusRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/invitation/UpdateInvitationStatusRequest.java).

## Artifact And Ownership

| Property | Value |
| --- | --- |
| Owning artifact | `com.openframe.oss:openframe-api-service-core` |
| Pinned version used by this repository | `7.0.11` |
| Package | `com.openframe.api.dto.invitation` |
| Contract type | `UpdateInvitationStatusRequest` |
| Runtime consumer | OpenFrame API service |
| Source repository | OpenFrame OSS Library |

This repository consumes the contract as part of the `openframe-api-service-core` library. The source file is not implemented in the tenant repository itself.

## Architecture Overview

Invitation Contracts sits at the boundary between an API operation and the application logic that processes an invitation update. The contract is deliberately independent of transport and persistence concerns.

```mermaid
flowchart LR
    Client["API Client"] -->|"Invitation status payload"| Api["OpenFrame API Service"]
    Api -->|"Validates and binds request"| Contract["UpdateInvitationStatusRequest"]
    Contract -->|"Provides status value"| Application["Invitation Application Logic"]
    Application -->|"Applies domain behavior"| Persistence["Invitation Persistence"]
    Library["OpenFrame OSS Library"] -->|"Supplies contract"| Contract
```

The diagram shows the contract's architectural position, not a guaranteed route or implementation sequence. The provided source defines the request object only; the API route and downstream application components are outside this module's supplied core components.

## Contract Definition

The contract is a Java class in the `com.openframe.api.dto.invitation` package:

```java
package com.openframe.api.dto.invitation;

import jakarta.validation.constraints.NotNull;
import lombok.Data;

@Data
public class UpdateInvitationStatusRequest {
    @NotNull
    private InvitationStatus status;
}
```

### Update Invitation Status Request

`UpdateInvitationStatusRequest` represents the input model for an invitation-status update operation.

| Member | Type | Validation | Description |
| --- | --- | --- | --- |
| `status` | `InvitationStatus` | `@NotNull` | The requested invitation status. |

The `InvitationStatus` type is referenced by the contract but is not included in the supplied core component set. Its allowed values and transition semantics therefore cannot be documented as part of this module without inspecting the defining source.

### Generated Data Access

Lombok's `@Data` annotation generates the standard data-object behavior for the class, including:

- A getter for `status`.
- A setter for `status`.
- `toString()`.
- `equals(Object)`.
- `hashCode()`.
- Required constructor behavior according to Lombok's `@Data` rules.

These methods are generated at compile time and are not hand-written in the source file.

## Validation Behavior

The `status` field is annotated with Jakarta Validation's `@NotNull` constraint. A validation-enabled caller should reject a request when the field is absent or resolves to `null`.

The annotation does not define:

- Which status values are legal beyond the type accepted by `InvitationStatus`.
- Whether a particular status transition is allowed from the current invitation state.
- Which response is returned after validation fails.
- Whether validation is performed at the HTTP boundary, in a service method, or by another adapter.

Those behaviors belong to the consuming API and domain layers.

```mermaid
flowchart TD
    Input["Incoming invitation update"] --> Binding["Bind to request contract"]
    Binding --> Validation{{"status is non-null?"}}
    Validation -->|"No"| Rejected["Validation failure"]
    Validation -->|"Yes"| Accepted["Request available to application logic"]
    Accepted --> Transition["Domain transition handling"]
```

## Data Flow

The expected data flow for this contract is:

1. An API adapter receives an invitation-status update input.
2. The adapter binds the input to `UpdateInvitationStatusRequest`.
3. Jakarta Bean Validation evaluates the `@NotNull` constraint on `status` when validation is enabled by the caller.
4. Valid input is passed to application or domain logic.
5. The consuming logic determines whether the requested status transition is valid and performs any associated work.
6. Persistence or other side effects occur outside Invitation Contracts.

```mermaid
sequenceDiagram
    participant Caller as API Client
    participant Api as OpenFrame API Service
    participant Request as UpdateInvitationStatusRequest
    participant Logic as Invitation Application Logic
    Caller->>Api: Submit invitation status update
    Api->>Request: Bind input fields
    Api->>Request: Validate status with NotNull
    alt status is missing
        Request-->>Api: Constraint violation
        Api-->>Caller: Validation error handling
    else status is present
        Request-->>Logic: Provide requested status
        Logic-->>Api: Process invitation update
        Api-->>Caller: Return operation result
    end
```

The sequence illustrates the contract boundary and validation responsibility. The exact operation result and transport-level error format are not defined by the supplied class.

## Component Relationships

Invitation Contracts has a narrow relationship surface:

- **OpenFrame API Service:** Runtime consumer that can bind and validate the request.
- **OpenFrame OSS Library:** Source artifact that supplies the Java contract.
- **`InvitationStatus`:** Referenced field type whose definition is outside the supplied component.
- **Application and persistence layers:** Potential downstream consumers of the validated value, not dependencies declared by this class.

```mermaid
classDiagram
    class UpdateInvitationStatusRequest {
        -InvitationStatus status
        +getStatus() InvitationStatus
        +setStatus(InvitationStatus) void
    }
    class InvitationStatus {
        <<enum or referenced type>>
    }
    UpdateInvitationStatusRequest --> InvitationStatus : contains
```

The generated accessor methods are shown to describe the effective data-object interface. They are produced by Lombok rather than explicitly declared in the source.

## Integration Guidance

When consuming this contract:

1. Populate `status` with a value accepted by the available `InvitationStatus` type.
2. Ensure Jakarta Bean Validation is enabled at the relevant boundary if automatic validation is expected.
3. Treat a missing status as invalid input.
4. Apply invitation-state transition rules in the consuming application or domain service, not in this DTO.
5. Avoid using this request object as a persistence model; it contains only update input and no invitation identity or storage metadata.

Because no controller, endpoint, or service component was supplied for this module, this documentation does not prescribe a route name, HTTP method, response body, or authorization policy.

## Failure And Boundary Conditions

| Condition | Contract-level effect | Responsibility outside the contract |
| --- | --- | --- |
| `status` is `null` or omitted | `@NotNull` can produce a validation violation | API validation and error mapping |
| `status` is present but not an allowed enum value | Binding may fail before validation, depending on the transport format | API binding and deserialization configuration |
| Status transition is not permitted | Contract accepts the value; no transition rule is enforced here | Domain or application logic |
| Invitation cannot be persisted | Contract remains valid; operation may still fail downstream | Persistence and error handling |

## Testing Considerations

Tests for this module should focus on the contract boundary:

- Verify that a request can hold a valid `InvitationStatus` value.
- Verify that validation reports a violation when `status` is `null`.
- Verify serialization and deserialization behavior in the API adapter that consumes the request.
- Verify invalid status-transition behavior in the consuming domain or application layer rather than attributing it to this DTO.

No test component was provided for Invitation Contracts, so concrete test class names and test paths are intentionally not specified.

## Design Characteristics

Invitation Contracts follows a minimal DTO design:

- **Single responsibility:** It carries one invitation-status update value.
- **Validation at the boundary:** The non-null requirement is declared close to the input field.
- **Library reuse:** The API service consumes a shared contract from the OpenFrame OSS Library.
- **Separation of concerns:** Domain rules, persistence, routing, and response handling remain outside the DTO.
- **Low coupling:** The class depends only on Jakarta Validation, Lombok, and the referenced `InvitationStatus` type.

## Summary

Invitation Contracts is a small but important API boundary module. `UpdateInvitationStatusRequest` standardizes the input needed to request an invitation-status change and declares that a status must be present. The OpenFrame API service and its downstream application logic remain responsible for binding, authorization, transition validation, persistence, and response handling. The contract itself remains a reusable, library-provided data model.
