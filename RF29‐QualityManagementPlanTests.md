# RF29 - Quality Management Plan
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Quality Management Plan, ensuring phase documentation adheres to expected behaviors and permissions.

## 📋 Scenarios and Gherkin Specifications

### 1. Manage Quality Management Plan successfully
Verifies the complete cycle of saving the primary Quality Management Plan data in an isolated timestamped project. This ensures creation and updates work correctly without test interdependencies. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@QualityManagementPlanScenery01`
* **Gherkin Syntax:**
```gherkin
  @QualityManagementPlanScenery01 @KnownBug
  Scenario Outline: Manage Quality Management Plan successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "QualityTest"
    And the user opens the last created project
    And the user confirms the toolbox if present
    When the user navigates to the Quality Management Plan phase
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
      | locale     | save_toast                       |
      | Portuguese | Plano de qualidade salvo         |
      | English    | Quality plan saved               |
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
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Quality Management Plan phase
    Then the system verifies that the rich editor "QualityManagementPlanPage.txtQualityStandards" is read-only
    And the system verifies that the element "QualityManagementPlanPage.btnSave" is disabled
    And the user closes the browser
```

---

## 🔗 Related Resources
* [UC29 - Quality Management Plan](UC29)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
