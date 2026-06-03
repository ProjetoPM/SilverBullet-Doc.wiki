# Automated Testing Framework — SilverBullet

This page describes the automated end-to-end (E2E) testing suite implemented for the SilverBullet platform. The framework is designed to validate functional requirements using a Behavior-Driven Development (BDD) approach.

---

## 🛠️ Technology Stack

The testing framework is built using the following technologies:

* **Language:** Java 17
* **Behavior-Driven Development:** Cucumber JVM (Gherkin syntax)
* **Browser Automation:** Selenium WebDriver (Chrome and Firefox)
* **Test Execution & Assertions:** JUnit 5
* **Build & Dependency Management:** Maven

---

## 📂 Project Architecture

The test suite follows a structured architecture to separate test specifications, step definitions, browser management, and UI element repositories:

```text
java-and-cucumber/
├── files/
│   └── repository.yaml         # Selector Repository (YAML mapping page elements to selectors)
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── environment/     # Browser setup, configurations, and ChromeOptions
│   │   │   ├── runner/          # RunCucumberTest JUnit runner
│   │   │   └── steps/           # Reusable Step Definitions
│   │   │       ├── general/     # Shared interaction, browser, and assertion steps
│   │   │       ├── project/     # Project-specific steps
│   │   │       ├── workspace/   # Workspace-specific steps
│   │   │       └── ...
│   │   └── resources/
│   │       ├── features/        # Gherkin .feature files (UC01, UC02, UC03, UC11)
│   │       └── project.properties
```

---

## 🚀 Core Design Patterns

### 1. Element Repository (YAML Selector Map)
Instead of hardcoding CSS or XPath selectors in Java Step Definitions, we use a centralized `repository.yaml` file.
* **How it works:** Feature files reference UI elements by logical aliases (e.g., `LoginPage.btnLogin` or `WorkspacePage.txtWorkspaceName`).
* **Benefit:** If the website layout changes, only `repository.yaml` needs to be updated. Step definitions and features remain untouched.

### 2. Isolated and Self-Cleaning Tests
To ensure test reliability and prevent database clutter:
* Every test scenario is independent.
* Scenarios that create entities (like workspaces or projects) are designed to **delete** them during the execution (e.g. at the end of the scenario), restoring the platform's state.
* Timestamps are appended to created entity names to prevent naming collisions during concurrent or back-to-back runs.

### 3. Smart Browser Lifecycle Management
The `environment.Browser` class manages the driver instance. 
* To prevent Chrome's security alert popups (such as the "Change your password" or "Save password" bubbles) from intercepting and blocking clicks on the UI, Chrome is initialized with custom `ChromeOptions` that disable credential managers and leak detection alerts.

---

## 🏃 How to Run the Tests

You can execute the tests from your terminal:

```bash
# Run all tests using Maven
mvn clean test
```

To run a specific subset of tests, configure the `@CucumberOptions` tags in `runner.RunCucumberTest.java` (e.g., `@UC01`, `@Workspace`, `@Project`, `@ProjectCharter`).

---

* 🔙[Home](Home)

## 📝 Documented Test Cases

* [RF01 - Authentication Tests](RF01‐AuthenticationTests)
* [RF02 - Workspace Management Tests](RF02‐WorkspaceManagementTests)
* [RF03 - Project Management Tests](RF03‐ProjectManagementTests)
* [RF11 - Project Charter Tests](RF11‐ProjectCharterTests)
* [RF12 - Business Case Tests](RF12‐BusinessCaseTests)
* [RF13 - Project Benefits Tests](RF13‐ProjectBenefitsTests)
* [RF14 - Assumptions Tests](RF14‐AssumptionsTests)
* [RF15 - Stakeholder Register Tests](RF15‐StakeholderRegisterTests)