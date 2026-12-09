# Pain Labs Skills

A small collection of focused agent skills.

## Install individual skills

With the Skills CLI (requires Node.js):

```bash
npx skills add Pain-Labs/skills --skill recall-me
```

For VS Code / GitHub Copilot, you can also copy the `skills/recall-me/` directory into your personal `~/.copilot/skills/recall-me/` directory, or into `.github/skills/recall-me/` in a workspace. Invoke the skill with `/recall-me` in a supported chat or Agents Window harness. See [VS Code Agent Skills](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) for supported locations and invocation behavior.

Recall Me is a prompt-only skill; it does not require an extension, MCP server, or executable script.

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
- Todo
- Blockers
- Next

The emphasis is not on producing a full session summary. The emphasis is on recovering the reasoning path that led to the current state, so the user can resume work without repeating old investigation or reopening rejected directions.

See `skills/recall-me/`.

## Related skill: Edo Tensei

[Edo Tensei](https://github.com/Pain-Labs/Edo-Tensei) recovers local AI session context for handoff to another agent. Its canonical skill is maintained in that repository:

```bash
npx skills add Pain-Labs/Edo-Tensei --skill edo-tensei
```

Unlike Recall Me, Edo Tensei may read local session histories. Use it only with authorized session files and an approved agent runtime. Do not commit session exports or confidential data to public repositories.
