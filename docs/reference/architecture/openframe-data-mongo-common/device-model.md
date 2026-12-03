# Device Model

The Device Model defines the MongoDB document and embedded value objects used to represent managed devices, their operational health, configuration, compliance context, and security posture. It is part of the `com.openframe.oss:openframe-data-mongo-common` library and is consumed by this repository at version `7.0.11`.

The model is persistence-oriented: `Device` is the aggregate root mapped to the `devices` collection, while configuration and health data are embedded in the same document. Alerts, compliance requirements, and security settings provide structured state that higher-level services can use for monitoring, reporting, and remediation.

## Module Scope

The module contains the following Java types in the `com.openframe.data.document.device` package:

| Type | Role |
| --- | --- |
| `Device` | Tenant-scoped MongoDB aggregate root for a managed device. |
| `DeviceConfiguration` | Embedded configuration, software, network, and security settings. |
| `DeviceHealth` | Embedded resource utilization, process, and alert information. |
| `Alert` | Operational alert with severity, message, timestamp, and resolution state. |
| `SecurityAlert` | Security-specific alert with detection and resolution metadata. |
| `SecuritySettings` | Firewall, antivirus, encryption, scan, and policy state. |
| `ComplianceRequirement` | A standard-specific control check and its result. |
| `ComplianceState` | Enumeration of overall compliance state. |
| `SecurityState` | Enumeration of security posture state. |

The supplied components do not include the definitions of `DeviceType` or `TenantScoped`; those types are referenced by `Device` and are therefore external to the documented component set.

## Architecture Overview

`Device` is the storage boundary. Its tenant identifier supports tenant-aware access, while its nested objects keep the most frequently displayed device state together with the device record.

```mermaid
flowchart TD
    Device["Device MongoDB Document"] --> Identity["Identity And Tenant Scope"]
    Device --> Lifecycle["Lifecycle And Check In"]
    Device --> Configuration["Device Configuration"]
    Device --> Health["Device Health"]
    Configuration --> Settings["Key Value Settings"]
    Configuration --> Software["Installed Software"]
    Configuration --> Network["Network Configuration"]
    Configuration --> Security["Security Settings"]
    Health --> Processes["Active Processes"]
    Health --> Alerts["Operational Alerts"]
    Security --> Policies["Security Policies"]
```

## Device Aggregate

`Device` is annotated with Spring Data MongoDB’s `@Document(collection = "devices")`, so instances are persisted in the `devices` collection. Lombok supplies getters, setters, a builder, and no-argument and all-argument constructors.

| Field | Type | Persistence And Meaning |
| --- | --- | --- |
| `id` | `String` | MongoDB identifier through `@Id`. |
| `tenantId` | `String` | Tenant ownership identifier, indexed with `@Indexed`. |
| `machineId` | `String` | Link to the related machine entity. |
| `serialNumber` | `String` | Hardware serial number. |
| `model` | `String` | Device model description. |
| `osVersion` | `String` | Reported operating-system version. |
| `status` | `String` | Device lifecycle status; the source comment lists `ACTIVE`, `OFFLINE`, and `MAINTENANCE`. |
| `type` | `DeviceType` | Device category, such as desktop, laptop, or server. The enum definition is not included in the supplied components. |
| `lastCheckin` | `Instant` | Most recent device check-in time. |
| `configuration` | `DeviceConfiguration` | Embedded configuration and security data. |
| `health` | `DeviceHealth` | Embedded utilization, process, and alert data. |

### Tenant Isolation

`Device` implements `TenantScoped` and stores `tenantId` as an indexed field. This establishes the model-level contract for associating a device with a tenant and supports efficient tenant-filtered queries. The component does not itself enforce query predicates or authorization; those responsibilities belong to repository and service layers.

### Lifecycle And Freshness

The `status` field describes the current operational category, while `lastCheckin` records freshness independently. A device can therefore be represented with both a lifecycle status and the timestamp needed to determine whether its status is stale. The model does not define transitions or timeout rules.

