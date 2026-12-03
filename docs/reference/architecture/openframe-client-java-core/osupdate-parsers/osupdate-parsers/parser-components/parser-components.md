# Parser Components

The Parser Components sub-module contains the seven Spring and value-object components that normalize operating-system update reports for the Osupdate Parsers module. The implementation is supplied by `com.openframe.oss:openframe-client-core` version `7.0.11` from the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core).

## Component Responsibilities

| Component | Responsibility | Output |
|---|---|---|
| `ReportingDevice` | Carries tenant, machine, organization, platform, and receipt-time context | Immutable report context |
| `ReportedEnumParser` | Normalizes agent strings and handles unknown enum values | Typed enum or `null` |
| `ReportedPendingUpdatesParser` | Verifies pending-list confidence and removes duplicate identifiers | Unique update items |
| `OsUpdateParser` | Maps common and Windows-specific update metadata | `OsUpdate` documents |
| `DeviceOsPendingUpdateParser` | Maps per-update pending status | `DeviceOsPendingUpdate` documents |
| `DeviceOsStateParser` | Maps machine-level OS state and nested status | `DeviceOsState` |
| `DeviceOsUpdateHistoryParser` | Maps and de-duplicates Windows installation history | `DeviceOsUpdateHistoryEntry` documents |

## Component Interaction

```mermaid
flowchart TD
    Message["Machine OS Updates Message"] --> Gate["Reported Pending Updates Parser"]
    Message --> State["Device OS State Parser"]
    Message --> History["Device OS Update History Parser"]
    Gate --> Update["Os Update Parser"]
    Gate --> Pending["Device OS Pending Update Parser"]
    Context["Reporting Device"] --> Update
    Context --> Pending
    Context --> State
    Context --> History
    Enum["Reported Enum Parser"] --> Gate
    Enum --> Update
    Enum --> Pending
    Enum --> State
    Enum --> History
```

## Normalization Rules

`ReportedEnumParser` trims and uppercases values with `Locale.ROOT`, then replaces spaces and hyphens with underscores before resolving an enum constant. Blank and unknown values return `null`; unknown values also produce a debug log and a `DeviceOsReportMetrics` counter. This allows newer agents to report values that an older backend does not yet know.

`ReportedPendingUpdatesParser` considers a list readable only when the update set and item list exist and confidence resolves to `CONFIRMED`. A confirmed empty list is meaningful and represents no applicable updates. Null items, blank identifiers, and repeated identifiers are removed while preserving the first item and report order.

## Document Mapping

`OsUpdateParser` maps identifier, name, version, platform, and first-seen time for every item. Windows sections add KB identifiers, severity, categories, CVEs, update type, publication time, size, reboot behavior, and browse-only status. Missing lists become empty lists, and an absent Windows section remains valid for macOS-style reports.

`DeviceOsPendingUpdateParser` copies report identity and maps Windows download and reboot flags or macOS presence. It expects readability and de-duplication to have been decided by `ReportedPendingUpdatesParser`.

`DeviceOsStateParser` maps OS identity, scan and patch state, reboot status, authorization, manageability, pending-list confidence, last scan, report, and receipt timestamps. Missing nested sections remain null, absent manageability reasons become an empty list, and incomplete last-install sections are ignored.

`DeviceOsUpdateHistoryParser` is Windows-specific. It ignores entries without an update ID or installation timestamp, forms identifiers as `UpdateID:RevisionNumber` when revision is available, normalizes operation and result, formats nonzero HRESULT values as unsigned eight-digit hexadecimal strings, and keeps the first entry per identifier, installation time, and operation key.

## Source Files

- [ReportingDevice](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportingDevice.java)
- [ReportedEnumParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedEnumParser.java)
- [ReportedPendingUpdatesParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/ReportedPendingUpdatesParser.java)
- [OsUpdateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/OsUpdateParser.java)
- [DeviceOsPendingUpdateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsPendingUpdateParser.java)
- [DeviceOsStateParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsStateParser.java)
- [DeviceOsUpdateHistoryParser](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/parser/DeviceOsUpdateHistoryParser.java)
