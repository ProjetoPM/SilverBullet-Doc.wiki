# RF37 - ProcurementAssumptions

Validates the automation of the Acquisition Premises (Assumptions and Constraints), verifying creation, editing, deletion, read-only permissions, and feedback validation functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new procurement assumption successfully
Verifies the complete flow of creating a new assumption in the Premises tab. Known Bug added as the save toast displays a raw i18n key instead of the translated success message in both languages.

* **Scenario Code:** `@ProcurementAssumptionsScenery01`
* **Gherkin Syntax:**
```gherkin
@ProcurementAssumptionsScenery01 @KnownBug
Scenario Outline: Create a new procurement assumption successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnAddAssumptions"
  And the user puts "<description>" on "ProcurementAssumptions.txtDescription"
  And the user clicks on "ProcurementAssumptions.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key instead of translated message
  Examples:
    | locale     | search_term  | description | save_toast                          |
    | Portuguese | aquisição    | Teste       | Premissa criada com sucesso         |
    | English    | acquisition  | Test        | Assumption created successfully     |
```
---

### 2. Edit a procurement assumption successfully
Validates the editing flow of an existing assumption. Known Bug added as the update toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ProcurementAssumptionsScenery02`
* **Gherkin Syntax:**
```gherkin
@ProcurementAssumptionsScenery02 @KnownBug
Scenario Outline: Edit a procurement assumption successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnEditRegister"
  And the user puts "<description>" on "ProcurementAssumptions.txtModifyingTest"
  And the user clicks on "ProcurementAssumptions.btnSaveEdit"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key instead of translated message
  Examples:
    | locale     | search_term  | description     | save_toast                          |
    | Portuguese | aquisição    | Teste Editado    | Premissa atualizada com sucesso     |
    | English    | acquisition  | Test Edited      | Assumption updated successfully     |
```
---

### 3. Delete a procurement assumption successfully
Validates the deletion flow of an existing assumption. Known Bug added as the delete toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ProcurementAssumptionsScenery03`
* **Gherkin Syntax:**
```gherkin
@ProcurementAssumptionsScenery03 @KnownBug
Scenario Outline: Delete a procurement assumption successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnDelete"
  And the user clicks on "ProcurementAssumptions.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key instead of translated message
  Examples:
    | locale     | search_term  | delete_toast                        |
    | Portuguese | aquisição    | Premissa excluída com sucesso       |
    | English    | acquisition  | Assumption deleted successfully     |
```
---

### 4. Keep modal open after saving assumption (BR02)
Validates that when the "Keep modal open" checkbox is checked, the modal remains open after saving, allowing continuous data entry as specified in BR02.

* **Scenario Code:** `@ProcurementAssumptionsScenery04`
* **Gherkin Syntax:**
```gherkin
@ProcurementAssumptionsScenery04
Scenario Outline: Keep modal open after saving assumption (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnAddAssumptions"
  And the user clicks on "ProcurementAssumptions.btnKeepModalOpen"
  And the user puts "<description>" on "ProcurementAssumptions.txtDescription"
  And the user clicks on "ProcurementAssumptions.btnSave"
  Then the system verifies that the text "<modal_title>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term  | description | modal_title    |
    | Portuguese | aquisição    | Teste BR02  | Nova Premissa  |
    | English    | acquisition  | Test BR02   | New Assumption |
```
---

### 5. View as a read-only Sponsor (Add and Delete buttons disabled)
Ensures that users with Sponsor permissions have a read-only view of the acquisition premises, with the Add and Delete controls disabled. Marked as Known Bug.

* **Scenario Code:** `@ProcurementAssumptionsScenery05`
* **Gherkin Syntax:**
```gherkin
@ProcurementAssumptionsScenery05 @KnownBug
Scenario: View as a read-only Sponsor (Add and Delete buttons disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "aquisição" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnAddAssumptions"
  And the user puts "Teste Sponsor View" on "ProcurementAssumptions.txtDescription"
  And the user clicks on "ProcurementAssumptions.btnSave"
  And the user waits for 2 seconds
  And the user logs out
  And the user logs in as "teststakeholder" with password "teststakeholder"
  And the user clicks on "ProcurementAssumptions.btnWorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProcurementAssumptions.btnProjectForTestsSponsor"
  And the user puts "aquisição" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  Then the system verifies that the element "ProcurementAssumptions.btnAddAssumptions" is disabled
  And the system verifies that the element "ProcurementAssumptions.btnDelete" is disabled
  And the user closes the browser

  # Known Bug 1: btnAddAssumptions should be disabled for Sponsors per UC37 (item 3.4)
  # but remains visually clickable with no functional effect.
  # Known Bug 2: btnDelete disappears entirely from DOM instead of being disabled.
  # The assertion for btnDelete will fail because the element is not found.
```
---

### 6. Attempt to send feedback without input fails
Validates that the Stakeholder profile cannot send feedback without filling the required review field. The system must display a validation error message.

* **Scenario Code:** `@ProcurementAssumptionsScenery06`
* **Gherkin Syntax:**
```gherkin
@ProcurementAssumptionsScenery06
Scenario: Attempt to send feedback without input fails
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "aquisição" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnAddAssumptions"
  And the user puts "Teste Sponsor View" on "ProcurementAssumptions.txtDescription"
  And the user clicks on "ProcurementAssumptions.btnSave"
  And the user waits for 2 seconds
  And the user logs out
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user clicks on "ProcurementAssumptions.btnWorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProcurementAssumptions.btnProjectForTestsStakeholder"
  And the user puts "aquisição" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementAssumptions.btnAcquisitionPremises"
  And the user clicks on "ProcurementAssumptions.btnView"
  And the user clicks on "ProcurementAssumptions.btnFeedback"
  And the user clicks on "ProcurementAssumptions.btnSendFeedback"
  Then the system verifies that the text "Field [review]: Invalid input" is visible
  And the user closes the browser
```
---



## 🔗 Related Resources
* [Maintain Procurement Assumptions and Constraints](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC37#uc37---maintain-procurement-assumptions-and-constraints)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
