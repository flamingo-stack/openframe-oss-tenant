# Platform App Bundle

The Platform App Bundle module provides small, focused helpers for inspecting application bundles used by the OpenFrame client. It reads macOS-style bundle metadata from an `Info.plist` file and exposes the bundle owner on Unix systems.

The implementation is part of the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository's OpenFrame client. Its responsibilities are deliberately limited to filesystem access, property-list parsing, and contextual error reporting. It does not modify bundles, launch applications, or manage installation state.

## Purpose and Scope

Platform App Bundle centralizes three pieces of bundle identity and ownership information:

- **Bundle identifier**: Reads `CFBundleIdentifier` from `Contents/Info.plist`.
- **Short version**: Reads `CFBundleShortVersionString` from `Contents/Info.plist`.
- **Owner UID**: On Unix targets, reads the filesystem owner UID of the bundle path.

These values can support platform installation detection, update gating, ownership checks, and application lifecycle workflows elsewhere in the OpenFrame client. The module itself has no network, database, service-manager, or process-management responsibilities.

## Architecture Overview

The module has a narrow adapter boundary around a bundle path. The two metadata functions share one private reader, while ownership uses filesystem metadata directly on Unix platforms.

```mermaid
flowchart TD
    Caller["OpenFrame Client Caller"] --> BundleApi["Platform App Bundle API"]
    BundleApi --> BundleId["bundle_id"]
    BundleApi --> ShortVersion["short_version"]
    BundleApi --> OwnerUid["owner_uid"]
    BundleId --> InfoReader["info_string"]
    ShortVersion --> InfoReader
    InfoReader --> InfoPlist["Contents/Info.plist"]
    InfoPlist --> PlistParser["plist Parser"]
    OwnerUid --> FilesystemMetadata["Filesystem Metadata"]
```

### Runtime Artifact Boundary

The source file is maintained by the OpenFrame OSS Library and consumed at runtime through the `openframe_agent_lib` artifact by the client in this repository. The implementation source is available at [Platform App Bundle source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/app_bundle.rs).

```mermaid
flowchart LR
    TenantClient["OpenFrame OSS Tenant Client"] --> AgentLibrary["openframe_agent_lib"]
    AgentLibrary --> BundleModule["Platform App Bundle"]
    BundleModule --> OperatingSystem["Client Operating System"]
```

## Components

### `bundle_id`

`bundle_id(bundle: &Path) -> Result<String>` returns the bundle identifier stored under `CFBundleIdentifier` in the bundle's `Contents/Info.plist` file.

The function delegates all parsing and validation to the shared `info_string` helper. It succeeds only when the file is readable, represents a property-list value with a dictionary root, contains the requested key, and stores that key as a string.

### `short_version`

`short_version(bundle: &Path) -> Result<String>` returns the user-facing short version stored under `CFBundleShortVersionString` in the same property-list file.

It follows the same validation and error behavior as `bundle_id`, ensuring callers receive a consistent result when a bundle is missing, malformed, or incomplete.

### `owner_uid`

`owner_uid(bundle: &Path) -> Result<u32>` is compiled on Unix targets and returns the filesystem UID associated with the bundle path.

The function calls filesystem metadata APIs and extracts the Unix UID through `MetadataExt`. It checks the bundle path itself rather than the `Info.plist` file, so the result describes ownership of the bundle directory or path supplied by the caller.

### `info_string`

`info_string(bundle: &Path, key: &str) -> Result<String>` is the shared private implementation for string-valued property-list lookups.

It constructs the metadata path as:

```text
<bundle>/Contents/Info.plist
```

The helper then:

1. Reads and parses the property list.
2. Requires a dictionary at the root of the parsed value.
3. Looks up the requested key.
4. Requires the value to be a string.
5. Copies the string into an owned `String`.
6. Adds contextual errors identifying either the unreadable file or the missing/non-string key.

## Data Flow

```mermaid
sequenceDiagram
    participant Caller as "Client Caller"
    participant Module as "Platform App Bundle"
    participant FS as "Filesystem"
    participant Plist as "plist Parser"

    Caller->>Module: Request bundle identifier or short version
    Module->>Module: Build Contents/Info.plist path
    Module->>FS: Read Info.plist
    FS-->>Module: File contents or read error
    Module->>Plist: Parse property list
    Plist-->>Module: Dictionary or parse error
    Module->>Module: Find requested string key
    Module-->>Caller: String result or contextual error
```

For ownership lookup, the path does not pass through property-list parsing:

```mermaid
flowchart TD
    Start["Bundle Path"] --> Metadata["Read Filesystem Metadata"]
    Metadata --> Uid["Extract Unix UID"]
    Uid --> Result["Return Result<u32>"]
    Metadata --> Error["Return Contextual Error"]
```

