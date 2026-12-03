# Models Initial Configuration

The Models Initial Configuration module defines the persisted and serialized configuration exchanged during OpenFrame client installation and startup. It is implemented by the `InitialConfiguration` Rust struct in the OpenFrame OSS Library and consumed at runtime by this repository's `openframe-client` application through the `openframe_agent_lib` artifact.

The module is intentionally a data model rather than a service. It groups the server endpoint, bootstrap credentials, logging credentials, tenant identity, local trust configuration, device tags, and pending remote-access state that the client needs before normal operation.

## Ownership And Runtime Context

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The source is pinned by this repository's ecosystem metadata to version `v0.0.5` for the Cargo dependency.

Source implementation: [initial_configuration.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/initial_configuration.rs)

The model sits between installation-time configuration and the client services that use that configuration:

```mermaid
flowchart LR
    Install["Installation Inputs"] --> Model["InitialConfiguration"]
    Model --> Auth["Authentication And Registration"]
    Model --> Logs["Log Streaming"]
    Model --> Runtime["Client Runtime Configuration"]
    Model --> Remote["Remote Access State"]
    Tags["DeviceTag Values"] --> Model
```

The module tree identifies the nearby consumers as the initial configuration service, agent authentication and registration services, local TLS configuration provider, and remote-access mode service. Those services own behavior; Models Initial Configuration supplies the shared state they read or update.

## Responsibilities

Models Initial Configuration has four primary responsibilities:

1. **Bootstrap connectivity** — Stores the server host used to contact the OpenFrame backend.
2. **Initial authentication** — Holds the installation-time initial key until the client has exchanged or replaced it with longer-lived credentials.
3. **Operational identity and routing** — Carries organization, user, and device-tag information used to associate the client with its tenant and device context.
4. **Installation and runtime state** — Records local-mode operation, a local CA certificate path, a log-stream key, and a remote-access mode awaiting backend acknowledgement.

It also provides serialization compatibility through Serde derives and defaults for fields introduced after earlier configuration files may have been written.

## Data Model

`InitialConfiguration` derives `Clone`, `Debug`, `Serialize`, `Deserialize`, and `Default`. All fields are public, so surrounding client services can construct, serialize, deserialize, inspect, and update the configuration without an additional accessor API.

| Field | Rust type | Default behavior | Purpose |
| --- | --- | --- | --- |
| `server_host` | `String` | Empty string from the derived default | Backend host used by the client. |
| `initial_key` | `String` | Empty string from the derived default | Bootstrap key supplied during installation or initial authentication. |
| `log_key` | `String` | Empty when absent during deserialization | Key used for log streaming. The source comment states that it can arrive from the install command or later, and that the initial key is dropped once the log key is held. |
| `local_mode` | `bool` | `false` from the derived default | Indicates that the client operates in local mode rather than the normal remote configuration. |
| `org_id` | `String` | Empty when absent during deserialization | Organization or tenant identifier. |
| `user_id` | `String` | Empty when absent during deserialization | User identifier associated with the installation or configuration. |
| `local_ca_cert_path` | `String` | Empty when absent during deserialization | Path to a local CA certificate used to establish trusted local connections. |
| `tags` | `Vec<DeviceTag>` | Empty when absent during deserialization | Device metadata supplied as `DeviceTag` values. |
| `remote_access_mode` | `Option<String>` | `None` when absent during deserialization | Install-time remote-access mode that remains pending until the backend acknowledges it. |

The `DeviceTag` type is imported from the surrounding models package. This module does not define tag parsing or tag semantics; it only stores the collection as part of the initial configuration.

## Serialization Contract

Serde derives make the model usable with the client configuration persistence and messaging layers. The serialization behavior has several compatibility details:

- `log_key`, `org_id`, `user_id`, `local_ca_cert_path`, and `tags` use `serde(default)`. Older serialized configurations can therefore be loaded without those fields.
- `remote_access_mode` uses both `serde(default)` and `skip_serializing_if = "Option::is_none"`. Missing values deserialize as `None`, and an unset value is omitted when the configuration is serialized.
- `server_host`, `initial_key`, and `local_mode` have no field-level Serde overrides. They remain part of the core configuration shape and use the struct's derived defaults when a value is not otherwise supplied by Rust construction.

A representative serialized shape is:

```json
{
  "server_host": "https://tenant.example",
  "initial_key": "bootstrap-key",
  "log_key": "stream-key",
  "local_mode": false,
  "org_id": "organization-id",
  "user_id": "user-id",
  "local_ca_cert_path": "/path/to/local-ca.pem",
  "tags": [],
  "remote_access_mode": "interactive"
}
```

