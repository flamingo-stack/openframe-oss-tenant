# Openframe Tool Agent Nats Installation

## Overview

The Openframe Tool Agent Nats Installation module supplies the runtime support needed to inject a Fleet MDM agent registration secret into tool-installation command arguments. It is delivered by the OpenFrame OSS Library as the Maven artifact `com.openframe.oss:openframe-tool-agent-nats-installation`, pinned by this repository at version `7.0.11`.

The module is activated only when `openframe.integration.tool.enabled` is set to `true`. Its primary flow is deliberately small:

1. A tool command contains the placeholder `${server.registrationSecret}`.
2. `ToolCommandParamsResolver` identifies the placeholder while processing command arguments.
3. A registered `ToolAgentRegistrationSecretRetriever` matching the tool ID supplies the secret.
4. `FleetMdmAgentRegistrationSecretRetriever` obtains the Fleet MDM enroll secret through the configured integrated-tool API credentials.
5. The resolved argument list is passed back to the tool-installation workflow.

The module does not persist the secret or expose a standalone endpoint. It resolves the value on demand when a command argument requires it.

## Module Position

The module is assembled into the tenant services from the OpenFrame OSS Library. It connects tool command preparation with the integrated-tool configuration and the Fleet MDM SDK.

```mermaid
flowchart LR
    CommandFlow["Tool Installation Command Flow"] --> Resolver["Tool Command Params Resolver"]
    Resolver --> Retriever["Tool Agent Registration Secret Retriever"]
    Retriever --> IntegratedTool["Integrated Tool Configuration"]
    IntegratedTool --> ToolUrl["Fleet MDM API URL"]
    IntegratedTool --> Credentials["Fleet MDM API Credentials"]
    Retriever --> FleetClient["Fleet MDM Client"]
    FleetClient --> EnrollSecret["Fleet MDM Enroll Secret"]
    EnrollSecret --> Resolver
    Resolver --> ResolvedArgs["Resolved Command Arguments"]
```

## Architecture Overview

The module has two functional layers:

- **Command argument resolution** is handled by `ToolCommandParamsResolver`. It preserves the argument list shape, leaves unrelated arguments unchanged, and delegates secret lookup by tool ID.
- **Fleet MDM secret retrieval** is handled by `FleetMdmAgentRegistrationSecretRetriever`. It adapts the integrated-tool model and URL services to the Fleet MDM client API, then returns the enroll secret.

Both components are Spring components and are guarded by the same property condition. When tool integration is disabled, neither component is registered by Spring Boot auto-configuration.

```mermaid
flowchart TD
    Enabled["openframe.integration.tool.enabled = true"] --> Spring["Spring Component Registration"]
    Spring --> Resolver["ToolCommandParamsResolver"]
    Spring --> FleetRetriever["FleetMdmAgentRegistrationSecretRetriever"]
    Resolver --> RetrieverList["Retriever List"]
    RetrieverList --> FleetRetriever
    FleetRetriever --> ToolServices["IntegratedToolService and ToolUrlService"]
    ToolServices --> FleetApi["Fleet MDM API"]
```

## Command Argument Resolution

`ToolCommandParamsResolver` exposes `process(String toolId, List<String> commandArgs)`. Its behavior is:

- A `null` argument list produces `null`.
- Each non-null argument is examined independently.
- Arguments without `${server.registrationSecret}` are returned unchanged.
- A null element remains null.
- Arguments containing the placeholder have every occurrence replaced with the secret returned by the matching retriever.
- Retriever selection uses exact tool-ID equality.
- If no suitable retriever exists, the resolver throws `IllegalStateException`.

The resolver receives a list of `ToolAgentRegistrationSecretRetriever` implementations rather than depending directly on Fleet MDM. This allows additional integrated tools to provide their own secret retrievers without changing the argument-processing algorithm.

```mermaid
flowchart TD
    Start["Process Command Arguments"] --> HasArgs{{"Argument List Present?"}}
    HasArgs -->|"No"| NullResult["Return null"]
    HasArgs -->|"Yes"| Iterate["Process Each Argument"]
    Iterate --> NullArg{{"Argument Is Null?"}}
    NullArg -->|"Yes"| KeepNull["Keep Null"]
    NullArg -->|"No"| Placeholder{{"Contains Registration Placeholder?"}}
    Placeholder -->|"No"| KeepOriginal["Keep Original Argument"]
    Placeholder -->|"Yes"| Select["Select Retriever by Tool ID"]
    Select --> Found{{"Matching Retriever Found?"}}
    Found -->|"No"| Failure["Throw IllegalStateException"]
    Found -->|"Yes"| Secret["Retrieve Secret"]
    Secret --> Replace["Replace Placeholder"]
    KeepNull --> Complete["Return Resolved List"]
    KeepOriginal --> Complete
    Replace --> Complete
```

## Fleet MDM Secret Retrieval

`FleetMdmAgentRegistrationSecretRetriever` implements the `ToolAgentRegistrationSecretRetriever` contract for the fixed tool ID `fleetmdm-server`.

When `getSecret()` is called, it performs the following operations:

1. Looks up the integrated tool with key `fleetmdm-server` through `IntegratedToolService`.
2. Fails if the integrated tool is not configured.
3. Resolves the integrated tool's API URL through `ToolUrlService` using `ToolUrlType.API`.
4. Builds the API address by combining the URL and port stored in the tool URL configuration.
5. Reads the API key from the integrated tool credentials.
6. Creates a `FleetMdmClient` with the API address, API key, and tenant ID.
7. Calls `getEnrollSecret()` on the Fleet MDM client.
8. Logs successful retrieval and returns the enroll secret.

