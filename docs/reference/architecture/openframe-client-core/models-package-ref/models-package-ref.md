# Models Package Ref

The Models Package Ref module defines the canonical package identity used by the OpenFrame client when it refers to software managed by supported package managers. It provides a serializable `PackageRef` enum for Windows and macOS package targets, a `BrewKind` discriminator for Homebrew packages, and a manager-aware `matches` operation for comparing package references.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed at runtime by the OpenFrame client in this repository. The source is [package_ref.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_ref.rs).

## Purpose and Scope

Models Package Ref is a data-model module rather than a package-manager executor. Its responsibilities are to:

- Represent a package managed by Winget, Homebrew, or Chocolatey.
- Preserve the package-manager-specific identifier or name.
- Distinguish Homebrew formulas from casks.
- Serialize and deserialize references through Serde-compatible wire data.
- Compare references using the identifier rules of the selected manager.

Package installation, update, adoption, and reporting are handled by services around this model. The model supplies those services with a stable value object that can be embedded in commands, status messages, persisted state, or API payloads.

## Module Architecture

The module has one primary sum type and one supporting enum. `PackageRef` owns the manager-specific identity, while `BrewKind` refines the Homebrew variant.

```mermaid
flowchart TD
    PackageRef["PackageRef"] --> Winget["Winget: id"]
    PackageRef --> Brew["Brew: kind, name"]
    PackageRef --> Choco["Choco: id"]
    Brew --> BrewKind["BrewKind"]
    BrewKind --> Formula["Formula"]
    BrewKind --> Cask["Cask"]
```

### Core Types

#### PackageRef

`PackageRef` is an enum with three variants:

| Variant | Fields | Meaning |
| --- | --- | --- |
| `Winget` | `id: String` | A Windows package identified by its Winget package ID. |
| `Brew` | `kind: BrewKind`, `name: String` | A Homebrew package identified by its formula or cask kind and name. |
| `Choco` | `id: String` | A Windows package identified by its Chocolatey package ID. |

The enum derives `Debug`, `Clone`, `PartialEq`, `Eq`, `Hash`, `Serialize`, and `Deserialize`. These traits make the type suitable for diagnostics, copying, exact equality, hash-based collections, and Serde-based transport or persistence.

#### BrewKind

`BrewKind` identifies the Homebrew package namespace:

| Variant | Meaning |
| --- | --- |
| `Formula` | A command-line or library-oriented Homebrew formula. |
| `Cask` | A graphical application or other Homebrew cask. |

`BrewKind` derives `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `Serialize`, and `Deserialize`. It is `Copy` because it is a small, field-less discriminator.

## Wire Representation

`PackageRef` uses an internally tagged Serde representation:

- The discriminator field is `manager`.
- Variant names are serialized in uppercase because of `rename_all = "UPPERCASE"`.
- `BrewKind` values are also serialized in uppercase.

The resulting shape is manager-specific. Illustrative payloads are shown below; the field names and capitalization come directly from the source attributes.

```json
{
  "manager": "WINGET",
  "id": "Microsoft.VisualStudioCode"
}
```

```json
{
  "manager": "BREW",
  "kind": "CASK",
  "name": "visual-studio-code"
}
```

```json
{
  "manager": "CHOCO",
  "id": " vscode "
}
```

The final example intentionally demonstrates that the model stores the supplied string. `PackageRef` does not trim, normalize, or otherwise rewrite identifiers during construction or serialization.

## Matching Semantics

The `PackageRef::matches` method compares two package references according to the following rules:

1. Two `Winget` references match when their `id` values are equal under ASCII case-insensitive comparison.
2. Every other comparison uses derived structural equality.
3. A difference in manager variant never matches.
4. Two Homebrew references must have equal `BrewKind` values and equal names as written.
5. Two Chocolatey references must have equal IDs as written.
6. A Homebrew reference does not match a Winget or Chocolatey reference, even if their textual names happen to be equal.

The method deliberately applies case-insensitivity only to Winget IDs. This prevents a broad normalization policy from changing the meaning of Homebrew names or Chocolatey IDs.

```mermaid
flowchart TD
    Start["Compare two PackageRef values"] --> SameWinget{{"Both are Winget?"}}
    SameWinget -->|"Yes"| IgnoreCase["Compare IDs with ASCII case folding"]
    SameWinget -->|"No"| Structural["Use structural equality"]
    IgnoreCase --> Result["Return match result"]
    Structural --> Result
```

### Comparison Matrix

| Left reference | Right reference | Comparison rule |
| --- | --- | --- |
| `Winget` | `Winget` | IDs compare case-insensitively using ASCII rules. |
| `Brew` | `Brew` | `BrewKind` and `name` compare exactly. |
| `Choco` | `Choco` | IDs compare exactly. |
| Any manager | Different manager | No match because enum variants differ. |

## Data Flow Through the Client

Models Package Ref sits between package-oriented client services and serialized messages or persisted records. The model itself does not perform network or filesystem operations.

```mermaid
flowchart LR
    Command["Package command or inventory"] --> Construct["Construct PackageRef"]
    Construct --> Compare["Compare with matches"]
    Construct --> Serialize["Serialize with Serde"]
    Serialize --> Message["Client message or stored payload"]
    Message --> Deserialize["Deserialize PackageRef"]
    Deserialize --> Service["Package manager service"]
    Compare --> Decision["Determine same package target"]
