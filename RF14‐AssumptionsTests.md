# RF14 - Assumptions and Constraints Tests

This page documents the automated test scenarios implemented for **RF14 — Assumptions and Constraints**.

These tests validate a 1:N list-based module involving Dropdowns, Checkboxes, and text inputs.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Premissa Record
Validates the standard Premissa creation flow and uses self-cleaning commands to delete the record in both locales.

* **Scenario Code:** `@AssumptionsScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a Premissa record (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user types "The new technology to be implemented will be compatible with existing systems." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | create_toast       | delete_toast         |
      | Portuguese | criada com sucesso | excluída com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 2. Create and Delete a Restrição Record
Validates creating and deleting a Restrição (Constraint) record.

* **Scenario Code:** `@AssumptionsScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a Restrição record (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user clicks on "AssumptionsPage.ddlType"
    And the user clicks on "AssumptionsPage.optRestriction"
    And the user types "The project budget must not exceed R$ 150,000.00 under any circumstances." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | create_toast       | delete_toast         |
      | Portuguese | criada com sucesso | excluída com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 3. Edit an Existing Assumption/Constraint
Validates updating an existing record, altering the description and saving changes.

* **Scenario Code:** `@AssumptionsScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Edit an existing record and save changes (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnEditFirstRecord"
    And the user types timestamped text "TestPremissa - Updated: team will have full access to all required resources and tools." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast           |
      | Portuguese | atualizada com sucesso |
      | English    | updated successfully   |
  ```

---

### 5. Keep Modal Open
Validates adding multiple records consecutively using the "Keep Modal Open" checkbox.

* **Scenario Code:** `@AssumptionsScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Add two records consecutively using the Keep Modal Open checkbox (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user clicks on "AssumptionsPage.chkKeepModalOpen"
    And the user types "Assumption 1: infrastructure will be available from the project start date." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    When the user types "Assumption 2: all stakeholders will be available for scheduled meetings." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user clicks on "AssumptionsPage.btnCloseModal"
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | create_toast       | delete_toast         |
      | Portuguese | criada com sucesso | excluída com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 6. Validation Rules
Verifies that submitting an empty form generates validation warnings.

> [!WARNING]
> **Known Bug (`@KnownBug`):** Empty records momentarily appear in the list after triggering a validation error on the modal, instead of failing cleanly without state changes.

* **Scenario Code:** `@AssumptionsScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save a record with the Description field empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error                                 |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | This field must contain at least 1 character(s)  |
  ```

---

### 7. Reset Assumption Form
Verifies the Reset button restores the previously saved values of the form.

* **Scenario Code:** `@AssumptionsScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset modal restores the last saved Description value
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnEditFirstRecord"
    And the user clears rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnReset"
    Then the system verifies that the text "TestPremissa - Updated: team will have full access to all required resources and tools." is visible
    And the user closes the browser
  ```

---

### 8. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only components.

* **Scenario Code:** `@AssumptionsScenery08`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Assumptions as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnViewFirstRecord"
    Then the system verifies that the element "AssumptionsPage.btnSave" is disabled
    And the user closes the browser
  ```

---

### 9. Submit Feedback as a Professor
Verifies the feedback functionality by simulating a Professor account viewing a record, filling out comments, rating with stars, and submitting the feedback successfully.

* **Scenario Code:** `@AssumptionsScenery09`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnViewFirstRecord"
    And the user clicks on "AssumptionsPage.btnFeedbackBookIcon"
    And the user types timestamped text "Great assumption! " on rich editor "FeedbackComponent.txtComments"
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
* [UC14 - Assumptions](UC14)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
