# RF17 - Requirements Management Plan Tests

This page documents the automated test scenarios implemented for **RF17 — Requirements Management Plan**.

These tests validate a single document form within the Planning phase.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create Requirements Management Plan
Validates the creation of a Requirements Management Plan by filling all rich text fields. Uses self-cleaning deletion.

* **Scenario Code:** `@ReqPlanScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create Requirements Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ReqPlanTest"
    And the user opens the last created project
    When the user navigates to the Requirements Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Requirements will be gathered via workshops." on rich editor "RequirementsManagementPlanPage.txtRequirementsPlanning"
    And the user types "Version control via Git." on rich editor "RequirementsManagementPlanPage.txtConfigurationManagementTasks"
    And the user types "MoSCoW method." on rich editor "RequirementsManagementPlanPage.txtRequirementsPrioritizationProcess"
    And the user types "Traceability to business objectives." on rich editor "RequirementsManagementPlanPage.txtTraceabilityMatrix"
    And the user clicks on "RequirementsManagementPlanPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser
    # Known Bug, toast isn't properly setted

    Examples:
      | locale     | success_toast |
      | Portuguese | criado        |
      | English    | created       |
  ```

---

### 2. Update Requirements Management Plan
Validates updating an existing Requirements Management Plan without the toolbox interaction.

* **Scenario Code:** `@ReqPlanScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Update Requirements Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Requirements Management Plan phase
    And the user clears rich editor "RequirementsManagementPlanPage.txtRequirementsPrioritizationProcess"
    And the user types timestamped text "Updated prioritization: Kano Model " on rich editor "RequirementsManagementPlanPage.txtRequirementsPrioritizationProcess"
    And the user clicks on "RequirementsManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser
    # Known Bug, toast isn't properly setted

    Examples:
      | locale     | update_toast |
      | Portuguese | atualizado   |
      | English    | updated      |
  ```

---

### 3. Validation Rules (Empty Mandatory Field)
Checks that submitting the form with an empty mandatory field triggers the corresponding validation constraint.

* **Scenario Code:** `@ReqPlanScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save Requirements Management Plan with a mandatory field empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Requirements Management Plan phase
    And the user clears rich editor "RequirementsManagementPlanPage.txtRequirementsPlanning"
    And the user clicks on "RequirementsManagementPlanPage.btnSave"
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

* **Scenario Code:** `@ReqPlanScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset discards unsaved changes in Requirements Management Plan
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Requirements Management Plan phase
    And the user types "UNSAVED_RESET_TEST_DATA" on rich editor "RequirementsManagementPlanPage.txtConfigurationManagementTasks"
    And the user clicks on "RequirementsManagementPlanPage.btnReset"
    Then the system verifies that the text "UNSAVED_RESET_TEST_DATA" is not visible
    And the user closes the browser
  ```

---

### 5. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only rich editor instances.

* **Scenario Code:** `@ReqPlanScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Requirements Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Requirements Management Plan phase
    Then the system verifies that the element "RequirementsManagementPlanPage.btnSave" is disabled
    And the system verifies that the rich editor "RequirementsManagementPlanPage.txtRequirementsPlanning" is read-only
    And the user closes the browser
  ```

---

### 6. Manage Metrics List (Metrics Tab)
Validates the full CRUD lifecycle of an item in the Metrics tab, including creation via modal, editing the list item, and deleting it with confirmation.

* **Scenario Code:** `@ReqPlanScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Manage Metrics in Requirements Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Requirements Management Plan phase
    And the user clicks on "RequirementsManagementPlanPage.btnMetricsTab"
    And the user clicks on "RequirementsManagementPlanPage.btnAddMetric"
    And the user puts "Test Metric" on "RequirementsManagementPlanPage.txtMetricName"
    And the user puts "To measure coverage." on "RequirementsManagementPlanPage.txtMetricJustification"
    And the user clicks on "RequirementsManagementPlanPage.btnSaveMetricModal"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "RequirementsManagementPlanPage.btnEditFirstMetric"
    And the user puts "Updated justification." on "RequirementsManagementPlanPage.txtMetricJustification"
    And the user clicks on "RequirementsManagementPlanPage.btnSaveMetricModal"
    Then the system verifies that the text "<update_toast>" is visible
    When the user clicks on "RequirementsManagementPlanPage.btnDeleteFirstMetric"
    And the user clicks on "RequirementsManagementPlanPage.btnConfirmDeleteMetric"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser
    # Known Bug, toast isn't properly setted

    Examples:
      | locale     | create_toast | update_toast | delete_toast |
      | Portuguese | criado       | atualizado   | removido     |
      | English    | created      | updated      | removed      |
  ```

---

### 7. Submit Feedback as a Professor
Verifies the UC70 global feedback functionality by simulating a Professor account viewing a record, filling out a rich text comment, interacting with the 5-star evaluation component, and submitting the feedback successfully.

* **Scenario Code:** `@ReqPlanScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Requirements Management Plan phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great management plan! " on rich editor "FeedbackComponent.txtComments"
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
* [UC17 - Requirements Management Plan](UC17)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
