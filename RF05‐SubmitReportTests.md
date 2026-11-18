# RF05 - Submit Report Tests

Automated E2E test suite for the **Weekly Report** module, covering the full CRUD lifecycle,
business rule validations (BR01-BR03), permission enforcement, and edge cases identified
during exploratory testing.

---

## Scenarios and Gherkin Specifications

### 1. Create Weekly Report successfully

Tests the happy path for creating a new Weekly Report: selects an open Weekly Evaluation,
fills the Tool Evaluation rich editor, and configures a Process block (Group + Name + Description).
Uses a timestamped project for test isolation to avoid the "already submitted" business rule.
Cleans up by deleting the created project after saving. Verifies the success toast in both languages.

* **Scenario Code:** @WeeklyReportScenery01
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery01
Scenario Outline: Create Weekly Report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user creates a timestamped project "WeeklyReportTest"
  And the user opens the last created project
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects the first option on tag field "WeeklyReportPage.txtWeeklyEvaluation"
  And the user types "The tool is working well overall." on rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "Developed the Project Charter document." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<create_toast>" is visible
  And the user deletes the last created project
  And the user goes back to the home page

  Examples:
    | locale     | create_toast                  |
    | English    | Report sent successfully      |
    | Portuguese | Relatório enviado com sucesso |
```

---

### 2. Verify Mandatory Fields

Attempts to save the form without filling any field. Verifies that the inline validation
message appears in both languages (Required / Obrigatorio).

* **Scenario Code:** @WeeklyReportScenery02
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery02
Scenario Outline: Verify Mandatory Fields (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<mandatory_error>" is visible

  Examples:
    | locale     | mandatory_error |
    | English    | Required        |
    | Portuguese | Obrigatório     |
```

---

### 3. Verify Reset Button

Types text into the Tool Evaluation field, clicks Reset and confirms the reset modal.
Verifies that the typed text disappears after confirmation.

* **Scenario Code:** @WeeklyReportScenery03
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery03
Scenario: Verify Reset Button
  Given the user switches the application language to "English"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user types "This text should be cleared after reset." on rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user clicks on "WeeklyReportPage.btnReset"
  And the user clicks on "WeeklyReportPage.btnConfirmReset"
  Then the system verifies that the text "This text should be cleared after reset." is not visible
```

---

### 4. Edit Weekly Report successfully

Creates a timestamped project, submits a Weekly Report, opens it from the list with the
first row's Edit action, updates the Tool Evaluation field with timestamped text and saves.
Validates the create and update toasts in both languages, then deletes the project. The
scenario creates its own report because the seed doesn't add one to ProjectForTests.

* **Scenario Code:** @WeeklyReportScenery04
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery04
Scenario Outline: Edit Weekly Report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user creates a timestamped project "WeeklyReportEditTest"
  And the user opens the last created project
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects the first option on tag field "WeeklyReportPage.txtWeeklyEvaluation"
  And the user types "Initial tool evaluation." on rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "Initial process description." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  And the system verifies that the text "<create_toast>" is visible
  And the user clicks on "WeeklyReportPage.btnEditFirst"
  And the user clears rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user types timestamped text "Updated tool evaluation." on rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<update_toast>" is visible
  And the user deletes the last created project
  And the user goes back to the home page

  Examples:
    | locale     | create_toast                  | update_toast                     |
    | English    | Report sent successfully      | Report updated successfully      |
    | Portuguese | Relatório enviado com sucesso | Relatório atualizado com sucesso |
```

---

### 5. Delete Weekly Report successfully

Documents the expected delete flow: click the trash icon on the list row, confirm the
modal, and verify the success toast. Marked `@KnownBug` because the backend currently
returns HTTP 404 on delete, causing the assertion to fail until the bug is fixed.

* **Scenario Code:** @WeeklyReportScenery05
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery05 @KnownBug
# Known Bug: System returns HTTP 404 when attempting to delete a Weekly Report.
# The test documents the expected delete flow; the toast assertion will fail until fixed.
Scenario Outline: Delete Weekly Report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnDeleteFirst"
  And the user clicks on "WeeklyReportPage.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible

  Examples:
    | locale     | delete_toast                          |
    | English    | Report deleted successfully           |
    | Portuguese | Relatório excluído com sucesso        |
