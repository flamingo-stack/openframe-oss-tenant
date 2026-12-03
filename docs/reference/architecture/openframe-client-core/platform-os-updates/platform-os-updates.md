# Platform Os Updates

## Overview

The Platform Os Updates module is the platform boundary for collecting operating-system update information from the OpenFrame client. Its current implementation exposes one cross-platform entry point, `read`, that conditionally gathers Windows update inventory and evaluates whether the device can be managed for operating-system updates.

The module is intentionally small. It does not perform an update, schedule a reboot, publish a report, or persist inventory. Instead, it provides a platform-neutral result to higher-level client services. On non-Windows systems, it reports that this capability is unavailable by returning `None`.

The implementation is supplied by the OpenFrame OSS Library and consumed at runtime by the `openframe-client` application in this repository. The library artifact is pinned by the repository ecosystem to version `7.0.11`; the documented source revision is [`mod.rs` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_updates/mod.rs).

## Responsibilities

The module has three responsibilities:

1. Expose a stable `read` function to the rest of the client.
2. Select the platform-specific implementation at compile time.
3. Return both the Windows inventory and its manageability assessment when the target is Windows.

The module does not own the detailed Windows data model. That responsibility belongs to the Windows model and inventory-reading components represented in the surrounding module tree. It also does not own reporting. Reporting is handled by the client services that transform operating-system information into outbound messages.

## Architecture Overview

```mermaid
flowchart TD
    ClientService["OpenFrame Client Service"] --> OsUpdates["Platform Os Updates"]
    OsUpdates --> Read["read()"]
    Read --> PlatformGate{{"Windows target?"}}
    PlatformGate -->|"yes"| InventoryReader["Windows Inventory Reader"]
    InventoryReader --> Inventory["Windows Inventory"]
    Inventory --> Manageability["Manageability Evaluation"]
    Manageability --> Result["Inventory and Manageability"]
    PlatformGate -->|"no"| Unsupported["None"]
```

`read` acts as an adapter. Callers do not need to know whether the current binary was compiled for Windows or how Windows inventory is collected. They only need to handle an optional result.

## Public Interface

### `read`

`read` has the following effective Rust signature on every target platform:

```rust
pub fn read() -> Option<(WindowsInventory, Manageability)>
```

The return value has two layers of meaning:

- `Some((inventory, manageability))` means the target platform supports this collection path and the module produced a Windows inventory together with its manageability assessment.
- `None` means the target is not Windows and this platform implementation is not applicable.

The function does not expose an error result. Any detailed collection behavior, defaulting, or platform-specific failure handling is therefore encapsulated by the Windows inventory reader and its model layer rather than represented by this boundary function.

## Platform Selection

The implementation uses conditional compilation:

```rust
#[cfg(target_os = "windows")]
pub fn read() -> Option<(WindowsInventory, Manageability)> {
    let inventory = windows::read_inventory();
    let manageability = windows::manageability(&inventory);
    Some((inventory, manageability))
}

#[cfg(not(target_os = "windows"))]
pub fn read() -> Option<(WindowsInventory, Manageability)> {
    None
}
```

This design has two important properties:

- **Compile-time isolation:** Windows-specific collection is selected when the client is compiled for Windows. Non-Windows builds do not execute the Windows reader.
- **Stable caller contract:** Callers use the same function name and return shape regardless of the target operating system.

The module declares the `windows` submodule for the Windows inventory and manageability implementation. The current file imports `Manageability` and `WindowsInventory` from that submodule so the public signature remains concise.

## Data Flow

```mermaid
sequenceDiagram
    participant Service as "Client Service"
    participant Boundary as "Platform Os Updates"
    participant Reader as "Windows Inventory Reader"
    participant Evaluator as "Manageability Evaluator"
    Service->>Boundary: "read()"
    Boundary->>Reader: "read_inventory()"
    Reader-->>Boundary: "WindowsInventory"
    Boundary->>Evaluator: "manageability(inventory)"
    Evaluator-->>Boundary: "Manageability"
    Boundary-->>Service: "Some(inventory, manageability)"
```

For a non-Windows build, the flow terminates at the platform gate and returns `None` without invoking a Windows reader:

```mermaid
flowchart LR
    Caller["Caller"] --> Boundary["read()"]
    Boundary --> Gate{{"Non-Windows target?"}}
    Gate -->|"yes"| NoneValue["None"]
```

## Result Components

### Windows Inventory

`WindowsInventory` is the platform-specific snapshot produced by the Windows reader. The module tree associates this model with operating-system update facts such as applicable updates, update history, reboot state, system facts, Windows services, security signals, and scan dates. The boundary module returns the snapshot without reshaping it.