```

The package-manager services listed in the module tree, including package adoption and package update flows, can use the value model to identify targets. The exact orchestration, command execution, retry behavior, and status reporting remain outside this module.

## Interaction With Related Client Areas

The module tree shows several client areas that conceptually surround Models Package Ref:

- Package adoption and package update messages carry package-management intent and status.
- Package manager services interpret package references while coordinating adoption or updates.
- Installed-tool and tool-installation models represent a related but different domain: managed OpenFrame tools rather than generic package-manager identities.
- Delivery and result models report outcomes; they do not change the identity semantics defined here.

These relationships are boundaries rather than direct API claims. Models Package Ref remains intentionally small so that higher-level services can compose it without coupling identity comparison to package-manager execution.

## Construction and Usage Pattern

A caller creates the appropriate enum variant and then uses `matches` when it needs identity-aware comparison.

```rust
use openframe_agent_lib::models::package_ref::{BrewKind, PackageRef};

let requested = PackageRef::Winget {
    id: "Microsoft.VisualStudioCode".to_owned(),
};
let reported = PackageRef::Winget {
    id: "microsoft.visualstudiocode".to_owned(),
};

assert!(requested.matches(&reported));

let brew_app = PackageRef::Brew {
    kind: BrewKind::Cask,
    name: "visual-studio-code".to_owned(),
};
let brew_formula = PackageRef::Brew {
    kind: BrewKind::Formula,
    name: "visual-studio-code".to_owned(),
};

assert!(!brew_app.matches(&brew_formula));
```

The import path in the example reflects the library namespace represented by the supplied source component. Callers in this repository may access it through the dependency and local module re-exports used by the OpenFrame client.

## Invariants and Design Decisions

### Manager Identity Is Part of the Value

The manager is encoded by the enum variant, not merely by a field. This makes cross-manager comparisons fail naturally through structural equality and prevents accidental equivalence between package ecosystems.

### Winget IDs Are Case-Insensitive

Winget package IDs are matched with `eq_ignore_ascii_case`. This behavior is narrow and explicit: it applies only when both operands are `PackageRef::Winget`.

### Homebrew Kind Is Significant

A formula and a cask with the same textual name are different package targets. `BrewKind` is therefore part of the `Brew` value and participates in equality and matching.

### No Implicit Normalization

The module does not trim whitespace, canonicalize punctuation, parse versions, or resolve aliases. Those policies, if required, belong in the package-manager integration layer so that this model remains predictable and lossless.

## Error and Boundary Behavior

The supplied implementation has no fallible constructor and no custom validation method. Any validation of an identifier, manager support, platform compatibility, or package availability must occur before or after this model is used.

Serde deserialization can still fail when incoming data does not conform to the tagged enum shape or contains an unknown manager or brew kind. Once a value has been successfully deserialized, `matches` returns a boolean and does not produce an error.

## Testing Considerations

The source includes a test module at `package_ref_tests.rs`. Tests for this module should cover:

- Round-trip serialization and deserialization for every `PackageRef` variant.
- Uppercase wire values for `manager` and `BrewKind`.
- Case-insensitive matching of Winget IDs.
- Case-sensitive matching of Chocolatey IDs.
- Exact matching of Homebrew kind and name.
- Rejection of cross-manager matches.
- Preservation of strings without implicit trimming or normalization.

A useful test table is:

| Case | Expected result |
| --- | --- |
| Winget IDs differ only by ASCII case | Match |
| Winget IDs differ by another character | No match |
| Same Brew kind and name | Match |
| Same Brew name but different kind | No match |
| Same Choco ID with different case | No match |
| Same text across different managers | No match |

## Operational Role

At runtime, Models Package Ref contributes identity and wire compatibility to the OpenFrame client. It has no background task, external connection, platform-specific behavior, or side effect. Its operational importance comes from being shared by flows that need to determine whether a package reference in a command, inventory record, or update result denotes the same target.

```mermaid
flowchart TD
    Input["Incoming package identity"] --> Decode["Serde decode"]
    Decode --> ValidValue["PackageRef value"]
    ValidValue --> Matching["Manager-aware matching"]
    Matching --> PackageFlow["Adoption, update, or inventory flow"]
    PackageFlow --> Encode["Serde encode result or message"]
    Encode --> Output["Outgoing package identity"]
```

## Source and Version Context

The documented implementation comes from OpenFrame OSS Library source revision `7a569d782b661df3a80986fb78063b66ec1c244b`. This repository consumes the library's `openframe_agent_lib` artifact through the OpenFrame client. Changes to the upstream enum shape, Serde attributes, or matching behavior can affect client message compatibility and package-operation correlation, so those changes should be reviewed as wire-model changes rather than as a purely local refactor.
