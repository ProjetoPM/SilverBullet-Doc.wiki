# RF19 - Activities

Validates the automation of the Activities module, verifying activity creation through the full form, Work Management (hours and finances per stakeholder), stakeholder cost line removal, form editing, inline editing, and required field validation.

## 📋 Scenarios and Gherkin Specifications

### 1. Create an Activity successfully
Verifies the complete flow of creating a new Activity via the full form, covering name, Work Package, description, phase, milestone, a single responsible stakeholder, status, estimated start/end dates, and estimated duration in hours.

* **Scenario Code:** `@ActivitiesScenery01`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery01
Scenario Outline: Create an Activity successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user puts "Automated Test Activity" on "Activities.txtName"
  And the user clicks on "Activities.btnOpenPack"
  And the user clicks on "Activities.btnSelectPack"
  And the user types "Activity created by automated test" on rich editor "Activities.txtDescription"
  And the user clicks on "Activities.btnOpenPhase"
  And the user clicks on "Activities.btnSelectPhase"
  And the user clicks on "Activities.btnOpenMilestone"
  And the user clicks on "Activities.btnSelectMilestone"
  And the user presses the key "Escape"
  And the user clicks on "Activities.btnOpenStakeholder"
  And the user clicks on "Activities.btnSelectStakeholder"
  And the user presses the key "Escape"
  And the user clicks on "Activities.btnOpenStatus"
  And the user clicks on "Activities.btnSelectStatus"
  And the user presses the key "Escape"
  And the user clicks on "Activities.btnCalendar"
  And the user clicks on "Activities.btnDayStart"
  And the user clicks on "Activities.btnCalendarr"
  And the user clicks on "Activities.btnDayFinal"
  And the user clicks on "Activities.btnOpenTimeWork"
  And the user puts "10" on "Activities.txtEstimatedTime"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                    |
    | Portuguese | Atividade criada com sucesso  |
    | English    | Activity created successfully |
```
---

### 2. Create an Activity filling the Work Management section
Validates the Work Management section (Flow 3.4) during activity creation: hourly rate, overtime percentage, estimated hours, realized hours, and realized overtime hours of the assigned stakeholder. The created Activity is deleted at the end as cleanup.

* **Scenario Code:** `@ActivitiesScenery02`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery02
Scenario Outline: Create an Activity filling the Work Management section (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user puts "Automated Work Management Activity" on "Activities.txtName"
  And the user clicks on "Activities.btnOpenPack"
  And the user clicks on "Activities.btnPack"
  And the user types "Activity with work management" on rich editor "Activities.txtDescription"
  And the user clicks on "Activities.btnOpenPhase"
  And the user clicks on "Activities.btnSelectPhase"
  And the user clicks on "Activities.btnOpenMilestone"
  And the user clicks on "Activities.btnSelectMilestone"
  And the user clicks on "Activities.btnOpenStakeholder"
  And the user clicks on "Activities.btnSelectStakeholder"
  And the user clicks on "Activities.btnOpenStatus"
  And the user clicks on "Activities.btnSelectStatus"
  And the user clicks on "Activities.btnCalendar"
  And the user clicks on "Activities.btnDayStart"
  And the user clicks on "Activities.btnCalendarr"
  And the user clicks on "Activities.btnDayFinal"
  And the user clicks on "Activities.btnOpenTimeWork"
  And the user puts "50" on "Activities.txtTime"
  And the user puts "30" on "Activities.txtExtraTime"
  And the user puts "20" on "Activities.txtEstimatedTime"
  And the user puts "15" on "Activities.txtRealizedTime"
  And the user puts "5" on "Activities.txtOvertime"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user clicks on "Activities.btnDelete"
  And the user clicks on "Activities.btnConfirmDelete"
  And the user closes the browser

  Examples:
    | locale     | save_toast                    |
    | Portuguese | Atividade criada com sucesso  |
    | English    | Activity created successfully |
```
---

### 3. Remove a stakeholder cost line from the Work Management section
Validates that the cost line of an assigned stakeholder can be removed from the Work Management section, making its hour inputs no longer available.

