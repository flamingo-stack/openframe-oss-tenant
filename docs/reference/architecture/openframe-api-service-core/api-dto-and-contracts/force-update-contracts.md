# Force Update Contracts

## Overview

The Force Update Contracts module defines the request and response data-transfer objects used by the OpenFrame API service for forcing client or tool-agent updates on selected machines. It is part of the `openframe-api-service-core` artifact supplied by the OpenFrame OSS Library and consumed by this repository's OpenFrame API service.

The module is intentionally small and transport-focused. It describes the shape of update commands and their result collection, while the orchestration, authorization, persistence, message delivery, and update execution responsibilities belong to surrounding API and client-service components.

## Module Identity

| Property | Value |
|---|---|
| Display name | Force Update Contracts |
| Source package | `com.openframe.api.dto.force` |
| Request package | `com.openframe.api.dto.force.request` |
| Response package | `com.openframe.api.dto.force.response` |
| Owning artifact | `com.openframe.oss:openframe-api-service-core` |
| Consumed by | OpenFrame API service in this tenant repository |
| Library version | `7.0.11` |
| Serialization model | JavaBean-style DTOs with Lombok `@Data` |

The source definitions are maintained in the OpenFrame OSS Library:

- [ForceClientUpdateRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceClientUpdateRequest.java)
- [ForceToolUpdateRequest](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceToolUpdateRequest.java)
- [ForceToolAgentUpdateResponse](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/response/ForceToolAgentUpdateResponse.java)

## Architectural Role

Force Update Contracts form the boundary between an API operation that requests an update and the services that act on that request. The contracts do not perform an update themselves. They carry machine-selection data into the API layer and provide a collection-shaped response for tool-agent update results.

```mermaid
flowchart LR
    Caller["API Caller"] --> Api["OpenFrame API Service"]
    Api --> ClientRequest["Force Client Update Request"]
    Api --> ToolRequest["Force Tool Update Request"]
    ClientRequest --> ClientFlow["Client Update Orchestration"]
    ToolRequest --> ToolFlow["Tool Update Orchestration"]
    ToolFlow --> ToolResponse["Force Tool Agent Update Response"]
    ToolResponse --> Api
    Api --> Caller
```

The diagram shows contract participation rather than an endpoint inventory. The provided module defines the DTOs, but it does not identify route names, HTTP methods, authorization rules, or the implementation of the downstream update workflows.

## Contract Inventory

| Contract | Direction | Fields | Purpose |
|---|---|---|---|
| `ForceClientUpdateRequest` | Request | `machineIds` | Selects machines whose OpenFrame client should be forced to update. |
| `ForceToolUpdateRequest` | Request | `machineIds`, `toolAgentId` | Selects machines and identifies the tool agent to update. |
| `ForceToolAgentUpdateResponse` | Response | `items` | Wraps a list of tool-agent update result items. |

The response class refers to `ForceToolAgentUpdateResponseItem`, but that item type is not included in the supplied core components. Its fields and semantics should therefore be documented from its own source definition when that component is available, rather than inferred from the wrapper.

## Request Contracts

### Force Client Update Request

`ForceClientUpdateRequest` contains one property:

| Property | Java type | Contract meaning |
|---|---|---|
| `machineIds` | `List<String>` | Identifiers of machines targeted by the forced client update. |

The class uses Lombok `@Data`, which generates the conventional accessor, mutator, equality, hash-code, and string-representation methods at compile time. The class itself contains no validation, normalization, defaulting, or update logic.

```java
package com.openframe.api.dto.force.request;

import lombok.Data;

import java.util.List;

@Data
public class ForceClientUpdateRequest {

    private List<String> machineIds;

}
```

### Force Tool Update Request

`ForceToolUpdateRequest` contains the machine selection plus a tool-agent identifier:

