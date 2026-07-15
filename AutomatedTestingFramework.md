# Automated Testing Framework — SilverBullet

This page describes the automated end-to-end (E2E) testing suite implemented for the SilverBullet platform. The framework is designed to validate functional requirements using a Behavior-Driven Development (BDD) approach.


---

## 📊 E2E Test Coverage & Progress Dashboard

This dashboard provides a real-time visual overview of the E2E test coverage across all project phases and functional requirements (RFs).

### 📈 General Progress
| 📋 Total Requirements | ✅ E2E Automated | ⏳ E2E Ready / Pending | 🚧 Blocked (In Dev) | 💤 Blocked (Pending Impl) | 📊 Coverage Rate |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **72 RFs** | **32 RFs** | **10 RFs** | **12 RFs** | **18 RFs** | **44.4%** |

* **E2E Automated**: Features implemented and E2E tests automated.
* **E2E Ready / Pending**: Features implemented in the app, but E2E tests are still pending (our direct backlog).
* **Blocked (In Dev)**: Features currently in development or refactoring (testing blocked).
* **Blocked (Pending Implementation)**: Features not yet implemented in the app (testing blocked).

```mermaid
pie title E2E Test Automation Progress
    "Automated & Documented" : 32
    "E2E Ready / Pending" : 10
    "Blocked (In Dev / Refactoring)" : 12
    "Blocked (Pending Implementation)" : 18
```

<a name="roadmap"></a>
### 🗺️ Project Phase Coverage Roadmap

Below is the status of E2E test coverage mapped as a pipeline across the standard project phases. **Click on any phase block to jump to its detailed requirements list:**

```mermaid
flowchart LR
    %% Styling classes
    classDef done fill:#d4edda,stroke:#28a745,color:#155724,stroke-width:2px;
    classDef inprogress fill:#fff3cd,stroke:#ffc107,color:#856404,stroke-width:2px;
    classDef pending fill:#f8d7da,stroke:#dc3545,color:#721c24,stroke-width:1px;

    P1["Initiation<br>(100% - 8/8 RFs)<br>✅ Completed"]:::done
    P2["Planning<br>(60% - 12/20 RFs)<br>🚧 In Progress"]:::inprogress
    P3["Execution<br>(30% - 4/13 RFs)<br>🚧 In Progress"]:::inprogress
    P4["Monitoring<br>(22% - 5/22 RFs)<br>🚧 In Progress"]:::inprogress
    P5["Closing<br>(75% - 3/4 RFs)<br>🚧 In Progress"]:::inprogress
    P6["Platform / General<br>(0% - 0/5 RFs)<br>⏳ Pending"]:::pending

    P1 --> P2 --> P3 --> P4 --> P5 --> P6

    %% Click interactions (Anchors breaking out of GitHub iframe)
    click P1 href "https://github.com/ProjetoPM/SilverBullet-Doc/wiki/AutomatedTestingFramework#phase-1-initiation" "Go to Initiation" _parent
    click P2 href "https://github.com/ProjetoPM/SilverBullet-Doc/wiki/AutomatedTestingFramework#phase-2-planning" "Go to Planning" _parent
    click P3 href "https://github.com/ProjetoPM/SilverBullet-Doc/wiki/AutomatedTestingFramework#phase-3-execution" "Go to Execution" _parent
    click P4 href "https://github.com/ProjetoPM/SilverBullet-Doc/wiki/AutomatedTestingFramework#phase-4-monitoring-and-controlling" "Go to Monitoring" _parent
    click P5 href "https://github.com/ProjetoPM/SilverBullet-Doc/wiki/AutomatedTestingFramework#phase-5-closing" "Go to Closing" _parent
    click P6 href "https://github.com/ProjetoPM/SilverBullet-Doc/wiki/AutomatedTestingFramework#phase-6-platform-and-general" "Go to Platform / General" _parent
```

### 📅 E2E Testing Milestone Roadmap (Gantt Chart)

The following Gantt chart represents the chronological progression of E2E test coverage, separating completed automation, the ready backlog, and requirements blocked by application development:

