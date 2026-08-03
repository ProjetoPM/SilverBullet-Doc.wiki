# RF38 - ProcurementStatement

Validates the automation of the Acquisition Work Statement (SOW), verifying creation, editing, deletion, read-only permissions, and feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new acquisition specification successfully
Verifies the complete flow of creating a new acquisition specification. Known Bug added as the save toast displays a raw i18n key instead of the translated success message in both languages.

* **Scenario Code:** `@ProcurementStatementScenery01`
* **Gherkin Syntax:**
```gherkin
@ProcurementStatementScenery01 @KnownBug
Scenario Outline: Create a new acquisition specification successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user clicks on "ProcurementStatement.btnCreateSpecification"
  And the user selects tag option "<contract_type>" on field "ProcurementStatement.sellContractTypes"
  And the user clicks on "ProcurementStatement.sellAssumptions"
  And the user clicks on "ProcurementStatement.btnSelector"
  And the user types "<item_description>" on rich editor "ProcurementStatement.txtItemDescription"
  And the user types "<supplier_criteria>" on rich editor "ProcurementStatement.txtSupplierCriteria"
  And the user types "<schedule>" on rich editor "ProcurementStatement.txtDeliverableSchedule"
  And the user types "<procurement>" on rich editor "ProcurementStatement.txtProcurementManagement"
  And the user clicks on "ProcurementStatement.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'acquisition_work_statement.created'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term  | contract_type | item_description | supplier_criteria | schedule | procurement | save_toast                                      |
    | Portuguese | aquisição    | Fixo          | Teste            | Teste             | Teste    | Teste       | Especificação de aquisição criada com sucesso   |
    | English    | acquisition  | Fixed         | Test             | Test              | Test     | Test        | Acquisition specification created successfully  |
```
---

### 2. Edit an acquisition specification successfully
Validates the editing flow of an existing acquisition specification. Known Bug added as the update toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ProcurementStatementScenery02`
* **Gherkin Syntax:**
```gherkin
@ProcurementStatementScenery02 @KnownBug
Scenario Outline: Edit an acquisition specification successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user clicks on "ProcurementStatement.btnEditFirstSpecification"
  And the user types "<item_description>" on rich editor "ProcurementStatement.txtItemDescription"
  And the user clicks on "ProcurementStatement.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'acquisition_work_statement.updated'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term  | item_description | save_toast                                          |
    | Portuguese | aquisição    | Teste Editado    | Especificação de aquisição atualizada com sucesso   |
    | English    | acquisition  | Test Edited      | Acquisition specification updated successfully      |
```
---

### 3. Delete an acquisition specification successfully
Validates the deletion flow of an existing acquisition specification. Known Bug added as the delete toast also displays a raw i18n key instead of the translated message.

* **Scenario Code:** `@ProcurementStatementScenery03`
* **Gherkin Syntax:**
```gherkin
@ProcurementStatementScenery03 @KnownBug
Scenario Outline: Delete an acquisition specification successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user clicks on "ProcurementStatement.btnDeleteFirstSpecification"
  And the user clicks on "ProcurementStatement.btnConfirmDelete"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  # Known Bug: Toast displays raw i18n key 'Acquisition work statement.deleted'
  # instead of translated message in both Portuguese and English
  Examples:
    | locale     | search_term  | delete_toast                              |
    | Portuguese | aquisição    | Especificação de aquisição excluída       |
    | English    | acquisition  | Acquisition specification deleted         |
```
---

### 4. View as a read-only Sponsor
Ensures that users with Sponsor permissions have a read-only view of the acquisition specification, with the Save control disabled.

* **Scenario Code:** `@ProcurementStatementScenery04`
* **Gherkin Syntax:**
```gherkin
@ProcurementStatementScenery04
Scenario: View as a read-only Sponsor
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "aquisição" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user logs out
  And the user logs in as "teststakeholder" with password "teststakeholder"
  And the user clicks on "ProcurementAssumptions.btnWorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProcurementStatement.btnProjectForTestsSponsor"
  And the user puts "aquisição" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user clicks on "ProcurementStatement.btnEditFirstSpecification"
  Then the system verifies that the element "ProcurementStatement.btnSave" is disabled
  And the user closes the browser
```
---

### 5. Submit Feedback on Acquisition Specification as a Professor
Validates that the Stakeholder profile can successfully submit feedback on an acquisition specification, with a confirmation toast displayed after sending.

* **Scenario Code:** `@ProcurementStatementScenery05`
* **Gherkin Syntax:**
```gherkin
@ProcurementStatementScenery05
Scenario Outline: Submit Feedback on Acquisition Specification as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnProjectForTests"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user logs out
  And the user logs in as "testprofessor" with password "testprofessor"
  And the user switches the application language to "<locale>"
  And the user clicks on "ProcurementAssumptions.btnWorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProcurementStatement.btnProjectForTestsStakeholder"
  And the user puts "<search_term>" on "ProcurementAssumptions.txtAcquisition"
  And the user clicks on "ProcurementStatement.btnPremisseCard"
  And the user clicks on "ProcurementStatement.btnAcquisitionSpecifications"
  And the user clicks on "ProcurementStatement.btnEditFirstSpecification"
  And the user clicks on "ProcurementStatement.btnFeedback"
  And the user types timestamped text "Great specification! " on rich editor "ProcurementStatement.txtFeedback"
  And the user clicks on "ProcurementStatement.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | feedback_toast                  |
    | Portuguese | aquisição   | Feedback atualizado com sucesso |
    | English    | acquisition | Feedback updated successfully   |
```
---


## 🔗 Related Resources
* [Procurement Statement](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC38)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)




