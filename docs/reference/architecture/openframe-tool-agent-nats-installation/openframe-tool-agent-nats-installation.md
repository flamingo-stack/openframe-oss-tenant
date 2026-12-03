# Openframe Tool Agent Nats Installation

## Purpose

The Openframe Tool Agent Nats Installation module supplies the runtime integration needed to resolve tool-installation command arguments that contain a Fleet MDM registration-secret placeholder. It is delivered by the OpenFrame OSS Library as the Maven artifact `com.openframe.oss:openframe-tool-agent-nats-installation` at version `7.0.11` and is consumed by this repository's service applications through the shared tool-integration layer.

The module has two responsibilities:

- `ToolCommandParamsResolver` scans command arguments and replaces the supported registration-secret placeholder when tool integration is enabled.
- `FleetMdmAgentRegistrationSecretRetriever` obtains the Fleet MDM enrollment secret for the `fleetmdm-server` tool from the configured integrated-tool credentials and API URL.

The implementation is deliberately provider-oriented: the resolver depends on the `ToolAgentRegistrationSecretRetriever` contract and selects a provider by tool ID, while the Fleet MDM class supplies the provider-specific behavior.

## Module Scope

The module is conditional. Both components are registered only when the Spring property `openframe.integration.tool.enabled` is set to `true`.

The module does not itself define a public HTTP endpoint, persistence repository, NATS subject, or command executor. Instead, it participates in the command-installation path assembled by the client and service components from the OpenFrame OSS Library. The resulting argument list is returned to the caller, which remains responsible for executing or dispatching the command.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Tool Installation Caller"] --> Resolver["ToolCommandParamsResolver"]
    Resolver --> Match["Match registration-secret placeholder"]
    Match --> Provider["ToolAgentRegistrationSecretRetriever"]
    Provider --> Fleet["FleetMdmAgentRegistrationSecretRetriever"]
    Fleet --> Integrated["IntegratedToolService"]
    Fleet --> Urls["ToolUrlService"]
    Integrated --> Credentials["Fleet MDM API credentials"]
    Urls --> ApiUrl["Fleet MDM API URL"]
    Fleet --> Client["FleetMdmClient"]
    Client --> Secret["Fleet MDM enrollment secret"]
    Secret --> Resolver
    Resolver --> Args["Resolved command arguments"]
```

At application startup, Spring creates the provider and resolver only when tool integration is active. The Fleet MDM provider also validates tenant configuration during its post-construction phase. During command processing, the resolver performs lazy secret retrieval: no Fleet MDM call is made when the argument list has no placeholder.

## Runtime Flow

```mermaid
sequenceDiagram
    participant Caller as "Command installation caller"
    participant Resolver as "ToolCommandParamsResolver"
    participant Provider as "Fleet MDM secret retriever"
    participant Tools as "Integrated tool services"
    participant Fleet as "FleetMdmClient"

    Caller->>Resolver: process(toolId, commandArgs)
    alt command arguments are null
        Resolver-->>Caller: null
    else arguments are present
        Resolver->>Resolver: Process each argument
        alt argument has no placeholder
            Resolver-->>Resolver: Keep argument unchanged
        else argument contains the placeholder
            Resolver->>Provider: Select provider by tool ID
            Provider->>Tools: Load integrated tool and API URL
            Provider->>Fleet: Request enrollment secret
            Fleet-->>Provider: Enrollment secret
            Provider-->>Resolver: Secret
            Resolver-->>Resolver: Replace placeholder
        end
        Resolver-->>Caller: Resolved argument list
    end
```

## Components

### ToolCommandParamsResolver

Source: [ToolCommandParamsResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/ToolCommandParamsResolver.java)

`ToolCommandParamsResolver` is a Spring component with constructor-injected secret retrievers. Its public operation is:

```java
List<String> process(String toolId, List<String> commandArgs)
```

Its behavior is:

1. Return `null` immediately when `commandArgs` is `null`.
2. Map every argument through the private argument-processing function.
3. Preserve `null` elements in the argument list.
4. Detect the literal placeholder `${server.registrationSecret}`.
5. For matching arguments, select the first retriever whose `getToolId()` equals the supplied `toolId`.
6. Replace every occurrence of the placeholder with the selected retriever's secret.
7. Return a new list produced by the stream operation.

Arguments without the placeholder are returned unchanged. The resolver does not trim, parse, normalize, or otherwise rewrite command arguments.

If a placeholder is present but no retriever matches the tool ID, the resolver throws `IllegalStateException`. This makes unsupported tool IDs fail explicitly instead of silently producing an unusable installation command.

### FleetMdmAgentRegistrationSecretRetriever

Source: [FleetMdmAgentRegistrationSecretRetriever.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/secretretriver/FleetMdmAgentRegistrationSecretRetriever.java)

`FleetMdmAgentRegistrationSecretRetriever` implements the provider contract for the fixed tool ID `fleetmdm-server`. It collaborates with:

- `IntegratedToolService`, to find the integrated Fleet MDM tool and obtain its API-key credential.
- `ToolUrlService`, to find the tool's API URL.
- `FleetMdmClient`, from the Fleet MDM SDK, to request the enrollment secret.
- `FleetTenantHeader`, to validate tenant-related configuration.

The provider reads two settings:

| Property | Default | Role |
| --- | --- | --- |
| `TENANT_ID` | Empty string | Tenant identifier passed to Fleet MDM and used for multi-tenant validation. |
| `openframe.fleet.multi-tenancy.enabled` | `false` | Controls whether Fleet tenant-header validation is required. |

At startup, `validateTenantConfig()` invokes `FleetTenantHeader.validate(...)`. A configuration problem therefore fails during bean initialization rather than waiting for the first installation request.

When `getSecret()` is called, the provider:

1. Looks up the integrated tool using the key `fleetmdm-server`.
2. Requires an API URL for that tool.
3. Builds the API address by concatenating the URL and port with a colon.
4. Reads the API key from the integrated tool credentials.
5. Constructs `FleetMdmClient` with the API address, API key, and tenant ID.
6. Calls `getEnrollSecret()`.
7. Logs successful retrieval and returns the enrollment secret.

Any exception in this sequence is wrapped in `InternalException` with `ErrorCode.INTERNAL_ERROR` and the message `Failed to retrieve Fleet MDM enroll secret`. The original exception is retained as the cause.

## Dependency Relationships

```mermaid
flowchart TD
    Config["openframe.integration.tool.enabled=true"] --> Beans["Spring component registration"]
    Beans --> Resolver["ToolCommandParamsResolver"]
    Beans --> Retriever["FleetMdmAgentRegistrationSecretRetriever"]
    Retriever --> Contract["ToolAgentRegistrationSecretRetriever contract"]
    Retriever --> IntegratedTool["IntegratedToolService"]
    Retriever --> ToolUrl["ToolUrlService"]
    Retriever --> FleetSdk["FleetMdmClient and FleetTenantHeader"]
    Resolver --> Contract
