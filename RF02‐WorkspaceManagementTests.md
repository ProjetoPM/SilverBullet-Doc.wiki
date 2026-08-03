# RF02 - Workspace Management Tests

This page documents the automated test scenarios implemented for **RF02 — Workspace Management**.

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
    And the user puts "teststakeholder@teststakeholder.com" on "WorkspacePage.txtInviteEmail"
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

### 4. Remove a Member from Workspace

Deletes an existing workspace member.

* **Scenario Code:** `@WorkspaceScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Remove a member from the Workspace (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "RemoveMemberWorkspace"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "teststakeholder@teststakeholder.com" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<invite_toast>" is visible
    When the user clicks on "WorkspacePage.btnMemberActions" replacing with "teststakeholder"
    And the user clicks on "WorkspacePage.btnRemoveMember"
    And the user clicks on "WorkspacePage.btnConfirmRemoveMember"
    Then the system verifies that the text "<remove_toast>" is visible
    And the system verifies that the text "teststakeholder" is not visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | locale     | invite_toast                      | remove_toast                 |
      | Portuguese | Convite(s) enviado(s) com sucesso | Usuário removido com sucesso |
      | English    | Invitation(s) sent successfully   | User removed successfully    |
  ```

---

## 🔗 Related Resources
* [UC02 - Workspace Management](UC02)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)