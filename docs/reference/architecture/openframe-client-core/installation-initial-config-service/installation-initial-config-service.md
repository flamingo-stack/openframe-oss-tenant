# Installation Initial Config Service

The Installation Initial Config Service module builds the client’s first persisted configuration from installation parameters. It belongs to the `openframe-client` Rust library supplied by the OpenFrame OSS Library and is executed by this repository’s client application.

The service separates installation-time concerns from the broader Initial Configuration Service: it validates command-line input, converts installer values into the persisted `InitialConfiguration` model, resolves the local-mode certificate path when required, and saves the completed configuration.

Source implementation: [installation_initial_config_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/installation_initial_config_service.rs)

## Module Role

Installation Initial Config Service is a small orchestration layer around `InitialConfigurationService`. It does not perform agent registration, authentication, network communication, or service installation itself. Its responsibility ends after a valid `InitialConfiguration` has been persisted.

The module supports two installation modes:

- **Parameterized installation:** installation arguments are supplied and validated immediately.
- **Parameterless installation:** no meaningful arguments are supplied, allowing a later `auth` flow to provide configuration. The module identifies this mode through `InstallConfigParams::is_parameterless`; the actual deferred authentication workflow is owned by other client services.

## Architecture Overview

The implementation has three primary layers:

```mermaid
flowchart TD
    Installer["Installer or CLI"] --> Params["InstallConfigParams"]
    Params --> Service["InstallationInitialConfigService"]
    Service --> Validate["Required-parameter validation"]
    Service --> LocalMode{{"Local mode?"}}
    LocalMode -->|"Yes"| Mkcert["mkcert -CAROOT"]
    Mkcert --> Cert["rootCA.pem validation"]
    Cert --> Model["InitialConfiguration"]
    LocalMode -->|"No"| Model
    Validate --> Model
    Model --> Persistence["InitialConfigurationService.save"]
    Persistence --> ConfigFile["Persisted initial configuration"]
```

`InstallationInitialConfigService` owns orchestration and installation-specific validation. `InitialConfigurationService` owns persistence and the underlying configuration storage location through its `DirectoryManager` dependency.

## Core Components

### InstallConfigParams

`InstallConfigParams` is the input object for an installation configuration build. Its fields are:

| Field | Type | Purpose |
| --- | --- | --- |
| `server_url` | `Option<String>` | Server host or URL used as `InitialConfiguration.server_host`. Required for parameterized installation. |
| `initial_key` | `Option<String>` | Initial enrollment or bootstrap key. Required for parameterized installation. |
| `log_key` | `Option<String>` | Optional key used for log-related integration. Blank values become an empty string. |
| `org_id` | `Option<String>` | Organization identifier. Required for parameterized installation. |
| `user_id` | `Option<String>` | Optional user identifier. Missing values become an empty string. |
| `local_mode` | `bool` | Enables local-mode certificate discovery and is persisted in the configuration. |
| `tags` | `Vec<String>` | Device tags supplied by the installer and converted with `DeviceTag::parse_from_cli`. |
| `remote_access_mode` | `Option<RemoteAccessMode>` | Optional remote-access mode converted to its wire representation before persistence. |

The structure derives `Clone` and `Debug`, allowing it to be passed through installation orchestration and inspected in diagnostics without exposing additional behavior.

### InstallationInitialConfigService

`InstallationInitialConfigService` contains one dependency:

```rust
pub struct InstallationInitialConfigService {
    initial_service: InitialConfigurationService,
}
```

The dependency is created by `InstallationInitialConfigService::new`, which accepts a `DirectoryManager`. Initialization errors are annotated with `Failed to initialize initial configuration service`, preserving the lower-level cause while identifying the installation context.

### new

`new(directory_manager: DirectoryManager) -> Result<Self>` constructs the service and initializes the underlying `InitialConfigurationService`.

This constructor establishes the storage context before any installer arguments are processed. If the underlying service cannot be initialized, no partially constructed installation service is returned.

