# RF06 - EvaluateStudent

Validates the automation of Weekly Evaluation management, verifying submission evaluation, feedback, listing, editing, and deletion functionalities.

## 📋 Scenarios and Gherkin Specifications

### 1. Create a new Weekly Evaluation successfully
Verifies the complete flow of evaluating a student's submission, including opening the submission, selecting the evaluation notice, and confirming the assessment.

* **Scenario Code:** `@EvaluateStudentScenery01`
* **Gherkin Syntax:**
```gherkin
@EvaluateStudentScenery01
Scenario Outline: Create a new Weekly Evaluation successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user clicks on "EvaluateStudent.btnSubmissions"
  And the user clicks on "EvaluateStudent.btnOpen"
  And the user clicks on "EvaluateStudent.btnOpen2"
  And the user clicks on "EvaluateStudent.btnEvaluation"
  And the user clicks on "EvaluateStudent.btnNotice"
  And the user clicks on "EvaluateStudent.btnGetNotice"
  And the user clicks on "EvaluateStudent.btnSaveSubmissions"
  And the user clicks on "EvaluateStudent.btnConfirmSubmissions"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                             |
    | Portuguese | Submissão avaliada com sucesso         |
    | English    | Submission evaluated successfully |
```
---

### 2. Create a new feedback Weekly Evaluation successfully
Verifies the flow of submitting feedback on a student's weekly evaluation submission.

* **Scenario Code:** `@EvaluateStudentScenery02`
* **Gherkin Syntax:**
```gherkin
@EvaluateStudentScenery02
Scenario Outline: Create a new feedback Weekly Evaluation successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user clicks on "EvaluateStudent.btnSubmissions"
  And the user clicks on "EvaluateStudent.btnOpen"
  And the user clicks on "EvaluateStudent.btnOpen2"
  And the user clicks on "EvaluateStudent.btnEvaluation"
  And the user clicks on "EvaluateStudent.btnNotice"
  And the user clicks on "EvaluateStudent.btnGetNotice"
  And the user clicks on "EvaluateStudent.btnFeedback"
  And the user types timestamped text "test " on rich editor "EvaluateStudent.txtComments"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                                  |
    | Portuguese | Feedback atualizado com sucesso             |
    | English    | Feedback updated successfully               |
```
---

### 3. List a Weekly Evaluation successfully
Verifies that the list of weekly evaluation submissions can be opened and displayed correctly.

* **Scenario Code:** `@EvaluateStudentScenery03`
* **Gherkin Syntax:**
```gherkin
@EvaluateStudentScenery03
Scenario: List a Weekly Evaluation successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user clicks on "EvaluateStudent.btnSubmissions"
  And the user clicks on "EvaluateStudent.btnOpen"
  And the user clicks on "EvaluateStudent.btnOpen2"
  And the user closes the browser
```
---

### 4. Edit new Weekly Evaluation successfully
Validates the editing flow of a weekly evaluation, including changing its type and saving the changes.

* **Scenario Code:** `@EvaluateStudentScenery04`
* **Gherkin Syntax:**
```gherkin
@EvaluateStudentScenery04
Scenario Outline: Edit new Weekly Evaluation successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user clicks on "EvaluateStudent.btnSubmissions"
  And the user clicks on "EvaluateStudent.btnEdit"
  And the user clicks on "EvaluateStudent.btnType"
  And the user clicks on "EvaluateStudent.btnGetType"
  And the user clicks on "EvaluateStudent.btnSaveChanges"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                             |
    | Portuguese |  Avaliação semanal atualizada com sucesso        |
    | English    |Weekly assessment updated successfully      |
```
---

### 5. Delete a Weekly Evaluation successfully
Validates the deletion flow of a weekly evaluation, with a confirmation toast displayed after the deletion is confirmed.

* **Scenario Code:** `@EvaluateStudentScenery05`
* **Gherkin Syntax:**
```gherkin
@EvaluateStudentScenery05
Scenario Outline: Delete a Weekly Evaluation successfully (<locale>)
  Given the user switches the application language to "<locale>"
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user logs out
  And the user waits for 2 seconds
  And the user logs in as "deividbeise@gmail.com" with password "533114Deivid"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user waits for 2 seconds
  And the user clicks on "EvaluateStudent.btnWeeklyEvaluation"
  And the user clicks on "EvaluateStudent.btnDelete"
  And the user clicks on "EvaluateStudent.btnConfirmDelete"
  Then the system verifies that the text "<save_toast>" is visible
  And the user closes the browser

  Examples:
    | locale     | save_toast                             |
    | Portuguese |  Avaliação semanal deletada com sucesso        |
    | English    |    Weekly assessment successfully deleted      |
```
---

## 🔗 Related Resources
* [Evaluate Student](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/UC06)
* [Return to Functional Requirements](https://github.com/ProjetoPM/SilverBullet-Doc/wiki/FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](https://github.com/ProjetoPM/SilverBullet-Doc/wiki)
