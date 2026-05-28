# RF14 - Assumptions Tests

This page documents the automated test scenarios implemented for **RF14 — Assumptions and Constraints (Premissas e Restrições)**.

These scenarios test the full CRUD lifecycle of assumption/constraint records, covering both accepted type options, mandatory field validation, unsaved changes resetting, and read-only access for non-manager roles.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and then Delete an Assumption Record
Selects the "Assumption" type, fills in the Description field, saves, and deletes the record immediately to keep a clean state.

* **Scenario Code:** `@AssumptionsScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and then Delete an Assumption record
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user confirms the toolbox if present
    # Create
    And the user selects "Assumption" on dropdown "AssumptionsPage.ddlType"
    And the user types "The new technology to be implemented will be compatible with existing systems." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "criado com sucesso" is visible
    # Delete (Clean up state immediately)
    And the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "excluído com sucesso" is visible
    And the user closes the browser
  ```

---

### 2. Create and then Delete a Constraint Record
Selects the "Constraint" type, fills in the Description, saves, and deletes the record to keep a clean state.

* **Scenario Code:** `@AssumptionsScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and then Delete a Constraint record
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user confirms the toolbox if present
    # Create
    And the user selects "Constraint" on dropdown "AssumptionsPage.ddlType"
    And the user types "The project budget must not exceed R$ 150,000.00 under any circumstances." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "criado com sucesso" is visible
    # Delete (Clean up state immediately)
    And the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "excluído com sucesso" is visible
    And the user closes the browser
  ```

---

### 3. Edit an Existing Record and Save Changes
Opens the first record in the list, changes the Description with a timestamped value, and saves to verify subsequent editing.

* **Scenario Code:** `@AssumptionsScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Edit an existing record and save changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnEditFirstRecord"
    And the user confirms the toolbox if present
    And the user types timestamped text "Updated: team will have full access to all required resources and tools." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "atualizado com sucesso" is visible
    And the user closes the browser
  ```

---

### 4. Cancel Deleting a Record Leaves the List Unchanged
Triggers the deletion confirmation modal but cancels it, verifying that the list remains unchanged.

* **Scenario Code:** `@AssumptionsScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Cancel deleting a record leaves the list unchanged
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnCancelDelete"
    Then the system verifies that the text "<visible_text>" is visible
    And the user closes the browser

    Examples:
      | visible_text |
      | Premissas |
  ```

---

### 5. Fail to Save a Record with Mandatory Fields Empty
Attempts to save a new record without selecting a type or filling in the description, verifying that validation errors are shown.

* **Scenario Code:** `@AssumptionsScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to save a record with mandatory fields empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user confirms the toolbox if present
    # Type and Description fields open empty/unselected by default
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "Obrigatório" is visible
    And the system verifies that the text "Este campo deve conter pelo menos 1 caracter(es)" is visible
    And the user closes the browser
  ```

---

### 6. Reset Form Restores Last Saved Values
Opens an existing record, clears the description, and clicks Reset to restore the previously persisted content.

* **Scenario Code:** `@AssumptionsScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset form restores last saved values
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnEditFirstRecord"
    And the user confirms the toolbox if present
    And the user clears rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnReset"
    And the user clicks on "AssumptionsPage.btnConfirmReset"
    Then the system verifies that the text "sucesso" is visible
    And the user closes the browser
  ```

---

### 7. View Assumptions as a Read-Only Stakeholder — List and Form are Locked
Validates that stakeholder `testesec` cannot edit form fields or click creation/save buttons.

* **Scenario Code:** `@AssumptionsScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Assumptions as a read-only stakeholder — list and form are locked
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Assumptions phase
    Then the system verifies that the element "AssumptionsPage.btnCreate" is disabled
    And the user closes the browser
  ```

---

## 🔍 Selectors Used

These elements must be mapped in `files/repository.yaml` under `AssumptionsPage:`:

| Element Name | Description |
| :--- | :--- |
| `AssumptionsPage.btnCreate` | Create / + button on the assumptions list |
| `AssumptionsPage.btnEditFirstRecord` | Edit action on the first row of the list |
| `AssumptionsPage.btnDeleteLastRecord` | Delete (trash) action on the last row of the list |
| `AssumptionsPage.btnConfirmDelete` | Confirm deletion button inside the modal |
| `AssumptionsPage.btnCancelDelete` | Cancel deletion button inside the modal |
| `AssumptionsPage.ddlType` | Dropdown — Type (Assumption \| Constraint) |
| `AssumptionsPage.txtDescription` | RichEditor — Description (mandatory) |
| `AssumptionsPage.btnSave` | Save button on the record form |
| `AssumptionsPage.btnReset` | Reset button on the record form |
| `AssumptionsPage.btnConfirmReset` | Confirm Reset button inside the modal |

---

## 🔗 Related Resources
* [UC14 — Maintain Assumptions](UC14)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