```mermaid
gantt
    title E2E Test Coverage Timeline & Backlog
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Initiation (100% Covered)
    Automated (RF01-RF03, RF11-RF15)   :active, 2026-01-01, 2026-01-31

    section Planning (60% Covered)
    Automated (RF16-RF18, RF23, RF27, RF29-RF32, RF36-RF38) :active, 2026-02-01, 2026-02-28
    Ready / Pending (RF39) :crit, 2026-06-01, 2026-06-10
    Blocked by Dev (RF19-RF22, RF28, RF54, RF63) :2026-06-10, 2026-07-31

    section Execution (30.7% Covered)
    Automated (RF33-RF34, RF40, RF45) :active, 2026-03-01, 2026-03-20
    Ready / Pending (RF24-RF26, RF46, RF50) :crit, 2026-06-10, 2026-06-25
    Blocked by Dev (RF48, RF49, RF67-RF68) :2026-06-25, 2026-07-31

    section Monitoring (22.7% Covered)
    Automated (RF35, RF41-RF44) :active, 2026-03-20, 2026-04-15
    Ready / Pending (RF04-RF06, RF70) :crit, 2026-06-25, 2026-07-10
    Blocked by Dev (RF07-RF10, RF51-RF53, RF57-RF60, RF65, RF69) :2026-07-10, 2026-07-31

    section Closing (75% Covered)
    Automated (RF47, RF71-RF72) :active, 2026-04-15, 2026-04-30
    Blocked by Dev (RF55) :2026-04-30, 2026-05-15
```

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
│   │   │       ├── initiation/  # Domain-driven step packages for the Initiating Phase
│   │   │       │   ├── businesscase/
│   │   │       │   ├── stakeholders/
│   │   │       │   └── ...
│   │   │       ├── planning/    # Step packages for the Planning Phase (can be subdivided)
│   │   │       ├── execution/   # Step packages for the Executing Phase (can be subdivided)
│   │   │       ├── monitoring/  # Step packages for the Monitoring & Controlling Phase
│   │   │       ├── closing/     # Step packages for the Closing Phase
│   │   │       ├── project/     # Project-specific steps
│   │   │       └── workspace/   # Workspace-specific steps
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
* Every test scenario is strictly independent. No scenario assumes a previous scenario left a record.
* **Self-Cleaning / State Reset:** Scenarios that create entities (like workspaces or projects) are designed to **delete** them via teardown steps before closing the browser, ensuring a pristine environment for subsequent runs.
* Timestamps are appended to created entity names to prevent naming collisions during concurrent or back-to-back runs.

### 3. Smart Browser Lifecycle Management
The `environment.Browser` class manages the driver instance. 
* To prevent Chrome's security alert popups (such as the "Change your password" or "Save password" bubbles) from intercepting and blocking clicks on the UI, Chrome is initialized with custom `ChromeOptions` that disable credential managers and leak detection alerts.

### 4. Multi-Locale (I18n) Testing
To guarantee localization works correctly across the platform:
* Scenarios that assert visible text (toasts, generic validation messages, modals) are structured as `Scenario Outline` blocks.
* A `<locale>` column in the `Examples` table ensures the exact same user journey is tested in both Portuguese (default) and English.
* The application language is seamlessly switched via the UI selector at the start of the scenario.

### 5. Validation Deduplication
When multiple input fields trigger the exact same validation message, or there are multiple scenarios resulting in the same validation state, matrix testing is intelligently optimized. Instead of testing all fields in all languages, a single representative field or simultaneous submission (e.g., both fields left empty at once) is tested in both locales to prove translation functionality without bloating the execution time.

---

## 🏃 How to Run the Tests

You can execute the tests from your terminal:

```bash
# Run all tests using Maven
mvn clean test
```

To run a specific subset of tests, configure the `@CucumberOptions` tags in `runner.RunCucumberTest.java` (e.g., `@UC01`, `@Workspace`, `@Project`, `@ProjectCharter`).

---

* 🔙 [Home](Home)

## 📝 Documented Test Cases

The test cases are grouped below according to their respective project phases.

### Phase 1: Initiation

| RF | Requirement Name | Status | Test Page |
| :--- | :--- | :--- | :--- |
| **RF01** | Authentication | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF01 - Authentication Tests](RF01‐AuthenticationTests) |
| **RF02** | Manage Workspaces | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF02 - Manage Workspaces Tests](RF02‐WorkspaceManagementTests) |
| **RF03** | Manage Projects | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF03 - Manage Projects Tests](RF03‐ProjectManagementTests) |
| **RF11** | Project Charter | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF11 - Project Charter Tests](RF11‐ProjectCharterTests) |
| **RF12** | Business Case | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF12 - Business Case Tests](RF12‐BusinessCaseTests) |
| **RF13** | Project Benefits | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF13 - Project Benefits Tests](RF13‐ProjectBenefitsTests) |
| **RF14** | Assumptions | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF14 - Assumptions Tests](RF14‐AssumptionsTests) |
| **RF15** | Stakeholder Register | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF15 - Stakeholder Register Tests](RF15‐StakeholderRegisterTests) |

