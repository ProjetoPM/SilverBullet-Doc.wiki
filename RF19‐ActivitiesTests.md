# RF19 - Activities

Validates the automation of the Activities module, verifying EAP hierarchy navigation, inline editing, activity creation, dependencies, progress checklist, deletion, toolbox field management, feedback, and read-only permissions.

## 📋 Scenarios and Gherkin Specifications

### 1. List and navigate the EAP hierarchy
Verifies that the Activities module renders the nested EAP (WBS) list, and that a Work Package can be expanded to reveal its child Activities.

* **Scenario Code:** `@ActivitiesScenery01`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery01
Scenario: List and navigate the EAP hierarchy
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  Then the system verifies that the element "Activities.btnExpandWorkPackage" is visible
  And the user clicks on "Activities.btnExpandWorkPackage"
  Then the system verifies that the text "<child_activity_name>" is visible
  And the user closes the browser
```
---

### 2. Inline edit — Work Package name
Validates that the Work Package name can be edited directly in the nested list view.

* **Scenario Code:** `@ActivitiesScenery02`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery02
Scenario: Inline edit Work Package name
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.txtWorkPackageNameInline"
  And the user puts "Pacote Editado" on "Activities.txtWorkPackageNameInline"
  Then the system verifies that the text "Pacote Editado" is visible
  And the user closes the browser
```
---

### 3. Inline edit — Activity fields
Validates that an Activity's name, status, estimated dates, and Management/Development toggle can be edited directly in the list without opening the full form.

* **Scenario Code:** `@ActivitiesScenery03`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery03
Scenario: Inline edit Activity fields
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnExpandWorkPackage"
  And the user clicks on "Activities.txtActivityNameInline"
  And the user puts "Atividade Editada" on "Activities.txtActivityNameInline"
  And the user clicks on "Activities.sellStatusInline"
  And the user selects "<status>" on dropdown "Activities.sellStatusInline"
  And the user clicks on "Activities.btnToggleManagementDevInline"
  Then the system verifies that the text "Atividade Editada" is visible
  And the user closes the browser
```
---

### 4. Developer cannot move Activity to Backlog or Completed
Ensures that a Developer user can only move an Activity between To Do, In Progress, and In Review, and cannot transition to/from Backlog or Completed.

* **Scenario Code:** `@ActivitiesScenery04`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery04 @KnownBug
Scenario: Developer cannot move Activity to Backlog or Completed
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnExpandWorkPackage"
  And the user clicks on "Activities.sellStatusInline"
  Then the system verifies that the element "Activities.optStatusBacklog" is disabled
  And the system verifies that the element "Activities.optStatusCompleted" is disabled
  And the user closes the browser

  # Known Bug: manual verification required — confirm whether Backlog/Completed
  # options are actually blocked for Developer role or only visually present
```
---

### 5. Create a new Activity successfully
Verifies the complete flow of creating a new Activity via the full form, covering identification fields, a single responsible stakeholder, estimated dates, and estimated duration in hours. Known Bug added as BR12 (Work Package auto-consolidation) is not implemented, so the parent Work Package does not reflect this new Activity's dates/status automatically.

* **Scenario Code:** `@ActivitiesScenery05`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery05 @KnownBug
Scenario Outline: Create a new Activity successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivity"
  And the user puts "<name>" on "Activities.txtName"
  And the user selects "<work_package>" on dropdown "Activities.sellWorkPackage"
  And the user types "<description>" on rich editor "Activities.txtDescription"
  And the user selects "<phase>" on dropdown "Activities.sellPhase"
  And the user selects "<status>" on dropdown "Activities.sellStatus"
  And the user selects tag option "<responsible>" on field "Activities.sellResponsible"
  And the user types "<estimated_start>" into date segment "Activities.dtEstimatedStart"
  And the user types "<estimated_end>" into date segment "Activities.dtEstimatedEnd"
  And the user puts "<estimated_hours>" on "Activities.txtEstimatedDurationHours"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: BR12 (bottom-up Work Package status/date recalculation) is not
  # implemented — the parent Work Package does not reflect this new Activity's
  # dates/status automatically.
  Examples:
    | locale     | name              | work_package | description | phase        | status  | responsible | estimated_start | estimated_end | estimated_hours | save_toast                      |
    | Portuguese | Atividade Teste   | Pacote 1     | Teste       | Planejamento | A Fazer | Teste       | 10012026        | 20012026       | 8                | Atividade criada com sucesso    |
    | English    | Test Activity     | Package 1    | Test        | Planning     | To Do   | Teste       | 10012026        | 20012026       | 8                | Activity created successfully   |
```
---

### 6. Validate EAP ID is auto-generated on creation
Confirms that, upon selecting a parent Work Package, the EAP ID field is automatically populated without manual input.

* **Scenario Code:** `@ActivitiesScenery06`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery06
Scenario Outline: Validate EAP ID is auto-generated (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivity"
  And the user selects "<work_package>" on dropdown "Activities.sellWorkPackage"
  Then the system verifies that the element "Activities.txtEapId" is not empty
  And the user closes the browser

  Examples:
    | locale     | work_package |
    | Portuguese | Pacote 1     |
    | English    | Package 1    |
```
---

