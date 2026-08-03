# RF41 - Work Performance Report
This document contains the automated test scenarios for the Work Performance Report feature (UC41). It covers mandatory fields validation, report creation/deletion, immutable record constraints, read-only logic, and academic feedback processing.

## 📋 Scenarios and Gherkin Specifications

### 1. Validate mandatory fields on Work Performance Report
Validates that attempting to save a new performance report without filling any fields displays the required field validation messages.
* **Scenario Code:** @WorkPerformanceReportScenery01
* **Gherkin Syntax:**
```gherkin
  @WorkPerformanceReportScenery01
  Scenario Outline: Validate mandatory fields on Work Performance Report (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Work Performance Report phase
    And the user clicks on "WorkPerformanceReportPage.btnNewPerformanceReport"
    And the user clicks on "WorkPerformanceReportPage.btnSave"
    Then the system verifies that the text "<required_msg>" is visible
    And the user closes the browser

    Examples:
      | locale     | required_msg |
      | Portuguese | Obrigatório  |
      | English    | Required     |
```

---

### 2. Create and Delete Report successfully
Fills all necessary fields including the period boundaries. Clicks the "Fill" action, and verifies if data binds correctly. Includes a workaround manually setting the Activities since the "Fill" action currently fails to populate them. Ultimately creates the report and removes it. Marked as `@KnownBug` due to the fill bug and the multiple-selection logic allowing the same activity across different states.
* **Scenario Code:** @WorkPerformanceReportScenery02
* **Gherkin Syntax:**
```gherkin
  @WorkPerformanceReportScenery02 @KnownBug
  Scenario Outline: Create and Delete Report successfully (<locale>)
    # Known Bug: The "Fill" button does not auto-populate the 3 Activities selections.
    # Known Bug: The same activity can be selected simultaneously in all 3 activity states.
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "PerformanceReportCreateDeleteTest"
    And the user opens the last created project
    When the user navigates to the Work Performance Report phase
    And the user clicks on "WorkPerformanceReportPage.btnNewPerformanceReport"
    And the user types "01012025" into date segment "WorkPerformanceReportPage.txtPeriodStartDateSegment"
    And the user types "12312028" into date segment "WorkPerformanceReportPage.txtPeriodEndDateSegment"
    And the user clicks on "WorkPerformanceReportPage.btnFill"
    And the user selects the first option on tag field "WorkPerformanceReportPage.txtCompletedActivities"
    And the user selects the first option on tag field "WorkPerformanceReportPage.txtActivitiesInProgress"
    And the user selects the first option on tag field "WorkPerformanceReportPage.txtUpcomingActivities"
    And the user types "Overall progress is solid" on rich editor "WorkPerformanceReportPage.txtGeneralComments"
    And the user types "Watch out for delays" on rich editor "WorkPerformanceReportPage.txtPointsOfAttention"
    And the user clicks on "WorkPerformanceReportPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user clicks on "WorkPerformanceReportPage.btnDeleteFirstReport"
    And the user clicks on "WorkPerformanceReportPage.btnConfirmDeleteReport"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | create_toast                                 | delete_toast                                   |
      | Portuguese | Relatório de desempenho criado com sucesso   | Relatório de desempenho removido com sucesso   |
      | English    | Performance report created successfully      | Performance report deleted successfully        |
```

---

### 3. Immutable Record Constraint - View Existing Report
Accesses an already saved record (via the "Eye" icon) as a Project Manager. Validates that the form renders in a strictly read-only mode and expects the Save button to be disabled. Marked as `@KnownBug` because the system erroneously leaves the save button enabled (clicking it returns a 404 error).
* **Scenario Code:** @WorkPerformanceReportScenery03
* **Gherkin Syntax:**
```gherkin
  @WorkPerformanceReportScenery03 @KnownBug
  Scenario: Immutable Record Constraint - View Existing Report
    # Known Bug: The Save button should be disabled in view-only mode, but it is enabled (and returns 404 if clicked).
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Work Performance Report phase
    And the user clicks on "WorkPerformanceReportPage.btnViewFirstReport"
    Then the system verifies that the element "WorkPerformanceReportPage.btnSave" is disabled
    And the system verifies that the rich editor "WorkPerformanceReportPage.txtGeneralComments" is read-only
    And the user closes the browser
```

---

### 4. View Report as a read-only stakeholder
Ensures a stakeholder with read-only permissions observes the same read-only lock properties as an immutable record. Marked as `@KnownBug` due to the same Save button availability bug.
* **Scenario Code:** @WorkPerformanceReportScenery04
* **Gherkin Syntax:**
```gherkin
  @WorkPerformanceReportScenery04 @KnownBug
  Scenario: View Report as a read-only stakeholder
    # Known Bug: The Save button should be disabled in view-only mode, but it is enabled (and returns 404 if clicked).
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Work Performance Report phase
    And the user clicks on "WorkPerformanceReportPage.btnViewFirstReport"
    Then the system verifies that the element "WorkPerformanceReportPage.btnSave" is disabled
    And the system verifies that the rich editor "WorkPerformanceReportPage.txtGeneralComments" is read-only
    And the user closes the browser
```

---

### 5. Submit Feedback on Report as a Professor successfully
Logs in as a Professor, views an existing Work Performance Report, opens the evaluation modal, fills the form, and submits the 5-star feedback successfully.
* **Scenario Code:** @WorkPerformanceReportScenery05
* **Gherkin Syntax:**
```gherkin
  @WorkPerformanceReportScenery05
  Scenario Outline: Submit Feedback on Report as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Work Performance Report phase
    And the user clicks on "WorkPerformanceReportPage.btnViewFirstReport"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great report! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar5"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

---

### 6. Business Rule - Field Locking Mechanism (BR02)
Validates that upon opening a new report form, the multiple-selection tag fields (like Activities and Questions) remain strictly disabled before the required period dates are provided. Marked as `@KnownBug` because the fields are erroneously editable without valid dates.
* **Scenario Code:** @WorkPerformanceReportScenery06
* **Gherkin Syntax:**
```gherkin
  @WorkPerformanceReportScenery06 @KnownBug
  Scenario: Business Rule - Field Locking Mechanism (BR02)
    # Known Bug: The multiple-selection tag fields are currently editable even before providing valid period dates.
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Work Performance Report phase
    And the user clicks on "WorkPerformanceReportPage.btnNewPerformanceReport"
    Then the system verifies that the element "WorkPerformanceReportPage.txtCompletedActivities" is disabled
    And the system verifies that the element "WorkPerformanceReportPage.txtQuestions" is disabled
    And the user closes the browser
```

## 🔗 Related Resources
* [UC41 - Work Performance Report](UC41)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
