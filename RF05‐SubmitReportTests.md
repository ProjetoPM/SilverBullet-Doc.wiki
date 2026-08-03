# RF05 - Weekly Report Tests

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
  And the user selects tag option "Initiating" on field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "Developed the Project Charter document." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<create_toast>" is visible
  And the user deletes the last created project
  And the user goes back to the home page

  Examples:
    | locale     | create_toast                       |
    | English    | Report sent successfully           |
    | Portuguese | Relatório enviado com sucesso.     |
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
    | Portuguese | Obrigatorio     |
```

---

### 3. Verify Reset Button

Types text into the Tool Evaluation field and clicks Reset. Verifies that the typed text
disappears without any confirmation modal — consistent with the Reset behaviour across
all other modules.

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
  Then the system verifies that the text "This text should be cleared after reset." is not visible
```

---

### 4. Edit Weekly Report successfully

Opens the first report in the ProjectForTests list, updates the Tool Evaluation field
with timestamped text, saves, and validates the update toast in both languages.

* **Scenario Code:** @WeeklyReportScenery04
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery04
Scenario Outline: Edit Weekly Report successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnEditFirst"
  And the user clears rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user types timestamped text "Updated tool evaluation." on rich editor "WeeklyReportPage.txtToolEvaluation"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<update_toast>" is visible

  Examples:
    | locale     | update_toast                        |
    | English    | Report updated successfully         |
    | Portuguese | Relatório atualizado com sucesso.   |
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
    | locale     | delete_toast                        |
    | English    | Report deleted successfully         |
    | Portuguese | Relatório excluido com sucesso.     |
```

---

### 6. Prevent duplicate submission per evaluation cycle

Attempts to create a second Weekly Report in ProjectForTests (which already has one submitted).
Verifies that the system blocks the action with the expected error toast in both languages.
This is **correct business rule behaviour** — each PM can only submit one report per
open evaluation cycle.

* **Scenario Code:** @WeeklyReportScenery06
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery06
# Business Rule: Each Project Manager can only submit one report per open evaluation cycle.
# The error toast is the expected system response — this is correct behavior, not a bug.
Scenario Outline: Prevent duplicate submission per evaluation cycle (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects the first option on tag field "WeeklyReportPage.txtWeeklyEvaluation"
  And the user selects tag option "Initiating" on field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "Duplicate submission attempt." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<duplicate_error>" is visible

  Examples:
    | locale     | duplicate_error                            |
    | English    | A weekly report has already been submitted |
    | Portuguese | Um relatório semanal já foi submetido      |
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
Scenario Outline: Cannot delete the only process block - Notice modal appears (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user clicks on "WeeklyReportPage.btnDeleteProcess"
  Then the system verifies that the text "<notice_msg>" is visible

  Examples:
    | locale     | notice_msg                                               |
    | English    | Submission of at least one process is mandatory.         |
    | Portuguese | A submissão de pelo menos um processo é obrigatória.     |
```

---

### 8. No permission to submit report as non-PM role - BR01

Logs in as a Stakeholder (teststakeholder) and attempts to submit a Weekly Report for
ProjectForTests. Verifies that the system returns the expected permission error on Save.
Marked `@KnownBug` because BR01 enforcement should block access at navigation level,
not only on the Save action. Tests the error message in both languages.

* **Scenario Code:** @WeeklyReportScenery08
* **Gherkin Syntax:**

```gherkin
@WeeklyReportScenery08 @KnownBug
# Known Bug: Non-PM users can access and fill the creation form.
# BR01: Only the Project Manager role can submit reports.
# The permission error only appears on Save - access should be blocked at navigation level.
Scenario Outline: No permission to submit report as non-PM role - BR01 (<locale>)
  When the user logs out
  And the user puts credentials for user "teststakeholder" with password "teststakeholder"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Weekly Report phase
  And the user clicks on "WeeklyReportPage.btnNewWeeklyReport"
  And the user selects the first option on tag field "WeeklyReportPage.txtWeeklyEvaluation"
  And the user selects tag option "Initiating" on field "WeeklyReportPage.txtProcessGroup"
  And the user selects the first option on tag field "WeeklyReportPage.txtProcessName"
  And the user types "Test process description." on rich editor "WeeklyReportPage.txtProcessDescription"
  And the user clicks on "WeeklyReportPage.btnSave"
  Then the system verifies that the text "<permission_error>" is visible

  Examples:
    | locale     | permission_error                            |
    | English    | You do not have permission on this project  |
    | Portuguese | Você não tem permissão neste projeto        |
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
Scenario: BR03 - Name dropdown filters based on selected Group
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
# Known Bug: Per UC05 section 7, the Professor has Read-only access to all submitted Weekly Reports.
# Currently the list appears empty when the Professor navigates to the phase -
# no records are visible even though the PM has already submitted reports.
# Evaluation/feedback is handled separately in UC06 (RF06).
Scenario: Professor Read-only access - list should display all submitted reports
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