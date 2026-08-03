# RF40 - Questions (Issue Log)
This document contains the automated test scenarios for the Questions (Issue Log) feature (UC40), covering mandatory fields, CRUD operations, business rules regarding dates and status, and read-only/feedback behaviors.

## 📋 Scenarios and Gherkin Specifications

### 1. Validate mandatory fields on Questions
Validates that attempting to save without filling the required fields triggers validation messages.
* **Scenario Code:** @QuestionsScenery01
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery01
  Scenario Outline: Validate mandatory fields on Questions (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnNewQuestion"
    And the user clicks on "QuestionsPage.btnSave"
    Then the system verifies that the text "<required_msg>" is visible
    And the user closes the browser

    Examples:
      | locale     | required_msg |
      | Portuguese | Obrigatório  |
      | English    | Required     |
```

---

### 2. Create and Delete Issue successfully
Fills all necessary fields including rich text editors and custom tag selects, bypassing the Identification Date bug by typing it manually, then deletes the created issue. Marked as @KnownBug due to date validation issues and fallback translation toasts.
* **Scenario Code:** @QuestionsScenery02
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery02 @KnownBug
  Scenario Outline: Create and Delete Issue successfully (<locale>)
    # Known Bug: The toast uses a fallback i18n key instead of the translated specific text.
    # Known Bug: Identification Date comes pre-filled but throws a validation error on save unless manually typed.
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "QuestionsCreateDeleteTest"
    And the user opens the last created project
    When the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnNewQuestion"
    And the user selects tag option "Technical" on field "QuestionsPage.txtType"
    And the user selects tag option "High" on field "QuestionsPage.txtPriority"
    And the user types "01012026" into date segment "QuestionsPage.txtIdentificationDateSegment"
    And the user types "A critical issue occurred" on rich editor "QuestionsPage.txtDescription"
    And the user types "Rebooted server" on rich editor "QuestionsPage.txtSolutionAdopted"
    And the user types "Discussed in meeting" on rich editor "QuestionsPage.txtCommentHistory"
    And the user clicks on "QuestionsPage.btnSave"
    Then the system verifies that the text "<create_toast>" is visible
    And the user clicks on "QuestionsPage.btnDeleteFirstQuestion"
    And the user clicks on "QuestionsPage.btnConfirmDeleteQuestion"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | create_toast               | delete_toast                 |
      | Portuguese | Questão criada com sucesso | Questão removida com sucesso |
      | English    | Question created successfully | Question deleted successfully |
```

---

### 3. Edit an existing Issue successfully
Modifies the description and identification date of an existing "Teste" question. Marked as @KnownBug due to the fallback toast.
* **Scenario Code:** @QuestionsScenery03
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery03 @KnownBug
  Scenario Outline: Edit an existing Issue successfully (<locale>)
    # Known Bug: The toast uses a fallback i18n key instead of the translated specific text.
    # Operating on the existing "Teste" question inside ProjectForTests.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnEditFirstQuestion"
    And the user types " - Updated impact" on rich editor "QuestionsPage.txtDescription"
    And the user types "02022026" into date segment "QuestionsPage.txtIdentificationDateSegment"
    And the user clicks on "QuestionsPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | update_toast                   |
      | Portuguese | Questão atualizada com sucesso |
      | English    | Question updated successfully  |
```

---

### 4. Business Rule - Identification Date cannot be in the future
Verifies that if the user manually attempts to type a date greater than today, a specific validation message is shown below the field.
* **Scenario Code:** @QuestionsScenery04
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery04
  Scenario Outline: Business Rule - Identification Date cannot be in the future (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnNewQuestion"
    And the user types "12312099" into date segment "QuestionsPage.txtIdentificationDateSegment"
    And the user clicks on "QuestionsPage.btnSave"
    Then the system verifies that the text "<date_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | date_error |
      | Portuguese | Data deve ser menor ou igual a |
      | English    | Date must be smaller than or equal to |
```

---

### 5. Business Rule - Automatic Status Update
Verifies BR01: The system automatically locks the issue status to "Unresolved", but linking a "Done" activity transitions it to "Resolved".
* **Scenario Code:** @QuestionsScenery05
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery05
  Scenario Outline: Business Rule - Automatic Status Update (<locale>)
    # Verifies BR01: Status is calculated by linked activities
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnNewQuestion"
    Then the system verifies that the text "<unresolved_status>" is visible
    And the user selects the first option on tag field "QuestionsPage.txtActionsTaken"
    Then the system verifies that the text "<resolved_status>" is visible
    And the user closes the browser

    Examples:
      | locale     | unresolved_status | resolved_status |
      | Portuguese | Não resolvido     | Resolvido       |
      | English    | Unresolved        | Resolved        |
```

---

### 6. Reset changes without saving
Inputs temporary text into the description field and triggers the Reset action. Verifies that the text disappears and isn't saved.
* **Scenario Code:** @QuestionsScenery06
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery06
  Scenario: Reset changes without saving
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnNewQuestion"
    And the user types "Temporary Description Text" on rich editor "QuestionsPage.txtDescription"
    And the user clicks on "QuestionsPage.btnReset"
    Then the system verifies that the text "Temporary Description Text" is not visible
    And the user closes the browser
```

---

### 7. View Issue Log as a read-only stakeholder
Ensures a stakeholder with read-only permissions cannot save a question and their text fields appear as read-only.
* **Scenario Code:** @QuestionsScenery07
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery07
  Scenario: View Issue Log as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnViewFirstQuestion"
    Then the system verifies that the element "QuestionsPage.btnSave" is disabled
    And the system verifies that the rich editor "QuestionsPage.txtDescription" is read-only
    And the user closes the browser
```

---

### 8. Submit Feedback on Issue Log as a Professor successfully
Logs in as a Professor, enters the details of an existing Question, and evaluates it by providing feedback text and a star rating.
* **Scenario Code:** @QuestionsScenery08
* **Gherkin Syntax:**
```gherkin
  @QuestionsScenery08
  Scenario Outline: Submit Feedback on Issue Log as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Questions phase
    And the user clicks on "QuestionsPage.btnViewFirstQuestion"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great issue log! " on rich editor "FeedbackComponent.txtComments"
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
* [UC40 - Issue Log](UC40)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
