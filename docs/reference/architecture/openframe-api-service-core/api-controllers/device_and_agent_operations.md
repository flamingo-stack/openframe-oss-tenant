# Device And Agent Operations

## Overview

The Device And Agent Operations module exposes the OpenFrame API operations used to manage device status, control OpenFrame clients, and control tool agents. It is implemented by three Spring MVC controllers in the `com.openframe.oss:openframe-api-service-core` library, pinned by OpenFrame OSS Tenant at version `7.0.11`.

The module is an API boundary rather than a business-logic layer. Each controller accepts an HTTP request, binds it to a request DTO, and delegates processing to an application service. Responses are either an operation-specific response DTO or an empty `204 No Content` result for device status changes.

The controller sources are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib):

- [DeviceController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/DeviceController.java)
- [ForceAgentController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ForceAgentController.java)
- [OpenFrameClientConfigurationController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/OpenFrameClientConfigurationController.java)

## Architectural Role

The module sits between HTTP clients and service-layer orchestration. The tenant service runs the library controllers as part of its `openframe-api` service. The controllers do not directly access persistence, messaging, or the device runtime. Those concerns are delegated to the injected services and are therefore outside the controller implementation shown here.

```mermaid
flowchart LR
    Caller["API caller"] --> Api["OpenFrame API"]
    Api --> Device["DeviceController"]
    Api --> Force["ForceAgentController"]
    Api --> Config["OpenFrameClientConfigurationController"]
    Device --> DeviceService["DeviceService"]
    Force --> ForceServices["Force operation services"]
    Config --> ConfigService["OpenFrameClientConfigurationQueryService"]
    DeviceService --> DeviceState["Device state processing"]
    ForceServices --> AgentClient["Client and tool-agent processing"]
    ConfigService --> ClientConfig["Client configuration query"]
```

### Library And Tenant Relationship

The controllers come from the upstream library artifact and are assembled into the tenant's API service. This separation is important when troubleshooting: endpoint behavior at the controller boundary is defined by the library source, while deployment, routing, and runtime configuration are supplied by the tenant service.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> ApiService["openframe-api service"]
    ApiService --> Library["openframe-api-service-core 7.0.11"]
    Library --> Controllers["Device And Agent Operations controllers"]
    Controllers --> Services["Application services"]
    Services --> Runtime["Device, client, and tool-agent runtime"]
