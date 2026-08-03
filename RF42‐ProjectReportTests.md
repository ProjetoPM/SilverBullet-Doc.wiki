# RF42 - Project Report

Validates the automation of the Project Report module, verifying creation, editing, deletion, read-only permissions for Sponsors, professor feedback, validation of mandatory fields, and reset functionality.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new project report successfully
Verifies the complete flow of creating a new project report, filling all available fields including the mandatory Performance Report selection. Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery01
Scenario Outline: Create a new project report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnCreateReport"
  And the user clicks on "ProjectReport.sellPerformanceReport"
  And the user clicks on "ProjectReport.btnPerformanceReportsCreated"
  And the user types "<text>" on rich editor "ProjectReport.txtCurrentPerformanceAnalysis"
  And the user types "<text>" on rich editor "ProjectReport.txtPlannedForecast"
  And the user types "<text>" on rich editor "ProjectReport.txtForecastsConsideringCurrentPerformance"
  And the user types "<text>" on rich editor "ProjectReport.txtEarnedValueManagement"
  And the user types "<text>" on rich editor "ProjectReport.txtCurrentRiskSituation"
  And the user types "<text>" on rich editor "ProjectReport.txtCurrentSituationOfProblems"
  And the user types "<text>" on rich editor "ProjectReport.txtSummaryOfApprovedChanges"
  And the user types "<text>" on rich editor "ProjectReport.txtWorkCompletedDuringPeriod"
  And the user types "<text>" on rich editor "ProjectReport.txtWorkToBeCompletedNextPeriod"
  And the user types "<text>" on rich editor "ProjectReport.txtOtherRelevantInformation"
  And the user clicks on "ProjectReport.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | text  | save_toast                               |
    | Portuguese | relatório   | Teste | Relatório do projeto criado com sucesso! |
    | English    | report      | Test  | Project report created successfully!     |
```
---

### 2. Edit a project report successfully
Validates the editing flow of an existing report by modifying the Current Performance Analysis field and saving. Both locales are tested.

* **Scenario Code:** `@ProjectReportScenery02`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery02
Scenario Outline: Edit a project report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnEditFirstReport"
  And the user types "<text>" on rich editor "ProjectReport.txtCurrentPerformanceAnalysis"
  And the user clicks on "ProjectReport.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | text          | save_toast                                   |
    | Portuguese | relatório   | Teste Editado | Relatório do projeto atualizado com sucesso! |
    | English    | report      | Test Edited   | Project report updated successfully!         |
```
---

### 3. Delete a project report successfully
Validates the deletion flow of an existing report. Known Bug added as the delete toast displays a raw i18n key (project report.deleted) instead of the translated success message in both Portuguese and English.

* **Scenario Code:** `@ProjectReportScenery03`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery03 @KnownBug
Scenario Outline: Delete a project report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnDeleteFirstReport"
  And the user clicks on "ProjectReport.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'project report.deleted'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term | delete_toast                  |
    | Portuguese | relatório   | Relatório do projeto excluído |
    | English    | report      | Project report deleted        |
```
---

### 4. View as a read-only Sponsor
Ensures that users with Sponsor permissions cannot edit project reports. Known Bug added as the {Save} button remains active for Sponsors, violating the read-only permission specified in UC42 (item 3.4).

* **Scenario Code:** `@ProjectReportScenery04`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery04 @KnownBug
Scenario: View as a read-only Sponsor
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "relatório" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user logs out
  And the user logs in as "teststakeholder" with password "teststakeholder"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "relatório" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnEditFirstReport"
  Then the system verifies that the element "ProjectReport.btnSave" is disabled
  And the user closes the browser

  # Known Bug: btnSave is not disabled for Sponsors — manual verification required
```
---

### 5. Submit Feedback on Project Report as a Professor
Validates that the Professor profile can successfully submit feedback on a project report. The system must display the success toast after sending. Both locales are tested.

* **Scenario Code:** `@ProjectReportScenery05`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery05
Scenario Outline: Submit Feedback on Project Report as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user logs out
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnEditFirstReport"
  And the user clicks on "ProjectReport.btnFeedback"
  And the user types timestamped text "Great report! " on rich editor "ProjectReport.txtFeedback"
  And the user clicks on "ProjectReport.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | feedback_toast                  |
    | Portuguese | relatório   | Feedback atualizado com sucesso |
    | English    | report      | Feedback updated successfully   |
```
---

### 6. Attempt to save report without filling mandatory fields
Validates that the system prevents saving when mandatory fields (Performance Reports, Current Performance Analysis, Planned Forecast, Forecasts Considering Current Performance, Earned Value Management) are not filled. The system should redirect the user back to the required field without displaying a toast message. Both locales are tested.

* **Scenario Code:** `@ProjectReportScenery06`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery06
Scenario Outline: Attempt to save report without filling mandatory fields (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnCreateReport"
  And the user clicks on "ProjectReport.btnSave"
  Then the system verifies that the text "<required_msg>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | required_msg |
    | Portuguese | relatório   | Obrigatório  |
    | English    | report      | Required     |
```
---

### 7. Reset clears unsaved data
Validates that clicking the Reset button clears any unsaved data entered in the form fields, returning them to their previous state. Both locales are tested.

* **Scenario Code:** `@ProjectReportScenery06`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery07
Scenario Outline: Reset clears unsaved data (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectReport.txtReport"
  And the user clicks on "ProjectReport.btnProjectReport"
  And the user clicks on "ProjectReport.btnEditFirstReport"
  And the user types "Texto temporário" on rich editor "ProjectReport.txtCurrentPerformanceAnalysis"
  And the user clicks on "ProjectReport.btnReset"
  Then the system verifies that the text "Texto temporário" is not visible
  And the user closes the browser

  Examples:
    | locale     | search_term |
    | Portuguese | relatório   |
    | English    | report      |
```
---

### 8. View as a read-only Professor (Create, Edit and Delete should be disabled)

* **Scenario Code:** `@ProjectReportScenery06`
* **Gherkin Syntax:**
```gherkin
@ProjectReportScenery08 @KnownBug
  Scenario: View as a read-only Professor (Create, Edit and Delete should be disabled)
    Given the user switches the application language to "Portuguese"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "relatório" on "ProjectReport.txtReport"
    And the user clicks on "ProjectReport.btnProjectReport"
    And the user logs out
    And the user logs in as "testprofessor" with password "testprofessor"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "relatório" on "ProjectReport.txtReport"
    And the user clicks on "ProjectReport.btnProjectReport"
    Then the system verifies that the element "ProjectReport.btnCreateReport" is disabled
    And the system verifies that the element "ProjectReport.btnDeleteFirstReport" is disabled
    And the user clicks on "ProjectReport.btnEditFirstReport"
    Then the system verifies that the element "ProjectReport.btnSave" is disabled
    And the user closes the browser

    # Known Bug 1: btnCreateReport is not disabled for Professor per UC42 (item 3.4)
    # Known Bug 2: btnDeleteFirstReport is not disabled for Professor per UC42 (item 3.4)
    # Known Bug 3: btnSave is not disabled for Professor per UC42 (item 3.4)
```
---


## 🔗 Related Resources
* [Project Report](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC42)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)




