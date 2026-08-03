# RF12 - Business Case Tests

This page documents the automated test scenarios implemented for **RF12 — Business Case**.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create a Business Case for a New Project
Validates that the business case form can be initially saved correctly when all mandatory fields are provided.

* **Scenario Code:** `@BusinessCaseScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create a Business Case for a new project (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "BusinessCaseTest"
    And the user opens the last created project
    And the user navigates to the Business Case phase
    And the user confirms the toolbox if present
    And the user types "The company currently faces high storage costs due to the lack of an efficient inventory management system." on rich editor "BusinessCasePage.txtSituationAnalysis"
    And the user types "Implementation of a new inventory management system to improve efficiency and reduce operational costs." on rich editor "BusinessCasePage.txtRecommendation"
    And the user clicks on "BusinessCasePage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | success_toast                    |
      | Portuguese | Business case criado com sucesso |
      | English    | created successfully             |
  ```

---

### 2. Update an Existing Business Case
Validates that modifying an already saved Business Case triggers the correct update toast.

* **Scenario Code:** `@BusinessCaseScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Edit an existing Business Case and save changes (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user types timestamped text "Updated situation analysis: the company faces increasing storage costs." on rich editor "BusinessCasePage.txtSituationAnalysis"
    And the user clicks on "BusinessCasePage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                        |
      | Portuguese | Business case atualizado com sucesso |
      | English    | updated successfully                 |
  ```

---

### 3. Fail to Save Business Case Without Mandatory Fields
Ensures that clearing a mandatory field prevents submission.

* **Scenario Code:** `@BusinessCaseScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save Business Case with a mandatory RichEditor empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clears rich editor "<field>"
    And the user clicks on "BusinessCasePage.btnSave"
    Then the system verifies that the text "<error_message>" is visible
    And the user closes the browser

    Examples:
      | locale     | field                                 | error_message                                    |
      | Portuguese | BusinessCasePage.txtSituationAnalysis | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | BusinessCasePage.txtSituationAnalysis | This field must contain at least 1 character(s)  |
  ```

---

### 4. Reset Business Case Form
Validates that modifying fields and pressing Reset discards the unsaved changes and restores the last saved values.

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

### 5. Navigating Back with Unsaved Changes
Ensures that trying to navigate back with unsaved changes in the Business Case triggers a discard warning.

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

### 6. Create and Delete an Opportunity
Validates the full CRUD lifecycle of an Opportunity item under the Opportunities tab.

* **Scenario Code:** `@BusinessCaseScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete an Opportunity in the Business Case (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    And the user clicks on "BusinessCasePage.btnCreateOpportunity"
    And the user puts "Falta de sistema eficiente de gerenciamento causando excesso." on "BusinessCasePage.txtOpportunityDescription"
    And the user puts "Reduzir custos de armazenamento em 15%." on "BusinessCasePage.txtOpportunityGoals"
    And the user puts "Melhoria na rotatividade de estoque." on "BusinessCasePage.txtOpportunityExpectedResults"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnConfirmDeleteOpportunity"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | create_toast                    | delete_toast         |
      | Portuguese | Oportunidade criada com sucesso | opportunity.deleted  |
      | English    | created successfully            | deleted successfully |
  ```

---

### 6b. Edit an Existing Opportunity
Checks editing an Opportunity item under the Opportunities tab.

* **Scenario Code:** `@BusinessCaseScenery06b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Edit an existing Opportunity in the Business Case (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    When the user clicks on "BusinessCasePage.btnEditFirstOpportunity"
    And the user puts "Meta atualizada: Reduzir custos de armazenamento em 25%." on "BusinessCasePage.txtOpportunityGoals"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                        |
      | Portuguese | Oportunidade atualizada com sucesso |
      | English    | updated successfully                |
  ```

---

### 7. Add Two Opportunities Consecutively
Ensures that checking the "Keep Modal Open" checkbox allows creating multiple opportunities sequentially without closing the modal.

* **Scenario Code:** `@BusinessCaseScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Add two Opportunities consecutively using the Keep Modal Open checkbox (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    And the user clicks on "BusinessCasePage.btnCreateOpportunity"
    And the user clicks on "BusinessCasePage.chkKeepModalOpen"
    And the user puts "Primeira oportunidade: otimização de processos internos." on "BusinessCasePage.txtOpportunityDescription"
    And the user puts "Reduzir tempo de ciclo em 20%." on "BusinessCasePage.txtOpportunityGoals"
    And the user puts "Maior eficiência operacional e redução de retrabalho." on "BusinessCasePage.txtOpportunityExpectedResults"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "<create_toast>" is visible
    When the user puts "Segunda oportunidade: automação de relatórios gerenciais." on "BusinessCasePage.txtOpportunityDescription"
    And the user puts "Economizar 10 horas semanais de trabalho manual." on "BusinessCasePage.txtOpportunityGoals"
    And the user puts "Decisões mais rápidas baseadas em dados atualizados." on "BusinessCasePage.txtOpportunityExpectedResults"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "<create_toast>" is visible
    # Clean up both created opportunities
    And the user clicks on "BusinessCasePage.btnCloseOpportunityModal"
    When the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnConfirmDeleteOpportunity"
    Then the system verifies that the text "<delete_toast>" is visible
    When the user clicks on "BusinessCasePage.btnDeleteFirstOpportunity"
    And the user clicks on "BusinessCasePage.btnConfirmDeleteOpportunity"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | create_toast                    | delete_toast         |
      | Portuguese | Oportunidade criada com sucesso | opportunity.deleted  |
      | English    | created successfully            | deleted successfully |
  ```

---

### 8. Fail to Add Opportunity with Empty Fields
Verifies that validation errors are thrown when mandatory text fields are missing in the Opportunity modal.

* **Scenario Code:** `@BusinessCaseScenery08`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to add an Opportunity with mandatory text fields empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Business Case phase
    And the user clicks on "BusinessCasePage.btnOportunidadesTab"
    And the user clicks on "BusinessCasePage.btnCreateOpportunity"
    And the user clicks on "BusinessCasePage.btnSaveOpportunity"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error                                 |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | This field must contain at least 1 character(s)  |
  ```

---

### 9. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only text editors on both tabs.

* **Scenario Code:** `@BusinessCaseScenery09`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Business Case as a read-only stakeholder — both tabs are locked
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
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

### 10. Submit Feedback as a Professor
Verifies the UC70 global feedback functionality by simulating a Professor account viewing a record, filling out comments, rating with stars, and submitting the feedback successfully.

* **Scenario Code:** `@BusinessCaseScenery10`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Business Case phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great business case! " on rich editor "FeedbackComponent.txtComments"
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
* [UC12 - Business Case](UC12)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
