# Automated Testing Framework — SilverBullet

This page describes the automated end-to-end (E2E) testing suite implemented for the SilverBullet platform. The framework is designed to validate functional requirements using a Behavior-Driven Development (BDD) approach.


---

## 📊 E2E Test Coverage & Progress Dashboard

This dashboard provides a real-time visual overview of the E2E test coverage across all project phases and functional requirements (RFs).

### 📈 General Progress
| 📋 Total Requirements | ✅ E2E Automated | 🚧 Feature In Dev / Test Blocked | ⏳ E2E Pending | 📊 Coverage Rate |
| :---: | :---: | :---: | :---: | :---: |
| **72 RFs** | **32 RFs** | **6 RFs** | **34 RFs** | **44.4%** |

```mermaid
pie title E2E Test Automation Progress
    "Automated & Documented" : 32
    "Feature In Dev / Test Blocked" : 6
    "Pending Automation" : 34
```

### 🗺️ Project Phase Coverage Roadmap

Below is the status of E2E test coverage mapped by project phase:

```mermaid
flowchart TD
    %% Styling classes
    classDef done fill:#d4edda,stroke:#28a745,color:#155724,stroke-width:1.5px;
    classDef indev fill:#fff3cd,stroke:#ffc107,color:#856404,stroke-width:1.5px;
    classDef pending fill:#f8d7da,stroke:#dc3545,color:#721c24,stroke-width:1px;

    subgraph P1 ["Iniciação (100% - 8/8)"]
        direction LR
        RF01["RF01: Auth"]:::done
        RF02["RF02: Workspaces"]:::done
        RF03["RF03: Projects"]:::done
        RF11["RF11: Charter"]:::done
        RF12["RF12: Business Case"]:::done
        RF13["RF13: Benefits"]:::done
        RF14["RF14: Assumptions"]:::done
        RF15["RF15: Stakeholders"]:::done
    end

    subgraph P2 ["Planejamento (75% - 15/20)"]
        direction LR
        RF16["RF16: PM Plan"]:::done
        RF17["RF17: Req Plan"]:::done
        RF18["RF18: Req Doc"]:::done
        RF19["RF19: Activities"]:::pending
        RF20["RF20: Phys Res"]:::pending
        RF21["RF21: Act Costs"]:::pending
        RF22["RF22: Res Costs"]:::pending
        RF23["RF23: WBS"]:::done
        RF27["RF27: Scope"]:::done
        RF28["RF28: Cost Plan"]:::pending
        RF29["RF29: Quality Plan"]:::done
        RF30["RF30: Resource Plan"]:::done
        RF31["RF31: Comm Plan"]:::done
        RF32["RF32: Risk Plan"]:::done
        RF36["RF36: Proc Plan"]:::done
        RF37["RF37: Proc Assumptions"]:::done
        RF38["RF38: Proc Specs"]:::done
        RF39["RF39: Stakeholder Eng"]:::pending
        RF54["RF54: Net Diagram"]:::pending
        RF63["RF63: Plan Acquisition"]:::pending
    end

    subgraph P3 ["Execução (30% - 4/13)"]
        direction LR
        RF24["RF24: Kanban Mgr"]:::pending
        RF25["RF25: Kanban Dev"]:::pending
        RF26["RF26: Gantt"]:::pending
        RF33["RF33: Risk Register"]:::done
        RF34["RF34: Risk Responses"]:::done
        RF40["RF40: Issue Log"]:::done
        RF45["RF45: Team Charter"]:::done
        RF46["RF46: Change Log"]:::pending
        RF48["RF48: Remuneration"]:::pending
        RF49["RF49: Stakeholder Grps"]:::indev
        RF50["RF50: Team Eval"]:::pending
        RF67["RF67: Import Data"]:::pending
        RF68["RF68: GitHub Int"]:::pending
    end

    subgraph P4 ["Monitoramento e Controle (22% - 5/22)"]
        direction LR
        RF04["RF04: Doc Access"]:::pending
        RF05["RF05: Submit Report"]:::pending
        RF06["RF06: Eval Student"]:::pending
        RF07["RF07: History"]:::indev
        RF08["RF08: Sync Edit"]:::indev
        RF09["RF09: Toolbox"]:::pending
        RF10["RF10: Hint Description"]:::indev
        RF35["RF35: Risk Verify"]:::done
        RF41["RF41: Perf Report"]:::done
        RF42["RF42: Proj Report"]:::done
        RF43["RF43: Quality Check"]:::done
        RF44["RF44: Quality Report"]:::done
        RF51["RF51: HR Breakdown"]:::indev
        RF52["RF52: Phys Breakdown"]:::pending
        RF53["RF53: Cost Dash"]:::pending
        RF57["RF57: Hist Manager"]:::pending
        RF58["RF58: Hist Professor"]:::pending
        RF59["RF59: Feedback Mgr"]:::pending
        RF60["RF60: Feedback Prof"]:::pending
        RF65["RF65: Gen Dash"]:::pending
        RF69["RF69: Stakeholder Costs"]:::indev
        RF70["RF70: Feedback"]:::pending
    end

    subgraph P5 ["Encerramento (75% - 3/4)"]
        direction LR
        RF47["RF47: Closure Term"]:::done
        RF55["RF55: Acceptance Term"]:::pending
        RF71["RF71: Proc Closure"]:::done
        RF72["RF72: Final Report"]:::done
    end

    subgraph P6 ["Plataforma / Geral (0% - 0/5)"]
        direction LR
        RF56["RF56: User Guide"]:::pending
        RF61["RF61: Permissions"]:::pending
        RF62["RF62: Landing Page"]:::pending
        RF64["RF64: Free Trial"]:::pending
        RF66["RF66: Export Info"]:::pending
    end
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

* 🔙[Home](Home)

## 📝 Documented Test Cases

✅ = test page created and documented

| RF | Test Page |
| :--- | :--- |
| ✅ RF01 — Authentication | [RF01 - Authentication Tests](RF01‐AuthenticationTests) |
| ✅ RF02 — Manage Workspaces | [RF02 - Manage Workspaces Tests](RF02‐WorkspaceManagementTests) |
| ✅ RF03 — Manage Projects | [RF03 - Manage Projects Tests](RF03‐ProjectManagementTests) |
| RF04 — Access Documents | [RF04 - Access Documents Tests](RF04‐AccessDocumentsTests) |
| RF05 — Submit Report | [RF05 - Submit Report Tests](RF05‐SubmitReportTests) |
| RF06 — Evaluate Student | [RF06 - Evaluate Student Tests](RF06‐EvaluateStudentTests) |
| RF07 — View History | [RF07 - View History Tests](RF07‐ViewHistoryTests) |
| RF08 — Synchronous Editing | [RF08 - Synchronous Editing Tests](RF08‐SynchronousEditingTests) |
| RF09 — Field Selection — ToolBox | [RF09 - Field Selection — ToolBox Tests](RF09‐FieldSelectionToolBoxTests) |
| RF10 — Field Description | [RF10 - Field Description Tests](RF10‐FieldDescriptionTests) |
| ✅ RF11 — Project Charter | [RF11 - Project Charter Tests](RF11‐ProjectCharterTests) |
| ✅ RF12 — Business Case | [RF12 - Business Case Tests](RF12‐BusinessCaseTests) |
| ✅ RF13 — Project Benefits | [RF13 - Project Benefits Tests](RF13‐ProjectBenefitsTests) |
| ✅ RF14 — Assumptions | [RF14 - Assumptions Tests](RF14‐AssumptionsTests) |
| ✅ RF15 — Stakeholder Register | [RF15 - Stakeholder Register Tests](RF15‐StakeholderRegisterTests) |
| ✅ RF16 — Project Management Plan | [RF16 - Project Management Plan Tests](RF16‐ProjectManagementPlanTests) |
| ✅ RF17 — Requirements Management Plan | [RF17 - Requirements Management Plan Tests](RF17‐RequirementsManagementPlanTests) |
| ✅ RF18 — Requirements Documentation | [RF18 - Requirements Documentation Tests](RF18‐RequirementsDocumentationTests) |
| RF19 — Activities | [RF19 - Activities Tests](RF19‐ActivitiesTests) |
| RF20 — Physical Resources | [RF20 - Physical Resources Tests](RF20‐PhysicalResourcesTests) |
| RF21 — Activity Costs | [RF21 - Activity Costs Tests](RF21‐ActivityCostsTests) |
| RF22 — Physical Resource Costs | [RF22 - Physical Resource Costs Tests](RF22‐PhysicalResourceCostsTests) |
| ✅ RF23 — Work Breakdown Structure (WBS) | [RF23 - Work Breakdown Structure (WBS) Tests](RF23‐WorkBreakdownStructureTests) |
| RF24 — Kanban — Manager | [RF24 - Kanban — Manager Tests](RF24‐KanbanManagerTests) |
| RF25 — Kanban — Developer | [RF25 - Kanban — Developer Tests](RF25‐KanbanDeveloperTests) |
| RF26 — Gantt Chart | [RF26 - Gantt Chart Tests](RF26‐GanttChartTests) |
| ✅ RF27 — Scope Statement | [RF27 - Scope Statement Tests](RF27‐ScopeStatementTests) |
| RF28 — Cost Management Plan | [RF28 - Cost Management Plan Tests](RF28‐CostManagementPlanTests) |
| ✅ RF29 — Quality Management Plan | [RF29 - Quality Management Plan Tests](RF29‐QualityManagementPlanTests) |
| ✅ RF30 — Resource Management Plan | [RF30 - Resource Management Plan Tests](RF30‐ResourceManagementPlanTests) |
| ✅ RF31 — Communications | [RF31 - Communications Tests](RF31‐CommunicationsTests) |
| ✅ RF32 — Risk Management Plan | [RF32 - Risk Management Plan Tests](RF32‐RiskManagementPlanTests) |
| ✅ RF33 — Risk Register | [RF33 - Risk Register Tests](RF33‐RiskRegisterTests) |
| ✅ RF34 — Risk Responses | [RF34 - Risk Responses Tests](RF34‐RiskResponsesTests) |
| ✅ RF35 — Risk Verification | [RF35 - Risk Verification Tests](RF35‐RiskVerificationTests) |
| ✅ RF36 — Procurement Management Plan | [RF36 - Procurement Management Plan Tests](RF36‐ProcurementManagementPlanTests) |
| ✅ RF37 — Procurement Assumptions | [RF37 - Procurement Assumptions Tests](RF37‐ProcurementAssumptionsTests) |
| ✅ RF38 — Procurement Specifications | [RF38 - Procurement Specifications Tests](RF38‐ProcurementSpecificationsTests) |
| RF39 — Stakeholder Engagement | [RF39 - Stakeholder Engagement Tests](RF39‐StakeholderEngagementTests) |
| ✅ RF40 — Issue Log | [RF40 - Issue Log Tests](RF40‐IssueLogTests) |
| ✅ RF41 — Work Performance Report | [RF41 - Work Performance Report Tests](RF41‐WorkPerformanceReportTests) |
| ✅ RF42 — Project Report | [RF42 - Project Report Tests](RF42‐ProjectReportTests) |
| ✅ RF43 — Quality Verification | [RF43 - Quality Verification Tests](RF43‐QualityVerificationTests) |
| ✅ RF44 — Quality Report | [RF44 - Quality Report Tests](RF44‐QualityReportTests) |
| ✅ RF45 — Team Appointment Charter | [RF45 - Team Appointment Charter Tests](RF45‐TeamAppointmentCharterTests) |
| RF46 — Change Log | [RF46 - Change Log Tests](RF46‐ChangeLogTests) |
| ✅ RF47 — Project Closure Term | [RF47 - Project Closure Term Tests](RF47‐ProjectClosureTermTests) |
| RF48 — Stakeholder Remuneration | [RF48 - Stakeholder Remuneration Tests](RF48‐StakeholderRemunerationTests) |
| RF49 — Stakeholder Groups | [RF49 - Stakeholder Groups Tests](RF49‐StakeholderGroupsTests) |
| RF50 — Team Evaluation | [RF50 - Team Evaluation Tests](RF50‐TeamEvaluationTests) |
| RF51 — Human Resource Breakdown Structure | [RF51 - Human Resource Breakdown Structure Tests](RF51‐HumanResourceBreakdownStructureTests) |
| RF52 — Physical Resource Breakdown Structure | [RF52 - Physical Resource Breakdown Structure Tests](RF52‐PhysicalResourceBreakdownStructureTests) |
| RF53 — Cost Dashboard | [RF53 - Cost Dashboard Tests](RF53‐CostDashboardTests) |
| RF54 — Project Schedule Network Diagram | [RF54 - Project Schedule Network Diagram Tests](RF54‐ProjectScheduleNetworkDiagramTests) |
| RF55 — Delivery Acceptance Term | [RF55 - Delivery Acceptance Term Tests](RF55‐DeliveryAcceptanceTermTests) |
| RF56 — User Guide | [RF56 - User Guide Tests](RF56‐UserGuideTests) |
| RF57 — Change History — Manager | [RF57 - Change History — Manager Tests](RF57‐ChangeHistoryManagerTests) |
| RF58 — Change History — Professor | [RF58 - Change History — Professor Tests](RF58‐ChangeHistoryProfessorTests) |
| RF59 — Feedback Center — Manager | [RF59 - Feedback Center — Manager Tests](RF59‐FeedbackCenterManagerTests) |
| RF60 — Feedback Center — Professor | [RF60 - Feedback Center — Professor Tests](RF60‐FeedbackCenterProfessorTests) |
| RF61 — Document Permission Editing | [RF61 - Document Permission Editing Tests](RF61‐DocumentPermissionEditingTests) |
| RF62 — Landing Page | [RF62 - Landing Page Tests](RF62‐LandingPageTests) |
| RF63 — Plan Acquisition | [RF63 - Plan Acquisition Tests](RF63‐PlanAcquisitionTests) |
| RF64 — Free Trial | [RF64 - Free Trial Tests](RF64‐FreeTrialTests) |
| RF65 — Project General Dashboard | [RF65 - Project General Dashboard Tests](RF65‐ProjectGeneralDashboardTests) |
| RF66 — Export Information | [RF66 - Export Information Tests](RF66‐ExportInformationTests) |
| RF67 — Import Activity Data | [RF67 - Import Activity Data Tests](RF67‐ImportActivityDataTests) |
| RF68 — GitHub Integration | [RF68 - GitHub Integration Tests](RF68‐GitHubIntegrationTests) |
| RF69 — Stakeholder Costs | [RF69 - Stakeholder Costs Tests](RF69‐StakeholderCostsTests) |
| RF70 — Feedback | [RF70 - Feedback Tests](RF70‐FeedbackTests) |
| ✅ RF71 — Procurement Closure | [RF71 - Procurement Closure](RF71‐ProcurementClosureTests) |
| ✅ RF72 - Relatório Final | [RF72 - Final Report](RF72-FinalReportTests) |