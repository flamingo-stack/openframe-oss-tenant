# Ai Settings

## Overview

The Ai Settings module is an end-to-end feature test suite for tenant and organization AI configuration. It verifies the settings exposed through the `chat/graphql` surface and the REST AI-configuration surface used by the OpenFrame test service.

The module is implemented by [`AiSettingsTest`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AiSettingsTest.java), which belongs to the OpenFrame OSS Library's `openframe-test-service-core` artifact and is executed by this repository's `openframe-test` service.

The test covers four related responsibilities:

- Reading and writing tenant-wide administrator and client assistant configurations.
- Managing organization-specific client assistant views and AI configuration overrides.
- Managing organization guardrails, including template selection and per-operation approval overrides.
- Reading, testing, and conditionally saving the active provider and model configuration.

The suite is tagged `saas` and `ai-settings`, and its ordered tests build on state established by earlier tests. Cleanup removes all temporary organization-level state and archives the throwaway organization.

## Architectural Context

Ai Settings is a verification boundary rather than a runtime service. It drives the test API clients, creates controlled tenant data, invokes AI settings operations, and checks the returned DTOs and mutation errors.

```mermaid
flowchart LR
    TestRunner["OpenFrame Test Runner"] --> AiSettingsTest["Ai Settings Test"]
    AiSettingsTest --> GraphQLApi["Ai Settings GraphQL API"]
    AiSettingsTest --> RestApi["AI Configuration REST API"]
    AiSettingsTest --> OrganizationApi["Organization API"]
    GraphQLApi --> TenantConfig["Tenant Assistant Config"]
    GraphQLApi --> OrganizationConfig["Organization Overrides"]
    GraphQLApi --> Guardrails["Guardrails and Templates"]
    RestApi --> ProviderConfig["Provider and Model Config"]
    OrganizationApi --> OrganizationState["Throwaway Organization"]
```

### Source And Ownership

| Concern | Source or owner |
| --- | --- |
| Test orchestration | `AiSettingsTest` |
| AI settings request execution | `AiSettingsApi` |
| Organization lifecycle | `OrganizationApi` and `OrganizationGenerator` |
| Test state and assumptions | `PipelineContext`, ordered test fields, and JUnit assumptions |
| Response contracts | AI-settings DTOs such as `AgentAiConfig`, `OrganizationGuardrails`, and `AiConfiguration` |
| Runtime execution | This repository's `openframe-test` service |
| Library implementation | OpenFrame OSS Library, `openframe-test-service-core` |

The supplied component contains the orchestration and assertions, but not the implementations of `AiSettingsApi` or the DTO classes. Consequently, this documentation describes behavior directly verified by the test and does not infer unverified endpoint paths or resolver names.

## Configuration Domains

Ai Settings validates three scopes of configuration:

1. **Tenant assistant configuration**: Separate administrator and client assistant configurations, each with an agent type, provider, model, answer style, prompt, and optional quick actions.
2. **Organization client configuration**: An organization can inherit the tenant client configuration or override selected fields. Quick actions have an independent inheritance switch.
3. **Organization guardrails**: An organization can inherit tenant rules or materialize a policy from a template and override individual operation approval levels.

A fourth, provider-oriented configuration surface describes the active provider/model pair and whether an API key exists. The key itself is never read back by the test.

## Configuration Inheritance

A new organization starts by inheriting tenant defaults. Organization updates are partial, preserving fields not included in the mutation. Reset operations remove the relevant override and restore inherited behavior.

```mermaid
flowchart TD
    TenantDefaults["Tenant Defaults"] --> ClientInheritance["Organization Inherits Client AI Config"]
    TenantDefaults --> GuardrailInheritance["Organization Inherits Guardrails"]
    ClientInheritance --> ClientOverride["Organization Client Override"]
    ClientOverride --> QuickActionReset["Reset Quick Actions Only"]
    ClientOverride --> ClientConfigReset["Reset Client AI Config"]
    GuardrailInheritance --> GuardrailTemplate["Materialize Guardrail Template"]
    GuardrailTemplate --> RuleOverride["Override Approval Level"]
    RuleOverride --> GuardrailReset["Reset Organization Guardrails"]
    QuickActionReset --> ClientOverride
    ClientConfigReset --> ClientInheritance
    GuardrailReset --> GuardrailInheritance
```

## Tenant Assistant Configuration

The first three ordered tests establish and preserve tenant-level assistant behavior.

### Reading Tenant Configurations

`AiSettingsTest` reads both the administrator and client configurations and verifies that:

