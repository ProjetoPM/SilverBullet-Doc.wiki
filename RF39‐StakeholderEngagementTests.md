# RF39 - MaintainStakeholderEngagement

Validates the automation of Stakeholder Engagement management, verifying engagement editing, assessment creation, read-only permissions for the Sponsor profile, and feedback functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Edit Stakeholder Engagement successfully
Verifies the complete flow of editing a stakeholder's engagement levels, strategy, and observations. Known Bug added as the save toast displays a raw i18n key instead of the translated success message in both languages.

* **Scenario Code:** `@MaintainStakeholderEngagementScenery01`
* **Gherkin Syntax:**
```gherkin
@MaintainStakeholderEngagementScenery01 @KnowBug
Scenario Outline: Edit Stakeholder Engagement successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEdit"
  And the user clicks on "MaintainStakeholderEngagement.btnDesiredEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngaged"
  And the user clicks on "MaintainStakeholderEngagement.btnCurrentEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnNatural"
  And the user types "<text>" on rich editor "MaintainStakeholderEngagement.txtEngagementStrategy"
  And the user types "<text>" on rich editor "MaintainStakeholderEngagement.txtImpactOfChangesAndScopeForIP"
  And the user types "<text>" on rich editor "MaintainStakeholderEngagement.txtObservations"
  And the user clicks on "MaintainStakeholderEngagement.btnSave"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term           | text  | save_toast |
    | Portuguese | engajamento          | Teste | Engajamento de stakeholder editado com sucesso   |
    | English    | engagement           | Test  | Stakeholder engagement successfully edited   |

  # Known Bug: Toast displays raw i18n key 'stakeholder_engagement.updated'
  # instead of translated message in both Portuguese and English
```
---

### 2. Create a new Assessment successfully
Verifies the complete flow of creating a new stakeholder assessment, filling in the name, number of managers, and number of team members.

* **Scenario Code:** `@MaintainStakeholderEngagementScenery02`
* **Gherkin Syntax:**
```gherkin
@MaintainStakeholderEngagementScenery02
Scenario Outline: Create a new Assessment successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEdit"
  And the user clicks on "MaintainStakeholderEngagement.btnAssessment"
  And the user clicks on "MaintainStakeholderEngagement.btnNewAssessment"
  And the user puts "<name>" on "MaintainStakeholderEngagement.txtName"
  And the user puts "<managers>" on "MaintainStakeholderEngagement.txtNumberOfManagers"
  And the user puts "<members>" on "MaintainStakeholderEngagement.txtNumberOfTeamMembers"
  And the user clicks on "MaintainStakeholderEngagement.btnSaveAssessment"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term  | name  | managers | members | save_toast |
    | Portuguese | engajamento | Teste | 1        | 1       | Avaliação da parte interessada criada com sucesso            |
    | English    | engagement  | Test  | 1        | 1       | Stakeholder assessment successfully created            |
```
---

### 3. View as a read-only Sponsor (Save button should be disabled)
Ensures that users with Sponsor permissions have a read-only view of the Stakeholder Engagement, with the Save control disabled. Known Bug added as the {Save} button might not actually be disabled for Sponsors, requiring manual verification.

* **Scenario Code:** `@MaintainStakeholderEngagementScenery03`
* **Gherkin Syntax:**
```gherkin
@MaintainStakeholderEngagementScenery03 @KnownBug
Scenario: View as a read-only Sponsor (Save button should be disabled)
  Given the user switches the application language to "Portuguese"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "engajamento" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testesec" with password "testesec"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "engajamento" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEdit"
  Then the system verifies that the element "MaintainStakeholderEngagement.btnSave" is disabled
  And the user closes the browser

  # Known Bug: btnSave might not be disabled for Sponsors — manual verification required
```
---

### 4. Submit Feedback as a Professor
Validates that the Stakeholder profile can successfully submit feedback on the Stakeholder Engagement, with a confirmation toast displayed after sending.

* **Scenario Code:** `@MaintainStakeholderEngagementScenery04`
* **Gherkin Syntax:**
```gherkin
@MaintainStakeholderEngagementScenery04
Scenario Outline: Submit Feedback as a Professor (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "<search_term>" on "MaintainStakeholderEngagement.txtMaintainStakeholderEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnEngagement"
  And the user clicks on "MaintainStakeholderEngagement.btnFeedBack"
  And the user types timestamped text "Great engagement! " on rich editor "MaintainStakeholderEngagement.txtComments"
  And the user clicks on "MaintainStakeholderEngagement.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | search_term  | feedback_toast                  |
    | Portuguese | engajamento | Feedback atualizado com sucesso |
    | English    | engagement  | Feedback updated successfully   |
```
---

## 🔗 Related Resources
* [Maintain Stakeholder Engagement](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC39)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
