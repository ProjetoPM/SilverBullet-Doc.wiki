# RF11 - Project Charter Tests

This page documents the automated test scenarios implemented for **RF11 — Project Charter**, covering creation, editing, mandatory field validation, reset behavior, read-only access, and professor feedback submission.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Project Charter for a New Project

Validates that the Project Charter form saves correctly when all mandatory fields are provided. All typed text values are declared as locale-specific Examples columns, making the test data self-documenting in both Portuguese and English.

* **Scenario Code:** `@ProjectCharterScenery01`
* **Gherkin Syntax:**
```gherkin
  @ProjectCharterScenery01
  Scenario Outline: Create and delete a Project Charter for a new project (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "CharterTest"
    And the user opens the last created project
    And the user registers the default stakeholders
    And the user opens the last created project
    And the user navigates to the Project Charter phase of the last created project
    And the user confirms the toolbox if present
    And the user types "<purpose_text>" on rich editor "ProjectCharterPage.txtPurpose"
    And the user selects tag option "<sponsor_name>" on field "ProjectCharterPage.txtSponsor"
    And the user selects tag option "<manager_name>" on field "ProjectCharterPage.txtProjectManager"
    And the user types "<objectives_text>" on rich editor "ProjectCharterPage.txtMeasurableObjectives"
    And the user types "<requirements_text>" on rich editor "ProjectCharterPage.txtHighLevelRequirements"
    And the user types "<risk_text>" on rich editor "ProjectCharterPage.txtOverallRisk"
    And the user types "<roadmap_text>" on rich editor "ProjectCharterPage.txtRoadmap"
    And the user types "<description_text>" on rich editor "ProjectCharterPage.txtHighLevelDescription"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | purpose_text                                          | sponsor_name    | manager_name | objectives_text                             | requirements_text                                  | risk_text                                                | roadmap_text                                                             | description_text                                                               | success_toast                        |
      | Portuguese | O projeto visa reduzir os custos operacionais em 20%. | Teststakeholder | Teste        | Aumentar a eficiência em 15% em 6 meses.    | O sistema deve suportar 1000 usuários simultâneos. | Risco de estouro de orçamento por variação cambial.      | Marco 1 - Protótipo pronto em 30/06. Marco 2 - Go-live em 30/09.        | O projeto inclui desenvolvimento de software, excluindo aquisição de hardware. | Termo de abertura criado com sucesso |
      | English    | The project aims to reduce operational costs by 20%.  | Teststakeholder | Teste        | Increase efficiency by 15% within 6 months. | The system must support 1000 simultaneous users.   | Risk of budget overrun due to exchange rate fluctuation. | Milestone 1 - Prototype ready on 06/30. Milestone 2 - Go-live on 09/30. | The project includes software development but excludes hardware procurement.   | Project charter created successfully |
```

---

### 2. Edit an Existing Project Charter

Validates that modifying an already saved Project Charter and saving changes correctly triggers the update toast in both locales. Uses timestamped text to guarantee a unique change is detected.

* **Scenario Code:** `@ProjectCharterScenery02`
* **Gherkin Syntax:**
```gherkin
  @ProjectCharterScenery02
  Scenario Outline: Edit an existing Project Charter and save changes (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user types timestamped text "Updated purpose: streamline cross-departmental workflow efficiency." on rich editor "ProjectCharterPage.txtPurpose"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                             |
      | Portuguese | Termo de abertura atualizado com sucesso |
      | English    | Project charter updated successfully     |
```

---

### 3. Fail to Save Project Charter with Empty Mandatory Field

Ensures that clearing a mandatory RichEditor field prevents submission and displays the expected validation error in both locales.

* **Scenario Code:** `@ProjectCharterScenery03`
* **Gherkin Syntax:**
```gherkin
  @ProjectCharterScenery03
  Scenario Outline: Fail to save Project Charter with a mandatory RichEditor field empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user clears rich editor "ProjectCharterPage.txtPurpose"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error |
      | Portuguese | Obrigatório      |
      | English    | Required         |
```

---

### 4. Reset Project Charter Discards Unsaved Changes

Validates that modifying fields and pressing Reset discards the unsaved changes and restores the last persisted values without displaying a confirmation modal.

* **Scenario Code:** `@ProjectCharterScenery04`
* **Gherkin Syntax:**
```gherkin
  @ProjectCharterScenery04
  Scenario: Reset Project Charter discards unsaved changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ProjectCharterPage.btnRemoveSponsor"
    And the user clicks on "ProjectCharterPage.btnReset"
    Then the system verifies that the text "Teststakeholder" is visible
    And the user closes the browser
```

---

### 5. Read-Only State for Stakeholder

Verifies that users with the Stakeholder role see a disabled Save button and read-only rich editor components, preventing any modifications to the document.

* **Scenario Code:** `@ProjectCharterScenery05`
* **Gherkin Syntax:**
```gherkin
  @ProjectCharterScenery05
  Scenario: View Project Charter as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    Then the system verifies that the element "ProjectCharterPage.btnSave" is disabled
    And the system verifies that the rich editor "ProjectCharterPage.txtPurpose" is read-only
    And the user closes the browser
```

---

### 6. Submit Feedback as a Professor

Verifies the global feedback functionality by simulating a Professor account viewing the Project Charter, filling out a timestamped rich text comment, interacting with the 5-star evaluation, and submitting feedback successfully.

* **Scenario Code:** `@ProjectCharterScenery06`
* **Gherkin Syntax:**
```gherkin
  @ProjectCharterScenery06
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great charter! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar4"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

---

## 🔗 Related Resources
* [UC11 - Project Charter](UC11)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)