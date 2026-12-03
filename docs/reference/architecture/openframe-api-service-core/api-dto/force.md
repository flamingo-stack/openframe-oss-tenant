# Force

The Force module defines the API data-transfer objects used to request immediate client or tool-agent updates and to return the per-tool-agent update results. It is implemented in the OpenFrame OSS Library and is consumed at runtime by this repository's `openframe-api` service through the `openframe-api-service-core` artifact.

The module is intentionally small: it describes request and response shapes, while update authorization, device lookup, command delivery, execution, and result persistence belong to the surrounding API and client-service layers.

## Module Scope

Force contains three Java DTOs in the `com.openframe.api.dto.force` package:

- `ForceClientUpdateRequest` requests an update for one or more machines.
- `ForceToolUpdateRequest` requests a tool-agent update for one or more machines and identifies the tool agent.
- `ForceToolAgentUpdateResponse` wraps the collection of tool-agent update result items returned by the API flow.

All three classes use Lombok `@Data`, which supplies the ordinary Java accessor and value-method boilerplate at compile time. The classes do not declare validation annotations, constructors, update logic, transport annotations, or persistence behavior.

## Architecture Overview

Force sits at the boundary between API request handling and the services that perform update work. The DTOs carry identifiers into the application and carry update-result items back out; they do not initiate the update themselves.

```mermaid
flowchart LR
    Caller["API Caller"] -->|"Request payload"| Api["OpenFrame API"]
    Api -->|"ForceClientUpdateRequest"| ClientFlow["Client Update Flow"]
    Api -->|"ForceToolUpdateRequest"| ToolFlow["Tool Update Flow"]
    ClientFlow -->|"machineIds"| ClientAgent["OpenFrame Client"]
    ToolFlow -->|"machineIds and toolAgentId"| ToolAgent["Tool Agent"]
    ToolFlow -->|"result items"| Response["ForceToolAgentUpdateResponse"]
    Response -->|"Response payload"| Caller
```

The diagram shows the data contract represented by this module, not a claimed endpoint or transport route. The supplied source files define DTOs only; endpoint mappings and service orchestration are outside the Force component set.

## Data Contracts

### Force Client Update Request

`ForceClientUpdateRequest` is the request model for a client update operation.

| Field | Type | Meaning |
| --- | --- | --- |
| `machineIds` | `List<String>` | Identifiers of machines whose OpenFrame clients should receive the update request. |

The class does not specify whether the list must be non-empty, whether identifiers must be unique, or how unknown machines are handled. Those rules must be enforced by the consuming API or service layer.

Source: [ForceClientUpdateRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceClientUpdateRequest.java)

### Force Tool Update Request

`ForceToolUpdateRequest` is the request model for updating a particular tool agent across one or more machines.

| Field | Type | Meaning |
| --- | --- | --- |
| `machineIds` | `List<String>` | Identifiers of machines targeted by the update operation. |
| `toolAgentId` | `String` | Identifier of the tool agent that should be updated. |

The combination of `machineIds` and `toolAgentId` lets a caller express a multi-machine operation for one tool agent. The DTO does not define whether a tool agent must already be installed, whether all machines must support it, or whether processing is synchronous.

Source: [ForceToolUpdateRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceToolUpdateRequest.java)

### Force Tool Agent Update Response

`ForceToolAgentUpdateResponse` is the response envelope for tool-agent update results.

| Field | Type | Meaning |
| --- | --- | --- |
| `items` | `List<ForceToolAgentUpdateResponseItem>` | Result entries for the requested tool-agent update operation. |

`ForceToolAgentUpdateResponseItem` is referenced by the response class but is not included in the supplied Force component set. Its fields and status vocabulary therefore cannot be documented from the available source without guessing. Consumers should treat `items` as the response's collection boundary and consult the corresponding API schema or implementation when item-level semantics are required.

Source: [ForceToolAgentUpdateResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/response/ForceToolAgentUpdateResponse.java)

## Request And Response Flow

The DTO relationships support two related paths. A client update request carries only machine scope. A tool update request carries machine scope plus the selected tool agent, and the tool path can return a collection of result items.

