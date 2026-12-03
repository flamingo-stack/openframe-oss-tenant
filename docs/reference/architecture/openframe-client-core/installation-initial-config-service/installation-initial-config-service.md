# Installation Initial Config Service

The Installation Initial Config Service prepares the client’s initial runtime configuration during installation. It validates installer parameters, converts command-line values into the client’s `InitialConfiguration` model, optionally discovers the local development certificate authority, and delegates persistence to the Initial Configuration Service.

The implementation is supplied by the OpenFrame OSS Library and consumed by this repository’s `openframe-client` application through the `openframe_agent_lib` artifact. The documented source is [installation_initial_config_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/installation_initial_config_service.rs).

## Purpose And Scope

The Installation Initial Config Service is an installation-time adapter between raw installer arguments and the client’s persisted initial configuration. Its responsibilities are deliberately narrow:

- Represent installer inputs in `InstallConfigParams`.
- Distinguish a truly parameterless installation from a partially specified installation.
- Validate the required remote or local installation parameters.
- Normalize optional strings and command-line device tags.
- Convert the remote-access mode into its wire representation.
- Resolve the local CA certificate path with `mkcert` when local mode is enabled.
- Persist the completed `InitialConfiguration` through `InitialConfigurationService`.

It does not perform agent registration, authenticate the client, start the client service, or manage later configuration updates. Those activities belong to other client services and are outside this module’s implementation boundary.

## Architectural Position

The service belongs to the OpenFrame client’s installation path. It depends on three categories of functionality:

1. **Configuration model** — `InitialConfiguration` is the value assembled for persistence.
2. **Platform directory access** — `DirectoryManager` is passed to the underlying Initial Configuration Service during construction.
3. **Configuration persistence** — `InitialConfigurationService` owns saving the resulting configuration.

The module also uses the `DeviceTag` and `RemoteAccessMode` models for input conversion and invokes the host’s `mkcert` executable only for local-mode installations.

```mermaid
flowchart LR
    Installer["Installation Arguments"] --> Params["InstallConfigParams"]
    Params --> Service["InstallationInitialConfigService"]
    Service --> Validate["Required Parameter Validation"]
    Validate --> Build["InitialConfiguration Builder"]
    Build --> Tags["DeviceTag Parsing"]
    Build --> Mode["Remote Access Wire Name"]
    Service --> LocalGate{{"Local Mode Enabled?"}}
    LocalGate -->|"Yes"| Mkcert["mkcert -CAROOT"]
    Mkcert --> Cert["rootCA.pem Path"]
    Cert --> Build
    LocalGate -->|"No"| Build
    Build --> Persist["InitialConfigurationService.save"]
    Persist --> Stored["Persisted Initial Configuration"]
```

## Core Types

### Installation Initial Config Service

`InstallationInitialConfigService` is a cloneable façade containing one field:

- `initial_service: InitialConfigurationService` — the persistence-oriented service created from a `DirectoryManager`.

The façade keeps installation-specific validation and local certificate discovery separate from the lower-level configuration storage implementation.

### Install Config Params

`InstallConfigParams` is the input object accepted by `build_and_save`:

| Field | Type | Role |
| --- | --- | --- |
| `server_url` | `Option<String>` | Server host or URL written to `InitialConfiguration.server_host`; required for parameterized installation. |
| `initial_key` | `Option<String>` | Initial authentication or enrollment key; required for parameterized installation. |
| `log_key` | `Option<String>` | Optional log-ingestion key; blank values become an empty string. |
| `org_id` | `Option<String>` | Organization identifier; required for parameterized installation. |
| `user_id` | `Option<String>` | Optional user identifier; absent values become an empty string. |
| `local_mode` | `bool` | Selects local-mode behavior and enables `mkcert` CA discovery. |
| `tags` | `Vec<String>` | Command-line device tags converted through `DeviceTag::parse_from_cli`. |
| `remote_access_mode` | `Option<RemoteAccessMode>` | Optional remote-access mode converted with `RemoteAccessMode::wire_name`. |

The struct derives `Clone` and `Debug`, allowing the installer flow to retain or inspect its parameter set without exposing implementation details of the persistence layer.

## Construction

`InstallationInitialConfigService::new` accepts a `DirectoryManager` and constructs an `InitialConfigurationService` from it. If the underlying service cannot be initialized, the error is returned with the context `Failed to initialize initial configuration service`.

```mermaid
sequenceDiagram
    participant Installer as Installer
    participant Config as Installation Initial Config Service
    participant Initial as Initial Configuration Service
    participant Dirs as Directory Manager
    Installer->>Config: new(directory_manager)
    Config->>Initial: InitialConfigurationService::new
    Initial->>Dirs: Configure persistence locations
    Dirs-->>Initial: Directory-backed service
    Initial-->>Config: Initialized service
    Config-->>Installer: Result<InstallationInitialConfigService>
```

