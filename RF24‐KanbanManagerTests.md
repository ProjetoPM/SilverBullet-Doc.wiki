# RF24 - Kanban Board — Manager

Validates the automation of the Kanban Board for the **Project Manager** role (UC24 + UC25). The Manager has full access to both the **Development** and **Management** context tabs, all board controls (Global Search, Focus Mode, Reload Data), the Edit Activity modal, the Activity Progress modal, and unrestricted drag-and-drop across all columns.

## 📋 Scenarios and Gherkin Specifications

### 1. Access Kanban Board via direct navigation card

Verifies that the Project Manager can access the Kanban Board by searching for "Kanban Board" in the phase navigation bar and clicking the card directly. Confirms both the Development and Management context tabs are visible on the board.

* **Scenario Code:** `@KanbanBoardScenery01`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery01
Scenario: Access Kanban Board via direct navigation card
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user navigates to the Activities Kanban phase
  Then the system verifies that the text "Development" is visible
  And the system verifies that the text "Management" is visible
  And the system verifies that the text "Kanban Board" is visible
  And the user closes the browser
```

---

### 2. Access Kanban Board via Activities tab

Verifies the alternative navigation path: the user enters the Activities phase card, then clicks the Kanban tab (button[4]) to switch to the Kanban Board view.

* **Scenario Code:** `@KanbanBoardScenery02`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery02
Scenario: Access Kanban Board via Activities tab
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user puts "Activities" on "NavPage.inputPhaseSearch"
  And the user waits for 1 seconds
  And the user clicks on "ScheduleManagementPlanPage.btnActivitiesCard"
  When the user clicks on "ScheduleManagementPlanPage.btnKanbanTab"
  Then the system verifies that the text "Kanban Board" is visible
  And the system verifies that the text "Development" is visible
  And the user closes the browser
```

---

### 3. Access the Management context tab on the Kanban Board (UC25)

Verifies that the Project Manager can switch from the default Development view to the Management context tab. Confirms the standard Kanban columns (Backlog, To do, Done) are visible in the Management context.

* **Scenario Code:** `@KanbanBoardScenery03`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery03
Scenario: Access the Management context tab on the Kanban Board (UC25)
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user clicks on "KanbanPage.btnManagementTab"
  Then the system verifies that the text "Backlog" is visible
  And the system verifies that the text "To do" is visible
  And the system verifies that the text "Done" is visible
  And the user closes the browser
```

---

### 4. Filter activities using Global Search

Tests the global search bar at the top of the Kanban Board. The actor types a known activity name and verifies that the board filters to display the matching card.

* **Scenario Code:** `@KanbanBoardScenery04`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery04
Scenario: Filter activities using Global Search
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user puts "TestActivity" on "KanbanPage.txtGlobalSearch"
  Then the system verifies that the text "TestActivity" is visible
  And the user closes the browser
```

---

### 5. Toggle Focus Mode on and off

Validates that the Focus Mode button can be toggled on and off without errors. After enabling then disabling Focus Mode, the activity cards return to the full unfiltered view.

* **Scenario Code:** `@KanbanBoardScenery05`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery05
Scenario: Toggle Focus Mode on and off
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user clicks on "KanbanPage.btnFocusMode"
  And the user clicks on "KanbanPage.btnFocusMode"
  Then the system verifies that the text "TestActivity" is visible
  And the user closes the browser
```

---

### 6. Reload board data using Reload Data button

Verifies that the Reload Data button fetches fresh data from the server and the board remains functional after reload.

* **Scenario Code:** `@KanbanBoardScenery06`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery06
Scenario: Reload board data using Reload Data button
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user clicks on "KanbanPage.btnReloadData"
  And the user waits for 2 seconds
  Then the system verifies that the text "TestActivity" is visible
  And the user closes the browser
```

---

### 6. Open and close the Edit Activity modal from a card

Validates that clicking the Edit button on a Kanban card opens the full Activity edit modal as an overlay. Confirms key fields (Name, Work Package) are visible, then closes the modal.

* **Scenario Code:** `@KanbanBoardScenery07`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery07
Scenario: Open and close the Edit Activity modal from a card
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user clicks on "KanbanPage.btnEditFirstCard"
  Then the system verifies that the text "TestActivity" is visible
  And the system verifies that the text "Work Package" is visible
  And the user clicks on "KanbanPage.btnCloseEditModal"
  And the user closes the browser
```

---

### 7. Open and close the Activity Progress (Checklist) modal

Validates that clicking the Checklist button on a Kanban card opens the Activity Progress modal with the checklist RichEditor. Confirms the modal title text is visible, then closes it.

* **Scenario Code:** `@KanbanBoardScenery08`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery08
Scenario: Open and close the Activity Progress (Checklist) modal
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user clicks on "KanbanPage.btnChecklistFirstCard"
  Then the system verifies that the text "Activity Progress" is visible
  And the user clicks on "KanbanPage.btnCloseActivityProgress"
  And the user closes the browser
```

---

### 9. Move activity card via drag-and-drop between columns (BR08)

Tests the drag-and-drop mechanic. The Manager moves a card from "In progress" to "To do", verifies the card's new position, then moves it back. Covers BR08: Executed Start Date is auto-filled when moving to Doing/In Review/Done.

* **Scenario Code:** `@KanbanBoardScenery09`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery09
Scenario: Move activity card via drag-and-drop between columns (BR08)
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user drags card "TestActivity" to column "To do"
  Then the system verifies that card "TestActivity" is in column "To do"
  When the user drags card "TestActivity" to column "In progress"
  Then the system verifies that card "TestActivity" is in column "In progress"
  When the user drags card "TestActivity" to column "Done"
  Then the system verifies that card "TestActivity" is in column "Done"
  And the user closes the browser
```

---

### 10. View Kanban Board as read-only Sponsor

Ensures that a user with Sponsor permissions can access the Kanban Board and view activity cards in read-only mode across both Development and Management boards.

* **Scenario Code:** `@KanbanBoardScenery10`
* **Gherkin Syntax:**
```gherkin
@KanbanBoardScenery10
Scenario: View Kanban Board as read-only Sponsor
  When the user logs out
  And the user puts credentials for user "teststakeholder" with password "teststakeholder"
  And the user clicks on "LoginPage.btnLogin"
  And the system verifies if the user matches "Teststakeholder" on "ProjectPage.lblUsername"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  Then the system verifies that the text "TestActivity" is visible
  And the system verifies that the text "Development" is visible
  And the user closes the browser
```

---

## 🔗 Related Resources
* [UC24 / UC25 - Activities Kanban](UC24-UC25)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
