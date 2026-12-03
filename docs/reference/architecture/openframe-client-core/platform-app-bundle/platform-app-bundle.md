# Platform App Bundle

The Platform App Bundle module provides a small, filesystem-oriented interface for inspecting application bundles used by the OpenFrame client. It reads identity and release metadata from a bundle's `Contents/Info.plist` file and, on Unix platforms, reports the bundle's filesystem owner.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of this repository's OpenFrame client. It is intentionally narrow: it does not install, launch, modify, or remove bundles. Its responsibility is to expose reliable metadata for higher-level platform and update workflows.

Source implementation: [OpenFrame OSS Library `app_bundle.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/app_bundle.rs)

## Purpose And Scope

A platform application bundle is treated as a directory with a conventional macOS-style layout:

```text
<Application Bundle>/
└── Contents/
    └── Info.plist
```

The module exposes three read operations:

- `bundle_id` reads the `CFBundleIdentifier` string.
- `short_version` reads the `CFBundleShortVersionString` string.
- `owner_uid` reads the filesystem owner UID on Unix platforms.

The first two functions inspect the bundle metadata file. `owner_uid` inspects filesystem metadata for the bundle path itself. These operations are independent, so callers can request only the data needed for a particular platform check or update decision.

## Position In The Client Runtime

The module belongs to the platform layer of the OpenFrame client supplied by the upstream library. The tenant repository packages and runs that client rather than reimplementing bundle parsing locally. The returned values can be consumed by platform installation, update, process, permission, or package-management workflows, but this module itself has no orchestration logic.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Platform["Platform Layer"]
    Platform --> Bundle["Platform App Bundle"]
    Bundle --> Plist["Contents/Info.plist"]
    Bundle --> Metadata["Filesystem Metadata"]
    Bundle --> Identity["Bundle Identity"]
    Bundle --> Version["Short Version"]
    Bundle --> Owner["Owner UID"]
```

## Architecture Overview

The implementation consists of one public metadata helper and three public functions:

```mermaid
flowchart TD
    Caller["Platform Caller"] --> BundleId["bundle_id(bundle)"]
    Caller --> ShortVersion["short_version(bundle)"]
    Caller --> OwnerUid["owner_uid(bundle)"]
    BundleId --> InfoString["info_string(bundle, CFBundleIdentifier)"]
    ShortVersion --> InfoStringVersion["info_string(bundle, CFBundleShortVersionString)"]
    InfoString --> InfoPlist["Read Contents/Info.plist"]
    InfoStringVersion --> InfoPlist
    OwnerUid --> FsMetadata["Read Bundle Filesystem Metadata"]
    InfoPlist --> StringResult["Result<String>"]
    FsMetadata --> UidResult["Result<u32>"]
```

### Public Functions

| Function | Return Type | Input | Responsibility |
|---|---|---|---|
| `bundle_id` | `Result<String>` | `&Path` | Reads the bundle identifier from `CFBundleIdentifier`. |
| `short_version` | `Result<String>` | `&Path` | Reads the user-facing short version from `CFBundleShortVersionString`. |
| `owner_uid` | `Result<u32>` on Unix | `&Path` | Reads the Unix owner UID of the bundle path. |

The functions use `anyhow::Result`, allowing callers to propagate errors while retaining contextual messages about the path or missing metadata key.

## Metadata Resolution

`bundle_id` and `short_version` delegate to the private `info_string` helper. That helper performs the same resolution sequence for both keys:

1. Append `Contents/Info.plist` to the supplied bundle path.
2. Parse the property-list file with `plist::Value::from_file`.
3. Require the root value to be a dictionary.
4. Look up the requested key.
5. Require the value to be a string.
6. Return an owned `String`.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Module as Platform App Bundle
    participant File as Info.plist
    Caller->>Module: Request bundle identity or short version
    Module->>Module: Build Contents/Info.plist path
    Module->>File: Read and parse property list
    File-->>Module: Property-list value
    Module->>Module: Require dictionary and string key
    Module-->>Caller: Result<String> or contextual error
```

The helper does not apply normalization, version comparison, fallback keys, or default values. The value returned is the string stored in the property list.

## Filesystem Ownership Resolution

On Unix platforms, `owner_uid` calls `std::fs::metadata` for the bundle path and obtains the owner through `std::os::unix::fs::MetadataExt::uid`. It reports the owner of the bundle directory or filesystem object supplied by the caller, not an owner value stored in `Info.plist`.

```mermaid
flowchart TD
    Start["Bundle Path"] --> MetadataRead["Read Filesystem Metadata"]
    MetadataRead --> UnixOwner["Extract Unix UID"]
    UnixOwner --> Success["Return Result<u32>"]
    MetadataRead --> Failure["Return Contextual Error"]
```

The function is compiled only when the Unix configuration is active. Code that must be portable across all supported operating systems should treat `owner_uid` as a Unix-specific capability and use the platform layer's appropriate alternative where one exists.

## Error Behavior

The module fails explicitly rather than silently returning empty or synthetic metadata.

### Property-List Errors

`bundle_id` and `short_version` return an error when:

- the bundle path cannot be used to locate `Contents/Info.plist`;
- the property-list file cannot be read;
- the property-list content cannot be parsed;
- the root value is not a dictionary;
- the requested key is absent; or
- the requested key exists but is not a string.

Read failures include the resolved `Info.plist` path in their context. Missing or incorrectly typed values produce an error that identifies the missing key and the metadata file.

### Filesystem Errors

`owner_uid` returns an error when filesystem metadata for the supplied bundle path cannot be read. The error includes the bundle path, which helps distinguish an inaccessible bundle from a malformed property list.

There are no retries, repairs, quarantine operations, or fallback paths in this module. Recovery and user-facing remediation belong to the caller.

## Data And Control Flow

The normal metadata path is deliberately read-only:

```mermaid
flowchart LR
    Input["Bundle Path"] --> PathBuild["Resolve Contents/Info.plist"]
    PathBuild --> Parse["Parse Property List"]
    Parse --> Dictionary["Read Dictionary Entry"]
    Dictionary --> Validate["Require String Value"]
    Validate --> Output["Return Bundle Metadata"]
    Parse -.-> Error["Contextual Error"]
    Dictionary -.-> Error
    Validate -.-> Error
    Input --> OwnerPath["Read Filesystem Metadata"]
    OwnerPath --> Uid["Extract Unix UID"]
    Uid --> OwnerOutput["Return Owner Metadata"]
    OwnerPath -.-> OwnerError["Contextual Error"]
```

The two metadata paths share only the input path. Property-list parsing and filesystem ownership lookup do not depend on one another.

## Integration With Platform Workflows

The module is a building block for the broader OpenFrame client platform surface. A higher-level workflow can use its results to answer questions such as:

- Which application bundle is present at a candidate path?
- Which short version should be reported or compared?
- Which Unix account owns the installed bundle?
- Does a bundle's identity or ownership match an expected installation state?

Those decisions are outside the module. In particular, the module does not decide whether a bundle is current, whether it is safe to replace, whether it should be launched, or whether ownership should be changed.

```mermaid
flowchart TD
    Candidate["Candidate Bundle Path"] --> InspectId["Read Bundle ID"]
    Candidate --> InspectVersion["Read Short Version"]
    Candidate --> InspectOwner["Read Owner UID"]
    InspectId --> Decision["Higher-Level Platform Decision"]
    InspectVersion --> Decision
    InspectOwner --> Decision
    Decision --> Update["Update, Validate, or Report"]
```

## Contract And Invariants

Callers can rely on the following behavior:

- The bundle path is interpreted as a directory containing `Contents/Info.plist`.
- `CFBundleIdentifier` must be represented as a string for `bundle_id` to succeed.
- `CFBundleShortVersionString` must be represented as a string for `short_version` to succeed.
- Returned strings are owned values and are not borrowed from the parsed property-list tree.
- `owner_uid` reports the UID associated with the exact path passed to it.
- Metadata operations do not mutate the bundle or its filesystem metadata.
- Missing data is represented as an error, not as an empty string, zero UID, or default version.

## Testing Considerations

The source file declares a colocated test module from `app_bundle_tests.rs`. Tests for this module should cover both valid bundle layouts and failure behavior, including:

- reading a valid bundle identifier;
- reading a valid short version;
- rejecting a missing `Info.plist`;
- rejecting malformed property-list content;
- rejecting a non-dictionary property-list root;
- rejecting missing keys;
- rejecting non-string key values; and
- reading the bundle owner on Unix systems.

Tests should use temporary bundle paths and should avoid changing host application bundles. Ownership assertions are platform-sensitive and may require Unix-only test configuration.

## Operational Guidance

When diagnosing a failed lookup, inspect the path supplied by the caller first. The expected metadata path is the bundle path followed by `Contents/Info.plist`. If the file exists, validate that it is a readable property list whose root is a dictionary and that the requested key contains a string.

For an ownership failure on Unix, verify that the process can stat the bundle path. A successful property-list read does not guarantee that ownership metadata can be read, because the operations access different filesystem objects and use different system calls.

## Dependency And Delivery Context

This module is part of the upstream `openframe_agent_lib` client implementation consumed by OpenFrame OSS Tenant. The tenant's ecosystem metadata records the Cargo dependency on `openframe_agent_lib` at version `v0.0.5`. The module itself has two focused implementation dependencies:

- `anyhow` supplies contextual `Result`-based error handling.
- `plist` parses the bundle's property-list metadata.

The Rust standard library supplies path handling, filesystem metadata access, and Unix UID extraction. No network service, database, message broker, or tenant-specific configuration is required to execute these functions.

## Summary

Platform App Bundle is a small, read-only adapter between application-bundle conventions and the OpenFrame client platform layer. It centralizes the rules for locating `Contents/Info.plist`, extracting bundle identity and short version, and obtaining Unix ownership. By returning contextual errors and avoiding policy decisions, it gives higher-level installation and update components a predictable metadata contract without coupling those workflows to property-list or filesystem details.
