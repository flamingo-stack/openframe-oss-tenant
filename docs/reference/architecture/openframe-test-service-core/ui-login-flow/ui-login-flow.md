# Ui Login Flow

The Ui Login Flow module provides the reusable Playwright workflow for authenticating a browser session in the OpenFrame user interface. It coordinates the page-object transitions required to reach the OpenFrame SSO login form, submits the supplied credentials, waits until the dashboard is loaded, and returns a navigation object for subsequent UI operations.

The implementation belongs to the `openframe-test-service-core` artifact in the OpenFrame OSS Library and is consumed by this repository through the OpenFrame test service. The flow is intentionally small: page objects own UI interactions, while Ui Login Flow owns the end-to-end ordering and readiness check.

**Source:** [Ui Login Flow implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/flow/UILoginFlow.java)

## Purpose and Scope

Ui Login Flow standardizes the login sequence used by browser-based tests and other test automation. Its responsibilities are:

- Accept a Playwright `Page` during construction.
- Navigate to the authentication entry point.
- Switch from the entry screen to the login form.
- Submit the email address.
- Select OpenFrame SSO sign-in.
- Complete credential authentication.
- Wait for the dashboard to report that it is loaded.
- Return a `NavigationSidebar` bound to the same browser page.

The flow does not define authentication policy, persist credentials, implement the page objects it calls, or expose a new browser page. Those concerns remain in the authentication and page-object layers.

## Component Structure

The module contains one core component:

| Component | Role |
| --- | --- |
| `UILoginFlow` | Orchestrates the browser login journey and returns the post-login navigation surface. |

The implementation uses these collaborating page objects:

| Collaborator | Observed responsibility in the flow |
| --- | --- |
| `Page` | Playwright browser-page context retained by the flow and passed to each page object. |
| `AuthEntryPage` | Starts navigation, switches to the login form, submits the email, and selects OpenFrame SSO. |
| `DashboardPage` | Represents the authenticated destination and supplies the `isLoaded` readiness predicate. |
| `NavigationSidebar` | Returned after login so callers can continue navigating the authenticated UI. |

The detailed behavior of these collaborators is defined outside this component. The flow relies only on the methods visible in its implementation.

## Architecture Overview

Ui Login Flow is an orchestration boundary between a test and the page-object model. The test provides a browser page and credentials. The flow delegates screen-specific operations to page objects and uses the dashboard as the synchronization point before returning control to the test.

```mermaid
flowchart LR
    Test["UI Test"] --> Flow["UILoginFlow"]
    Flow --> Browser["Playwright Page"]
    Flow --> Auth["AuthEntryPage"]
    Auth --> Sso["OpenFrame SSO Login"]
    Sso --> Dashboard["DashboardPage"]
    Dashboard --> Sidebar["NavigationSidebar"]
    Flow --> Sidebar
```

This arrangement keeps tests from duplicating selectors and transition order. It also makes the login completion condition explicit: the flow returns only after `DashboardPage.isLoaded()` evaluates successfully.

## Public Contract

### Constructor

```java
public UILoginFlow(Page page)
```

The constructor stores the supplied Playwright `Page` in the package-visible final field `page`. The same page instance is used for navigation, authentication, readiness polling, and creation of the returned sidebar.

### Login Method

```java
public NavigationSidebar login(String email, String password)
```

The `login` method accepts the credentials needed by the page-object sequence and returns a `NavigationSidebar` associated with the authenticated page.

The method does not return the dashboard object. Instead, it uses the dashboard as a readiness gate and exposes the sidebar as the caller's next navigation surface.

## Login Sequence

The implementation forms a fluent chain beginning with `AuthEntryPage`:

1. `navigate()` moves the page to the authentication entry point.
2. `switchToLogin()` selects the login path from the entry page.
3. `submitEmail(email)` supplies the user's email address.
4. `clickSignInWithOpenFrameSso()` selects the OpenFrame SSO option.
5. `login(email, password)` completes credential submission and produces a `DashboardPage`.
6. `page.waitForCondition(dashboardPage::isLoaded)` waits for the authenticated dashboard to become ready.
7. `new NavigationSidebar(this.page)` creates the post-login navigation object.

The exact navigation URL, selectors, timeout configuration, and authentication-provider behavior are not implemented in `UILoginFlow`; they are delegated to the referenced page objects and the Playwright configuration used by the test service.

## Process Flow

```mermaid
flowchart TD
    Start["Receive Page and Credentials"] --> Create["Create AuthEntryPage"]
    Create --> Navigate["Navigate to Authentication Entry"]
    Navigate --> Switch["Switch to Login"]
    Switch --> Email["Submit Email"]
    Email --> Select["Select OpenFrame SSO"]
    Select --> Credentials["Submit Email and Password"]
    Credentials --> Dashboard["Receive DashboardPage"]
    Dashboard --> Wait["Wait for Dashboard Loaded"]
    Wait --> Sidebar["Create NavigationSidebar"]
    Sidebar --> Return["Return Authenticated Navigation"]
```

The readiness wait occurs after the credential operation and before the sidebar is returned. This ordering prevents callers from immediately interacting with an incompletely initialized dashboard.

## Interaction Details

### Page Ownership

