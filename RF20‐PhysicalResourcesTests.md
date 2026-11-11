# RF20 - Physical Resources

Validates the automation of the Physical Resources module (Procurement → Resources tab), covering the hierarchical list with group roll-ups, the payment-driven values, the payment grid (single, multiple and Pay All), the Paid/Pending synchronization, Quick Pay, the group and cascade delete rules and the role-based access. The scenarios use the seeded `ResourcesForTests` project, which holds the tree `Consumíveis › Incentivo › Café / Pizza / Bonificação` and `Duráveis › HD 2 TB` with known paid and pending payments.

## 📋 Scenarios and Gherkin Specifications

### 1. List the resources hierarchy with the group roll-ups
Verifies Flow 3.1 and **BR01**: the seeded tree gets the WBS ids (`1`, `1.1`, `1.1.1`), the group `Incentivo` mixes Project and Activity resources (type **Both**) and rolls up its internal resources: Total Estimated Value `1.020,00` (150 + 270 + 600), `3/5` paid payments and the next pending payment `180,00` due on 15/04/2026. The `Duráveis` group has every payment paid, so it shows **Paid**.

* **Scenario Code:** `@PhysicalResourcesScenery01`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery01
Scenario Outline: List the resources hierarchy with the group roll-ups (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  When the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnExpandAll"
  Then the system verifies that the text "1.1.1" is visible
  And the system verifies that the text "Café" is visible
  And the system verifies that the text "<both>" is visible
  And the system verifies that the text "<incentive_estimated>" is visible
  And the system verifies that the text "3/5" is visible
  And the system verifies that the text "<next_payment_date>" is visible
  And the system verifies that the text "<durables_estimated>" is visible
  And the system verifies that the text "<paid>" is visible
  And the user closes the browser

  Examples:
    | locale     | both  | incentive_estimated | next_payment_date | durables_estimated | paid |
    | Portuguese | Ambos | 1.020,00            | 15/04/2026        | 480,00             | Pago |
    | English    | Both  | 1,020.00            | 4/15/26           | 480.00             | Paid |
```
---

### 2. Create a resource whose values come from its payments
Verifies Flows 3.3 and 3.4 with **BR02** and **BR05**: a resource with a total quantity of 4 and one pending payment of 200,00 shows an Estimated Value of 200,00, a per unit value of 50,00 and a Scheduled Value of 200,00. The resource is saved and then deleted.

* **Scenario Code:** `@PhysicalResourcesScenery02`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery02
Scenario Outline: Create a resource whose values come from its payments (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user puts "RF20 Monitor" on "PhysicalResourcesPage.txtName"
  And the user selects tag option "Unidades" on field "PhysicalResourcesPage.txtUnitOfMeasure"
  And the user puts "4" on "PhysicalResourcesPage.txtTotalQuantity"
  And the user puts "200" on "PhysicalResourcesPage.txtNewPaymentEstimatedValue"
  And the user types "10102026" into date segment "PhysicalResourcesPage.txtNewPaymentEstimatedDateSegment"
  And the user clicks on "PhysicalResourcesPage.btnAddPayment"
  Then the system verifies if the user matches "<estimated>" on "PhysicalResourcesPage.lblEstimatedTotal"
  And the system verifies if the user matches "<per_unit>" on "PhysicalResourcesPage.lblEstimatedPerUnit"
  And the system verifies if the user matches "<estimated>" on "PhysicalResourcesPage.lblScheduledTotal"
  When the user clicks on "PhysicalResourcesPage.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  When the user clicks on "PhysicalResourcesPage.btnDeleteByName" replacing with "RF20 Monitor"
  And the user clicks on "PhysicalResourcesPage.btnConfirmModal"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | estimated | per_unit | save_toast                     | delete_toast                   |
    | Portuguese | 200,00    | 50,00    | Recurso criado com sucesso!    | Recurso excluído com sucesso   |
    | English    | 200.00    | 50.00    | Resource created successfully! | Resource deleted successfully  |
```
---

### 3. Generate monthly installments with Multiple Payments
Verifies Flow 3.5 and **BR09**: three monthly installments of 100,00 are generated from 10/10/2026, adding up to an Estimated Value of 300,00. Nothing is saved.

* **Scenario Code:** `@PhysicalResourcesScenery03`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery03
Scenario Outline: Generate monthly installments with Multiple Payments (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user clicks on "PhysicalResourcesPage.btnMultiplePayments"
  And the user puts "100" on "PhysicalResourcesPage.txtMultipleValue"
  And the user puts "3" on "PhysicalResourcesPage.txtMultipleCount"
  And the user types "10102026" into date segment "PhysicalResourcesPage.txtMultipleFirstDateSegment"
  And the user clicks on "PhysicalResourcesPage.btnMultipleAdd"
  Then the system verifies if the user matches "3" on "PhysicalResourcesPage.lblThirdPaymentNumber"
  And the system verifies if the user matches "<estimated>" on "PhysicalResourcesPage.lblEstimatedTotal"
  And the user closes the browser

  Examples:
    | locale     | estimated |
    | Portuguese | 300,00    |
    | English    | 300.00    |
```
---

### 4. Pay every pending payment at once
Verifies Flow 3.6 and **BR07** (status-driven): **{Pay All}** marks both pending payments as paid and fills their realized values with the estimated ones, so the Realized Value becomes 150,00. Nothing is saved.

* **Scenario Code:** `@PhysicalResourcesScenery04`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery04
Scenario Outline: Pay every pending payment at once (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user puts "100" on "PhysicalResourcesPage.txtNewPaymentEstimatedValue"
  And the user types "10102026" into date segment "PhysicalResourcesPage.txtNewPaymentEstimatedDateSegment"
  And the user clicks on "PhysicalResourcesPage.btnAddPayment"
  And the user puts "50" on "PhysicalResourcesPage.txtNewPaymentEstimatedValue"
  And the user types "11112026" into date segment "PhysicalResourcesPage.txtNewPaymentEstimatedDateSegment"
  And the user clicks on "PhysicalResourcesPage.btnAddPayment"
  And the user clicks on "PhysicalResourcesPage.btnPayAll"
  Then the system verifies if the user matches "<realized>" on "PhysicalResourcesPage.lblRealizedTotal"
  And the system verifies if the user matches "<paid>" on "PhysicalResourcesPage.btnFirstPaymentStatus"
  And the system verifies if the user matches "<paid>" on "PhysicalResourcesPage.btnSecondPaymentStatus"
  And the user closes the browser

  Examples:
    | locale     | realized | paid |
    | Portuguese | 150,00   | Pago |
    | English    | 150.00   | Paid |
```
---

### 5. Ask for confirmation before setting a paid payment back to pending
Verifies **BR07** (Paid → Pending): marking a payment as paid fills its realized value (80,00); setting it back to pending asks for confirmation and, once confirmed, clears the realized data, so the value returns to the Scheduled Value. Nothing is saved.

* **Scenario Code:** `@PhysicalResourcesScenery05`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery05
Scenario Outline: Ask for confirmation before setting a paid payment back to pending (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user puts "80" on "PhysicalResourcesPage.txtNewPaymentEstimatedValue"
  And the user types "10102026" into date segment "PhysicalResourcesPage.txtNewPaymentEstimatedDateSegment"
  And the user clicks on "PhysicalResourcesPage.btnAddPayment"
  And the user clicks on "PhysicalResourcesPage.btnFirstPaymentStatus"
  Then the system verifies if the user matches "<realized>" on "PhysicalResourcesPage.lblRealizedTotal"
  When the user clicks on "PhysicalResourcesPage.btnFirstPaymentStatus"
  Then the system verifies that the text "<revert_title>" is visible
  When the user clicks on "PhysicalResourcesPage.btnConfirmModal"
  Then the system verifies if the user matches "<pending>" on "PhysicalResourcesPage.btnFirstPaymentStatus"
  And the system verifies if the user matches "<scheduled>" on "PhysicalResourcesPage.lblScheduledTotal"
  And the user closes the browser

  Examples:
    | locale     | realized | revert_title          | pending  | scheduled |
    | Portuguese | 80,00    | Marcar como pendente? | Pendente | 80,00     |
    | English    | 80.00    | Mark as pending?      | Pending  | 80.00     |
```
---

### 6. Pay the next pending payment with Quick Pay
Verifies Flow 3.2: **{Quick Pay}** on the list pays the next pending payment of a new resource after a confirmation, showing `1/1` paid payments. The resource is deleted at the end.

* **Scenario Code:** `@PhysicalResourcesScenery06`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery06
Scenario Outline: Pay the next pending payment with Quick Pay (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user puts "RF20 Licença" on "PhysicalResourcesPage.txtName"
  And the user selects tag option "Unidades" on field "PhysicalResourcesPage.txtUnitOfMeasure"
  And the user puts "1" on "PhysicalResourcesPage.txtTotalQuantity"
  And the user puts "300" on "PhysicalResourcesPage.txtNewPaymentEstimatedValue"
  And the user types "10102026" into date segment "PhysicalResourcesPage.txtNewPaymentEstimatedDateSegment"
  And the user clicks on "PhysicalResourcesPage.btnAddPayment"
  And the user clicks on "PhysicalResourcesPage.btnSave"
  And the system verifies that the text "<save_toast>" is visible
  When the user clicks on "PhysicalResourcesPage.btnQuickPayByName" replacing with "RF20 Licença"
  And the user clicks on "PhysicalResourcesPage.btnConfirmModal"
  Then the system verifies that the text "<paid_toast>" is visible
  And the system verifies that the text "1/1" is visible
  When the user clicks on "PhysicalResourcesPage.btnDeleteByName" replacing with "RF20 Licença"
  And the user clicks on "PhysicalResourcesPage.btnConfirmModal"
  Then the system verifies that the text "<delete_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                     | paid_toast                       | delete_toast                  |
    | Portuguese | Recurso criado com sucesso!    | Pagamento registrado com sucesso | Recurso excluído com sucesso  |
    | English    | Resource created successfully! | Payment registered successfully  | Resource deleted successfully |
```
---

### 7. Block a resource with payments from being used as a group
Verifies **BR01**: `Café` already has payments, so it is disabled in the Group selection and cannot become a group.

* **Scenario Code:** `@PhysicalResourcesScenery07`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery07
Scenario: Block a resource with payments from being used as a group
  Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  When the user clicks on "PhysicalResourcesPage.ddlGroup"
  Then the system verifies that the element "PhysicalResourcesPage.optGroupCafe" is disabled
  And the user closes the browser
```
---

### 8. Delete a group together with its internal resources
Verifies Flow 3.7 and **BR06**: deleting the group `RF20 Grupo` also deletes its internal resource `RF20 Filho`.

* **Scenario Code:** `@PhysicalResourcesScenery08`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery08
Scenario Outline: Delete a group together with its internal resources (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user puts "RF20 Grupo" on "PhysicalResourcesPage.txtName"
  And the user selects tag option "Unidades" on field "PhysicalResourcesPage.txtUnitOfMeasure"
  And the user clicks on "PhysicalResourcesPage.btnSave"
  And the system verifies that the text "<save_toast>" is visible
  And the user clicks on "PhysicalResourcesPage.btnNewResource"
  And the user puts "RF20 Filho" on "PhysicalResourcesPage.txtName"
  And the user selects "RF20 Grupo" on dropdown "PhysicalResourcesPage.ddlGroup"
  And the user selects tag option "Unidades" on field "PhysicalResourcesPage.txtUnitOfMeasure"
  And the user clicks on "PhysicalResourcesPage.btnSave"
  And the system verifies that the text "<save_toast>" is visible
  When the user clicks on "PhysicalResourcesPage.btnDeleteByName" replacing with "RF20 Grupo"
  And the user clicks on "PhysicalResourcesPage.btnConfirmModal"
  Then the system verifies that the text "<delete_toast>" is visible
  When the user clicks on "PhysicalResourcesPage.btnExpandAll"
  Then the system verifies that the text "RF20 Filho" is not visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                     | delete_toast                  |
    | Portuguese | Recurso criado com sucesso!    | Recurso excluído com sucesso  |
    | English    | Resource created successfully! | Resource deleted successfully |
```
---

### 9. Block the Resources tab for a Stakeholder
Verifies the Permissions Matrix: a Stakeholder opens the Procurement module but the Resources tab is disabled.

* **Scenario Code:** `@PhysicalResourcesScenery09`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery09
Scenario: Block the Resources tab for a Stakeholder
  When the user logs out
  And the user puts credentials for user "teststakeholder" with password "teststakeholder"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user puts "Acquisitions" on "NavPage.inputPhaseSearch"
  And the user clicks on "PhysicalResourcesPage.btnAcquisitionsCard"
  Then the system verifies that the element "PhysicalResourcesPage.btnResourcesTab" is disabled
  And the user closes the browser
```
---

### 10. View a resource as a Professor without editing it
Verifies Flows 3.9 and 3.10: a Professor opens a resource in read-only mode, without the **{Save}** action and the payment grid actions.

* **Scenario Code:** `@PhysicalResourcesScenery10`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery10
Scenario: View a resource as a Professor without editing it
  When the user logs out
  And the user puts credentials for user "testprofessor" with password "testprofessor"
  And the user clicks on "LoginPage.btnLogin"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnExpandAll"
  And the user clicks on "PhysicalResourcesPage.btnEditByName" replacing with "Café"
  Then the system verifies that the element "PhysicalResourcesPage.btnSave" is disabled
  And the system verifies that the text "Pagar Tudo" is not visible
  And the system verifies that the text "Pay All" is not visible
  And the user closes the browser
```
---

### 11. View a resource as a Developer without editing it
Verifies the Permissions Matrix: a Developer reaches the Resources tab (the only Procurement tab available to the role) and opens a resource in read-only mode, without the **{Save}** action and the payment grid actions.

* **Scenario Code:** `@PhysicalResourcesScenery11`
* **Gherkin Syntax:**
```gherkin
@PhysicalResourcesScenery11
Scenario: View a resource as a Developer without editing it
  When the user logs out
  And the user puts credentials for user "testdeveloper" with password "testdeveloper"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Testdeveloper" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ResourcesForTests"
  And the user navigates to the Physical Resources phase
  And the user clicks on "PhysicalResourcesPage.btnExpandAll"
  And the user clicks on "PhysicalResourcesPage.btnEditByName" replacing with "Café"
  Then the system verifies that the element "PhysicalResourcesPage.btnSave" is disabled
  And the system verifies that the text "Pagar Tudo" is not visible
  And the system verifies that the text "Pay All" is not visible
  And the user closes the browser
```
---

## 🔗 Related Resources
* [UC20 - Physical Resources](UC20)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
