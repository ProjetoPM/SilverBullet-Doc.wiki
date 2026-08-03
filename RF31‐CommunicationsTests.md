# RF31 - Communications Planning
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Communications Planning schedule.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Manage Communication successfully
Verifies the complete cycle of adding a new communication event with its mandatory properties, tagging stakeholders into the responsibility matrix directly, saving, and subsequently deleting the communication. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@CommunicationsPlanningScenery01`
* **Gherkin Syntax:**
```gherkin
  @CommunicationsPlanningScenery01 @KnownBug
  Scenario Outline: Manage Communication successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "CommPlanTest"
    And the user opens the last created project
    When the user navigates to the Communications phase
    And the user clicks on "CommunicationsPlanningPage.btnNewCommunication"
    And the user puts "Weekly Report" on "CommunicationsPlanningPage.txtName"
    And the user selects tag option "Report" on field "CommunicationsPlanningPage.txtType"
    And the user selects tag option "English" on field "CommunicationsPlanningPage.txtLanguage"
    And the user selects the first option on tag field "CommunicationsPlanningPage.btnMethod"
    And the user selects tag option "E-mail" on field "CommunicationsPlanningPage.txtChannel"
    And the user selects tag option "Document" on field "CommunicationsPlanningPage.txtFormat"
    And the user selects tag option "Weekly" on field "CommunicationsPlanningPage.txtPeriodicity"
    And the user selects tag option "Digital" on field "CommunicationsPlanningPage.txtStorageFormat"
    And the user types "Project status." on rich editor "CommunicationsPlanningPage.txtContent"
    And the user types "Keep team updated." on rich editor "CommunicationsPlanningPage.txtReason"
    And the user puts "G-Drive" on "CommunicationsPlanningPage.txtStorageLocation"
    And the user selects tag option "Teste" on field "CommunicationsPlanningPage.txtGenerate"
    And the user selects tag option "Teste" on field "CommunicationsPlanningPage.txtRelease"
    And the user selects tag option "Teste" on field "CommunicationsPlanningPage.txtToReceive"
    And the user selects tag option "Teste" on field "CommunicationsPlanningPage.txtReview"
    And the user selects tag option "Teste" on field "CommunicationsPlanningPage.txtDistribute"
    And the user selects tag option "Teste" on field "CommunicationsPlanningPage.txtStore"
    And the user clicks on "CommunicationsPlanningPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    When the user clicks on "CommunicationsPlanningPage.btnDeleteFirst"
    And the user clicks on "CommunicationsPlanningPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    # Known Bug: Toasts might be standard generic ones instead of custom messages
    Examples:
      | locale     | save_toast                                    | delete_toast           |
      | Portuguese | Comunicação criada com sucesso                | Comunicação deletada   |
      | English    | Communication successfully created            | Communication deleted  |
```

---

### 2. Edit Communication successfully
Tests the capability to modify an existing communication event using the first available record in the persistent test project.

* **Scenario Code:** `@CommunicationsPlanningScenery02`
* **Gherkin Syntax:**
```gherkin
  @CommunicationsPlanningScenery02 @KnownBug
  Scenario Outline: Edit Communication successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Communications phase
    And the user clicks on "CommunicationsPlanningPage.btnEditFirst"
    And the user puts "Updated Name" on "CommunicationsPlanningPage.txtName"
    And the user clicks on "CommunicationsPlanningPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    # Known Bug: Toasts might be standard generic ones instead of custom messages
    Examples:
      | locale     | update_toast                                      |
      | Portuguese | Comunicação atualizada com sucesso                |
      | English    | Communication successfully updated                |
```

---

### 3. View Communications Planning as a read-only stakeholder
Ensures that a user with stakeholder permissions can open a communication record but has the save button disabled, enforcing read-only access.

* **Scenario Code:** `@CommunicationsPlanningScenery03`
* **Gherkin Syntax:**
```gherkin
  @CommunicationsPlanningScenery03
  Scenario: View Communications Planning as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Communications phase
    And the user clicks on "CommunicationsPlanningPage.btnEditFirst"
    Then the system verifies that the element "CommunicationsPlanningPage.btnSave" is disabled
    And the user closes the browser
```

---

### 4. Submit Feedback as a Professor successfully
Validates that a user with the Professor profile can successfully give a star rating and leave feedback within the module.

* **Scenario Code:** `@CommunicationsPlanningScenery04`
* **Gherkin Syntax:**
```gherkin
  @CommunicationsPlanningScenery04
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    # Note: Using Testprofessor as the Professor account
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Communications phase
    And the user clicks on "CommunicationsPlanningPage.btnEditFirst"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Good communication channels! " on rich editor "FeedbackComponent.txtComments"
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
* [UC31 - Communications Planning](UC31)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)

