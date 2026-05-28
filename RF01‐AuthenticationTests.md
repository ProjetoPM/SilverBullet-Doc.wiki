# RF01 - Authentication Tests

This page documents the automated test scenarios implemented for **UC01 — Authentication**. 

The tests cover the happy path (successful login), the sad path (invalid credentials), and validation checks for empty fields.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Login Successfully on Silver Bullet
Validates that a user can successfully authenticate using valid credentials stored in `project.properties`.

* **Scenario Code:** `@LoginUserScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Login successfully on Silver Bullet
    When the user puts his credentials
    And the user clicks on "LoginPage.btnLogin"
    Then the system verifies if the user matches "<username>" on "ProjectPage.lblUsername"
    And the user closes the browser

    Examples:
      | username |
      | Teste    |
  ```

---

### 2. Login Failure on Silver Bullet
Validates that typing incorrect credentials triggers an inline error message.

* **Scenario Code:** `@LoginUserScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Login failure on Silver Bullet
    When the user puts invalid credentials
    And the user clicks on "LoginPage.btnLogin"
    Then the system will send an error "<error>" on "LoginPage.lblError"
    And the user closes the browser

    Examples:
      | error                      |
      | Usuário ou senha inválidos |
  ```

---

### 3. Login Failure with Empty Fields
Validates that attempting to submit empty login forms triggers character-constraint errors.

* **Scenario Code:** `@LoginUserScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Login failure on Silver Bullet with empty fields
    When the user puts "" on "LoginPage.txtEmail"
    And the user puts "" on "LoginPage.txtPassword"
    And the user clicks on "LoginPage.btnLogin"
    Then the system will send an error "<email_error>" on "LoginPage.lblEmailError"
    And the system will send an error "<password_error>" on "LoginPage.lblPasswordError"
    And the user closes the browser

    Examples:
      | email_error                                      | password_error                                   |
      | Este campo deve conter pelo menos 1 caracter(es) | Este campo deve conter pelo menos 5 caracter(es) |
  ```

---

## 🔍 Selectors Used

These elements are defined in `files/repository.yaml`:

| Element Name | Selector (XPath/CSS) | Description |
| :--- | :--- | :--- |
| `LoginPage.txtEmail` | `//input[@id='email']` | E-mail input field |
| `LoginPage.txtPassword` | `//input[@id='password']` | Password input field |
| `LoginPage.btnLogin` | `//button[@type='submit']` | Submit/Login button |
| `LoginPage.lblError` | `//p[contains(@class, 'text-red-500')]` | Login failure generic message |
| `LoginPage.lblEmailError` | `//span[contains(@class, 'email-error')]` or equivalent field label | Inline email validation error |
| `LoginPage.lblPasswordError` | `//span[contains(@class, 'password-error')]` or equivalent field label | Inline password validation error |
| `ProjectPage.lblUsername` | `//span[@id='username-display']` or equivalent selector | Header displaying authenticated user name |

---

## 🔗 Related Resources
* [UC01 - Authentication](UC01)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)