[🔝 Return to Roadmap](#roadmap)

### Phase 2: Planning

| RF | Requirement Name | Status | Test Page |
| :--- | :--- | :--- | :--- |
| **RF16** | Project Management Plan | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF16 - Project Management Plan Tests](RF16‐ProjectManagementPlanTests) |
| **RF17** | Requirements Management Plan | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF17 - Requirements Management Plan Tests](RF17‐RequirementsManagementPlanTests) |
| **RF18** | Requirements Documentation | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF18 - Requirements Documentation Tests](RF18‐RequirementsDocumentationTests) |
| **RF19** | Activities | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF19 - Activities Tests](RF19‐ActivitiesTests) |
| **RF20** | Physical Resources | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF20 - Physical Resources Tests](RF20‐PhysicalResourcesTests) |
| **RF21** | Activity Costs | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF21 - Activity Costs Tests](RF21‐ActivityCostsTests) |
| **RF22** | Physical Resource Costs | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF22 - Physical Resource Costs Tests](RF22‐PhysicalResourceCostsTests) |
| **RF23** | Work Breakdown Structure (WBS) | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF23 - Work Breakdown Structure (WBS) Tests](RF23‐WorkBreakdownStructureTests) |
| **RF27** | Scope Statement | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF27 - Scope Statement Tests](RF27‐ScopeStatementTests) |
| **RF28** | Cost Management Plan | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF28 - Cost Management Plan Tests](RF28‐CostManagementPlanTests) |
| **RF29** | Quality Management Plan | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF29 - Quality Management Plan Tests](RF29‐QualityManagementPlanTests) |
| **RF30** | Resource Management Plan | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF30 - Resource Management Plan Tests](RF30‐ResourceManagementPlanTests) |
| **RF31** | Communications | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF31 - Communications Tests](RF31‐CommunicationsTests) |
| **RF32** | Risk Management Plan | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF32 - Risk Management Plan Tests](RF32‐RiskManagementPlanTests) |
| **RF36** | Procurement Management Plan | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF36 - Procurement Management Plan Tests](RF36‐ProcurementManagementPlanTests) |
| **RF37** | Procurement Assumptions | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF37 - Procurement Assumptions Tests](RF37‐ProcurementAssumptionsTests) |
| **RF38** | Procurement Specifications | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF38 - Procurement Specifications Tests](RF38‐ProcurementSpecificationsTests) |
| **RF39** | Stakeholder Engagement | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF39 - Stakeholder Engagement Tests](RF39‐StakeholderEngagementTests) |
| **RF54** | Project Schedule Network Diagram | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF54 - Project Schedule Network Diagram Tests](RF54‐ProjectScheduleNetworkDiagramTests) |
| **RF63** | Plan Acquisition | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF63 - Plan Acquisition Tests](RF63‐PlanAcquisitionTests) |

[🔝 Return to Roadmap](#roadmap)

### Phase 3: Execution

| RF | Requirement Name | Status | Test Page |
| :--- | :--- | :--- | :--- |
| **RF24** | Kanban — Manager | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF24 - Kanban — Manager Tests](RF24‐KanbanManagerTests) |
| **RF25** | Kanban — Developer | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF25 - Kanban — Developer Tests](RF25‐KanbanDeveloperTests) |
| **RF26** | Gantt Chart | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF26 - Gantt Chart Tests](RF26‐GanttChartTests) |
| **RF33** | Risk Register | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF33 - Risk Register Tests](RF33‐RiskRegisterTests) |
| **RF34** | Risk Responses | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF34 - Risk Responses Tests](RF34‐RiskResponsesTests) |
| **RF40** | Issue Log | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF40 - Issue Log Tests](RF40‐IssueLogTests) |
| **RF45** | Team Appointment Charter | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF45 - Team Appointment Charter Tests](RF45‐TeamAppointmentCharterTests) |
| **RF46** | Change Log | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF46 - Change Log Tests](RF46‐ChangeLogTests) |
| **RF48** | Stakeholder Remuneration | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF48 - Stakeholder Remuneration Tests](RF48‐StakeholderRemunerationTests) |
| **RF49** | Stakeholder Groups | ![Feature In Dev](https://img.shields.io/badge/Feature-In_Dev-yellow?style=flat-square) | [RF49 - Stakeholder Groups Tests](RF49‐StakeholderGroupsTests) |
| **RF50** | Team Evaluation | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF50 - Team Evaluation Tests](RF50‐TeamEvaluationTests) |
| **RF67** | Import Activity Data | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF67 - Import Activity Data Tests](RF67‐ImportActivityDataTests) |
| **RF68** | GitHub Integration | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF68 - GitHub Integration Tests](RF68‐GitHubIntegrationTests) |

