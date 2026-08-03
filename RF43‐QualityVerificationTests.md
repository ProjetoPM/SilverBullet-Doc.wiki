# RF42 - Quality CheckList

Validates the automation of the Quality Checklist module, verifying creation, editing, deletion, read-only permissions for Sponsors, professor feedback, validation of mandatory fields, and reset functionality.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Quality Checklist sucessfully
Verifies the complete flow of creating a new Quality Checklist. Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@QualityChecklistScenery01
  Scenario Outline: Create a new Quality Checklist successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnNewQualityCheck"
    And the user clicks on "QualityChecklist.btnActivities"
    And the user clicks on "QualityChecklist.btnActivitiesGet"
    And the user waits for 2 seconds
    And the user types "<text>" on rich editor "QualityChecklist.txtAssociatedDocumentsOrArtifacts"
    And the user types "<text>" on rich editor "QualityChecklist.txtGuidelinesComments"
    And the user clicks on "QualityChecklist.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | text  | save_toast                                  |
      | Portuguese | Qualidade   | teste | Verificação de qualidade criada com sucesso |
      | English    | Quality     | test  | Quality check created successfully          |
```
---

### 2. Edit a Quality Checklist already created. Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@QualityChecklistScenery02
  Scenario Outline: Edit a Quality Checklist successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnEdit"
    And the user types "<text>" on rich editor "QualityChecklist.txtGuidelinesComments"
    And the user clicks on "QualityChecklist.btnSave"
    Then the system verifies that the text "<toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | text                        | toast                                               |
      | Portuguese | Qualidade   | Comentário adicional editado| Verificação de qualidade atualizada com sucesso     |
      | English    | Quality     | Edited additional comment   | Quality check updated successfully                  |
```
---

### 3. Deletar a Quality Checklist sucessfully. Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
 @QualityChecklistScenery03 @KnowBug
  Scenario Outline: Delete a Quality Checklist successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnDelete"
    And the user clicks on "QualityChecklist.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    # Known Bug: Toast displays raw i18n key 'quality verification.deleted'
    # instead of translated message in both Portuguese and English

    Examples:
      | locale     | search_term | delete_toast                                      |
      | Portuguese | Qualidade   | Verificação de qualidade deletada com sucesso     |
      | English    | Quality     | Quality check successfully deleted                |
```
---

### 4. View as a read-only Sponsor a Quality Checklist.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@QualityChecklistScenery04
  Scenario: View as a read-only Sponsor
    Given the user switches the application language to "Portuguese"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Qualidade" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user logs out
    And the user logs in as "teststakeholder" with password "teststakeholder"
    And the user switches the application language to "Portuguese"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "Qualidade" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnView"
    Then the system verifies that the element "QualityChecklist.btnSave" is disabled
    And the user closes the browser
```
---

### 5. Submit Feedback on Quality Checklist as a Professor. Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@QualityChecklistScenery05
  Scenario Outline: Submit Feedback on Quality Checklist as a Professor (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user logs out
    And the user logs in as "testprofessor" with password "testprofessor"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user waits for 2 seconds
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnView"
    And the user clicks on "QualityChecklist.btnFeedback"
    And the user types "<comment>" on rich editor "QualityChecklist.txtComments"
    And the user clicks on "QualityChecklist.btnSendFeedback"
    Then the system verifies that the text "<toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | comment                                    | toast                          |
      | Portuguese | Qualidade   | Verificação bem estruturada, aprovado      | Feedback atualizado com sucesso |
      | English    | Quality     | Well-structured verification, approved     | Feedback updated successfully  |
```
---

### 6. Attempt to save Quality Checklist without Product/Process or Activities (BR02). Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@QualityChecklistScenery06
  Scenario Outline: Attempt to save Quality Checklist without Product/Process or Activities (BR02) (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnNewQualityCheck"
    And the user clicks on "QualityChecklist.btnProduct"
    And the user clicks on "QualityChecklist.btnProductGet"
    And the user waits for 2 seconds
    And the user types "<text>" on rich editor "QualityChecklist.txtAssociatedDocumentsOrArtifacts"
    And the user types "<text>" on rich editor "QualityChecklist.txtGuidelinesComments"
    And the user clicks on "QualityChecklist.btnSave"
    Then the system verifies that the text "<toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | text                | text                             | toast                                        |
      | Portuguese | Qualidade   | teste               | Verificação focada em segurança  | Verificação de qualidade criada com sucesso  |
      | English    | Quality     | teste               | Verification focused on security | Quality check created successfully           |
```
---

### 7. Add an item to the nested "Checked Items" list. Both Portuguese and English locales are tested.

* **Scenario Code:** `@ProjectReportScenery01`
* **Gherkin Syntax:**
```gherkin
@QualityChecklistScenery07
  Scenario Outline: Add an item to the nested "Checked Items" list (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user puts "<search_term>" on "QualityChecklist.txtQuality"
    And the user clicks on "QualityChecklist.btnQualityCheck"
    And the user clicks on "QualityChecklist.btnNewQualityCheck"
    And the user clicks on "QualityChecklist.btnAddItem"
    And the user puts "<item_name>" on "QualityChecklist.txtName"
    And the user puts "<item_observations>" on "QualityChecklist.txtObservations"
    And the user clicks on "QualityChecklist.btnSaveNewItem"
    Then the system verifies that the text "<item_name>" is visible
    And the user closes the browser

    Examples:
      | locale     | search_term | item_name                    | item_observations   |
      | Portuguese | Qualidade   | teste                        | teste               |
      | English    | Quality     | teste                        | test                |
```
---

## 🔗 Related Resources
* [Quality Checklist](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC43)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)





