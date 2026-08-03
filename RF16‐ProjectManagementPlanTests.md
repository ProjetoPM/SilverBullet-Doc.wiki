# RF16 - Project Management Plan Tests

This page documents the automated test scenarios implemented for **RF16 — Project Management Plan**.

These tests validate a single document form within the Planning phase.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create Project Management Plan
Validates the creation of a Project Management Plan by filling all rich text fields. Uses self-cleaning deletion.

* **Scenario Code:** `@PMPlanScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create Project Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "PMPlanTest"
    And the user opens the last created project
    When the user navigates to the Project Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Iterative life cycle." on rich editor "ProjectManagementPlanPage.txtProjectLifeCycle"
    And the user types "Agile development life cycle." on rich editor "ProjectManagementPlanPage.txtDevelopmentLifeCycle"
    And the user types "Scrum management approaches." on rich editor "ProjectManagementPlanPage.txtManagementApproaches"
    And the user types "Centralized knowledge base." on rich editor "ProjectManagementPlanPage.txtKnowledgeManagement"
    And the user types "Change requests require CCB approval." on rich editor "ProjectManagementPlanPage.txtChangeManagementPlan"
    And the user types "Weekly governance meetings." on rich editor "ProjectManagementPlanPage.txtGovernance"
    And the user types "KPIs tracking performance." on rich editor "ProjectManagementPlanPage.txtPerformanceMeasurement"
    And the user clicks on "ProjectManagementPlanPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | success_toast |
      | Portuguese | criado        |
      | English    | created       |
  ```

---

### 2. Update Project Management Plan
Validates updating an existing Project Management Plan and checks the update toast messages.

* **Scenario Code:** `@PMPlanScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Update Project Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Management Plan phase
    And the user clears rich editor "ProjectManagementPlanPage.txtGovernance"
    And the user types timestamped text "Updated governance plan: " on rich editor "ProjectManagementPlanPage.txtGovernance"
    And the user clicks on "ProjectManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast |
      | Portuguese | atualizado   |
      | English    | updated      |
  ```

---

### 3. Validation Rules (Empty Mandatory Field)
Checks that submitting the form with an empty mandatory field triggers the corresponding validation constraint.

* **Scenario Code:** `@PMPlanScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save Project Management Plan with a mandatory field empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Management Plan phase
    And the user clears rich editor "ProjectManagementPlanPage.txtProjectLifeCycle"
    And the user clicks on "ProjectManagementPlanPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error |
      | Portuguese | Obrigatório      |
      | English    | Required         |
  ```

---

### 4. Reset Button
Verifies the Reset button discards unsaved changes without presenting confirmation modals.

* **Scenario Code:** `@PMPlanScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset discards unsaved changes in Project Management Plan
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Management Plan phase
    And the user types "UNSAVED_RESET_TEST_DATA" on rich editor "ProjectManagementPlanPage.txtKnowledgeManagement"
    And the user clicks on "ProjectManagementPlanPage.btnReset"
    Then the system verifies that the text "UNSAVED_RESET_TEST_DATA" is not visible
    And the user closes the browser
  ```

---

### 5. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only rich editor instances.

* **Scenario Code:** `@PMPlanScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Project Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Project Management Plan phase
    Then the system verifies that the element "ProjectManagementPlanPage.btnSave" is disabled
    And the system verifies that the rich editor "ProjectManagementPlanPage.txtProjectLifeCycle" is read-only
    And the user closes the browser
  ```

---

### 6. Submit Feedback as a Professor
Verifies the feedback functionality by simulating a Professor account viewing a record, filling out comments, rating with stars, and submitting feedback successfully.

* **Scenario Code:** `@PMPlanScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Project Management Plan phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great plan! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar4"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                |
      | Portuguese | sucesso                       |
      | English    | Feedback updated successfully |
  ```

---

## 🔗 Related Resources
* [UC16 - Project Management Plan](UC16)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
