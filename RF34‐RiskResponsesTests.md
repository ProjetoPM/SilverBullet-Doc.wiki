# RF34 - Risk Responses
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of Risk Responses, ensuring project risks have properly defined action plans.

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Risk Response successfully
Verifies the complete cycle of saving a new Risk Response and immediately deleting it in an isolated timestamped project. This ensures creation works correctly without test interdependencies. Known Bug added for generic toasts and unimplemented status field.

* **Scenario Code:** `@RiskResponsesScenery01`
* **Gherkin Syntax:**
```gherkin
  @RiskResponsesScenery01 @KnownBug
  Scenario Outline: Create and Delete a Risk Response successfully (<locale>)
    # Known Bug: Toasts are generic or incorrect, and Status field says Not Implemented.
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "RiskRespCreateTest"
    And the user opens the last created project
    When the user navigates to the Risk Responses phase
    And the user clicks on "RiskResponsesPage.btnNewAnswer"
    And the user puts "Engage Stakeholders to contribute" on "RiskResponsesPage.txtResponseAction"
    And the user puts "Engagement is below expectations" on "RiskResponsesPage.txtTriggers"
    And the user clicks on "RiskResponsesPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user clicks on "RiskResponsesPage.btnDeleteFirstAnswer"
    And the user clicks on "RiskResponsesPage.btnConfirmDeleteAnswer"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | save_toast                    | delete_toast                    |
      | Portuguese | Resposta criada com sucesso   | Resposta excluída com sucesso   |
      | English    | Response successfully created | Response successfully deleted   |
```

---

### 2. Edit a Risk Response successfully
Validates that an existing Risk Response in the persistent test project can be edited, ensuring data is properly updated. Known Bug added for generic toasts.

* **Scenario Code:** `@RiskResponsesScenery02`
* **Gherkin Syntax:**
```gherkin
  @RiskResponsesScenery02 @KnownBug
  Scenario Outline: Edit a Risk Response successfully (<locale>)
    # Known Bug: Toasts are generic or incorrect.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Responses phase
    And the user clicks on "RiskResponsesPage.btnEditFirstAnswer"
    And the user puts "Updated Action" on "RiskResponsesPage.txtResponseAction"
    And the user clicks on "RiskResponsesPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                    |
      | Portuguese | Resposta atualizada com sucesso |
      | English    | Response updated successfully   |
```

---

### 3. View Risk Responses as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view of a registered response.

* **Scenario Code:** `@RiskResponsesScenery03`
* **Gherkin Syntax:**
```gherkin
  @RiskResponsesScenery03
  Scenario: View Risk Responses as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risk Responses phase
    And the user clicks on "RiskResponsesPage.btnEyeFirstAnswer"
    Then the system verifies that the element "RiskResponsesPage.txtResponseAction" is disabled
    And the system verifies that the element "RiskResponsesPage.btnSave" is disabled
    And the user closes the browser
```

---

### 4. Submit Feedback on Risk Responses as a Professor successfully
Validates that users with the Professor profile can successfully give a star rating and leave feedback within the module.

* **Scenario Code:** `@RiskResponsesScenery04`
* **Gherkin Syntax:**
```gherkin
  @RiskResponsesScenery04
  Scenario Outline: Submit Feedback on Risk Responses as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risk Responses phase
    And the user clicks on "RiskResponsesPage.btnEyeFirstAnswer"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Excellent response strategy! " on rich editor "FeedbackComponent.txtComments"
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
* [UC34 - Risk Responses](UC34)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
