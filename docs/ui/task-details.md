# Task details

**Purpose:** give enough context to make one decision, then make it. Opens as a dialog over the current page.

## Content

Project, task number, title, state, requirement, category, agent and cost. In review, also the result of the automated checks and the size of the change.

## Actions by state

| State | Actions | Result |
|---|---|---|
| Proposed | Move to To do | To do |
| To do | Move back to Proposed | Proposed |
| In progress | None | |
| In progress, with an error | Retry | In progress, error cleared |
| In progress, with a question | Send answer | In progress, question cleared |
| Review | Approve | Done |
| Review | Request changes | In progress |
| Done | None | |

Only a human performs these actions in the mockup. Moving a task from To do to In progress, and from In progress to Review, is done by the system and is not simulated.

## Open questions

- Should "Request changes" require a comment for the agent?
- Can the user stop a task in progress?
- Where does the user read the diff or the deliverable: here, or in an external tool?