- Both configurations exist, including the possibility of a synthetic, non-persisted default.
- Each configuration has an agent type, supported provider, and non-empty model.
- Answer styles, when present, are one of `SHORT`, `STANDARD`, `DETAILED`, or `CUSTOM`.
- Administrator and client configurations represent different assistant types.
- A tenant-level client view can be resolved even when no explicit tenant view exists.

A configuration with a null identifier is treated as a synthetic default. The test expects such a configuration not to have a creation timestamp.

### Writing Tenant Configurations

The administrator and client configurations are each read, converted into an echo input, and written back unchanged. The test verifies that:

- The mutation returns no user errors.
- The returned configuration is present and matches the original values.
- Provider, model, answer style, prompt, quick-action content, and applicable default flags survive the write.
- Quick-action identifiers survive the round trip.
- The re-read configuration still matches the original.
- A written configuration has a persisted identifier.

This is an idempotent write-back check. It validates mutation contracts without intentionally changing tenant behavior.

## Organization Client View

The organization client view controls presentation-oriented assistant settings. The test creates a throwaway organization and verifies the complete override lifecycle.

### Create And Read An Override

The test writes a view containing:

- A generated assistant name.
- The `DARK` application theme.
- The accent color `#FF00AA`.

The response must contain no user errors, return the organization identifier, and persist all supplied values. A subsequent read must return the same view identifier.

### Partial Update

The view update is partial. Updating only the application theme to `LIGHT` must preserve the assistant name and other previously stored fields.

### Reset

Resetting the organization view removes the override. If a view is returned after reset, it must represent the tenant default and have no organization identifier. Repeating the reset is intentionally harmless and must still produce no user errors.

## Organization Client AI Configuration

The organization client AI configuration controls model and assistant behavior at customer scope.

### Inherited State

A newly created organization must:

- Identify itself in the returned configuration.
- Set `inheritDefault` to true.
- Set `quickActionsIsDefault` to true.
- Have no organization override timestamp.
- Reflect the tenant provider, model, answer style, and custom prompt.
- Resolve quick actions according to the tenant's default behavior.

### Validation Of Unsupported Models

An update using an unsupported model is rejected. The test expects a null configuration in the mutation response, a user error whose message identifies the unsupported model, and no change to the organization's inherited state.

The valid update then selects a model from the supported-model response for the tenant's provider. It changes the answer style, adds a custom prompt, and supplies a quick action. The resulting organization configuration must:

- Set `inheritDefault` to false.
- Persist provider, model, answer style, and custom prompt.
- Mint an identifier for the quick action.
- Set `quickActionsIsDefault` to false.
- Record an update timestamp.

### Partial Updates And Independent Quick-Action Reset

Updating only the custom prompt must preserve the answer style and quick-action identifier. The dedicated quick-action reset then restores tenant quick actions while preserving the organization's provider, model, answer style, custom prompt, and general organization override.

A full organization AI-config reset restores tenant values, sets `inheritDefault` to true, clears the override timestamp, and remains safe to repeat.

## Guardrails

Guardrails define approval behavior for AI-assisted operations. Each rule has a natural key and an approval level. The accepted levels are:

- `ALLOW`
- `ASK_USER`
- `ASK_TECHNICIAN`
- `DENY`

### Inherited Guardrails

A new organization inherits tenant guardrails. The test expects:

- `inheritDefault` to be true.
- `active` to be false because the organization has no policy of its own.
- No source template.
- No rule overrides.
- A non-empty set of tenant rules with non-empty natural keys and valid approval levels.

### Template-Based Customization

An unknown, well-formed template identifier is rejected with a `Template not found` user error, and the organization remains inherited.

The test then selects an available guardrail template, preferring an active template. Applying it must:

- Set `inheritDefault` to false.
- Mark the organization policy active.
- Record the source template identifier.
- Materialize the template rules.
- Return no user errors.

When the selected template is active, its materialized rule levels must match the inherited tenant rule levels.

### Rule Overrides

The first materialized rule is changed from its existing level to `DENY`, or to `ASK_TECHNICIAN` when it is already denied. The update must record the override by natural key, change only that rule's effective level, preserve every other rule's level, and retain the source template.

### Guardrail Reset

Resetting organization guardrails removes the organization policy and restores tenant rules and inheritance. The persisted read must also report inherited state.

## Provider And Model Configuration

The REST-oriented configuration tests validate the active AI provider and model separately from assistant behavior.

### Reading Active Configuration

The active configuration must contain:

- A supported provider: `ANTHROPIC`, `OPENAI`, or `GOOGLE_GEMINI`.
- A non-empty model name.
- An active flag set to true.
- A non-null indicator describing whether an API key is present.

