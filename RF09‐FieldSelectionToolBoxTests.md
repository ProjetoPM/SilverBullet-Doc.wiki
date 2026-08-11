# RF09 - Field Selection — ToolBox Tests

This page documents the automated test scenarios implemented for **RF09 — Field Selection (Toolbox)**, covering first-access initialization, custom field selection, data retention, mandatory field locking, global scope propagation, the Guide tour, and role-based access control.

---

## 📋 Scenarios and Gherkin Specifications

### 1. First Access — Toolbox Auto-Opens with Standard Mode

Validates that when a Project Manager accesses a document for the first time, the Toolbox modal opens automatically with the Standard configuration pre-selected, and that saving it triggers the success toast in both locales.

* **Scenario Code:** `@ToolboxScenery01`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery01
  Scenario Outline: First access — Toolbox auto-opens with Standard selected and can be saved (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ToolboxFirstAccess"
    And the user opens the last created project
    And the user navigates to the Project Charter phase of the last created project
    Then the system verifies that the text "<toolbox_title>" is visible
    When the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | toolbox_title        | save_toast                  |
      | Portuguese | Caixa de Ferramentas | Os campos foram salvos      |
      | English    | Toolbox              | The fields have been saved  |
```

---

### 2. Select Custom Mode and Enable an Optional Field

Verifies that selecting the Custom tab, enabling an optional field, and saving correctly makes that field visible on the underlying form. Field names are verified in both locales.

* **Scenario Code:** `@ToolboxScenery02`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery02
  Scenario Outline: Select Custom mode and enable an optional field — verify it appears on the form (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ToolboxCustom"
    And the user opens the last created project
    And the user navigates to the Project Charter phase of the last created project
    When the user clicks on "ToolboxModal.tabCustom"
    And the user clicks on "ToolboxModal.optFieldByName" replacing with "<optional_field_name>"
    And the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the system verifies that the text "<optional_field_name>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | optional_field_name                  | save_toast                  |
      | Portuguese | Recursos Financeiros Pré-Aprovados   | Os campos foram salvos      |
      | English    | Pre-Approved Financial Resources     | The fields have been saved  |
```

---

### 3. Mandatory Fields Are Locked in Custom Mode

Ensures that fields classified as Mandatory have their checkboxes permanently checked and disabled in the Custom configuration (BR03). Uses a structural `disabled` attribute assertion — no locale needed.

* **Scenario Code:** `@ToolboxScenery03`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery03
  Scenario: Mandatory fields are locked and cannot be unchecked in Custom mode (BR03)
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ToolboxModal.btnOpenToolbox"
    And the user clicks on "ToolboxModal.tabCustom"
    Then the system verifies that the element "ToolboxModal.chkMandatoryField" is disabled
    And the user closes the browser
```

---

### 4. Re-Open Toolbox via Button and Switch Back to Standard

Validates that, after the first-access save, the Toolbox can be re-opened using the dedicated header button, and that switching back to Standard mode and saving works correctly in both locales.

* **Scenario Code:** `@ToolboxScenery04`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery04
  Scenario Outline: Re-open Toolbox via button after first access and switch back to Standard (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ToolboxModal.btnOpenToolbox"
    Then the system verifies that the text "<toolbox_title>" is visible
    When the user clicks on "ToolboxModal.tabStandard"
    And the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | toolbox_title        | save_toast                  |
      | Portuguese | Caixa de Ferramentas | Os campos foram salvos      |
      | English    | Toolbox              | The fields have been saved  |
```

---

### 5. Guide Tour — Navigate All Steps and Finish

Verifies the complete interactive guide flow: opening the tour via the Guide button, clicking the red circle trigger, navigating through all 5 steps with the Next button, and finishing. All step labels are verified in both locales.

* **Scenario Code:** `@ToolboxScenery05`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery05
  Scenario Outline: Guide tour — open, navigate all steps, and finish (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ToolboxModal.btnOpenToolbox"
    And the user clicks on "ToolboxModal.btnGuide"
    And the user clicks on "ToolboxModal.btnGuideRedCircle"
    Then the system verifies that the text "<step1>" is visible
    When the user clicks on "ToolboxModal.btnTourNext"
    Then the system verifies that the text "<step2>" is visible
    When the user clicks on "ToolboxModal.btnTourNext"
    Then the system verifies that the text "<step3>" is visible
    When the user clicks on "ToolboxModal.btnTourNext"
    Then the system verifies that the text "<step4>" is visible
    When the user clicks on "ToolboxModal.btnTourNext"
    Then the system verifies that the text "<step5>" is visible
    When the user clicks on "ToolboxModal.btnTourFinish"
    Then the system verifies that the text "<guide_label>" is visible
    And the user closes the browser

    Examples:
      | locale     | step1          | step2         | step3          | step4        | step5        | guide_label |
      | Portuguese | Primeiro passo | Segundo passo | Terceira etapa | Quarto passo | Última etapa | Guia        |
      | English    | First step     | Second step   | Third stage    | Fourth step  | Last step    | Guide       |
```

---

### 6. Non-Destructive Hiding — Data Is Retained When a Field Is Hidden and Re-Enabled

Tests BR01: enables an optional field, fills it with locale-specific text (`financial_resources_text`), saves the record, hides the field (confirming it disappears), then re-enables it and confirms the saved data reappears intact. All mandatory field inputs are also parameterized for full locale coverage.

* **Scenario Code:** `@ToolboxScenery06`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery06
  Scenario Outline: Non-destructive hiding — data is retained when a field is hidden and re-enabled (BR01) (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ToolboxBR01"
    And the user opens the last created project
    And the user navigates to the Project Charter phase of the last created project
    When the user clicks on "ToolboxModal.tabCustom"
    And the user clicks on "ToolboxModal.optFieldByName" replacing with "<optional_field_name>"
    And the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    When the user registers the default stakeholders
    And the user opens the last created project
    And the user navigates to the Project Charter phase of the last created project
    And the user confirms the toolbox if present
    And the user types "<financial_resources_text>" on rich editor "ProjectCharterPage.txtPreApprovedFinancialResources"
    And the user selects tag option "<sponsor_name>" on field "ProjectCharterPage.txtSponsor"
    And the user selects tag option "<manager_name>" on field "ProjectCharterPage.txtProjectManager"
    And the user types "<purpose_text>" on rich editor "ProjectCharterPage.txtPurpose"
    And the user types "<objectives_text>" on rich editor "ProjectCharterPage.txtMeasurableObjectives"
    And the user types "<requirements_text>" on rich editor "ProjectCharterPage.txtHighLevelRequirements"
    And the user types "<risk_text>" on rich editor "ProjectCharterPage.txtOverallRisk"
    And the user types "<roadmap_text>" on rich editor "ProjectCharterPage.txtRoadmap"
    And the user types "<description_text>" on rich editor "ProjectCharterPage.txtHighLevelDescription"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "ToolboxModal.btnOpenToolbox"
    And the user clicks on "ToolboxModal.tabCustom"
    And the user clicks on "ToolboxModal.optFieldByName" replacing with "<optional_field_name>"
    And the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the system verifies that the text "<optional_field_name>" is not visible
    When the user clicks on "ToolboxModal.btnOpenToolbox"
    And the user clicks on "ToolboxModal.tabCustom"
    And the user clicks on "ToolboxModal.optFieldByName" replacing with "<optional_field_name>"
    And the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the system verifies that the text "<financial_resources_text>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | optional_field_name                  | financial_resources_text                | sponsor_name    | manager_name | purpose_text                                          | objectives_text                             | requirements_text                                  | risk_text                                                | roadmap_text                                                              | description_text                                                               | save_toast                  | create_toast                         |
      | Portuguese | Recursos Financeiros Pré-Aprovados   | Orçamento reservado para contingências. | Teststakeholder | Teste        | O projeto visa reduzir os custos operacionais em 20%. | Aumentar a eficiência em 15% em 6 meses.    | O sistema deve suportar 1000 usuários simultâneos. | Risco de estouro de orçamento por variação cambial.      | Marco 1 - Protótipo pronto em 30/06. Marco 2 - Go-live em 30/09.         | O projeto inclui desenvolvimento de software, excluindo aquisição de hardware. | Os campos foram salvos      | Termo de abertura criado com sucesso |
      | English    | Pre-Approved Financial Resources     | Budget reserved for contingencies.      | Teststakeholder | Teste        | The project aims to reduce operational costs by 20%.  | Increase efficiency by 15% within 6 months. | The system must support 1000 simultaneous users.   | Risk of budget overrun due to exchange rate fluctuation. | Milestone 1 - Prototype ready on 06/30. Milestone 2 - Go-live on 09/30.  | The project includes software development but excludes hardware procurement.   | The fields have been saved  | Project charter created successfully |
```

---

### 7. Toolbox Configuration Applies to All Records of the Same Document Type

Validates BR02: enabling an optional field in the Toolbox of a 1:n document (Stakeholder Register) applies that configuration to all new records of that type within the same project.

* **Scenario Code:** `@ToolboxScenery07`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery07
  Scenario Outline: BR02 — Toolbox configuration applies to all records in a 1:n document type (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ToolboxBR02"
    And the user opens the last created project
    And the user navigates to the Stakeholder Register phase of the last created project
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    When the user clicks on "ToolboxModal.tabCustom"
    And the user clicks on "ToolboxModal.optFieldByName" replacing with "<optional_field_name>"
    And the user clicks on "ToolboxModal.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    Then the system verifies that the text "<optional_field_name>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | optional_field_name | save_toast                  |
      | Portuguese | Organização         | Os campos foram salvos      |
      | English    | Organization        | The fields have been saved  |
```

---

### 8. Update Fields Button Resets Configuration and Shows Confirmation

Verifies that clicking "Update Fields" triggers the `recreated` toast in both locales, confirming the fields were reloaded.

* **Scenario Code:** `@ToolboxScenery08`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery08
  Scenario Outline: Update Fields button resets configuration and shows confirmation toast (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ToolboxModal.btnOpenToolbox"
    And the user clicks on "ToolboxModal.tabCustom"
    And the user clicks on "ToolboxModal.optFieldByName" replacing with "<optional_field_name>"
    When the user clicks on "ToolboxModal.btnUpdateFields"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | optional_field_name                  | update_toast                |
      | Portuguese | Recursos Financeiros Pré-Aprovados   | Os campos foram atualizados |
      | English    | Pre-Approved Financial Resources     | Fields have been updated    |
```

---

### 9. Read-Only Toolbox Access for Stakeholder Role

Confirms BR04: a user with Stakeholder role can open the Toolbox modal and view the current configuration, but the Save button is disabled, preventing any changes.

* **Scenario Code:** `@ToolboxScenery09`
* **Gherkin Syntax:**
```gherkin
  @ToolboxScenery09
  Scenario: BR04 — Stakeholder can view Toolbox in read-only mode but cannot save
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ToolboxModal.btnOpenToolbox"
    Then the system verifies that the text "Toolbox" is visible
    And the system verifies that the element "ToolboxModal.btnSave" is disabled
    And the user closes the browser
```

---

## 🔗 Related Resources
* [UC09 - Maintain Field Management (Toolbox)](UC09)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
