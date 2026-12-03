# History Retention and Logging

The History Retention and Logging module separates bounded operational history from durable event logging.

## Processing

`DeviceOsUpdateHistoryService` filters entries strictly newer than `DeviceOsUpdateHistoryEntry.RETENTION`, deduplicates by `entryKey` within tenant and machine scope, saves missing entries, and returns only entries saved for the first time.

`DeviceOsUpdateHistoryLogService` publishes known-outcome entries as `OsUpdateHistoryEvent` values wrapped in a Debezium-style create message. Entries without an operation or result are skipped. The Kafka message type is `OS_UPDATE_HISTORY_EVENT`.

See the full generated detail in [History Retention and Logging](../../history_retention_and_logging.md).

Implementation: [DeviceOsUpdateHistoryService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryService.java) and [DeviceOsUpdateHistoryLogService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsUpdateHistoryLogService.java).
