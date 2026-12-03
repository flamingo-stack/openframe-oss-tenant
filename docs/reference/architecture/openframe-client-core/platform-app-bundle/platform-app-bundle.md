# Platform App Bundle

The Platform App Bundle module provides a small, focused inspection layer for application bundles. It reads macOS bundle metadata from `Contents/Info.plist` and retrieves the filesystem owner of the bundle directory on Unix platforms.

The module is part of the OpenFrame client runtime supplied by the OpenFrame OSS Library. In this repository, it is consumed through the `openframe_agent_lib` Cargo artifact, pinned to version `v0.0.5`.

## Purpose And Scope

Platform App Bundle centralizes three pieces of bundle identity and ownership data:

- `bundle_id` reads the `CFBundleIdentifier` property.
- `short_version` reads the `CFBundleShortVersionString` property.
- `owner_uid` reads the Unix owner identifier of the bundle path.

The module does not install, modify, launch, or remove applications. Those responsibilities belong to surrounding platform and service components. Platform App Bundle only performs read operations and reports failures through `anyhow::Result`.

## Source And Ownership

The implementation is defined in the OpenFrame OSS Library rather than in this repository:

- [Platform App Bundle source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/app_bundle.rs)

The library code is assembled into the OpenFrame client executable at runtime. Consequently, changes to parsing behavior or error messages must be made and released in the library before they are available to this tenant deployment.

## Architecture Overview

Platform App Bundle has one shared metadata helper and two public access paths. The metadata functions convert a bundle directory into the conventional `Contents/Info.plist` path, parse the plist, and extract a string-valued key. Ownership inspection uses filesystem metadata instead of the plist.

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> BundleId["bundle_id"]
    Caller --> ShortVersion["short_version"]
    Caller --> OwnerUid["owner_uid"]
    BundleId --> InfoString["info_string helper"]
    ShortVersion --> InfoString
    InfoString --> InfoPlist["Contents/Info.plist"]
    InfoPlist --> PlistParser["plist parser"]
    OwnerUid --> Filesystem["Filesystem metadata"]
    PlistParser --> MetadataResult["String metadata result"]
    Filesystem --> OwnershipResult["UID result"]
```

## Component Responsibilities

### Bundle ID

`bundle_id(bundle: &Path) -> Result<String>` returns the string stored under `CFBundleIdentifier`. This value identifies the application bundle and is typically used when another component needs a stable application identity.

The function delegates all file and value handling to the shared `info_string` helper. It therefore fails when the plist cannot be read, the root value is not a dictionary, the key is absent, or the value is not a string.

### Short Version

`short_version(bundle: &Path) -> Result<String>` returns the string stored under `CFBundleShortVersionString`. This is the user-facing short version associated with the bundle.

Like `bundle_id`, the function requires a readable plist and a string-valued key. It does not normalize, compare, or interpret the version. Version comparison remains the responsibility of the caller or a version-management component.

### Owner UID

`owner_uid(bundle: &Path) -> Result<u32>` is compiled on Unix platforms and returns the numeric filesystem owner identifier for the bundle path. It uses Unix metadata access and does not inspect `Info.plist`.

The function reports an error when filesystem metadata cannot be read. Because it is guarded by `cfg(unix)`, callers must account for platform-specific availability when building portable client code.

### Shared Metadata Helper

The private `info_string` helper implements the common plist lookup path:

1. Append `Contents/Info.plist` to the supplied bundle path.
2. Parse the file with the `plist` crate.
3. Treat the plist root as a dictionary.
4. Look up the requested key.
5. Convert the value to a Rust `String`.
6. Return contextual errors when any step fails.

The helper accepts the key name as an argument, which keeps the public functions small while ensuring both metadata lookups use identical path construction and validation.

## Data Flow

```mermaid
sequenceDiagram
    participant Caller as "Client Caller"
    participant Module as "Platform App Bundle"
    participant File as "Info.plist"
    participant Parser as "Plist Parser"
    Caller->>Module: Request bundle identity or short version
    Module->>Module: Build Contents/Info.plist path
    Module->>File: Read plist
    File-->>Parser: File contents
    Parser-->>Module: Dictionary value
    Module-->>Caller: String result or contextual error
