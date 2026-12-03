# Installation Initial Config Service

The Installation Initial Config Service prepares the OpenFrame client’s initial configuration during installation. It converts installer arguments into an `InitialConfiguration` model, performs the extra certificate discovery required for local mode, and persists the result through the shared Initial Configuration Service.

The implementation is provided by the OpenFrame OSS Library and consumed at runtime by the OpenFrame client in OpenFrame OSS Tenant. Its source is [`installation_initial_config_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/installation_initial_config_service.rs).

## Responsibilities

The Installation Initial Config Service has four focused responsibilities:

1. Accept installation-time values through `InstallConfigParams`.
2. Distinguish a truly parameterless installation from an installation with incomplete or malformed arguments.
3. Validate the required values and construct an `InitialConfiguration`.
4. Resolve and persist the local CA certificate path when local mode is enabled.

It does not authenticate the agent, register the device, refresh tokens, or establish runtime messaging connections. Those concerns belong to the client’s authentication, registration, configuration, and connection services.

## Position in the Client

The module sits between the installation command flow and the persistent initial-configuration service. The installation command supplies `InstallConfigParams`; this module transforms those values and delegates storage to `InitialConfigurationService`.

```mermaid
flowchart LR
    Installer["Installation Command"] --> Params["InstallConfigParams"]
    Params --> Service["Installation Initial Config Service"]
    Service --> Model["InitialConfiguration"]
    Service --> Mkcert["mkcert -CAROOT"]
    Service --> Persistence["Initial Configuration Service"]
    Persistence --> ConfigStore["Persisted Initial Configuration"]
```

The module is part of the `openframe-client-core` area of the OpenFrame client library. The tenant repository consumes the library artifact `openframe_agent_lib` from OpenFrame OSS Library; the supplied implementation is therefore library code assembled into the tenant’s client runtime rather than a local Java service.

## Architecture

### Main Components

| Component | Role |
|---|---|
| `InstallConfigParams` | Carries optional installer arguments and mode flags. |
| `InstallConfigParams::is_parameterless` | Detects the no-argument installation form. |
| `InstallationInitialConfigService` | Coordinates validation, model construction, local CA discovery, and persistence. |
| `InstallationInitialConfigService::new` | Creates the service with a configured `DirectoryManager`. |
| `InstallationInitialConfigService::build_and_save` | Builds and saves an `InitialConfiguration`. |
| `InitialConfiguration` | Stores the normalized configuration consumed by later client services. |
| `InitialConfigurationService` | Owns the persistence operation invoked by `build_and_save`. |
| `DeviceTag::parse_from_cli` | Converts command-line tag values into the model’s tag representation. |
| `RemoteAccessMode::wire_name` | Converts the remote-access enum into its persisted wire representation. |
| `mkcert` | External command used only to locate the local development CA in local mode. |

### Dependency Relationships

```mermaid
flowchart TD
    DirectoryManager["Directory Manager"] --> Constructor["Installation Initial Config Service::new"]
    Constructor --> InitialService["Initial Configuration Service"]
    Params["Install Config Params"] --> Parameterless["is_parameterless"]
    Params --> Build["build_and_save"]
    Build --> DeviceTag["Device Tag Parsing"]
    Build --> RemoteMode["Remote Access Mode Conversion"]
    Build --> LocalBranch{{"Local Mode Enabled?"}}
    LocalBranch -->|"Yes"| Mkcert["mkcert -CAROOT"]
    LocalBranch -->|"No"| Save["Save Initial Configuration"]
    Mkcert --> Certificate["rootCA.pem"]
    Certificate --> Save
    InitialService --> Save
```

## Data Model

### InstallConfigParams

`InstallConfigParams` is a cloneable parameter object containing the values supplied by the installer:

| Field | Type | Processing |
|---|---|---|
| `server_url` | `Option<String>` | Required; trimmed-empty values are rejected. Stored as `server_host`. |
| `initial_key` | `Option<String>` | Required; trimmed-empty values are rejected. |
| `log_key` | `Option<String>` | Optional; blank or absent values become an empty string. |
| `org_id` | `Option<String>` | Required; trimmed-empty values are rejected. |
| `user_id` | `Option<String>` | Optional; absent values become an empty string. |
| `local_mode` | `bool` | Selects local CA discovery and is copied to the configuration. |
| `tags` | `Vec<String>` | Converted with `DeviceTag::parse_from_cli`. |
| `remote_access_mode` | `Option<RemoteAccessMode>` | Converted with `RemoteAccessMode::wire_name` when present. |

The remaining fields of `InitialConfiguration` are initialized with their default values. This keeps installation-specific input limited to the values this module is responsible for producing.

### InitialConfiguration

`build_and_save` creates an `InitialConfiguration` with the following explicit values:

- `server_host` receives the validated server URL.
- `initial_key` receives the validated initial key.
- `log_key` receives the supplied nonblank log key or an empty string.
- `org_id` receives the validated organization identifier.
- `user_id` receives the supplied user identifier or an empty string.
- `local_mode` receives the installer’s mode flag.
- `tags` receives the parsed device tags.
- `remote_access_mode` receives the enum’s wire name when configured.
- `local_ca_cert_path` is populated only after successful local-mode CA discovery.
- All other fields use `InitialConfiguration::default`.

## Parameterless Installation Detection

`InstallConfigParams::is_parameterless` identifies the special two-step installation flow in which no installation arguments are supplied and configuration arrives later through the client’s authentication flow.

A parameter set is parameterless only when all of the following are true:

- Every optional string is absent or contains only whitespace.
- `local_mode` is disabled.
- The tags collection is empty.
- No remote-access mode is selected.

The check deliberately treats any supplied value as parameterized input. A partial set of arguments is not considered parameterless. This prevents an incomplete command from being silently deferred as though it were an intentional two-step installation.

```mermaid
flowchart TD
    Start["Inspect Installation Parameters"] --> Strings["Check Optional Strings"]
    Strings --> Mode["Check Local Mode"]
    Mode --> Tags["Check Tags"]
    Tags --> Access["Check Remote Access Mode"]
    Access --> Decision{{"All Values Blank or Disabled?"}}
    Decision -->|"Yes"| Parameterless["Parameterless Installation"]
    Decision -->|"No"| Parameterized["Parameterized Installation"]
```

`is_parameterless` does not validate whether a parameterized installation is complete. Completeness validation is performed later by `build_and_save`.

## Construction

`InstallationInitialConfigService::new` accepts a `DirectoryManager` and uses it to construct `InitialConfigurationService`. If that dependency cannot be initialized, construction fails with the context message `Failed to initialize initial configuration service`.

This design keeps directory and persistence concerns behind the existing configuration service. The installation component does not need to know the concrete path or file format used to store the initial configuration.

## Build And Save Flow

`build_and_save` follows a fail-fast sequence:

1. Validate `server_url`.
2. Validate `initial_key`.
3. Validate `org_id`.
4. Normalize optional values and convert tags and remote-access mode.
5. Resolve the local CA certificate only when local mode is enabled.
6. Persist the completed configuration.

```mermaid
sequenceDiagram
    participant Installer as Installer
    participant Config as Installation Initial Config Service
    participant Mkcert as mkcert
    participant Store as Initial Configuration Service
    Installer->>Config: build_and_save(params)
    Config->>Config: Validate server URL, initial key, and organization ID
    Config->>Config: Build InitialConfiguration with defaults
    alt Local mode enabled
        Config->>Mkcert: Execute -CAROOT
        Mkcert-->>Config: CA root directory
        Config->>Config: Verify rootCA.pem exists
    else Local mode disabled
        Config->>Config: Skip mkcert lookup
    end
    Config->>Store: Save configuration
    Store-->>Config: Result
    Config-->>Installer: Success or contextual error
```

### Required-Value Validation

The required fields use optional strings because the installer can represent omitted arguments uniformly. Before model construction, each field is filtered for nonblank content:

- Missing or blank `server_url` returns `serverUrl is required`.
- Missing or blank `initial_key` returns `initialKey is required`.
- Missing or blank `org_id` returns `orgId is required`.

Whitespace-only values are treated as missing. The validated strings are not otherwise transformed by trimming before storage; the implementation uses the original nonblank value returned by the option filter.

The method does not require `log_key`, `user_id`, tags, or remote-access mode. These values are optional for a parameterized installation.

### Normalization

The service normalizes installer input at the boundary:

- A missing or blank `log_key` becomes `""`.
- A missing `user_id` becomes `""`.
- Raw tag arguments are delegated to `DeviceTag::parse_from_cli`.
- A selected `RemoteAccessMode` is serialized with `wire_name`.
- Unspecified configuration fields are supplied by the default implementation.

This produces one persistence shape regardless of whether optional arguments were omitted or explicitly represented as empty values.

## Local Mode CA Discovery

Local mode requires a local CA certificate path. When `local_mode` is true, the service executes the external command `mkcert -CAROOT` and applies all of the following checks:

1. The command can be started.
2. The command exits successfully.
3. Its standard output contains a nonempty path.
4. The path contains `rootCA.pem`.
5. The certificate file exists.

The resulting path is stored in `local_ca_cert_path`. The service does not invoke `mkcert` when local mode is disabled, so a normal installation does not depend on the local development certificate tool.

```mermaid
flowchart TD
    Local["Local Mode"] --> Execute["Execute mkcert -CAROOT"]
    Execute --> Started{{"Command Started?"}}
    Started -->|"No"| ErrorStart["Return Execution Error"]
    Started -->|"Yes"| Status{{"Exit Successful?"}}
    Status -->|"No"| ErrorStatus["Return Status And Stderr Error"]
    Status -->|"Yes"| Output["Read And Trim Output"]
    Output --> Nonempty{{"Root Path Nonempty?"}}
    Nonempty -->|"No"| ErrorEmpty["Return Empty Output Error"]
    Nonempty -->|"Yes"| Cert["Append rootCA.pem"]
    Cert --> Exists{{"Certificate Exists?"}}
    Exists -->|"No"| ErrorCert["Return Missing Certificate Error"]
    Exists -->|"Yes"| SavePath["Store local_ca_cert_path"]
```

When the command exits unsuccessfully, the error includes the process status and captured standard error. When the certificate is missing, the error includes the resolved certificate path. These details make installation failures actionable without exposing a fallback that could leave local TLS configuration incomplete.

## Error Handling

The service returns `anyhow::Result`, preserving contextual information at dependency boundaries:

| Failure | Resulting behavior |
|---|---|
| Initial configuration service cannot be initialized | Construction fails with initialization context. |
| Required server URL is absent or blank | `build_and_save` returns `serverUrl is required`. |
| Required initial key is absent or blank | `build_and_save` returns `initialKey is required`. |
| Required organization ID is absent or blank | `build_and_save` returns `orgId is required`. |
| `mkcert` cannot be executed | Returns an error contextualized as an installation command failure. |
| `mkcert` exits unsuccessfully | Returns status and standard error. |
| `mkcert` returns no root path | Returns an empty-output error. |
| `rootCA.pem` is absent | Returns the expected certificate path. |
| Configuration persistence fails | Returns `Failed to save initial configuration` context. |

Validation happens before the external command and persistence operation. Consequently, invalid required arguments do not cause a `mkcert` invocation or a partial configuration save.

## Persistence Boundary

The final operation is delegated to `InitialConfigurationService::save`. The Installation Initial Config Service does not implement its own file writing, locking, serialization, or recovery behavior. This separation provides a clear boundary:

- Installation orchestration owns input validation and mode-specific preparation.
- The initial configuration service owns persistence.
- Later client services read the persisted configuration to authenticate, register, connect, and start runtime features.

If persistence fails, the error is wrapped with `Failed to save initial configuration`, allowing callers to distinguish storage failure from input or certificate-discovery failure.

## Runtime Scenarios

### Parameterless Installation

A command with no meaningful arguments can be recognized by `is_parameterless`. The installation flow can then defer configuration until the later authentication-driven step. This mode is intentionally separate from `build_and_save`, which requires the three mandatory parameterized-install values.

### Complete Parameterized Installation

A complete parameterized installation supplies the server URL, initial key, and organization ID. The service builds the configuration, optionally adds tags and remote-access mode, optionally resolves the local CA, and persists the result.

### Incomplete Parameterized Installation

If any argument is supplied but one of the required values is missing, `is_parameterless` returns false and `build_and_save` rejects the request. This protects against silently accepting a malformed installer command.

### Local Development Installation

A local-mode installation follows the normal validation path, then requires a working `mkcert` installation and an existing `rootCA.pem`. Failure at any certificate-discovery step prevents persistence.

## Operational Considerations

- **`mkcert` availability:** Local mode depends on the executable being available through the process environment.
- **Certificate permissions:** The process must be able to inspect the CA path returned by `mkcert`.
- **Directory initialization:** The `DirectoryManager` supplied to `new` must support initialization of the underlying configuration service.
- **Atomicity at the module level:** The service constructs the configuration in memory and saves only after validation and local CA checks succeed.
- **Logging:** Informational logs identify whether local CA discovery is attempted and record the resolved path. Callers should treat the path as sensitive environment information when collecting logs.
- **Retry behavior:** The module itself does not retry `mkcert` or persistence failures. Retry policy, if needed, belongs to the installation caller.

## Testing Surface

The source file includes a dedicated test module at `installation_initial_config_service_tests.rs`. The most important behaviors to cover are:

1. `is_parameterless` returns true for entirely absent or whitespace-only optional strings with no flags, tags, or access mode.
2. Any meaningful argument makes `is_parameterless` return false.
3. Missing or blank required values are rejected with the expected field-specific errors.
4. Optional values receive their documented defaults.
5. Tags and remote-access mode are converted before persistence.
6. Non-local mode does not invoke `mkcert`.
7. Local mode rejects command failures, empty output, and missing `rootCA.pem`.
8. A valid local CA path is saved into `local_ca_cert_path`.
9. Persistence failures retain the save context.

## Component Reference

The module’s public implementation surface is:

- `InstallConfigParams`
- `InstallConfigParams::is_parameterless`
- `InstallationInitialConfigService`
- `InstallationInitialConfigService::new`
- `InstallationInitialConfigService::build_and_save`

The implementation is maintained in the OpenFrame OSS Library source file linked in the introduction. In this tenant deployment, it belongs to the Rust OpenFrame client runtime and serves as the installation-time boundary between command-line configuration and persisted client configuration.