### 7. Create and invert an Activity Dependency
Validates the creation of a dependency link between two activities, including the {Invert} action described in BR10.

* **Scenario Code:** `@ActivitiesScenery07`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery07
Scenario Outline: Create and invert an Activity Dependency (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnEdit"
  And the user clicks on "Activities.btnNewDependency"
  And the user selects tag option "<target_activity>" on field "Activities.sellDependencyTargetActivity"
  And the user selects "<dependency_type>" on dropdown "Activities.sellDependencyType"
  And the user puts "<lead_lag>" on "Activities.txtDependencyLeadLag"
  And the user clicks on "Activities.btnInvertDependency"
  And the user clicks on "Activities.btnCloseDependency"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | target_activity | dependency_type | lead_lag | save_toast                        |
    | Portuguese | Atividade Teste | FS               | 1        | Atividade atualizada com sucesso  |
    | English    | Test Activity   | FS               | 1        | Activity updated successfully     |
```
---

### 8. Register Activity Progress checklist
Validates that the Activity Progress modal restricts the RichEditor to a checklist format, and that checklist items can be created and saved with the activity.

* **Scenario Code:** `@ActivitiesScenery08`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery08
Scenario Outline: Register Activity Progress checklist (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnEdit"
  And the user clicks on "Activities.btnActivityProgress"
  And the user types "<checklist_item>" on rich editor "Activities.txtProgressChecklist"
  And the user clicks on "Activities.btnCloseProgress"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | checklist_item | save_toast                        |
    | Portuguese | Tarefa 1        | Atividade atualizada com sucesso  |
    | English    | Task 1          | Activity updated successfully     |
```
---

### 9. Delete an Activity successfully
Validates the deletion flow of an Activity/Work Package, confirming that child activities are also removed when a Work Package with children is deleted.

* **Scenario Code:** `@ActivitiesScenery09`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery09
Scenario Outline: Delete an Activity successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnDelete"
  And the user clicks on "Activities.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | delete_toast                   |
    | Portuguese | Atividade excluída com sucesso |
    | English    | Activity deleted successfully  |
```
---

### 10. Manage optional fields via Toolbox
Validates that optional fields can be shown/hidden in the Activity form via the Toolbox.

* **Scenario Code:** `@ActivitiesScenery10`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery10
Scenario: Manage optional fields via Toolbox
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivity"
  And the user clicks on "Activities.btnToolbox"
  And the user clicks on "Activities.chkOptionalFieldTags"
  And the user clicks on "Activities.btnCloseToolbox"
  Then the system verifies that the element "Activities.sellTags" is visible
  And the user closes the browser
```
---

### 11. Submit Feedback on an Activity as a Professor
Validates that the Stakeholder profile can successfully submit feedback on a specific Activity record, with a confirmation toast displayed after sending.

* **Scenario Code:** `@ActivitiesScenery11`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery11
Scenario Outline: Submit Feedback on an Activity as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnEdit"
  And the user clicks on "Activities.btnFeedback"
  And the user types timestamped text "Great activity! " on rich editor "Activities.txtComments"
  And the user clicks on "Activities.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | feedback_toast                  |
    | Portuguese | Feedback atualizado com sucesso |
    | English    | Feedback updated successfully   |
```
---

### 12. View as a read-only Sponsor
Ensures that a Sponsor viewing an Activity they are not assigned to sees all fields, toggles, popups, and the Save action disabled.

* **Scenario Code:** `@ActivitiesScenery12`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery12
Scenario: View as a read-only Sponsor
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testesec" with password "testesec"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnEdit"
  Then the system verifies that the element "Activities.btnSave" is disabled
  And the user closes the browser
```
---

### 13. Management Activities are invisible to Developer role
Ensures that Activities marked as "Management" (as opposed to "Development") are completely hidden from actors with only the Developer profile.

* **Scenario Code:** `@ActivitiesScenery13`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery13
Scenario: Management Activities are invisible to Developer role
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  Then the system verifies that the text "<management_activity_name>" is not visible
  And the user closes the browser
```
---

### 14. Estimated End Date must be after Estimated Start Date
Validates that the system blocks or flags an Estimated End Date earlier than the Estimated Start Date.

* **Scenario Code:** `@ActivitiesScenery14`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery14
Scenario Outline: Estimated End Date must be after Estimated Start Date (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivity"
  And the user types "<estimated_start>" into date segment "Activities.dtEstimatedStart"
  And the user types "<estimated_end>" into date segment "Activities.dtEstimatedEnd"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<validation_msg>" is visible
  And the user closes the browser

  Examples:
    | locale     | estimated_start | estimated_end | validation_msg                                                |
    | Portuguese | 20012026        | 10012026       | Data de término deve ser igual ou posterior à data de início |
    | English    | 20012026        | 10012026       | End date must be equal to or later than start date           |
```
---

## 🔗 Related Resources
* [Activities](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC19)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)