```

The repository's ecosystem metadata records the Fleet MDM SDK as an upstream dependency of the OpenFrame OSS Library, while this module is consumed from that library at version `7.0.11`. The module therefore relies on the library's domain services and on the Fleet MDM SDK rather than implementing tool storage or Fleet API communication locally.

## Configuration And Activation

The feature is active only when the following condition is satisfied:

```yaml
openframe:
  integration:
    tool:
      enabled: true
```

When the condition is false or absent, Spring does not create either module component. When enabled, deployments using Fleet MDM should also provide the tenant settings expected by the Fleet integration:

```yaml
TENANT_ID: "tenant identifier"
openframe:
  fleet:
    multi-tenancy:
      enabled: false
```

The exact value of `openframe.fleet.multi-tenancy.enabled` must reflect the Fleet deployment mode. The provider delegates validation to `FleetTenantHeader`; it does not define an alternate validation policy.

## Placeholder Contract

The supported placeholder is the exact string `${server.registrationSecret}`. It can occur inside a larger argument, and every occurrence in a matching argument is replaced. For example, the following is a conceptual command-argument transformation:

```text
Input argument:  --enroll-secret=${server.registrationSecret}
Output argument: --enroll-secret=<Fleet MDM enrollment secret>
```

The secret is resolved only if the placeholder occurs. This avoids unnecessary Fleet MDM calls for ordinary arguments and keeps non-secret command arguments unchanged.

## Error Handling And Operational Behavior

| Condition | Result |
| --- | --- |
| `commandArgs` is `null` | `process` returns `null`. |
| An argument is `null` | The corresponding mapped value remains `null`. |
| No placeholder is present | The argument is returned unchanged and no secret lookup occurs. |
| Placeholder is present with an unsupported tool ID | `IllegalStateException` is thrown by the resolver. |
| Integrated Fleet MDM tool is missing | Provider failure is wrapped as `InternalException`. |
| Fleet MDM API URL is missing | Provider failure is wrapped as `InternalException`. |
| Fleet MDM credentials or API request fails | Provider failure is wrapped as `InternalException` with the original cause. |
| Tenant configuration is invalid | Startup validation fails through `FleetTenantHeader.validate`. |

The implementation logs only successful enrollment-secret retrieval. The secret itself is returned to the command-processing path but is not included in the success log message.

## Security Considerations

- The enrollment secret is fetched on demand rather than stored by this module.
- The provider obtains the Fleet API key from the integrated tool credential model.
- Secret retrieval is restricted to arguments containing the known placeholder.
- Tool selection is based on an exact tool-ID comparison, preventing a provider from being selected for a different tool identifier.
- Callers should avoid logging the resolved argument list because it can contain the enrollment secret after substitution.
- Failures preserve the underlying exception as a cause, so operational diagnostics should be handled without exposing credentials or resolved command arguments.

## Extension Model

The resolver supports additional tool integrations through the `ToolAgentRegistrationSecretRetriever` abstraction. A new provider must supply a tool ID and a secret implementation, then be registered as a Spring component under the same activation condition or an appropriately narrower condition. The resolver will select the first provider whose tool ID exactly matches the requested ID.

Because selection uses the first matching provider, each tool ID should have one authoritative retriever. If multiple providers intentionally support one ID, their Spring ordering must be made deterministic by the surrounding application configuration.

## Integration Boundaries

The module sits between tool-command preparation and external tool credential retrieval:

- Upstream callers provide a tool ID and command-argument list.
- OpenFrame tool services provide the integrated tool record, credential, and API URL.
- The Fleet MDM SDK performs the enrollment-secret request.
- Downstream command execution receives the transformed argument list.

NATS is part of the broader OpenFrame tool-agent installation and client ecosystem, but the two components documented here do not directly create NATS connections or publish messages. Their responsibility is limited to resolving a registration secret before a tool command is executed or dispatched.

## Source And Version Reference

This module is assembled from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-tool-agent-nats-installation:7.0.11`. The source links above point to the exact library commit represented by the supplied component metadata. Repository delivery, service packaging, and deployment configuration remain responsibilities of the OpenFrame OSS Tenant applications that consume the library.
