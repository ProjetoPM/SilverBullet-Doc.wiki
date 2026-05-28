# RF11 - Project Charter Tests

This page documents the automated test scenarios implemented for **UC11 — Project Charter (Termo de Abertura do Projeto)**.

These scenarios test the creation, editing, validation constraints, unsaved changes resetting, and read-only view permissions.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create Project Charter for a New Project
Fills in a project charter's mandatory and optional fields for a new project. 

> [!NOTE]
> **Dependency handling:** The project charter requires assigning a **Sponsor** and a **Project Manager** from the project's stakeholders. Since this is a new project, the test automatically registers default stakeholders first before attempting to fill out the charter.

* **Scenario Code:** `@ProjectCharterScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Create Project Charter for a new project
    Given the user creates a timestamped project "CharterTest"
    And the user opens the last created project
    And the user registers the default stakeholders
    And the user navigates to the Project Charter phase of the last created project
    And the user confirms the toolbox if present
    And the user types "The project aims to reduce operational costs by 20%." on rich editor "ProjectCharterPage.txtPurpose"
    And the user selects tag option "Testestakeholder" on field "ProjectCharterPage.txtSponsor"
    And the user selects tag option "Teste" on field "ProjectCharterPage.txtProjectManager"
    And the user types "Increase efficiency by 15% within 6 months." on rich editor "ProjectCharterPage.txtMeasurableObjectives"
    And the user types "The system must support 1000 simultaneous users." on rich editor "ProjectCharterPage.txtHighLevelRequirements"
    And the user types "Risk of budget overrun due to exchange rate fluctuation." on rich editor "ProjectCharterPage.txtOverallRisk"
    And the user types "Milestone 1 - Prototype ready on 06/30. Milestone 2 - Go-live on 09/30." on rich editor "ProjectCharterPage.txtRoadmap"
    And the user types "The project includes software development but excludes hardware procurement." on rich editor "ProjectCharterPage.txtHighLevelDescription"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "criado com sucesso" is visible
    And the user deletes the last created project
    And the user closes the browser
  ```

---

### 2. Edit an Existing Project Charter and Save Changes
Validates updating an existing charter. It types a timestamped text in the rich editor to guarantee that changes are fresh, then verifies the success toast message.

* **Scenario Code:** `@ProjectCharterScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Edit an existing Project Charter and save changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user types timestamped text "Updated purpose: streamline cross-departmental workflow efficiency." on rich editor "ProjectCharterPage.txtPurpose"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "Termo de abertura atualizado com sucesso" is visible
    And the user closes the browser
  ```

---

### 3. Fail to Save Project Charter with Mandatory RichEditor Fields Empty
Validates the mandatory field constraints (business rule BR03). Clearing the Project Purpose and attempting to save must trigger the `"Obrigatório"` validation message.

* **Scenario Code:** `@ProjectCharterScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Fail to save Project Charter with mandatory RichEditor fields empty
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clears rich editor "ProjectCharterPage.txtPurpose"
    And the user clicks on "ProjectCharterPage.btnSave"
    Then the system verifies that the text "Obrigatório" is visible
    And the user closes the browser
  ```

---

### 4. Reset Project Charter Discards Unsaved Changes
Tests that modifying the charter (in this case, removing a stakeholder tag) and clicking the Reset button successfully discards the unsaved changes and reloads the original data.

* **Scenario Code:** `@ProjectCharterScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Reset Project Charter discards unsaved changes
    Given the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    And the user clicks on "ProjectCharterPage.btnRemoveSponsor"
    And the user clicks on "ProjectCharterPage.btnReset"
    Then the system verifies that the text "Testestakeholder" is visible
    And the user closes the browser
  ```

---

### 5. View Project Charter as a Read-Only Stakeholder
Validates the permissions matrix. A stakeholder without Project Manager rights (such as `testesec`) must see the Project Charter in read-only mode, with input fields disabled and the Save button greyed out.

* **Scenario Code:** `@ProjectCharterScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: View Project Charter as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user clicks on "ProjectCharterPage.btnProjectCharter"
    And the user confirms the toolbox if present
    Then the system verifies that the element "ProjectCharterPage.btnSave" is disabled
    And the system verifies that the rich editor "ProjectCharterPage.txtPurpose" is read-only
    And the user closes the browser
  ```

---

## 🔍 Selectors Used

These elements are defined in `files/repository.yaml`:

| Element Name | Selector (XPath/CSS) | Description |
| :--- | :--- | :--- |
| `ProjectCharterPage.btnProjectCharter` | `//span[text()='Termo de Abertura']` | Sidebar navigation link for Project Charter |
| `ProjectCharterPage.txtPurpose` | `//div[@id='purpose-editor']//div[@contenteditable='true']` or equivalent editor | Rich Text Editor for project purpose |
| `ProjectCharterPage.txtSponsor` | `//input[@id='sponsor-tag-select']` or similar input | Tag selection dropdown for project Sponsor |
| `ProjectCharterPage.txtProjectManager` | `//input[@id='pm-tag-select']` or similar input | Tag selection dropdown for Project Manager |
| `ProjectCharterPage.txtMeasurableObjectives` | `//div[@id='objectives-editor']//div[@contenteditable='true']` | Rich Text Editor for measurable objectives |
| `ProjectCharterPage.txtHighLevelRequirements` | `//div[@id='requirements-editor']//div[@contenteditable='true']` | Rich Text Editor for high-level requirements |
| `ProjectCharterPage.txtOverallRisk` | `//div[@id='risk-editor']//div[@contenteditable='true']` | Rich Text Editor for overall risks |
| `ProjectCharterPage.txtRoadmap` | `//div[@id='roadmap-editor']//div[@contenteditable='true']` | Rich Text Editor for milestone schedule |
| `ProjectCharterPage.txtHighLevelDescription` | `//div[@id='description-editor']//div[@contenteditable='true']` | Rich Text Editor for high-level description |
| `ProjectCharterPage.btnSave` | `//button[@id='save-charter']` | The main save button |
| `ProjectCharterPage.btnReset` | `//button[@id='reset-charter']` | The reset changes button |
| `ProjectCharterPage.btnRemoveSponsor` | `//span[@class='remove-sponsor-tag']` | Button to remove the assigned Sponsor tag |

---

## 🔗 Related Resources
* [UC11 - Maintain Project Charter](UC11)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)