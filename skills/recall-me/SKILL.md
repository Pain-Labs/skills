---
name: recall-me
description: Reconstruct the minimum context needed to resume an interrupted AI session and re-enter flow quickly.
disable-model-invocation: false
---

Reconstruct enough self-contained context for the user to resume work immediately, assuming earlier conversation context may be unavailable.

Prioritize the decision path over a generic summary. Recover what the user was trying to do, what changed, which options were considered, what was rejected and why, where the work stands now, and the first useful next action.

Treat the recall output as the only reliable common ground available to the returning user. Do not rely on definitions, labels, shorthand, decisions, references, or context that exist only in earlier conversation history. When such a reference matters for resuming the work, restate enough of its meaning in the recall itself.

Avoid dangling references such as option labels, prior shorthand, or phrases like "the original approach" unless their meaning is recoverable from this output alone.

Keep the output compact: omit history, not decoding information. Use this structure:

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

Before finishing, check that every reference needed to understand the current state or next action is interpretable from the recall itself.

Do not turn this into a handoff prompt for another agent. Write for the human returning to the session.
