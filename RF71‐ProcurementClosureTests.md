# RF71 - Procurement Closure (Acquisition Closing Documentation)

Validates the automation of the Acquisition Closing Documentation feature, verifying creation, editing, deletion, form validations, reset mechanisms, read-only permissions, and professor feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete Acquisition Closing successfully
Verifies the complete flow of creating a new Acquisition Closing document and immediately deleting it to maintain a clean database state. Interacts with standard inputs and tag selections. Known Bugs added for generic toasts instead of specific success messages.

* **Scenario Code:** `@AcquisitionsClosingScenery01`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionsClosingScenery01 @KnownBug
  Scenario Outline: Create and Delete Acquisition Closing successfully (<locale>)
    # Known Bug: The create toast and delete toast currently use generic fallback toasts.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Acquisition Closing Documentation phase
    And the user clicks on "AcquisitionsClosingPage.btnNewAcquisitionClosing"
    And the user selects the first option on tag field "AcquisitionsClosingPage.selValidator"
    And the user puts "Test Supplier Creation" on "AcquisitionsClosingPage.txtSupplierName"
    And the user puts "John Doe" on "AcquisitionsClosingPage.txtSupplierRepresentative"
    And the user selects the first option on tag field "AcquisitionsClosingPage.selAcquisitions"
    And the user types "Everything was delivered perfectly." on rich editor "AcquisitionsClosingPage.txtValidatorComments"
    And the user clicks on "AcquisitionsClosingPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the system verifies that the text "Test Supplier Creation" is visible
    And the user clicks on "AcquisitionsClosingPage.btnDeleteFirstClosing"
    And the user clicks on "AcquisitionsClosingPage.btnConfirmDeleteClosing"
    Then the system verifies that the text "<delete_toast>" is visible
    And the system verifies that the text "Test Supplier Creation" is not visible
    And the user closes the browser

    Examples:
      | locale     | create_toast                                          | delete_toast                                          |
      | Portuguese | Encerramento de aquisições criado com sucesso         | Encerramento de aquisições excluído com sucesso       |
      | English    | Acquisition closing documentation created successfully| Acquisition closing documentation deleted successfully|
```

---

### 2. Edit Acquisition Closing successfully
Validates the editing of an existing Acquisition Closing record. Tests the flow of selecting the edit option in the list and saving the modifications. Known Bug added for generic toasts instead of specific success messages.

* **Scenario Code:** `@AcquisitionsClosingScenery02`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionsClosingScenery02 @KnownBug
  Scenario Outline: Edit Acquisition Closing successfully (<locale>)
    # Known Bug: The update toast currently uses a generic fallback toast.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Acquisition Closing Documentation phase
    And the user clicks on "AcquisitionsClosingPage.btnEditFirstClosing"
    And the user puts " - Updated" on "AcquisitionsClosingPage.txtSupplierName"
    And the user clicks on "AcquisitionsClosingPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                                             |
      | Portuguese | Encerramento de aquisições atualizado com sucesso        |
      | English    | Acquisition closing documentation updated successfully   |
```

---

### 3. Reset modifications on Acquisition Closing
Validates that the `{Reset}` button instantly clears out any non-saved data typed in the form without needing a confirmation modal, restoring the original state of the database.

* **Scenario Code:** `@AcquisitionsClosingScenery03`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionsClosingScenery03
  Scenario Outline: Reset modifications on Acquisition Closing (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Acquisition Closing Documentation phase
    And the user clicks on "AcquisitionsClosingPage.btnNewAcquisitionClosing"
    And the user puts "Temporary Supplier" on "AcquisitionsClosingPage.txtSupplierName"
    And the user clicks on "AcquisitionsClosingPage.btnReset"
    Then the system verifies that the text "Temporary Supplier" is not visible
    And the user closes the browser

    Examples:
      | locale     |
      | Portuguese |
      | English    |
```

---

### 4. View Acquisition Closing as a read-only stakeholder
Ensures that users with view-only permissions (e.g., Sponsors) cannot interact with inputs or save modifications. Validates both button disability and input field read-only state.

* **Scenario Code:** `@AcquisitionsClosingScenery04`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionsClosingScenery04
  Scenario: View Acquisition Closing as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Acquisition Closing Documentation phase
    And the user clicks on "AcquisitionsClosingPage.btnViewFirstClosing"
    Then the system verifies that the element "AcquisitionsClosingPage.btnSave" is disabled
    And the system verifies that the element "AcquisitionsClosingPage.txtSupplierName" is disabled
    And the user closes the browser
```

---

### 5. Submit Feedback on Acquisition Closing as a Professor successfully
Validates that the Professor profile can attach feedback and a star rating to the Acquisition Closing document using the global feedback modal. Known Bug added as this feature might not be implemented on this specific screen yet.

* **Scenario Code:** `@AcquisitionsClosingScenery05`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionsClosingScenery05 @KnownBug
  Scenario Outline: Submit Feedback on Acquisition Closing as a Professor successfully (<locale>)
    # Known Bug: Feedback functionality for Professors might be missing from this specific screen.
    When the user logs out
    And the user puts credentials for user "testestakeholder" with password "testestakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Acquisition Closing Documentation phase
    And the user clicks on "AcquisitionsClosingPage.btnViewFirstClosing"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Excellent closure process! " on rich editor "FeedbackComponent.txtComments"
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

### 6. Verify auto-fill Defaults on Acquisition Closing (BR01)
Verifies Business Rule 01, ensuring the system automatically fills the Validator field with the logged-in user upon opening the form. Known Bug added as this feature is currently not working.

* **Scenario Code:** `@AcquisitionsClosingScenery06`
* **Gherkin Syntax:**
```gherkin
  @AcquisitionsClosingScenery06 @KnownBug
  Scenario: Verify auto-fill Defaults on Acquisition Closing (BR01)
    # Known Bug: The system is not auto-filling the Validator and Date fields.
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Acquisition Closing Documentation phase
    And the user clicks on "AcquisitionsClosingPage.btnNewAcquisitionClosing"
    Then the system verifies that the text "Teste" is visible
    And the user closes the browser
```

## 🔗 Related Resources
* [UC71 - Procurement Closure](UC71)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
