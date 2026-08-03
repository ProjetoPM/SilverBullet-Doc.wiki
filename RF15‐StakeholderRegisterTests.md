# RF15 - Stakeholder Register Tests

This page documents the automated test scenarios implemented for **RF15 — Stakeholder Register**.

These tests validate a complex 1:N list-based module.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Register a Stakeholder (Default Tipo and Função)
Validates the standard entity creation flow and uses self-cleaning commands to delete the record in both locales.

* **Scenario Code:** `@StakeholderScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Register a stakeholder with default Tipo and Função (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "SC01Stakeholder" on "StakeholderPage.txtNome"
    And the user puts "Main responsibility for SC01" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc01@stakeholdertest.com" on "StakeholderPage.txtEmail"
    And the user types "Expects project to be delivered on time." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnDeleteLastStakeholder"
    And the user clicks on "StakeholderPage.btnConfirmDeleteStakeholder"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | success_toast        | delete_toast         |
      | Portuguese | criado com sucesso   | excluído com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 2. Register a Stakeholder (Tipo = Externo)
Validates creating a stakeholder with the External type.

* **Scenario Code:** `@StakeholderScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Register a stakeholder with Tipo = Externo (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "SC02ExternalStakeholder" on "StakeholderPage.txtNome"
    And the user clicks on "StakeholderPage.btnTipoDropdown"
    And the user clicks on "StakeholderPage.optTipoExterno"
    And the user puts "External advisor responsibility" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc02@stakeholdertest.com" on "StakeholderPage.txtEmail"
    And the user types "Expects transparent communication." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnDeleteLastStakeholder"
    And the user clicks on "StakeholderPage.btnConfirmDeleteStakeholder"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | success_toast        | delete_toast         |
      | Portuguese | criado com sucesso   | excluído com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 3. Register a Stakeholder (Non-default Função)
Validates selecting a different role/function for the stakeholder from the dropdown.

* **Scenario Code:** `@StakeholderScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Register a stakeholder with a non-default Função (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "SC03ManagerStakeholder" on "StakeholderPage.txtNome"
    And the user clicks on "StakeholderPage.btnFuncaoDropdown"
    And the user clicks on "StakeholderPage.optGerenteProjeto"
    And the user puts "Overall project coordination" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc03@stakeholdertest.com" on "StakeholderPage.txtEmail"
    And the user types "Expects alignment with all teams." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnDeleteLastStakeholder"
    And the user clicks on "StakeholderPage.btnConfirmDeleteStakeholder"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | success_toast        | delete_toast         |
      | Portuguese | criado com sucesso   | excluído com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 4. Duplicate Stakeholder Validation
Validates that the system rejects the creation of a stakeholder if the email already exists in the registry.

* **Scenario Code:** `@StakeholderScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to register a stakeholder with an already registered email (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user puts "DuplicateStakeholder" on "StakeholderPage.txtNome"
    And the user puts "Any responsibility" on "StakeholderPage.txtResponsabilidade"
    And the user puts "teste@teste.com" on "StakeholderPage.txtEmail"
    And the user types "Any expectation." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<duplicate_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | duplicate_error                  |
      | Portuguese | Essa parte interessada já existe |
      | English    | This stakeholder already exists  |
  ```

---

### 5. Validation Rules (Empty Fields)
Checks that submitting an empty form generates validation warnings.

* **Scenario Code:** `@StakeholderScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to register a stakeholder with all fields empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error                                 |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | This field must contain at least 1 character(s)  |
  ```

---

### 6. Reset Stakeholder
Verifies the Reset button restores the previously saved values (or clears the form) without navigating away or showing confirmation modals.

* **Scenario Code:** `@StakeholderScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset clears all filled form fields without confirmation
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user puts "ResetStakeholder" on "StakeholderPage.txtNome"
    And the user puts "Responsibility to be reset" on "StakeholderPage.txtResponsabilidade"
    And the user puts "reset@test.com" on "StakeholderPage.txtEmail"
    And the user types "Expectations to be cleared." on rich editor "StakeholderPage.txtExpectativas"
    When the user clicks on "StakeholderPage.btnReset"
    Then the system verifies that the text "Informe o nome" is visible
    And the user closes the browser
  ```

---

### 7. Back Navigation
Verifies that pressing the Back button correctly navigates to the list without saving.

* **Scenario Code:** `@StakeholderScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Back navigation discards unsaved form and returns to list
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user puts "BackNavStakeholder" on "StakeholderPage.txtNome"
    When the user clicks on "StakeholderPage.btnBack"
    Then the system verifies that the text "Nova Parte Interessada" is not visible
    And the user closes the browser
  ```

---

### 8. View Stakeholders Bug
Checks the "View Stakeholders" overview modal rendered incorrectly.

> [!WARNING]
> **Known Bug (`@KnownBug`):** The "View Stakeholders" overview table frequently renders as an empty list, even when valid records exist.

* **Scenario Code:** `@StakeholderScenery08`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Registered Stakeholders button shows empty list despite existing records
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    When the user clicks on "StakeholderPage.btnViewRegistered"
    Then the system verifies that the text "Partes Interessadas" is visible
    And the user closes the browser
  ```

---

### 9. View Stakeholder Register as a Read-Only Stakeholder
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only inputs when attempting to create a stakeholder.

* **Scenario Code:** `@StakeholderScenery09`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Stakeholder Register as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    Then the system verifies that the element "StakeholderPage.btnSave" is disabled
    And the system verifies that the element "StakeholderPage.txtNome" is disabled
    And the user closes the browser
  ```

---

## 🔗 Related Resources
* [UC15 - Stakeholder Register](UC15)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
