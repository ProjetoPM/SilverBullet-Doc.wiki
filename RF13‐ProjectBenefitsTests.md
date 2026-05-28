# RF13 - Project Benefits Tests

This page documents the automated test scenarios implemented for **RF13 — Project Benefits (Benefícios do Projeto)**.

These scenarios test the full CRUD lifecycle of benefit records, including creation, editing, deletion, mandatory field validation, unsaved changes resetting, and read-only access for non-manager roles.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Project Benefit in an Existing Project
Fills in all mandatory fields for a new benefit record, saves it, and then deletes it at the end to keep the environment clean.

* **Scenario Code:** `@ProjectBenefitsScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and Delete a Project Benefit in an existing project
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnCreate"
    # 1. Create
    And the user types "Increase in Operational Efficiency" on rich editor "ProjectBenefitsPage.txtBenefitName"
    And the user types "Relates to the strategic objective of improving operational efficiency across departments." on rich editor "ProjectBenefitsPage.txtStrategicAlignment"
    And the user types "Benefits expected to be achieved within 6 months after system implementation." on rich editor "ProjectBenefitsPage.txtRealizationSchedule"
    And the user types "Reduction in operational costs by 20% and increase in productivity by 15%." on rich editor "ProjectBenefitsPage.txtIndicators"
    And the user clicks on "ProjectBenefitsPage.btnSave"
    # Wait for Toast
    Then the system verifies that the text "Plano de gerenciamento de benefícios criado com sucesso" is visible
    # 2. Delete (Clean up state immediately after creation)
    # System must have redirected back to the list.
    When the user clicks on "ProjectBenefitsPage.btnDeleteLastBenefit"
    And the user clicks on "ProjectBenefitsPage.btnConfirmDelete"
    # Toast check when deleted
    Then the system verifies that the text "deleted" is visible
    And the user closes the browser
  ```

---

### 2. Edit an Existing Project Benefit and Save Changes
Opens the first existing benefit in the list, changes the Indicators field with a timestamped value, and saves to verify editing.

* **Scenario Code:** `@ProjectBenefitsScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Edit an existing Project Benefit and save changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnEditFirstBenefit"
    And the user types timestamped text "Updated: cost reduction by 25% and team productivity improved significantly." on rich editor "ProjectBenefitsPage.txtIndicators"
    And the user clicks on "ProjectBenefitsPage.btnSave"
    Then the system verifies that the text "atualizado com sucesso" is visible
    And the user closes the browser
  ```

---

### 3. Cancel Deleting a Project Benefit Leaves the List Unchanged
Triggers the deletion modal but cancels it, verifying that the list remains unchanged.

* **Scenario Code:** `@ProjectBenefitsScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Cancel deleting a Project Benefit leaves the list unchanged
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnDeleteLastBenefit"
    And the user clicks on "ProjectBenefitsPage.btnCancelDelete"
    Then the system verifies that the text "<visible_text>" is visible
    And the user closes the browser

    Examples:
      | visible_text |
      | TestBenefit  |
  ```

---

### 4. Fail to Save a Project Benefit with Mandatory Fields Empty
Opens the creation form without filling any fields and clicks Save, verifying that validation errors are displayed.

* **Scenario Code:** `@ProjectBenefitsScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to save a Project Benefit with mandatory fields empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnCreate"
    # Fields open empty by default on creation
    And the user clicks on "ProjectBenefitsPage.btnSave"
    Then the system verifies that the text "Obrigatório" is visible
    And the system verifies that the text "Este campo deve conter pelo menos 1 caracter(es)" is visible
    And the user closes the browser
  ```

---

### 5. Reset Project Benefit Form Restores Last Saved Values
Opens an existing benefit, clears the Strategic Alignment field, and clicks Reset to restore the previously persisted content.

* **Scenario Code:** `@ProjectBenefitsScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset Project Benefit form restores last saved values
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnEditFirstBenefit"
    And the user clears rich editor "ProjectBenefitsPage.txtStrategicAlignment"
    And the user clicks on "ProjectBenefitsPage.btnReset"
    # The text should be restored and the reset modal closed.
    Then the system verifies that the text "Reference content for verifying the reset" is visible
    And the user closes the browser
  ```

---

### 6. View Project Benefits as a Read-Only Stakeholder — List and Form are Locked
Validates that stakeholder `testesec` cannot edit form fields or click the save button.

* **Scenario Code:** `@ProjectBenefitsScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Project Benefits as a read-only stakeholder — list and form are locked
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Project Benefits phase
    # In the list, open the first record in view-only mode
    And the user clicks on "ProjectBenefitsPage.btnViewFirstBenefit"
    # Verify form fields are locked and save is disabled
    Then the system verifies that the element "ProjectBenefitsPage.btnSave" is disabled
    And the system verifies that the rich editor "ProjectBenefitsPage.txtStrategicAlignment" is read-only
    And the user closes the browser
  ```

---

## 🔍 Selectors Used

These elements must be mapped in `files/repository.yaml` under `ProjectBenefitsPage:`:

| Element Name | Description |
| :--- | :--- |
| `ProjectBenefitsPage.btnCreate` | Create / + button on the benefits list |
| `ProjectBenefitsPage.btnEditFirstBenefit` | Edit action on the first row of the list |
| `ProjectBenefitsPage.btnDeleteLastBenefit` | Delete (trash) action on the last row of the list |
| `ProjectBenefitsPage.btnConfirmDelete` | Confirm deletion button inside the modal |
| `ProjectBenefitsPage.btnCancelDelete` | Cancel deletion button inside the modal |
| `ProjectBenefitsPage.txtBenefitName` | Simple text input — Target Benefit Name (mandatory) |
| `ProjectBenefitsPage.txtStrategicAlignment` | RichEditor — Strategic Alignment (mandatory) |
| `ProjectBenefitsPage.txtRealizationSchedule` | RichEditor — Schedule for Benefits Realization (mandatory) |
| `ProjectBenefitsPage.txtIndicators` | RichEditor — Indicators (mandatory) |
| `ProjectBenefitsPage.btnSave` | Save button on the benefit form |
| `ProjectBenefitsPage.btnReset` | Reset button on the benefit form |
| `ProjectBenefitsPage.btnViewFirstBenefit` | View/Eye icon to view benefit in read-only |

---

## 🔗 Related Resources
* [UC13 — Maintain Project Benefits](UC13)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
