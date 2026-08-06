# RF04 - Access Documents (Project Navigation Modal)

Validates the automation of the Access Documents feature (UC04), covering global navigation modal access upon project selection, toggling between Phases view and Knowledge Areas view, phase search filtering, Knowledge Area drill-down filtering, card description toggling, expanded view toggling, closing the modal, and routing directly to document screens.

## 📋 Scenarios and Gherkin Specifications

### 1. Open Access Documents modal and verify default Phases view

Verifies that clicking on a project name link opens the Access Documents modal in the default "Phases" view, rendering document cards (e.g., Project Charter, Business Case) and displaying active Workspace and Project context in the bottom footer.

* **Scenario Code:** `@AccessDocumentsScenery01`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery01
Scenario: Open Access Documents modal and verify default Phases view
  When the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  Then the system verifies that the text "Phases" is visible
  And the system verifies that the text "Project Charter" is visible
  And the system verifies that the text "Business Case" is visible
  And the system verifies that the text "WorkspaceForTests" is visible
  And the system verifies that the text "ProjectForTests" is visible
  And the user closes the browser
```

---

### 2. Toggle between Phases view and Areas view

Validates the bottom-left "List phases" toggle button. Clicking it switches the view from individual phase cards to high-level PMBOK Knowledge Areas (Integration, Scope, Schedule), and clicking it again restores the Phases view.

* **Scenario Code:** `@AccessDocumentsScenery02`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery02
Scenario: Toggle between Phases view and Areas view
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user clicks on "ProjectNavigationModalPage.btnToggleListPhases"
  Then the system verifies that the text "Areas" is visible
  And the system verifies that the text "Integration" is visible
  And the system verifies that the text "Scope" is visible
  And the system verifies that the text "Schedule" is visible
  When the user clicks on "ProjectNavigationModalPage.btnToggleListPhases"
  Then the system verifies that the text "Phases" is visible
  And the user closes the browser
```

---

### 3. Filter project phases using the top search bar

Tests real-time search filtering at the top of the modal. Typing a keyword ("Charter") filters the grid to display matching document cards.

* **Scenario Code:** `@AccessDocumentsScenery03`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery03
Scenario: Filter project phases using the top search bar
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user puts "Charter" on "ProjectNavigationModalPage.txtSearchPhases"
  Then the system verifies that the text "Project Charter" is visible
  And the user closes the browser
```

---

### 4. Drill down into a Knowledge Area card to filter area phases

Validates drilling down from Areas view: clicking an Area card (e.g. "Integration") automatically switches to Phases view and filters to display phases under that Knowledge Area.

* **Scenario Code:** `@AccessDocumentsScenery04`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery04
Scenario: Drill down into a Knowledge Area card to filter area phases
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "ProjectNavigationModalPage.btnToggleListPhases"
  Then the system verifies that the text "Areas" is visible
  When the user clicks on "ProjectNavigationModalPage.btnAreaIntegrationCard"
  Then the system verifies that the text "Phases" is visible
  And the system verifies that the text "Integration" is visible
  And the user closes the browser
```

---

### 5. Toggle card descriptions on and off

Validates the top-right description toggle control, ensuring card description text (e.g., "Document that formalizes") is visible by default, becomes hidden when toggled off, and is restored when toggled back on.

* **Scenario Code:** `@AccessDocumentsScenery05`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery05
Scenario: Toggle card descriptions on and off
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  Then the system verifies that the text "Document that formalizes" is visible
  When the user clicks on "ProjectNavigationModalPage.btnToggleCardDescriptions"
  Then the system verifies that the text "Document that formalizes" is not visible
  When the user clicks on "ProjectNavigationModalPage.btnToggleCardDescriptions"
  Then the system verifies that the text "Document that formalizes" is visible
  And the user closes the browser
```

---

### 6. Toggle expanded view mode of navigation modal

Validates the top-right expanded mode toggle control, expanding the navigation overlay to full size and restoring it.

* **Scenario Code:** `@AccessDocumentsScenery06`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery06
Scenario: Toggle expanded view mode of navigation modal
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user clicks on "ProjectNavigationModalPage.btnToggleExpandedMode"
  And the user clicks on "ProjectNavigationModalPage.btnToggleExpandedMode"
  Then the system verifies that the text "Phases" is visible
  And the user closes the browser
```

---

### 7. Close navigation modal using top close button

Validates that clicking the close button ("X") closes the overlay modal and returns the user to the active project workspace view.

* **Scenario Code:** `@AccessDocumentsScenery07`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery07
Scenario: Close navigation modal using top close button
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user clicks on "ProjectNavigationModalPage.btnCloseModal"
  Then the system verifies that the text "ProjectForTests" is visible
  And the user closes the browser
```

---

### 8. Route directly to a document screen from phase card

Validates end-to-end document routing: clicking a phase card (e.g. "Project Charter") closes the navigation modal and opens the target document screen.

* **Scenario Code:** `@AccessDocumentsScenery08`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery08
Scenario: Route directly to a document screen from phase card
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  When the user clicks on "ProjectNavigationModalPage.btnPhaseProjectCharterCard"
  Then the system verifies that the text "Project Charter" is visible
  And the user closes the browser
```

---

### 9. Re-open Access Documents modal via sidebar Dashboard link

Validates re-opening the navigation modal from within an active project using the Dashboard option in the left sidebar (`ProjectNavigationModalPage.btnDashboard`).

* **Scenario Code:** `@AccessDocumentsScenery09`
* **Gherkin Syntax:**
```gherkin
@AccessDocumentsScenery09
Scenario: Re-open Access Documents modal via sidebar Dashboard link
  And the user clicks on "ProjectPage.btnOpenProjectByName" replacing with "ProjectForTests"
  And the user clicks on "ProjectNavigationModalPage.btnCloseModal"
  When the user clicks on "ProjectNavigationModalPage.btnDashboard"
  Then the system verifies that the text "Phases" is visible
  And the system verifies that the text "Project Charter" is visible
  And the user closes the browser
```

---

## 🔗 Related Resources
* [UC04 - Access Documents (Project Navigation Modal)](UC04)
* [Return to Functional Requirements](FunctionRequirements)
* [Testing Framework Overview](AutomatedTestingFramework)
* [Home](Home)