Because the current implementation delegates construction to `windows::read_inventory`, consumers should treat the inventory schema as owned by the Windows model and reader components. Changes to those components may alter the detail available in the snapshot without changing the role of this module.

### Manageability

`Manageability` is the assessment derived from the collected inventory. It communicates whether the device is suitable for operating-system update management and, when it is not, the reason or signals behind that decision.

The boundary computes manageability after inventory collection and passes the same inventory reference to the evaluator. This keeps the assessment tied to the exact snapshot returned to the caller.

## Integration With the Client

The Platform Os Updates module is one layer in a larger client flow:

```mermaid
flowchart TD
    WindowsReader["Windows Inventory Reader"] --> Boundary["Platform Os Updates"]
    Boundary --> OsReport["Operating-System Update Report Service"]
    OsReport --> Message["Operating-System Update Message"]
    Message --> Publisher["Operating-System Update Report Publisher"]
    Publisher --> Transport["Client Message Transport"]
```

The surrounding module tree identifies the following related areas:

- **Platform Os Updates Windows Read:** Reads the Windows inventory used by the Windows branch of `read`.
- **Platform Os Updates Windows Model:** Defines `WindowsInventory`, `Manageability`, and the supporting update, security, reboot, and system facts.
- **Platform Os Updates Windows Gate:** Provides the Windows manageability decision logic.
- **Services Os Updates Report:** Converts collected operating-system update information into a report.
- **Services Os Updates Message:** Defines the message-level representation, including update items, scan state, patch state, history, and Windows details.
- **Services Os Updates Report Publisher:** Publishes the report to the client transport.
- **Services Os Updates Report Run Manager:** Coordinates recurring report execution.

These areas are separate from this boundary module. Platform Os Updates supplies the platform result; the service and message layers decide when to collect, how to serialize the result, and where to publish it.

## Process Behavior

### Windows Build

1. A caller invokes `read`.
2. The Windows implementation calls `windows::read_inventory()`.
3. The returned inventory is passed by reference to `windows::manageability`.
4. The function returns the inventory and manageability assessment together in `Some`.

### Non-Windows Build

1. A caller invokes `read`.
2. The non-Windows implementation is selected by conditional compilation.
3. The function returns `None`.
4. No Windows inventory collection or manageability evaluation occurs.

```mermaid
stateDiagram-v2
    [*] --> Entry
    Entry --> WindowsCollection: "Windows build"
    Entry --> Unsupported: "Non-Windows build"
    WindowsCollection --> Assessed: "Inventory evaluated"
    Assessed --> Returned: "Some result"
    Unsupported --> ReturnedNone: "None result"
    Returned --> [*]
    ReturnedNone --> [*]
```

## Failure And Availability Semantics

The optional return type expresses platform availability rather than a detailed operational error contract. In particular:

- `None` is expected for non-Windows targets.
- `Some` is returned by the Windows branch after the delegated reader and evaluator return values.
- The current boundary does not distinguish collection warnings, incomplete Windows data, or manageability exclusions. Those details must be represented inside the Windows inventory and manageability models.
- Callers should avoid interpreting `None` as proof that a device has no updates. It means that this Windows-specific collection path does not apply to the current build target.

## Operational Considerations

### Scheduling

This module has no scheduler or background task. Recurring collection is owned by the operating-system update report run manager and its associated service layer.

### Transport

This module performs no network or message-bus operation. Publishing is owned by the operating-system update report publisher and the client transport services.

### Persistence

This module does not persist inventory or manageability results. Any retention, retry, or delivery guarantees belong to the report, result-store, or publisher layers.

### Permissions

The module itself does not request or validate privileges. Windows collection may depend on platform permissions, but privilege handling is outside the code shown here and should be documented with the Windows reader and gate implementation.

## Testing Guidance

Tests for this module should verify the platform contract rather than duplicate the Windows inventory logic:

- On Windows, verify that `read` returns `Some` and that the returned manageability assessment corresponds to the returned inventory.
- On non-Windows targets, verify that `read` returns `None`.
- Verify that the non-Windows build does not require execution of Windows-only collection code.
- Keep detailed inventory parsing, registry interpretation, update-history handling, reboot detection, and manageability rules tested in their respective Windows components.
- Test service-layer handling of `None` so non-Windows clients do not publish a misleading Windows update report.

## Maintenance Notes

When extending this module:

1. Preserve the cross-platform `read` contract unless all callers are updated together.
2. Keep target-specific APIs behind conditional compilation.
3. Return the inventory used for the manageability decision so callers can correlate facts with the assessment.
4. Keep reporting and transport concerns in the service and publisher layers.
5. Update the Windows model and reader documentation when adding new inventory facts or manageability reasons.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library at the source revision identified above. The repository consumes the corresponding client library artifact as part of its OpenFrame client runtime.
