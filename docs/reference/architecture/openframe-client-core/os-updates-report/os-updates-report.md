# Os Updates Report

## Introduction

The Os Updates Report module converts a Windows update inventory into the normalized `MachineOsUpdatesMessage` consumed by the OpenFrame client reporting pipeline. It is a pure transformation layer: it does not scan for updates, install patches, or change device state. Instead, it interprets inventory results, scan timestamps, update metadata, management signals, and update history to produce a report that describes operating-system posture at a point in time.

The module is implemented by the `report` function in the OpenFrame OSS Library's Rust client code. This repository runs that library through the `openframe_agent_lib` client artifact. The source implementation is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_updates/report.rs).

## Purpose And Scope

Os Updates Report has four primary responsibilities:

- Identify the reported platform and basic operating-system characteristics.
- Classify the freshness and confidence of the Windows update scan.
- Convert applicable Windows updates into transport-ready update items.
- Summarize reboot status, Windows management details, recent update history, and the most recent qualifying operating-system installation.

The module currently reports Windows inventory data. The input is a `WindowsInventory` plus a `Manageability` result. When the device is not manageable, or when the inventory lacks system facts, the report deliberately omits the detailed update state rather than presenting potentially misleading patch information.

## Module Position In The Client

Os Updates Report sits between platform-specific inventory collection and the client service that publishes operating-system update information. The platform readers produce `WindowsInventory`; the report function maps that inventory into the message model; the publisher and run manager determine when and where the resulting message is sent.

```mermaid
flowchart LR
    Reader["Windows Inventory Reader"] --> Inventory["WindowsInventory"]
    Gate["Manageability Gate"] --> Report["Os Updates Report"]
    Inventory --> Report
    Report --> Message["MachineOsUpdatesMessage"]
    Message --> Publisher["Os Updates Report Publisher"]
    Publisher --> Transport["Client Reporting Transport"]
```

The module is therefore intentionally narrower than the surrounding operating-system update subsystem:

- Inventory collection reads Windows system, update, management, Defender, reboot, and history information.
- Manageability evaluation determines whether detailed update state can be trusted and reported.
- Os Updates Report normalizes the collected facts and applies classification rules.
- Publishing and scheduling are outside the `report` function.

## Core API

### `report`

```rust
pub fn report(
    inventory: &WindowsInventory,
    manageability: &Manageability,
) -> MachineOsUpdatesMessage
```

`report` always returns a `MachineOsUpdatesMessage`. Its top-level fields are populated as follows:

| Field | Source Or Rule |
| --- | --- |
| `reported_at` | `inventory.read_at` |
| `platform` | Always `OsPlatform::Windows` |
| `architecture` | Native architecture from system facts, when available |
| `os_version` | Display version or release ID, optionally prefixed with the numeric OS family |
| `os_build` | Current build plus UBR when available |
| `os_product_name` | System-reported OS name, when available |
| `os_update_authorization` | `NotRequired` |
| `manageability` | Clone of the supplied manageability result |
| `state` | Detailed update state only for manageable devices with system facts |

The function obtains optional system facts with `inventory.system.as_ref().ok()`. This means an inventory read failure does not prevent a top-level report, but it prevents detailed state from being generated.

## Report Construction

The report is built in two stages:

1. Extract platform and operating-system identity from the inventory.
2. Conditionally build `UpdateState` when manageability and system facts permit it.

```mermaid
flowchart TD
    Start["WindowsInventory And Manageability"] --> ReadSystem["Read System Facts"]
    ReadSystem --> Identity["Build Platform And OS Identity"]
    Identity --> Manageable{"Manageable And System Facts Present?"}
    Manageable -->|"Yes"| State["Build UpdateState"]
    Manageable -->|"No"| NoState["Leave Detailed State Empty"]
    State --> Result["MachineOsUpdatesMessage"]
    NoState --> Result
```

### Operating-System Identity

The identity fields are derived from `SystemFacts`:

- **OS version:** prefers `display_version`, then `release_id`. If the OS name contains a numeric family token, the result is formatted as `family version`; otherwise only the version is returned.
- **OS build:** uses `current_build`. When `ubr` is present, it appends the update build revision as `current_build.ubr`.
- **Product name:** uses the system's OS name accessor.
- **Architecture:** uses the native architecture when system facts are available.

These transformations preserve the distinction between a missing value and a failed inventory read. Optional identity fields remain absent rather than being synthesized.

## Update-State Classification

`update_state` derives the detailed state for a manageable device. It evaluates scan recency, update-list confidence, applicable updates, patch status, reboot status, history, and Windows-specific facts.

### Scan Freshness

The module uses these fixed time windows relative to `inventory.read_at`:

| Constant | Duration | Meaning |
| --- | ---: | --- |
| `FRESH_SCAN` | 48 hours | Scan is current |
| `AGING_SCAN` | 7 days | Scan is usable but aging |
| `HISTORY_WINDOW` | 30 days | Recent installation history included |