Any exception in this sequence is converted into an `InternalException` with `ErrorCode.INTERNAL_ERROR` and the message `Failed to retrieve Fleet MDM enroll secret`. This gives callers a consistent internal-failure boundary while retaining the original exception as the cause.

```mermaid
sequenceDiagram
    participant Resolver as "Tool Command Params Resolver"
    participant Retriever as "Fleet MDM Secret Retriever"
    participant Tools as "Integrated Tool Service"
    participant URLs as "Tool URL Service"
    participant Fleet as "Fleet MDM Client"

    Resolver->>Retriever: getSecret()
    Retriever->>Tools: getToolByKey(fleetmdm-server)
    Tools-->>Retriever: Integrated tool and credentials
    Retriever->>URLs: getUrlByToolType(API)
    URLs-->>Retriever: API URL and port
    Retriever->>Fleet: Construct client with URL, API key, tenant ID
    Fleet-->>Retriever: getEnrollSecret()
    Retriever-->>Resolver: Enroll secret
```

## Tenant Configuration

The Fleet MDM retriever reads two environment-backed settings:

- `TENANT_ID`, defaulting to an empty string when absent.
- `openframe.fleet.multi-tenancy.enabled`, defaulting to `false`.

During `@PostConstruct`, it calls `FleetTenantHeader.validate(fleetMultiTenancyEnabled, tenantId)`. Consequently, tenant configuration is validated when the Spring component is initialized rather than waiting for the first command that requires a secret.

The exact validation rules belong to the Fleet MDM SDK. Operationally, deployments should configure `TENANT_ID` consistently with the multi-tenancy setting and with the tenant expected by the Fleet MDM API.

## Configuration and Activation

The module is conditional on:

```yaml
openframe:
  integration:
    tool:
      enabled: true
```

The Fleet MDM retriever additionally uses:

```yaml
openframe:
  fleet:
    multi-tenancy:
      enabled: false
```

Environment configuration may provide the tenant identifier:

```bash
export TENANT_ID="tenant-example"
```

The command placeholder is a literal token intended for tool command arguments:

```text
${server.registrationSecret}
```

The placeholder should be supplied only where a tool installation command requires the Fleet MDM registration secret. Arguments that do not contain it are not modified.

## Dependencies and Integration Boundaries

The module depends on the following runtime abstractions:

- `ToolAgentRegistrationSecretRetriever`, which defines the tool-ID and secret-retrieval contract.
- `IntegratedToolService`, which provides the configured integrated tool and its credentials.
- `ToolUrlService`, which resolves the API endpoint for an integrated tool.
- `IntegratedTool`, `ToolUrl`, and `ToolUrlType`, which represent the persisted tool configuration.
- `FleetMdmClient` and `FleetTenantHeader`, supplied by the Fleet MDM SDK.
- Spring Boot conditional configuration and component scanning.

This repository consumes the module from the OpenFrame OSS Library at version `7.0.11`. The Fleet MDM client implementation is therefore an upstream library concern; this module is responsible for constructing it with tenant, URL, and credential data and handling the resulting secret.

## Failure Modes

| Condition | Result |
|---|---|
| Tool integration is disabled | The module's Spring components are not registered. |
| Command argument list is null | `ToolCommandParamsResolver.process` returns null. |
| An individual argument is null | The null element remains null. |
| No registration placeholder is present | The argument is returned unchanged. |
| No retriever matches the tool ID | `IllegalStateException` is thrown. |
| Fleet MDM tool configuration is missing | Retrieval fails and is wrapped as `InternalException`. |
| Fleet MDM API URL is missing | Retrieval fails and is wrapped as `InternalException`. |
| Fleet MDM credentials or API call fails | Retrieval fails and is wrapped as `InternalException`. |
| Tenant configuration is invalid | Component initialization fails through `FleetTenantHeader.validate`. |

## Security Considerations

The registration secret is inserted into command arguments only when the explicit placeholder is present. The resolver does not log command arguments or the resolved secret. The retriever logs only successful retrieval, not the secret value.

The API key is read from the integrated tool credential model and passed to the Fleet MDM client. Deployments should protect integrated-tool credentials, avoid enabling verbose request logging around this flow, and ensure that command execution does not persist resolved arguments in insecure logs or telemetry.

## Extension Model

To support another tool-specific registration secret, an implementation can follow the `ToolAgentRegistrationSecretRetriever` contract and be included in the injected retriever list. The implementation should:

1. Return the exact tool ID it supports from `getToolId()`.
2. Retrieve the secret from the appropriate integrated-tool or external service.
3. Apply its own configuration validation during initialization where necessary.
4. Avoid logging secret values.

`ToolCommandParamsResolver` will select the implementation by exact tool-ID match. This keeps tool-specific integrations isolated from generic placeholder processing.

## Source Components

The implementation is provided by the OpenFrame OSS Library:

- [`ToolCommandParamsResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/ToolCommandParamsResolver.java)
- [`FleetMdmAgentRegistrationSecretRetriever`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/secretretriver/FleetMdmAgentRegistrationSecretRetriever.java)

## Summary

Openframe Tool Agent Nats Installation provides a conditional, extensible bridge between tool command preparation and Fleet MDM enrollment. Its generic resolver performs placeholder substitution, while the Fleet MDM retriever resolves the matching registration secret from integrated-tool configuration and the Fleet MDM API. Tenant validation, exact tool-ID matching, and exception wrapping define the module's primary operational boundaries.
