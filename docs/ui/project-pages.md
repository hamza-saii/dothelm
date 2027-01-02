# Project pages

These entries appear in the menu when a project is selected.

## Overview

**Purpose:** the state of one project.

Shows the project's current **phase** (`Specification` or `Realisation`), **status** (`Running`, `Stand by`, `Blocked` with reason, `Completed`, or `Archived`), quick buttons to switch between the two phase boards or change the status (Stand by, Resume, Reopen, Restore), plus the same blocks as [Home](home.md) limited to this project.

## Specification board

**Purpose:** guide each feature or capability from idea to approved task breakdown.

A Kanban-like board with five columns: **Brainstorming** (optional), **Requirements**, **Design**, **Tasks**, and **Approved**. Each card represents one spec unit and shows its state (`Drafting`, `Needs approval`, `Changes requested`, `Approved`) and its open questions. Step names are neutral: file names depend on the spec tool.

| Card state | Actions |
|---|---|
| Needs approval, with open questions | Save answers, Request changes, Back to the previous step |
| Needs approval | Approve, Request changes, Back to the previous step |
| Drafting, Changes requested | None: the AI is working. The mockup has a button to simulate the finished draft |
| Any state in Brainstorming | Skip brainstorming |

Approving a card in **Tasks** moves it to **Approved** and emits its generated tasks into the Realisation board's **Proposed** column. A **Coverage** table toggle keeps the requirement-to-task traceability view accessible.

## Realisation board (Tasks)

**Purpose:** see and steer approved execution work.

A Kanban-like board with one column per task state: Proposed, To do, In progress, Review, Done. A card shows the title, category, cost, and an error or question if there is one. Selecting a card opens the [task details](task-details.md), where the state is changed.

## Settings

**Purpose:** see and configure the limits and lifecycle state of a project.

- Project phase (`Specification` / `Realisation`) and status (`Running`, `Stand by`, `Completed`, `Archived`). `Blocked` is computed, so it cannot be chosen. Completing is refused while a task is in progress or in review
- Spec workflow / adapter (`OpenSpec`, `GitHub Spec Kit`, `Kiro Markdown`, `Markdown`)
- Monthly budget and amount used
- Agent used for each category

## Open questions

- Should cards move by drag and drop as well as from the details dialog?
- Should the Specification board allow inline Markdown editing or link directly to the files in Git?
