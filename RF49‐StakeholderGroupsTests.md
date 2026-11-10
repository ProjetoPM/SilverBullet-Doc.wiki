# RF49 - Stakeholder Groups

Validates the automation of the Stakeholder Groups module, verifying the groups list and real-time search, the creation and editing of groups through modals, the self-reference and circular prevention rules (BR01), the automatic superior group generation (BR02), the member conflict resolution flow, the reset action, the deletion of groups with and without subordinates, and the Professor's read-only visualization and feedback.

## 📋 Scenarios and Gherkin Specifications

### 1. Groups list shows Name, Direct Superior and Members columns
Verifies that the "Groups" tab of the Stakeholders module renders the groups list grid with the Name, Direct Superior and Members columns (Flow 3.1). **Known Bug:** the current screen does not display the Direct Superior column.

* **Scenario Code:** `@StakeholderGroupsScenery01`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery01 @KnownBug
Scenario Outline: Groups list shows Name, Direct Superior and Members columns (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  Then the system verifies that the text "<col_name>" is visible
  And the system verifies that the text "<col_superior>" is visible
  And the system verifies that the text "<col_members>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | col_name | col_superior    | col_members |
    | Portuguese | Partes Interessadas | Nome     | Superior Direto | Membros     |
    | English    | Stakeholders        | Name     | Direct Superior | Members     |
```
---

### 2. Filter groups with the real-time search field
Verifies that the real-time search field filters the groups grid, showing the matching group and the empty-state message when no group matches (Flow 3.1).

* **Scenario Code:** `@StakeholderGroupsScenery02`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery02
Scenario Outline: Filter groups with the real-time search field (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Grupo Busca" into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user waits for 2 seconds
  And the user types "Grupo Busca" into field "StakeholderGroups.txtSearch"
  Then the system verifies that the text "Grupo Busca" is visible
  And the user types "Inexistente XYZ" into field "StakeholderGroups.txtSearch"
  And the system verifies that the text "<empty_msg>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | empty_msg                   |
    | Portuguese | Partes Interessadas | Nenhum conteúdo encontrado. |
    | English    | Stakeholders        | No content found.           |
```
---

### 3. Create a group with all mandatory fields
Verifies the complete group creation flow (Flow 3.2) via the creation modal, covering the group name, the Direct Superior selection and the members selection, with the new group displayed in the list.

* **Scenario Code:** `@StakeholderGroupsScenery03`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery03
Scenario Outline: Create a group with all mandatory fields (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Gerentes" into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user selects tag option "PI Beta" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  Then the system verifies that the text "<success_toast>" is visible
  And the system verifies that the text "Gerentes" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | success_toast              |
    | Portuguese | Partes Interessadas | Grupo criado com sucesso   |
    | English    | Stakeholders        | Group created successfully |
```
---

### 4. Try to create a group without mandatory fields
Ensures that the system blocks the creation of a group when the mandatory fields are empty, displaying the required field message and no success toast.

* **Scenario Code:** `@StakeholderGroupsScenery04`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery04
Scenario Outline: Try to create a group without mandatory fields (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<success_toast>" is not visible
  And the system verifies that the text "<required_msg>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | success_toast              | required_msg      |
    | Portuguese | Partes Interessadas | Grupo criado com sucesso   | Campo obrigatório |
    | English    | Stakeholders        | Group created successfully | Required field    |
```
---

### 5. Try to create a group with whitespace-only name
Ensures that the system does not accept a group name composed only of whitespace, and that no success toast is displayed.

* **Scenario Code:** `@StakeholderGroupsScenery05`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery05
Scenario Outline: Try to create a group with whitespace-only name (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types " " into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<success_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | success_toast              |
    | Portuguese | Partes Interessadas | Grupo criado com sucesso   |
    | English    | Stakeholders        | Group created successfully |
```
---

### 6. A group cannot be selected as its own Direct Superior
Validates BR01: when editing a group with the superior type set to Group, the group itself is not listed as an option in the Direct Superior dropdown.

* **Scenario Code:** `@StakeholderGroupsScenery06`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery06 @BR01
Scenario: A group cannot be selected as its own Direct Superior
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "Partes Interessadas" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnEditByName" replacing with "Gerentes"
  And the user clicks on "StakeholderGroups.btnSuperiorTypeGroup"
  And the user clicks on "StakeholderGroups.cmbDirectSuperior"
  Then the system verifies that the element "StakeholderGroups.optSuperiorGerentes" is not visible
  And the user closes the browser
```
---

### 7. A member of the group cannot be selected as its Direct Superior
Validates BR01: a stakeholder selected as a member of the group is not listed as an option in the Direct Superior dropdown of that same group.

* **Scenario Code:** `@StakeholderGroupsScenery07`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery07 @BR01
Scenario: A member of the group cannot be selected as its Direct Superior
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "Partes Interessadas" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Grupo BR01" into field "StakeholderGroups.txtName"
  And the user selects tag option "PI Beta" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSuperiorTypeStakeholder"
  And the user clicks on "StakeholderGroups.cmbDirectSuperior"
  Then the system verifies that the element "StakeholderGroups.optSuperiorPIBeta" is not visible
  And the user closes the browser
```
---

### 8. Selecting a stakeholder without group as Direct Superior auto-creates a group
Validates BR02: selecting as Direct Superior a stakeholder that does not belong to any group automatically generates a new group named after that stakeholder, displaying the corresponding Instant Feedback.

* **Scenario Code:** `@StakeholderGroupsScenery08`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery08 @BR02
Scenario Outline: Selecting a PI without group as Direct Superior auto-creates a group (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Equipe Dev" into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  Then the system verifies that the text "<auto_group_toast>" is visible
  And the system verifies that the text "PI Gamma" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | auto_group_toast                         |
    | Portuguese | Partes Interessadas | Grupo do superior criado automaticamente |
    | English    | Stakeholders        | Superior group created automatically     |
```
---

### 9. Conflict - Confirm with stakeholder checked moves it to the new group
Validates Flow 3.3 (Save and Replace): when a selected member already belongs to another group, the conflict modal is displayed and confirming with the stakeholder checked moves it to the new group.

* **Scenario Code:** `@StakeholderGroupsScenery09`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery09
Scenario Outline: Conflict - Confirm with PI checked moves it to the new group (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Grupo Conflito Replace" into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Alpha" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  Then the system verifies that the text "<conflict_msg>" is visible
  And the user clicks on "StakeholderGroups.btnSaveAndReplace"
  And the system verifies that the text "<success_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | conflict_msg                                   | success_toast              |
    | Portuguese | Partes Interessadas | Partes Interessadas já pertencem a outro grupo | Grupo criado com sucesso   |
    | English    | Stakeholders        | Stakeholders already belong to another group   | Group created successfully |
```
---

### 10. Conflict - Confirm with stakeholder unchecked keeps it in the original group
Validates Flow 3.3 (Save and Keep): unchecking the conflicting stakeholder in the conflict modal and confirming saves the group only with the non-conflicting members, keeping the stakeholder in its original group.

* **Scenario Code:** `@StakeholderGroupsScenery10`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery10
Scenario Outline: Conflict - Confirm with PI unchecked keeps it in the original group (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Grupo Conflito Keep" into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Beta" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  Then the system verifies that the text "<conflict_msg>" is visible
  And the user clicks on "StakeholderGroups.chkConflictStakeholder"
  And the user clicks on "StakeholderGroups.btnSaveAndKeep"
  And the system verifies that the text "<success_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | conflict_msg                                   | success_toast              |
    | Portuguese | Partes Interessadas | Partes Interessadas já pertencem a outro grupo | Grupo criado com sucesso   |
    | English    | Stakeholders        | Stakeholders already belong to another group   | Group created successfully |
```
---

### 11. Conflict - Cancel returns to the Create/Edit modal
Validates Flow 3.3 (Cancel): cancelling the conflict modal aborts the save process and returns the user to the creation modal, with no success toast displayed.

* **Scenario Code:** `@StakeholderGroupsScenery11`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery11
Scenario Outline: Conflict - Cancel returns to the Create/Edit modal (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnNewGroup"
  And the user types "Grupo Conflito Cancel" into field "StakeholderGroups.txtName"
  And the user selects "PI Gamma" on dropdown "StakeholderGroups.cmbDirectSuperior"
  And the user selects tag option "PI Beta" on field "StakeholderGroups.cmbMembers"
  And the user clicks on "StakeholderGroups.btnSave"
  And the user clicks on "StakeholderGroups.btnCancelConflict"
  And the user waits for 2 seconds
  Then the system verifies that the text "<success_toast>" is not visible
  And the system verifies that the element "StakeholderGroups.txtName" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | success_toast              |
    | Portuguese | Partes Interessadas | Grupo criado com sucesso   |
    | English    | Stakeholders        | Group created successfully |
```
---

### 12. Reset restores last saved values without closing the modal
Validates Flow 3.6: the Reset action discards ongoing modifications and restores the last saved values without closing the editing modal.

* **Scenario Code:** `@StakeholderGroupsScenery12`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery12
Scenario: Reset restores last saved values without closing the modal
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "Partes Interessadas" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnEditByName" replacing with "Gerentes"
  And the user types "Nome Alterado" into field "StakeholderGroups.txtName"
  And the user clicks on "StakeholderGroups.btnReset"
  Then the system verifies that the element "StakeholderGroups.txtName" is visible
  And the user clicks on "StakeholderGroups.btnSave"
  And the user waits for 2 seconds
  And the system verifies that the text "Nome Alterado" is not visible
  And the system verifies that the text "Gerentes" is visible
  And the user closes the browser
```
---

### 13. Delete a group without subordinates
Validates Flow 3.4: deleting a group that is not a Direct Superior of any other group displays the standard confirmation modal and permanently removes the group from the list.

* **Scenario Code:** `@StakeholderGroupsScenery13`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery13
Scenario Outline: Delete a group without subordinates (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnDeleteByName" replacing with "Grupo Conflito Keep"
  And the user clicks on "StakeholderGroups.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the system verifies that the text "Grupo Conflito Keep" is not visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | delete_toast               |
    | Portuguese | Partes Interessadas | Grupo excluído com sucesso |
    | English    | Stakeholders        | Group deleted successfully |
```
---

### 14. Delete a group that is Direct Superior shows subordinate warning
Validates Flow 3.5: deleting a group that acts as Direct Superior of other groups displays a specialized warning about the subordinate groups, which fall to the root of the EAPI after the deletion (BR03).

* **Scenario Code:** `@StakeholderGroupsScenery14`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery14
Scenario Outline: Delete a group that is Direct Superior shows subordinate warning (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnDeleteByName" replacing with "PI Gamma"
  Then the system verifies that the text "<subordinate_warning>" is visible
  And the user clicks on "StakeholderGroups.btnConfirmDelete"
  And the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | subordinate_warning        | delete_toast               |
    | Portuguese | Partes Interessadas | possui grupos subordinados | Grupo excluído com sucesso |
    | English    | Stakeholders        | has subordinate groups     | Group deleted successfully |
```
---

### 15. Professor views groups in read-only mode
Validates Flow 3.7 and the Permissions Matrix: the Professor views the groups with the New Group action disabled, and opening a group shows all fields in read-only mode, without the Save and Reset actions.

* **Scenario Code:** `@StakeholderGroupsScenery15`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery15
Scenario: Professor views groups in read-only mode
  Given the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "Portuguese"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "Partes Interessadas" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  Then the system verifies that the element "StakeholderGroups.btnNewGroup" is disabled
  And the user clicks on "StakeholderGroups.btnEditByName" replacing with "Gerentes"
  And the system verifies that the element "StakeholderGroups.txtName" is disabled
  And the system verifies that the element "StakeholderGroups.btnSave" is not visible
  And the system verifies that the element "StakeholderGroups.btnReset" is not visible
  And the user closes the browser
```
---

### 16. Professor sends feedback on a specific group
Validates Flow 3.8: the Professor opens a specific group record and triggers the Feedback action inside the modal to evaluate that item, as parameterized in UC70.

* **Scenario Code:** `@StakeholderGroupsScenery16`
* **Gherkin Syntax:**
```gherkin
@StakeholderGroupsScenery16
Scenario Outline: Professor sends feedback on a specific group (<locale>)
  Given the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user types "<stakeholder_search>" into field "StakeholderGroups.txtStakeholderGroup"
  And the user clicks on "StakeholderGroups.btnCardStakeholders"
  And the user clicks on "StakeholderGroups.tabGroups"
  And the user clicks on "StakeholderGroups.btnEditByName" replacing with "Gerentes"
  And the user clicks on "Feedback.btnFeedback"
  And the user types timestamped text "Bom agrupamento! " on rich editor "Feedback.txtComments"
  And the user clicks on "Feedback.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | stakeholder_search  | feedback_toast                  |
    | Portuguese | Partes Interessadas | Feedback atualizado com sucesso |
    | English    | Stakeholders        | Feedback updated successfully   |
```

## 🔗 Related Resources
* [[[Stakeholder Groups](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC49)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC49)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC49)
* [[[Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [[[Testing Framework Overview](https://claude.ai/chat/AutomatedTestingFramework)](https://claude.ai/chat/AutomatedTestingFramework)](AutomatedTestingFramework)
* [[[Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)