# RF16 - Project Management Plan Tests

This page documents the automated test scenarios implemented for **UC16 — Project Management Plan**.

These tests validate a single document form within the Planning phase.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Update Project Management Plan
Validates the creation of a Project Management Plan by filling all rich text fields (leaving the optional Configuration Management Plan empty). Afterwards, updates an existing field to ensure the update behavior and toast messages work correctly in both locales. Uses self-cleaning deletion.

* **Scenario Code:** `@PMPlanScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and Update Project Management Plan successfully (<locale>)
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
    When the user types timestamped text "Updated: Daily governance meetings." on rich editor "ProjectManagementPlanPage.txtGovernance"
    And the user clicks on "ProjectManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | success_toast      | update_toast           |
      | Portuguese | criado com sucesso | atualizado com sucesso |
      | English    | successfully       | successfully           |
  ```

---

### 2. Validation Rules (Empty Mandatory Field)
Checks that submitting the form with an empty mandatory field (`ProjectLifeCycle`) triggers the corresponding validation constraint.

* **Scenario Code:** `@PMPlanScenery02`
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
      | locale     | validation_error                                 |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | This field must contain at least 1 character(s)  |
  ```

---

### 3. Reset Button
Verifies the Reset button discards unsaved changes without presenting confirmation modals. 

* **Scenario Code:** `@PMPlanScenery03`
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

### 4. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "testesec") see a disabled save button and read-only rich editor instances.

* **Scenario Code:** `@PMPlanScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Project Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Project Management Plan phase
    Then the system verifies that the element "ProjectManagementPlanPage.btnSave" is disabled
    And the system verifies that the rich editor "ProjectManagementPlanPage.txtProjectLifeCycle" is read-only
    And the user closes the browser
  ```

---

## 🔗 Related Resources
* [UC16 - Project Management Plan](UC16.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)
