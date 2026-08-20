# RF70 - Feedback

Validates the automation of the Feedback (Professor Evaluation) module, verifying that a Professor can submit feedback on a document, that the Project Manager is notified via the Reviews panel, and that feedback can be marked as read.

## 📋 Scenarios and Gherkin Specifications

### 1. Professor submits feedback and Project Manager sees it in Reviews
Verifies the complete flow: the Project Manager first fills and saves the Business Case document, then logs out; the Professor (`testestakeholder`) logs in, opens the same document, and submits feedback; finally the Project Manager logs back in and checks the Reviews panel for the pending evaluation. Known Bug added as, per UC70 items 3.1/3.2, submitting feedback should generate a numeric badge notification on the {Reviews} button and list the document in the Reviews panel — in practice, no notification/badge appears.

* **Scenario Code:** `@FeedbackScenery01`
* **Gherkin Syntax:**
```gherkin
@FeedbackScenery01 @KnownBug
Scenario Outline: Professor submits feedback and Project Manager sees it in Reviews (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Feedback.btnCardBusinessCase"
  And the user types "teste" on rich editor "Feedback.txtSituationAnalysis"
  And the user types "teste" on rich editor "Feedback.txtRecommendation"
  And the user clicks on "Feedback.btnSave"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "testestakeholder" with password "testestakeholder"
  And the user switches the application language to "<locale>"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Feedback.btnCardBusinessCase"
  And the user clicks on "Feedback.btnFeedback"
  And the user types timestamped text "Great business case! " on rich editor "Feedback.txtComments"
  And the user clicks on "Feedback.btnSendFeedback"
  Then the system verifies that the text "<feedback_toast>" is visible
  And the user logs out
  And the user waits for 2 seconds
  And the user puts his credentials
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Teste" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "Feedback.btnReviews"
  Then the system verifies that the text "Caso de Negócios" is visible
  And the user closes the browser

  # Known Bug: Per UC70 item 3.1/3.2, submitting feedback as a Professor should generate
  # a notification with a numeric badge on the {Reviews} button and list the reviewed
  # document in the Reviews panel. In practice, no notification/badge appears and the
  # Reviews list does not show the pending evaluation — manual verification required.
  Examples:
    | locale     | feedback_toast                  |
    | Portuguese | Feedback atualizado com sucesso |
    | English    | Feedback updated successfully   |
```
---

### 2. Student mark read feedback
Validates that the Project Manager can mark a submitted feedback as read from within the document's Feedback panel, with a confirmation toast displayed after the action.

* **Scenario Code:** `@FeedbackScenery02`
* **Gherkin Syntax:**
```gherkin
@FeedbackScenery02
Scenario Outline: Student mark read feedback (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "Feedback.btnCardBusinessCase"
  And the user clicks on "Feedback.btnFeedback"
  And the user clicks on "Feedback.btnMarkAsRead"
  Then the system verifies that the text "<read_toast>" is visible

  Examples:
    | locale     | read_toast       |
    | Portuguese | lido com sucesso |
    | English    | successfully read |
```
---

## 🔗 Related Resources
* [Feedback](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC70)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
