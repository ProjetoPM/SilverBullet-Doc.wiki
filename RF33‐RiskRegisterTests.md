# RF33 - Risk Register
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Risk Register, ensuring risks can be properly tracked and assessed.

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Risk successfully
Verifies the complete cycle of saving a new Risk and immediately deleting it in an isolated timestamped project. This ensures creation works correctly without test interdependencies.

* **Scenario Code:** `@RiskRegisterScenery01`
* **Gherkin Syntax:**
```gherkin
  @RiskRegisterScenery01
  Scenario Outline: Create and Delete a Risk successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "RiskRegCreateTest"
    And the user opens the last created project
    When the user navigates to the Risks phase
    And the user clicks on "RiskRegisterPage.btnNewRisk"
    And the user puts "Database deletion by accident" on "RiskRegisterPage.txtEvent"
    And the user selects tag option "Launch Deadline" on field "RiskRegisterPage.txtGoalImpacted"
    And the user selects tag option "High" on field "RiskRegisterPage.txtPriority"
    And the user selects tag option "Open" on field "RiskRegisterPage.txtStatus"
    And the user selects tag option "Technical" on field "RiskRegisterPage.txtCategory"
    And the user types "Could lead to major data loss" on rich editor "RiskRegisterPage.txtEffect"
    And the user clicks on "RiskRegisterPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user clicks on "RiskRegisterPage.btnDeleteFirstRisk"
    And the user clicks on "RiskRegisterPage.btnConfirmDeleteRisk"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | save_toast                | delete_toast                  |
      | Portuguese | Risco criado com sucesso  | Risco excluído com sucesso    |
      | English    | Risk successfully created | Risk successfully excluded    |
```

---

### 2. Edit a Risk successfully
Validates that an existing Risk in the persistent test project can be edited, ensuring data is properly updated.

* **Scenario Code:** `@RiskRegisterScenery02`
* **Gherkin Syntax:**
```gherkin
  @RiskRegisterScenery02
  Scenario Outline: Edit a Risk successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risks phase
    And the user clicks on "RiskRegisterPage.btnEditFirstRisk"
    And the user puts "Updated Risk Event" on "RiskRegisterPage.txtEvent"
    And the user clicks on "RiskRegisterPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                  |
      | Portuguese | Risco atualizado com sucesso  |
      | English    | Risk updated successfully     |
```

---

### 3. View Risk Register as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view of a registered risk.

* **Scenario Code:** `@RiskRegisterScenery03`
* **Gherkin Syntax:**
```gherkin
  @RiskRegisterScenery03
  Scenario: View Risk Register as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risks phase
    And the user clicks on "RiskRegisterPage.btnEyeFirstRisk"
    Then the system verifies that the rich editor "RiskRegisterPage.txtEffect" is read-only
    And the system verifies that the element "RiskRegisterPage.btnSave" is disabled
    And the user closes the browser
```

---

### 4. Submit Feedback on Risk Register as a Professor successfully
Validates that users with the Professor profile can successfully give a star rating and leave feedback within the module.

* **Scenario Code:** `@RiskRegisterScenery04`
* **Gherkin Syntax:**
```gherkin
  @RiskRegisterScenery04
  Scenario Outline: Submit Feedback on Risk Register as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risks phase
    And the user clicks on "RiskRegisterPage.btnEyeFirstRisk"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great risk assessment! " on rich editor "FeedbackComponent.txtComments"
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

## 🔗 Related Resources
* [UC33 - Risk Register](UC33)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
