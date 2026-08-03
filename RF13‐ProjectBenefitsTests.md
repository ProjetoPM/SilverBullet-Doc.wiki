# RF13 - Project Benefits Tests

This page documents the automated test scenarios implemented for **RF13 — Project Benefits**.

These tests validate a 1:N list-based module.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Project Benefit
Validates the standard entity creation flow and uses self-cleaning commands to delete the record in both locales.

* **Scenario Code:** `@ProjectBenefitsScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and Delete a Project Benefit (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnCreate"
    And the user types "Increase in Operational Efficiency" on rich editor "ProjectBenefitsPage.txtBenefitName"
    And the user types "Relates to the strategic objective of improving operational efficiency." on rich editor "ProjectBenefitsPage.txtStrategicAlignment"
    And the user types "Benefits expected within 6 months after implementation." on rich editor "ProjectBenefitsPage.txtRealizationSchedule"
    And the user types "Reduction in operational costs by 20%." on rich editor "ProjectBenefitsPage.txtIndicators"
    And the user clicks on "ProjectBenefitsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "ProjectBenefitsPage.btnDeleteLastBenefit"
    And the user clicks on "ProjectBenefitsPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | create_toast                                            | delete_toast |
      | Portuguese | Plano de gerenciamento de benefícios criado com sucesso | deleted      |
      | English    | created successfully                                    | deleted      |
  ```

---

### 2. Edit an Existing Project Benefit
Validates updating an existing record, using a timestamped text insertion to guarantee the update registers.

* **Scenario Code:** `@ProjectBenefitsScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Edit an existing Project Benefit and save changes (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnEditFirstBenefit"
    And the user types timestamped text "Updated: cost reduction by 25% and team productivity improved." on rich editor "ProjectBenefitsPage.txtIndicators"
    And the user clicks on "ProjectBenefitsPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast           |
      | Portuguese | atualizado com sucesso |
      | English    | updated successfully   |
  ```

---


### 4. Validation Rules
Checks that submitting an empty form generates validation warnings.

* **Scenario Code:** `@ProjectBenefitsScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save a Project Benefit with mandatory fields empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnCreate"
    And the user clicks on "ProjectBenefitsPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error                                 |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | This field must contain at least 1 character(s)  |
  ```

---

### 5. Reset Project Benefit
Verifies the Reset button restores the previously saved values of the form without navigating away or showing confirmation modals.

* **Scenario Code:** `@ProjectBenefitsScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset Project Benefit form restores last saved values
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnEditFirstBenefit"
    And the user clears rich editor "ProjectBenefitsPage.txtStrategicAlignment"
    And the user clicks on "ProjectBenefitsPage.btnReset"
    Then the system verifies that the text "Reference content for verifying the reset" is visible
    And the user closes the browser
  ```

---

### 6. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only text editors.

* **Scenario Code:** `@ProjectBenefitsScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Project Benefits as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnViewFirstBenefit"
    Then the system verifies that the element "ProjectBenefitsPage.btnSave" is disabled
    And the system verifies that the rich editor "ProjectBenefitsPage.txtStrategicAlignment" is read-only
    And the user closes the browser
  ```

---

### 7. Submit Feedback as a Professor
Verifies the UC70 global feedback functionality by simulating a Professor account viewing a record, filling out a rich text comment, interacting with the 5-star evaluation component, and submitting the feedback successfully.

* **Scenario Code:** `@ProjectBenefitsScenery07`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Project Benefits phase
    And the user clicks on "ProjectBenefitsPage.btnViewFirstBenefit"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great project benefits! " on rich editor "FeedbackComponent.txtComments"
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
* [UC13 - Project Benefits](UC13)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
