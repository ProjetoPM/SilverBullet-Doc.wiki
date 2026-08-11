# RF15 - Stakeholder Register Tests

This document outlines the behavior-driven development (BDD) test scenarios for the Stakeholder Register feature, verifying stakeholder creation, editing, validation, reset, read-only permissions, engagement navigation, and professor feedback according to the business rules.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Register a Stakeholder with Default Type and Role

Verifies the creation of a new stakeholder with default Internal type and Authorizer role, ensuring the success toast displays in both locales, followed by record cleanup.

* **Scenario Code:** `@StakeholderScenery01`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery01 @KnownBug
  Scenario Outline: Register a stakeholder with default Type and Role (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "<stakeholder_name>" on "StakeholderPage.txtNome"
    And the user puts "<responsibility_text>" on "StakeholderPage.txtResponsabilidade"
    And the user puts "<email_address>" on "StakeholderPage.txtEmail"
    And the user types "<expectations_text>" on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    # Clean up — return to the list and delete the record just created
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnDeleteLastStakeholder"
    And the user clicks on "StakeholderPage.btnConfirmDeleteStakeholder"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | stakeholder_name | responsibility_text          | email_address            | expectations_text                          | success_toast                        | delete_toast                           |
      | Portuguese | SC01Stakeholder  | Main responsibility for SC01 | sc01@stakeholdertest.com | Expects project to be delivered on time.   | Parte interessada criada com sucesso | Parte interessada deletada com sucesso |
      | English    | SC01Stakeholder  | Main responsibility for SC01 | sc01@stakeholdertest.com | Expects project to be delivered on time.   | Stakeholder created successfully     | Stakeholder deleted successfully       |
```

---

### 2. Register a Stakeholder with Type = External

Tests registering an external stakeholder by selecting "Externo" from the type dropdown, verifying success toast notification and performing cleanup.

* **Scenario Code:** `@StakeholderScenery02`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery02 @KnownBug
  Scenario Outline: Register a stakeholder with Type = External (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "<stakeholder_name>" on "StakeholderPage.txtNome"
    And the user clicks on "StakeholderPage.btnTipoDropdown"
    And the user clicks on "StakeholderPage.optTipoExterno"
    And the user puts "<responsibility_text>" on "StakeholderPage.txtResponsabilidade"
    And the user puts "<email_address>" on "StakeholderPage.txtEmail"
    And the user types "<expectations_text>" on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    # Clean up
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnDeleteLastStakeholder"
    And the user clicks on "StakeholderPage.btnConfirmDeleteStakeholder"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | stakeholder_name        | responsibility_text             | email_address            | expectations_text                  | success_toast                        | delete_toast                           |
      | Portuguese | SC02ExternalStakeholder | External advisor responsibility | sc02@stakeholdertest.com | Expects transparent communication. | Parte interessada criada com sucesso | Parte interessada deletada com sucesso |
      | English    | SC02ExternalStakeholder | External advisor responsibility | sc02@stakeholdertest.com | Expects transparent communication. | Stakeholder created successfully     | Stakeholder deleted successfully       |
```

---

### 3. Register a Stakeholder with a Non-Default Role

Verifies stakeholder creation when selecting a non-default role (Project Manager) from the function dropdown.

* **Scenario Code:** `@StakeholderScenery03`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery03 @KnownBug
  Scenario Outline: Register a stakeholder with a non-default Role (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.chkDontRedirect"
    And the user puts "<stakeholder_name>" on "StakeholderPage.txtNome"
    And the user clicks on "StakeholderPage.btnFuncaoDropdown"
    And the user clicks on "StakeholderPage.optGerenteProjeto"
    And the user puts "<responsibility_text>" on "StakeholderPage.txtResponsabilidade"
    And the user puts "<email_address>" on "StakeholderPage.txtEmail"
    And the user types "<expectations_text>" on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    # Clean up
    When the user clicks on "StakeholderPage.btnBack"
    And the user clicks on "StakeholderPage.btnDeleteLastStakeholder"
    And the user clicks on "StakeholderPage.btnConfirmDeleteStakeholder"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | stakeholder_name       | responsibility_text          | email_address            | expectations_text                | success_toast                        | delete_toast                           |
      | Portuguese | SC03ManagerStakeholder | Overall project coordination | sc03@stakeholdertest.com | Expects alignment with all teams. | Parte interessada criada com sucesso | Parte interessada deletada com sucesso |
      | English    | SC03ManagerStakeholder | Overall project coordination | sc03@stakeholdertest.com | Expects alignment with all teams. | Stakeholder created successfully     | Stakeholder deleted successfully       |
```

---

### 4. Fail to Register a Stakeholder with an Already Registered Email

Validates that attempting to register a stakeholder with a previously registered email address fails and displays a duplicate error toast.

* **Scenario Code:** `@StakeholderScenery04`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery04
  Scenario Outline: Fail to register a stakeholder with an already registered email (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user puts "<stakeholder_name>" on "StakeholderPage.txtNome"
    And the user puts "<responsibility_text>" on "StakeholderPage.txtResponsabilidade"
    # teste@teste.com is permanently registered — guarantees the duplicate error fires
    And the user puts "<registered_email>" on "StakeholderPage.txtEmail"
    And the user types "<expectations_text>" on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<duplicate_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | stakeholder_name     | responsibility_text | registered_email | expectations_text | duplicate_error                  |
      | Portuguese | DuplicateStakeholder | Any responsibility  | teste@teste.com  | Any expectation.  | Essa parte interessada já existe |
      | English    | DuplicateStakeholder | Any responsibility  | teste@teste.com  | Any expectation.  | This stakeholder already exists  |
```

---

### 5. Fail to Register a Stakeholder with All Fields Empty

Ensures that attempting to submit an empty stakeholder form triggers mandatory field validation error messages.

* **Scenario Code:** `@StakeholderScenery05`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery05
  Scenario Outline: Fail to register a stakeholder with all fields empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error |
      | Portuguese | Obrigatório      |
      | English    | Required         |
```

---

### 6. Reset Clears All Filled Form Fields Without Confirmation

Checks that clicking the "Reset" button clears all input fields instantly without displaying a confirmation modal.

* **Scenario Code:** `@StakeholderScenery06`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery06
  Scenario: Reset clears all filled form fields without confirmation
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    And the user puts "ResetStakeholder" on "StakeholderPage.txtNome"
    And the user puts "Temporary responsibility" on "StakeholderPage.txtResponsabilidade"
    When the user clicks on "StakeholderPage.btnReset"
    Then the system verifies that the text "ResetStakeholder" is not visible
    And the user closes the browser
```

---

### 7. Edit an Existing Stakeholder Successfully

Tests updating an existing stakeholder record within `ProjectForTests` and verifying the update confirmation toast.

* **Scenario Code:** `@StakeholderScenery07`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery07
  Scenario Outline: Edit an existing stakeholder successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnEditFirst"
    And the user clears rich editor "StakeholderPage.txtExpectativas"
    And the user types timestamped text "<updated_expectations>" on rich editor "StakeholderPage.txtExpectativas"
    And the user clicks on "StakeholderPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | updated_expectations                             | update_toast                            |
      | Portuguese | Expectativas atualizadas com foco na entrega.   | Parte interessada atualizada com sucesso|
      | English    | Updated expectations focusing on key milestones. | Stakeholder updated successfully        |
```

---

### 8. View Registered Stakeholders List When Creating a New Stakeholder

Verifies the functionality of the "View Registered Stakeholders" modal inside the new stakeholder form.

* **Scenario Code:** `@StakeholderScenery08`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery08 @KnownBug
  Scenario: View Registered Stakeholders list when creating a new stakeholder
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user confirms the toolbox if present
    And the user clicks on "StakeholderPage.btnNewStakeholder"
    When the user clicks on "StakeholderPage.btnViewRegistered"
    # Bug: the modal opens but the list inside is empty even with registered stakeholders
    Then the system verifies that the text "Teststakeholder" is visible
    And the user closes the browser
```

---

### 9. View Stakeholder Register as a Read-Only Stakeholder

Confirms that a user logged in as a Stakeholder can view records in read-only mode, with the Save button disabled.

* **Scenario Code:** `@StakeholderScenery09`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery09
  Scenario: View Stakeholder Register as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnViewFirst"
    Then the system verifies that the element "StakeholderPage.btnSave" is disabled
    And the system verifies that the rich editor "StakeholderPage.txtExpectativas" is read-only
    And the user closes the browser
```

---

### 10. Navigate to Stakeholder Engagement Chart via Engagement Button

Validates navigating to the Stakeholder Engagement page directly from the row action icon on the list table.

* **Scenario Code:** `@StakeholderScenery10`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery10
  Scenario Outline: Navigate to Stakeholder Engagement chart via engagement button (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnEngagementFirst"
    Then the system verifies that the text "<engagement_header>" is visible
    And the user closes the browser

    Examples:
      | locale     | engagement_header |
      | Portuguese | Engajamento       |
      | English    | Engagement        |
```

---

### 11. Submit Evaluation Feedback as a Professor on Stakeholder Record

Verifies that a Professor can access a stakeholder record in read-only mode, open the feedback modal, and submit an evaluation.

* **Scenario Code:** `@StakeholderScenery11`
* **Gherkin Syntax:**
```gherkin
  @StakeholderScenery11
  Scenario Outline: Submit Evaluation Feedback as a Professor on Stakeholder record (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Stakeholder Register phase
    And the user clicks on "StakeholderPage.btnViewFirst"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "<feedback_comment>" on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar4"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_comment                       | feedback_toast                  |
      | Portuguese | Registro de partes interessadas bom!   | Feedback atualizado com sucesso |
      | English    | Great stakeholder register input!      | Feedback updated successfully   |
```

---

## 🔗 Related Resources
* [UC15 - Stakeholder Register](UC15)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