Construction does not validate installation arguments and does not invoke `mkcert`. Those operations occur only when `build_and_save` is called.

## Parameterless Installation Detection

`InstallConfigParams::is_parameterless` identifies the special two-step installation flow in which no installation arguments were supplied and configuration is expected later through authentication.

A parameter set is parameterless only when all of the following are true:

- `server_url` is absent or contains only whitespace.
- `initial_key` is absent or contains only whitespace.
- `log_key` is absent or contains only whitespace.
- `org_id` is absent or contains only whitespace.
- `user_id` is absent or contains only whitespace.
- `local_mode` is `false`.
- `tags` is empty.
- `remote_access_mode` is absent.

The helper treats whitespace-only strings as blank. It does not treat a partially supplied parameter set as parameterless. For example, supplying an organization identifier without a server URL returns `false`, so the malformed invocation is validated and rejected instead of being silently deferred.

```mermaid
flowchart TD
    Start["Inspect InstallConfigParams"] --> Strings["All Optional Strings Blank?"]
    Strings -->|"No"| Parameterized["Parameterized Installation"]
    Strings -->|"Yes"| Flags["local_mode False, No Tags, No Remote Access Mode?"]
    Flags -->|"No"| Parameterized
    Flags -->|"Yes"| Deferred["Parameterless Two-Step Flow"]
```

## Configuration Build And Save Flow

`build_and_save` performs the complete parameterized installation operation.

### Validation

The method first removes absent and whitespace-only values from the required fields:

- `server_url` must be present and non-blank.
- `initial_key` must be present and non-blank.
- `org_id` must be present and non-blank.

If validation fails, the method returns an error immediately with one of these messages:

- `serverUrl is required`
- `initialKey is required`
- `orgId is required`

Because validation happens before configuration persistence and before local certificate discovery, invalid input does not cause a save and does not invoke `mkcert`.

### Initial Configuration Assembly

After validation, the service creates an `InitialConfiguration` with these mappings:

| Installer input | Persisted configuration value |
| --- | --- |
| `server_url` | `server_host` |
| `initial_key` | `initial_key` |
| `log_key` | Trimmed presence is checked; absent or blank values become the default empty string. |
| `org_id` | `org_id` |
| `user_id` | Present value or the default empty string. |
| `local_mode` | `local_mode` |
| `tags` | `DeviceTag::parse_from_cli(tags)` |
| `remote_access_mode` | `RemoteAccessMode::wire_name` when present, otherwise absent. |
| Unspecified fields | Rust defaults via `..Default::default()` |

The implementation preserves non-blank string contents as supplied. In particular, the shown code uses trimming to decide whether a value is blank but does not otherwise normalize the retained server, key, organization, or user strings.

### Local Certificate Discovery

When `local_mode` is `true`, the service executes:

```bash
mkcert -CAROOT
```

It then applies the following checks in order:

1. The command must execute successfully.
2. The process exit status must indicate success.
3. Standard output, after trimming, must not be empty.
4. A `rootCA.pem` file must exist below the reported CA root.
5. The resulting path is written to `InitialConfiguration.local_ca_cert_path`.

When `local_mode` is `false`, the service skips the command entirely and leaves the local CA path at its default value.

### Persistence

Finally, the service calls `InitialConfigurationService::save` with the assembled configuration. A persistence failure is returned with the context `Failed to save initial configuration`. The method returns `Ok(())` only after the save succeeds.

```mermaid
flowchart TD
    Begin["build_and_save(params)"] --> Required["Validate server URL, initial key, and organization ID"]
    Required -->|"Invalid"| Error["Return Validation Error"]
    Required -->|"Valid"| Assemble["Assemble InitialConfiguration"]
    Assemble --> Local{{"local_mode?"}}
    Local -->|"No"| Save["InitialConfigurationService.save"]
    Local -->|"Yes"| Run["Run mkcert -CAROOT"]
    Run --> Status{{"Command Succeeded?"}}
    Status -->|"No"| ErrorMkcert["Return Command Error"]
    Status -->|"Yes"| Root["Read And Trim CA Root"]
    Root --> RootValid{{"Root Output Non-Empty?"}}
    RootValid -->|"No"| ErrorRoot["Return Empty Root Error"]
    RootValid -->|"Yes"| Cert["Append rootCA.pem"]
    Cert --> Exists{{"Certificate Exists?"}}
    Exists -->|"No"| ErrorCert["Return Missing Certificate Error"]
    Exists -->|"Yes"| Save
    Save --> Saved{{"Save Succeeded?"}}
    Saved -->|"No"| ErrorSave["Return Persistence Error"]
    Saved -->|"Yes"| Done["Return Ok"]
```

