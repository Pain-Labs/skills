---
name: recall-me
description: Reconstruct the minimum context needed to resume an interrupted AI session and re-enter flow quickly.
disable-model-invocation: true
---

Reconstruct enough context for the user to resume work immediately.

Prioritize the decision path over a generic summary. Recover what the user was trying to do, what changed, which options were considered, what was rejected and why, where the work stands now, and the first useful next action.

Keep the output compact and use this structure:

## Goal
What the user was trying to accomplish.

## State
The current working state in one compact snapshot.

## Decision Path
The important reasoning path: options considered, experiments or approaches tried, what was rejected, why it was rejected, and why the current direction was chosen.

## Todo
Show the task progression, including both completed and incomplete work. Use checkboxes when appropriate so the user can immediately see what is done and what remains.

## Blockers
Only unresolved issues that still matter.

## Next
The single best next action to re-enter flow.

Do not turn this into a handoff prompt for another agent. Write for the human returning to the session.
