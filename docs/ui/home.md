# Home

**Purpose:** tell the user, across all projects, what needs them now and how the work is going.

## Content, in order

| Block | Shows |
|---|---|
| Headline | Number of specs and tasks waiting for review, and the oldest one |
| Shortcuts | Review the oldest, Choose tasks to start, Open a project |
| Key figures | Tokens over the last 7 days; money spent this month against the total budget; tasks in progress; errors |
| Errors and alerts | Failed tasks, agents waiting for an answer, budgets at 80% or more |
| Waiting for your review | Specs that need approval and tasks in review, longest wait first |
| Tokens per day | Last 7 days, also available as a table |
| Open tasks by category | Number of tasks that are not done, for each category |
| Projects | One line per project, archived ones excluded: phase, status, work waiting, spending against budget |

## Actions

- A task button opens the [task details](task-details.md); a spec button opens its [specification card](project-pages.md#specification-board).
- A budget alert opens the settings of that project.
- A project card selects the project and opens its [Overview](project-pages.md#overview).

## Empty states

- Nothing to review: the headline says "You are all caught up" and the first shortcut disappears.
- No errors or alerts: the block says so instead of disappearing.

## Open questions

- Which shortcuts matter most, and should the user be able to choose them?
- Should tokens and money both be shown? Local models use tokens but have no API cost.
