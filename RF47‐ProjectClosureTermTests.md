# RF47 - ProjectClosureTerm

Validates the automation of the Project Closure Term, verifying creation, editing, read-only permissions for Sponsor and Professor profiles, and feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Project Closure Term
Verifies the complete flow of creating a new Project Closure Term. Known Bug added as the save toast displays a raw i18n key instead of the translated success message in both languages.

* **Scenario Code:** `@ProjectClosureTermScenery01`
* **Gherkin Syntax:**
```gherkin
@ProjectClosureTermScenery01 @KnownBug
Scenario Outline: Create a new Project Closure Term (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  And the user clicks on "ProjectClosureTerm.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'closure_term.updated'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term                      | save_toast                                              |
    | Portuguese | encerramento do projeto          | Termo de encerramento de projeto criado com sucesso     |
    | English    | Project Closure Term             | Project closure document successfully created           |
```
---

### 2. Edit Project Closure Term
Validates the editing flow of an existing Project Closure Term. Known Bug added as the update toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ProjectClosureTermScenery02`
* **Gherkin Syntax:**
```gherkin
@ProjectClosureTermScenery02 @KnownBug
Scenario Outline: Edit Project Closure Term (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  And the user types "<text>" on rich editor "ProjectClosureTerm.txtMainDeviations"
  And the user clicks on "ProjectClosureTerm.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'closure_term.updated'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term                      | text          | save_toast                                              |
    | Portuguese | encerramento do projeto          | Teste Editado | Termo de encerramento de projeto atualizado com sucesso |
    | English    | Project Closure Term             | Test Edited   | Project closure document successfully updated           |
```
---

### 3. View as a read-only Sponsor
Ensures that users with Sponsor permissions have a read-only view of the Project Closure Term, with the Save control disabled. Known Bug added as the {Save} button might not actually be disabled for Sponsors, requiring manual verification.

* **Scenario Code:** `@ProjectClosureTermScenery03`
* **Gherkin Syntax:**
```gherkin
@ProjectClosureTermScenery03 @KnownBug
Scenario: View as a read-only Sponsor
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "encerramento do projeto" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  And the user logs out
  And the user logs in as "teststakeholder" with password "teststakeholder"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "encerramento do projeto" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  Then the system verifies that the element "ProjectClosureTerm.btnSave" is disabled
  And the user closes the browser

  # Known Bug: btnSave might not be disabled for Sponsors — manual verification required
```
---

### 4. Submit Feedback on Project Closure Term as a Professor
Validates that the Stakeholder profile can successfully submit feedback on a Project Closure Term, with a confirmation toast displayed after sending.

* **Scenario Code:** `@ProjectClosureTermScenery04`
* **Gherkin Syntax:**
```gherkin
@ProjectClosureTermScenery04
Scenario Outline: Submit Feedback on Project Closure Term as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  And the user logs out
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  And the user clicks on "ProjectClosureTerm.btnFeedback"
  And the user types timestamped text "Great closure term! " on rich editor "ProjectClosureTerm.txtComments"
  And the user clicks on "ProjectClosureTerm.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term             | feedback_toast                  |
    | Portuguese | encerramento do projeto | Feedback atualizado com sucesso |
    | English    | Project Closure Term    | Feedback updated successfully   |
```
---

### 5. View as a read-only Professor (Save button should be disabled)
Ensures that users with Professor (Stakeholder) permissions have a read-only view of the Project Closure Term, with the Save control disabled. Known Bug added as the {Save} button might not actually be disabled for the Professor profile, requiring manual verification.

* **Scenario Code:** `@ProjectClosureTermScenery05`
* **Gherkin Syntax:**
```gherkin
@ProjectClosureTermScenery05 @KnownBug
Scenario: View as a read-only Professor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "encerramento do projeto" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  And the user logs out
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "encerramento do projeto" on "ProjectClosureTerm.txtProject"
  And the user clicks on "ProjectClosureTerm.btnProjectClosureTerm"
  Then the system verifies that the element "ProjectClosureTerm.btnSave" is disabled
  And the user closes the browser

  # Known Bug: btnSave might not be disabled for Professor — manual verification required
```
---

## 🔗 Related Resources
* [Project Closure Term](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC47)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