`UILoginFlow` does not create or close a browser context or page. The caller owns the lifecycle of the supplied Playwright `Page`. Ui Login Flow uses that page throughout the workflow and returns an object attached to it.

### Fluent Page-Object Transitions

The authentication sequence is expressed as a fluent chain. Each transition returns the next page-object type needed by the following operation. This keeps the sequence readable while preserving page-specific interaction logic in the page objects.

### Dashboard Readiness

After authentication, the flow stores the resulting `DashboardPage` and passes its method reference to Playwright's `waitForCondition`. The dashboard's `isLoaded` method is therefore the authoritative completion predicate visible to this component.

If the predicate does not become true within the configured Playwright wait behavior, the login method does not reach its return statement. The resulting timeout or page interaction failure is propagated to the caller rather than converted into a successful login result.

### Returned Navigation Surface

Once the dashboard is ready, the method constructs a new `NavigationSidebar` using the original page. The returned object gives later tests a stable entry point for authenticated navigation without exposing the intermediate authentication page objects.

## Data and Control Flow

```mermaid
sequenceDiagram
    participant Test as UI Test
    participant Flow as UILoginFlow
    participant Auth as AuthEntryPage
    participant Sso as OpenFrame SSO
    participant Dash as DashboardPage
    participant Playwright as Playwright Page

    Test->>Flow: login(email, password)
    Flow->>Auth: navigate()
    Auth-->>Flow: login entry state
    Flow->>Auth: switchToLogin()
    Auth-->>Flow: login form state
    Flow->>Auth: submitEmail(email)
    Auth-->>Flow: email submitted
    Flow->>Auth: clickSignInWithOpenFrameSso()
    Auth-->>Sso: open SSO login
    Flow->>Sso: login(email, password)
    Sso-->>Flow: DashboardPage
    Flow->>Playwright: waitForCondition(isLoaded)
    Playwright->>Dash: evaluate dashboard readiness
    Dash-->>Playwright: loaded or not loaded
    Playwright-->>Flow: readiness completed
    Flow->>Flow: create NavigationSidebar(page)
    Flow-->>Test: NavigationSidebar
```

The sequence shows the distinction between interactions and synchronization. Authentication is delegated to page objects, while the flow explicitly waits on the dashboard before returning.

## Failure and Boundary Behavior

The implementation has no local error handling or recovery branch. Failures therefore remain observable to the caller. Relevant failure boundaries include:

- Authentication-entry navigation failure.
- Login-form transition failure.
- Email or credential submission failure.
- OpenFrame SSO interaction failure.
- Dashboard construction or readiness failure.
- Playwright condition timeout.
- Construction failure for the returned navigation object.

Because the flow does not catch or wrap these failures, test runners can apply their normal reporting, retry, screenshot, and trace policies. A failed readiness condition must not be interpreted as a successful login.

## Usage Pattern

A caller supplies an existing Playwright page, creates the flow, and uses the returned sidebar for authenticated actions.

```java
Page page = browserContext.newPage();
NavigationSidebar navigation = new UILoginFlow(page).login(email, password);
```

The example intentionally leaves browser setup and credential sourcing to the surrounding test framework. Credentials should be provided through the test environment's approved secret mechanism rather than hard-coded in test sources.

## Testing Considerations

Tests that use Ui Login Flow should verify behavior after the method returns, not merely that the login form was submitted. The return contract means the dashboard readiness condition has completed successfully.

Recommended checks include:

- Use an isolated Playwright page or browser context for each independent login scenario.
- Supply credentials through controlled test configuration.
- Confirm that the returned `NavigationSidebar` can perform the next authenticated navigation action.
- Capture Playwright traces, screenshots, or page state when an authentication step fails.
- Keep assertions about dashboard contents and application features in the relevant UI tests rather than adding them to this orchestration class.
- Exercise invalid credentials and unavailable-dashboard cases at the test-suite level so propagated failures remain covered.

## Design Characteristics

### Single Responsibility

The class coordinates one business-level browser workflow: UI login. It does not own individual selectors, browser lifecycle management, or post-login feature behavior.

### Readiness-Oriented Return Contract

Returning only after `DashboardPage.isLoaded()` succeeds gives callers a stronger guarantee than returning immediately after credential submission. This reduces race conditions between authentication and the first authenticated UI action.

### Reusable Authentication Abstraction

By centralizing the sequence in one flow object, tests can share the same authentication behavior and remain focused on the feature under test. Changes to the login sequence can be implemented in the flow or its page objects instead of being repeated across tests.

## Maintenance Guidance

When modifying Ui Login Flow:

1. Preserve the dashboard readiness wait unless the authenticated destination contract changes.
2. Keep page-specific selectors and UI details in the corresponding page objects.
3. Preserve use of the original Playwright page when constructing the returned `NavigationSidebar`.
4. Update callers if the returned navigation type or authentication path changes.
5. Validate both successful authentication and propagated failure behavior.
6. Keep credential handling external to the flow implementation.

## Summary

Ui Login Flow is a compact but important test-infrastructure component. It turns a multi-step OpenFrame browser authentication sequence into one reusable `login` operation. Its key invariant is that a caller receives a `NavigationSidebar` only after the dashboard reports that it is loaded. The implementation is hosted by the OpenFrame OSS Library's test service core and uses Playwright page objects to isolate browser interactions from test scenarios.