The supported-model response is grouped by provider. Every returned model must use a supported provider and have a non-empty model name. The active provider/model pair must be included in that environment's supported-model list.

If the client assistant configuration is synthetic, its provider and model must be derived from the active provider configuration.

### Connection Testing

The test submits the active provider and model with a deliberately fake API key. The connection test must:

- Report `success` as false.
- Explain the failure with a message beginning `Connection failed`.
- Echo the provider and model that were tested.
- Return no model answer.

A request that omits the model must be rejected with HTTP status `400`.

Connection testing is non-persistent. The configuration identifier, model, and API-key presence indicator must be unchanged after the failed test.

### Saving Configuration

Saving is guarded by two assumptions:

- The pipeline must provide a registered tenant.
- The existing configuration must not contain a stored tenant API key, because the secret cannot be read back and therefore cannot be echoed safely.

When those assumptions hold, the test saves the existing provider and model without an API key. The saved configuration becomes active, reports no API key, and is returned by the subsequent read.

## Ordered Test Process

The test order is significant because later checks reuse state created earlier.

```mermaid
flowchart TD
    ReadTenant["Read Tenant Assistant Configs"] --> WriteAdmin["Write Admin Config Back"]
    WriteAdmin --> WriteClient["Write Client Config Back"]
    WriteClient --> CreateOrg["Create Throwaway Organization"]
    CreateOrg --> ClientView["Override And Reset Client View"]
    ClientView --> ReadOrgConfig["Read Inherited Organization AI Config"]
    ReadOrgConfig --> OverrideOrgConfig["Create Organization AI Override"]
    OverrideOrgConfig --> ResetActions["Reset Organization Quick Actions"]
    ResetActions --> ResetOrgConfig["Reset Organization AI Config"]
    ResetOrgConfig --> ReadGuardrails["Read Inherited Guardrails"]
    ReadGuardrails --> CustomizeGuardrails["Customize From Template"]
    CustomizeGuardrails --> OverrideRule["Override One Guardrail Rule"]
    OverrideRule --> ResetGuardrails["Reset Guardrails"]
    ResetGuardrails --> ReadProvider["Read Provider Configuration"]
    ReadProvider --> TestConnection["Test Fake Provider Connection"]
    TestConnection --> SaveProvider["Conditionally Save Provider Config"]
    SaveProvider --> Cleanup["Reset State And Archive Organization"]
```

## State And Cleanup

The class stores intermediate state in static fields so ordered tests can verify transitions:

- `organization` stores the throwaway organization.
- `inheritedAiConfig` and `overrideAiConfig` preserve before-and-after organization AI states.
- `inheritedGuardrails` and `customGuardrails` preserve guardrail transitions.
- `templateId` identifies the selected policy template.
- `aiConfiguration` supports the provider connection and save checks.

The `@AfterAll` cleanup is defensive. If organization creation never completed, it exits. Otherwise it resets the client view, organization AI configuration, and guardrails when those states were created, then archives the organization. Raw cleanup methods are used so cleanup can proceed without depending on assertion behavior.

## Failure Isolation And Assumptions

The suite uses JUnit assumptions for dependent state. If organization creation, inherited configuration reads, guardrail customization, or provider configuration discovery fails, dependent tests are skipped rather than producing misleading secondary failures.

The provider save test is intentionally conditional because saving tenant-wide configuration can affect the registered tenant used by the pipeline. The test therefore runs only when the pipeline explicitly reports a registered tenant and when no unreadable stored key must be preserved.

## Verification Matrix

| Area | Read checks | Mutation checks | Reset or safety checks |
| --- | --- | --- | --- |
| Tenant assistant configs | Provider, model, style, synthetic defaults | Admin and client echo writes | Re-read equality |
| Client view | Tenant and organization resolution | Create and partial update | Reset is idempotent |
| Organization AI config | Inheritance and tenant projection | Valid override and unsupported-model rejection | Quick-action-only reset and full reset |
| Guardrails | Inherited rules and approval levels | Template materialization and rule override | Unknown-template rejection and full reset |
| Provider config | Active provider, model, supported models, key presence | Conditional save | Fake-key connection test is non-persistent |
| Organization lifecycle | Created identifier | Temporary state changes | Archive after cleanup |

## Related Implementation

The only source file represented by this module's supplied core component is [`AiSettingsTest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AiSettingsTest.java). The test imports the AI settings API, organization API, pipeline context, organization generator, and AI-settings DTO contracts from the OpenFrame OSS Library.

For deployment and service configuration, refer to the repository's platform documentation. This module documentation intentionally does not invent endpoint URLs or links to files that were not supplied or verified.
