# RF44 - Quality Reports

This document outlines the behavior-driven development (BDD) test scenarios for the Quality Reports feature, verifying the creation, updating, deletion, and validation flows according to the business rules.

## 📋 Scenarios and Gherkin Specifications

### 01. Create Quality Report successfully
Verifies the happy path for creating a new Quality Report, filling all mandatory fields, verifying the success toast, and then cleaning up the created data.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
    @QualityReportsScenery01 @KnownBug
  # Toasts for creation and deletion are not set up yet
  Scenario Outline: Create Quality Report successfully (<locale>)
    Given the user switches the application language to "<locale>"
    When the user navigates to the Quality Reports phase of the last created project
    And the user clicks on "QualityReportsPage.btnNewQualityReport"
    And the user selects tag option "Audit" on field "QualityReportsPage.txtType"
    And the user types "10" into date segment "QualityReportsPage.txtDateSegment"
    And the user selects the first option on tag field "QualityReportsPage.txtDeliveries"
    And the user selects tag option "Backend" on field "QualityReportsPage.txtImpactedAreas"
    And the user types "Found multiple memory leaks" on rich editor "QualityReportsPage.txtDescription"
    And the user types "Add static analysis" on rich editor "QualityReportsPage.txtImprovements"
    And the user types "Refactored parsing module" on rich editor "QualityReportsPage.txtCorrections"
    And the user types "Will schedule another review" on rich editor "QualityReportsPage.txtManagersOpinion"
    And the user types timestamped text "Quality is acceptable" on rich editor "QualityReportsPage.txtConclusion"
    And the user clicks on "QualityReportsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user goes back to the home page
    And the user clicks on "QualityReportsPage.btnDeleteFirst"
    And the user clicks on "QualityReportsPage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible

    Examples:
      | locale     | create_toast                               | delete_toast                                 |
      | English    | Quality report created successfully.       | Quality report deleted successfully.         |
      | Portuguese | Relatório de qualidade criado com sucesso. | Relatório de qualidade deletado com sucesso. |
```

---

### 02. Verify Mandatory Fields
Ensures the system properly prevents submission and highlights required fields when attempting to save an empty Quality Report.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
  @QualityReportsScenery02
  Scenario Outline: Verify Mandatory Fields (<locale>)
    Given the user switches the application language to "<locale>"
    When the user navigates to the Quality Reports phase of the last created project
    And the user clicks on "QualityReportsPage.btnNewQualityReport"
    And the user clicks on "QualityReportsPage.btnSave"
    Then the system verifies that the text "<mandatory_error>" is visible

    Examples:
      | locale     | mandatory_error |
      | English    | Required        |
      | Portuguese | Obrigatório     |
```

---

### 03. Verify Reset Button
Checks if the 'Reset' button functions correctly by clearing all input data from the form without displaying a modal or submitting the report.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
  @QualityReportsScenery03
  Scenario: Verify Reset Button
    Given the user switches the application language to "English"
    When the user navigates to the Quality Reports phase of the last created project
    And the user clicks on "QualityReportsPage.btnNewQualityReport"
    And the user types "Code review revealed multiple memory leaks" on rich editor "QualityReportsPage.txtDescription"
    And the user clicks on "QualityReportsPage.btnReset"
    Then the system verifies that the text "Code review revealed multiple memory leaks" is not visible
```

---

### 04. Edit Quality Report successfully
Tests the update flow by modifying an existing Quality Report within the persistent `ProjectForTests` project and verifying the success message.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
  @QualityReportsScenery04 @KnownBug
  # Toasts for updating are not set up yet
  Scenario Outline: Edit Quality Report successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Quality Reports phase
    And the user clicks on "QualityReportsPage.btnEditFirst"
    And the user clears rich editor "QualityReportsPage.txtConclusion"
    And the user types timestamped text "Updated conclusion text" on rich editor "QualityReportsPage.txtConclusion"
    And the user clicks on "QualityReportsPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible

    Examples:
      | locale     | update_toast                                   |
      | English    | Quality report updated successfully.           |
      | Portuguese | Relatório de qualidade atualizado com sucesso. |
```

---

### 05. Read-only View for Stakeholders
Confirms that Stakeholders can only view the Quality Report in read-only mode and cannot edit or save changes.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
  @QualityReportsScenery05
  Scenario: Read-only View for Stakeholders
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user switches the application language to "English"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Quality Reports phase
    And the user clicks on "QualityReportsPage.btnViewFirst"
    Then the system verifies that the rich editor "QualityReportsPage.txtDescription" is read-only
    And the system verifies that the element "QualityReportsPage.btnSave" is disabled
```

---

### 06. Read-only View for Sponsors
Confirms that Sponsors have restricted read-only access similar to Stakeholders for Quality Reports.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
  @QualityReportsScenery06
  Scenario: Read-only View for Sponsors
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user switches the application language to "English"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Quality Reports phase
    And the user clicks on "QualityReportsPage.btnViewFirst"
    Then the system verifies that the rich editor "QualityReportsPage.txtDescription" is read-only
    And the system verifies that the element "QualityReportsPage.btnSave" is disabled
```

---

### 07. Verify Evaluation and Feedbacks by Professor
Validates that a user with the Professor role can access a report in read-only mode and submit evaluation feedback successfully.
* **Scenario Code:** `@RF44`
* **Gherkin Syntax:**
```gherkin
  @QualityReportsScenery07 @KnownBug
  # Toasts for evaluation feedback are not set up yet
  Scenario Outline: Verify Evaluation and Feedbacks by Professor (<locale>)
    When the user logs out
    And the user puts credentials for user "testestakeholder" with password "testestakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Quality Reports phase
    And the user clicks on "QualityReportsPage.btnViewFirst"
    And the user clicks on "QualityReportsPage.btnFeedback"
    And the user clears rich editor "QualityReportsPage.txtFeedback"
    And the user types timestamped text "Reviewed Quality Report" on rich editor "QualityReportsPage.txtFeedback"
    And the user clicks on "QualityReportsPage.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible

    Examples:
      | locale     | feedback_toast                 |
      | English    | Feedback created successfully. |
      | Portuguese | Feedback criado com sucesso.   |
```

## 🔗 Related Resources
* [UC44 - Quality Report](UC44)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
