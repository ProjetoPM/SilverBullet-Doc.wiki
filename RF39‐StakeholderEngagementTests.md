# RF39 - Stakeholder Engagement

Validates the automation of Stakeholder Engagement management (UC39), verifying creation, editing, read-only access for Sponsors, and Professor feedback.

## 📋 Scenarios and Gherkin Specifications

### 1. Edit Stakeholder Engagement successfully
Verifies editing stakeholder engagement information. Both Portuguese and English locales are tested.

* **Scenario Code:** `@StakeholderEngagementScenery01`
* **Gherkin Syntax:**
```gherkin
  @MaintainStakeholderEngagementScenery01
  Scenario Outline: Edit Stakeholder Engagement successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEdit"
    And the user clicks on "MaintainStakeholderEngagement.btnDesiredEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngaged"
    And the user clicks on "MaintainStakeholderEngagement.btnCurrentEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnNatural"
    And the user types "<text>" on rich editor "MaintainStakeholderEngagement.txtEngagementStrategy"
    And the user types "<text>" on rich editor "MaintainStakeholderEngagement.txtImpactOfChangesAndScopeForIP"
    And the user types "<text>" on rich editor "MaintainStakeholderEngagement.txtObservations"
    And the user clicks on "MaintainStakeholderEngagement.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | text  | save_toast                                    |
      | Portuguese | engajamento | Teste | Engajamento de stakeholder editado com sucesso |
      | English    | engagement  | Test  | Stakeholder engagement successfully edited    |
```

---

### 2. Create a new Assessment successfully
Verifies creating a new stakeholder engagement assessment. Both Portuguese and English locales are tested.

* **Scenario Code:** `@StakeholderEngagementScenery02`
* **Gherkin Syntax:**
```gherkin
  @MaintainStakeholderEngagementScenery02
  Scenario Outline: Create a new Assessment successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEdit"
    And the user clicks on "MaintainStakeholderEngagement.btnAssessment"
    And the user clicks on "MaintainStakeholderEngagement.btnNewAssessment"
    And the user puts "<name>" on "MaintainStakeholderEngagement.txtName"
    And the user puts "<managers>" on "MaintainStakeholderEngagement.txtNumberOfManagers"
    And the user puts "<members>" on "MaintainStakeholderEngagement.txtNumberOfTeamMembers"
    And the user clicks on "MaintainStakeholderEngagement.btnSaveAssessment"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | name  | managers | members | save_toast                                        |
      | Portuguese | engajamento | Teste | 1        | 1       | Avaliação da parte interessada criada com sucesso |
      | English    | engagement  | Test  | 1        | 1       | Stakeholder assessment successfully created       |
```

---

### 3. View as a read-only Sponsor (Save button should be disabled)
Verifies that a user logged in as Sponsor (teststakeholder) sees disabled save buttons and read-only views.

* **Scenario Code:** `@StakeholderEngagementScenery03`
* **Gherkin Syntax:**
```gherkin
  @MaintainStakeholderEngagementScenery03
  Scenario: View as a read-only Sponsor (Save button should be disabled)
    Given the user switches the application language to "Portuguese"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "engajamento" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "teststakeholder" with password "teststakeholder"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "engajamento" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEdit"
    Then the system verifies that the element "MaintainStakeholderEngagement.btnSave" is disabled
    And the user closes the browser
```

---

### 4. Submit Feedback as a Professor
Verifies submitting feedback on stakeholder engagement as a Professor (testprofessor). Both Portuguese and English locales are tested.

* **Scenario Code:** `@StakeholderEngagementScenery04`
* **Gherkin Syntax:**
```gherkin
  @MaintainStakeholderEngagementScenery04
  Scenario Outline: Submit Feedback as a Professor (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user logs out
    And the user waits for 2 seconds
    And the user logs in as "testprofessor" with password "testprofessor"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
    And the user clicks on "MaintainStakeholderEngagement.btnFeedBack"
    And the user types timestamped text "Great engagement! " on rich editor "MaintainStakeholderEngagement.txtComments"
    And the user clicks on "MaintainStakeholderEngagement.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | feedback_toast                  |
      | Portuguese | engajamento | Feedback atualizado com sucesso |
      | English    | engagement  | Feedback updated successfully   |
```

---

## 🔗 Related Resources
* [UC39 - Stakeholder Engagement](UC39)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
