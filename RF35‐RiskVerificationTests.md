# RF35 - Risk Verification
Comprehensive documentation for the BDD scenarios validating the Risk Verification module, ensuring project risks can be quantitatively and qualitatively evaluated using custom or default aspects.

## 📋 Scenarios and Gherkin Specifications

### 1. Add and Delete a Risk Aspect successfully
Verifies the complete cycle of saving a new Risk Verification Aspect with numeric sliders and text, and immediately deleting it in an isolated timestamped project. This ensures creation and calculation logic works correctly without test interdependencies. Known Bug added because deletion does not trigger a specific delete toast, but a generic save toast.

* **Scenario Code:** `@RiskVerificationScenery01`
* **Gherkin Syntax:**
```gherkin
  @RiskVerificationScenery01 @KnownBug
  Scenario Outline: Add and Delete a Risk Aspect successfully (<locale>)
    # Known Bug: Deletion does not trigger a specific delete toast, but a generic save toast since it's a global document save.
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "RiskVerifCreateTest"
    And the user opens the last created project
    When the user navigates to the Risk Verification phase
    And the user clicks on "RiskVerificationPage.btnAddAspect"
    And the user types timestamped text "Test Aspect " on rich editor "RiskVerificationPage.txtProjectAspect"
    And the user types "Evaluation notes" on rich editor "RiskVerificationPage.txtComment"
    And the user puts "5" on "RiskVerificationPage.txtDegree"
    And the user puts "3" on "RiskVerificationPage.txtWeight"
    And the user clicks on "RiskVerificationPage.btnSaveChanges"
    Then the system verifies that the text "<save_toast>" is visible
    And the user clicks on "RiskVerificationPage.btnRemoveFirstAspect"
    And the user clicks on "RiskVerificationPage.btnConfirmDelete"
    And the system verifies that the text "<delete_toast>" is visible
    And the user clicks on "RiskVerificationPage.btnSaveChanges"
    And the user deletes the last created project
    And the user closes the browser

    Examples:
      | locale     | save_toast                     | delete_toast                           |
      | Portuguese | Aspecto atualizado com sucesso | Aspecto excluído com sucesso           |
      | English    | Aspect updated successfully    | Aspect successfully deleted            |
```

---

### 2. Generate Default Aspects successfully
Validates that the system correctly generates the default PMBOK aspects using the fixed `ProjectForTests`.

* **Scenario Code:** `@RiskVerificationScenery02`
* **Gherkin Syntax:**
```gherkin
  @RiskVerificationScenery02 @KnownBug
  Scenario Outline: Generate Default Aspects successfully (<locale>)
    # Known Bug: Generating default aspects does not show a specific success toast.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Verification phase
    And the user clicks on "RiskVerificationPage.btnDefaultAspects"
    And the user clicks on "RiskVerificationPage.btnConfirmDefaultAspects"
    Then the system verifies that the text "Os objetivos do projeto foram validados com o cliente?" is visible
    And the system verifies that the text "<generate_toast>" is visible
    And the user clicks on "RiskVerificationPage.btnSaveChanges"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | save_toast                     | generate_toast                           |
      | Portuguese | Aspecto atualizado com sucesso | Aspectos padrões gerados com sucesso     |
      | English    | Aspect updated successfully    | Default aspects successfully generated   |
```

---

### 3. Remove All Aspects successfully
Validates that clicking `Remove All Aspects` properly deletes all items, relying on the default aspects generated in the previous scenario.

* **Scenario Code:** `@RiskVerificationScenery03`
* **Gherkin Syntax:**
```gherkin
  @RiskVerificationScenery03 @KnownBug
  Scenario Outline: Remove All Aspects successfully (<locale>)
    # Known Bug: Removing all aspects does not show a specific success toast.
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Verification phase
    And the user clicks on "RiskVerificationPage.btnAddAspect"
    And the user types "Aspecto fixo para teste" on rich editor "RiskVerificationPage.txtProjectAspect"
    And the user puts "5" on "RiskVerificationPage.txtDegree"
    And the user puts "5" on "RiskVerificationPage.txtWeight"
    And the user clicks on "RiskVerificationPage.btnSaveChanges"
    And the user clicks on "RiskVerificationPage.btnDefaultAspects"
    And the user clicks on "RiskVerificationPage.btnConfirmDefaultAspects"
    And the user clicks on "RiskVerificationPage.btnRemoveAllAspects"
    And the user clicks on "RiskVerificationPage.btnConfirmRemoveAllAspects"
    Then the system verifies that the text "Aspecto fixo para teste" is visible
    And the system verifies that the text "<remove_toast>" is visible
    And the user clicks on "RiskVerificationPage.btnSaveChanges"
    Then the system verifies that the text "<save_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | save_toast                     | remove_toast                             |
      | Portuguese | Aspecto atualizado com sucesso | Todos os aspectos removidos com sucesso  |
      | English    | Aspect updated successfully    | All aspects successfully removed         |
```

---

### 4. View Risk Verification as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view. The `btnSaveChanges` button must be disabled to prevent any modifications.

* **Scenario Code:** `@RiskVerificationScenery04`
* **Gherkin Syntax:**
```gherkin
  @RiskVerificationScenery04
  Scenario: View Risk Verification as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "teststakeholder" with password "teststakeholder"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risk Verification phase
    Then the system verifies that the element "RiskVerificationPage.btnSaveChanges" is disabled
    And the user closes the browser
```

---

### 5. Submit Feedback on Risk Verification as a Professor successfully
Validates that users with the Professor profile can successfully give a star rating and leave feedback within the module. A Known Bug is added as the feedback button is currently missing in the UI.

* **Scenario Code:** `@RiskVerificationScenery05`
* **Gherkin Syntax:**
```gherkin
  @RiskVerificationScenery05 @KnownBug
  Scenario Outline: Submit Feedback on Risk Verification as a Professor successfully (<locale>)
    # Known Bug: The feedback functionality for Professors is currently missing from this specific screen.
    When the user logs out
    And the user puts credentials for user "testprofessor" with password "testprofessor"
    And the user clicks on "LoginPage.btnLogin"
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Risk Verification phase
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Great checklist! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar5"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

---

### 6. Validate Distributed Weight limit (BR01)
Verifies Business Rule 01, ensuring the system blocks the save action if the total distributed weight of all aspects exceeds 100%.

* **Scenario Code:** `@RiskVerificationScenery06`
* **Gherkin Syntax:**
```gherkin
  @RiskVerificationScenery06
  Scenario Outline: Validate Distributed Weight limit (BR01) (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Risk Verification phase
    And the user clicks on "RiskVerificationPage.btnAddAspect"
    And the user puts "40" on "RiskVerificationPage.txtSecondAspectWeight"
    Then the system verifies that the text "<weight_error>" is visible
    And the user closes the browser

    Examples:
      | locale     | weight_error                                                               |
      | Portuguese | Você não pode modificar o peso. Peso máximo distribuído foi atingido.      |
      | English    | You cannot modify the weight. Maximum distributed weight has been reached. |
```

---

## 🔗 Related Resources
* [UC35 - Risk Verification](UC35)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
