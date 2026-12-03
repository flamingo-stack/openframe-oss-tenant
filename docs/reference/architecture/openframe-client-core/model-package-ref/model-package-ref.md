# Model Package Ref

## Overview

The Model Package Ref module defines the canonical identity of an installable package for the OpenFrame client. It is implemented in the `openframe_agent_lib` artifact consumed by the `openframe-client` runtime and provides three related capabilities:

- A tagged, serializable package reference for supported package managers.
- A package-manager-specific kind for Homebrew packages.
- Comparison semantics that account for Winget's case-insensitive identifiers.

The source implementation is [`package_ref.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/package_ref.rs) in OpenFrame OSS Library.

## Purpose and Scope

A package reference is a stable identity used when the client needs to describe, compare, adopt, install, update, or otherwise correlate a package. The reference identifies a package through its package-manager namespace and manager-specific identifier rather than through a platform-independent display name.

The module deliberately keeps the model small. It does not resolve packages, query a package manager, install software, or perform version comparison. Those responsibilities belong to higher-level package-management services. Model Package Ref only represents identity and defines the equality-like operation required by callers that need manager-aware matching.

## Architecture Overview

Model Package Ref sits at the model boundary between serialized messages and package-management behavior. Its data types can be embedded in larger request or status models, while its `matches` operation provides normalized identity comparison for callers.

```mermaid
flowchart LR
    Wire["Serialized package reference"] --> Decode["Serde deserialization"]
    Decode --> Model["PackageRef model"]
    Model --> Match["matches comparison"]
    Model --> Encode["Serde serialization"]
    Match --> PackageFlow["Package-management workflow"]
    Encode --> WireOut["Serialized package reference"]
```

### Source and Runtime Boundary

The module is authored in the OpenFrame OSS Library and is assembled into the Rust client library used by OpenFrame client processes. The repository ecosystem records the consumed Rust artifact as `openframe_agent_lib` version `v0.0.5`. The source file is therefore an upstream library component, while its runtime role is in the client package-management domain.

## Data Model

### `PackageRef`

`PackageRef` is a tagged Rust enum with three variants:

| Variant | Tag value | Fields | Identity rule |
|---|---|---|---|
| `Winget` | `WINGET` | `id: String` | The identifier is compared case-insensitively. |
| `Brew` | `BREW` | `kind: BrewKind`, `name: String` | The kind and name are compared as written. |
| `Choco` | `CHOCO` | `id: String` | The identifier is compared as written. |

The `manager` field is the discriminator because the enum uses Serde's internally tagged representation. Enum and variant names are serialized in uppercase through `rename_all = "UPPERCASE"`.

### `BrewKind`

`BrewKind` identifies which Homebrew package namespace contains the package:

| Variant | Serialized value | Meaning |
|---|---|---|
| `Formula` | `FORMULA` | A command-line or library-oriented Homebrew formula. |
| `Cask` | `CASK` | A Homebrew cask, commonly used for graphical applications or packaged binaries. |

`BrewKind` is copyable and hashable, which allows it to participate in value-based package identity and collection keys.

## Serialized Representation

The model derives `Serialize` and `Deserialize` for both `PackageRef` and `BrewKind`. The following examples show the wire shape implied by the Serde attributes.

### Winget

```json
{
  "manager": "WINGET",
  "id": "Microsoft.VisualStudioCode"
}
```

### Homebrew Formula

```json
{
  "manager": "BREW",
  "kind": "FORMULA",
  "name": "jq"
}
```

### Homebrew Cask

```json
{
  "manager": "BREW",
  "kind": "CASK",
  "name": "visual-studio-code"
}
```

### Chocolatey

```json
{
  "manager": "CHOCO",
  "id": "git"
}
```

These examples describe serialization produced by the model attributes. Validation of identifiers, package availability, and manager-specific naming rules is outside this module.

## Matching Semantics

The `PackageRef::matches` method compares two package references as follows:

1. If both references are `Winget`, their `id` values are compared with ASCII case folding through `eq_ignore_ascii_case`.
2. Every other comparison uses normal enum equality.
3. Different package-manager variants do not match.
4. Homebrew `kind` and `name` values remain case-sensitive because they use normal equality.
5. Chocolatey identifiers remain case-sensitive because they use normal equality.

The method is symmetric for equivalent inputs: the special case applies whenever both operands are Winget references, regardless of operand order.

```mermaid
flowchart TD
    Start["Receive two PackageRef values"] --> SameWinget{{"Both are Winget?"}}
    SameWinget -->|"Yes"| Fold["Compare ids case-insensitively"]
    SameWinget -->|"No"| Equality["Use enum equality"]
    Fold --> Result["Return match result"]
    Equality --> Result
```

### Matching Examples

| Left reference | Right reference | Result | Reason |
|---|---|---:|---|
| `Winget { id: "Git.Git" }` | `Winget { id: "git.git" }` | Match | Winget identifiers ignore ASCII case. |
| `Winget { id: "Git.Git" }` | `Winget { id: "Git.Git" }` | Match | Identical references match. |
| `Winget { id: "Git.Git" }` | `Winget { id: "GitHub.Git" }` | No match | The identifiers differ beyond case. |
| `Brew { kind: Formula, name: "jq" }` | `Brew { kind: Formula, name: "JQ" }` | No match | Homebrew names use ordinary equality. |
| `Brew { kind: Formula, name: "foo" }` | `Brew { kind: Cask, name: "foo" }` | No match | Formula and cask are distinct identities. |
| `Choco { id: "Git" }` | `Choco { id: "git" }` | No match | Chocolatey identifiers use ordinary equality. |
| `Winget { id: "git" }` | `Choco { id: "git" }` | No match | Manager variants are distinct. |

## Component Reference

### `PackageRef`

`PackageRef` is the primary public model. It derives `Debug`, `Clone`, `PartialEq`, `Eq`, `Hash`, `Serialize`, and `Deserialize`. These traits support diagnostic output, value copying, ordinary equality, use as a hash key, and wire-format conversion.

Its variants are:

```rust
pub enum PackageRef {
    Winget { id: String },
    Brew { kind: BrewKind, name: String },
    Choco { id: String },
}
```

### `BrewKind`

`BrewKind` is a compact public enum for distinguishing Homebrew formula and cask identities. It derives `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, `Hash`, `Serialize`, and `Deserialize`.

```rust
pub enum BrewKind {
    Formula,
    Cask,
}
```

### `matches`

`matches(&self, other: &PackageRef) -> bool` is the module's only behavior beyond derived traits. It intentionally differs from direct `PartialEq` only for two Winget references whose identifiers differ only by ASCII letter case.

```rust
pub fn matches(&self, other: &PackageRef) -> bool {
    match (self, other) {
        (PackageRef::Winget { id: a }, PackageRef::Winget { id: b }) => {
            a.eq_ignore_ascii_case(b)
        }
        _ => self == other,
    }
}
```

## Package-Management Interaction

The package-management portion of the client has separate concerns for package-manager discovery, adoption, update ordering, status reporting, and reporting. Model Package Ref supplies the identity value used by those concerns; it does not own their lifecycle or side effects.

```mermaid
flowchart TD
    Event["Package operation event"] --> Ref["Deserialize PackageRef"]
    Ref --> Discover["Select manager-specific handling"]
    Discover --> Compare["Match against local package identity"]
    Compare --> Adopt["Adoption flow"]
    Compare --> Update["Update flow"]
    Adopt --> Status["Operation status"]
    Update --> Status
    Status --> Serialize["Serialize result or follow-up message"]
```

The surrounding client module tree includes package adoption and package update models and services. Those modules can carry package references through their own messages and state transitions, but their operational behavior is outside the scope of this model.

## Invariants and Design Decisions

### Manager Is Part of Identity

A package identifier is interpreted within a manager namespace. The same text does not represent the same package when paired with different manager tags. For example, a Winget identifier and a Chocolatey identifier with the same spelling do not match.

### Homebrew Kind Is Part of Identity

Homebrew formulae and casks are represented separately. A formula named `foo` and a cask named `foo` are therefore different references.

### Comparison Normalization Is Narrow

Only Winget identifiers receive case-insensitive comparison. The implementation uses `eq_ignore_ascii_case`, not Unicode case folding or general normalization. All other fields retain their written form for matching.

### Serialization Uses Stable Uppercase Tags

The uppercase `manager` and `kind` values are part of the wire contract. Consumers should preserve these tags when producing or storing serialized references.

### Model Values Are Immutable by Operation

`matches` borrows both references and returns a boolean. It does not modify either value, perform I/O, access a package manager, or resolve aliases.

## Error and Edge-Case Considerations

- An empty `id` or `name` is representable by the Rust types because the fields are plain `String`; this module does not reject it.
- Whitespace, punctuation, and manager-specific identifier validity are not normalized here.
- Winget matching ignores ASCII letter case but does not imply trimming or alias resolution.
- A malformed or unsupported serialized manager value is handled by Serde deserialization failure rather than by `matches`.
- Serialization and deserialization errors are supplied by the surrounding Serde integration; Model Package Ref does not define a custom error type.

## Testing Implications

The source file declares a dedicated test module through `package_ref_tests.rs`. Tests for this module should preserve the following behavioral contract:

- Each variant serializes with the expected uppercase manager tag.
- Brew formula and cask references serialize with the expected uppercase kind tag.
- Each serialized form deserializes back to the corresponding value.
- Identical references match.
- Winget references match when only ASCII case differs.
- Winget references do not match when their identifiers differ materially.
- Brew and Chocolatey comparisons remain case-sensitive.
- References from different managers never match.
- Brew formula and cask references with the same name do not match.

## Operational Guidance

When constructing a package reference, select the variant that corresponds to the actual package manager and provide the manager's canonical identifier. Use `matches` when comparing a requested package with a discovered or persisted package identity. Use direct equality only when the caller specifically needs exact representation equality, including the original casing of a Winget identifier.

For changes to this module, review both sides of the wire contract: the Rust enum representation and any package operation messages that carry it. In particular, changing a variant name, Serde tag, field name, or case-normalization rule can affect persisted state and messages exchanged by client components.

## Summary

Model Package Ref is the compact identity layer for package-manager-aware client operations. `PackageRef` represents Winget, Homebrew, and Chocolatey packages; `BrewKind` distinguishes Homebrew formulae from casks; and `matches` provides the one normalization exception required by Winget identifiers. Serialization is uppercase and internally tagged, while package discovery, installation, adoption, updating, and status reporting remain responsibilities of higher-level client modules.