```

---

### 6. Prevent duplicate submission per evaluation cycle

Creates a timestamped project, submits a Weekly Report and then tries to submit a second one
for the same evaluation. Verifies that the system blocks the action with the expected error
toast in both languages, then deletes the project. This is **correct business rule behaviour**:
each PM can only submit one report per open evaluation cycle in a project.

* **Scenario Code:** @WeeklyReportScenery06
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery06
# Business Rule: Each Project Manager can only submit one report per open evaluation cycle.
# The error toast is the expected system response — this is correct behavior, not a bug.
Scenario Outline: Prevent duplicate submission per evaluation cycle (<locale>)
  Given the user switches the application language to "<locale>"
  And the user creates a timestamped project "WeeklyReportDuplicateTest"
  And the user opens the last created project
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects the first option on tag field "WeeklyReportPage.txtWeeklyEvaluation"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "First submission." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  And the system verifies that the text "<create_toast>" is visible
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects the first option on tag field "WeeklyReportPage.txtWeeklyEvaluation"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "Duplicate submission attempt." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<duplicate_error>" is visible
  And the user deletes the last created project
  And the user goes back to the home page

  Examples:
    | locale     | create_toast                  | duplicate_error                            |
    | English    | Report sent successfully      | A weekly report has already been submitted |
    | Portuguese | Relatório enviado com sucesso | Um relatório semanal já foi submetido      |
```

---

### 7. Cannot delete the only process block

Clicks the trash icon on the only (default) process block in the creation form. Verifies that
the Notice modal appears informing the user that at least one process is mandatory,
blocking the deletion. Tests the modal message in both languages.

* **Scenario Code:** @WeeklyReportScenery07
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery07
Scenario Outline: Cannot delete the only process block — Notice modal appears (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user clicks on "WeeklyReportPage.btnDeleteProcess"
  Then the system verifies that the text "<notice_msg>" is visible

  Examples:
    | locale     | notice_msg                                       |
    | English    | Submission of at least one process is mandatory. |
    | Portuguese | O envio de ao menos um processo é obrigatório.   |
```

---

### 8. Non-PM role cannot create a Weekly Report — BR01

Logs in as a Stakeholder (teststakeholder) and opens the Weekly Report list of
ProjectForTests. Per BR01, only the Project Manager can submit reports, so the
"New Weekly Report" button is disabled for other roles and a tooltip explains why.
Verifies the disabled button and the tooltip message in both languages.

* **Scenario Code:** @WeeklyReportScenery08
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery08
# BR01: Only the Project Manager role can submit reports.
# Other roles see the New button disabled, with a tooltip explaining why.
Scenario Outline: Non-PM role cannot create a Weekly Report — BR01 (<locale>)
  When the user logs out
  And the user puts credentials for user "teststakeholder" with password "teststakeholder"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  Then the system verifies that the element "WeeklyReportPage.btnNewWeeklyReportBlocked" is disabled
  When the user hovers over "WeeklyReportPage.btnNewWeeklyReportBlocked"
  Then the system verifies that the text "<role_tooltip>" is visible

  Examples:
    | locale     | role_tooltip                                                 |
    | English    | Only the project manager can submit weekly reports.          |
    | Portuguese | Apenas o Gerente de Projeto pode enviar relatórios semanais. |
```

---

### 9. BR03 - Name dropdown filters based on selected Group

Selects "Initiating" in the Group dropdown, then clicks the Name field to open the dropdown.
Verifies that the available options are filtered to show only Initiating phase processes
(e.g. "Project Charter") - validating BR03 (Dependent Dropdowns). The Name field must
be explicitly opened to reveal its options.

* **Scenario Code:** @WeeklyReportScenery09
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery09
Scenario: BR03 — Name dropdown filters based on selected Group
  Given the user switches the application language to "English"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects tag option "Initiating" on field "WeeklyReportPage.txtProcessGroup"
  And the user clicks on "WeeklyReportPage.txtProcessName"
  Then the system verifies that the text "Project Charter" is visible
```

---

### 10. Professor Read-only access - list should display all submitted reports

Per UC05 Section 7 Permissions Matrix, the Professor has Read-only access to all submitted
Weekly Reports (evaluation/feedback is handled separately in UC06/RF06, not within this module).
This scenario documents the expected behaviour: after navigating to the Weekly Report phase,
the Professor should see the list of all submitted reports. Marked `@KnownBug` because the list
appears empty for the Professor even though the PM has already submitted reports.

* **Scenario Code:** @WeeklyReportScenery10
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery10 @KnownBug
# Known Bug: Per UC05 §7, the Professor has Read-only access to all submitted Weekly Reports.
# Currently the list appears empty when the Professor navigates to the phase —
# no records are visible even though the PM has already submitted reports.
# Evaluation/feedback is handled separately in UC06 (RF06).
Scenario: Professor Read-only access — list should display all submitted reports
  When the user logs out
  And the user puts credentials for user "testprofessor" with password "testprofessor"
  And the user clicks on "LoginPage.btnLogin"
  And the user switches the application language to "English"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  Then the system verifies that the text "No content found." is not visible
```

---

## Related Resources
* [UC05 - Submit Weekly Report](UC05)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)