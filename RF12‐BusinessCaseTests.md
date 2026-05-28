# RF12 - Business Case Tests

This page documents the automated test scenarios implemented for **RF12 — Business Case**.

These scenarios test the creation and editing of General Data, management of the Opportunities list, mandatory field validation, unsaved changes resetting, and read-only access for non-manager roles.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Business Case for a New Project
Creates a new timestamped project, navigates to the Business Case phase, fills in the mandatory fields (Situation Analysis and Recommendation), saves successfully, and then deletes the project to keep the environment clean.

* **Scenario Code:** `@BusinessCaseScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and delete a Business Case for a new project
    Given the user creates a timestamped project "BusinessCaseTest"
    And the user opens the last created project
    And the user navigates to the Business Case phase
    And the user confirms the toolbox if present
    And the user types "The company currently faces high storage costs due to the lack of an efficient inventory management system." on rich editor "BusinessCasePage.txtSituationAnalysis"
    And the user types "Implementation of a new inventory management system to improve efficiency and reduce operational costs." on rich editor "BusinessCasePage.txtRecommendation"
    And the user clicks on "BusinessCasePage.btnSave"
    Then the system verifies that the text "Business case criado com sucesso" is visible
    And the user deletes the last created project
    And the user closes the browser
  ```

---

### 2. Edit an Existing Business Case and Save Changes
Opens an existing test project, changes the Situation Analysis with timestamped text, and saves to verify subsequent edits.

* **Scenario Code:** `@BusinessCaseScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Edit an existing Business Case and save changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user types timestamped text "Updated situation analysis: the company faces increasing storage costs." on rich editor "BusinessCasePage.txtSituationAnalysis"
    And the user clicks on "BusinessCasePage.btnSave"
    Then the system verifies that the text "Business case atualizado com sucesso" is visible
    And the user closes the browser
  ```

---

### 3. Fail to Save Business Case with a Mandatory RichEditor Empty
Uses a Scenario Outline to verify that leaving either the Situation Analysis or Recommendation field empty results in a validation error message.

* **Scenario Code:** `@BusinessCaseScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save Business Case with a mandatory RichEditor empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clears rich editor "<field>"
    And the user clicks on "BusinessCasePage.btnSave"
    Then the system verifies that the text "<error_message>" is visible
    And the user closes the browser

    Examples:
      | field                                 | error_message                                    |
      | BusinessCasePage.txtSituationAnalysis | Este campo deve conter pelo menos 1 caracter(es) |
      | BusinessCasePage.txtRecommendation    | Este campo deve conter pelo menos 1 caracter(es) |
  ```

---

### 4. Reset Business Case Restores Last Saved Content Without a Confirmation Modal
Modifies the Recommendation field but clicks Reset to ensure the content is reverted back to the last saved state immediately.

* **Scenario Code:** `@BusinessCaseScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset Business Case restores last saved content without a confirmation modal
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user types "Content to verify the reset" on rich editor "BusinessCasePage.txtRecommendation"
    And the user clicks on "BusinessCasePage.btnReset"
    Then the system verifies that the text "Reference content for verifying the reset" is visible
    And the user closes the browser
  ```

---

### 5. Navigating Back with Unsaved Changes Triggers a Discard Warning
Attempts to navigate back after editing a field without saving, confirming that a discard warning modal is displayed.

* **Scenario Code:** `@BusinessCaseScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Navigating back with unsaved changes triggers a discard warning
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clears rich editor "BusinessCasePage.txtSituationAnalysis"
    And the user clicks on "BusinessCasePage.btnBack"
    Then the system verifies that the text "Todo o progresso não salvo será descartado" is visible
    And the user clicks on "BusinessCasePage.btnCancelBack"
    And the user closes the browser
  ```

---

### 6. Create and Delete an Opportunity in the Business Case
Adds a new opportunity record in the Opportunities tab, verifies its creation, and then deletes it to preserve test state independence.

* **Scenario Code:** `@BusinessCaseScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create and delete an Opportunity in the Business Case
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    # 1. Create
    And the user clicks on "BusinessCasePage.btnCreateOpportunity"
    And the user puts "Falta de sistema eficiente de gerenciamento causando excesso." on "BusinessCasePage.txtOpportunityDescription"
    And the user puts "Reduzir custos de armazenamento em 15%." on "BusinessCasePage.txtOpportunityGoals"
    And the user puts "Melhoria na rotatividade de estoque." on "BusinessCasePage.txtOpportunityExpectedResults"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "Oportunidade criada com sucesso" is visible
    # 2. Delete (Cleans up state)
    When the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnConfirmDeleteOpportunity"
    Then the system verifies that the text "opportunity.deleted" is visible
    And the user closes the browser
  ```

---

### 7. Edit an Existing Opportunity in the Business Case
Opens the opportunity list modal and edits an existing opportunity, saving changes directly.

* **Scenario Code:** `@BusinessCaseScenery06b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Edit an existing Opportunity in the Business Case
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    When the user clicks on "BusinessCasePage.btnEditFirstOpportunity"
    And the user puts "Meta atualizada: Reduzir custos de armazenamento em 25%." on "BusinessCasePage.txtOpportunityGoals"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "Oportunidade atualizada com sucesso" is visible
    And the user closes the browser
  ```

---

