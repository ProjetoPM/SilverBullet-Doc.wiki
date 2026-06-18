# RF27 - Project Scope Statement
Comprehensive documentation for the BDD scenarios validating the creation, management, and viewing of the Project Scope Statement and Deliverables, ensuring phase documentation adheres to expected behaviors.

## 📋 Scenarios and Gherkin Specifications

### 1a. Manage Scope Management Plan (Flat Tab) successfully
Verifies the complete cycle of saving the Scope Management Plan data (DEP Process, WBS Process, Delivery Acceptance, etc.) located in the Flat tab in an isolated timestamped project. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@ScopeStatementScenery01a`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery01a @KnownBug
  Scenario Outline: Manage Scope Management Plan (Flat Tab) successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ScopeFlatTest"
    And the user opens the last created project
    And the user confirms the toolbox if present
    When the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnFlatTab"
    And the user types "Process text..." on rich editor "ScopeStatementPage.txtDEPDefinitionProcess"
    And the user types "WBS process..." on rich editor "ScopeStatementPage.txtProcessForWBS"
    And the user types "Acceptance process..." on rich editor "ScopeStatementPage.txtFormalDeliveryAcceptance"
    And the user types "Baseline approval..." on rich editor "ScopeStatementPage.txtScopeBaselineApproval"
    And the user types "Change management..." on rich editor "ScopeStatementPage.txtScopeChangeManagement"
    And the user clicks on "ScopeStatementPage.btnSaveFlat"
    Then the system verifies that the text "<save_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    # Known Bug: Toasts are standard generic ones instead of custom messages
    Examples:
      | locale     | save_toast                 |
      | Portuguese | Declaração de escopo salva |
      | English    | Scope statement saved      |
```

---

### 1b. Manage Scope Statement (Definition Tab) successfully
Verifies the complete cycle of saving the primary Scope Statement data (Product Scope and Exclusions) in an isolated timestamped project. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@ScopeStatementScenery01b`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery01b @KnownBug
  Scenario Outline: Manage Scope Statement successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user creates a timestamped project "ScopeTest"
    And the user opens the last created project
    And the user confirms the toolbox if present
    When the user navigates to the Scope Statement phase
    And the user types "The product scope includes all required modules." on rich editor "ScopeStatementPage.txtProductScopeDescription"
    And the user types "The project excludes legacy integrations." on rich editor "ScopeStatementPage.txtProjectExclusions"
    And the user clicks on "ScopeStatementPage.btnSave"
    Then the system verifies that the text "<save_toast>" is visible
    And the user deletes the last created project
    And the user closes the browser

    # Known Bug: Toasts are standard generic ones instead of custom messages
    Examples:
      | locale     | save_toast                 |
      | Portuguese | Declaração de escopo salva |
      | English    | Scope statement saved      |
```
---

### 1c. Edit Scope Management Plan (Flat Tab) successfully
Tests the capability to modify the Scope Management Plan data (Flat Tab) using the persistent test project. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@ScopeStatementScenery01c`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery01c @KnownBug
  Scenario Outline: Edit Scope Management Plan (Flat Tab) successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Scope Statement phase
    And the user confirms the toolbox if present
    And the user clicks on "ScopeStatementPage.btnFlatTab"
    And the user types "Updated Process text..." on rich editor "ScopeStatementPage.txtDEPDefinitionProcess"
    And the user clicks on "ScopeStatementPage.btnSaveFlat"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser
    # Known Bug: Toasts are standard generic ones instead of custom messages

    Examples:
      | locale     | update_toast               |
      | Portuguese | Declaração de escopo salva |
      | English    | Scope statement saved      |
```

---

### 1d. Edit Scope Statement (Definition Tab) successfully
Tests the capability to modify the primary Scope Statement data using the persistent test project. Marked as a known bug due to generic toast notifications.

* **Scenario Code:** `@ScopeStatementScenery01d`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery01d @KnownBug
  Scenario Outline: Edit Scope Statement successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Scope Statement phase
    And the user confirms the toolbox if present
    And the user types "Updated product scope description." on rich editor "ScopeStatementPage.txtProductScopeDescription"
    And the user clicks on "ScopeStatementPage.btnSave"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser
    # Known Bug: Toasts are standard generic ones instead of custom messages

    Examples:
      | locale     | update_toast               |
      | Portuguese | Declaração de escopo salva |
      | English    | Scope statement saved      |
```

---

### 2. Manage Delivery successfully
Validates the process of adding a new delivery and its criteria to an existing project (ProjectForTests), and immediately deleting it to maintain test environment cleanliness. Marked as a known bug due to generic toast notifications and a React state synchronization bug in the Criteria input field that ignores the last character typed.

* **Scenario Code:** `@ScopeStatementScenery02`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery02 @KnownBug
  Scenario Outline: Manage Delivery successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnDeliveriesTab"
    And the user clicks on "ScopeStatementPage.btnAddDelivery"
    And the user puts "Backend API" on "ScopeStatementPage.txtName"
    And the user types "06152026" into date segment "ScopeStatementPage.txtDeliveryDateSegment"
    And the user puts "API must support 10k requests." on "ScopeStatementPage.txtCriteria1"
    And the user clicks on "ScopeStatementPage.btnSaveDelivery"
    Then the system verifies that the text "<create_toast>" is visible
    When the user clicks on "ScopeStatementPage.btnDeleteFirstDelivery"
    And the user clicks on "ScopeStatementPage.btnConfirmDeleteDelivery"
    Then the system verifies that the text "<delete_toast>" is visible
    And the user closes the browser

    # Known Bug: Toasts are standard generic ones instead of custom messages
    Examples:
      | locale     | create_toast                  | delete_toast     |
      | Portuguese | Entrega criada com sucesso    | Entrega deletada |
      | English    | Delivery created successfully | Delivery deleted |
```

