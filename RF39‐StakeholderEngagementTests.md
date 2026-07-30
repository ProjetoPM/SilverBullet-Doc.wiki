#RF39 StakeholderEngagementTests 

maintain stakeholder engagement

## 📋 Scenarios and Gherkin Specifications

### 1. Edit Stakeholder Engagement successfully

* **Scenario Code:** `@StakeholderEngagementtScenery01`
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
* **Scenario Code:** `@StakeholderEngagementtScenery02`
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
      | Portuguese | engajamento | Teste | 1        | 1       | Avaliação da parte interessada criada com sucesso   |
      | English    | engagement  | Test  | 1        | 1       | Stakeholder assessment successfully created  |

```
---

### 3. View as a read-only Sponsor (Save button should be disabled)
* **Scenario Code:** `@StakeholderEngagementtScenery03`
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

```
---

### 4. Submit Feedback as a Professor
* **Scenario Code:** `@StakeholderEngagementtScenery04`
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


## 🔗 Related Resources
* [Stakeholder Engagement](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC39)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