```

Ownership follows a separate path:

```mermaid
flowchart LR
    Request["Bundle path"] --> Metadata["Filesystem metadata lookup"]
    Metadata --> Uid["Unix owner UID"]
    Metadata --> Error["Contextual read error"]
```

## Error Handling

All public functions return `anyhow::Result`, so callers receive either the requested value or an error. File-read failures include the path that could not be read. Missing or invalid plist fields include the plist path and the missing key in the error context.

Expected failure conditions include:

- The supplied path does not contain `Contents/Info.plist`.
- The plist file is unreadable or malformed.
- The plist root is not a dictionary.
- `CFBundleIdentifier` or `CFBundleShortVersionString` is absent.
- A requested plist property exists but is not a string.
- Unix filesystem metadata cannot be read for the bundle path.

The module does not silently substitute defaults. This preserves the distinction between valid metadata and an incomplete or invalid application bundle.

## Platform Behavior

The module models the macOS application-bundle layout by convention: the input path is expected to identify a bundle directory whose metadata is stored at `Contents/Info.plist`. The `owner_uid` function is explicitly Unix-only, while the plist-based functions are not conditionally compiled in the shown implementation.

Consumers should therefore:

- Pass the bundle directory, not the `Info.plist` file itself.
- Treat returned metadata as fallible input.
- Avoid assuming that every directory is a valid application bundle.
- Gate ownership-specific behavior when compiling for non-Unix targets.

## Integration With The Client Platform Layer

Platform App Bundle is a low-level utility in the OpenFrame client platform layer. It can support higher-level operations such as application identity checks, version reporting, update coordination, or ownership validation, but it does not define those workflows itself.

Its inputs and outputs are intentionally narrow:

| Operation | Input | External data | Output |
| --- | --- | --- | --- |
| Bundle identity | Bundle directory path | `Contents/Info.plist`, `CFBundleIdentifier` | String |
| Short version | Bundle directory path | `Contents/Info.plist`, `CFBundleShortVersionString` | String |
| Ownership | Bundle directory path | Unix filesystem metadata | Unsigned owner UID |

The broader OpenFrame client platform layer contains neighboring concerns such as application directories, binary updates, installation detection, and tool update coordination. Those concerns should call this module for bundle metadata rather than reimplementing plist path construction or field extraction.

## Operational Considerations

### Filesystem Requirements

The process must be able to traverse the bundle directory and read `Contents/Info.plist` for metadata queries. Ownership queries require permission to inspect filesystem metadata for the supplied path.

### Compatibility

The metadata lookup depends on the standard bundle structure and on plist values being represented as strings. Bundles using alternate metadata locations or non-string values are outside the function contract and produce errors.

### Testing Seams

The source declares a dedicated test module through `app_bundle_tests.rs`. Tests can exercise the public functions with temporary bundle directories, representative plist dictionaries, missing files, malformed plists, absent keys, and non-string values. Unix-specific ownership behavior should be tested separately from portable plist behavior.

## Maintenance Guidance

When modifying this module:

1. Preserve the `Contents/Info.plist` convention unless the bundle contract changes intentionally.
2. Keep contextual paths in filesystem and plist errors so operators can identify the failing bundle.
3. Preserve strict string extraction for the two metadata keys.
4. Keep Unix-only ownership code behind its platform configuration gate.
5. Update the OpenFrame OSS Library release consumed by this repository before expecting tenant runtime behavior to change.

## Summary

Platform App Bundle is a read-only adapter between OpenFrame client code and application-bundle metadata. It exposes stable bundle identity, short-version, and Unix ownership lookups while centralizing plist parsing and contextual error reporting. The module is intentionally small, but it provides a consistent foundation for higher-level installation, update, and application-management workflows.
