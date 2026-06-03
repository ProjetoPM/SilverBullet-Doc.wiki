# RF14 - Assumptions Tests

This page documents the automated test scenarios implemented for **RF14 — Assumptions and Constraints (Premissas e Restrições)**.

These scenarios test the full CRUD lifecycle of assumption/constraint records — covering both type options (Premissa and Restrição), mandatory field validation, the "Keep Modal Open" multi-add flow, reset behavior, and read-only access for non-manager roles.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Premissa Record
Type starts pre-selected as "Premissa". Fills in the Description, saves, and immediately deletes to keep state clean.

* **Scenario Code:** `@AssumptionsScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and delete a Premissa record
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    # Type is pre-selected as "Premissa" — no selection needed
    And the user types "The new technology to be implemented will be compatible with existing systems." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "criada com sucesso" is visible
    # Clean up — delete the record that was just added
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "excluída com sucesso" is visible
    And the user closes the browser
  ```

---

### 2. Create and Delete a Restrição Record
Covers the alternative type option by clicking the dropdown and selecting "Restrição", then self-cleans.

* **Scenario Code:** `@AssumptionsScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and delete a Restrição record
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    # Select the alternative type option: Restrição
    And the user clicks on "AssumptionsPage.ddlType"
    And the user clicks on "AssumptionsPage.optRestriction"
    And the user types "The project budget must not exceed R$ 150,000.00 under any circumstances." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "criada com sucesso" is visible
    # Clean up
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "excluída com sucesso" is visible
    And the user closes the browser
  ```

---

### 3. Edit an Existing Record and Save Changes
Opens the first record, replaces the Description with a timestamped value to guarantee uniqueness, and saves.

* **Scenario Code:** `@AssumptionsScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Edit an existing record and save changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnEditFirstRecord"
    And the user types timestamped text "Updated: team will have full access to all required resources and tools." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "atualizada com sucesso" is visible
    And the user closes the browser
  ```

---

### 4. Cancel Deleting a Record Leaves the List Unchanged
Triggers the deletion modal then cancels it — verifies the record is still present in the list.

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
      | Premissa     |
  ```

---

### 5. Add Two Records Consecutively Using the Keep Modal Open Checkbox
Enables "Manter modal aberto" so the modal stays open after each save, allowing two records to be added without reopening it. Both records are deleted at the end to restore state.

* **Scenario Code:** `@AssumptionsScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Add two records consecutively using the Keep Modal Open checkbox
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    And the user clicks on "AssumptionsPage.chkKeepModalOpen"
    # Add First Record
    And the user types "Assumption 1: infrastructure will be available from the project start date." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "criada com sucesso" is visible
    # Add Second Record (modal stays open)
    When the user types "Assumption 2: all stakeholders will be available for scheduled meetings." on rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "criada com sucesso" is visible
    # Clean up both records
    And the user clicks on "AssumptionsPage.btnCloseModal"
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "excluída com sucesso" is visible
    When the user clicks on "AssumptionsPage.btnDeleteLastRecord"
    And the user clicks on "AssumptionsPage.btnConfirmDelete"
    Then the system verifies that the text "excluída com sucesso" is visible
    And the user closes the browser
  ```

---

### 6. Fail to Save a Record with the Description Field Empty
Submits the modal without filling in the Description to verify inline validation.

> ⚠️ **Known Bug:** Despite the validation error appearing in the UI, an empty record is **permanently created** in the list. The save is not blocked — the backend accepts the record even with an empty Description, and the empty entry persists until manually deleted.

* **Scenario Code:** `@AssumptionsScenery06 @KnownBug`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to save a record with the Description field empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnCreate"
    # Description is empty by default — save immediately to trigger validation
    And the user clicks on "AssumptionsPage.btnSave"
    Then the system verifies that the text "Este campo deve conter pelo menos 1 caracter(es)" is visible
    And the user closes the browser
  ```

---

### 7. Reset Modal Restores the Last Saved Description Value
Clears the Description and clicks Reset. Reset has no confirmation modal or toast — the field is immediately restored to the value last saved by SC03.

* **Scenario Code:** `@AssumptionsScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset modal restores the last saved Description value
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Assumptions phase
    And the user clicks on "AssumptionsPage.btnEditFirstRecord"
    And the user clears rich editor "AssumptionsPage.txtDescription"
    And the user clicks on "AssumptionsPage.btnReset"
    # Reset has no confirmation modal or toast — the field is immediately restored
    Then the system verifies that the text "Updated: team will have full access to all required resources and tools." is visible
    And the user closes the browser
  ```

---

### 8. View Assumptions as a Read-Only Stakeholder
Validates that stakeholder `testesec` sees the Create button disabled on the list screen and cannot interact with records.

* **Scenario Code:** `@AssumptionsScenery08`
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

## 🔍 Selectors Used

These elements must be mapped in `files/repository.yaml` under `AssumptionsPage:`:

| Element Name | Description |
| :--- | :--- |
| `AssumptionsPage.btnCreate` | Create / + button on the assumptions list |
| `AssumptionsPage.btnEditFirstRecord` | Edit action on the first row of the list |
| `AssumptionsPage.btnDeleteLastRecord` | Delete (trash) action on the last row of the list |
| `AssumptionsPage.btnConfirmDelete` | Confirm deletion button inside the modal |
| `AssumptionsPage.btnCancelDelete` | Cancel deletion button inside the modal |
| `AssumptionsPage.ddlType` | Dropdown — Type (Premissa \| Restrição) |
| `AssumptionsPage.optRestriction` | "Restrição" option inside the Type dropdown |
| `AssumptionsPage.txtDescription` | RichEditor — Description (mandatory) |
| `AssumptionsPage.btnSave` | Save button on the record form |
| `AssumptionsPage.btnReset` | Reset button on the record form |
| `AssumptionsPage.chkKeepModalOpen` | "Manter modal aberto" checkbox |
| `AssumptionsPage.btnCloseModal` | Close button to dismiss the modal without saving |

---

## 🔗 Related Resources
* [RF14 — Assumptions](RF14)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
