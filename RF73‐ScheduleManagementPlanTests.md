# RF73 - Schedule Management Plan

Validates the automation of the Schedule Management Plan (UC73), verifying the creation of the plan in an isolated project, editing via the persistent test project, reset functionality, mandatory field validation, read-only access for Sponsors, and the Professor feedback flow.

## 📋 Scenarios and Gherkin Specifications

### 1. Create Schedule Management Plan successfully

Verifies the complete flow of creating a Schedule Management Plan in a timestamped project. The three mandatory RichEditor fields are filled and the plan is saved successfully. The project is deleted at the end to ensure test isolation.

* **Scenario Code:** `@ScheduleManagementPlanScenery01`
* **Gherkin Syntax:**
```gherkin
@ScheduleManagementPlanScenery01
Scenario Outline: Create Schedule Management Plan successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user creates a timestamped project "SchedulePlanTest"
  And the user opens the last created project
  When the user navigates to the Schedule Management Plan phase
  And the user types "Releases every 3 weeks with iteration reviews." on rich editor "ScheduleManagementPlanPage.txtReleaseAndIterationLength"
  And the user types "Monthly milestones with weekly schedule reviews." on rich editor "ScheduleManagementPlanPage.txtCriteriaForScheduleManagement"
  And the user types "Earned Value Analysis applied weekly." on rich editor "ScheduleManagementPlanPage.txtRulesForPerformanceMeasurement"
  And the user clicks on "ScheduleManagementPlanPage.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user deletes the last created project
  And the user closes the browser

  Examples:
    | locale     | save_toast                                              |
    | Portuguese | Plano de gerenciamento do cronograma criado com sucesso |
    | English    | Schedule management plan successfully created           |
```

---

### 2. Edit Schedule Management Plan successfully

Tests the capability to modify an existing Schedule Management Plan using the persistent `ProjectForTests`. Only the first mandatory field is updated and the update toast is validated in both languages.

* **Scenario Code:** `@ScheduleManagementPlanScenery02`
* **Gherkin Syntax:**
```gherkin
@ScheduleManagementPlanScenery02
Scenario Outline: Edit Schedule Management Plan successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Schedule Management Plan phase
  And the user types "Updated iteration length definition." on rich editor "ScheduleManagementPlanPage.txtReleaseAndIterationLength"
  And the user clicks on "ScheduleManagementPlanPage.btnSave"
  Then the system verifies that the text "<update_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | update_toast                                                |
    | Portuguese | Plano de gerenciamento do cronograma atualizado com sucesso |
    | English    | Schedule management plan successfully updated               |
```

---

### 3. Reset Schedule Management Plan form

Ensures that the Reset button clears the form fields instantly, without any confirmation modal. Validates that the typed text disappears globally from the screen after the reset action.

* **Scenario Code:** `@ScheduleManagementPlanScenery03`
* **Gherkin Syntax:**
```gherkin
@ScheduleManagementPlanScenery03
Scenario: Reset Schedule Management Plan form
  When the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Schedule Management Plan phase
  And the user types "Temporary iteration data to be cleared." on rich editor "ScheduleManagementPlanPage.txtReleaseAndIterationLength"
  And the user clicks on "ScheduleManagementPlanPage.btnReset"
  Then the system verifies that the text "Temporary iteration data to be cleared." is not visible
  And the user closes the browser
```

---

### 4. Verify mandatory fields on Schedule Management Plan

Validates that attempting to save the plan without filling the mandatory fields triggers the appropriate validation message. Tested in both Portuguese and English.

* **Scenario Code:** `@ScheduleManagementPlanScenery04`
* **Gherkin Syntax:**
```gherkin
@ScheduleManagementPlanScenery04
Scenario Outline: Verify mandatory fields on Schedule Management Plan (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Schedule Management Plan phase
  And the user clicks on "ScheduleManagementPlanPage.btnSave"
  Then the system verifies that the text "<mandatory_error>" is visible
  And the user closes the browser

  Examples:
    | locale     | mandatory_error |
    | Portuguese | Obrigatório     |
    | English    | Required        |
```

---

### 5. View Schedule Management Plan as a read-only Sponsor

Ensures that a user with Sponsor permissions accesses the Schedule Management Plan in read-only mode. Validates that the first RichEditor is non-editable and the Save button is disabled, as per UC73 workflow 3.4.

* **Scenario Code:** `@ScheduleManagementPlanScenery05`
* **Gherkin Syntax:**
```gherkin
@ScheduleManagementPlanScenery05
Scenario: View Schedule Management Plan as a read-only Sponsor
  When the user logs out
  And the user puts credentials for user "teststakeholder" with password "teststakeholder"
  And the user clicks on "LoginPage.btnLogin"
  # Note: Using teststakeholder as the Stakeholder/Sponsor account
  And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Schedule Management Plan phase
  Then the system verifies that the rich editor "ScheduleManagementPlanPage.txtReleaseAndIterationLength" is read-only
  And the system verifies that the element "ScheduleManagementPlanPage.btnSave" is disabled
  And the user closes the browser
```

---

### 6. Submit Feedback as a Professor successfully

Validates that a user with the Professor profile can open the Feedback modal, submit a star rating and a timestamped comment, and receive the corresponding success toast in both languages.

* **Scenario Code:** `@ScheduleManagementPlanScenery06`
* **Gherkin Syntax:**
```gherkin
@ScheduleManagementPlanScenery06
Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
  When the user logs out
  And the user puts credentials for user "testprofessor" with password "testprofessor"
  And the user clicks on "LoginPage.btnLogin"
  # Note: Using Testprofessor as the Professor account
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Schedule Management Plan phase
  And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
  And the user types timestamped text "Well-defined schedule criteria! " on rich editor "FeedbackComponent.txtComments"
  And the user clicks on "FeedbackComponent.btnStar4"
  And the user clicks on "FeedbackComponent.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | feedback_toast                  |
    | Portuguese | Feedback atualizado com sucesso |
    | English    | Feedback updated successfully   |
```

---

## 🔗 Related Resources
* [UC73 - Maintain Schedule Management Plan](UC73)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