```mermaid
sequenceDiagram
    participant Caller as API Caller
    participant Api as OpenFrame API
    participant Client as Client Update Service
    participant Tool as Tool Update Service
    participant Agent as OpenFrame Client or Tool Agent
    Caller->>Api: Submit client update request
    Api->>Client: Pass machineIds
    Client->>Agent: Deliver client update command
    Agent-->>Client: Report delivery or execution outcome
    Client-->>Api: Complete client update flow
    Api-->>Caller: Return operation result
    Caller->>Api: Submit tool update request
    Api->>Tool: Pass machineIds and toolAgentId
    Tool->>Agent: Deliver tool-agent update command
    Agent-->>Tool: Report tool-agent outcome
    Tool-->>Api: Build response items
    Api-->>Caller: Return ForceToolAgentUpdateResponse
```

The response shape shown for the tool path is grounded in the available response DTO. The exact client-update response, command protocol, delivery mechanism, and timing model are not defined by these three classes.

## Serialization Shape

The Java declarations imply the following logical JSON shapes when serialized by the surrounding API framework. Property naming, null handling, and wrapper behavior are framework configuration concerns and are not declared in the supplied classes.

### Client Update Request

```json
{
  "machineIds": [
    "machine-001",
    "machine-002"
  ]
}
```

### Tool Update Request

```json
{
  "machineIds": [
    "machine-001",
    "machine-002"
  ],
  "toolAgentId": "tool-agent-001"
}
```

### Tool-Agent Update Response

```json
{
  "items": []
}
```

The examples use illustrative identifiers only. The DTOs do not prescribe identifier formats.

## Component Responsibilities

| Component | Responsibility | Not Responsible For |
| --- | --- | --- |
| `ForceClientUpdateRequest` | Carries the target machine collection for a client update request. | Authentication, authorization, validation, command delivery, or update execution. |
| `ForceToolUpdateRequest` | Carries target machines and the selected tool-agent identifier. | Resolving the tool agent, checking compatibility, or reporting execution status. |
| `ForceToolAgentUpdateResponse` | Groups tool-agent update result entries under one response property. | Defining item fields, calculating outcomes, or persisting results. |
| `ForceToolAgentUpdateResponseItem` | Referenced item type for the response collection. | Its implementation is outside the supplied component set. |

## Validation And Error Handling Boundaries

No explicit validation or error model is declared in the Force DTOs. A complete implementation should therefore establish the following behavior in the consuming API and service layers rather than in these data classes:

- Reject or define behavior for a missing `machineIds` collection.
- Define whether an empty collection is valid.
- Validate machine identifier format and authorization scope.
- Validate that `toolAgentId` is present and eligible for the requested machines.
- Define partial-success behavior when only some machines accept the request.
- Map delivery, timeout, unsupported-platform, and execution failures to the API's established error contract.
- Preserve a deterministic relationship between requested machines and returned result items when callers need per-machine status.

These are integration requirements inferred from the fields and should not be mistaken for behavior implemented by the DTO classes.

## Integration Considerations

### Service Layer

The `openframe-api` service consumes these models from the `com.openframe.oss:openframe-api-service-core` artifact. The repository ecosystem records this artifact as an upstream dependency at version `7.0.11`. Service code should keep request parsing and response serialization separate from the orchestration that locates machines, selects agents, sends update commands, and collects outcomes.

### Client And Tool-Agent Boundaries

`machineIds` is the common routing key for both request types. `toolAgentId` adds the tool-specific selection required by the tool update path. Neither request embeds machine metadata, credentials, version constraints, or command contents, so those values must be resolved by the application and client-service layers.

### Response Evolution

The response is an envelope rather than a bare list. This leaves room for additional response-level metadata without changing the top-level collection contract. Any change to `ForceToolAgentUpdateResponseItem` should be coordinated with API consumers because item-level fields are the likely source of status and error interpretation.

## Maintenance Guidance

When changing this module:

1. Keep identifier semantics consistent across client and tool update flows.
2. Add validation at the API boundary or service layer unless the project explicitly adopts DTO annotations as its validation convention.
3. Update the API schema and consumer tests when adding, removing, or renaming fields.
4. Preserve the `items` envelope unless a versioned contract change is intentional.
5. Verify the corresponding OpenFrame OSS Library source and the tenant service integration before publishing a new artifact version.

## Summary

Force provides three lightweight contracts for targeted update operations: machines-only requests for OpenFrame client updates, machine-plus-tool requests for tool-agent updates, and an item collection envelope for tool-agent update results. Its design keeps transport data separate from orchestration and platform behavior, allowing the surrounding OpenFrame services to own validation, authorization, delivery, execution, and failure handling.
