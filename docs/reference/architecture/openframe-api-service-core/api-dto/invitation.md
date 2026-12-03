# Invitation

The Invitation module defines the API request object used to update an invitation's status. It is a focused data-transfer module in `openframe-api-service-core`, supplied by the OpenFrame OSS Library and used by this repository's `openframe-api` service.

The module currently contains one core component: `UpdateInvitationStatusRequest`. The request carries a required `InvitationStatus` value and uses Jakarta Bean Validation to reject requests that omit the status.

## Purpose

The Invitation module provides a stable boundary between an API transport layer and the application logic that processes invitation status changes. It is intentionally small:

- It models the status-update request payload.
- It marks the status field as mandatory.
- It provides generated accessors through Lombok's `@Data` annotation.
- It does not define an HTTP route, persistence operation, status transition policy, or response object.

The implementation is maintained in the upstream OpenFrame OSS Library. See the [UpdateInvitationStatusRequest source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/invitation/UpdateInvitationStatusRequest.java).

## Module Location and Ownership

| Property | Value |
| --- | --- |
| Package | `com.openframe.api.dto.invitation` |
| Artifact | `com.openframe.oss:openframe-api-service-core` |
| Consumed version | `7.0.11` |
| Runtime service | `openframe-api` |
| Language | Java |
| Core component count | 1 |

The module belongs to the API DTO layer. The service that consumes the artifact is responsible for binding the request, invoking validation, and applying the status change. Those responsibilities are outside the supplied component and should not be inferred as part of this module.

## Architecture Overview

The Invitation module sits at the API boundary. An API adapter creates or binds an `UpdateInvitationStatusRequest`, Jakarta Bean Validation checks its required field, and downstream application logic can read the validated status. The supplied class does not itself call a service or repository.

```mermaid
flowchart LR
    Client["API Client"] --> Transport["API Transport Layer"]
    Transport --> Request["UpdateInvitationStatusRequest"]
    Request --> Validation["Jakarta Bean Validation"]
    Validation --> Status["InvitationStatus"]
    Validation --> Application["Invitation Application Logic"]
```

The diagram shows the module's boundary rather than a concrete endpoint. No controller or status-processing component was included in the supplied core components.

## Core Component

### UpdateInvitationStatusRequest

`UpdateInvitationStatusRequest` is a mutable Java DTO with one field:

| Field | Type | Validation | Meaning |
| --- | --- | --- | --- |
| `status` | `InvitationStatus` | `@NotNull` | The invitation status requested by the caller |

The class uses Lombok's `@Data`, which generates the usual DTO methods, including getters, setters, `equals`, `hashCode`, and `toString`. The class does not declare constructors or business methods explicitly.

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

`InvitationStatus` is referenced by the class but is not included in the supplied component set. Therefore, this document does not prescribe its values or describe a status-transition model.

## Request Processing Flow

The expected processing contract is defined by the DTO annotations and field shape. A transport layer can bind an incoming payload to the DTO, then invoke Jakarta Bean Validation before handing the object to application logic.

```mermaid
flowchart TD
    Start["Incoming Status Update"] --> Bind["Bind Payload to Request"]
    Bind --> Check{{"Status Present?"}}
    Check -->|"No"| Reject["Reject Validation"]
    Check -->|"Yes"| Read["Read InvitationStatus"]
    Read --> Process["Process Status Change"]
    Process --> EndState["Return Application Result"]
```

The `Reject Validation` and `Process Status Change` steps represent consumers of the DTO. They are not implemented by `UpdateInvitationStatusRequest` itself.

## Validation Behavior

The `status` field is annotated with `@NotNull`. Consequently:

- A request with a non-null `status` is structurally eligible for further processing.
- A request with a null `status` violates the declared validation constraint.
- The DTO does not define validation for the contents or transitions of `InvitationStatus`.
- Error formatting, HTTP status mapping, and response payloads are determined by the consuming API configuration.

The annotation is a presence check, not a business-rule check. It does not establish whether a particular status transition is permitted.

## Component Relationships

The class has a simple dependency profile:

```mermaid
classDiagram
    class UpdateInvitationStatusRequest {
        -InvitationStatus status
        +getStatus() InvitationStatus
        +setStatus(InvitationStatus status) void
    }
    class InvitationStatus {
        <<referenced type>>
    }
    UpdateInvitationStatusRequest --> InvitationStatus : contains
```

The generated accessor methods are shown to explain the DTO's effective API. They are produced by Lombok rather than written explicitly in the source file.

## Data Contract

A serialized request is expected to expose a `status` property whose value can be converted to the service's `InvitationStatus` type. The exact wire representation, accepted values, naming strategy, and error response are not specified by this class alone; they depend on the API serializer, enum definition, controller binding, and validation configuration used by the consuming service.

At the Java object level, the contract is equivalent to:

```java
UpdateInvitationStatusRequest request = new UpdateInvitationStatusRequest();
request.setStatus(status);
```

A caller must provide a non-null value before the request can satisfy the declared validation constraint.

## Dependencies

The implementation has the following direct dependencies:

| Dependency | Role |
| --- | --- |
| `jakarta.validation.constraints.NotNull` | Declares that `status` is required |
| `lombok.Data` | Generates DTO boilerplate methods |
| `InvitationStatus` | Supplies the status field's domain type |

The supplied source does not show persistence, messaging, authentication, or networking dependencies. Those concerns belong to the consuming API and domain layers.

## Runtime Integration

At runtime, the Invitation module is assembled into the `openframe-api` service through the `openframe-api-service-core` library. Integration follows this boundary:

```mermaid
flowchart LR
    Library["OpenFrame OSS Library"] --> Artifact["openframe-api-service-core"]
    Artifact --> Api["openframe-api"]
    Api --> Dto["UpdateInvitationStatusRequest"]
    Dto --> Validator["Jakarta Validation"]
    Validator --> Consumer["Status Processing Consumer"]
```

The repository's dependency graph identifies `openframe-api-service-core` as an upstream library artifact pinned at version `7.0.11`. The Invitation DTO is therefore library-owned code consumed by the tenant service rather than a tenant-local implementation.

## Extension and Maintenance Guidance

When changing this module, preserve the distinction between transport shape and business policy:

1. Change the DTO when the request's serialized fields or structural validation requirements change.
2. Change `InvitationStatus` when the set or representation of statuses changes, after checking all consumers of that type.
3. Change controllers or application services when routes, authorization, transition rules, or response behavior change.
4. Keep generated Lombok behavior in mind when adding explicit methods, constructors, or validation annotations.
5. Verify the upstream library version used by `openframe-api` when publishing or consuming changes.

Because only the request DTO was supplied, endpoint names, authorization rules, persistence behavior, and status values should be documented alongside their verified implementations rather than attributed to this module.

## Summary

The Invitation module is a single-purpose API DTO boundary. `UpdateInvitationStatusRequest` carries one required `InvitationStatus` field, relies on Jakarta Bean Validation for null checking, and uses Lombok to provide standard DTO behavior. It contains no independent processing or storage logic; the consuming `openframe-api` service supplies those runtime responsibilities.
