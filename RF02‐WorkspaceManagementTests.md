# RF02 - Workspace Management Tests

This page documents the automated test scenarios implemented for **UC02 — Workspace Management**.

These tests validate the lifecycle of workspaces, validation constraints, member invitations, and member removal.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Workspace Successfully
Validates the standard workspace creation flow and uses self-cleaning commands to delete the workspace afterward in both locales.

* **Scenario Code:** `@WorkspaceScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a new Workspace successfully (<locale>)
    Given the user switches the application language to "<locale>"
    When the user clicks on "WorkspacePage.btnNewWorkspace"
    And the user puts "WorkspaceForTests" on "WorkspacePage.txtWorkspaceName"
    And the user clicks on "WorkspacePage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    When the user clicks on "WorkspacePage.btnDeleteByName" replacing with "WorkspaceForTests"
    And the user clicks on "WorkspacePage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | success_toast        | delete_toast         |
      | Portuguese | criado com sucesso   | excluído com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 1b. Cancel deleting a Workspace
Ensures that dismissing the confirmation modal does not alter the data.

* **Scenario Code:** `@WorkspaceScenery01b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Cancel deleting a Workspace leaves the list unchanged
  ```

---

### 2. Fail to Create Workspace Without Required Fields
Ensures that empty names trigger the expected character-limit error message.

* **Scenario Code:** `@WorkspaceScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to create new Workspace without required fields (<locale>)
  ```

---

### 3a. Invite a Member to the Workspace Successfully
Checks the happy-path invitation flow to a newly created workspace using an email distinct from the host user.

* **Scenario Code:** `@WorkspaceScenery03a`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a registered user to the Workspace successfully (<locale>)
  ```

---

### 3b. Fail to Invite Yourself to the Workspace
Checks if the system correctly rejects self-invitation attempts.

> [!WARNING]
> **Known Bug (`@KnownBug`):** The system currently does not enforce the business rule preventing a user from inviting themselves. This test explicitly checks for the "You cannot add yourself" rule and will fail until backend validation is added.

* **Scenario Code:** `@WorkspaceScenery03b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to invite oneself to the Workspace (<locale>)
  ```

---

### 3c. Invite a Non-Existent User to the Workspace
Ensures that inviting an unregistered email places the invitation in a pending status (awaiting account registration).

* **Scenario Code:** `@WorkspaceScenery03c`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite an unregistered user creates a pending invite (<locale>)
  ```

---

### 4. Remove a Member from the Workspace
Validates the removal of a member from a workspace.

* **Scenario Code:** `@WorkspaceScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Remove a member from the Workspace (<locale>)
  ```

---

## 🔗 Related Resources
* [UC02 - Manage Workspaces](UC02.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)