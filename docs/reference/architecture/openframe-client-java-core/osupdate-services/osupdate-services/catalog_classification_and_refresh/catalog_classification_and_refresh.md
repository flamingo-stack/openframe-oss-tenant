# Catalog Classification and Refresh

The Catalog Classification and Refresh module manages global update metadata and per-device update projections.

## Catalog Rules

`OsUpdateClassifier` applies ordered Windows rules: non-Windows is `OTHER`, drivers are `DRIVER`, upgrades are `OS_VERSION`, browse-only updates are `PREVIEW`, security category entries are `SECURITY`, quality categories are `QUALITY`, and the remainder is `OTHER`. Category IDs are case-insensitive.

`StoredOsUpdateRefresher` fills missing category IDs and update type without erasing stored values, then reapplies classification. `OsUpdateService` handles first writes and tolerates duplicate-key races.

## Device Projection

`OsUpdateDeviceService` merges pending updates and retained history by identifier. It preserves installed state across shortened reports, excludes pending data for unmanageable devices, and derives `INSTALLED`, `FAILED`, `RESTART_PENDING`, or `NOT_INSTALLED` status.

See the full generated detail in [Catalog Classification and Refresh](../../catalog_classification_and_refresh.md).

Implementation: [OsUpdateClassifier](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateClassifier.java), [OsUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateService.java), and [OsUpdateDeviceService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/OsUpdateDeviceService.java).