```

## Controller Responsibilities

### Device Status Operations

`DeviceController` is registered under `/devices` and injects `DeviceService`.

Its single operation:

- `PATCH /devices/{machineId}` accepts an `UpdateDeviceStatusRequest` body.
- The `machineId` path variable identifies the device whose status is changed.
- The request body is marked `@Valid`, so the request's declared validation constraints are applied by Spring before delegation.
- The controller logs the machine identifier and requested status at information level.
- `DeviceService.updateStatusByMachineId(machineId, request.status())` performs the status update.
- A successful request returns `204 No Content`.

The controller does not expose the updated device as a response body. Error mapping and the persistence or publication effects of `DeviceService` are service-layer concerns.

### Forced Client And Tool-Agent Operations

`ForceAgentController` is registered under `force`. It coordinates five injected services:

- `ForceToolInstallationService` for tool-agent installation and reinstallation.
- `ForceClientUpdateService` for OpenFrame client updates.
- `ForceToolAgentUpdateService` for tool-agent updates.
- `ForceClientUninstallService` for client removal.
- `ForceClientFeatureFlagsService` for client feature-flag operations.

The controller supports both targeted operations, which receive a request containing target information, and all-target operations, which use an `all` path and delegate to a `processAll` method. The controller returns the response object produced by each service without transforming it.

The reinstallation endpoint is implemented as a composition of existing installation behavior: it copies the tool-agent identifier and machine identifiers from `ForceToolReinstallationRequest` into a `ForceToolInstallationRequest`, then calls the installation service's reinstall operation. The all-target variant delegates directly to `processReinstallAll`.

### OpenFrame Client Configuration

`OpenFrameClientConfigurationController` is registered under `/openframe-client/configuration` and injects `OpenFrameClientConfigurationQueryService`.

Its operation is:

- `GET /openframe-client/configuration` calls `clientConfigurationQueryService.get()`.
- The result is returned as `ClientConfigurationResponse`.

The controller performs no request-body processing and does not alter the returned configuration.

## Endpoint Reference

The following paths are derived from the controller-level and method-level Spring mappings. The force controller's class mapping is `force`, and its method mappings are relative paths.

| Controller | Method | Path | Request | Response | Delegation |
|---|---:|---|---|---|---|
| DeviceController | `PATCH` | `/devices/{machineId}` | `UpdateDeviceStatusRequest` | `204 No Content` | `DeviceService.updateStatusByMachineId` |
| ForceAgentController | `POST` | `/force/tool-agent/install` | `ForceToolInstallationRequest` | `ForceToolAgentInstallationResponse` | `ForceToolInstallationService.process` |
| ForceAgentController | `POST` | `/force/client/update` | `ForceClientUpdateRequest` | `ForceClientUpdateResponse` | `ForceClientUpdateService.process` |
| ForceAgentController | `POST` | `/force/tool-agent/update` | `ForceToolAgentUpdateRequest` | `ForceToolAgentUpdateResponse` | `ForceToolAgentUpdateService.process` |
| ForceAgentController | `POST` | `/force/client/uninstall` | `ForceClientUninstallRequest` | `ForceClientUninstallResponse` | `ForceClientUninstallService.process` |
| ForceAgentController | `POST` | `/force/client/feature-flags` | `ForceClientFeatureFlagsRequest` | `ForceClientFeatureFlagsResponse` | `ForceClientFeatureFlagsService.process` |
| ForceAgentController | `POST` | `/force/client/update/all` | No request body | `ForceClientUpdateResponse` | `ForceClientUpdateService.processAll` |
| ForceAgentController | `POST` | `/force/tool-agent/install/all` | `ForceToolInstallationAllRequest` | `ForceToolAgentInstallationResponse` | `ForceToolInstallationService.processAll` |
| ForceAgentController | `POST` | `/force/tool-agent/update/all` | `ForceToolAgentUpdateAllRequest` | `ForceToolAgentUpdateResponse` | `ForceToolAgentUpdateService.processAll` |
| ForceAgentController | `POST` | `/force/tool-agent/reinstall` | `ForceToolReinstallationRequest` | `ForceToolAgentInstallationResponse` | `ForceToolInstallationService.processReinstall` |
| ForceAgentController | `POST` | `/force/tool-agent/reinstall/all` | `ForceToolInstallationAllRequest` | `ForceToolAgentInstallationResponse` | `ForceToolInstallationService.processReinstallAll` |
| OpenFrameClientConfigurationController | `GET` | `/openframe-client/configuration` | No request body | `ClientConfigurationResponse` | `OpenFrameClientConfigurationQueryService.get` |

The source does not define a global API prefix, authentication policy, content negotiation policy, or exception-to-status mapping. Those behaviors must be confirmed in the hosting service and its security configuration rather than inferred from these controllers.

## Request Flow

### Device Status Update

```mermaid
sequenceDiagram
    participant Caller as API caller
    participant Controller as DeviceController
    participant Service as DeviceService
    Caller->>Controller: PATCH /devices/{machineId}
    Controller->>Controller: Bind and validate UpdateDeviceStatusRequest
    Controller->>Service: updateStatusByMachineId(machineId, status)
    Service-->>Controller: Complete status processing
    Controller-->>Caller: 204 No Content
```

### Forced Operation

```mermaid
sequenceDiagram
    participant Caller as API caller
    participant Controller as ForceAgentController
    participant Service as Selected force service
    Caller->>Controller: POST /force operation
    Controller->>Service: process, processAll, or reinstall
    Service-->>Controller: Operation response DTO
    Controller-->>Caller: Response DTO
```

### Client Configuration Query

```mermaid
sequenceDiagram
    participant Caller as API caller
    participant Controller as Configuration controller
    participant Query as Configuration query service
    Caller->>Controller: GET /openframe-client/configuration
    Controller->>Query: get()
    Query-->>Controller: ClientConfigurationResponse
    Controller-->>Caller: ClientConfigurationResponse
```

## Operation Matrix

The force endpoints can be grouped by target and action:

```mermaid
flowchart TD
    Start["Force operation request"] --> Target{"Target type"}
    Target --> Client["OpenFrame client"]
    Target --> ToolAgent["Tool agent"]
    Client --> ClientAction{"Action"}
    ClientAction --> Update["Update"]
    ClientAction --> Uninstall["Uninstall"]
    ClientAction --> Flags["Apply feature flags"]
    ToolAgent --> ToolAction{"Action"}
    ToolAction --> Install["Install"]
    ToolAction --> ToolUpdate["Update"]
    ToolAction --> Reinstall["Reinstall"]
    Update --> Scope{"Scope"}
    Install --> Scope
    ToolUpdate --> Scope
    Reinstall --> Scope
    Scope --> Selected["Selected machines or target"]
    Scope --> All["All targets"]
