# RF46 - ChangeLog

Validates the automation of the Change Log, verifying creation, editing, deletion, read-only permissions for Sponsor and Professor profiles, and feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Change Log entry successfully
Verifies the complete flow of creating a new Change Log entry. Known Bug added as the save toast displays a raw i18n key instead of the translated success message in both languages.

* **Scenario Code:** `@ChangeLogScenery01`
* **Gherkin Syntax:**
```gherkin
@ChangeLogScenery01 @KnownBug
Scenario Outline: Create a new Change Log entry successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user clicks on "ChangeLog.btnNewChange"
  And the user clicks on "ChangeLog.btnRequester"
  And the user clicks on "ChangeLog.btnRequesterGet"
  And the user clicks on "ChangeLog.btnStatus"
  And the user clicks on "ChangeLog.btnStatusGet"
  And the user clicks on "ChangeLog.btnType"
  And the user clicks on "ChangeLog.btnTypeGet"
  And the user types "<text>" on rich editor "ChangeLog.txtDescription"
  And the user types "<text>" on rich editor "ChangeLog.txtProjectManagerOpinion"
  And the user types "<text>" on rich editor "ChangeLog.txtOpinion"
  And the user types "<text>" on rich editor "ChangeLog.txtComment"
  And the user clicks on "ChangeLog.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'change.created'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term     | text  | save_toast                          |
    | Portuguese | mudanças        | Teste | Alteração criada com sucesso        |
    | English    | change          | Test  | Change created successfully         |
```
---

### 2. Edit a Change Log entry successfully
Validates the editing flow of an existing Change Log entry. Known Bug added as the update toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ChangeLogScenery02`
* **Gherkin Syntax:**
```gherkin
@ChangeLogScenery02 @KnownBug
Scenario Outline: Edit a Change Log entry successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user clicks on "ChangeLog.btnEdit"
  And the user types "<text>" on rich editor "ChangeLog.txtDescription"
  And the user clicks on "ChangeLog.btnSaveChangesEdit"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'change.updated'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term | text          | save_toast                          |
    | Portuguese | mudanças    | Teste Editado | Alteração atualizada com sucesso    |
    | English    | change      | Test Edited   | Change updated successfully         |
```
---

### 3. Delete a Change Log entry successfully
Validates the deletion flow of an existing Change Log entry. Known Bug added as the delete toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ChangeLogScenery03`
* **Gherkin Syntax:**
```gherkin
@ChangeLogScenery03 @KnownBug
Scenario Outline: Delete a Change Log entry successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user clicks on "ChangeLog.btnDelete"
  And the user clicks on "ChangeLog.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'change.deleted'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term | delete_toast                    |
    | Portuguese | mudanças    | Alteração excluída com sucesso  |
    | English    | change      | Change deleted successfully     |
```
---

### 4. View as a read-only Sponsor (Save button should be disabled)
Ensures that users with Sponsor permissions have a read-only view of the Change Log entry, with the Save control disabled.

* **Scenario Code:** `@ChangeLogScenery04`
* **Gherkin Syntax:**
```gherkin
@ChangeLogScenery04 @KnownBug
Scenario: View as a read-only Sponsor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "mudança" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "teststakeholder" with password "teststakeholder"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "mudança" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user clicks on "ChangeLog.btnView"
  Then the system verifies that the element "ChangeLog.btnSave" is disabled
  And the user closes the browser
```
---

### 5. Submit Feedback on Change Log as a Professor
Validates that the Stakeholder profile can successfully submit feedback on a Change Log entry, with a confirmation toast displayed after sending.

* **Scenario Code:** `@ChangeLogScenery05`
* **Gherkin Syntax:**
```gherkin
@ChangeLogScenery05
Scenario Outline: Submit Feedback on Change Log as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user clicks on "ChangeLog.btnView"
  And the user clicks on "ChangeLog.btnFeedback"
  And the user types timestamped text "Great change! " on rich editor "ChangeLog.txtComments"
  And the user clicks on "ChangeLog.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | feedback_toast                  |
    | Portuguese | mudanças    | Feedback atualizado com sucesso |
    | English    | change      | Feedback updated successfully   |
```
---

### 6. View as a read-only Sponsor (Save button should be disabled)
Ensures that users with Professor (Stakeholder) permissions have a read-only view of the Change Log entry, with the Save control disabled.

* **Scenario Code:** `@ChangeLogScenery06`
* **Gherkin Syntax:**
```gherkin
@ChangeLogScenery06
Scenario: View as a read-only Sponsor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "mudança" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "mudança" on "ChangeLog.txtChanges"
  And the user clicks on "ChangeLog.ChangesCard"
  And the user clicks on "ChangeLog.btnView"
  Then the system verifies that the element "ChangeLog.btnSave" is disabled
  And the user closes the browser
```
---

## 🔗 Related Resources
* [Change Log](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC46)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