[🔝 Return to Roadmap](#roadmap)

### Phase 4: Monitoring and Controlling

| RF | Requirement Name | Status | Test Page |
| :--- | :--- | :--- | :--- |
| **RF04** | Access Documents | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF04 - Access Documents Tests](RF04‐AccessDocumentsTests) |
| **RF05** | Submit Report | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF05 - Submit Report Tests](RF05‐SubmitReportTests) |
| **RF06** | Evaluate Student | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF06 - Evaluate Student Tests](RF06‐EvaluateStudentTests) |
| **RF07** | View History | ![Feature In Dev](https://img.shields.io/badge/Feature-In_Dev-yellow?style=flat-square) | [RF07 - View History Tests](RF07‐ViewHistoryTests) |
| **RF08** | Synchronous Editing | ![Feature In Dev](https://img.shields.io/badge/Feature-In_Dev-yellow?style=flat-square) | [RF08 - Synchronous Editing Tests](RF08‐SynchronousEditingTests) |
| **RF09** | Field Selection — ToolBox | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF09 - Field Selection — ToolBox Tests](RF09‐FieldSelectionToolBoxTests) |
| **RF10** | Field Description | ![Feature In Dev](https://img.shields.io/badge/Feature-In_Dev-yellow?style=flat-square) | [RF10 - Field Description Tests](RF10‐FieldDescriptionTests) |
| **RF35** | Risk Verification | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF35 - Risk Verification Tests](RF35‐RiskVerificationTests) |
| **RF41** | Work Performance Report | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF41 - Work Performance Report Tests](RF41‐WorkPerformanceReportTests) |
| **RF42** | Project Report | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF42 - Project Report Tests](RF42‐ProjectReportTests) |
| **RF43** | Quality Verification | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF43 - Quality Verification Tests](RF43‐QualityVerificationTests) |
| **RF44** | Quality Report | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF44 - Quality Report Tests](RF44‐QualityReportTests) |
| **RF51** | Human Resource Breakdown Structure | ![Feature In Dev](https://img.shields.io/badge/Feature-In_Dev-yellow?style=flat-square) | [RF51 - Human Resource Breakdown Structure Tests](RF51‐HumanResourceBreakdownStructureTests) |
| **RF52** | Physical Resource Breakdown Structure | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF52 - Physical Resource Breakdown Structure Tests](RF52‐PhysicalResourceBreakdownStructureTests) |
| **RF53** | Cost Dashboard | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF53 - Cost Dashboard Tests](RF53‐CostDashboardTests) |
| **RF57** | Change History — Manager | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF57 - Change History — Manager Tests](RF57‐ChangeHistoryManagerTests) |
| **RF58** | Change History — Professor | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF58 - Change History — Professor Tests](RF58‐ChangeHistoryProfessorTests) |
| **RF59** | Feedback Center — Manager | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF59 - Feedback Center — Manager Tests](RF59‐FeedbackCenterManagerTests) |
| **RF60** | Feedback Center — Professor | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF60 - Feedback Center — Professor Tests](RF60‐FeedbackCenterProfessorTests) |
| **RF65** | Project General Dashboard | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF65 - Project General Dashboard Tests](RF65‐ProjectGeneralDashboardTests) |
| **RF69** | Stakeholder Costs | ![Feature In Dev](https://img.shields.io/badge/Feature-In_Dev-yellow?style=flat-square) | [RF69 - Stakeholder Costs Tests](RF69‐StakeholderCostsTests) |
| **RF70** | Feedback | ![E2E Pending](https://img.shields.io/badge/E2E-Pending-lightgrey?style=flat-square) | [RF70 - Feedback Tests](RF70‐FeedbackTests) |

[🔝 Return to Roadmap](#roadmap)

### Phase 5: Closing

| RF | Requirement Name | Status | Test Page |
| :--- | :--- | :--- | :--- |
| **RF47** | Project Closure Term | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF47 - Project Closure Term Tests](RF47‐ProjectClosureTermTests) |
| **RF55** | Delivery Acceptance Term | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF55 - Delivery Acceptance Term Tests](RF55‐DeliveryAcceptanceTermTests) |
| **RF71** | Procurement Closure | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF71 - Procurement Closure](RF71‐ProcurementClosureTests) |
| **RF72** | Final Report | ![Automated](https://img.shields.io/badge/E2E-Automated-success?style=flat-square) | [RF72 - Final Report](RF72-FinalReportTests) |

[🔝 Return to Roadmap](#roadmap)

### Phase 6: Platform and General

| RF | Requirement Name | Status | Test Page |
| :--- | :--- | :--- | :--- |
| **RF56** | User Guide | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF56 - User Guide Tests](RF56‐UserGuideTests) |
| **RF61** | Document Permission Editing | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF61 - Document Permission Editing Tests](RF61‐DocumentPermissionEditingTests) |
| **RF62** | Landing Page | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF62 - Landing Page Tests](RF62‐LandingPageTests) |
| **RF64** | Free Trial | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF64 - Free Trial Tests](RF64‐FreeTrialTests) |
| **RF66** | Export Information | ![Feature Pending](https://img.shields.io/badge/Feature-Pending-red?style=flat-square) | [RF66 - Export Information Tests](RF66‐ExportInformationTests) |

[🔝 Return to Roadmap](#roadmap)
