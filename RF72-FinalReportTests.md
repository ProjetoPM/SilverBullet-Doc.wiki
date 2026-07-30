# RF72 - FinalReport

Validates the automation of the Final Report, verifying creation, read-only permissions for Sponsor and Professor profiles, and feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create Final Report successfully
Verifies the complete flow of creating a Final Report, filling in all project completion fields. Known Bug added as the save toast displays a raw i18n key instead of the translated success message in both languages.

* **Scenario Code:** `@FinalReportScenery01`
* **Gherkin Syntax:**
```gherkin
@FinalReportScenery01 @KnownBug
Scenario Outline: Create Final Report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  And the user types "<text>" on rich editor "FinalReport.txtBriefDescriptionOfTheProjectOrPhase"
  And the user types "<text>" on rich editor "FinalReport.txtScopeObjectivesCriteriaAndEvidence"
  And the user types "<text>" on rich editor "FinalReport.txtProductValidationInformationSummary"
  And the user types "<text>" on rich editor "FinalReport.txtSummaryOfResultsAchieved"
  And the user types "<text>" on rich editor "FinalReport.txtSummaryOfRisksOrIssues"
  And the user types "<text>" on rich editor "FinalReport.txtMeetingCostTargets"
  And the user types "<text>" on rich editor "FinalReport.txtComplianceWithQualityGoals"
  And the user types "<text>" on rich editor "FinalReport.txtComplianceWithEstablishedDeadlines"
  And the user clicks on "FinalReport.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'final_report.updated'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term     | text  | save_toast                              |
    | Portuguese | relatório final | Teste | Relatório final criado com sucesso      |
    | English    | final report    | Test  | Final report created successfully       |

```
---

### 2. View as a read-only Sponsor (Save button should be disabled)
Ensures that users with Sponsor permissions have a read-only view of the Final Report, with the Save control disabled.

* **Scenario Code:** `@FinalReportScenery02`
* **Gherkin Syntax:**
```gherkin
@FinalReportScenery02 @KnownBug
Scenario: View as a read-only Sponsor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "relatório final" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testesec" with password "testesec"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "relatório final" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  Then the system verifies that the element "FinalReport.btnSave" is disabled
  And the user closes the browser
```
---

### 3. View as a read-only Professor (Save button should be disabled)
Ensures that users with Professor (Stakeholder) permissions have a read-only view of the Final Report, with the Save control disabled.

* **Scenario Code:** `@FinalReportScenery03`
* **Gherkin Syntax:**
```gherkin
@FinalReportScenery03 @KnownBug
Scenario: View as a read-only Professor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "relatório final" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "relatório final" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  Then the system verifies that the element "FinalReport.btnSave" is disabled
  And the user closes the browser
```
---

### 4. Submit Feedback on Final Report as a Professor
Validates that the Stakeholder profile can successfully submit feedback on a Final Report, with a confirmation toast displayed after sending.

* **Scenario Code:** `@FinalReportScenery04`
* **Gherkin Syntax:**
```gherkin
@FinalReportScenery04
Scenario Outline: Submit Feedback on Final Report as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "FinalReport.txtFinalReport"
  And the user clicks on "FinalReport.btnFinalReport"
  And the user clicks on "FinalReport.btnFeedback"
  And the user types timestamped text "Great final report! " on rich editor "FinalReport.txtComments"
  And the user clicks on "FinalReport.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term     | feedback_toast                  |
    | Portuguese | relatório final | Feedback atualizado com sucesso |
    | English    | final report    | Feedback updated successfully   |
```
---

## 🔗 Related Resources
* [Final Report](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC72)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
