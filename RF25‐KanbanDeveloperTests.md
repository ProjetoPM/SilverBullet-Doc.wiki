# RF25 - Kanban Board — Developer

Validates the automation of the Kanban Board for the **Developer** role (UC24). Developers have partial access: they can view and interact **only** with the Development board. They cannot see the Management context tab (BR03), cannot drag cards to/from Backlog or Done (BR07), and can only edit their own Realized Hours in the Edit modal (BR11).

## 📋 Scenarios and Gherkin Specifications

### 1. Developer cannot access the Management Kanban board (BR03)

Validates BR03: activities flagged as Management are completely invisible to Developers. The entire Management context tab must be inaccessible (disabled or hidden) for users holding only the Developer profile.

* **Scenario Code:** `@KanbanDeveloperScenery01`
* **Gherkin Syntax:**
```gherkin
@KanbanDeveloperScenery01 @KnownBug
Scenario: Developer cannot access the Management Kanban board (BR03)
  # BR03: Activities flagged as Management are completely invisible to Developers.
  # The entire Management context tab must be inaccessible.
  # Requires a Developer test account — confirm credentials before removing @KnownBug.
  When the user logs out
  And the user puts credentials for user "testdeveloper" with password "testdeveloper"
  And the user clicks on "LoginPage.btnLogin"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  Then the system verifies that the element "KanbanPage.btnManagementTab" is disabled
  And the user closes the browser
```

---

### 2. Developer cannot drag activity card to Backlog or Done (BR07)

Validates BR07 negative path: Developers are restricted from dragging cards to or from the Backlog and Done columns. After the attempt, the card must snap back to its original column.

* **Scenario Code:** `@KanbanDeveloperScenery02`
* **Gherkin Syntax:**
```gherkin
@KanbanDeveloperScenery02 @KnownBug
Scenario: Developer cannot drag activity card to Backlog or Done (BR07)
  # BR07: Developers can only move cards between To do, In progress, and In review.
  # Dragging to Backlog or Done must be rejected — card snaps back to original column.
  # Requires a Developer test account — confirm credentials before removing @KnownBug.
  When the user logs out
  And the user puts credentials for user "testdeveloper" with password "testdeveloper"
  And the user clicks on "LoginPage.btnLogin"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user navigates to the Activities Kanban phase
  When the user drags card "TestActivity" to column "Done"
  Then the system verifies that card "TestActivity" is in column "In progress"
  And the user closes the browser
```

---

### 3. Developer can update activity status within allowed columns (BR07)

Validates BR07 positive path: Developers are allowed to drag cards between To do, In progress, and In review without restrictions.

* **Scenario Code:** `@KanbanDeveloperScenery03`
* **Gherkin Syntax:**
```gherkin
@KanbanDeveloperScenery03 @KnownBug
Scenario: Developer can update activity status within allowed columns (BR07)
  # Developer is allowed to drag between To do, In progress, and In review only.
  # Requires a Developer test account — confirm credentials before removing @KnownBug.
  When the user logs out
  And the user puts credentials for user "testdeveloper" with password "testdeveloper"
  And the user clicks on "LoginPage.btnLogin"
  And the user clicks on "WorkspacePage.btnOpenWorkspace" replacing with "WorkspaceForTests"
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

## 🔗 Related Resources
* [UC24 / UC25 - Activities Kanban](UC24-UC25)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
