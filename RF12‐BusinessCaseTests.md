# RF12 - Business Case Tests

This page documents the automated test scenarios implemented for **UC12 — Business Case**.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Save Business Case Successfully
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
Ensures that clearing a mandatory field prevents submission. This scenario uses deduplication: testing a single representative empty field in both languages to verify the UI without redundant executions.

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
Validates that modifying fields and pressing Reset discards the unsaved changes and restores the last persisted values.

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

## 🔗 Related Resources
* [UC12 - Business Case](UC12.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)
