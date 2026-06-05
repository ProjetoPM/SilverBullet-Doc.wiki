# RF01 - Authentication Tests

This page documents the automated test scenarios implemented for **UC01 — Authentication**. 

The tests cover the happy path (successful login), the sad path (invalid credentials), and validation checks for empty fields, ensuring localization support via matrix testing.

---

## 📋 Scenarios and Gherkin Specifications

### 1. Login Successfully on Silver Bullet
Validates that a user can successfully authenticate using valid credentials.

* **Scenario Code:** `@LoginUserScenery01`
* **Gherkin Syntax:**
  ```gherkin
  Scenario: Login successfully on Silver Bullet
    When the user puts his credentials
    And the user clicks on "LoginPage.btnLogin"
    Then the system verifies if the user matches "Teste" on "ProjectPage.lblUsername"
    And the user closes the browser
  ```

---

### 2. Login Failure on Silver Bullet with invalid credentials
Validates that typing incorrect credentials triggers an inline error message. Deduplicated to test a single representative error condition ("wrong password") in both supported languages.

* **Scenario Code:** `@LoginUserScenery02`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Login failure on Silver Bullet with invalid credentials (<locale>)
    Given the user switches the application language to "<locale>"
    When the user puts credentials for user "<username>" with password "<password>"
    And the user clicks on "LoginPage.btnLogin"
    Then the system will send an error "<error>" on "LoginPage.lblError"
    And the user closes the browser

    Examples:
      | locale     | username | password      | error                        |
      | Portuguese | teste    | wrongpassword | Usuário ou senha inválidos   |
      | English    | teste    | wrongpassword | Invalid username or password |
  ```

---

### 3. Login Failure with Empty Fields
Validates that submitting empty fields triggers character-count errors. Optimized to leave both fields empty simultaneously, verifying both distinct validation messages in a single run per locale.

* **Scenario Code:** `@LoginUserScenery03`
* **Gherkin Syntax:**
  ```gherkin
  Scenario Outline: Login failure on Silver Bullet with empty fields (<locale>)
    Given the user switches the application language to "<locale>"
    When the user puts "" on "LoginPage.txtEmail"
    And the user puts "" on "LoginPage.txtPassword"
    And the user clicks on "LoginPage.btnLogin"
    Then the system will send an error "<email_error>" on "LoginPage.lblEmailError"
    And the system will send an error "<password_error>" on "LoginPage.lblPasswordError"
    And the user closes the browser

    Examples:
      | locale     | email_error                                      | password_error                                   |
      | Portuguese | Este campo deve conter pelo menos 1 caracter(es) | Este campo deve conter pelo menos 5 caracter(es) |
      | English    | This field must contain at least 1 character(s)  | This field must contain at least 5 character(s)  |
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
| `NavPage.btnLoginPageLanguageSelector` | `/html/body/div[1]/div/div[1]/header/div[2]/div/button` | Language toggle on the login screen |

---

## 🔗 Related Resources
* [UC01 - Authentication](UC01.md)
* [Return to Functional Requirements](FunctionRequirements.md)
* [Testing Framework Overview](AutomatedTestingFramework.md)
* [Home](Home.md)