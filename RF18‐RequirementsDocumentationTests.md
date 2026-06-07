  # RF18 - Requirements Documentation Tests

  This page documents the automated test scenarios implemented for **UC18 — Requirements Documentation**.

  These tests validate the management of Requirements and their Acceptance Criteria within the Planning phase.

  ---

  ## 📋 Scenarios and Gherkin Specifications

  ### 1. Manage Requirement
  Validates the full CRUD lifecycle of a Requirement by filling mandatory text fields, selecting options from dropdowns (Priority and Type), editing its description, and deleting it. Uses self-cleaning deletion.

  * **Scenario Code:** `@ReqDocScenery01`
  * **Gherkin Syntax:**
    ```gherkin
    Scenario Outline: Manage Requirement successfully (<locale>)
      Given the user switches the application language to "<locale>"
      And the user creates a timestamped project "ReqDocTest"
      And the user opens the last created project
      When the user navigates to the Requirements Documentation phase
      And the user clicks on "RequirementsDocumentationPage.btnNewRequirement"
      And the user selects "<priority_option>" on dropdown "RequirementsDocumentationPage.btnPriorityDropdown"
      And the user selects "<type_option>" on dropdown "RequirementsDocumentationPage.btnTypeDropdown"
      And the user types "The system must allow users to log in securely." on rich editor "RequirementsDocumentationPage.txtDescription"
      And the user clicks on "RequirementsDocumentationPage.btnSave"
      Then the system verifies that the text "<create_toast>" is visible
      When the user clicks on "RequirementsDocumentationPage.btnEditFirstRequirement"
      And the user clears rich editor "RequirementsDocumentationPage.txtDescription"
      And the user types "Updated description." on rich editor "RequirementsDocumentationPage.txtDescription"
      And the user clicks on "RequirementsDocumentationPage.btnSave"
      Then the system verifies that the text "<update_toast>" is visible
      When the user clicks on "RequirementsDocumentationPage.btnDeleteFirstRequirement"
      And the user clicks on "RequirementsDocumentationPage.btnConfirmDeleteRequirement"
      Then the system verifies that the text "<delete_toast>" is visible
      And the user deletes the last created project
      And the user closes the browser

      Examples:
        | locale     | create_toast | update_toast | delete_toast | priority_option | type_option |
        | Portuguese | criado       | atualizado   | removido     | Alta            | Funcional   |
        | English    | created      | updated      | removed      | High            | Functional  |
    ```

  ---

  ### 2. Validation Rules (Empty Mandatory Field)
  Checks that submitting the requirement form with an empty mandatory field triggers the corresponding validation constraint.

  * **Scenario Code:** `@ReqDocScenery02`
  * **Gherkin Syntax:**
    ```gherkin
    Scenario Outline: Fail to save Requirement with empty mandatory field (<locale>)
      Given the user switches the application language to "<locale>"
      And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
      When the user navigates to the Requirements Documentation phase
      And the user clicks on "RequirementsDocumentationPage.btnNewRequirement"
      And the user clicks on "RequirementsDocumentationPage.btnSave"
      Then the system verifies that the text "<validation_error>" is visible
      And the user closes the browser

      Examples:
        | locale     | validation_error |
        | Portuguese | Obrigatório      |
        | English    | Required         |
    ```

  ---

  ### 3. Manage Acceptance Criteria (Acceptance Criteria Tab)
  Validates the CRUD lifecycle of an Acceptance Criterion within the internal tab.

  * **Scenario Code:** `@ReqDocScenery03`
  * **Gherkin Syntax:**
    ```gherkin
    Scenario Outline: Manage Acceptance Criteria successfully (<locale>)
      Given the user switches the application language to "<locale>"
      And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
      When the user navigates to the Requirements Documentation phase
      And the user clicks on "RequirementsDocumentationPage.btnAcceptanceCriteriaTab"
      And the user clicks on "RequirementsDocumentationPage.btnAddCriteria"
      And the user puts "Valid Login Test" on "RequirementsDocumentationPage.txtCriteriaName"
      And the user puts "Must support email and password." on "RequirementsDocumentationPage.txtCriteriaDescription"
      And the user clicks on "RequirementsDocumentationPage.btnSaveCriteria"
      Then the system verifies that the text "<create_toast>" is visible
      When the user clicks on "RequirementsDocumentationPage.btnEditFirstCriteria"
      And the user puts "Updated description." on "RequirementsDocumentationPage.txtCriteriaDescription"
      And the user clicks on "RequirementsDocumentationPage.btnSaveCriteria"
      Then the system verifies that the text "<update_toast>" is visible
      When the user clicks on "RequirementsDocumentationPage.btnDeleteFirstCriteria"
      And the user clicks on "RequirementsDocumentationPage.btnConfirmDeleteCriteria"
      Then the system verifies that the text "<delete_toast>" is visible
      And the user closes the browser

      Examples:
        | locale     | create_toast | update_toast | delete_toast |
        | Portuguese | criado       | atualizado   | removido     |
        | English    | created      | updated      | removed      |
    ```

  ---

  ### 4. Read-Only State for Restricted Users
  Verifies that users with restricted permission levels (like "testesec") see a disabled save button and read-only rich editor instances when attempting to create a new requirement.

  * **Scenario Code:** `@ReqDocScenery04`
  * **Gherkin Syntax:**
    ```gherkin
    Scenario: View Requirements Documentation as a read-only stakeholder
      When the user logs out
      And the user puts credentials for user "testesec" with password "testesec"
      And the user clicks on "LoginPage.btnLogin"
      And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
      And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
      And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
      And the user navigates to the Requirements Documentation phase
      And the user clicks on "RequirementsDocumentationPage.btnViewFirstRequirement"
      Then the system verifies that the element "RequirementsDocumentationPage.btnSave" is disabled
      And the system verifies that the rich editor "RequirementsDocumentationPage.txtDescription" is read-only
      And the user closes the browser
    ```

  ---

  ### 5. Submit Feedback as a Professor
  Verifies the UC70 global feedback functionality by simulating a Professor account viewing a requirement, filling out a rich text comment, interacting with the 5-star evaluation component, and submitting the feedback successfully.

  * **Scenario Code:** `@ReqDocScenery05`
  * **Gherkin Syntax:**
    ```gherkin
    Scenario Outline: Submit Feedback as a Professor successfully (<locale>)
      When the user logs out
      And the user puts credentials for user "testestakeholder" with password "testestakeholder"
      And the user clicks on "LoginPage.btnLogin"
      And the user switches the application language to "<locale>"
      And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
      And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
      And the user navigates to the Requirements Documentation phase
      And the user clicks on "RequirementsDocumentationPage.btnViewFirstRequirement"
      And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
      And the user types timestamped text "Great requirement, very clear! " on rich editor "FeedbackComponent.txtComments"
      And the user clicks on "FeedbackComponent.btnStar4"
      And the user clicks on "FeedbackComponent.btnSendFeedback"
      Then the system verifies that the text "<feedback_toast>" is visible
      And the user closes the browser

      Examples:
        | locale     | feedback_toast                |
        | Portuguese | sucesso                       |
        | English    | Feedback updated successfully |
    ```

  ---

  ## 🔗 Related Resources
  * [UC18 - Requirements Documentation](UC18)
  * [Return to Functional Requirements](FunctionRequirements)
  * [Testing Framework Overview](AutomatedTestingFramework)
  * [Home](Home)
