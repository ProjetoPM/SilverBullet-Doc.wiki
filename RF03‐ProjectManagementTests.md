# RF03 - Project Management Tests

This page documents the automated test scenarios implemented for **UC03 — Project Management**.

These tests cover project lifecycles inside workspaces, validation constraints, member invitations, and member removal.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Project Successfully
Validates the project creation and deletion flow. 

> [!WARNING]
> **Known Bug (Soft-Delete Name Reservation):** SilverBullet's backend has a bug where deleting a project from the UI does not release its name in the database. If you delete a project and then attempt to recreate a project with the same name, it will fail. This test is designed to verify this behavior.

* **Scenario Code:** `@ProjectScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a Project successfully
    When the user clicks on "ProjectPage.btnCreateNewProject"
    And the user puts "<project_name>" on "ProjectPage.txtProjectName"
    And the user clicks on "ProjectPage.btnSaveProject"
    Then the system verifies if the project was created successfully
    When the user clicks on "ProjectPage.btnDeleteProjectByName" replacing with "<project_name>"
    And the user clicks on "WorkspacePage.btnConfirmDelete"
    Then the system verifies if the project was deleted
    And the user closes the browser

    Examples:
      | project_name    |
      | My Test Project |
  ```

---

### 2. Fail to Create Project Without Required Fields
Ensures that empty names trigger the expected character-limit error message.

* **Scenario Code:** `@ProjectScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to create new Project without required fields
    When the user clicks on "ProjectPage.btnCreateNewProject"
    And the user puts "" on "ProjectPage.txtProjectName"
    And the user clicks on "ProjectPage.btnSaveProject"
    Then the system verifies that the text "<error>" is visible
    And the user closes the browser

    Examples:
      | error                                            |
      | Este campo deve conter pelo menos 1 caracter(es) |
  ```

---

### 3. Invite a Member to the Project Successfully
Validates project-level member invitation inside a clean, timestamped workspace and project.

* **Scenario Code:** `@ProjectScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a member to the Project successfully
    When the user creates a timestamped workspace "InviteProjectTest" and project "InviteProjectTest"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "<email>" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<success>" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | email                 | success                           |
      | testesec@testesec.com | Convite(s) enviado(s) com sucesso |
  ```

---

### 4. Remove a Member from the Project
Validates member removal at the project level. Unlike workspaces, member removal for projects is implemented and functional.

* **Scenario Code:** `@ProjectScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Remove a member from the Project
    When the user creates a timestamped workspace "RemoveMemberProject" and project "RemoveMemberProject"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "testesec@testesec.com" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "Convite(s) enviado(s) com sucesso" is visible
    When the user clicks on "ProjectPage.btnMemberActions" replacing with "testesec"
    And the user clicks on "ProjectPage.btnRemoveMemberOption"
    And the user clicks on "ProjectPage.btnConfirmRemoveMember"
    Then the system verifies that the text "testesec" is not visible
    And the user deletes the last created workspace and project
    And the user closes the browser
  ```

---

### 5. Fail to Invite Yourself to the Project
Verifies that the system correctly rejects attempts to invite oneself to a project.

> [!WARNING]
> **Known Bug:** The system currently has a bug where attempting to invite yourself results in a success message `"Convite(s) enviado(s) com sucesso"` instead of displaying a error message for example: `"You cannot add yourself"`. This test is expected to fail until the bug is fixed (Same as WorkspaceScenery05).

* **Scenario Code:** `@ProjectScenery05`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to invite yourself to the Project
    When the user creates a timestamped workspace "InviteSelfProject" and project "InviteSelfProject"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "<own_email>" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<error>" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | own_email       | error                   |
      | teste@teste.com | You cannot add yourself |
  ```

---

### 6. Invite a Non-Existent User to the Project
Ensures that inviting an unregistered email places the invitation in a pending status (awaiting account registration).

* **Scenario Code:** `@ProjectScenery06`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a non-existent user to the Project
    When the user creates a timestamped workspace "InviteGhostProject" and project "InviteGhostProject"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "<ghost_email>" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<msg>" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | ghost_email                 | msg                        |
      | nonexistent@nonexistent.com | Esperando criação de conta |
  ```

---

## 🔗 Related Resources
* [UC03 - Manage Projects](UC03)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)