## Error Handling And Operational Behavior

The service uses contextual errors so callers can distinguish which installation phase failed:

| Failure point | Result |
| --- | --- |
| Underlying configuration service construction | Initialization error with `Failed to initialize initial configuration service`. |
| Missing or blank server URL | `serverUrl is required`. |
| Missing or blank initial key | `initialKey is required`. |
| Missing or blank organization ID | `orgId is required`. |
| Failure to launch `mkcert` | Context indicating failure to execute `mkcert -CAROOT`. |
| Non-successful `mkcert` exit | Error containing the status and command standard error. |
| Empty `mkcert` output | `'mkcert -CAROOT' returned empty output`. |
| Missing `rootCA.pem` | Error identifying the expected certificate path. |
| Configuration persistence failure | Context with `Failed to save initial configuration`. |

The method is not transactional across external side effects: `mkcert` may run before persistence, but the configuration is saved only after all local-mode checks pass. A failed save therefore leaves the previously persisted configuration unchanged according to the persistence service’s behavior, while this module reports the save failure to its caller.

## Integration With Client Startup

The module supplies the initial persisted state used by the broader client lifecycle. Conceptually, the installation path is:

```mermaid
flowchart LR
    Install["Client Installation"] --> Detect["Parameterless Or Parameterized Decision"]
    Detect -->|"Parameterless"| Later["Wait For Later Authentication Configuration"]
    Detect -->|"Parameterized"| Build["Installation Initial Config Service"]
    Build --> Persist["Persist Initial Configuration"]
    Persist --> Auth["Client Authentication And Registration"]
    Auth --> Runtime["Normal Client Runtime"]
```

The module itself does not prove or enforce the later authentication and registration sequence. It establishes the configuration data that those later stages can consume.

## Security And Configuration Considerations

- `initial_key` and `log_key` are accepted as strings and persisted through the underlying configuration service. Callers should treat installer arguments and persisted configuration as sensitive.
- The service does not log the supplied keys. Its informational logs contain local-mode decisions and the resolved certificate path, not the key values.
- Local mode depends on the `mkcert` executable being available to the installation process and on its reported CA root containing `rootCA.pem`.
- The local CA path is discovered at installation time rather than recomputed during every client start.
- The module does not verify the semantic validity of the server URL, organization identifier, user identifier, tags, or remote-access mode beyond presence and model conversion. Such checks must occur at a higher layer or during subsequent communication.

## Testing Guidance

The source file declares a colocated test module at `installation_initial_config_service_tests.rs`. Tests for this module should cover at least:

- Parameterless input with all fields absent.
- Parameterless input containing whitespace-only optional strings.
- A partial parameter set, which must not be classified as parameterless.
- Missing or blank `server_url`, `initial_key`, and `org_id`.
- Optional `log_key` and `user_id` defaults.
- Tag conversion through `DeviceTag::parse_from_cli`.
- Remote-access mode conversion to its wire name.
- Parameterized non-local installation, confirming that `mkcert` is skipped.
- Local installation when `mkcert` succeeds and `rootCA.pem` exists.
- Local installation failures for command execution, non-zero status, empty output, and missing certificate.
- Propagation and context of persistence failures.

Because certificate discovery invokes an external executable and checks the filesystem, local-mode tests should isolate command and filesystem dependencies where the surrounding test infrastructure permits it.

## Component Summary

| Component | Responsibility |
| --- | --- |
| `InstallConfigParams` | Carries raw installation arguments and defines parameterless detection. |
| `InstallConfigParams::is_parameterless` | Identifies the deferred, two-step installation form. |
| `InstallationInitialConfigService::new` | Creates the installation façade and its persistence dependency. |
| `InstallationInitialConfigService::build_and_save` | Validates, builds, enriches, and persists initial configuration. |
| `InitialConfiguration` | Target configuration model assembled by the service. |
| `InitialConfigurationService` | Persistence boundary used to save the assembled model. |
| `DeviceTag::parse_from_cli` | Converts installer tag values into device-tag values. |
| `RemoteAccessMode::wire_name` | Converts the typed remote-access mode into its persisted wire representation. |
| `DirectoryManager` | Supplies directory context to the underlying configuration service. |
| `mkcert -CAROOT` | Provides the local development CA root when local mode is enabled. |

## Source And Artifact Context

This module is implemented in the OpenFrame OSS Library rather than in the tenant repository. The tenant consumes the client library artifact identified in the supplied component metadata as `openframe_agent_lib`; the repository ecosystem records that Cargo dependency as version `v0.0.5`. The source implementation linked above is the authoritative reference for the behavior described here.
