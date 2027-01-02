# User interface

Date: 2027-01-02 · Status: draft, brainstorming update

These pages describe what each screen is for. The [mockup](mockup/index.html) shows them with sample data: open the file in a browser, no server needed. It is throwaway and does not commit the project to a framework or a visual style.

For the brainstorming behind project phases, statuses, onboarding, and per-phase boards, see [docs/brainstorming/project-lifecycle.md](../brainstorming/project-lifecycle.md).

## Screens

| Screen | Description | Scope |
|---|---|---|
| Home | [home.md](home.md) | All projects |
| Reviews, Projects, Choose tasks to start | [global-pages.md](global-pages.md) | All projects |
| Overview, Specification, Realisation, Runs, Costs, Settings | [project-pages.md](project-pages.md) | Selected project |
| Task details | [task-details.md](task-details.md) | One task |

The mockup also shows Agents & Models, General Config and User Management. They are illustrations only and are not described yet.

## Navigation

The menu has two parts:

1. **Always visible:** the project selector, then Home, Reviews (with the number waiting) and Projects.
2. **Visible when a project is selected:** the project name, then Overview, Specification, Realisation, Runs & Logs, Costs & Budget and Settings.

Rules:

- Selecting a project, from the selector or from a project card, opens its Overview and adds its entries to the menu.
- The project stays selected when the user goes to Home, Reviews or Projects. Those pages always cover all projects.
- Choosing "All projects" removes the project entries and returns to Home.

## Rules for every screen

- What needs a human decision comes first.
- A status is never shown by colour alone: it has an icon and a label.
- Every number on a dashboard is about all projects or about the selected one, never a mix.
- Screens adapt to narrow windows and follow the system's light or dark theme.

## Assumptions to confirm

The mockup needed answers that are not decided yet:

| Topic | Assumption in the mockup |
|---|---|
| Project phases | `Specification` and `Realisation`; both boards stay accessible for iterative changes |
| Project statuses | `Running`, `Stand by`, `Blocked`, `Completed`, `Archived`. `Blocked` is computed and shows its reasons ([rules](../brainstorming/project-lifecycle.md#43-when-is-a-project-blocked)) |
| Specification board | `Brainstorming` (optional) → `Requirements` → `Design` → `Tasks` → `Approved` (handoff to Realisation) |
| Realisation board | `Proposed`, `To do`, `In progress`, `Review`, `Done` |
| Specification card | `Drafting`, `Needs approval` or `Changes requested`; cannot be approved while a question is open |
| Errors and questions | Flags on a task in progress. They block the project only when nothing else can move |
| Requested changes | The task goes back to In progress |
| Budget | One monthly budget per project; alert from 80%; agents stop at 100% |
| Agents | One agent per category |

## Out of scope for now

Importing an existing project (from specs or source code — planned for the final version), editing spec Markdown inline, viewing a diff, accounts and roles backend, notifications.