### 8. Cancel Deleting an Opportunity Leaves the List Unchanged
Verifies that canceling the opportunity deletion modal closes the dialog and keeps the opportunity in the list.

* **Scenario Code:** `@BusinessCaseScenery07b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Cancel deleting an Opportunity leaves the list unchanged
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    And the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnCancelDeleteOpportunity"
    Then the system verifies that the text "<visible_text>" is visible
    And the user closes the browser

    Examples:
      | visible_text |
      | Necessidade  |
  ```

---

### 9. Add Two Opportunities Consecutively Using the Keep Modal Open Checkbox
Uses the "Keep Modal Open" feature to add multiple opportunities without closing the modal interface between saves, cleaning them up at the end.

* **Scenario Code:** `@BusinessCaseScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Add two Opportunities consecutively using the Keep Modal Open checkbox
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    And the user clicks on "BusinessCasePage.btnCreateOpportunity"
    And the user clicks on "BusinessCasePage.chkKeepModalOpen"
    # Add First Opportunity
    And the user puts "Primeira oportunidade: otimização de processos internos." on "BusinessCasePage.txtOpportunityDescription"
    And the user puts "Reduzir tempo de ciclo em 20%." on "BusinessCasePage.txtOpportunityGoals"
    And the user puts "Maior eficiência operacional e redução de retrabalho." on "BusinessCasePage.txtOpportunityExpectedResults"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "Oportunidade criada com sucesso" is visible
    # Add Second Opportunity (Modal Remains Open)
    When the user puts "Segunda oportunidade: automação de relatórios gerenciais." on "BusinessCasePage.txtOpportunityDescription"
    And the user puts "Economizar 10 horas semanais de trabalho manual." on "BusinessCasePage.txtOpportunityGoals"
    And the user puts "Decisões mais rápidas baseadas em dados atualizados." on "BusinessCasePage.txtOpportunityExpectedResults"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "Oportunidade criada com sucesso" is visible
    # Clean up both Opportunities to maintain state independence
    And the user clicks on "BusinessCasePage.btnCloseOpportunityModal"
    When the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnConfirmDeleteOpportunity"
    Then the system verifies that the text "opportunity.deleted" is visible
    When the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnConfirmDeleteOpportunity"
    Then the system verifies that the text "opportunity.deleted" is visible
    And the user closes the browser
  ```

---

### 10. Fail to Add an Opportunity with Mandatory Text Fields Empty
Confirms that submitting an empty opportunity modal fails with validation errors.

* **Scenario Code:** `@BusinessCaseScenery08`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to add an Opportunity with mandatory text fields empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    And the user clicks on "BusinessCasePage.btnCreateOpportunity"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "Este campo deve conter pelo menos 1 caracter(es)" is visible
    And the user closes the browser
  ```

---

### 11. View Business Case as a Read-Only Stakeholder — Both Tabs are Locked
Validates that stakeholder `testesec` cannot edit fields on the General Data tab or click addition buttons on the Opportunities tab.

* **Scenario Code:** `@BusinessCaseScenery09`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Business Case as a read-only stakeholder — both tabs are locked
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Business Case phase
    Then the system verifies that the element "BusinessCasePage.btnSave" is disabled
    And the system verifies that the rich editor "BusinessCasePage.txtSituationAnalysis" is read-only
    When the user clicks on "BusinessCasePage.btnOportunidadesTab"
    Then the system verifies that the element "BusinessCasePage.btnCreateOpportunity" is disabled
    And the user closes the browser
  ```

---

## 🔍 Selectors Used

These elements must be mapped in `files/repository.yaml` under `BusinessCasePage:`:

| Element Name | Description |
| :--- | :--- |
| `BusinessCasePage.txtSituationAnalysis` | RichEditor — Situation Analysis / Executive Summary |
| `BusinessCasePage.txtRecommendation` | RichEditor — Recommendation |
| `BusinessCasePage.btnOportunidadesTab` | Tab button for Opportunities |
| `BusinessCasePage.btnCreateOpportunity` | Create/+ button in the Opportunities list |
| `BusinessCasePage.txtOpportunityDescription` | Text input — Description |
| `BusinessCasePage.txtOpportunityGoals` | Text input — Goals |
| `BusinessCasePage.txtOpportunityExpectedResults` | Text input — Expected Results |
| `BusinessCasePage.btnSaveOpportunity` | Save button inside the opportunity modal |
| `BusinessCasePage.btnDeleteFirstOpportunity` | Delete icon on the first opportunity row |
| `BusinessCasePage.btnConfirmDeleteOpportunity` | Confirm deletion button in the modal |
| `BusinessCasePage.btnEditFirstOpportunity` | Edit icon on the first opportunity row |
| `BusinessCasePage.btnCancelDeleteOpportunity` | Cancel deletion button inside the modal |
| `BusinessCasePage.chkKeepModalOpen` | Keep Modal Open checkbox |
| `BusinessCasePage.btnCloseOpportunityModal` | Close opportunity modal button |
| `BusinessCasePage.btnSave` | Main Save button (General Data tab) |
| `BusinessCasePage.btnReset` | Reset button (General Data tab) |
| `BusinessCasePage.btnBack` | Back button |
| `BusinessCasePage.btnCancelBack` | Cancel navigation back button |

---

## 🔗 Related Resources
* [RF12 — Business Case](RF12)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
