# RF51 - Stakeholder Breakdown Structure

Validates the automation of the Stakeholder Breakdown Structure (EAPI), verifying that every change made on the Stakeholder Groups module is reflected on the "Breakdown Structure" tab: the creation of groups and automatically generated superior groups, the groups created through member conflict resolution, the renaming of groups, the deletion of groups with and without subordinates, and the empty structure showing only the project root.

## 📋 Scenarios and Gherkin Specifications

### 1. Created group and auto-generated superior group appear on the EAPI
Verifies that a newly created group is displayed on the EAPI and that selecting as Direct Superior a stakeholder without group automatically generates a superior group named after that stakeholder, also displayed on the structure (UC49 - BR02).

* **Scenario Code:** `@StakeholderGroupsEAPI01`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI01
Scenario: Created group and auto-generated superior group appear on the EAPI
  Given the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Gerentes" into field "StakeholderGroups.txtName"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user selects tag option "PI Beta" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSuperiorTypeStakeholder"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "Gerentes" is visible
  And the system verifies that the text "PI Gamma" is visible
  And the user closes the browser
```
---

### 2. Group created through conflict "move" appears on the EAPI
Verifies that a group created through the member conflict resolution, moving the conflicting stakeholder to the new group, is displayed on the EAPI below its superior group (UC49 - Flow 3.3).

* **Scenario Code:** `@StakeholderGroupsEAPI02`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI02
Scenario: Group created through conflict "move" appears on the EAPI
  Given the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Conflito Replace" into field "StakeholderGroups.txtName"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSuperiorTypeGroup"
  And the user selects "Gerentes" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user clicks on "StakeholderGroups.btnSaveAndReplace"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "Conflito Replace" is visible
  And the system verifies that the text "Gerentes" is visible
  And the user closes the browser
```
---

### 3. Group created through conflict "keep" appears on the EAPI
Verifies that a group created through the member conflict resolution, keeping the conflicting stakeholder in its original group, is displayed on the EAPI with only the non-conflicting members (UC49 - Flow 3.3).

* **Scenario Code:** `@StakeholderGroupsEAPI03`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI03
Scenario: Group created through conflict "keep" appears on the EAPI
  Given the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Conflito Keep" into field "StakeholderGroups.txtName"
  And the user selects tag option "PI Beta" on field "StakeholderGroups.cmbMembers"
  And the user selects tag option "PI Delta" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSuperiorTypeGroup"
  And the user selects "Gerentes" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user clicks on "StakeholderGroups.chkConflictStakeholder"
  And the user clicks on "StakeholderGroups.btnSaveAndKeep"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "Conflito Keep" is visible
  And the user closes the browser
```
---

### 4. Renamed group is updated on the EAPI
Ensures that renaming a group is reflected on the EAPI, displaying the new name and no longer displaying the previous one.

* **Scenario Code:** `@StakeholderGroupsEAPI04`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI04
Scenario: Renamed group is updated on the EAPI
  Given the user clicks on "StakeholderGroups.btnEditByName" replacing with "Conflito Replace"
  And the user types "Grupo Editado" into field "StakeholderGroups.txtName"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "Grupo Editado" is visible
  And the system verifies that the text "Conflito Replace" is not visible
  And the user closes the browser
```
---

### 5. Deleted group without subordinates disappears from the EAPI
Validates that deleting a group that is not a Direct Superior of any other group removes it from the EAPI, keeping the remaining groups on the structure (UC49 - Flow 3.4).

* **Scenario Code:** `@StakeholderGroupsEAPI05`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI05
Scenario: Deleted group without subordinates disappears from the EAPI
  Given the user clicks on "StakeholderGroups.btnDeleteByName" replacing with "Conflito Keep"
  And the user clicks on "StakeholderGroups.btnConfirmDelete"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "Conflito Keep" is not visible
  And the system verifies that the text "Gerentes" is visible
  And the user closes the browser
```
---

### 6. Deleted superior group disappears and its subordinates stay on the EAPI
Validates that deleting a group that acts as Direct Superior removes it from the EAPI while its subordinate groups remain on the structure, falling to the project root (UC49 - Flow 3.5 / BR03).

* **Scenario Code:** `@StakeholderGroupsEAPI06`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI06
Scenario: Deleted superior group disappears and its subordinates stay on the EAPI
  Given the user clicks on "StakeholderGroups.btnDeleteByName" replacing with "PI Gamma"
  And the user clicks on "StakeholderGroups.btnConfirmDelete"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "PI Gamma" is not visible
  And the system verifies that the text "Gerentes" is visible
  And the system verifies that the text "Grupo Editado" is visible
  And the user closes the browser
```
---

### 7. EAPI shows only the project root after all groups are deleted
Ensures that after deleting all remaining groups the EAPI displays only the project root, with no group nodes on the structure.

* **Scenario Code:** `@StakeholderGroupsEAPI07`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsEAPI07
Scenario: EAPI shows only the project root after all groups are deleted
  Given the user clicks on "StakeholderGroups.btnDeleteByName" replacing with "Grupo Editado"
  And the user clicks on "StakeholderGroups.btnConfirmDelete"
  And the user waits for 2 seconds
  And the user clicks on "StakeholderGroups.btnDeleteByName" replacing with "Gerentes"
  And the user clicks on "StakeholderGroups.btnConfirmDelete"
  And the user waits for 2 seconds
  When the user clicks on "StakeholderGroups.tabBreakdownStructure"
  And the user waits for 2 seconds
  Then the system verifies that the text "ProjectForTests" is visible
  And the system verifies that the text "Gerentes" is not visible
  And the system verifies that the text "Grupo Editado" is not visible
  And the user closes the browser
```

## 🔗 Related Resources
* [[[Stakeholder Breakdown Structure](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC51)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC51)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC51)
* [[[Stakeholder Groups](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC49)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC49)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC49)
* [[[Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [[[Testing Framework Overview](https://claude.ai/chat/AutomatedTestingFramework)](https://claude.ai/chat/AutomatedTestingFramework)](AutomatedTestingFramework)
* [[[Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)