The `scan_state` function applies the following rules:

- No successful scan timestamp produces `Unknown`.
- A scan timestamp in the future produces `Unknown`.
- An age of 48 hours or less produces `Fresh`.
- An age greater than 48 hours and up to 7 days produces `Aging`.
- An age greater than 7 days produces `Stale`.

```mermaid
flowchart TD
    Scan["Last Successful Scan"] --> Present{"Timestamp Present?"}
    Present -->|"No"| Unknown["Unknown"]
    Present -->|"Yes"| Future{"Timestamp In The Future?"}
    Future -->|"Yes"| Unknown
    Future -->|"No"| Fresh{"Age At Most 48 Hours?"}
    Fresh -->|"Yes"| FreshState["Fresh"]
    Fresh -->|"No"| Aging{"Age At Most 7 Days?"}
    Aging -->|"Yes"| AgingState["Aging"]
    Aging -->|"No"| Stale["Stale"]
```

### Update-List Confidence

Confidence describes whether the applicable update list can be trusted:

- `Unreadable` is returned when `inventory.applicable` is an error.
- `Confirmed` requires a readable applicable set, `search_succeeded == true`, and a successful scan timestamp.
- `Unconfirmed` covers all other readable cases.

The report filters out definition entries before determining whether updates are present. A definition entry is metadata used by the update service and is not itself reported as an applicable patch.

### Patch State

The patch state combines confidence, update presence, and scan freshness:

| Conditions | Patch State |
| --- | --- |
| Confirmed list and at least one qualifying update is behind | `UpdatesAvailable` |
| Confirmed list, no qualifying update is behind, and scan is `Fresh` or `Aging` | `UpToDate` |
| Any other combination | `Unknown` |

An applicable update counts as a qualifying update only when all of the following are true:

- It is not a driver update.
- It is not browse-only.
- It is not an OS upgrade.

This prevents driver packages, preview or browse-only entries, and upgrade-style entries from incorrectly changing the ordinary patch posture.

## Update Item Mapping

Each applicable, non-definition Windows update becomes an `UpdateItem`. Its identifier is deterministic and combines the Windows update identifier with its revision:

```text
<update-id>:<revision>
```

The mapping preserves both general and Windows-specific metadata:

| Report Value | Windows Inventory Value |
| --- | --- |
| `identifier` | Update ID and revision joined with a colon |
| `display_name` | Update title |
| `kb_article_ids` | KB article identifiers |
| `msrc_severity` | Microsoft security severity |
| `categories` | Update categories |
| `cve_ids` | Associated CVE identifiers |
| `published_at` | Last deployment change |
| `max_download_bytes` | Maximum download size |
| `is_downloaded` | Download status |
| `reboot_behavior` | Reboot behavior metadata |
| `browse_only` | Browse-only flag |
| `update_type` | Windows update type |
| `reboot_required` | Per-update reboot requirement |
| `requires_exclusive_install` | Exclusive-install requirement |
| `can_request_user_input` | User-input capability |
| `eula_accepted` | EULA state |
| `auto_select_on_web_sites` | Automatic website selection flag |
| `is_uninstallable` | Uninstall capability |

The transformation does not reorder updates or infer additional metadata. Ordering therefore follows the inventory's applicable-update order.

## Windows Details And Management Signals

For manageable systems, the report includes a `WindowsDetails` structure containing:

- Windows edition, display version, installation type, and product type.
- Whether the machine is domain joined.
- Whether the machine is a domain controller.
- Whether it is a cluster node.
- Defender facts when Defender inventory is readable.
- Windows Update service information when management inventory is readable.
- Recent completed update history.

Some values are optional because their inventory sources can fail independently. The report preserves that uncertainty by returning absent values instead of treating failed reads as negative facts.

## History Processing

### Recent History

The `history` helper includes only entries that are complete enough to become a `HistoryEntry`. An entry is discarded when its date, operation, or result is missing. Complete entries are limited to those installed after:

```text
inventory.read_at - 30 days
```

The resulting history retains the update ID, revision, title, installation time, operation, result code, and HRESULT.

### Last Operating-System Installation

The `last_os_install` helper selects the newest successful history entry that meets all of these criteria:

- The operation is `Install`.
- The result is `Succeeded`.
- The title contains `KB`.
- The title does not contain the Defender platform KB marker.
- The title does not contain the malicious-software-removal KB marker.

This filtering focuses the field on operating-system installations instead of treating Defender platform updates or malicious software removal tool updates as OS installations.