## Processing and Error Behavior

The module uses `anyhow::Result` for fallible operations and attaches path-specific context to low-level failures. This preserves the original failure while making operational diagnostics actionable.

```mermaid
flowchart TD
    Input["Receive Bundle Path"] --> Select["Select Metadata Key"]
    Select --> Construct["Construct Info.plist Path"]
    Construct --> Read["Read Property List"]
    Read --> ReadOk{{"Readable?"}}
    ReadOk -->|"No"| ReadFailure["Error: Cannot Read Info.plist"]
    ReadOk -->|"Yes"| Dictionary["Access Root Dictionary"]
    Dictionary --> Key["Find Requested Key"]
    Key --> Valid{{"String Value Present?"}}
    Valid -->|"No"| KeyFailure["Error: Missing or Invalid Key"]
    Valid -->|"Yes"| Success["Return Owned String"]
```

The primary failure cases are:

- The bundle path does not exist or `Contents/Info.plist` cannot be read.
- The property list cannot be parsed.
- The property-list root is not a dictionary.
- The requested metadata key is absent.
- The requested metadata value is not a string.
- Unix metadata cannot be read for `owner_uid`.

The implementation does not normalize missing values, infer defaults, or silently return an empty string. Callers must handle the returned error when bundle metadata is unavailable or invalid.

## Platform Behavior

### Bundle Metadata

`bundle_id` and `short_version` use the conventional application-bundle layout and are available wherever the Rust module is compiled. Their runtime usefulness depends on the supplied path containing a compatible `Contents/Info.plist` structure.

### Unix Ownership

`owner_uid` is guarded by `#[cfg(unix)]`. It is therefore included only for Unix builds and uses Unix-specific metadata extensions. The function returns a numeric UID without translating it into a username or applying an authorization policy.

The source shown for this module does not define a Windows equivalent. Windows-specific ownership or identity behavior must be handled by the platform layer that calls this module.

## Integration Points

Platform App Bundle is a low-level utility. Likely consumers in the surrounding client platform area include workflows that need to identify installed application bundles, compare versions, or determine whether filesystem ownership is suitable for an operation. The module tree also contains separate installation, update, directory, permission, and tool-management areas; those concerns remain outside this module.

A typical integration sequence is:

```mermaid
flowchart LR
    Detect["Installation Detection"] --> BundlePath["Resolve Bundle Path"]
    BundlePath --> Identity["Read Bundle ID and Version"]
    Identity --> Decision["Compare or Gate Operation"]
    Decision --> Ownership["Optionally Check Owner UID"]
    Ownership --> Action["Continue Platform Operation"]
```

The helpers are read-only from the module's perspective. Any subsequent update, removal, permission change, or process launch must be performed by a separate platform component.

## API Summary

| Function | Availability | Input | Output | External Effect |
|---|---|---|---|---|
| `bundle_id` | All builds | Bundle path | `Result<String>` | Reads `Contents/Info.plist` |
| `short_version` | All builds | Bundle path | `Result<String>` | Reads `Contents/Info.plist` |
| `owner_uid` | Unix builds | Bundle path | `Result<u32>` | Reads filesystem metadata |

## Testing Considerations

The source includes a test module in `app_bundle_tests.rs`, selected through the Rust module path attribute. Tests for this module should focus on observable path and metadata behavior:

- Valid bundle identifier extraction.
- Valid short-version extraction.
- Missing `Info.plist` handling.
- Invalid or non-dictionary property-list handling.
- Missing keys and non-string values.
- Unix owner UID extraction.
- Error messages that retain the relevant path context.

Because the functions read the filesystem, tests should construct temporary bundle-like directory trees rather than depend on a developer workstation's installed applications.

## Operational Guidance

Callers should treat the returned values as inspection results, not as authorization decisions. In particular:

- Validate that the path is the intended bundle before using its identity.
- Handle missing or malformed metadata explicitly.
- Do not assume the short version is a complete semantic version.
- Use `owner_uid` only where Unix ownership is meaningful.
- Keep mutation and privilege decisions in the responsible platform modules.

## Design Summary

Platform App Bundle follows a small, composable design:

- **Single responsibility**: bundle metadata and ownership inspection only.
- **Shared parsing path**: both string accessors use `info_string`.
- **Explicit failures**: missing or malformed metadata produces an error.
- **Platform gating**: Unix-only code is isolated with conditional compilation.
- **Minimal coupling**: the module depends on a path, filesystem metadata, property-list parsing, and error context rather than higher-level client services.

This boundary allows higher-level OpenFrame client workflows to reason about application identity without duplicating bundle layout or property-list parsing logic.