* **Scenario Code:** `@ActivitiesScenery03`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery03
Scenario Outline: Remove a stakeholder cost line from the Work Management section (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user clicks on "Activities.btnOpenStakeholder"
  And the user clicks on "Activities.btnSelectStakeholder"
  And the user clicks on "Activities.btnOpenTimeWork"
  And the user clicks on "Activities.btnCost"
  And the user clicks on "Activities.btnDeleteCost"
  Then the system verifies that the element "Activities.txtEstimatedTime" is not visible
  And the user closes the browser

  Examples:
    | locale     |
    | Portuguese |
    | English    |
```
---

### 4. Edit an Activity successfully through the form
Validates that an existing Activity can be edited through the full form and saved, with a confirmation toast displayed after the update.

* **Scenario Code:** `@ActivitiesScenery04`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery04
Scenario Outline: Edit an Activity successfully through the form (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnEdit"
  And the user puts "Updated Activity Name" on "Activities.txtName"
  And the user clicks on "Activities.btnSave"
  Then the system verifies that the text "<update_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | update_toast                     |
    | Portuguese | Atividade atualizada com sucesso |
    | English    | Activity updated successfully    |
```
---

### 5. Edit the Activity name inline on the table
Validates that the Activity name can be edited directly in the table view (inline edition), without opening the full form.

* **Scenario Code:** `@ActivitiesScenery05`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery05
Scenario Outline: Edit the Activity name inline on the table (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNameLine"
  And the user puts "Inline Updated Name" on "Activities.btnNameLine"
  And the user presses the key "Enter"
  Then the system verifies that the text "<update_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | update_toast                     |
    | Portuguese | Atividade atualizada com sucesso |
    | English    | Activity updated successfully    |
```
---

### 6. Try to create an Activity with all fields empty
Ensures that the system blocks the creation of an Activity when the form is submitted with all fields empty, and that no success toast is displayed.

* **Scenario Code:** `@ActivitiesScenery06`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery06
Scenario Outline: Try to create an Activity with all fields empty (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user clicks on "Activities.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                    |
    | Portuguese | Atividade criada com sucesso  |
    | English    | Activity created successfully |
```
---

### 7. Try to create an Activity without the name
Ensures that the system blocks the creation of an Activity when the required Name field is left empty, even if all other required fields are filled.

* **Scenario Code:** `@ActivitiesScenery07`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery07
Scenario Outline: Try to create an Activity without the name (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user clicks on "Activities.btnOpenPack"
  And the user clicks on "Activities.btnPack"
  And the user types "Activity without name" on rich editor "Activities.txtDescription"
  And the user clicks on "Activities.btnOpenPhase"
  And the user clicks on "Activities.btnSelectPhase"
  And the user clicks on "Activities.btnOpenMilestone"
  And the user clicks on "Activities.btnSelectMilestone"
  And the user clicks on "Activities.btnOpenStakeholder"
  And the user clicks on "Activities.btnSelectStakeholder"
  And the user clicks on "Activities.btnOpenStatus"
  And the user clicks on "Activities.btnSelectStatus"
  And the user clicks on "Activities.btnCalendar"
  And the user clicks on "Activities.btnDayStart"
  And the user clicks on "Activities.btnCalendarr"
  And the user clicks on "Activities.btnDayFinal"
  And the user clicks on "Activities.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                    |
    | Portuguese | Atividade criada com sucesso  |
    | English    | Activity created successfully |
```
---

### 8. Try to create an Activity without a Work Package
Validates BR04: an Activity cannot exist independently at the root level, so the system must block its creation when no parent Work Package is selected.

* **Scenario Code:** `@ActivitiesScenery08`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery08
Scenario Outline: Try to create an Activity without a Work Package (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user puts "Activity without work package" on "Activities.txtName"
  And the user types "Activity without work package" on rich editor "Activities.txtDescription"
  And the user clicks on "Activities.btnOpenPhase"
  And the user clicks on "Activities.btnSelectPhase"
  And the user clicks on "Activities.btnOpenMilestone"
  And the user clicks on "Activities.btnSelectMilestone"
  And the user clicks on "Activities.btnOpenStakeholder"
  And the user clicks on "Activities.btnSelectStakeholder"
  And the user clicks on "Activities.btnOpenStatus"
  And the user clicks on "Activities.btnSelectStatus"
  And the user clicks on "Activities.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                    |
    | Portuguese | Atividade criada com sucesso  |
    | English    | Activity created successfully |
```
---

### 9. Try to create an Activity with a whitespace-only name
Ensures that the system treats whitespace-only text in the Name and Description fields as empty, blocking the creation of the Activity.

* **Scenario Code:** `@[Activities](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC19)Scenery09`
* **Gherkin Syntax:**
```gherkin
@ActivitiesScenery09
Scenario Outline: Try to create an Activity with a whitespace-only name (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Atividade" on "Activities.txtCardActivities"
  And the user clicks on "Activities.btnCardActivities"
  And the user clicks on "Activities.btnNewActivities"
  And the user puts " " on "Activities.txtName"
  And the user clicks on "Activities.btnOpenPack"
  And the user clicks on "Activities.btnPack"
  And the user types " " on rich editor "Activities.txtDescription"
  And the user clicks on "Activities.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                    |
    | Portuguese | Atividade criada com sucesso  |
    | English    | Activity created successfully |
```
---

## 🔗 Related Resources
* [Activities](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC19)
* [[Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [[Testing Framework Overview](https://claude.ai/chat/AutomatedTestingFramework)](AutomatedTestingFramework)
* [[Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)