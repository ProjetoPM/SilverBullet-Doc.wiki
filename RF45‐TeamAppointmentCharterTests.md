# RF45 - Team Appointment Charter

This document outlines the automated tests for the Team Appointment Charter functionality (UC45).

## 📋 Scenarios and Gherkin Specifications

### 01. Create Team Appointment Charter successfully
Verifies that a Project Manager can successfully create a new Team Appointment Charter by filling in all mandatory fields. As this is a single document per project, it utilizes a timestamped project for testing to ensure a clean state.

* **Scenario Code:** `@TeamAppointmentCharterScenery01`
* **Gherkin Syntax:**
```gherkin
  @TeamAppointmentCharterScenery01 @KnownBug
  # Toasts for creation and deletion are not set up yet
  Scenario Outline: Create Team Appointment Charter successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "TeamCharterTest"
    And the user opens the last created project
    When the user navigates to the Team Appointment Term phase
    And the user types "Transparency and respect" on rich editor "TeamAppointmentTermPage.txtTeamValues"
    And the user types "Consensus based" on rich editor "TeamAppointmentTermPage.txtDecisionMaking"
    And the user types "Weekly meetings" on rich editor "TeamAppointmentTermPage.txtMeetingGuidelines"
    And the user types "Slack and Email" on rich editor "TeamAppointmentTermPage.txtCommunicationGuidelines"
    And the user types "Mediation by PM" on rich editor "TeamAppointmentTermPage.txtConflictResolution"
    And the user types "Support each other" on rich editor "TeamAppointmentTermPage.txtTeamAgreements"
    And the user clicks on "TeamAppointmentTermPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user deletes the last created project
    And the user goes back to the home page

    Examples:
      | locale     | create_toast                                    |
      | English    | Team appointment charter created successfully.  |
      | Portuguese | Termo de nomeação da equipe criado com sucesso. |
```

---

### 02. Verify Mandatory Fields
Validates that the system displays mandatory field alerts when the user tries to save an empty Team Appointment Charter.

* **Scenario Code:** `@TeamAppointmentCharterScenery02`
* **Gherkin Syntax:**
```gherkin
  @TeamAppointmentCharterScenery02
  Scenario Outline: Verify Mandatory Fields (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "TeamCharterMandatoryTest"
    And the user opens the last created project
    When the user navigates to the Team Appointment Term phase
    And the user clicks on "TeamAppointmentTermPage.btnSave"
    Then the system verifies that the text "<mandatory_error>" is visible
    And the user deletes the last created project
    And the user goes back to the home page

    Examples:
      | locale     | mandatory_error |
      | English    | Required        |
      | Portuguese | Obrigatório     |
```

---

### 03. Verify Reset Button
Ensures that clicking the "Reset" button clears all fields in the form and discards ongoing changes.

* **Scenario Code:** `@TeamAppointmentCharterScenery03`
* **Gherkin Syntax:**
```gherkin
  @TeamAppointmentCharterScenery03
  Scenario: Verify Reset Button
    Given the user switches the application language to "English"
    And the user creates a timestamped project "TeamCharterResetTest"
    And the user opens the last created project
    When the user navigates to the Team Appointment Term phase
    And the user types "Temporary values" on rich editor "TeamAppointmentTermPage.txtTeamValues"
    And the user clicks on "TeamAppointmentTermPage.btnReset"
    Then the system verifies that the text "Temporary values" is not visible
    And the user deletes the last created project
    And the user goes back to the home page
```

---

### 04. Edit Team Appointment Charter successfully
Checks if a Project Manager can modify an existing Team Appointment Charter on the persistent `ProjectForTests`.

* **Scenario Code:** `@TeamAppointmentCharterScenery04`
* **Gherkin Syntax:**
```gherkin
  @TeamAppointmentCharterScenery04 @KnownBug
  # Toasts for updating are not set up yet
  Scenario Outline: Edit Team Appointment Charter successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Team Appointment Term phase
    And the user clears rich editor "TeamAppointmentTermPage.txtTeamValues"
    And the user types timestamped text "Updated values" on rich editor "TeamAppointmentTermPage.txtTeamValues"
    And the user clicks on "TeamAppointmentTermPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible

    Examples:
      | locale     | update_toast                                        |
      | English    | Team appointment charter updated successfully.      |
      | Portuguese | Termo de nomeação da equipe atualizado com sucesso. |
```

---

### 05. Read-only View for Stakeholders
Verifies that users with only viewing permissions (like Stakeholders) can see the document but cannot edit the fields or see the persistence buttons.

* **Scenario Code:** `@TeamAppointmentCharterScenery05`
* **Gherkin Syntax:**
```gherkin
  @TeamAppointmentCharterScenery05 @KnownBug
  # Stakeholders and other roles are currently able to edit the term
  Scenario: Read-only View for Stakeholders
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user switches the application language to "English"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Team Appointment Term phase
    Then the system verifies that the rich editor "TeamAppointmentTermPage.txtTeamValues" is read-only
    And the system verifies that the element "TeamAppointmentTermPage.btnSave" is disabled
```

---

### 06. Verify Evaluation and Feedbacks by Professor
Validates that a user with the Professor role can access the Team Appointment Charter in read-only mode and submit evaluation feedback successfully.

* **Scenario Code:** `@TeamAppointmentCharterScenery06`
* **Gherkin Syntax:**
```gherkin
  @TeamAppointmentCharterScenery06
  Scenario Outline: Verify Evaluation and Feedbacks by Professor (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Team Appointment Term phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great team charter! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar5"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible

    Examples:
      | locale     | feedback_toast                 |
      | English    | Feedback created successfully. |
      | Portuguese | Feedback criado com sucesso.   |
```

---

## 🔗 Related Resources
* [UC45 - Team Appointment Charter](UC45)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
