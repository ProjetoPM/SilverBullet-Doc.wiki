# RF53 - Cost Dashboard

Validates the automation of the Cost Dashboard (GVA Panel), covering the Earned Value Management metrics, variances, forecasts, the performance index gauges, the chronological cost chart data, the activity filters and the role-based access. The scenarios use the seeded `CostDashboardForTests` project, whose work package and activities have known costs.

## 📋 Scenarios and Gherkin Specifications

### 1. Open the Cost Dashboard with every section
Verifies that the Cost Dashboard opens on the **Dashboard** sub-tab with every area of Flow 3.1: Overview, Variances, Forecasts, the cost evolution chart and its data table, calculated with 100% of the project's activities by default.

* **Scenario Code:** `@CostDashboardScenery01`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery01
Scenario Outline: Open the Cost Dashboard with every section (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  When the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<overview>" is visible
  And the system verifies that the text "<variances>" is visible
  And the system verifies that the text "<forecasts>" is visible
  And the system verifies that the text "<chart_title>" is visible
  And the system verifies that the text "<chart_data_title>" is visible
  And the system verifies that the text "<all_activities>" is visible
  And the user closes the browser

  Examples:
    | locale     | overview    | variances | forecasts   | chart_title         | chart_data_title | all_activities               |
    | Portuguese | Visão Geral | Variações | Estimativas | Evolução dos Custos | Dados do Gráfico | Exibindo todas as atividades |
    | English    | Overview    | Variances | Forecasts   | Cost Evolution      | Chart Data       | Showing all activities       |
```
---

### 2. Calculate the overview metrics of the selected activities
Validates the overview metrics against the seeded `CostDashboardForTests` project: CE, CRP (BR02 fallback to the estimated cost when the re-planned cost is 0), CR, VA, ONT (estimated cost + contingency reserve), % Concluded, % Weighted Concluded and % Budget Spent.

* **Scenario Code:** `@CostDashboardScenery02`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery02
Scenario Outline: Calculate the overview metrics of the selected activities (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  When the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<estimated_cost>" is visible
  And the system verifies that the text "<replanned_cost>" is visible
  And the system verifies that the text "<actual_cost>" is visible
  And the system verifies that the text "<earned_value>" is visible
  And the system verifies that the text "<budget>" is visible
  And the system verifies that the text "<percent_complete>" is visible
  And the system verifies that the text "<weighted_complete>" is visible
  And the system verifies that the text "<budget_spent>" is visible
  And the user closes the browser

  Examples:
    | locale     | estimated_cost | replanned_cost | actual_cost | earned_value | budget   | percent_complete | weighted_complete | budget_spent |
    | Portuguese | 4.000,00       | 4.300,00       | 2.000,00    | 1.600,00     | 4.400,00 | 33,3%            | 20%               | 45,5%        |
    | English    | 4,000.00       | 4,300.00       | 2,000.00    | 1,600.00     | 4,400.00 | 33.3%            | 20%               | 45.5%        |
```
---

### 3. Calculate the variances and forecasts
Validates the Variances and Forecasts sections (VPR = VA − CE, ENT = ONT − VC, EPT = ENT − CR) for the seeded project.

* **Scenario Code:** `@CostDashboardScenery03`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery03
Scenario Outline: Calculate the variances and forecasts (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  When the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<schedule_variance>" is visible
  And the system verifies that the text "<estimate_at_completion>" is visible
  And the system verifies that the text "<estimate_to_complete>" is visible
  And the user closes the browser

  Examples:
    | locale     | schedule_variance | estimate_at_completion | estimate_to_complete |
    | Portuguese | 2.400,00          | 4.800,00               | 2.800,00             |
    | English    | 2,400.00          | 4,800.00               | 2,800.00             |
```
---

### 4. Rate the performance indices on the five gauge levels
Validates BR05: each performance index (SPI, CPI, TCPI) is displayed with its value and the matching rating level on its own gauge. The TCPI scale is inverted, since values above 1 mean the remaining work must be done more efficiently: Excellent < 0.8, Good from 0.8 to 1.0, Regular ≤ 1.1, Poor ≤ 1.2 and Bad above 1.2, so the seeded 1.17 is Poor.

* **Scenario Code:** `@CostDashboardScenery04`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery04
Scenario Outline: Rate the performance indices on the five gauge levels (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  When the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<spi_value>" is visible
  And the system verifies if the user matches "<spi_level>" on "CostDashboardPage.lblSpiLevel"
  And the system verifies that the text "<cpi_value>" is visible
  And the system verifies if the user matches "<cpi_level>" on "CostDashboardPage.lblCpiLevel"
  And the system verifies that the text "<tcpi_value>" is visible
  And the system verifies if the user matches "<tcpi_level>" on "CostDashboardPage.lblTcpiLevel"
  And the user closes the browser

  Examples:
    | locale     | spi_value | spi_level | cpi_value | cpi_level | tcpi_value | tcpi_level |
    | Portuguese | 0,40      | Péssimo   | 0,80      | Ruim      | 1,17       | Ruim       |
    | English    | 0.40      | Bad       | 0.80      | Poor      | 1.17       | Poor       |
```
---

### 5. Sort the chart data chronologically with cumulative values
Validates BR03 and BR04: the chart data table starts with the activity that has the earliest Realized End Date, appends the activities without it at the end (by name), and accumulates the costs row by row.

* **Scenario Code:** `@CostDashboardScenery05`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery05
Scenario: Sort the chart data chronologically with cumulative values
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  When the user navigates to the Cost Dashboard phase
  Then the system verifies if the user matches "Levantamento de Custos" on "CostDashboardPage.lblChartDataFirstRow"
  And the system verifies if the user matches "Relatório Final" on "CostDashboardPage.lblChartDataLastRow"
  And the system verifies if the user matches "4.000,00" on "CostDashboardPage.lblChartDataLastRow"
  And the user closes the browser
```
---

### 6. Recalculate the dashboard with the activities selected in the filters
Verifies Flow 3.2: selecting a Work Package in the **Filters** sub-tab recalculates the dashboard with strictly its activities.

* **Scenario Code:** `@CostDashboardScenery06`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery06
Scenario Outline: Recalculate the dashboard with the activities selected in the filters (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user navigates to the Cost Dashboard phase
  When the user clicks on "CostDashboardPage.btnFiltersSubTab"
  And the user clicks on "CostDashboardPage.chkActivityByName" replacing with "Planejamento GVA"
  And the user clicks on "CostDashboardPage.btnPanelSubTab"
  Then the system verifies that the text "<selection>" is visible
  And the system verifies that the text "50%" is visible
  And the user closes the browser

  Examples:
    | locale     | selection                          |
    | Portuguese | Exibindo 2 atividades selecionadas |
    | English    | Showing 2 selected activities      |
```
---

### 7. Reset the filters to all activities after reloading the page
Validates BR01: filter selections are ephemeral, so reloading the page restores the dashboard to all project activities.

* **Scenario Code:** `@CostDashboardScenery07`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery07
Scenario Outline: Reset the filters to all activities after reloading the page (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user navigates to the Cost Dashboard phase
  And the user clicks on "CostDashboardPage.btnFiltersSubTab"
  And the user clicks on "CostDashboardPage.chkActivityByName" replacing with "Planejamento GVA"
  When the user goes back to the home page
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<all_activities>" is visible
  And the user closes the browser

  Examples:
    | locale     | all_activities               |
    | Portuguese | Exibindo todas as atividades |
    | English    | Showing all activities       |
```
---

### 8. Show the division by zero messages for a project without activities
Ensures that a project without activities shows the division-by-zero messages defined in the indicators dictionary instead of invalid values.

* **Scenario Code:** `@CostDashboardScenery08`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery08
Scenario Outline: Show the division by zero messages for a project without activities (<locale>)
  Given the user switches the application language to "<locale>"
  And the user creates a timestamped project "CostDashboardEmpty"
  And the user opens the last created project
  When the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<percent_complete>" is visible
  And the system verifies that the text "<spi>" is visible
  And the system verifies that the text "<cpi>" is visible
  And the user deletes the last created project
  And the user closes the browser

  Examples:
    | locale     | percent_complete     | spi                              | cpi                                |
    | Portuguese | Cadastre atividades! | Estime os custos das atividades! | Nenhum custo real registrado ainda! |
    | English    | Register activities! | Estimate activity costs!         | No actual cost incurred yet!       |
```
---

### 9. Block the Cost Dashboard for a Developer
Validates the permissions matrix: a Developer has no access to the Cost Dashboard, so it is not listed in the project menu.

* **Scenario Code:** `@CostDashboardScenery09`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery09
Scenario: Block the Cost Dashboard for a Developer
  When the user logs out
  And the user puts credentials for user "testdeveloper" with password "testdeveloper"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Testdeveloper" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user puts "GVA" on "NavPage.inputPhaseSearch"
  Then the system verifies that the text "Painel GVA" is not visible
  And the system verifies that the text "EVM Dashboard" is not visible
  And the user closes the browser
```
---

### 10. Block the Cost Dashboard for a Stakeholder
Validates the permissions matrix: a Stakeholder has no access to the Cost Dashboard, so it is not listed in the project menu.

* **Scenario Code:** `@CostDashboardScenery10`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery10
Scenario: Block the Cost Dashboard for a Stakeholder
  When the user logs out
  And the user puts credentials for user "teststakeholder" with password "teststakeholder"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user puts "GVA" on "NavPage.inputPhaseSearch"
  Then the system verifies that the text "Painel GVA" is not visible
  And the system verifies that the text "EVM Dashboard" is not visible
  And the user closes the browser
```
---

### 11. View the Cost Dashboard as a Professor
Verifies that a Professor can open the dashboard and inspect its metrics in read-only mode (Flow 3.3).

* **Scenario Code:** `@CostDashboardScenery11`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery11
Scenario Outline: View the Cost Dashboard as a Professor (<locale>)
  When the user logs out
  And the user puts credentials for user "testprofessor" with password "testprofessor"
  And the user clicks on "LoginPage.btnLogin"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user navigates to the Cost Dashboard phase
  Then the system verifies that the text "<overview>" is visible
  And the system verifies that the text "<cpi_value>" is visible
  And the user closes the browser

  Examples:
    | locale     | overview    | cpi_value |
    | Portuguese | Visão Geral | 0,80      |
    | English    | Overview    | 0.80      |
```
---

### 12. Submit Feedback on the Cost Dashboard as a Professor
Verifies that a Professor can evaluate the project's financial management through the Feedback action below the overview column (Flow 3.3, UC70); the other roles can only read the feedback.

* **Scenario Code:** `@CostDashboardScenery12`
* **Gherkin Syntax:**
```gherkin
@CostDashboardScenery12
Scenario Outline: Submit Feedback on the Cost Dashboard as a Professor (<locale>)
  When the user logs out
  And the user puts credentials for user "testprofessor" with password "testprofessor"
  And the user clicks on "LoginPage.btnLogin"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "CostDashboardForTests"
  And the user navigates to the Cost Dashboard phase
  And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
  And the user types timestamped text "Consistent cost monitoring! " on rich editor "FeedbackComponent.txtComments"
  And the user clicks on "FeedbackComponent.btnStar4"
  And the user clicks on "FeedbackComponent.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | feedback_toast                  |
    | Portuguese | Feedback atualizado com sucesso |
    | English    | Feedback updated successfully   |
```
---

## 🔗 Related Resources
* [UC53 - Cost Dashboard](UC53)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
