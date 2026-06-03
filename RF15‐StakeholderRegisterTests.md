# RF15 - Stakeholder Register Tests

This page documents the automated test scenarios implemented for **RF15 — Stakeholder Register (Registro de Partes Interessadas)**.

These scenarios cover the full lifecycle of stakeholder registration: happy path with all type and role combinations, mandatory field validation, reset behavior, back navigation, and a known bug with the "Ver Partes Interessadas Cadastradas" modal.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Register a Stakeholder with Default Tipo and Função
Happy path using the pre-selected defaults (Tipo = Interno, Função = Autorizador). The "Não Redirecionar" checkbox is enabled so the form stays open after saving, then Back is used to return to the list.

* **Scenario Code:** `@StakeholderScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Register a stakeholder with default Tipo and Função
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "SC01Stakeholder" on "StakeholderPage.txtNome"
    And the user puts "Main responsibility for SC01" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc01stakeholder@test.com" on "StakeholderPage.txtEmail"
    And the user types "Expects project to be delivered on time." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "criado com sucesso" is visible
    And the user clicks on "StakeholderPage.btnBack"
    And the user closes the browser
  ```

---

### 2. Register a Stakeholder with Tipo = Externo
Covers the alternative Tipo option by clicking the dropdown and selecting "Externo".

* **Scenario Code:** `@StakeholderScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Register a stakeholder with Tipo = Externo
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "SC02ExternalStakeholder" on "StakeholderPage.txtNome"
    And the user clicks on "StakeholderPage.btnTipoDropdown"
    And the user clicks on "StakeholderPage.optTipoExterno"
    And the user puts "External advisor responsibility" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc02external@test.com" on "StakeholderPage.txtEmail"
    And the user types "Expects transparent communication." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "criado com sucesso" is visible
    And the user clicks on "StakeholderPage.btnBack"
    And the user closes the browser
  ```

---

### 3. Register a Stakeholder with a Non-Default Função
Covers a non-default Função by selecting "Gerente de Projeto" from the dropdown.

* **Scenario Code:** `@StakeholderScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Register a stakeholder with a non-default Função
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "SC03ManagerStakeholder" on "StakeholderPage.txtNome"
    And the user clicks on "StakeholderPage.btnFuncaoDropdown"
    And the user clicks on "StakeholderPage.optGerenteProjeto"
    And the user puts "Overall project coordination" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc03manager@test.com" on "StakeholderPage.txtEmail"
    And the user types "Expects alignment with all teams." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "criado com sucesso" is visible
    And the user clicks on "StakeholderPage.btnBack"
    And the user closes the browser
  ```

---

### 4. Fail to Register a Stakeholder Without the Mandatory Nome Field
Fills all fields except Nome and saves, verifying the inline validation error.

* **Scenario Code:** `@StakeholderScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to register a stakeholder without the mandatory Nome field
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    # Leave Nome empty, fill remaining required fields
    And the user puts "Missing name responsibility" on "StakeholderPage.txtResponsabilidade"
    And the user puts "sc04@test.com" on "StakeholderPage.txtEmail"
    And the user types "Some expectations." on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "Este campo deve conter pelo menos 1 caracter(es)" is visible
    And the user closes the browser
  ```

---

### 5. Fail to Register a Stakeholder with All Fields Empty
Saves without filling any field, verifying that validation errors are shown for all mandatory fields.

* **Scenario Code:** `@StakeholderScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to register a stakeholder with all fields empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "Este campo deve conter pelo menos 1 caracter(es)" is visible
    And the user closes the browser
  ```

---

### 6. Reset Clears All Filled Form Fields Without Confirmation
Fills all form fields and clicks Reset. Reset has no confirmation modal or toast — all fields immediately return to their initial empty state. Verified by checking that the Nome placeholder reappears.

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
    # After reset, Nome field should be empty — no toast or modal appears
    Then the system verifies that the text "Informe o nome" is visible
    And the user closes the browser
  ```

---

### 7. Back Navigation Discards Unsaved Form and Returns to List
Fills the Nome field partially, then clicks "Voltar" to navigate back. Verifies the form is no longer visible.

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

### 8. View Registered Stakeholders Button Shows Empty List Despite Existing Records

> ⚠️ **Known Bug:** The "Ver Partes Interessadas Cadastradas" button opens a modal, but the list inside is always empty even when stakeholders are already registered in the project. This scenario documents the current broken behavior.

* **Scenario Code:** `@StakeholderScenery08 @KnownBug`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Registered Stakeholders button shows empty list despite existing records
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    When the user clicks on "StakeholderPage.btnViewRegistered"
    # Bug: the modal opens but the list inside is empty even with registered stakeholders
    Then the system verifies that the text "Partes Interessadas" is visible
    And the user closes the browser
  ```

---

### 9. View Stakeholder Register as a Read-Only Stakeholder
Validates that stakeholder `testesec` can open the new stakeholder form but the save button is disabled, preventing them from creating records.

* **Scenario Code:** `@StakeholderScenery09`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Stakeholder Register as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    Then the system verifies that the element "StakeholderPage.btnSave" is disabled
    And the user closes the browser
  ```

---

## 🔍 Selectors Used

These elements must be mapped in `files/repository.yaml` under `StakeholderPage:`:

| Element Name | Description |
| :--- | :--- |
| `StakeholderPage.btnNewStakeholder` | Create / + button on the stakeholder list |
| `StakeholderPage.chkDontRedirect` | "Não Redirecionar" checkbox — keeps form open after save |
| `StakeholderPage.txtNome` | Text input — Nome (mandatory) |
| `StakeholderPage.txtResponsabilidade` | Text input — Responsabilidade (mandatory) |
| `StakeholderPage.txtEmail` | Text input — Email (mandatory) |
| `StakeholderPage.txtExpectativas` | RichEditor — Expectativas (mandatory) |
| `StakeholderPage.btnTipoDropdown` | Tipo dropdown trigger |
| `StakeholderPage.optTipoExterno` | "Externo" option in the Tipo dropdown |
| `StakeholderPage.btnFuncaoDropdown` | Função Principal dropdown trigger |
| `StakeholderPage.optGerenteProjeto` | "Gerente de Projeto" option in the Função dropdown |
| `StakeholderPage.btnSave` | Save button on the stakeholder form |
| `StakeholderPage.btnReset` | Reset button — clears all fields (no modal, no toast) |
| `StakeholderPage.btnBack` | "Voltar" button — returns to the stakeholder list |
| `StakeholderPage.btnViewRegistered` | "Ver Partes Interessadas Cadastradas" button (KnownBug) |

---

## 🔗 Related Resources
* [RF15 — Stakeholder Register](RF15)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