```

This matrix describes controller routing only. The actual selection rules, authorization checks, delivery mechanism, retries, and operation status transitions belong to the delegated services and their downstream components.

## Dependencies And Data Boundaries

### Direct Dependencies

| Controller | Injected dependency | Boundary role |
|---|---|---|
| DeviceController | `DeviceService` | Updates device status using a machine identifier and status value. |
| ForceAgentController | `ForceToolInstallationService` | Installs or reinstalls tool agents. |
| ForceAgentController | `ForceClientUpdateService` | Updates OpenFrame clients for selected or all targets. |
| ForceAgentController | `ForceToolAgentUpdateService` | Updates tool agents for selected or all targets. |
| ForceAgentController | `ForceClientUninstallService` | Requests client uninstallation. |
| ForceAgentController | `ForceClientFeatureFlagsService` | Processes client feature-flag requests. |
| OpenFrameClientConfigurationController | `OpenFrameClientConfigurationQueryService` | Reads the configuration returned to an OpenFrame client. |

### Data Ownership

The controllers own HTTP binding and delegation, but not the data represented by the request and response DTOs. In particular:

- `DeviceController` reads `machineId` from the URL and `status` from the validated request object.
- `ForceAgentController` passes request objects to operation services and returns service response objects.
- `OpenFrameClientConfigurationController` returns the query service's response object directly.

No repository, message broker, or database is referenced directly in the supplied controller code. This keeps transport concerns separate from device state, client delivery, tool-agent management, and configuration retrieval.

## Validation, Logging, And Error Handling

- Device status requests use `@Valid` on the request body. The supplied force and configuration methods do not declare `@Valid`.
- `DeviceController` logs the machine identifier and requested status before calling the device service. `ForceAgentController` does not declare a logger in the supplied source.
- None of the three controllers declares local exception handlers.
- The supplied source does not specify authentication or authorization annotations. Security behavior is therefore expected to be supplied by the surrounding API and security configuration.
- The supplied source does not document idempotency, retry behavior, asynchronous completion, or delivery guarantees. Clients should use the operation response types and hosting-service API contract for those details.

## Deployment Context

OpenFrame OSS Tenant publishes the `openframe-api` service and consumes `com.openframe.oss:openframe-api-service-core` at version `7.0.11`. In the tenant deployment, the API service is exposed through the platform's service and gateway configuration. This module's controller mappings are the application-level routes; any external host, gateway prefix, TLS termination, or authentication gateway is deployment-specific.

The module therefore participates in the following runtime path:

```mermaid
flowchart LR
    External["External API caller"] --> Gateway["API gateway or ingress"]
    Gateway --> Api["openframe-api"]
    Api --> DeviceController["DeviceController"]
    Api --> ForceController["ForceAgentController"]
    Api --> ConfigController["OpenFrameClientConfigurationController"]
    DeviceController --> DeviceService["Device service"]
    ForceController --> ForceService["Force services"]
    ConfigController --> ConfigService["Configuration query service"]
```

The gateway and deployment route definitions are not part of the supplied core component code, so this diagram intentionally stops at the application service boundary.

## Maintenance Guidance

When changing this module, preserve the controller-to-service boundary:

1. Keep HTTP-specific concerns in the controllers, including mappings, path variables, request binding, validation declarations, and status codes.
2. Keep device, client, and tool-agent orchestration in the injected services.
3. Add or update request and response DTO contracts together with their endpoint changes.
4. Treat the `all` operations separately from targeted operations because they delegate to distinct service methods.
5. Preserve the reinstallation flow's mapping of tool-agent and machine identifiers unless the service contract changes.
6. Update deployment or gateway documentation separately when an external route prefix changes; the controller paths alone do not establish the public URL.

## Source And Version Notes

This documentation is based on the three supplied controller components from the OpenFrame OSS Library revision used by the component source links. The tenant's ecosystem data identifies the consumed Maven artifact as `com.openframe.oss:openframe-api-service-core:7.0.11`. DTO fields, service implementations, persistence behavior, and security policies were not included in the supplied component code and are intentionally not expanded here.
