# RF50 - TeamEvaluation

Validates the automation of the Avaliação Colaborativa de Desempenho (Collaborative Performance Evaluation), verifying assessment creation, read-only permissions for Sponsor and Stakeholder profiles, and engagement editing functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Assessment successfully
Verifies the complete flow of creating a new assessment cycle, filling in the name, calendar date, and number of team members.

* **Scenario Code:** `@TeamEvaluationScenery01`
* **Gherkin Syntax:**
```gherkin
@TeamEvaluationScenery01
Scenario Outline: Create a new Assessment successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "TeamEvaluation.txtTeamEvaluation"
  And the user clicks on "TeamEvaluation.btnEngagement"
  And the user clicks on "TeamEvaluation.btnEdit"
  And the user clicks on "TeamEvaluation.btnAssessment"
  And the user clicks on "TeamEvaluation.btnNewAssessment"
  And the user clicks on "TeamEvaluation.btnCalendar"
  And the user clicks on "TeamEvaluation.btnDay"
  And the user puts "<name>" on "TeamEvaluation.txtName"
  And the user puts "<members>" on "TeamEvaluation.txtNumberOfTeamMembers"
  And the user clicks on "TeamEvaluation.btnSaveAssessment"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term  | name  | managers | members | save_toast |
    | Portuguese | engajamento | Teste | 1        | 1       |  Avaliação da parte interessada com sucesso          |
    | English    | engagement  | Test  | 1        | 1       |  Stakeholder assessment successfully created          |
```
---

### 2. View as a read-only Sponsor (Save button should be disabled)
Ensures that users with Sponsor permissions have a read-only view when attempting to create a new assessment, with the Save control disabled.

* **Scenario Code:** `@TeamEvaluationScenery02`
* **Gherkin Syntax:**
```gherkin
@TeamEvaluationScenery02
Scenario: View as a read-only Sponsor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "engajamento" on "TeamEvaluation.txtTeamEvaluation"
  And the user clicks on "TeamEvaluation.btnEngagement"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testesec" with password "testesec"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "engajamento" on "TeamEvaluation.txtTeamEvaluation"
  And the user clicks on "TeamEvaluation.btnEngagement"
  And the user clicks on "TeamEvaluation.btnEdit"
  And the user clicks on "TeamEvaluation.btnAssessment"
  And the user clicks on "TeamEvaluation.btnNewAssessment"
  Then the system verifies that the element "TeamEvaluation.btnSaveAssessment" is disabled
  And the user closes the browser
```
---

### 3. View as a read-only Stakeholder (Save button should be disabled)
Ensures that users with Stakeholder permissions have a read-only view when attempting to create a new assessment, with the Save control disabled.

* **Scenario Code:** `@TeamEvaluationScenery03`
* **Gherkin Syntax:**
```gherkin
@TeamEvaluationScenery03
Scenario: View as a read-only Stakeholder (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "engajamento" on "TeamEvaluation.txtTeamEvaluation"
  And the user clicks on "TeamEvaluation.btnEngagement"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "engajamento" on "TeamEvaluation.txtTeamEvaluation"
  And the user clicks on "TeamEvaluation.btnEngagement"
  And the user clicks on "TeamEvaluation.btnEdit"
  And the user clicks on "TeamEvaluation.btnAssessment"
  And the user clicks on "TeamEvaluation.btnNewAssessment"
  Then the system verifies that the element "TeamEvaluation.btnSaveAssessment" is disabled
  And the user closes the browser
```
---

### 4. Edit a new Assessment successfully
Validates the editing flow of an assessment's engagement levels (current and desired) and saving the changes.

* **Scenario Code:** `@TeamEvaluationScenery04`
* **Gherkin Syntax:**
```gherkin
@TeamEvaluationScenery04
Scenario Outline: Edit a new Assessment successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "TeamEvaluation.txtTeamEvaluation"
  And the user clicks on "TeamEvaluation.btnEngagement"
  And the user clicks on "TeamEvaluation.btnEdit"
  And the user clicks on "TeamEvaluation.btnCurrentEngagement"
  And the user clicks on "TeamEvaluation.btnGetCurrentEngagement"
  And the user clicks on "TeamEvaluation.btnDesiredEngagement"
  And the user clicks on "TeamEvaluation.btnGetDesiredEngagement"
  And the user clicks on "TeamEvaluation.btnSaveChanges"
  And the user puts "teste" on "TeamEvaluation.txtManagement"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term  | save_toast |
    | Portuguese | Engajamento  |  Engajamento da parte interessada atualizado com sucesso          |
    | English    | engagement   |  Stakeholder engagement successfully updated          |
```
---

## 🔗 Related Resources
* [Team Evaluation](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC50)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
