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
  ```

---

### 1b. Cancel deleting a Project
Ensures that dismissing the confirmation modal does not alter the data.

* **Scenario Code:** `@ProjectScenery01b`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Cancel deleting a Project leaves the list unchanged
  ```

---

### 2. Fail to Create Project Without Required Fields
Ensures that empty names trigger the expected character-limit error message.

* **Scenario Code:** `@ProjectScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Fail to create new Project without required fields (<locale>)
  ```

---

### 3a. Invite a Member to the Project Successfully
Checks the happy-path invitation flow to a newly created project using an email distinct from the host user.

* **Scenario Code:** `@ProjectScenery03a`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite a registered user to the Project successfully (<locale>)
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
  ```

---

### 3c. Invite a Non-Existent User to the Project
Ensures that inviting an unregistered email places the invitation in a pending status (awaiting account registration).

* **Scenario Code:** `@ProjectScenery03c`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Invite an unregistered user to the Project creates a pending invite (<locale>)
  ```

---

### 4. Remove a Member from the Project
Validates the removal of a member from a project.

* **Scenario Code:** `@ProjectScenery04`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Remove a member from the Project (<locale>)
  ```

---

## 🔗 Related Resources
* [UC03 - Manage Projects](UC03.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)