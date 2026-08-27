# RF26 - Gantt Chart

Validates the automation of the Gantt Chart module, verifying access via the Activities card, resizing the split between the data grid and the chart, timeline zoom adjustment, centering the chart on today's date, locating a specific activity, toggling timeline headers, updating the activity progress checklist, current date and milestone markers, timeline header i18n formatting, inline data editing (future implementation), estimated vs realized comparison (future implementation), and role-based (Project Manager, Developer, Professor, Sponsor, Other Stakeholders) view/edit permissions.

## 📋 Scenarios and Gherkin Specifications

### 1. Access the Gantt chart via the Activities card
* **Scenario Code:** `@GanttChartScenery01`
* **Gherkin Syntax:**
```gherkin
Feature: Gantt Chart
  As a logged-in Project Manager inside a project
  I want to visualize the project schedule as a Gantt chart
  So that I can track WBS/EAP progress over time and compare estimated vs realized execution.

  Background:
    Given that browser is open
    And the user puts his credentials
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teste" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"

  @GanttChartScenery01
  Scenario: Access the Gantt chart via the Activities card
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    Then the system verifies that the element "GanttChart.slSlider" is visible
    And the user closes the browser
```
---

### 2. Resize the split between data grid and chart via the divider
* **Scenario Code:** `@GanttChartScenery02`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery02
  Scenario: Resize the split between data grid and chart via the divider
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user sets slider "GanttChart.slSlider" to 70%
    Then the system verifies that the element "GanttChart.slSlider" is visible
    And the user closes the browser
```
---

### 3. Adjust the timeline zoom level
* **Scenario Code:** `@GanttChartScenery03`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery03
  Scenario: Adjust the timeline zoom level
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.btnConfig"
    And the user sets slider "GanttChart.slnSlider2" to 110%
    Then the system verifies that the element "GanttChart.slnSlider2" is visible
    And the user closes the browser
```
---

### 4. Center the chart on today's date
* **Scenario Code:** `@GanttChartScenery04`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery04
  Scenario: Center the chart on today's date
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.btnFlag"
    Then the system verifies that the element "GanttChart.btnFlag" is visible
    And the user closes the browser
```
---

### 5. Locate a specific activity on the chart
* **Scenario Code:** `@GanttChartScenery05`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery05
  Scenario: Locate a specific activity on the chart
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.btnTarget"
    And the user closes the browser
```
---

### 6. Toggle timeline headers between numeric days and weekday initials
* **Scenario Code:** `@GanttChartScenery06`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery06
  Scenario: Toggle timeline headers between numeric days and weekday initials
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.btnSelect"
    Then the system verifies that the element "GanttChart.btnSelect" is visible
    And the user closes the browser
```
---

### 7. Update Activity Progress checklist from the data grid
* **Scenario Code:** `@GanttChartScenery07`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery07
  Scenario Outline: Update Activity Progress checklist from the data grid (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.btnCheckbox"
    And the user clicks on "GanttChart.btnSelect2"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | save_toast                        |
      | Portuguese | Atividade atualizada com sucesso  |
      | English    | Activity updated successfully     |
```
---

### 8. Professor can access and view the Gantt chart
* **Scenario Code:** `@GanttChartScenery08`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery08
  Scenario: Professor can access and view the Gantt chart
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "testestakeholder" with password "testestakeholder"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    Then the system verifies that the element "GanttChart.slSlider" is visible
    And the user closes the browser
```
---

### 9. Sponsor can view the Gantt chart read-only
* **Scenario Code:** `@GanttChartScenery09` `@KnownBug`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery09 @KnownBug
  Scenario: Sponsor can view the Gantt chart read-only
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "testesec" with password "testesec"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    Then the system verifies that the element "GanttChart.slSlider" is visible
    And the user clicks on "GanttChart.btnCheckbox"
    Then the system verifies that the element "GanttChart.btnSelect2" is disabled
    And the user closes the browser

    # Sponsor has read-only access to the gantt (view only, cannot toggle checklist)
```
---

### 10. Developer can toggle existing checklist items but has restricted access otherwise
* **Scenario Code:** `@GanttChartScenery10` `@KnownBug`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery10 @KnownBug
  Scenario: Developer can toggle existing checklist items but has restricted access otherwise
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.btnCheckbox"
    And the user clicks on "GanttChart.btnSelect2"
    Then the system verifies that the element "GanttChart.btnSelect2" is visible
    And the user closes the browser

    # Developer can mark/unmark existing checklist items but cannot edit dates or activity names directly on the chart
```
---

### 11. Chart displays the current date marker
* **Scenario Code:** `@GanttChartScenery11`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery11
  Scenario: Chart displays the current date marker
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    Then the system verifies that the element "GanttChart.lnCurrentDate" is visible
    And the user closes the browser
```
---

### 12. Chart displays deliverable/milestone markers with tooltip
* **Scenario Code:** `@GanttChartScenery12`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery12
  Scenario: Chart displays deliverable/milestone markers with tooltip
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user hovers over the element "GanttChart.lnMilestone"
    Then the system verifies that the element "GanttChart.tltMilestoneName" is visible
    And the user closes the browser
```
---

### 13. Timeline header formatting reflects month/year, day count and locale
* **Scenario Code:** `@GanttChartScenery13`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery13
  Scenario Outline: Timeline header formatting reflects month/year, day count and locale (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    Then the system verifies that the text "<month_header>" is visible
    And the user closes the browser

    Examples:
      | locale     | month_header    |
      | Portuguese | Ago 2026 (31d)  |
      | English    | Aug 2026 (31d)  |
```
---

### 14. Inline edit of an activity field updates the corresponding Gantt bar
* **Scenario Code:** `@GanttChartScenery14` `@FutureImplementation`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery14 @FutureImplementation
  Scenario: Inline edit of an activity field updates the corresponding Gantt bar
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.txtInlineActivityName"
    And the user puts "Atividade Editada" on "GanttChart.txtInlineActivityName"
    And the user presses "Enter"
    Then the system verifies that the text "Atividade Editada" is visible
    And the user closes the browser

    # Feature not yet implemented (inline data editing, per UC26 item 3.5)
```
---

### 15. Show realized dates compares estimated vs actual execution
* **Scenario Code:** `@GanttChartScenery15` `@FutureImplementation`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery15 @FutureImplementation
  Scenario: Show realized dates compares estimated vs actual execution
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user clicks on "GanttChart.chkShowRealizedDates"
    Then the system verifies that the element "GanttChart.barRealized" is visible
    And the user closes the browser

    # Feature not yet implemented (planned vs realized comparison, per UC26 item 3.6)
```
---

### 16. Other Stakeholders have no access to the Gantt chart
* **Scenario Code:** `@GanttChartScenery16` `@KnownBug`
* **Gherkin Syntax:**
```gherkin
  @GanttChartScenery16 @KnownBug
  Scenario: Other Stakeholders have no access to the Gantt chart
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    And the user clicks on "GanttChart.btnGantt"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "testeoutrointeressado" with password "testeoutrointeressado"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Atividade" on "Activities.txtCardActivities"
    And the user clicks on "Activities.btnCardActivities"
    Then the system verifies that the element "GanttChart.btnGantt" is not visible
    And the user closes the browser

    # Other Stakeholders have no access permission to the gantt
```
---

## 🔗 Related Resources
* [Gantt Chart](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC26)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
