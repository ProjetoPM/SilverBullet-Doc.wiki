# RF28 - MaintainCostManagementPlan

Validates the automation of the Cost Management Plan, verifying creation of the plan, Precision rules, Accuracy rules, read-only permissions for the Sponsor profile, Developer access restriction, and feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Cost Management Plan successfully
Verifies the complete flow of creating a new Cost Management Plan, filling in all text fields of the Formulário (Form) tab.

* **Scenario Code:** `@MaintainCostManagementPlanScenery01`
* **Gherkin Syntax:**
```gherkin
@MaintainCostManagementPlanScenery01
Scenario Outline: Create a new Cost Management Plan successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  And the user types "<text>" on rich editor "MaintainCostManagementPlan.txtProcessForCostManagement"
  And the user types "<text>" on rich editor "MaintainCostManagementPlan.txtUnitsOfMeasurement"
  And the user types "<text>" on rich editor "MaintainCostManagementPlan.txtLinkWithOrganizationalProcedures"
  And the user types "<text>" on rich editor "MaintainCostManagementPlan.txtPerformanceMeasurementRules"
  And the user types "<text>" on rich editor "MaintainCostManagementPlan.txtAdditionalDetails"
  And the user clicks on "MaintainCostManagementPlan.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | text  | save_toast                                        |
    | Portuguese | custos      | Teste | Plano de gerenciamento de custos criado com sucesso |
    | English    | costs       | Test  | Cost management plan successfully created          |
```
---

### 2. Create a new Precision successfully
Verifies the complete flow of creating a new Precision rule in the Precisão (Precision) tab, filling in the name, number of decimal places, and toggling the Standard flag.

* **Scenario Code:** `@MaintainCostManagementPlanScenery02`
* **Gherkin Syntax:**
```gherkin
@MaintainCostManagementPlanScenery02
Scenario Outline: Create a new Precision successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  And the user clicks on "MaintainCostManagementPlan.btnPrecision"
  And the user clicks on "MaintainCostManagementPlan.btnAddPrecision"
  And the user puts "<name>" on "MaintainCostManagementPlan.txtName"
  And the user puts "<decimal_places>" on "MaintainCostManagementPlan.txtNumberOfDecimalPlaces"
  And the user clicks on "MaintainCostManagementPlan.btnStandard"
  And the user clicks on "MaintainCostManagementPlan.btnSavePrecision"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | name  | decimal_places | save_toast                   |
    | Portuguese | custos      | Teste | 2               | Precisão criada com sucesso  |
    | English    | costs       | Test  | 2               | Precision created successfully |
```
---

### 3. Create a new Accuracy successfully
Verifies the complete flow of creating a new Accuracy (Exatidão) rule, filling in the name, dragging the Negative and Positive Cost Variation sliders, and toggling the Standard flag.

* **Scenario Code:** `@MaintainCostManagementPlanScenery03`
* **Gherkin Syntax:**
```gherkin
@MaintainCostManagementPlanScenery03
Scenario Outline: Create a new Accuracy successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  And the user clicks on "MaintainCostManagementPlan.btnAccuracy"
  And the user clicks on "MaintainCostManagementPlan.btnAddAccuracy"
  And the user puts "<name>" on "MaintainCostManagementPlan.txtNameAccuracy"
  And the user sets slider "MaintainCostManagementPlan.sldNegativeCostVariation" to 20%
  And the user sets slider "MaintainCostManagementPlan.sldPositiveCostVariation" to 50%
  And the user clicks on "MaintainCostManagementPlan.btnStandardAccuracy"
  And the user clicks on "MaintainCostManagementPlan.btnSaveAccuracy"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | name         | save_toast                    |
    | Portuguese | custos      | Acurácia 1  |  Acurácia criada com sucesso   |
    | English    | costs       | Accuracy 1  |  Accuracy successfully created |
```
---

### 4. View as a read-only Sponsor (Save button should be disabled)
Ensures that users with Sponsor permissions have a read-only view across all three tabs (Formulário, Precisão, Exatidão), with the respective Save controls disabled. On the Form tab the disabled state is visible immediately; on Precision and Accuracy the corresponding "Add" action must be triggered first to open the modal and check the Save button state.

* **Scenario Code:** `@MaintainCostManagementPlanScenery04`
* **Gherkin Syntax:**
```gherkin
@MaintainCostManagementPlanScenery04
Scenario: View as a read-only Sponsor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "custos" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testesec" with password "testesec"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "custos" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  Then the system verifies that the element "MaintainCostManagementPlan.btnSave" is disabled
  And the user clicks on "MaintainCostManagementPlan.btnPrecision"
  And the user clicks on "MaintainCostManagementPlan.btnAddPrecision"
  Then the system verifies that the element "MaintainCostManagementPlan.btnSavePrecision" is disabled
  And the user clicks on "MaintainCostManagementPlan.btnClosePrecision"
  And the user clicks on "MaintainCostManagementPlan.btnAccuracy"
  And the user clicks on "MaintainCostManagementPlan.btnAddAccuracy"
  Then the system verifies that the element "MaintainCostManagementPlan.btnSaveAccuracy" is disabled
  And the user closes the browser
```
---

### 5. Verify Developer has no access to Cost Management Plan
Ensures that users with the Developer role cannot access the Cost Management Plan — the {Costs} card itself is disabled and unreachable.

* **Scenario Code:** `@MaintainCostManagementPlanScenery05`
* **Gherkin Syntax:**
```gherkin
@MaintainCostManagementPlanScenery05
Scenario: Verify Developer has no access to Cost Management Plan
  Given the user switches the application language to "Portuguese"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "custos" on "MaintainCostManagementPlan.txtCosts"
  Then the system verifies that the element "MaintainCostManagementPlan.btnCardCosts" is disabled
  And the user closes the browser
```
---

### 6. Submit Feedback on Cost Management Plan as a Professor
Validates that the Stakeholder profile can successfully submit feedback on the Cost Management Plan, with a confirmation toast displayed after sending.

* **Scenario Code:** `@MaintainCostManagementPlanScenery06`
* **Gherkin Syntax:**
```gherkin
@MaintainCostManagementPlanScenery06
Scenario Outline: Submit Feedback on Cost Management Plan as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainCostManagementPlan.txtCosts"
  And the user clicks on "MaintainCostManagementPlan.btnCardCosts"
  And the user clicks on "MaintainCostManagementPlan.btnFeedback"
  And the user types timestamped text "Great cost management plan! " on rich editor "MaintainCostManagementPlan.txtComments"
  And the user clicks on "MaintainCostManagementPlan.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term | feedback_toast                  |
    | Portuguese | custos      | Feedback atualizado com sucesso |
    | English    | costs       | Feedback updated successfully   |
```
---

## 🔗 Related Resources
* [Maintain Cost Management Plan](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC28)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
