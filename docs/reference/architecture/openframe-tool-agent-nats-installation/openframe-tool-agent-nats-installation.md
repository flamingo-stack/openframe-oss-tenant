# Openframe Tool Agent Nats Installation

## Overview

The Openframe Tool Agent Nats Installation module supplies runtime command-argument preparation for integrated tool agents. Its primary responsibility is to resolve the `${server.registrationSecret}` placeholder in tool installation or management commands before those commands are executed.

The module is delivered by the OpenFrame OSS Library Maven artifact `com.openframe.oss:openframe-tool-agent-nats-installation` at version `7.0.11`. In this tenant repository, it is consumed as part of the service runtime rather than implemented locally.

The module currently contains two collaborating components:

- `ToolCommandParamsResolver` scans command arguments and performs tool-specific placeholder substitution.
- `FleetMdmAgentRegistrationSecretRetriever` obtains the enrollment secret for the `fleetmdm-server` integrated tool from Fleet MDM.

## Architectural Role

The module sits between command construction and tool-specific credential retrieval. Callers provide a tool identifier and a list of command arguments. The resolver preserves ordinary arguments, replaces the supported registration-secret placeholder, and delegates secret retrieval to the first registered retriever matching the tool identifier.

```mermaid
flowchart LR
    Caller["Tool command caller"] --> Resolver["ToolCommandParamsResolver"]
    Resolver --> Match["Match tool identifier"]
    Match --> FleetRetriever["FleetMdmAgentRegistrationSecretRetriever"]
    FleetRetriever --> IntegratedTool["Integrated tool configuration"]
    FleetRetriever --> ToolUrl["Tool API URL"]
    FleetRetriever --> FleetClient["Fleet MDM client"]
    FleetClient --> EnrollSecret["Fleet enrollment secret"]
    EnrollSecret --> Resolver
    Resolver --> PreparedArgs["Prepared command arguments"]
```

## Activation and Configuration

Both components are Spring components guarded by the same condition:

- `openframe.integration.tool.enabled` must be set to `true`.

When the property is not enabled, Spring does not register these components and the module does not participate in command processing.

`FleetMdmAgentRegistrationSecretRetriever` additionally reads:

- `TENANT_ID`, defaulting to an empty value when absent.
- `openframe.fleet.multi-tenancy.enabled`, defaulting to `false`.

During bean initialization, `FleetTenantHeader.validate` checks whether the tenant configuration is valid for the selected multi-tenancy mode. This makes invalid tenant settings fail during startup rather than during a later command execution.

## Command Argument Resolution

`ToolCommandParamsResolver.process` applies the following behavior:

1. If the argument list is `null`, return `null`.
2. Process each argument independently.
3. Preserve `null` arguments as `null`.
4. If an argument contains `${server.registrationSecret}`, replace every occurrence with the secret returned for the supplied tool identifier.
5. Return a new list containing the processed arguments.
6. Return arguments unchanged when they do not contain the placeholder.

The resolver does not parse shell syntax, tokenize arguments, redact values, or alter unrelated strings. Replacement is string-based and occurs within each individual argument.

```mermaid
flowchart TD
    Start["Process command arguments"] --> HasArgs{{"Argument list is null?"}}
    HasArgs -->|"yes"| NullResult["Return null"]
    HasArgs -->|"no"| EachArg["Process each argument"]
    EachArg --> IsNull{{"Argument is null?"}}
    IsNull -->|"yes"| KeepNull["Keep null"]
    IsNull -->|"no"| HasPlaceholder{{"Contains registration-secret placeholder?"}}
    HasPlaceholder -->|"no"| KeepArg["Keep argument unchanged"]
    HasPlaceholder -->|"yes"| Resolve["Resolve secret for tool identifier"]
    Resolve --> Replace["Replace placeholder"]
    KeepNull --> Result["Return processed list"]
    KeepArg --> Result
    Replace --> Result
```

## Fleet MDM Secret Retrieval

`FleetMdmAgentRegistrationSecretRetriever` implements the module's tool-specific secret lookup contract and advertises the fixed tool identifier `fleetmdm-server`.

When asked for a secret, it performs these operations:

1. Load the integrated tool whose key is `fleetmdm-server` through `IntegratedToolService`.
2. Fail if no matching integrated tool is configured.
3. Locate the tool's API URL through `ToolUrlService` using `ToolUrlType.API`.
4. Fail if an API URL is unavailable.
5. Build the API endpoint by combining the URL and port from the configured `ToolUrl`.
6. Read the API key from the integrated tool credentials.
7. Construct a `FleetMdmClient` with the API endpoint, API key, and tenant identifier.
8. Request the Fleet MDM enrollment secret.
9. Log successful retrieval and return the enrollment secret.