### is_parameterless

`InstallConfigParams::is_parameterless(&self) -> bool` returns `true` only when all of the following are true:

- `server_url`, `initial_key`, `log_key`, `org_id`, and `user_id` are absent or contain only whitespace.
- `local_mode` is disabled.
- `tags` is empty.
- `remote_access_mode` is absent.

Whitespace-only optional strings are treated as blank through an internal helper. The test is deliberately all-or-nothing: supplying even one meaningful or partial installation argument makes the request parameterized. This prevents malformed partial commands from being silently treated as deferred configuration.

### build_and_save

`build_and_save(&self, params: InstallConfigParams) -> Result<()>` validates, transforms, optionally enriches, and persists the installation configuration.

The method requires nonblank values for `server_url`, `initial_key`, and `org_id`. It rejects missing or whitespace-only values with the following errors:

- `serverUrl is required`
- `initialKey is required`
- `orgId is required`

Optional strings are normalized as follows:

- A blank `log_key` becomes an empty string.
- A missing `user_id` becomes an empty string.
- `tags` are parsed into the model representation by `DeviceTag::parse_from_cli`.
- `remote_access_mode` is converted using `RemoteAccessMode::wire_name`.
- Other `InitialConfiguration` fields use their `Default` values.

## Configuration Build Flow

```mermaid
sequenceDiagram
    participant Installer
    participant Service as Installation Initial Config Service
    participant Mkcert
    participant Initial as Initial Configuration Service
    Installer->>Service: build_and_save(params)
    Service->>Service: Validate server URL, initial key, and organization ID
    Service->>Service: Normalize optional fields and build configuration
    alt local mode enabled
        Service->>Mkcert: Execute mkcert -CAROOT
        Mkcert-->>Service: CAROOT path or process error
        Service->>Service: Check rootCA.pem exists
    else local mode disabled
        Service->>Service: Skip certificate discovery
    end
    Service->>Initial: save(configuration)
    Initial-->>Service: Persisted or storage error
    Service-->>Installer: Success or contextual error
```

## Local Mode Certificate Handling

Local mode is the only path that invokes an external process. When `local_mode` is `true`, `build_and_save` executes `mkcert -CAROOT` and uses its standard output as the certificate root directory.

The certificate resolution sequence is:

1. Run `mkcert -CAROOT`.
2. Fail if the process cannot be started.
3. Fail if the process exits unsuccessfully, including the command status and standard error in the error message.
4. Trim standard output and fail if it is empty.
5. Append `rootCA.pem` to the returned directory.
6. Fail if the resulting certificate file does not exist.
7. Store the resulting path in `InitialConfiguration.local_ca_cert_path`.

When local mode is disabled, certificate discovery is explicitly skipped and no `mkcert` process is started. This avoids making a local development tool a requirement for ordinary installations.

## Validation And Error Boundaries

The module has distinct validation boundaries:

| Boundary | Failure condition | Result |
| --- | --- | --- |
| Parameter validation | Required value is absent or blank | Immediate error before configuration construction completes |
| Local-mode process launch | `mkcert` cannot be executed | Contextual process-execution error |
| Local-mode process result | `mkcert -CAROOT` exits unsuccessfully | Error containing status and standard error |
| Local-mode output | Command returns an empty path | Explicit empty-output error |
| Certificate lookup | `rootCA.pem` is absent | Error naming the expected certificate path |
| Persistence | Initial configuration cannot be saved | Error contextualized as failure to save initial configuration |

The method returns `Result<()>`; it does not silently downgrade invalid input, ignore certificate failures in local mode, or report success before persistence succeeds.

## Data Transformation

The transformation from installation arguments to persisted configuration is intentionally direct:

```mermaid
flowchart LR
    Input["InstallConfigParams"] --> Required["server_url, initial_key, org_id"]
    Input --> Optional["log_key, user_id, local_mode"]
    Input --> Tags["tags"]
    Input --> Access["remote_access_mode"]
    Required --> Config["InitialConfiguration"]
    Optional --> Config
    Tags --> Parse["DeviceTag::parse_from_cli"]
    Parse --> Config
    Access --> Wire["RemoteAccessMode::wire_name"]
    Wire --> Config
    Config --> Save["InitialConfigurationService::save"]
```

The server URL is stored in the model field named `server_host`. This is a field mapping rather than a URL normalization step: the implementation does not parse, rewrite, or otherwise validate URL syntax in this module.

## Relationship To The Client Installation Lifecycle

Installation Initial Config Service is normally positioned after installer arguments have been collected and before the client begins operations that require persisted configuration. Its output provides the initial state consumed by the client’s configuration and authentication services.

A parameterless invocation is recognized separately from configuration persistence:

```mermaid
stateDiagram-v2
    [*] --> ArgumentsReceived
    ArgumentsReceived --> DeferredAuth : no meaningful arguments
    ArgumentsReceived --> ParameterValidation : any argument supplied
    ParameterValidation --> BuildConfiguration : required values present
    ParameterValidation --> Failed : required value missing
    BuildConfiguration --> LocalCertificateResolution : local mode enabled
    BuildConfiguration --> Persisting : local mode disabled
    LocalCertificateResolution --> Persisting : certificate found
    LocalCertificateResolution --> Failed : command or certificate error
    Persisting --> Ready : save succeeds
    Persisting --> Failed : save fails
    DeferredAuth --> [*]
    Ready --> [*]
    Failed --> [*]
```

`is_parameterless` only classifies the invocation. It does not call authentication or write a configuration. The subsequent deferred flow must be coordinated by the client’s authentication and initial-configuration services.

## Persistence And Ownership

The module delegates storage to `InitialConfigurationService::save`. This keeps file paths, directory handling, and persistence semantics outside the installation-specific code. The `DirectoryManager` passed to `new` determines the storage context used by the underlying service.

The service therefore has the following ownership split:

- **Installation Initial Config Service:** input validation, field mapping, tag and remote-access conversion, local certificate discovery, and error context.
- **Initial Configuration Service:** configuration storage and retrieval concerns.
- **Directory Manager:** platform-aware directory resolution and management.
- **DeviceTag:** parsing installer tag input.
- **RemoteAccessMode:** conversion to the wire representation expected by persisted configuration.

## Operational Considerations

- A partial installation command is treated as an error rather than as a parameterless installation.
- Local mode requires `mkcert` to be available on the installation host and requires its `rootCA.pem` file to exist.
- The module checks certificate-file existence but does not inspect certificate contents.
- The module does not validate URL syntax, key formats, organization-ID format, or tag semantics beyond delegating tag parsing.
- Configuration is saved only after all required validation and local-mode checks pass.
- Errors are returned to the caller with contextual messages and are not logged as successful installation events.

## Testing Scope

The source file declares a dedicated test module in `installation_initial_config_service_tests.rs`. Based on the public behavior of the implementation, useful tests should cover:

- Classification of completely empty parameters as parameterless.
- Treatment of whitespace-only optional strings as blank.
- Classification of partial parameters as parameterized.
- Rejection of missing or blank server URL, initial key, and organization ID.
- Normalization of optional fields and conversion of tags and remote-access mode.
- Skipping `mkcert` when local mode is disabled.
- Handling of command-launch, command-status, empty-output, and missing-certificate failures in local mode.
- Successful persistence after all checks pass.

The implementation’s test module is part of the upstream OpenFrame OSS Library source linked above; this repository consumes the resulting client artifact rather than defining the Rust source locally.

## Summary

Installation Initial Config Service is the installation boundary for the OpenFrame client’s initial persisted state. It converts installer input into a validated `InitialConfiguration`, performs the extra certificate discovery required by local mode, and delegates durable storage to `InitialConfigurationService`. Its strict distinction between parameterless and partial installations prevents malformed commands from being deferred silently, while its contextual errors make failures actionable for installation tooling and operators.