The example illustrates field names and nesting only. The source code does not prescribe a particular URL, key format, tag value, or remote-access string.

## Configuration Lifecycle

The model supports a staged installation lifecycle. The exact orchestration is implemented by the client services rather than by methods on `InitialConfiguration`.

```mermaid
flowchart TD
    Start["Installer Creates Configuration"] --> Bootstrap["Populate Server Host And Initial Key"]
    Bootstrap --> Optional["Add Log Key, Identity, Tags, And Local Trust Data"]
    Optional --> Mode["Set Local Mode And Pending Remote Access Mode"]
    Mode --> Persist["Serialize Or Persist Configuration"]
    Persist --> Auth["Authenticate And Register Client"]
    Auth --> LogState["Use Log Key For Log Streaming"]
    LogState --> KeyState["Drop Or Stop Relying On Initial Key"]
    KeyState --> Ready["Run With Client Configuration"]
```

### Bootstrap State

During installation, `server_host` and `initial_key` identify the backend and the temporary credential used to begin authentication. `local_mode` distinguishes installations that should use local connectivity behavior.

### Enrichment State

The configuration can be enriched with `org_id`, `user_id`, and `tags` as tenant and device context become available. A local CA certificate path can be supplied when the client must trust a locally managed certificate authority.

### Logging State

`log_key` represents the credential for the logging stream. The source explicitly documents a transition in which the initial key is discarded after the client holds the log key. This makes the log key a separate operational credential rather than an alias for `initial_key`.

### Remote-Access State

`remote_access_mode` is optional because remote-access configuration may be absent or may still be awaiting backend acknowledgement. Omitting the field when it is `None` keeps serialized configurations compact and preserves compatibility with configurations that predate the field.

## Component Interaction

The surrounding `openframe-client-core` tree provides the behavioral components that give this model meaning:

```mermaid
sequenceDiagram
    participant Installer
    participant Config as Initial Configuration Service
    participant Model as InitialConfiguration
    participant Auth as Agent Authentication Service
    participant Register as Agent Registration Service
    participant Logs as Log Key Service
    participant Remote as Remote Access Mode Service

    Installer->>Config: Provide installation inputs
    Config->>Model: Build or load configuration
    Model-->>Auth: Supply server and bootstrap credentials
    Auth->>Register: Continue authenticated registration
    Register-->>Model: Enrich identity and registration state
    Model-->>Logs: Supply log-stream key when available
    Model-->>Remote: Supply pending remote-access mode
    Remote-->>Model: Complete acknowledgement-driven state transition
```

This interaction diagram describes the module's role as shared data. `InitialConfiguration` itself performs no network calls, persistence operations, credential exchange, logging, or acknowledgement handling.

## Invariants And Operational Considerations

The following considerations are important when changing or consuming the model:

- Treat `initial_key` as bootstrap material. The source comment indicates that it should no longer be retained once the client has the log-stream key or has completed the relevant credential transition.
- Treat `remote_access_mode` as a pending state, not proof that the backend has applied the requested mode. Its documentation explicitly says that acknowledgement is still required.
- Preserve the `serde(default)` annotations when adding compatibility-sensitive optional fields. Removing them can make older configuration files fail to deserialize.
- Preserve omission of `remote_access_mode` when it is unset unless a wire-format change is intentional and coordinated with all readers.
- Avoid putting service behavior into this model. Authentication, registration, local TLS setup, remote-access handling, and persistence belong to their respective services.
- Consider secret exposure when using the derived `Debug` implementation. The struct derives `Debug` while containing key fields, so callers should avoid logging complete instances in contexts where credentials could be revealed.

## Extension Guidance

When adding a field, determine whether it is:

1. Required to construct a valid first-run configuration, in which case it should be treated as part of the core configuration contract.
2. A backward-compatible addition, in which case `serde(default)` or an optional type may be appropriate.
3. A transient acknowledgement or migration state, in which case its serialization and clearing behavior should be documented explicitly.
4. A secret, in which case logging and debug-output implications must be reviewed before relying on the derived `Debug` implementation.

Any change to field names, types, Serde attributes, or optionality can affect persisted client configurations and services that consume the `openframe_agent_lib` model. Validate both fresh installation and deserialization of an older configuration before releasing such a change.

## Summary

Models Initial Configuration is the OpenFrame client’s compact installation-state contract. The `InitialConfiguration` struct carries connectivity, bootstrap authentication, logging, tenant identity, local trust, device tags, and pending remote-access information. Its Serde defaults make the configuration tolerant of older serialized forms, while its optional remote-access field preserves a clear distinction between an unset mode and one awaiting backend acknowledgement. Behavioral services in the surrounding client architecture consume this model to move an installation from bootstrap state to normal operation.
