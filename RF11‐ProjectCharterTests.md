# RF11 - Project Charter Tests

This page documents the automated test scenarios implemented for **RF11 — Project Charter**.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Project Charter for a New Project
Validates that the project charter form saves correctly when all mandatory fields are provided. It uses timestamped strings to ensure the update triggers a success toast in both locales.

* **Scenario Code:** `@ProjectCharterScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a Project Charter for a new project (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "CharterTest"
    And the user opens the last created project
    And the user registers the default stakeholders
    And the user navigates to the Project Charter phase of the last created project
    And the user confirms the toolbox if present
    And the user types "The project aims to reduce operational costs by 20%." on rich editor "ProjectCharterPage.txtPurpose"
    And the user selects tag option "Testprofessor" on field "ProjectCharterPage.txtSponsor"
    And the user selects tag option "Teste" on field "ProjectCharterPage.txtProjectManager"
    And the user types "Increase efficiency by 15% within 6 months." on rich editor "ProjectCharterPage.txtMeasurableObjectives"
    And the user types "The system must support 1000 simultaneous users." on rich editor "ProjectCharterPage.txtHighLevelRequirements"
    And the user types "Risk of budget overrun due to exchange rate fluctuation." on rich editor "ProjectCharterPage.txtOverallRisk"
    And the user types "Milestone 1 - Prototype ready on 06/30. Milestone 2 - Go-live on 09/30." on rich editor "ProjectCharterPage.txtRoadmap"
    And the user types "The project includes software development but excludes hardware procurement." on rich editor "ProjectCharterPage.txtHighLevelDescription"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | success_toast      |
      | Portuguese | criado com sucesso |
      | English    | created successfully |
  ```

---

### 2. Edit an Existing Project Charter
Validates that modifying an already saved Project Charter saves changes correctly.

* **Scenario Code:** `@ProjectCharterScenery02`
* **Gherkin Syntax:**
  ```gherkin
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
      | locale     | update_toast                              |
      | Portuguese | Termo de abertura atualizado com sucesso  |
      | English    | updated successfully                      |
  ```

---

### 3. Fail to Save Project Charter with Empty Mandatory Field
Ensures that clearing mandatory fields prevents submission and displays the expected validation errors.

* **Scenario Code:** `@ProjectCharterScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to save Project Charter with a mandatory RichEditor field empty (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user clears rich editor "ProjectCharterPage.txtPurpose"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | validation_error                                 |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) |
      | English    | This field must contain at least 1 character(s)  |
  ```

---

### 4. Reset Project Charter Form
Validates that modifying fields and pressing Reset discards the unsaved changes and restores the last persisted values.

* **Scenario Code:** `@ProjectCharterScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset Project Charter discards unsaved changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ProjectCharterPage.btnRemoveSponsor"
    And the user clicks on "ProjectCharterPage.btnReset"
    Then the system verifies that the text "Testprofessor" is visible
    And the user closes the browser
  ```

---

### 5. Read-Only State for Restricted Users
Verifies that users with restricted permission levels (like "teststakeholder") see a disabled save button and read-only UI components.

* **Scenario Code:** `@ProjectCharterScenery05`
* **Gherkin Syntax:**
  ```gherkin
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
Verifies the global feedback functionality by simulating a Professor account viewing a record, filling out a rich text comment, interacting with the 5-star evaluation component, and submitting the feedback successfully.

* **Scenario Code:** `@ProjectCharterScenery06`
* **Gherkin Syntax:**
  ```gherkin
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
      | locale     | feedback_toast                |
      | Portuguese | sucesso                       |
      | English    | Feedback updated successfully |
  ```

---

## 🔗 Related Resources
* [UC11 - Project Charter](UC11)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)