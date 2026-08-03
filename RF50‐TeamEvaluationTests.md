# RF50 - Team Evaluation

Validates the automation of Team Evaluation (UC50), verifying creation, read-only access for Sponsors, and read-only access for Stakeholders.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Assessment successfully
Verifies creating a new team evaluation assessment. Both Portuguese and English locales are tested.

* **Scenario Code:** `@TeamEvaluationScenery01`
* **Gherkin Syntax:**
```gherkin
  @TeamEvaluationScenery01
  Scenario Outline: Create a new Assessment successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEdit"
    And the user clicks on "MaintainStakeholderEngagement.btnAssessment"
    And the user clicks on "MaintainStakeholderEngagement.btnNewAssessment"
    And the user puts "<name>" on "MaintainStakeholderEngagement.txtName"
    And the user clicks on "MaintainStakeholderEngagement.btnCalendar"
    And the user clicks on "MaintainStakeholderEngagement.btnDay"
    And the user puts "<managers>" on "MaintainStakeholderEngagement.txtNumberOfManagers"
    And the user puts "<members>" on "MaintainStakeholderEngagement.txtNumberOfTeamMembers"
    And the user clicks on "MaintainStakeholderEngagement.btnWhoWillBeEvaluated"
    And the user clicks on "MaintainStakeholderEngagement.btnSaveAssessment"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | name  | managers | members | save_toast |
      | Portuguese | engajamento | Teste | 1        | 1       |            |
      | English    | engagement  | Test  | 1        | 1       |            |
```

---

### 2. View as a read-only Sponsor (Save button should be disabled)
Verifies that a user logged in as Sponsor (teststakeholder) sees disabled save buttons.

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
    And the user logs in as "teststakeholder" with password "teststakeholder"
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

### 3. View as a read-only Professor (Save button should be disabled)
Verifies that a user logged in as Professor (testprofessor) sees disabled save buttons.

* **Scenario Code:** `@TeamEvaluationScenery03`
* **Gherkin Syntax:**
```gherkin
  @TeamEvaluationScenery03
  Scenario: View as a read-only Professor (Save button should be disabled)
    Given the user switches the application language to "Portuguese"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "engajamento" on "TeamEvaluation.txtTeamEvaluation"
    And the user clicks on "TeamEvaluation.btnEngagement"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "testprofessor" with password "testprofessor"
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

## 🔗 Related Resources
* [UC50 - Team Evaluation](UC50)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