## Embedded Configuration

`DeviceConfiguration` groups mutable configuration details inside the device document:

| Field | Type | Meaning |
| --- | --- | --- |
| `settings` | `Map<String, String>` | General device settings. |
| `installedSoftware` | `List<String>` | Names or identifiers of installed software. |
| `networkConfig` | `Map<String, String>` | Network-related key-value configuration. |
| `security` | `SecuritySettings` | Embedded security controls and scan metadata. |

The maps allow configuration keys to evolve without changing the Java model for every new setting. The supplied class does not impose key names, value formats, validation, or redaction rules.

### Security Settings

`SecuritySettings` captures a device’s local security controls:

| Field | Type | Meaning |
| --- | --- | --- |
| `firewallEnabled` | `boolean` | Whether the firewall is enabled. |
| `antivirusEnabled` | `boolean` | Whether antivirus protection is enabled. |
| `encryptionStatus` | `String` | Reported encryption state. |
| `lastSecurityScan` | `String` | Last security scan representation. The model does not constrain it to a date type. |
| `securityPolicies` | `Map<String, String>` | Policy names and their reported values. |

`SecurityState` is a separate enum with `COMPLIANT`, `NON_COMPLIANT`, and `UNKNOWN` values. It is not a field on the supplied `Device` or `SecuritySettings` classes, so consumers may use it as a derived or service-level classification rather than as a directly persisted property in this component set.

## Embedded Health

`DeviceHealth` represents the latest available operational snapshot:

| Field | Type | Meaning |
| --- | --- | --- |
| `cpuUsage` | `double` | CPU utilization value. |
| `memoryUsage` | `double` | Memory utilization value. |
| `diskUsage` | `double` | Disk utilization value. |
| `activeProcesses` | `List<String>` | Names or identifiers of currently active processes. |
| `alerts` | `List<Alert>` | Operational alerts associated with the health snapshot. |

The model uses primitive `double` values, so an absent numeric value is represented by Java’s default rather than `null`. The component does not specify whether utilization values are percentages, ratios, or normalized measurements; producers and consumers must use the surrounding application contract consistently.

## Alerting And Compliance Vocabulary

### Operational Alerts

`Alert` is a lightweight operational alert containing:

- `id`: alert identifier.
- `severity`: severity text; the source comment lists `HIGH`, `MEDIUM`, and `LOW`.
- `message`: human-readable alert message.
- `timestamp`: alert creation or observation time as an `Instant`.
- `resolved`: whether the alert has been resolved.

`DeviceHealth.alerts` embeds a list of these alerts, allowing health consumers to display resource or operational problems with the device snapshot.

### Security Alerts

`SecurityAlert` is a separate structure for security findings. It contains `id`, `severity`, `description`, `detectedAt`, `resolved`, `resolvedAt`, and `resolution`. Unlike `Alert`, it records both the detection time and optional resolution details. The supplied `Device` model does not expose a `List<SecurityAlert>` field directly; the type is available as part of the device vocabulary for consumers that model security findings separately.

### Compliance Requirements

`ComplianceRequirement` describes one control check:

| Field | Type | Meaning |
| --- | --- | --- |
| `standard` | `String` | Compliance standard, such as `NIST` or `ISO27001`. |
| `control` | `String` | Control identifier or name. |
| `compliant` | `boolean` | Result of the control check. |
| `details` | `String` | Explanation or evidence details. |
| `lastCheck` | `Instant` | Time of the most recent check. |

`ComplianceState` provides aggregate state values: `COMPLIANT`, `NON_COMPLIANT`, `IN_REMEDIATION`, and `UNKNOWN`. As with `SecurityState`, no direct `ComplianceState` field appears on the supplied `Device` class, so its storage or derivation is defined elsewhere.

## Object Relationships

