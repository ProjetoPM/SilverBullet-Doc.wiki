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
    And the user puts "My Test Workspace" on "WorkspacePage.txtWorkspaceName"
    And the user clicks on "WorkspacePage.btnSave"
    Then the system verifies that the text "<success_toast>" is visible
    When the user clicks on "WorkspacePage.btnDeleteByName" replacing with "My Test Workspace"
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
    When the user clicks on "WorkspacePage.btnDeleteByName" replacing with "WorkspaceForTests"
    And the user clicks on "WorkspacePage.btnCancelDelete"
    Then the system verifies that the text "WorkspaceForTests" is visible
    And the user closes the browser
  ```

---

### 2. Fail to Create Workspace Without Required Fields
Ensures that empty names trigger the expected character-limit error message.

* **Scenario Code:** `@WorkspaceScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to create new Workspace without required fields (<locale>)
    Given the user switches the application language to "<locale>"
    When the user clicks on "WorkspacePage.btnNewWorkspace"
    And the user puts "<workspace_name>" on "WorkspacePage.txtWorkspaceName"
    And the user clicks on "WorkspacePage.btnSave"
    Then the system verifies that the text "<error>" is visible
    And the user closes the browser

    Examples:
      | locale     | workspace_name | error                                            |
      | Portuguese |                | Este campo deve conter pelo menos 1 caracter(es) |
      | English    |                | This field must contain at least 1 character(s)  |
  ```

---

### 3a. Invite a Member to the Workspace Successfully
Checks the happy-path invitation flow to a newly created workspace using an email distinct from the host user.

* **Scenario Code:** `@WorkspaceScenery03a`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a registered user to the Workspace successfully (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "InviteTest"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "testesec@testesec.com" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<message>" is visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | locale     | message                           |
      | Portuguese | Convite(s) enviado(s) com sucesso |
      | English    | Invite(s) sent successfully       |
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
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "SelfInvite"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "teste@teste.com" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<error_message>" is visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | locale     | error_message                      |
      | Portuguese | Você não pode adicionar a si mesmo |
      | English    | You cannot add yourself            |
  ```

---

### 3c. Invite a Non-Existent User to the Workspace
Ensures that inviting an unregistered email places the invitation in a pending status (awaiting account registration).

* **Scenario Code:** `@WorkspaceScenery03c`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite an unregistered user creates a pending invite (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "GhostInvite"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "nonexistent@nowhere.com" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<message>" is visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | locale     | message                      |
      | Portuguese | Esperando criação de conta   |
      | English    | Waiting for account creation |
  ```

---

### 4. Remove a Member from the Workspace
Validates the removal of a member from a workspace.

* **Scenario Code:** `@WorkspaceScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Remove a member from the Workspace (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "RemoveMemberWorkspace"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "testesec@testesec.com" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<invite_toast>" is visible
    When the user clicks on "WorkspacePage.btnMemberActions" replacing with "testesec"
    And the user clicks on "WorkspacePage.btnRemoveMember"
    And the user clicks on "WorkspacePage.btnConfirmRemoveMember"
    Then the system verifies that the text "testesec" is not visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | locale     | invite_toast                      |
      | Portuguese | Convite(s) enviado(s) com sucesso |
      | English    | Invite(s) sent successfully       |
  ```

---

## 🔗 Related Resources
* [UC02 - Manage Workspaces](UC02.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)