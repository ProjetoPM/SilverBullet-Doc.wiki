# RF23 - Work Breakdown Structure Tests

This page documents the automated test scenarios implemented for **RF23 — Work Breakdown Structure**.

These tests validate the management of Work Breakdown Structure activities, interactive tree chart interactions, and proper read-only behaviors for non-manager roles within the Planning phase.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create an Activity via WBS successfully
Validates the successful creation of an activity using the WBS simplified modal. Features timestamped project creation and cleanup.

* **Scenario Code:** `@WBSScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create an Activity via WBS successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "WBSTest"
    And the user opens the last created project
    When the user navigates to the Work Breakdown Structure phase
    And the user clicks on "WorkBreakdownStructurePage.btnNewActivitySimplified"
    And the user puts "Activity #01" on "WorkBreakdownStructurePage.txtName"
    And the user puts "Description of Activity 1" on "WorkBreakdownStructurePage.txtDescription"
    And the user clicks on "WorkBreakdownStructurePage.txtEstimatedStartDateDaySegment"
    And the user puts "10/10/2026" on "WorkBreakdownStructurePage.txtEstimatedStartDate"
    And the user clicks on "WorkBreakdownStructurePage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | create_toast |
      | Portuguese | sucesso      |
      | English    | successfully |
  ```

---

### 2. Use Keep Modal Open toggle for continuous creation
Verify that selecting the "Keep modal open" toggle allows the user to create multiple activities sequentially without the modal closing.

* **Scenario Code:** `@WBSScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Use Keep Modal Open toggle for continuous creation (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "WBSModal"
    And the user opens the last created project
    When the user navigates to the Work Breakdown Structure phase
    And the user clicks on "WorkBreakdownStructurePage.btnNewActivitySimplified"
    And the user clicks on "WorkBreakdownStructurePage.chkKeepModalOpen"
    And the user puts "Activity #02" on "WorkBreakdownStructurePage.txtName"
    And the user clicks on "WorkBreakdownStructurePage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user puts "Activity #03" on "WorkBreakdownStructurePage.txtName"
    And the user clicks on "WorkBreakdownStructurePage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | create_toast |
      | Portuguese | sucesso      |
      | English    | successfully |
  ```

---

### 3. Test Reset Button on WBS Modal
Ensure the Reset button correctly clears the form fields and triggers required validations upon submission.

* **Scenario Code:** `@WBSScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Test Reset Button on WBS Modal (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "WBSReset"
    And the user opens the last created project
    When the user navigates to the Work Breakdown Structure phase
    And the user clicks on "WorkBreakdownStructurePage.btnNewActivitySimplified"
    And the user puts "Temp Name" on "WorkBreakdownStructurePage.txtName"
    And the user clicks on "WorkBreakdownStructurePage.btnReset"
    And the user clicks on "WorkBreakdownStructurePage.btnSave"
    Then the system verifies that the text "<validation_error>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | validation_error |
      | Portuguese | Obrigatório      |
      | English    | Required         |
  ```

---

### 4. View WBS as a read-only stakeholder
Ensure the system properly restricts creation functionality for users with read-only permissions on the WBS module.

* **Scenario Code:** `@WBSScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View WBS as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Work Breakdown Structure phase
    Then the system verifies that the element "WorkBreakdownStructurePage.btnNewActivitySimplified" is disabled
    And the user closes the browser
  ```

---

### 5. Change Parent Work Package successfully
Ensure the user can nest activities by altering the "Parent Work Package" dropdown in the modal.

* **Scenario Code:** `@WBSScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Change Parent Work Package successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "WBSParentTest"
    And the user opens the last created project
    When the user navigates to the Work Breakdown Structure phase
    And the user clicks on "WorkBreakdownStructurePage.btnNewActivitySimplified"
    And the user puts "Parent Activity" on "WorkBreakdownStructurePage.txtName"
    And the user clicks on "WorkBreakdownStructurePage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user clicks on "WorkBreakdownStructurePage.btnNewActivitySimplified"
    And the user selects "Parent Activity" on dropdown "WorkBreakdownStructurePage.ddlWorkPackage"
    And the user puts "Child Activity" on "WorkBreakdownStructurePage.txtName"
    And the user clicks on "WorkBreakdownStructurePage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | create_toast |
      | Portuguese | sucesso      |
      | English    | successfully |
  ```

---

## 🔗 Related Resources
* [UC23 - Work Breakdown Structure](UC23)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
