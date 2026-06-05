# RF14 - Assumptions Tests

This page documents the automated test scenarios implemented for **UC14 — Assumptions**.

These tests validate a 1:N list-based module involving Dropdowns, Checkboxes, and text inputs.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete an Assumption
Validates the standard entity creation flow and uses self-cleaning commands to delete the record in both locales. Covers the "Keep Modal Open" checkbox flow.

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

### 2. Edit an Existing Assumption
Validates updating an existing record, altering the Type dropdown and description.

* **Scenario Code:** `@AssumptionsScenery02`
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

### 3. Cancel Deleting an Assumption
Ensures that dismissing the confirmation modal keeps the record safely in the list.

* **Scenario Code:** `@AssumptionsScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Cancel deleting a record leaves the list unchanged
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnCancelDelete"
    Then the system verifies that the text "TestPremissa" is visible
    And the user closes the browser
  ```

---

### 4. Validation Rules
Checks that submitting an empty form generates validation warnings for the description field.

* **Scenario Code:** `@AssumptionsScenery04`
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

### 5. Reset Assumption
Verifies the Reset button restores the previously saved values of the form without navigating away or showing confirmation modals.

* **Scenario Code:** `@AssumptionsScenery05`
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

### 6. Empty Records Persistence Bug
Verifies an unintended behavior where empty records momentarily persist in the list after a validation error. 

> [!WARNING]
> **Known Bug (`@KnownBug`):** Empty records momentarily appear in the list after triggering a validation error on the modal, instead of failing cleanly without state changes.

* **Scenario Code:** `@AssumptionsScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Empty Assumptions momentarily display in the list during validation errors
  ```

---

### 7. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "testesec") see a disabled save button and read-only UI components.

* **Scenario Code:** `@AssumptionsScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Assumptions as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    Then the system verifies that the element "AssumptionsPage.btnSave" is disabled
    And the user closes the browser
  ```

---

## 🔗 Related Resources
* [UC14 - Assumptions](UC14.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)
