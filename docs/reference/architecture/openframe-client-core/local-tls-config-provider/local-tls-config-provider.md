# Local Tls Config Provider

The Local Tls Config Provider module creates a Rustls client configuration for development environments that use a locally generated certificate authority, such as a certificate produced by `mkcert`. It reads the certificate path from the OpenFrame Client's initial configuration, validates that the file exists, parses its PEM-encoded certificates, and installs those certificates into a Rustls root store.

The module is implemented in the OpenFrame OSS Library and runs as part of the OpenFrame Client in this repository. Its source is [local_tls_config_provider.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/local_tls_config_provider.rs).

## Purpose And Scope

Local Tls Config Provider is a focused adapter between persisted client configuration and the asynchronous NATS client's Rustls configuration:

- It obtains the local CA certificate path from `InitialConfigurationService`.
- It rejects missing, empty, or non-existent certificate paths before attempting to read them.
- It parses one or more PEM-encoded certificates from the configured file.
- It builds a `ClientConfig` with the parsed certificates as trusted roots.
- It disables client authentication by selecting `with_no_client_auth()`.

The provider does not generate certificates, write configuration files, authenticate clients with a certificate, or alter the persisted initial configuration.

## Position In The OpenFrame Client

The module belongs to the `openframe-client-core` service layer and is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The repository's ecosystem metadata records `openframe_agent_lib` version `v0.0.5` as an upstream Cargo dependency.

The provider is used when a client needs a development-oriented TLS trust configuration. The persisted configuration is the source of truth for the CA path, while Rustls owns certificate parsing and trust-store construction.

```mermaid
flowchart LR
    ConfigService["Initial Configuration Service"] -->|"local CA certificate path"| Provider["Local Tls Config Provider"]
    Provider -->|"read PEM file"| CertificateFile["Local CA Certificate File"]
    Provider -->|"add parsed certificates"| RootStore["Rustls Root Certificate Store"]
    RootStore --> ClientConfig["Rustls Client Configuration"]
    ClientConfig --> NatsClient["TLS-Enabled Client"]
```

## Components

### Local Tls Config Provider

`LocalTlsConfigProvider` is a clonable service object containing an `InitialConfigurationService`. It is responsible for resolving the configured certificate path and producing a `rustls` `ClientConfig`.

The stored dependency is injected through `new`, keeping configuration access separate from TLS construction and making the provider reusable by client components that need the same configuration source.

### New

`new(initial_configuration_service: InitialConfigurationService) -> LocalTlsConfigProvider` constructs a provider around an existing initial-configuration service. Construction does not read the configuration file or access the certificate filesystem path. Validation is deferred until `create_tls_config` is called.

### Create Tls Config

`create_tls_config(&self) -> Result<ClientConfig>` performs the complete configuration operation:

1. Resolve the CA path through the initial-configuration service.
2. Reject an empty configured path.
3. Reject a path that does not exist.
4. Read the certificate file into memory.
5. Parse PEM certificate entries with `rustls_pemfile::certs`.
6. Add every parsed certificate to an empty `RootCertStore`.
7. Build a `ClientConfig` using the root store and no client authentication.

The method returns a `ClientConfig` only after all certificates have been read and added successfully. Any failure is returned as an `anyhow::Error` with context describing the failed stage.

### Get Certificate Path

`get_certificate_path(&self) -> Result<String>` is an internal helper. It calls `InitialConfigurationService::get_local_ca_cert_path`, checks the returned string, converts it to a `PathBuf`, and verifies that the path exists.

It does not verify that the path is a regular file, that the file contains a valid CA certificate, or that the certificate is currently trusted by the operating system. Those checks occur later during file reading, PEM parsing, and root-store insertion.

## Configuration Contract

The provider depends on the `local_ca_cert_path` field in the initial configuration. `InitialConfigurationService::get_local_ca_cert_path` reads the current initial configuration and returns that field as a string.

The effective contract is:

| Condition | Result |
| --- | --- |
| A non-empty path points to an accessible PEM certificate file | A Rustls client configuration is returned |
| The configuration field is empty | The operation fails with `local_ca_cert_path is not set in initial configuration` |
| The path does not exist | The operation fails with a non-existent-file error |
| The file cannot be read | The operation fails with file-path context |
| PEM parsing fails | The operation fails with certificate-parsing context |
| A certificate cannot be added to the root store | The operation fails with root-store context |

The module treats the configured path as an opaque filesystem path. It does not expand environment variables, resolve relative paths against a custom directory, or select a platform-specific default.

## Certificate Processing Flow

