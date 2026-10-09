# RF69 - Stakeholder Labor Costs

Validates the automation of the Stakeholder Labor Costs module, verifying cost creation and deletion, cost editing, resetting changes inside the modal, the locked stakeholder field on edition, and required field and positive-value validation.

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Stakeholder Cost successfully
Verifies the complete flow of creating a new Stakeholder Cost via the modal, covering the affected stakeholder, effective start date, hourly rate, and overtime bonus. The created record is then deleted as cleanup, confirming the deletion flow (Flow 3.4).

* **Scenario Code:** `@StakeholderCostScenery01`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery01
Scenario Outline: Create and Delete a Stakeholder Cost successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnNewCost"
  And the user clicks on "StakeholderCost.btnOpenStakeholder"
  And the user clicks on "StakeholderCost.btnSelectStakeholder"
  And the user clicks on "StakeholderCost.btnExpec"
  And the user clicks on "StakeholderCost.btnCalendar"
  And the user clicks on "StakeholderCost.btnDayStart"
  And the user puts "50" on "StakeholderCost.txtTimeCost"
  And the user puts "30" on "StakeholderCost.txtExtraTime"
  And the user clicks on "StakeholderCost.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user clicks on "StakeholderCost.btnSelectCost"
  And the user clicks on "StakeholderCost.btnDelete"
  And the user clicks on "StakeholderCost.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search | save_toast                | delete_toast               |
    | Portuguese | sta    | Custo criado com sucesso  | Custo excluído com sucesso |
    | English    | Sta    | Cost created successfully | Cost deleted successfully  |
```
---

### 2. Edit a Stakeholder Cost successfully
Validates that an existing Stakeholder Cost can be edited through the modal (hourly rate and overtime bonus) and saved, with a confirmation toast displayed after the update.

* **Scenario Code:** `@StakeholderCostScenery02`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery02
Scenario Outline: Edit a Stakeholder Cost successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnEdit"
  And the user puts "75" on "StakeholderCost.txtTimeCost"
  And the user puts "40" on "StakeholderCost.txtExtraTime"
  And the user clicks on "StakeholderCost.btnSave"
  Then the system verifies that the text "<update_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search              | update_toast                 |
    | Portuguese | Partes interessadas | Custo atualizado com sucesso |
    | English    | Stakeholders        | Cost updated successfully    |
```
---

### 3. Reset the changes made on the Stakeholder Cost modal
Validates Flow 3.5: the {Reset} action discards the in-progress modifications and restores the last saved values without closing the modal, so no update is persisted.

* **Scenario Code:** `@StakeholderCostScenery03`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery03
Scenario Outline: Reset the changes made on the Stakeholder Cost modal (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnEdit"
  And the user puts "999" on "StakeholderCost.txtTimeCost"
  And the user clicks on "StakeholderCost.btnReset"
  Then the system verifies that the element "StakeholderCost.btnSave" is visible
  And the system verifies that the text "<update_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | search              | update_toast                 |
    | Portuguese | Partes interessadas | Custo atualizado com sucesso |
    | English    | Stakeholders        | Cost updated successfully    |
```
---

### 4. Stakeholder field is locked when editing a cost
Validates BR01: when editing an existing cost record, the "Affected Stakeholders" field must be strictly locked (disabled) and pre-filled with the current stakeholder.

* **Scenario Code:** `@StakeholderCostScenery04`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery04
Scenario Outline: Stakeholder field is locked when editing a cost (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnEdit"
  Then the system verifies that the element "StakeholderCost.btnOpenStakeholder" is disabled
  And the user closes the browser

  Examples:
    | locale     | search              |
    | Portuguese | Partes interessadas |
    | English    | Stakeholders        |
```
---

### 5. Try to create a Stakeholder Cost with all fields empty
Ensures that the system blocks the creation of a Stakeholder Cost when the modal is submitted with all fields empty, and that no success toast is displayed.

* **Scenario Code:** `@StakeholderCostScenery05`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery05
Scenario Outline: Try to create a Stakeholder Cost with all fields empty (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnNewCost"
  And the user clicks on "StakeholderCost.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | search              | save_toast                |
    | Portuguese | Partes interessadas | Custo criado com sucesso  |
    | English    | Stakeholders        | Cost created successfully |
```
---

### 6. Try to create a Stakeholder Cost without a stakeholder
Ensures that the system blocks the creation of a Stakeholder Cost when the required "Affected Stakeholders" field is left empty, even if the date, hourly rate, and overtime bonus are filled.

* **Scenario Code:** `@StakeholderCostScenery06`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery06
Scenario Outline: Try to create a Stakeholder Cost without a stakeholder (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnNewCost"
  And the user clicks on "StakeholderCost.btnCalendar"
  And the user clicks on "StakeholderCost.btnDayStart"
  And the user puts "50" on "StakeholderCost.txtTimeCost"
  And the user puts "30" on "StakeholderCost.txtExtraTime"
  And the user clicks on "StakeholderCost.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | search              | save_toast                |
    | Portuguese | Partes interessadas | Custo criado com sucesso  |
    | English    | Stakeholders        | Cost created successfully |
```
---

### 7. Try to create a Stakeholder Cost without the effective start date
Ensures that the system blocks the creation of a Stakeholder Cost when the required "Effective Start Date" is left empty, even if the stakeholder, hourly rate, and overtime bonus are filled.

* **Scenario Code:** `@StakeholderCostScenery07`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery07
Scenario Outline: Try to create a Stakeholder Cost without the effective start date (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnNewCost"
  And the user clicks on "StakeholderCost.btnOpenStakeholder"
  And the user clicks on "StakeholderCost.btnSelectStakeholder"
  And the user presses the key "Escape"
  And the user puts "50" on "StakeholderCost.txtTimeCost"
  And the user puts "30" on "StakeholderCost.txtExtraTime"
  And the user clicks on "StakeholderCost.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | search              | save_toast                |
    | Portuguese | Partes interessadas | Custo criado com sucesso  |
    | English    | Stakeholders        | Cost created successfully |
```
---

### 8. Try to create a Stakeholder Cost with zero hourly rate and overtime bonus
Validates BR02: the "Hourly Rate" and "Overtime Bonus" fields must strictly accept values greater than zero, so the system blocks the creation when both are set to zero.

* **Scenario Code:** `@StakeholderCostScenery08`
* **Gherkin Syntax:**
```gherkin
@StakeholderCostScenery08
Scenario Outline: Try to create a Stakeholder Cost with zero hourly rate and overtime bonus (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderCost.txtStakeholder"
  And the user clicks on "StakeholderCost.btnStakeholderCost"
  And the user clicks on "StakeholderCost.btnNewCost"
  And the user clicks on "StakeholderCost.btnOpenStakeholder"
  And the user clicks on "StakeholderCost.btnSelectStakeholder"
  And the user presses the key "Escape"
  And the user clicks on "StakeholderCost.btnCalendar"
  And the user clicks on "StakeholderCost.btnDayStart"
  And the user puts "0" on "StakeholderCost.txtTimeCost"
  And the user puts "0" on "StakeholderCost.txtExtraTime"
  And the user clicks on "StakeholderCost.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | search              | save_toast                |
    | Portuguese | Partes interessadas | Custo criado com sucesso  |
    | English    | Stakeholders        | Cost created successfully |
```
---

## 🔗 Related Resources
* [[Stakeholder Labor Costs](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC69)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC69)
* [[Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [[Testing Framework Overview](https://claude.ai/chat/AutomatedTestingFramework)](AutomatedTestingFramework)
* [[Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)