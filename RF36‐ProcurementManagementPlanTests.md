# RF36 - Acquisition Management Plan

Validates the automation of the Acquisition Management Plan, verifying form validations, mandatory field rules, toolbox behavior for optional fields, reset mechanisms, read-only permissions, and professor feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Validate mandatory fields on Acquisition Management Plan
Ensures that attempting to save the plan without filling the mandatory fields correctly triggers the "Required" validation messages underneath each field. Uses an isolated project to avoid any interference.

* **Scenario Code:** `@AcquisitionManagementPlanScenery01`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionManagementPlanScenery01
  Scenario Outline: Validate mandatory fields on Acquisition Management Plan (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "AcqPlanValidationTest"
    And the user opens the last created project
    When the user navigates to the Acquisitions phase
    And the user clicks on "AcquisitionManagementPlanPage.btnSave"
    Then the system verifies that the text "<required_msg>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | required_msg |
      | Portuguese | Obrigatório  |
      | English    | Required     |
```

---

### 2. Create and Edit Acquisition Management Plan successfully
Verifies the complete flow of creating an Acquisition Management Plan. It interacts with both mandatory and optional fields, selecting assumptions via tag selection, typing in RichEditors, and successfully persisting the plan. Known Bug added for generic toasts instead of specific success messages, and for the missing Toolbox modal (optional fields are loaded by default).

* **Scenario Code:** `@AcquisitionManagementPlanScenery02`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionManagementPlanScenery02 @KnownBug
  Scenario Outline: Create and Edit Acquisition Management Plan successfully (<locale>)
    # Known Bug: The save toast currently uses a generic fallback toast instead of a specific plan-updated toast.
    # Known Bug: The Toolbox modal to select optional fields is missing. The optional fields are currently loaded by default.
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "AcqPlanCreateTest"
    And the user opens the last created project
    When the user navigates to the Acquisitions phase
    And the user types "Software" on rich editor "AcquisitionManagementPlanPage.txtProductsOrServices"
    And the user types "Weekly meetings" on rich editor "AcquisitionManagementPlanPage.txtHowCoordinated"
    And the user types "01/01 to 02/02" on rich editor "AcquisitionManagementPlanPage.txtSchedule"
    And the user types "Cost < 10%" on rich editor "AcquisitionManagementPlanPage.txtMetrics"
    And the user types "Direct purchases" on rich editor "AcquisitionManagementPlanPage.txtStrategy"
    And the user types "Delivery delays" on rich editor "AcquisitionManagementPlanPage.txtRiskIssues"
    And the user selects the first option on tag field "AcquisitionManagementPlanPage.selAssumptions"
    And the user types "R$ 45,000" on rich editor "AcquisitionManagementPlanPage.txtIndependentEstimates"
    And the user types "Brazilian Law" on rich editor "AcquisitionManagementPlanPage.txtLegalJurisdiction"
    And the user types "Supplier A" on rich editor "AcquisitionManagementPlanPage.txtPreQualifiedSellers"
    And the user clicks on "AcquisitionManagementPlanPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user types " and Hardware" on rich editor "AcquisitionManagementPlanPage.txtProductsOrServices"
    And the user clicks on "AcquisitionManagementPlanPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | create_toast                                            | update_toast                                                |
      | Portuguese | Plano de gerenciamento de aquisições criado com sucesso | Plano de gerenciamento de aquisições atualizado com sucesso |
      | English    | Acquisition management plan created successfully        | Acquisition management plan updated successfully            |
```

---

### 3. Reset changes without saving
Validates that the `{Reset}` button instantly clears out any non-saved data typed in the form without needing a confirmation modal, restoring the original state of the database. Known Bug added for generic toasts.

* **Scenario Code:** `@AcquisitionManagementPlanScenery03`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionManagementPlanScenery03 @KnownBug
  Scenario Outline: Reset changes without saving (<locale>)
    # Known Bug: The reset toast currently uses a generic fallback toast.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Acquisitions phase
    And the user types "Temporary Text" on rich editor "AcquisitionManagementPlanPage.txtProductsOrServices"
    And the user clicks on "AcquisitionManagementPlanPage.btnReset"
    Then the system verifies that the text "Temporary Text" is not visible
    And the system verifies that the text "<reset_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | reset_toast                                                  |
      | Portuguese | Plano de gerenciamento de aquisições restaurado com sucesso  |
      | English    | Acquisition management plan restored successfully            |
```

---

### 4. View Acquisition Management Plan as a read-only stakeholder
Ensures that users with view-only permissions (e.g., Sponsors) cannot interact with inputs or save modifications. Validates both button disability and RichEditor read-only state.

* **Scenario Code:** `@AcquisitionManagementPlanScenery04`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionManagementPlanScenery04
  Scenario: View Acquisition Management Plan as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Acquisitions phase
    Then the system verifies that the element "AcquisitionManagementPlanPage.btnSave" is disabled
    And the system verifies that the rich editor "AcquisitionManagementPlanPage.txtProductsOrServices" is read-only
    And the user closes the browser
```

---

### 5. Submit Feedback on Acquisition Management Plan as a Professor successfully
Validates that the Professor profile can attach feedback and a star rating to the Acquisition Management Plan using the global feedback modal. Known Bug added as this feature might not be implemented on this specific screen yet.

* **Scenario Code:** `@AcquisitionManagementPlanScenery05`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionManagementPlanScenery05 @KnownBug
  Scenario Outline: Submit Feedback on Acquisition Management Plan as a Professor successfully (<locale>)
    # Known Bug: Feedback functionality for Professors might be missing from this specific screen.
    When the user logs out
    And the user puts credentials for user "testestakeholder" with password "testestakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Acquisitions phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great procurement strategy! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar5"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

## 🔗 Related Resources
* [UC36 - Maintain Procurement Management Plan](UC36)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
