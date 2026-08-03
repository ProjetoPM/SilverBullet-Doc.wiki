# RF30 - Resource Management Plan
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Resource Management Plan.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Manage Resource Management Plan successfully
Verifies the complete cycle of saving the Resource Management Plan data in an isolated timestamped project. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@ResourceManagementPlanScenery01`
* **Gherkin Syntax:**
```gherkin
  @ResourceManagementPlanScenery01 @KnownBug
  Scenario Outline: Manage Resource Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ResourcePlanTest"
    And the user opens the last created project
    When the user navigates to the Resource Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Project Manager responsibilities." on rich editor "ResourceManagementPlanPage.txtRolesResponsibilities"
    And the user types "Project Org Chart structure." on rich editor "ResourceManagementPlanPage.txtProjectOrganizationCharts"
    And the user types "Resource identification details." on rich editor "ResourceManagementPlanPage.txtResourceIdentification"
    And the user types "Team development strategies." on rich editor "ResourceManagementPlanPage.txtTeamDevelopment"
    And the user types "Resource management plan details." on rich editor "ResourceManagementPlanPage.txtProjectTeamResourceManagement"
    And the user types "Resource acquisition steps." on rich editor "ResourceManagementPlanPage.txtAcquisitionOfResources"
    And the user types "Training requirements." on rich editor "ResourceManagementPlanPage.txtTraining"
    And the user types "Resource control policies." on rich editor "ResourceManagementPlanPage.txtResourceControl"
    And the user types "Recognition and rewards." on rich editor "ResourceManagementPlanPage.txtRecognitionPlan"
    And the user clicks on "ResourceManagementPlanPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    # Known Bug: Toasts might be standard generic ones instead of custom messages
    Examples:
      | locale     | save_toast                                             |
      | Portuguese | Plano de gerenciamento de recursos criado com sucesso  |
      | English    | Resource management plan successfully created          |
```

---

### 2. Edit Resource Management Plan successfully
Tests the capability to modify the Resource Management Plan data using the persistent test project. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@ResourceManagementPlanScenery02`
* **Gherkin Syntax:**
```gherkin
  @ResourceManagementPlanScenery02 @KnownBug
  Scenario Outline: Edit Resource Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Resource Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Updated roles." on rich editor "ResourceManagementPlanPage.txtRolesResponsibilities"
    And the user clicks on "ResourceManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    # Known Bug: Toasts might be standard generic ones instead of custom messages
    Examples:
      | locale     | update_toast                                               |
      | Portuguese | Plano de gerenciamento de recursos atualizado com sucesso  |
      | English    | Resource management plan successfully updated              |
```

---

### 3. Reset Resource Management Plan form
Ensures that the reset functionality instantly clears the form fields without a confirmation modal, verifying that the typed content disappears globally from the screen.

* **Scenario Code:** `@ResourceManagementPlanScenery03`
* **Gherkin Syntax:**
```gherkin
  @ResourceManagementPlanScenery03
  Scenario: Reset Resource Management Plan form
    When the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Resource Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Temporary text." on rich editor "ResourceManagementPlanPage.txtTeamDevelopment"
    And the user clicks on "ResourceManagementPlanPage.btnReset"
    Then the system verifies that the text "Temporary text." is not visible
    And the user closes the browser
```

---

### 4. View Resource Management Plan as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view, validating that rich editors become immutable and the save button is disabled.

* **Scenario Code:** `@ResourceManagementPlanScenery04`
* **Gherkin Syntax:**
```gherkin
  @ResourceManagementPlanScenery04
  Scenario: View Resource Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Resource Management Plan phase
    Then the system verifies that the rich editor "ResourceManagementPlanPage.txtRolesResponsibilities" is read-only
    And the system verifies that the element "ResourceManagementPlanPage.btnSave" is disabled
    And the user closes the browser
```

---

### 5. Submit Feedback as a Professor successfully
Validates that a user with the Professor profile can successfully give a star rating and leave feedback within the module.

* **Scenario Code:** `@ResourceManagementPlanScenery05`
* **Gherkin Syntax:**
```gherkin
  @ResourceManagementPlanScenery05
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    # Note: Using Testprofessor as the Professor account
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Resource Management Plan phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Clear resource definitions! " on rich editor "FeedbackComponent.txtComments"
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
* [UC30 - Resource Management Plan](UC30)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
