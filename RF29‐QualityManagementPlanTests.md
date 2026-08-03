# RF29 - Quality Management Plan
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Quality Management Plan, ensuring phase documentation adheres to expected behaviors and permissions.

## 📋 Scenarios and Gherkin Specifications

### 1a. Create Quality Management Plan successfully
Verifies the complete cycle of saving the primary Quality Management Plan data in an isolated timestamped project. This ensures creation works correctly without test interdependencies. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@QualityManagementPlanScenery01a`
* **Gherkin Syntax:**
```gherkin
  @QualityManagementPlanScenery01a @KnownBug
  Scenario Outline: Create Quality Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "QualityTest"
    And the user opens the last created project
    When the user navigates to the Quality Management Plan phase
    And the user selects tag option "Quality Review" on field "QualityManagementPlanPage.txtDeliverablesReview"
    And the user types "ISO 9001 Guidelines" on rich editor "QualityManagementPlanPage.txtQualityStandards"
    And the user types "Zero Defects" on rich editor "QualityManagementPlanPage.txtQualityObjectives"
    And the user types "Quality Manager" on rich editor "QualityManagementPlanPage.txtRolesResponsibilities"
    And the user types "Control Charts" on rich editor "QualityManagementPlanPage.txtQualityTools"
    And the user clicks on "QualityManagementPlanPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    # Known Bug: Toasts might be standard generic ones instead of custom messages
    Examples:
      | locale     | save_toast                                             |
      | Portuguese | Plano de gerenciamento de qualidade criado com sucesso |
      | English    | Quality management plan successfully created           |
```

---

### 1b. Edit Quality Management Plan successfully
Validates that an existing Quality Management Plan can be updated.

* **Scenario Code:** `@QualityManagementPlanScenery01b`
* **Gherkin Syntax:**
```gherkin
  @QualityManagementPlanScenery01b @KnownBug
  Scenario Outline: Edit Quality Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Quality Management Plan phase
    And the user selects tag option "Updated Quality Review" on field "QualityManagementPlanPage.txtDeliverablesReview"
    And the user types "Updated Quality Standards" on rich editor "QualityManagementPlanPage.txtQualityStandards"
    And the user clicks on "QualityManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                                               |
      | Portuguese | Plano de gerenciamento de qualidade atualizado com sucesso |
      | English    | Quality management plan successfully updated               |
```

---

### 1c. Reset Quality Management Plan
Ensures that the reset functionality correctly clears unsaved changes from the fields.

* **Scenario Code:** `@QualityManagementPlanScenery01c`
* **Gherkin Syntax:**
```gherkin
  @QualityManagementPlanScenery01c
  Scenario: Reset Quality Management Plan
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Quality Management Plan phase
    And the user types "Temporary Objectives" on rich editor "QualityManagementPlanPage.txtQualityObjectives"
    And the user clicks on "QualityManagementPlanPage.btnReset"
    Then the system verifies that the text "Temporary Objectives" is not visible
    And the user closes the browser
```

---

### 2. View Quality Management Plan as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view, validating that rich editors become immutable and addition/editing triggers are disabled.

* **Scenario Code:** `@QualityManagementPlanScenery02`
* **Gherkin Syntax:**
```gherkin
  @QualityManagementPlanScenery02
  Scenario: View Quality Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Quality Management Plan phase
    Then the system verifies that the rich editor "QualityManagementPlanPage.txtQualityStandards" is read-only
    And the system verifies that the element "QualityManagementPlanPage.btnSave" is disabled
    And the user closes the browser
```

---

### 3. Submit Feedback as a Professor successfully
Validates that users with the Professor profile can successfully give a star rating and leave feedback within the module.

* **Scenario Code:** `@QualityManagementPlanScenery03`
* **Gherkin Syntax:**
```gherkin
  @QualityManagementPlanScenery03
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    # Note: Using Testprofessor as the Professor account
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Quality Management Plan phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great quality plan! " on rich editor "FeedbackComponent.txtComments"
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
* [UC29 - Quality Management Plan](UC29)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