| Property | Java type | Contract meaning |
|---|---|---|
| `machineIds` | `List<String>` | Identifiers of machines targeted by the tool-agent update. |
| `toolAgentId` | `String` | Identifier of the tool agent whose update is being forced. |

The DTO does not declare whether the list may be empty, whether identifiers must be unique, or how `toolAgentId` is resolved. Those rules belong to the consuming API and service layers.

```java
package com.openframe.api.dto.force.request;

import lombok.Data;

import java.util.List;

@Data
public class ForceToolUpdateRequest {

    private List<String> machineIds;
    private String toolAgentId;

}
```

## Response Contract

### Force Tool Agent Update Response

`ForceToolAgentUpdateResponse` exposes a collection of result items:

| Property | Java type | Contract meaning |
|---|---|---|
| `items` | `List<ForceToolAgentUpdateResponseItem>` | Tool-agent update results returned by the consuming operation. |

Only the collection wrapper is present in the supplied components. The item type is referenced but not defined here, so consumers must use the item definition from the version of the library on their runtime classpath.

```java
package com.openframe.api.dto.force.response;

import lombok.Data;

import java.util.List;

@Data
public class ForceToolAgentUpdateResponse {

    private List<ForceToolAgentUpdateResponseItem> items;

}
```

## Data Flow

A typical contract-level flow is:

1. An API caller supplies a set of machine identifiers for a client update or a tool-agent update.
2. The API layer deserializes the request into the corresponding DTO.
3. The consuming service validates the identifiers and applies authorization and business rules.
4. The service dispatches the update operation to the appropriate client or tool-agent workflow.
5. For tool-agent operations, the workflow returns result items wrapped by `ForceToolAgentUpdateResponse`.
6. The API layer serializes the response for the caller.

```mermaid
flowchart TD
    Start["Update Request Received"] --> RequestType{"Request Type"}
    RequestType -->|"Client update"| ClientDto["Force Client Update Request"]
    RequestType -->|"Tool update"| ToolDto["Force Tool Update Request"]
    ClientDto --> ValidateClient["Validate Machine Selection"]
    ToolDto --> ValidateTool["Validate Machines And Tool Agent"]
    ValidateClient --> DispatchClient["Dispatch Client Update"]
    ValidateTool --> DispatchTool["Dispatch Tool-Agent Update"]
    DispatchTool --> CollectResults["Collect Tool-Agent Results"]
    CollectResults --> WrapResponse["Wrap Items In Response"]
    DispatchClient --> Complete["Complete Operation"]
    WrapResponse --> Complete
```

The validation and dispatch steps are architectural responsibilities inferred from the purpose of the DTOs; they are not implemented inside these classes.

## Component Interaction

```mermaid
sequenceDiagram
    participant Caller as API Caller
    participant Api as OpenFrame API Service
    participant Contract as Force Update Contracts
    participant Workflow as Update Workflow
    Caller->>Api: Submit update request
    Api->>Contract: Deserialize request DTO
    Contract-->>Api: Typed request data
    Api->>Workflow: Apply service rules and dispatch update
    Workflow-->>Api: Update outcome data
    Api->>Contract: Create response DTO when required
    Contract-->>Api: Typed response data
    Api-->>Caller: Serialize API response
```

The contracts are passive data structures in this interaction. They do not open network connections, publish messages, access databases, or select update targets.

## Validation And Error Handling

No validation annotations, constructors, custom setters, or exception handling are declared in the supplied classes. In particular, the contracts do not specify:

- Whether `machineIds` is required.
- Whether an empty or null `machineIds` list is accepted.
- Whether machine identifiers are UUIDs, database identifiers, or another string format.
- Whether `toolAgentId` is required for every tool update.
- Whether duplicate machine identifiers are rejected.
- How an individual update failure is represented in `ForceToolAgentUpdateResponseItem`.

These behaviors must be established by the API controller, service, validator, and response-item definitions that consume the contracts. Avoid treating Lombok-generated setters as validation boundaries.

## Serialization Considerations

