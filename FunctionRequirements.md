<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>User Stories — SilverBullet</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Lora:ital,wght@0,600;1,400&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:        #0f1117;
      --surface:   #171c28;
      --border:    #252d42;
      --accent:    #4f8ef7;
      --text:      #dde3f0;
      --muted:     #7a88a8;
      --tag-bg:    #1e2840;
    }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 40px 24px 80px;
    }

    header { max-width: 1320px; margin: 0 auto 40px; }
    .eyebrow {
      font-family: 'DM Mono', monospace; font-size: 11px;
      letter-spacing: .18em; text-transform: uppercase; color: var(--accent); margin-bottom: 8px;
    }
    h1 { font-family: 'Lora', serif; font-size: clamp(28px,4vw,44px); font-weight: 600; color: #f0f4ff; line-height: 1.15; }
    h1 em { font-style: italic; color: var(--accent); }
    .subtitle { font-size: 14px; color: var(--muted); margin-top: 6px; }

    .controls {
      max-width: 1320px; margin: 0 auto 24px;
      display: flex; flex-wrap: wrap; gap: 10px; align-items: center;
    }
    .search-wrap { position: relative; flex: 1; min-width: 200px; max-width: 340px; }
    .search-wrap svg {
      position: absolute; left: 12px; top: 50%; transform: translateY(-50%);
      color: var(--muted); width: 14px; height: 14px; pointer-events: none;
    }
    input[type="search"] {
      width: 100%; padding: 9px 12px 9px 34px;
      background: var(--surface); border: 1px solid var(--border); border-radius: 8px;
      color: var(--text); font-size: 13px; font-family: 'DM Sans', sans-serif;
      outline: none; transition: border-color .2s;
    }
    input[type="search"]::placeholder { color: var(--muted); }
    input[type="search"]:focus { border-color: var(--accent); }

    select {
      padding: 9px 30px 9px 12px; background: var(--surface);
      border: 1px solid var(--border); border-radius: 8px;
      color: var(--text); font-size: 13px; font-family: 'DM Sans', sans-serif;
      outline: none; appearance: none; cursor: pointer; transition: border-color .2s;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%237a88a8' stroke-width='2'%3E%3Cpolyline points='6 9 12 15 18 9'/%3E%3C/svg%3E");
      background-repeat: no-repeat; background-position: right 10px center;
    }
    select:focus { border-color: var(--accent); }

    .count-badge { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--muted); margin-left: auto; }
    .count-badge strong { color: var(--accent); }

    .table-wrap {
      max-width: 1320px; margin: 0 auto; overflow-x: auto;
      border: 1px solid var(--border); border-radius: 12px;
    }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }

    thead { background: var(--surface); position: sticky; top: 0; z-index: 2; }
    thead th {
      padding: 13px 16px; text-align: left;
      font-family: 'DM Mono', monospace; font-size: 10.5px; font-weight: 500;
      letter-spacing: .12em; text-transform: uppercase; color: var(--muted);
      border-bottom: 1px solid var(--border); white-space: nowrap;
      cursor: pointer; user-select: none; transition: color .15s;
    }
    thead th:hover { color: var(--text); }
    thead th.sorted { color: var(--accent); }
    .sort-icon { margin-left: 4px; opacity: .45; font-style: normal; }
    thead th.sorted .sort-icon { opacity: 1; }

    tbody tr { border-bottom: 1px solid var(--border); transition: background .12s; }
    tbody tr:last-child { border-bottom: none; }
    tbody tr:hover { background: rgba(79,142,247,.05); }
    tbody tr.hidden { display: none; }

    td { padding: 12px 16px; vertical-align: top; }
    td.col-id   { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--accent); white-space: nowrap; font-weight: 500; }
    td.col-name { font-weight: 500; color: #eef2ff; min-width: 160px; }
    td.col-story{ color: var(--muted); font-size: 12.5px; line-height: 1.6; min-width: 300px; max-width: 460px; }
    td.col-desc { color: var(--muted); font-size: 12px; line-height: 1.55; min-width: 200px; max-width: 320px; }

    .pill {
      display: inline-block; padding: 3px 9px; border-radius: 99px;
      font-family: 'DM Mono', monospace; font-size: 10.5px; font-weight: 500;
      letter-spacing: .03em; white-space: nowrap;
    }
    .role-pill { background: var(--tag-bg); color: #93b4f0; border: 1px solid #2d3d60; }

    .p-very-high { background: rgba(244,63,94,.12);  color: #f43f5e; border: 1px solid rgba(244,63,94,.3); }
    .p-high      { background: rgba(251,146,60,.12); color: #fb923c; border: 1px solid rgba(251,146,60,.3); }
    .p-medium    { background: rgba(250,204,21,.12); color: #facc15; border: 1px solid rgba(250,204,21,.3); }
    .p-low       { background: rgba(74,222,128,.12); color: #4ade80; border: 1px solid rgba(74,222,128,.3); }

    .s-implemented { background: rgba(34,197,94,.12);   color: #22c55e; border: 1px solid rgba(34,197,94,.3); }
    .s-in-dev      { background: rgba(96,165,250,.12);  color: #60a5fa; border: 1px solid rgba(96,165,250,.3); }
    .s-refactoring { background: rgba(244,114,182,.12); color: #f472b6; border: 1px solid rgba(244,114,182,.3); }
    .s-waiting     { background: rgba(249,115,22,.12);  color: #f97316; border: 1px solid rgba(249,115,22,.3); }
    .s-designed    { background: rgba(167,139,250,.12); color: #a78bfa; border: 1px solid rgba(167,139,250,.3); }
    .s-pending     { background: rgba(148,163,184,.12); color: #94a3b8; border: 1px solid rgba(148,163,184,.3); }

    .c-very-high { background: rgba(232,121,249,.12); color: #e879f9; border: 1px solid rgba(232,121,249,.3); }
    .c-high      { background: rgba(244,63,94,.12);   color: #f43f5e; border: 1px solid rgba(244,63,94,.3); }
    .c-medium    { background: rgba(251,146,60,.12);  color: #fb923c; border: 1px solid rgba(251,146,60,.3); }
    .c-low       { background: rgba(74,222,128,.12);  color: #4ade80; border: 1px solid rgba(74,222,128,.3); }

    .legend { max-width: 1320px; margin: 28px auto 0; display: flex; flex-wrap: wrap; gap: 28px; }
    .legend-group { display: flex; flex-direction: column; gap: 6px; }
    .legend-label {
      font-family: 'DM Mono', monospace; font-size: 10px;
      letter-spacing: .14em; text-transform: uppercase; color: var(--muted);
    }
    .legend-items { display: flex; flex-wrap: wrap; gap: 6px; }

    .empty-row td { text-align: center; padding: 48px; color: var(--muted); font-style: italic; }

    @media (max-width: 600px) {
      body { padding: 24px 12px 60px; }
      .controls { flex-direction: column; align-items: stretch; }
      .count-badge { margin-left: 0; }
    }
  </style>
</head>
<body>

<header>
  <p class="eyebrow">SilverBullet · Functional Requirements</p>
  <h1>User <em>Stories</em></h1>
  <p class="subtitle">69 stories · use filters and search below to navigate</p>
</header>

<div class="controls">
  <div class="search-wrap">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/>
    </svg>
    <input type="search" id="searchInput" placeholder="Search by ID, name, or story…" />
  </div>
  <select id="filterRole">
    <option value="">All roles</option>
    <option>All</option><option>Manager</option><option>Professor</option>
    <option>Developer</option><option>Manager/Developer</option>
    <option>Creator</option><option>User</option>
  </select>
  <select id="filterPriority">
    <option value="">All priorities</option>
    <option>Very High</option><option>High</option><option>Medium</option><option>Low</option>
  </select>
  <select id="filterStatus">
    <option value="">All statuses</option>
    <option>Implemented</option><option>In Development</option>
    <option>Refactoring in Progress</option><option>Awaiting Refactoring</option>
    <option>Designed</option><option>Pending</option>
  </select>
  <select id="filterComplexity">
    <option value="">All complexities</option>
    <option>Very High</option><option>High</option><option>Medium</option><option>Low</option>
  </select>
  <span class="count-badge">Showing <strong id="countVisible">69</strong> of 69</span>
</div>

<div class="table-wrap">
  <table id="mainTable">
    <thead>
      <tr>
        <th data-col="id">ID <em class="sort-icon">↕</em></th>
        <th data-col="name">Name <em class="sort-icon">↕</em></th>
        <th data-col="role">Role <em class="sort-icon">↕</em></th>
        <th data-col="story">User Story</th>
        <th data-col="priority">Priority <em class="sort-icon">↕</em></th>
        <th data-col="status">Status <em class="sort-icon">↕</em></th>
        <th data-col="complexity">Complexity <em class="sort-icon">↕</em></th>
        <th data-col="desc">Description</th>
      </tr>
    </thead>
    <tbody id="tableBody"></tbody>
  </table>
</div>

<div class="legend">
  <div class="legend-group">
    <div class="legend-label">Priority</div>
    <div class="legend-items">
      <span class="pill p-very-high">Very High</span>
      <span class="pill p-high">High</span>
      <span class="pill p-medium">Medium</span>
      <span class="pill p-low">Low</span>
    </div>
  </div>
  <div class="legend-group">
    <div class="legend-label">Status</div>
    <div class="legend-items">
      <span class="pill s-implemented">Implemented</span>
      <span class="pill s-in-dev">In Development</span>
      <span class="pill s-refactoring">Refactoring in Progress</span>
      <span class="pill s-waiting">Awaiting Refactoring</span>
      <span class="pill s-designed">Designed</span>
      <span class="pill s-pending">Pending</span>
    </div>
  </div>
  <div class="legend-group">
    <div class="legend-label">Complexity</div>
    <div class="legend-items">
      <span class="pill c-very-high">Very High</span>
      <span class="pill c-high">High</span>
      <span class="pill c-medium">Medium</span>
      <span class="pill c-low">Low</span>
    </div>
  </div>
</div>

<script>
const DATA = [
  {id:"US1",  name:"Authentication",                         role:"All",              story:"As a user, I want to authenticate in the tool to access my projects.",                                                                                                                                                                              priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Allows users to log in and ensures secure access to projects."},
  {id:"US2",  name:"Manage Workspaces",                      role:"Professor",         story:"As a professor, I want to manage workspaces to group existing projects and invite students.",                                                                                                                                                        priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Enables creation and organization of project groups by workspace, with member management."},
  {id:"US3",  name:"Manage Projects",                        role:"All",              story:"As a user, I want to manage projects and invite managers, developers, and professors so that I can carry out the project.",                                                                                                                          priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Enables creation, editing, and administration of projects, including inviting participants."},
  {id:"US4",  name:"Access Documents",                       role:"All",              story:"As a user, I want to access project documents in a practical and intuitive way through a friendly interface so that I can review their content.",                                                                                                    priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Provides an interface for organized and simplified viewing of project documents."},
  {id:"US5",  name:"Submit Report",                          role:"Manager",           story:"As a student acting as project manager, I want to submit a weekly report of my work to be evaluated.",                                                                                                                                             priority:"Very High", status:"Implemented",             complexity:"High",      desc:"Allows managers (students) to submit weekly progress reports to professors."},
  {id:"US6",  name:"Evaluate Student",                       role:"Professor",         story:"As a professor, I want to evaluate students' weekly activities upon receiving their weekly reports.",                                                                                                                                               priority:"Very High", status:"Implemented",             complexity:"High",      desc:"Tool for professors to assess performance based on submitted reports."},
  {id:"US7",  name:"View History",                           role:"All",              story:"As a user, I want access to a history of the most recently modified project documents to stay informed about the latest updates.",                                                                                                                  priority:"Medium",    status:"In Development",         complexity:"Medium",    desc:"Displays a list of recently modified documents."},
  {id:"US8",  name:"Synchronous Editing",                    role:"Manager",           story:"As a manager, I want to track edits made by others in the same document to avoid overwriting data.",                                                                                                                                               priority:"Medium",    status:"In Development",         complexity:"Very High", desc:"Enables simultaneous editing with real-time visualization of changes."},
  {id:"US9",  name:"Field Selection — ToolBox",              role:"Manager",           story:"As a manager, I want to select only the necessary optional fields from documents to avoid unnecessary clutter in the project.",                                                                                                                    priority:"Low",       status:"Awaiting Refactoring",   complexity:"High",      desc:"Offers flexibility to customize displayed fields per document. Each document has mandatory and optional fields — optional ones can be hidden."},
  {id:"US10", name:"Field Description",                      role:"Manager",           story:"As a manager, I want tooltips on document fields to help me fill in each section correctly.",                                                                                                                                                      priority:"Medium",    status:"In Development",         complexity:"Low",       desc:"Displays contextual hints and instructions to assist in filling out documents."},
  {id:"US11", name:"Project Charter",                        role:"Manager",           story:"As a manager, I want to fill in the Project Charter to formally initiate project activities.",                                                                                                                                                      priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Allows formal project creation with essential initial information."},
  {id:"US12", name:"Business Case",                          role:"Manager",           story:"As a manager, I want to fill in the Business Case document to analyze the project context.",                                                                                                                                                        priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Documents the rationale and expected benefits of the project."},
  {id:"US13", name:"Project Benefits",                       role:"Manager",           story:"As a manager, I want to register and manage the expected project benefits to set expectations and verify whether they were achieved at the end.",                                                                                                   priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Lists the project's expected benefits."},
  {id:"US14", name:"Assumptions",                            role:"Manager",           story:"As a manager, I want to register project assumptions to establish a solid starting point and be prepared to handle risks.",                                                                                                                         priority:"High",      status:"Implemented",             complexity:"Low",       desc:"Records important assumptions for project execution."},
  {id:"US15", name:"Stakeholder Register",                   role:"Manager",           story:"As a manager, I want to register project stakeholders to maintain a record and integrate them appropriately.",                                                                                                                                      priority:"Very High", status:"Refactoring in Progress", complexity:"High",      desc:"Enables registration and monitoring of stakeholders."},
  {id:"US16", name:"Project Management Plan",                role:"Manager",           story:"As a manager, I want to create and maintain the Project Management Plan to plan how I will manage each phase and implement an appropriate approach.",                                                                                                priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Consolidates the guidelines for how the project will be conducted."},
  {id:"US17", name:"Requirements Management Plan",           role:"Manager",           story:"As a manager, I want to plan how requirements will be maintained to ensure a correct approach to elicitation, specification, and validation of project requirements.",                                                                               priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Defines the strategy for handling project requirements."},
  {id:"US18", name:"Requirements Documentation",             role:"Manager",           story:"As a manager, I want to document project requirements to monitor progress made and identify what still needs to be done.",                                                                                                                          priority:"Very High", status:"Implemented",             complexity:"High",      desc:"Allows recording and tracking of functional and non-functional requirements."},
  {id:"US19", name:"Activities",                             role:"Manager",           story:"As a manager, I want to manage project activities to assign tasks, monitor the schedule, and track progress, identifying what has been done and what still needs to be completed.",                                                                 priority:"Very High", status:"Awaiting Refactoring",   complexity:"Very High", desc:"Task and schedule management tool for the project."},
  {id:"US20", name:"Physical Resources",                     role:"Manager",           story:"As a manager, I want to manage the resources needed for the project and assign them to activities, to control spending, ensure supply of needs, and be prepared for demands that arise during execution.",                                          priority:"Very High", status:"Awaiting Refactoring",   complexity:"Medium",    desc:"Controls resources used and their allocation to activities."},
  {id:"US21", name:"Activity Costs",                         role:"Manager",           story:"As a manager, I want to manage activity costs to monitor the spending of each activity group and keep the project within the established budget.",                                                                                                  priority:"Very High", status:"Awaiting Refactoring",   complexity:"High",      desc:"Enables recording and control of costs per activity."},
  {id:"US22", name:"Physical Resource Costs",                role:"Manager",           story:"As a manager, I want to view and manage resources used in activities to track spending and perform effective financial management of the project.",                                                                                                  priority:"High",      status:"Awaiting Refactoring",   complexity:"High",      desc:"Links resource costs with activities for better financial control."},
  {id:"US23", name:"Work Breakdown Structure (WBS)",         role:"Manager",           story:"As a manager, I want the tool to automatically generate the WBS based on a simplified activity register, keeping the WBS always up to date with project changes.",                                                                                  priority:"Very High", status:"Implemented",             complexity:"Very High", desc:"Automatically generates the WBS based on activity information."},
  {id:"US24", name:"Kanban — Manager",                       role:"Manager",           story:"As a manager, I want a Kanban board of activities to facilitate visualization and tracking of the workflow, providing better organization and management of project activities.",                                                                    priority:"High",      status:"Implemented",             complexity:"High",      desc:"Kanban-format task visualization for managers."},
  {id:"US25", name:"Kanban — Developer",                     role:"Developer",         story:"As a developer, I want to access the Kanban board to view tasks assigned to me and update their statuses, in order to demonstrate work progress and ensure better communication and transparency.",                                                 priority:"High",      status:"Implemented",             complexity:"High",      desc:"Allows developers to track and update their task progress more easily."},
  {id:"US26", name:"Gantt Chart",                            role:"Manager",           story:"As a manager, I want the tool to generate a Gantt chart to compare planning with actual project progress, identifying deviations and facilitating corrective action.",                                                                              priority:"High",      status:"Implemented",             complexity:"Very High", desc:"Generates a Gantt chart for planned vs. actual schedule visualization."},
  {id:"US27", name:"Scope Statement",                        role:"Manager",           story:"As a manager, I want to draft the Project Scope Statement to clearly define what will be delivered, ensuring alignment between the team and stakeholders.",                                                                                         priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Formalizes the project scope, delimiting deliverables and exclusions."},
  {id:"US28", name:"Cost Management Plan",                   role:"Manager",           story:"As a manager, I want to create a cost management plan to estimate, budget, and control project costs, ensuring it is completed within the approved budget.",                                                                                        priority:"High",      status:"Awaiting Refactoring",   complexity:"Medium",    desc:"Defines how costs will be estimated, controlled, and monitored."},
  {id:"US29", name:"Quality Management Plan",                role:"Manager",           story:"As a manager, I want to draft the quality management plan to define applicable quality standards and how they will be achieved, ensuring satisfactory results.",                                                                                     priority:"High",      status:"Implemented",             complexity:"Low",       desc:"Determines quality control criteria and methods."},
  {id:"US30", name:"Resource Management Plan",               role:"Manager",           story:"As a manager, I want to define a resource management plan to identify, acquire, and manage the physical and human resources needed for efficient project execution.",                                                                                priority:"High",      status:"Implemented",             complexity:"Low",       desc:"Plans how project resources will be allocated and managed."},
  {id:"US31", name:"Communications",                         role:"Manager",           story:"As a manager, I want to plan and manage project communications to ensure the right information reaches the right stakeholders at the right time.",                                                                                                   priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Establishes guidelines and tools for effective communication among project members."},
  {id:"US32", name:"Risk Management Plan",                   role:"Manager",           story:"As a manager, I want to draft the risk management plan to identify, assess, and plan responses to project risks, minimizing negative impacts and maximizing positive ones.",                                                                        priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Defines how risks will be handled throughout the project."},
  {id:"US33", name:"Risk Register",                          role:"Manager",           story:"As a manager, I want to record identified risks throughout the project to continuously monitor them and take preventive or corrective actions.",                                                                                                     priority:"Very High", status:"Implemented",             complexity:"High",      desc:"Lists identified risks with the ability to update and track them."},
  {id:"US34", name:"Risk Responses",                         role:"Manager",           story:"As a manager, I want to define and record appropriate responses for each identified risk, in order to minimize threats or capitalize on opportunities in the project.",                                                                              priority:"Very High", status:"Implemented",             complexity:"High",      desc:"Allows recording and associating response plans with each risk."},
  {id:"US35", name:"Risk Verification",                      role:"Manager",           story:"As a manager, I want to assess how well prepared I am to handle my project's risks, so I can discover new risks and make better decisions.",                                                                                                        priority:"High",      status:"Implemented",             complexity:"High",      desc:"Tool to evaluate how prepared the project is to handle its risks."},
  {id:"US36", name:"Procurement Management Plan",            role:"Manager",           story:"As a manager, I want to develop a procurement management plan to define how external products and services will be acquired, ensuring quality, deadlines, and adequate costs.",                                                                      priority:"Medium",    status:"Implemented",             complexity:"Low",       desc:"Defines what will be procured, for what purpose, and how it will be managed."},
  {id:"US37", name:"Procurement Assumptions",                role:"Manager",           story:"As a manager, I want to document assumptions related to project procurement to justify purchasing decisions and consider relevant external factors.",                                                                                                 priority:"Medium",    status:"Implemented",             complexity:"Low",       desc:"Allows documenting specific assumptions for the procurement process."},
  {id:"US38", name:"Procurement Specifications",             role:"Manager",           story:"As a manager, I want to detail the technical and functional specifications of items to be procured to ensure suppliers understand exactly what must be delivered.",                                                                                  priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Technically specifies items to be procured."},
  {id:"US39", name:"Stakeholder Engagement",                 role:"Manager",           story:"As a manager, I want to plan and monitor stakeholder engagement throughout the project to ensure their active participation and align expectations.",                                                                                                priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Tracks stakeholder involvement levels and their interactions with the project."},
  {id:"US40", name:"Issue Log",                              role:"Manager",           story:"As a manager, I want to record and track issues that arise during the project to ensure they are resolved properly and do not compromise objectives.",                                                                                               priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Allows creation and tracking of an issue and decision log."},
  {id:"US41", name:"Work Performance Report",                role:"Manager",           story:"As a manager, I want to generate work performance reports to compare planned progress with actual results, identify deviations, and support decision-making.",                                                                                      priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Report comparing the plan against actual progress over a period."},
  {id:"US42", name:"Project Report",                         role:"Manager",           story:"As a manager, I want to compile a consolidated project report to present the evolution, performance, and results achieved to stakeholders.",                                                                                                        priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Compiles key project information into a single executive report."},
  {id:"US43", name:"Quality Verification",                   role:"Manager",           story:"As a manager, I want to perform quality checks on project deliverables to ensure they comply with defined standards.",                                                                                                                              priority:"Very High", status:"Implemented",             complexity:"Medium",    desc:"Tool for continuous evaluation of process and deliverable compliance."},
  {id:"US44", name:"Quality Report",                         role:"Manager",           story:"As a manager, I want to generate quality reports based on verifications performed, to document conformances, non-conformances, and corrective actions taken.",                                                                                     priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Allows storing evidence and observations related to quality."},
  {id:"US45", name:"Team Appointment Charter",               role:"Manager",           story:"As a manager, I want to formalize the project team composition through an appointment charter, to clearly define roles, responsibilities, and commitments.",                                                                                        priority:"Medium",    status:"Implemented",             complexity:"Low",       desc:"Creates a document formalizing team members, their roles, and team culture."},
  {id:"US46", name:"Change Log",                             role:"Manager",           story:"As a manager, I want to record all requested and approved project changes to maintain traceability and control of alterations.",                                                                                                                    priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Records all changes made to the project."},
  {id:"US47", name:"Project Closure Term",                   role:"Manager",           story:"As a manager, I want to issue a project closure term to formally conclude the project, documenting results achieved and officially closing all activities.",                                                                                        priority:"High",      status:"Implemented",             complexity:"Medium",    desc:"Allows formal project closure recording, with lessons learned and validated deliverables."},
  {id:"US48", name:"Stakeholder Remuneration",               role:"Manager",           story:"As a manager, I want to record and track stakeholder remuneration, when applicable, to ensure all financial obligations are documented and fulfilled.",                                                                                             priority:"Medium",    status:"Designed",                complexity:"Medium",    desc:"Controls remuneration distribution related to stakeholder participation (especially team members and managers) in project activities."},
  {id:"US49", name:"Stakeholder Groups",                     role:"Manager",           story:"As a manager, I want to categorize stakeholders into groups with common characteristics or interests, to facilitate engagement and communication with each group.",                                                                                 priority:"Medium",    status:"In Development",         complexity:"Medium",    desc:"Allows categorizing stakeholders to facilitate communication and engagement strategies."},
  {id:"US50", name:"Team Evaluation",                        role:"Manager/Developer", story:"As a Manager/Developer, I want to evaluate the performance of other project team members and also be evaluated, so that we can all improve our conduct and performance.",                                                                          priority:"Medium",    status:"Implemented",             complexity:"High",      desc:""},
  {id:"US51", name:"Human Resource Breakdown Structure",     role:"Manager",           story:"As a manager, I want to view a breakdown structure of human resources involved in the project to understand team distribution and allocation throughout the project.",                                                                              priority:"Medium",    status:"In Development",         complexity:"High",      desc:"Generates a hierarchical structure of roles and human resources responsible in the project."},
  {id:"US52", name:"Physical Resource Breakdown Structure",  role:"Manager",           story:"As a manager, I want to view a breakdown structure of physical project resources to facilitate asset control and proper allocation of materials and equipment.",                                                                                    priority:"Low",       status:"Pending",                 complexity:"High",      desc:"Creates a structured representation of physical resources used in the project."},
  {id:"US53", name:"Cost Dashboard",                         role:"Manager",           story:"As a manager, I want to access a visual cost dashboard to monitor project spending in real time, identify deviations, and support financial decision-making.",                                                                                     priority:"High",      status:"Designed",                complexity:"High",      desc:"Provides graphical and analytical visualizations of accumulated and forecasted costs."},
  {id:"US54", name:"Project Schedule Network Diagram",       role:"Manager",           story:"As a manager, I want to view the project schedule network diagram to understand the logical sequence of activities and identify critical paths.",                                                                                                  priority:"Low",       status:"Designed",                complexity:"Very High", desc:"Generates a graph showing activity interdependencies, facilitating critical path analysis."},
  {id:"US55", name:"Delivery Acceptance Term",               role:"Manager",           story:"As a manager, I want to issue a delivery acceptance term to formally record stakeholder approval of project deliverables, ensuring activity closure.",                                                                                             priority:"Medium",    status:"Designed",                complexity:"Medium",    desc:"Officially documents acceptance of a specific deliverable."},
  {id:"US56", name:"User Guide",                             role:"All",              story:"As a user, I want to access a tool user guide to understand how to use its features, facilitating learning and navigation.",                                                                                                                        priority:"Low",       status:"Pending",                 complexity:"Medium",    desc:"Provides a tool usage manual with step-by-step instructions."},
  {id:"US57", name:"Change History — Manager",               role:"Manager",           story:"As a manager, I want to view the project change history to track changes and maintain control over the evolution of documents and activities, being able to set a baseline version and compare it with the current one.",                          priority:"Medium",    status:"Pending",                 complexity:"Very High", desc:"Enables versioning of main project documents."},
  {id:"US58", name:"Change History — Professor",             role:"Professor",         story:"As a professor, I want to view the change history of projects I supervise to track the evolution of deliverables and assess team progress.",                                                                                                      priority:"Medium",    status:"Pending",                 complexity:"Medium",    desc:"Allows professors to track document versions and changes made."},
  {id:"US59", name:"Feedback Center — Manager",              role:"Manager",           story:"As a manager, I want to see which project documents have recently received feedback, so I can better understand what needs improvement.",                                                                                                          priority:"High",      status:"Pending",                 complexity:"Medium",    desc:"Helps students visualize professor feedback within the tool."},
  {id:"US60", name:"Feedback Center — Professor",            role:"Professor",         story:"As a professor, I want to see which documents still need feedback in ongoing projects, so I can better guide the students managing those projects.",                                                                                               priority:"High",      status:"Pending",                 complexity:"Medium",    desc:"Helps professors know what they have not yet reviewed in students' work."},
  {id:"US61", name:"Document Permission Editing",            role:"Creator",           story:"As the project creator, I want to define custom permissions so I can better control access to documents.",                                                                                                                                         priority:"Medium",    status:"Pending",                 complexity:"High",      desc:""},
  {id:"US62", name:"Landing Page",                           role:"User",              story:"As a user, I want to view a page presenting the tool and its pricing policy, so that before using it I can learn about its features and what makes it better than competitors.",                                                                   priority:"Medium",    status:"Pending",                 complexity:"Low",       desc:""},
  {id:"US63", name:"Plan Acquisition",                       role:"User",              story:"As a user, I want to purchase the tool's paid plans to enjoy their benefits.",                                                                                                                                                                     priority:"Very High", status:"Pending",                 complexity:"Medium",    desc:""},
  {id:"US64", name:"Free Trial",                             role:"User",              story:"As a user, I would like to use a free version of the tool to understand its benefits, being able to create at least X project(s) and invite up to X collaborators.",                                                                               priority:"Very High", status:"Pending",                 complexity:"Medium",    desc:""},
  {id:"US65", name:"Project General Dashboard",              role:"Manager",           story:"As a manager, I would like to view project information on a dashboard showing the performance of all project areas, displaying indices and making suggestions.",                                                                                    priority:"High",      status:"Pending",                 complexity:"High",      desc:""},
  {id:"US66", name:"Export Information",                     role:"Manager",           story:"As a manager, I would like to export document and report data to CSV, XLSX, DOCX, and PDF formats to share information with stakeholders and integrate with other tools.",                                                                         priority:"High",      status:"Pending",                 complexity:"High",      desc:""},
  {id:"US67", name:"Import Activity Data",                   role:"Manager",           story:"As a manager, I would like to import activity data (schedule, costs, resources) from an XLSX or CSV spreadsheet into the tool.",                                                                                                                   priority:"Low",       status:"Pending",                 complexity:"High",      desc:""},
  {id:"US68", name:"GitHub Integration",                     role:"Developer",         story:"As a developer, I would like to link GitHub commits to activities tracked in SilverBullet.",                                                                                                                                                       priority:"High",      status:"Pending",                 complexity:"High",      desc:""},
  {id:"US69", name:"Stakeholder Costs",                      role:"Manager",           story:"As a manager, I would like to define and manage the cost a stakeholder will generate through their work.",                                                                                                                                         priority:"High",      status:"In Development",         complexity:"Medium",    desc:""}
];

function priorityPill(v) {
  const m = {"Very High":"p-very-high","High":"p-high","Medium":"p-medium","Low":"p-low"};
  return `<span class="pill ${m[v]||''}">${v}</span>`;
}
function statusPill(v) {
  const m = {"Implemented":"s-implemented","In Development":"s-in-dev",
    "Refactoring in Progress":"s-refactoring","Awaiting Refactoring":"s-waiting",
    "Designed":"s-designed","Pending":"s-pending"};
  return `<span class="pill ${m[v]||''}">${v}</span>`;
}
function complexityPill(v) {
  const m = {"Very High":"c-very-high","High":"c-high","Medium":"c-medium","Low":"c-low"};
  return `<span class="pill ${m[v]||''}">${v}</span>`;
}

const tbody = document.getElementById('tableBody');
const countEl = document.getElementById('countVisible');

function buildRows(data) {
  tbody.innerHTML = data.map(r => `
    <tr data-id="${r.id}" data-role="${r.role}" data-priority="${r.priority}"
        data-status="${r.status}" data-complexity="${r.complexity}"
        data-search="${[r.id,r.name,r.story,r.desc].join(' ').toLowerCase()}">
      <td class="col-id">${r.id}</td>
      <td class="col-name">${r.name}</td>
      <td><span class="pill role-pill">${r.role}</span></td>
      <td class="col-story">${r.story}</td>
      <td>${priorityPill(r.priority)}</td>
      <td>${statusPill(r.status)}</td>
      <td>${complexityPill(r.complexity)}</td>
      <td class="col-desc">${r.desc}</td>
    </tr>`).join('') || `<tr class="empty-row"><td colspan="8">No stories match your filters.</td></tr>`;
}
buildRows(DATA);

function applyFilters() {
  const q    = document.getElementById('searchInput').value.toLowerCase().trim();
  const role = document.getElementById('filterRole').value;
  const pri  = document.getElementById('filterPriority').value;
  const stat = document.getElementById('filterStatus').value;
  const comp = document.getElementById('filterComplexity').value;
  let visible = 0;
  document.querySelectorAll('#tableBody tr[data-id]').forEach(tr => {
    const ok = (!q||tr.dataset.search.includes(q)) && (!role||tr.dataset.role===role) &&
               (!pri||tr.dataset.priority===pri)   && (!stat||tr.dataset.status===stat) &&
               (!comp||tr.dataset.complexity===comp);
    tr.classList.toggle('hidden', !ok);
    if (ok) visible++;
  });
  const emptyRow = tbody.querySelector('.empty-row');
  if (!visible && !emptyRow) {
    const tr = document.createElement('tr'); tr.className='empty-row';
    tr.innerHTML='<td colspan="8">No stories match your filters.</td>'; tbody.appendChild(tr);
  } else if (visible && emptyRow) emptyRow.remove();
  countEl.textContent = visible;
}
['searchInput','filterRole','filterPriority','filterStatus','filterComplexity']
  .forEach(id => document.getElementById(id).addEventListener('input', applyFilters));

let sortState = {col:null, asc:true};
const priOrder  = {"Very High":0,"High":1,"Medium":2,"Low":3};
const statOrder = {"Implemented":0,"In Development":1,"Refactoring in Progress":2,"Awaiting Refactoring":3,"Designed":4,"Pending":5};
const cmpOrder  = {"Very High":0,"High":1,"Medium":2,"Low":3};

document.querySelectorAll('thead th[data-col]').forEach(th => {
  th.addEventListener('click', () => {
    const col = th.dataset.col;
    if (col === 'story' || col === 'desc') return;
    sortState.asc = sortState.col === col ? !sortState.asc : true;
    sortState.col = col;
    document.querySelectorAll('thead th').forEach(h => { h.classList.remove('sorted'); if(h.querySelector('.sort-icon')) h.querySelector('.sort-icon').textContent='↕'; });
    th.classList.add('sorted');
    th.querySelector('.sort-icon').textContent = sortState.asc ? '↑' : '↓';

    const sorted = [...DATA].sort((a,b) => {
      let va = a[col], vb = b[col];
      if (col==='priority'||col==='complexity') { const o=col==='priority'?priOrder:cmpOrder; va=o[va]??99; vb=o[vb]??99; }
      else if (col==='status') { va=statOrder[va]??99; vb=statOrder[vb]??99; }
      else if (col==='id') { va=parseInt(va.replace('US',''))||0; vb=parseInt(vb.replace('US',''))||0; }
      else { va=va.toLowerCase(); vb=vb.toLowerCase(); }
      return sortState.asc ? (va>vb?1:va<vb?-1:0) : (va<vb?1:va>vb?-1:0);
    });
    buildRows(sorted); applyFilters();
  });
});
</script>
</body>
</html>