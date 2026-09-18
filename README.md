# Pain Labs Skills

A small collection of focused agent skills.

## Claude Code

Add this repository as a plugin marketplace:

```bash
claude plugin marketplace add Pain-Labs/skills
```

Install the plugin:

```bash
claude plugin install pain-labs-skills@pain-labs-skills
```

The bundled skills are then available under the `pain-labs-skills` namespace.

## Skills

### Recall Me

Reconstruct the minimum context a person needs to re-enter flow after an interrupted AI session.

Core output:

- Goal
- State
- Decision Path
- Blockers
- Next

The emphasis is not on producing a full session summary. The emphasis is on recovering the reasoning path that led to the current state, so the user can resume work without repeating old investigation or reopening rejected directions.

See `skills/recall-me/`.
