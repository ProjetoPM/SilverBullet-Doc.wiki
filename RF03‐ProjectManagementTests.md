# RF03 - Project Management Tests

This page documents the automated test scenarios implemented for **UC03 — Project Management**.

These tests validate the lifecycle of projects, validation constraints, member invitations, and member removal.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Create and Delete a Project Successfully
Validates the standard project creation flow and uses self-cleaning commands to delete the workspace and project afterward in both locales.

* **Scenario Code:** `@ProjectScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Create and delete a new Project successfully (<locale>)
    Given the user switches the application language to "<locale>"
    When the user clicks on "ProjectPage.btnCreateNewProject"
    And the user puts "My Test Project" on "ProjectPage.txtProjectName"
    And the user clicks on "ProjectPage.btnSaveProject"
    Then the system verifies that the text "<success_toast>" is visible
    When the user clicks on "ProjectPage.btnDeleteProjectByName" replacing with "My Test Project"
    And the user clicks on "WorkspacePage.btnConfirmDelete"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | success_toast        | delete_toast         |
      | Portuguese | criado com sucesso   | excluído com sucesso |
      | English    | created successfully | deleted successfully |
  ```

---

### 1b. Cancel deleting a Project
Ensures that dismissing the confirmation modal does not alter the data.

* **Scenario Code:** `@ProjectScenery01b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Cancel removing a member from the Project leaves the list unchanged
    When the user creates a timestamped workspace "CancelRemoveMemberProj" and project "CancelRemoveMemberProj"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "teststakeholder@teststakeholder.com" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<invite_toast>" is visible
    When the user clicks on "ProjectPage.btnMemberActions" replacing with "teststakeholder"
    And the user clicks on "ProjectPage.btnRemoveMemberOption"
    And the user clicks on "ProjectPage.btnCancelRemoveMember"
    Then the system verifies that the text "teststakeholder" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | invite_toast                      |
      | Convite(s) enviado(s) com sucesso |
  ```

---

### 2. Fail to Create Project Without Required Fields
Ensures that empty names trigger the expected character-limit error message.

* **Scenario Code:** `@ProjectScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to create new Project without required fields (<locale>)
    Given the user switches the application language to "<locale>"
    When the user clicks on "ProjectPage.btnCreateNewProject"
    And the user puts "<project_name>" on "ProjectPage.txtProjectName"
    And the user clicks on "ProjectPage.btnSaveProject"
    Then the system verifies that the text "<error>" is visible
    And the user closes the browser

    Examples:
      | locale     | project_name | error                                            |
      | Portuguese |              | Este campo deve conter pelo menos 1 caracter(es) |
      | English    |              | This field must contain at least 1 character(s)  |
  ```

---

### 3a. Invite a Member to the Project Successfully
Checks the happy-path invitation flow to a newly created project using an email distinct from the host user.

* **Scenario Code:** `@ProjectScenery03a`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a registered user to the Project successfully (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "InviteProject" and project "InviteProject"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "teststakeholder@teststakeholder.com" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<message>" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | locale     | message                           |
      | Portuguese | Convite(s) enviado(s) com sucesso |
      | English    | Invite(s) sent successfully       |
  ```

---

### 3b. Fail to Invite Yourself to the Project
Checks if the system correctly rejects self-invitation attempts.

> [!WARNING]
> **Known Bug (`@KnownBug`):** The system currently does not enforce the business rule preventing a user from inviting themselves. This test explicitly checks for the "You cannot add yourself" rule and will fail until backend validation is added.

* **Scenario Code:** `@ProjectScenery03b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to invite oneself to the Project (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "SelfInviteProj" and project "SelfInviteProj"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "teste@teste.com" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<error_message>" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | locale     | error_message                      |
      | Portuguese | Você não pode adicionar a si mesmo |
      | English    | You cannot add yourself            |
  ```

---

### 3c. Invite a Non-Existent User to the Project
Ensures that inviting an unregistered email places the invitation in a pending status (awaiting account registration).

* **Scenario Code:** `@ProjectScenery03c`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite an unregistered user to the Project creates a pending invite (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "GhostInviteProj" and project "GhostInviteProj"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "nonexistent@nonexistent.com" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<message>" is visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | locale     | message                      |
      | Portuguese | Esperando criação de conta   |
      | English    | Waiting for account creation |
  ```

---

### 4. Remove a Member from the Project
Validates the removal of a member from a project.

* **Scenario Code:** `@ProjectScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Remove a member from the Project (<locale>)
    Given the user switches the application language to "<locale>"
    When the user creates a timestamped workspace "RemoveMemberProject" and project "RemoveMemberProject"
    And the user clicks on "ProjectPage.btnMemberManagement" replacing with the last created project
    And the user clicks on "ProjectPage.btnAddMember"
    And the user puts "teststakeholder@teststakeholder.com" on "ProjectPage.txtInviteEmail"
    And the user clicks on "ProjectPage.btnAddEmailToList"
    And the user clicks on "ProjectPage.btnSendInvite"
    Then the system verifies that the text "<invite_toast>" is visible
    When the user clicks on "ProjectPage.btnMemberActions" replacing with "teststakeholder"
    And the user clicks on "ProjectPage.btnRemoveMemberOption"
    And the user clicks on "ProjectPage.btnConfirmRemoveMember"
    Then the system verifies that the text "teststakeholder" is not visible
    And the user deletes the last created workspace and project
    And the user closes the browser

    Examples:
      | locale     | invite_toast                      |
      | Portuguese | Convite(s) enviado(s) com sucesso |
      | English    | Invite(s) sent successfully       |
  ```

---

## 🔗 Related Resources
* [UC03 - Manage Projects](UC03)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)