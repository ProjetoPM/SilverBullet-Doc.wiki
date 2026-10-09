# RF48 - Stakeholder Remuneration

Validates the automation of the Stakeholder Remuneration module, verifying the global remuneration list, the Quick Pay flow for multiple stakeholders, the individual stakeholder remuneration view, and the read-only visualization of an existing payment.

## 📋 Scenarios and Gherkin Specifications

### 1. Open the global remuneration list
Verifies that the "Remuneration" tab of the Stakeholders module renders the global remuneration list, with the Quick Pay action available to the Project Manager (Flow 3.1).

* **Scenario Code:** `@StakeholderRemunerationScenery01`
* **Gherkin Syntax:**
```gherkin
@StakeholderRemunerationScenery01
Scenario Outline: Open the global remuneration list (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderRemuneration.txtStakeholder"
  And the user clicks on "StakeholderRemuneration.btnCardStakeholder"
  And the user clicks on "StakeholderRemuneration.btnRemuneration"
  Then the system verifies that the text "<quick_pay_button>" is visible
  And the user closes the browser

  Examples:
    | locale     | search              | quick_pay_button  |
    | Portuguese | Partes interessadas | Pagar Rapidamente |
    | English    | Stakeholders        | Quick Pay         |
```
---

### 2. Create a Quick Payment successfully
Verifies the complete Quick Pay flow (Flow 3.2) via the batch payment modal, covering the payment date, the payment type, and the selection of the stakeholder to be paid, with the pending activities auto-filled in the table.

* **Scenario Code:** `@StakeholderRemunerationScenery02`
* **Gherkin Syntax:**
```gherkin
@StakeholderRemunerationScenery02
Scenario Outline: Create a Quick Payment successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderRemuneration.txtStakeholder"
  And the user clicks on "StakeholderRemuneration.btnCardStakeholder"
  And the user clicks on "StakeholderRemuneration.btnRemuneration"
  And the user clicks on "StakeholderRemuneration.btnNewRemuneration"
  And the user clicks on "StakeholderRemuneration.btnCalendar"
  And the user clicks on "StakeholderRemuneration.btnDayStart"
  And the user clicks on "StakeholderRemuneration.btnOpenPayment"
  And the user clicks on "StakeholderRemuneration.btnSelectPayment"
  And the user clicks on "StakeholderRemuneration.btnOpenStakeholderPayment"
  And the user clicks on "StakeholderRemuneration.btnSelectStakeholder"
  And the user clicks on "StakeholderRemuneration.btnExpec"
  And the user clicks on "StakeholderRemuneration.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search              | save_toast                   |
    | Portuguese | Partes interessadas | Pagamento criado com sucesso |
    | English    | Stakeholders        | Payment created successfully |
```
---

### 3. Try to create a Quick Payment without selecting a stakeholder
Ensures that the system blocks the creation of a Quick Payment when no stakeholder is selected, and that no success toast is displayed.

* **Scenario Code:** `@StakeholderRemunerationScenery03`
* **Gherkin Syntax:**
```gherkin
@StakeholderRemunerationScenery03
Scenario Outline: Try to create a Quick Payment without selecting a stakeholder (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderRemuneration.txtStakeholder"
  And the user clicks on "StakeholderRemuneration.btnCardStakeholder"
  And the user clicks on "StakeholderRemuneration.btnRemuneration"
  And the user clicks on "StakeholderRemuneration.btnNewRemuneration"
  And the user clicks on "StakeholderRemuneration.btnSave"
  And the user waits for 2 seconds
  Then the system verifies that the text "<save_toast>" is not visible
  And the user closes the browser

  Examples:
    | locale     | search              | save_toast                   |
    | Portuguese | Partes interessadas | Pagamento criado com sucesso |
    | English    | Stakeholders        | Payment created successfully |
```
---

### 4. Open the individual remuneration view of a stakeholder
Validates Flow 3.3: from the global list, the edit/view action of a stakeholder row opens the individual view, where the New Payment action is available.

* **Scenario Code:** `@StakeholderRemunerationScenery04`
* **Gherkin Syntax:**
```gherkin
@StakeholderRemunerationScenery04
Scenario Outline: Open the individual remuneration view of a stakeholder (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderRemuneration.txtStakeholder"
  And the user clicks on "StakeholderRemuneration.btnCardStakeholder"
  And the user clicks on "StakeholderRemuneration.btnRemuneration"
  And the user clicks on "StakeholderRemuneration.btnEdit"
  Then the system verifies that the text "<new_payment_button>" is visible
  And the user closes the browser

  Examples:
    | locale     | search              | new_payment_button |
    | Portuguese | Partes interessadas | Novo Pagamento     |
    | English    | Stakeholders        | New Payment        |
```
---

### 5. View an existing payment in read-only mode
Validates Flow 3.5: clicking {View} on a payment opens the payment modal strictly in read-only mode, with the Save action disabled.

* **Scenario Code:** `@StakeholderRemunerationScenery05`
* **Gherkin Syntax:**
```gherkin
@StakeholderRemunerationScenery05
Scenario Outline: View an existing payment in read-only mode (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "<search>" on "StakeholderRemuneration.txtStakeholder"
  And the user clicks on "StakeholderRemuneration.btnCardStakeholder"
  And the user clicks on "StakeholderRemuneration.btnRemuneration"
  And the user clicks on "StakeholderRemuneration.btnEdit"
  And the user clicks on "StakeholderRemuneration.btnView"
  Then the system verifies that the element "StakeholderRemuneration.btnSave" is disabled
  And the user closes the browser

  Examples:
    | locale     | search              |
    | Portuguese | Partes interessadas |
    | English    | Stakeholders        |
```
---

## 🔗 Related Resources
* [[Stakeholder Remuneration](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC48)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC48)
* [[Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [[Testing Framework Overview](https://claude.ai/chat/AutomatedTestingFramework)](AutomatedTestingFramework)
* [[Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)