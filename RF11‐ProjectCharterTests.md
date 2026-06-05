# RF11 - Project Charter Tests

This page documents the automated test scenarios implemented for **UC11 — Project Charter**.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Save Project Charter Successfully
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
    And the user selects tag option "Testestakeholder" on field "ProjectCharterPage.txtSponsor"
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

### 2. Fail to Save Project Charter Without Mandatory Fields
Ensures that clearing mandatory fields prevents submission and displays the expected generic character-limit validation errors.

* **Scenario Code:** `@ProjectCharterScenery02`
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

### 3. Reset Project Charter Form
Validates that modifying fields and pressing Reset discards the unsaved changes and restores the last persisted values without any confirmation modals.

* **Scenario Code:** `@ProjectCharterScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset Project Charter discards unsaved changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ProjectCharterPage.btnRemoveSponsor"
    And the user clicks on "ProjectCharterPage.btnReset"
    Then the system verifies that the text "Testestakeholder" is visible
    And the user closes the browser
  ```

---

## 🔗 Related Resources
* [UC11 - Project Charter](UC11.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)