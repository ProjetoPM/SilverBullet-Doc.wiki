# RF02 - Workspace Management Tests

This page documents the automated test scenarios implemented for **UC02 — Workspace Management**.

These tests validate the lifecycle of workspaces, validation constraints, member invitations, and member removal.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Workspace Successfully
Validates the standard workspace creation flow and uses self-cleaning commands to delete the workspace afterward.

* **Scenario Code:** `@WorkspaceScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a Workspace successfully
    When the user clicks on "WorkspacePage.btnNewWorkspace"
    And the user puts "<workspace_name>" on "WorkspacePage.txtWorkspaceName"
    And the user clicks on "WorkspacePage.btnSave"
    Then the system verifies if the workspace "<workspace_name>" was created successfully
    When the user clicks on "WorkspacePage.btnDeleteByName" replacing with "<workspace_name>"
    And the user clicks on "WorkspacePage.btnConfirmDelete"
    Then the system verifies if the workspace was deleted
    And the user closes the browser

    Examples:
      | workspace_name    |
      | My Test Workspace |
  ```

---

### 2. Fail to Create Workspace Without Required Fields
Ensures that empty names trigger the expected character-limit error message.

* **Scenario Code:** `@WorkspaceScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to create new Workspace without required fields
    When the user clicks on "WorkspacePage.btnNewWorkspace"
    And the user puts "" on "WorkspacePage.txtWorkspaceName"
    And the user clicks on "WorkspacePage.btnSave"
    Then the system verifies that the text "<error>" is visible
    And the user closes the browser

    Examples:
      | error                                            |
      | Este campo deve conter pelo menos 1 caracter(es) |
  ```

---

### 3. Invite a Member to the Workspace Successfully
Checks the invitation flow to a newly created workspace using an email distinct from the host user.

* **Scenario Code:** `@WorkspaceScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a member to the Workspace successfully
    When the user creates a timestamped workspace "InviteTest"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "<email>" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<success>" is visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | email                 | success                           |
      | testesec@testesec.com | Convite(s) enviado(s) com sucesso |
  ```

---

### 4. Remove a Member from the Workspace
Validates the removal of a member from a workspace.

> [!WARNING]
> **Expected Failure (Unimplemented Feature):** This scenario is expected to fail because the workspace member removal feature has not yet been implemented in the application's backend.

* **Scenario Code:** `@WorkspaceScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Remove a member from the Workspace
    When the user creates a timestamped workspace "RemoveMemberWorkspace"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "testesec@testesec.com" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "Convite(s) enviado(s) com sucesso" is visible
    When the user clicks on "WorkspacePage.btnMemberActions" replacing with "testesec"
    And the user clicks on "WorkspacePage.btnRemoveMember"
    And the user clicks on "WorkspacePage.btnConfirmRemoveMember"
    Then the system verifies that the text "testesec" is not visible
    And the user deletes the last created workspace
    And the user closes the browser
  ```

---

### 5. Fail to Invite Yourself to the Workspace
Checks if the system correctly rejects self-invitation attempts.

> [!WARNING]
> **Known Bug:** The system currently has a bug where attempting to invite yourself results in a success message `"Convite(s) enviado(s) com sucesso"` instead of displaying a error message for example: `"You cannot add yourself"`. This test is expected to fail until the bug is fixed.

* **Scenario Code:** `@WorkspaceScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to invite yourself to the Workspace
    When the user creates a timestamped workspace "InviteSelfTest"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "<own_email>" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "<error>" is visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | own_email       | error                   |
      | teste@teste.com | You cannot add yourself |
  ```

---

### 6. Invite a Non-Existent User to the Workspace
Ensures that inviting an unregistered email places the invitation in a pending status (awaiting account registration).

* **Scenario Code:** `@WorkspaceScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a non-existent user to the Workspace
    When the user creates a timestamped workspace "InviteGhostTest"
    And the user clicks on "WorkspacePage.btnMemberManagement" replacing with the last created workspace
    And the user clicks on "WorkspacePage.btnAddMember"
    And the user puts "<ghost_email>" on "WorkspacePage.txtInviteEmail"
    And the user clicks on "WorkspacePage.btnAddEmailToList"
    And the user clicks on "WorkspacePage.btnSendInvite"
    Then the system verifies that the text "Esperando criação de conta" is visible
    And the user deletes the last created workspace
    And the user closes the browser

    Examples:
      | ghost_email             |
      | nonexistent@nowhere.com |
  ```

---

## 🔗 Related Resources
* [UC02 - Manage Workspaces](UC02)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)