```mermaid
flowchart TD
    Start["create_tls_config called"] --> ReadConfig["Read local_ca_cert_path"]
    ReadConfig --> EmptyCheck{"Path is empty?"}
    EmptyCheck -->|"Yes"| EmptyError["Return configuration error"]
    EmptyCheck -->|"No"| ExistsCheck{"Path exists?"}
    ExistsCheck -->|"No"| MissingError["Return missing-file error"]
    ExistsCheck -->|"Yes"| ReadFile["Read certificate bytes"]
    ReadFile --> ParsePem["Parse PEM certificates"]
    ParsePem --> AddRoots["Add certificates to RootCertStore"]
    AddRoots --> BuildConfig["Build ClientConfig with no client auth"]
    BuildConfig --> Success["Return ClientConfig"]
```

## TLS Configuration Semantics

The returned configuration is built with the Rustls builder using:

- A newly created `RootCertStore` populated from every certificate returned by the PEM parser.
- No client authentication, so the provider does not configure a client certificate or private key.
- Trust rooted only in the configured local CA material for this configuration instance.

This makes the provider appropriate for connecting to development endpoints signed by the configured local CA. It should not be interpreted as a general-purpose system trust-store provider: the implementation does not merge system roots into the explicitly created store.

## Error Handling And Observability

The implementation emits informational tracing messages at the major stages of the operation:

- Development TLS configuration creation begins.
- The resolved certificate path is selected.
- The initial configuration is queried for the CA path.
- The configured path is used.

Errors preserve operation-specific context using `anyhow::Context`. This gives callers both the underlying error and a stage-specific explanation, including whether the failure occurred while reading configuration, validating the path, reading the file, parsing certificates, or adding certificates to the root store.

The provider does not retry failed reads or parsing operations. A caller that needs retry behavior must invoke `create_tls_config` again after correcting the configuration or certificate file.

## Runtime Interaction

```mermaid
sequenceDiagram
    participant Caller
    participant Provider as Local Tls Config Provider
    participant Config as Initial Configuration Service
    participant FS as Certificate File System
    participant Rustls

    Caller->>Provider: create_tls_config()
    Provider->>Config: get_local_ca_cert_path()
    Config-->>Provider: configured path
    Provider->>FS: read(path)
    FS-->>Provider: PEM bytes
    Provider->>Rustls: parse certificates and add roots
    Rustls-->>Provider: ClientConfig
    Provider-->>Caller: Result<ClientConfig>
```

## Dependency Boundaries

The module has a small dependency surface:

| Dependency | Responsibility |
| --- | --- |
| `InitialConfigurationService` | Supplies the persisted `local_ca_cert_path` value |
| `std::fs` | Reads certificate bytes from the configured path |
| `rustls_pemfile` | Parses PEM-encoded certificate entries |
| `async_nats::rustls` | Provides `ClientConfig` and `RootCertStore` types used by the NATS client |
| `anyhow` | Adds contextual error propagation |
| `tracing` | Reports configuration and certificate-path progress |

The provider does not depend on network access during configuration creation. Network connection establishment occurs later, when another client component uses the returned `ClientConfig`.

## Operational Considerations

### Certificate File Requirements

The configured file must be readable by the OpenFrame Client process and contain PEM-encoded certificates accepted by the Rustls certificate parser. A path that exists but points to an unreadable or invalid file still fails during the later processing stages.

### Trust Scope

Only certificates successfully inserted into the newly created root store are trusted by this client configuration. Updating the certificate file does not mutate an already-created `ClientConfig`; a new configuration must be created to load changed certificate material.

### Client Authentication

The provider intentionally configures no client authentication. If a development endpoint requires mutual TLS, this module alone is insufficient because it does not load a client certificate or private key.

### Security

The CA path is read from persisted configuration and then used to establish trust. That configuration and the referenced certificate file should be protected with the same care as other client security configuration. Operators should ensure the path cannot be redirected to an untrusted certificate file by an unauthorized local user.

## Failure Diagnosis

When configuration creation fails, inspect the error context in this order:

1. Confirm that initial configuration can be read.
2. Confirm that `local_ca_cert_path` is present and non-empty.
3. Confirm that the path exists from the perspective of the client process.
4. Confirm that the process can read the file.
5. Confirm that the file contains PEM-encoded certificates.
6. Confirm that each parsed certificate can be added to a Rustls root store.

The informational tracing messages include the selected path, which helps distinguish a wrong configuration value from a missing or malformed certificate file. Avoid exposing certificate contents in logs; the implementation logs only the path.

## API Summary

| Component | Kind | Responsibility |
| --- | --- | --- |
| `LocalTlsConfigProvider` | Struct | Holds the initial configuration dependency |
| `new` | Constructor | Creates a provider without performing I/O |
| `create_tls_config` | Public method | Resolves, reads, parses, and trusts local CA certificates |
| `get_certificate_path` | Private method | Validates the configured certificate path |

## Source And Ownership

The implementation documented here is provided by OpenFrame OSS Library rather than defined in this repository. The authoritative source is [local_tls_config_provider.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/local_tls_config_provider.rs). This repository consumes the client library artifact and runs the module as part of its OpenFrame Client service.