```mermaid
flowchart TD
    History["Windows Update History"] --> Complete["Keep Entries With Date, Operation, And Result"]
    Complete --> Recent["Keep Entries Within 30 Days"]
    Complete --> InstallFilter["Select Successful Install Entries"]
    InstallFilter --> KbFilter["Require KB In Title"]
    KbFilter --> Exclude["Exclude Defender And Removal-Tool KBs"]
    Exclude --> Latest["Select Most Recent OS Installation"]
    Recent --> RecentHistory["Recent History List"]
```

## Manageability Behavior

Manageability is treated as a reporting gate, not merely another field:

- The supplied `Manageability` value is always copied to the top-level message.
- Detailed `UpdateState` is generated only when manageability is `Manageable` and system facts are available.
- Non-manageable systems still produce an identity report, but their patch state is absent.

This avoids reporting an apparently authoritative update list when policy, system configuration, or management signals indicate that Windows Update cannot be reliably managed by the client.

## End-To-End Data Flow

```mermaid
sequenceDiagram
    participant Reader as Windows Inventory Reader
    participant Report as Os Updates Report
    participant Model as Report Message Model
    participant Publisher as Report Publisher
    Reader->>Report: Provide WindowsInventory and Manageability
    Report->>Report: Extract system identity
    Report->>Report: Classify scan age and list confidence
    Report->>Report: Filter and map applicable updates
    Report->>Report: Summarize history and management facts
    Report->>Model: Return MachineOsUpdatesMessage
    Model->>Publisher: Supply normalized report
```

## Error And Uncertainty Handling

The implementation is intentionally tolerant of partial inventory failure:

- A failed system read produces a top-level report with missing identity fields and no detailed state.
- A failed last-scan read results in an `Unknown` scan state.
- A failed applicable-update read produces `Unreadable` confidence and `Unknown` patch state.
- Failed domain, Defender, update-service, or history reads affect only their corresponding optional fields.
- Incomplete history entries are ignored rather than represented with fabricated defaults.
- Future scan timestamps are treated as `Unknown`, protecting the report from clock-skew artifacts.

Consumers should distinguish `Unknown`, `Unreadable`, and absent detailed state from a confirmed clean or up-to-date result.

## Component Relationships

The directly related module responsibilities are represented by the following runtime boundaries. The names below describe the roles visible in the supplied module tree; implementation details for those neighboring modules are not duplicated here.

```mermaid
flowchart LR
    WindowsRead["Windows Inventory Read"] --> WindowsModel["Windows Inventory And Models"]
    WindowsModel --> OsReport["Os Updates Report"]
    OsReport --> OsMessage["OS Updates Message"]
    OsMessage --> OsPublisher["Os Updates Report Publisher"]
    OsPublisher --> RunManager["Os Updates Report Run Manager"]
    RunManager --> Nats["Client Message Transport"]
```

The report depends conceptually on three categories of data:

1. **Platform inventory:** system facts, applicable updates, scan dates, reboot state, management signals, Defender facts, and history.
2. **Report message models:** `MachineOsUpdatesMessage`, `UpdateState`, `UpdateSet`, `UpdateItem`, `WindowsDetails`, and related enums.
3. **Publishing lifecycle:** the publisher and run manager that schedule and deliver the normalized result.

## Operational Invariants

Maintainers should preserve these invariants when changing the module:

- The top-level platform remains Windows for this report path.
- Update identifiers remain stable for the same Windows update ID and revision.
- Definition entries are not exposed as applicable updates.
- Driver, browse-only, and upgrade entries do not make ordinary patch state appear behind.
- `UpToDate` requires both a confirmed list and a non-stale scan.
- History entries are bounded to the 30-day reporting window.
- Defender and malicious-software-removal updates do not become `last_os_install`.
- Partial inventory failures remain visible as unknown or absent values rather than false success.

## Testing Considerations

The source file declares a colocated Rust test module through `report_tests.rs`. Tests for this module should cover the classification boundaries and filtering rules, especially:

- Missing, future, fresh, aging, and stale scan timestamps.
- Readable versus unreadable applicable-update results.
- Confirmed lists with qualifying updates, only excluded update types, and no updates.
- Missing system facts and non-manageable devices.
- OS version fallback from display version to release ID.
- Build formatting with and without UBR.
- Incomplete history records.
- Thirty-day history boundary behavior.
- Selection and exclusion rules for the last operating-system installation.
- Stable update identifiers based on update ID and revision.

## Source And Ownership

- **Implementation:** `openframe-oss-lib/clients/openframe-client/src/services/os_updates/report.rs`
- **Primary function:** `openframe-oss-lib.clients.openframe-client.src.services.os_updates.report::report`
- **Runtime library:** `openframe_agent_lib`, supplied by OpenFrame OSS Library
- **Pinned library relationship:** this tenant consumes the OpenFrame OSS Library artifacts at version `7.0.11` according to the repository ecosystem metadata.

The implementation is library code executed by the client component in this repository. Changes to the transformation rules should be reviewed together with the Windows inventory models and the message contract because changes to any of those inputs can alter report semantics.
