# RF32 - Risk Management Plan
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Risk Management Plan and Risk Categories.

## 📋 Scenarios and Gherkin Specifications

### 1a. Create Risk Management Plan successfully
Verifies the complete cycle of saving the primary Risk Management Plan data in an isolated timestamped project. This ensures creation works correctly without test interdependencies.

* **Scenario Code:** `@RiskManagementPlanScenery01`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery01
  Scenario Outline: Create Risk Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "RiskPlanTest"
    And the user opens the last created project
    When the user navigates to the Risk Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Mitigate all high-impact risks" on rich editor "RiskManagementPlanPage.txtRiskStrategy"
    And the user types "Quantitative analysis" on rich editor "RiskManagementPlanPage.txtMethodology"
    And the user types "Risk Manager, Project Manager" on rich editor "RiskManagementPlanPage.txtRolesResponsibilities"
    And the user types "$10,000 contingency reserve" on rich editor "RiskManagementPlanPage.txtFinancing"
    And the user types "Review every 2 weeks" on rich editor "RiskManagementPlanPage.txtDeadlines"
    And the user types "Low appetite for compliance risks" on rich editor "RiskManagementPlanPage.txtStakeholderRiskAppetite"
    And the user types "Monthly risk report" on rich editor "RiskManagementPlanPage.txtFollowUp"
    And the user clicks on "RiskManagementPlanPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | save_toast                                          |
      | Portuguese | Plano de gerenciamento de riscos criado com sucesso |
      | English    | Risk management plan successfully created           |
```

---

### 1b. Edit Risk Management Plan successfully
Validates that an existing Risk Management Plan can be updated. Marked as Known Bug due to duplication error thrown by the backend.

* **Scenario Code:** `@RiskManagementPlanScenery01b`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery01b @KnownBug
  Scenario Outline: Edit Risk Management Plan successfully (<locale>)
    # Known Bug: Cannot edit the plan. When clicking save, the backend returns "risks_management_plan.duplicated".
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Updated Risk Strategy" on rich editor "RiskManagementPlanPage.txtRiskStrategy"
    And the user clicks on "RiskManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                                            |
      | Portuguese | Plano de gerenciamento de riscos atualizado com sucesso |
      | English    | Risk management plan successfully updated               |
```

---

### 1c. Reset Risk Management Plan
Ensures that the reset functionality correctly clears unsaved changes from the fields without persisting them.

* **Scenario Code:** `@RiskManagementPlanScenery01c`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery01c
  Scenario: Reset Risk Management Plan
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Management Plan phase
    And the user confirms the toolbox if present
    And the user types "Temporary Methodology" on rich editor "RiskManagementPlanPage.txtMethodology"
    And the user clicks on "RiskManagementPlanPage.btnReset"
    Then the system verifies that the text "Temporary Methodology" is not visible
    And the user closes the browser
```

---

### 2. Create and Delete a Risk Category successfully
Validates the creation and immediate deletion of a Risk Category within the module. Marked as Known Bug due to generic toasts.

* **Scenario Code:** `@RiskManagementPlanScenery02`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery02 @KnownBug
  Scenario Outline: Create and Delete a Risk Category successfully (<locale>)
    # Known Bug: Generic toasts instead of specific custom messages.
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "RiskCategoryTest"
    And the user opens the last created project
    When the user navigates to the Risk Management Plan phase
    And the user clicks on "RiskManagementPlanPage.btnCategoriesTab"
    And the user clicks on "RiskManagementPlanPage.btnAddCategory"
    And the user puts "Technical Risk" on "RiskManagementPlanPage.txtCategoryName"
    And the user puts "Risks associated with technology and architecture." on "RiskManagementPlanPage.txtCategoryDescription"
    And the user clicks on "RiskManagementPlanPage.btnSaveCategory"
    Then the system verifies that the text "<save_toast>" is visible
    And the user clicks on "RiskManagementPlanPage.btnDeleteFirstCategory"
    And the user clicks on "RiskManagementPlanPage.btnConfirmDeleteCategory"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | save_toast                    | delete_toast                   |
      | Portuguese | Categoria criada com sucesso  | Categoria deletada com sucesso |
      | English    | Category successfully created | Category successfully deleted  |
```

---

### 3. Edit a Risk Category successfully
Validates that an existing Risk Category in the persistent test project can be edited. Marked as Known Bug due to generic toasts.

* **Scenario Code:** `@RiskManagementPlanScenery03`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery03 @KnownBug
  Scenario Outline: Edit a Risk Category successfully (<locale>)
    # Known Bug: Generic toasts instead of specific custom messages.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Management Plan phase
    And the user clicks on "RiskManagementPlanPage.btnCategoriesTab"
    And the user clicks on "RiskManagementPlanPage.btnEditFirstCategory"
    And the user puts "Updated External Risk" on "RiskManagementPlanPage.txtCategoryName"
    And the user clicks on "RiskManagementPlanPage.btnSaveCategory"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                     |
      | Portuguese | Categoria atualizada com sucesso |
      | English    | Category successfully updated    |
```

---

### 4. View Risk Management Plan as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view.

* **Scenario Code:** `@RiskManagementPlanScenery04`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery04
  Scenario: View Risk Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risk Management Plan phase
    Then the system verifies that the rich editor "RiskManagementPlanPage.txtRiskStrategy" is read-only
    And the system verifies that the element "RiskManagementPlanPage.btnSave" is disabled
    And the user closes the browser
```

---

### 5. Submit Feedback as a Professor successfully
Validates that users with the Professor profile can successfully give a star rating and leave feedback within the module.

* **Scenario Code:** `@RiskManagementPlanScenery05`
* **Gherkin Syntax:**
```gherkin
  @RiskManagementPlanScenery05
  Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risk Management Plan phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Excellent risk strategies! " on rich editor "FeedbackComponent.txtComments"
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
* [UC32 - Risk Management Plan](UC32)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
