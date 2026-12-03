# Config Server Configuration

## Purpose

Config Server Configuration is the activation point for Spring Cloud Config Server in Openframe Config Core. The component is a Spring `@Configuration` class annotated with `@EnableConfigServer`.

Source: [ConfigServerConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigServerConfiguration.java)

## Behavior

When discovered by Spring, the configuration class registers the Spring Cloud Config Server infrastructure. It contains no endpoint methods and no application-specific repository logic. Backend selection and repository properties are supplied by the host OpenFrame Config service configuration.

```mermaid
flowchart LR
    Boot["Spring Boot"] --> Config["ConfigServerConfiguration"]
    Config --> Enable["Enable Spring Cloud Config Server"]
    Enable --> Backend["Configured Config Repository"]
    Backend --> Consumers["OpenFrame Service Consumers"]
```

## Integration Notes

This component is used by the tenant's OpenFrame Config application. It should remain present in the application context for the service to expose standard Spring Cloud Config behavior. Git cache recovery is handled separately by [Config Git Cache Repair](../config-git-cache-repair/config-git-cache-repair.md).