Any exception in this sequence is translated into an `InternalException` with `ErrorCode.INTERNAL_ERROR` and the message `Failed to retrieve Fleet MDM enroll secret`. This gives callers a stable application-level failure while retaining the original exception as the cause.

```mermaid
sequenceDiagram
    participant Resolver as "Command resolver"
    participant Retriever as "Fleet secret retriever"
    participant ToolService as "Integrated tool service"
    participant UrlService as "Tool URL service"
    participant Fleet as "Fleet MDM client"

    Resolver->>Retriever: Request secret for fleetmdm-server
    Retriever->>ToolService: Find integrated tool
    ToolService-->>Retriever: Tool configuration
    Retriever->>UrlService: Find API URL
    UrlService-->>Retriever: URL and port
    Retriever->>Fleet: Create client with API key and tenant
    Fleet-->>Retriever: Enrollment secret
    Retriever-->>Resolver: Return secret
```

## Component Responsibilities

### ToolCommandParamsResolver

`ToolCommandParamsResolver` is the orchestration component for command arguments. It receives a list of `ToolAgentRegistrationSecretRetriever` implementations through constructor injection, selects a retriever by exact tool-ID equality, and performs placeholder substitution.

Important properties:

- The retriever collection supports additional tool-specific implementations without changing the resolver.
- Matching uses Apache Commons Lang `StringUtils.equals`, so matching is exact and null-safe.
- No matching retriever produces an `IllegalStateException` identifying the requested tool ID.
- A placeholder-free command does not trigger secret retrieval.

Source: [`ToolCommandParamsResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/ToolCommandParamsResolver.java)

### FleetMdmAgentRegistrationSecretRetriever

`FleetMdmAgentRegistrationSecretRetriever` is the Fleet MDM implementation of the secret-retrieval contract. It bridges OpenFrame's integrated-tool configuration and the Fleet MDM SDK, converting stored tool credentials and URL metadata into an enrollment-secret request.

Its startup validation depends on the tenant-header rules represented by `FleetTenantHeader`. Its runtime lookup depends on the integrated-tool and tool-URL services, while enrollment-secret retrieval depends on `FleetMdmClient`.

Source: [`FleetMdmAgentRegistrationSecretRetriever`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/secretretriver/FleetMdmAgentRegistrationSecretRetriever.java)

## Data and Error Boundaries

The module handles two categories of failure:

- **Configuration or selection failure:** no integrated tool, no API URL, or no matching secret retriever. These failures stop preparation rather than silently producing an incomplete command.
- **Fleet MDM or infrastructure failure:** client construction or enrollment-secret retrieval errors are wrapped as an internal application exception.

Secrets are retrieved only when a command contains the supported placeholder. The resolver itself does not persist the secret or expose a separate caching layer; each placeholder-containing argument processing operation can cause the selected retriever to obtain the current secret.

## Operational Considerations

- Enable `openframe.integration.tool.enabled` before expecting the resolver or Fleet retriever to be available.
- Configure the `fleetmdm-server` integrated tool with an API URL, port, and API key.
- Set `TENANT_ID` when Fleet multi-tenancy requires a tenant header.
- Verify `openframe.fleet.multi-tenancy.enabled` matches the deployment's tenant model.
- Treat enrollment-secret retrieval failures as configuration or connectivity issues at the integrated-tool and Fleet MDM boundary.
- Avoid placing the placeholder in arguments unless the command requires a Fleet enrollment secret, because its presence triggers secret retrieval.

## Component Reference

| Component | Responsibility | Source |
|---|---|---|
| `ToolCommandParamsResolver` | Replace supported registration-secret placeholders in command arguments | [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/ToolCommandParamsResolver.java) |
| `FleetMdmAgentRegistrationSecretRetriever` | Retrieve the Fleet MDM enrollment secret for `fleetmdm-server` | [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-tool-agent-nats-installation/src/main/java/com/openframe/data/service/secretretriver/FleetMdmAgentRegistrationSecretRetriever.java) |

## Dependency Context

The module is part of the OpenFrame OSS Library dependency consumed by Openframe Tool Agent Nats Installation at Maven version `7.0.11`. The tenant service supplies the surrounding runtime and configuration, while the library module supplies the resolver and Fleet-specific implementation documented here.