---

### 3. Edit Delivery successfully
Tests the capability to modify an existing delivery's attributes using the first available delivery in the persistent test project. Marked as a known bug due to generic toast notifications and the aforementioned React state sync bug on inputs.

* **Scenario Code:** `@ScopeStatementScenery03`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery03 @KnownBug
  Scenario Outline: Edit Delivery successfully (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnDeliveriesTab"
    And the user clicks on "ScopeStatementPage.btnEditFirstDelivery"
    And the user puts "Updated Backend API" on "ScopeStatementPage.txtName"
    And the user clicks on "ScopeStatementPage.btnSaveDelivery"
    Then the system verifies that the text "<update_toast>" is visible
    And the user closes the browser

    # Known Bug: Toasts are standard generic ones instead of custom messages
    Examples:
      | locale     | update_toast       |
      | Portuguese | Entrega atualizada |
      | English    | Delivery updated   |
```

---

### 4. Fail to save Delivery without criteria
Ensures the system enforces the mandatory minimum of one acceptance criterion per delivery by triggering the specific validation message when attempting to remove the default criteria block.

* **Scenario Code:** `@ScopeStatementScenery04`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery04
  Scenario Outline: Fail to save Delivery without criteria (<locale>)
    Given the user switches the application language to "<locale>"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    When the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnDeliveriesTab"
    And the user clicks on "ScopeStatementPage.btnAddDelivery"
    And the user puts "Frontend UI" on "ScopeStatementPage.txtName"
    And the user clicks on "ScopeStatementPage.btnDeleteCriteria1"
    Then the system verifies that the text "<validation_msg>" is visible
    And the user closes the browser

    Examples:
      | locale  | validation_msg                                               |
      | English | No criteria added. You must register at least one criterion. |
```

---

### 5. View Scope Statement as a read-only stakeholder
Ensures that a user with stakeholder permissions is restricted to a read-only view, validating that rich editors become immutable and addition/editing triggers inside modais are disabled.

* **Scenario Code:** `@ScopeStatementScenery05`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery05
  Scenario: View Scope Statement as a read-only stakeholder
    When the user logs out
    And the user puts credentials for user "testesec" with password "testesec"
    And the user clicks on "LoginPage.btnLogin"
    And the system verifies if the user matches "Testesec" on "ProjectPage.lblUsername"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Scope Statement phase
    Then the system verifies that the rich editor "ScopeStatementPage.txtProductScopeDescription" is read-only
    And the system verifies that the element "ScopeStatementPage.btnSave" is disabled
    When the user clicks on "ScopeStatementPage.btnDeliveriesTab"
    And the user clicks on "ScopeStatementPage.btnAddDelivery"
    Then the system verifies that the element "ScopeStatementPage.btnSaveDelivery" is disabled
    And the user closes the browser
```

---

### 6a. Submit Feedback for Delivery as a Professor successfully
Validates that a user with the Professor profile can successfully give a star rating and leave feedback within the delivery modal.

* **Scenario Code:** `@ScopeStatementScenery06a`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery06a
  Scenario Outline: Submit Feedback for Delivery as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testestakeholder" with password "testestakeholder"
    And the user clicks on "LoginPage.btnLogin"
    # Note: Using Testestakeholder as the Professor account
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnDeliveriesTab"
    And the user clicks on "ScopeStatementPage.btnViewFirstDelivery"
    And the user clicks on "FeedbackComponent.btnFeedbackBookIcon"
    And the user types timestamped text "Very descriptive delivery! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar4"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

---

### 6b. Submit Feedback for Flat Tab as a Professor successfully
Validates that a user with the Professor profile can successfully give a star rating and leave feedback within the Flat Tab.

* **Scenario Code:** `@ScopeStatementScenery06b`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery06b
  Scenario Outline: Submit Feedback for Flat Tab as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testestakeholder" with password "testestakeholder"
    And the user clicks on "LoginPage.btnLogin"
    # Note: Using Testestakeholder as the Professor account
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnFlatTab"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Very descriptive flat scope! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar4"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

---

### 6c. Submit Feedback for Definition Tab as a Professor successfully
Validates that a user with the Professor profile can successfully give a star rating and leave feedback within the Definition Tab.

* **Scenario Code:** `@ScopeStatementScenery06c`
* **Gherkin Syntax:**
```gherkin
  @ScopeStatementScenery06c
  Scenario Outline: Submit Feedback for Definition Tab as a Professor successfully (<locale>)
    When the user logs out
    And the user puts credentials for user "testestakeholder" with password "testestakeholder"
    And the user clicks on "LoginPage.btnLogin"
    # Note: Using Testestakeholder as the Professor account
    And the user switches the application language to "<locale>"
    And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
    And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
    And the user navigates to the Scope Statement phase
    And the user clicks on "ScopeStatementPage.btnDefinitionTab"
    And the user clicks on "FeedbackComponent.btnOpenFeedbackModal"
    And the user types timestamped text "Very descriptive definition scope! " on rich editor "FeedbackComponent.txtComments"
    And the user clicks on "FeedbackComponent.btnStar4"
    And the user clicks on "FeedbackComponent.btnSendFeedback"
    Then the system verifies that the text "<feedback_toast>" is visible
    And the user closes the browser

    Examples:
      | locale     | feedback_toast                  |
      | Portuguese | Feedback atualizado com sucesso |
      | English    | Feedback updated successfully   |
```

---

## 🔗 Related Resources
* [UC27 - Scope Statement](UC27)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