```mermaid
classDiagram
    class Device {
        String id
        String tenantId
        String machineId
        String serialNumber
        String model
        String osVersion
        String status
        DeviceType type
        Instant lastCheckin
        DeviceConfiguration configuration
        DeviceHealth health
    }
    class DeviceConfiguration {
        Map settings
        List installedSoftware
        Map networkConfig
        SecuritySettings security
    }
    class DeviceHealth {
        double cpuUsage
        double memoryUsage
        double diskUsage
        List activeProcesses
        List alerts
    }
    class Alert {
        String id
        String severity
        String message
        Instant timestamp
        boolean resolved
    }
    class SecuritySettings {
        boolean firewallEnabled
        boolean antivirusEnabled
        String encryptionStatus
        String lastSecurityScan
        Map securityPolicies
    }
    class SecurityAlert {
        String id
        String severity
        String description
        Instant detectedAt
        boolean resolved
        Instant resolvedAt
        String resolution
    }
    class ComplianceRequirement {
        String standard
        String control
        boolean compliant
        String details
        Instant lastCheck
    }
    Device *-- DeviceConfiguration
    Device *-- DeviceHealth
    DeviceHealth *-- Alert
    DeviceConfiguration *-- SecuritySettings
```

`SecurityAlert`, `ComplianceRequirement`, `ComplianceState`, and `SecurityState` are part of the same device package but are not connected by fields shown in the supplied aggregate definition. They should not be assumed to be embedded in `Device` without inspecting the consuming persistence or service code.

## Device State Flow

The model supports a recurring reporting flow, but it does not implement the flow itself. A device producer gathers local information, constructs or updates the aggregate, and persistence code stores it. Readers can then derive monitoring and compliance views from the stored snapshot.

```mermaid
sequenceDiagram
    participant Agent as Device Agent
    participant Service as Device Service
    participant Store as MongoDB Devices Collection
    participant Consumer as Monitoring Consumer
    Agent->>Service: Report identity, check in, configuration, and health
    Service->>Service: Validate tenant association and normalize model data
    Service->>Store: Save Device aggregate
    Store-->>Service: Return persisted device state
    Service-->>Consumer: Expose device status and health data
    Consumer->>Consumer: Evaluate alerts, security, and compliance views
```

## Persistence Characteristics

- The aggregate is stored in the MongoDB `devices` collection.
- `id` is the MongoDB document identifier.
- `tenantId` has an index, making tenant-scoped retrieval a primary persistence concern.
- `Instant` fields provide timezone-independent timestamps for check-ins, alerts, and compliance checks.
- Nested configuration and health objects are modeled as embedded values rather than separate repository entities in the supplied code.
- Lombok-generated accessors make the classes mutable Java beans, while the builder on `Device` and `DeviceConfiguration` supports programmatic construction.

## Design Considerations

### Validation

The supplied model has no Bean Validation annotations, enum validation for string fields, range checks for utilization values, or required-field declarations. Validation should therefore be applied by the service or API layer before persistence.

### Status And Severity Values

Several values are represented as strings. The source comments document expected examples for device status and alert severity, but the compiler cannot restrict values. Consumers should centralize accepted values or migrate to enums only with consideration for stored-document compatibility.

### Sensitive Data

Network configuration, installed software, process names, security policies, and security findings may contain sensitive operational information. The model does not perform masking, encryption, or access control. API and logging layers should avoid exposing these fields outside authorized tenant scope.

### Partial Updates

Because configuration and health are embedded in `Device`, updating one nested section may rewrite or replace part of the aggregate depending on the repository operation. Callers should distinguish full replacement from targeted MongoDB updates to avoid unintentionally dropping sibling fields.

## Source References

The documented classes come from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-common`. The source links below are the verified files supplied for this module:

- [`Device`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Device.java)
- [`DeviceConfiguration`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceConfiguration.java)
- [`DeviceHealth`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceHealth.java)
- [`Alert`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Alert.java)
- [`SecurityAlert`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityAlert.java)
- [`SecuritySettings`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecuritySettings.java)
- [`ComplianceRequirement`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceRequirement.java)
- [`ComplianceState`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/ComplianceState.java)
- [`SecurityState`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/SecurityState.java)