The DTOs expose private fields and rely on Lombok-generated accessors. A compatible Java serialization or JSON-binding layer can therefore map request properties to the corresponding JavaBean properties and serialize response properties from the generated getters.

The externally visible property names represented by the classes are:

```json
{
  "machineIds": ["machine-identifier"]
}
```

```json
{
  "machineIds": ["machine-identifier"],
  "toolAgentId": "tool-agent-identifier"
}
```

The response envelope has the following shape, while the item fields remain unspecified by the supplied source:

```json
{
  "items": []
}
```

These examples describe field names and nesting only. They do not establish required fields, identifier formats, allowable values, or endpoint paths.

## Dependency Boundaries

```mermaid
flowchart LR
    ApiService["OpenFrame API Service"] --> Contracts["Force Update Contracts"]
    Contracts --> Lombok["Lombok Data Generation"]
    Contracts --> Java["Java Collections And Strings"]
    ApiService --> ClientWorkflow["Client Update Workflow"]
    ApiService --> ToolWorkflow["Tool-Agent Update Workflow"]
    ToolWorkflow --> ResultItem["Force Tool Agent Update Response Item"]
```

The direct source dependencies visible in the supplied code are limited to:

- `lombok.Data`, used on all three DTO classes.
- `java.util.List`, used for machine selections and response items.
- `java.lang.String`, used for machine and tool-agent identifiers.
- `ForceToolAgentUpdateResponseItem`, referenced by the response wrapper but not supplied as a core component.

The module does not directly depend on persistence, messaging, HTTP clients, operating-system APIs, or update executors.

## Usage Guidance

### For API Producers

- Populate `machineIds` with the intended target machines.
- Include `toolAgentId` when using `ForceToolUpdateRequest`.
- Treat the DTOs as transport contracts and perform authorization and validation before dispatching work.
- Preserve the response envelope when returning tool-agent update outcomes.

### For API Consumers

- Send property names matching the DTO fields: `machineIds`, `toolAgentId`, and `items`.
- Do not assume that a response item is successful merely because it appears in `items`; consult the response-item contract and service behavior.
- Do not infer machine identifier syntax from the DTO, because the fields are declared only as strings.

### For Maintainers

- Keep request DTOs free of orchestration logic.
- Add validation only when the API contract intentionally standardizes that rule across consumers.
- When changing field names or types, update every controller, client, serializer, test fixture, and generated API description that uses the artifact.
- Keep the tenant's dependency aligned with the published `openframe-api-service-core` version.

## Testing Considerations

Tests for this module should focus on contract compatibility rather than update execution. Useful coverage includes:

1. Request deserialization with one and multiple machine identifiers.
2. Tool update deserialization with both machine selection and tool-agent selection.
3. Response serialization with an empty and populated `items` collection.
4. Property-name compatibility for JSON clients.
5. Compatibility behavior for null values, if the consuming API permits them.
6. Equality and accessor behavior supplied by Lombok, if DTOs are compared in service tests.

End-to-end update tests belong to the API and update-service layers because these DTOs do not perform dispatch or execution.

## Operational Boundaries

Force Update Contracts have no independent runtime process, configuration, scheduled task, metric, log, or deployment unit. They are compiled into the `openframe-api-service-core` library and become available wherever that artifact is included.

Operational behavior is therefore determined by the service that consumes the contracts, including its authentication, authorization, target lookup, dispatch mechanism, retries, and result persistence. None of those concerns can be configured through the three supplied DTO classes.

## Summary

Force Update Contracts provide three passive Java DTOs for update operations:

- `ForceClientUpdateRequest` selects machines for a client update.
- `ForceToolUpdateRequest` selects machines and a tool agent for a tool update.
- `ForceToolAgentUpdateResponse` wraps tool-agent update result items.

Their small surface area makes them stable boundaries between API transport code and update workflows. The classes define data shape only; validation, authorization, execution, and detailed result semantics remain outside this module.
