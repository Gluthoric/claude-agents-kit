# claude-agents-kit

Seven opinionated [subagent](https://docs.claude.com/en/docs/claude-code/sub-agents) definitions I use daily with [Claude Code](https://docs.claude.com/en/docs/claude-code/overview). Drop them into `~/.claude/agents/` (global) or `.claude/agents/` (per-project) and they show up in the `Agent` tool picker.

## The agents

| Agent | Job |
|-------|-----|
| **code-reviewer** | Reviews code for correctness, error handling, types, naming, duplication, dead code, performance, tests. Returns a Must-fix / Should-fix / Nits punch list. |
| **db-analyst** | Database analysis, query optimization, schema review. For investigating data issues, writing complex queries, optimizing slow queries, reviewing schema changes. |
| **debugger** | Investigates bugs, errors, and unexpected behavior. Traces root causes through logs, code, and data — not just the symptom. |
| **security-reviewer** | Deep security audit. Use when reviewing PRs, new endpoints, auth flows, or after writing code that handles user input, secrets, or network requests. |
| **tech-lead** | Architectural review and design guidance. Use when planning new features, evaluating trade-offs, or deciding how to structure a change before writing code. |
| **ux-reviewer** | Reviews frontend UI for usability, accessibility, and visual consistency. Use when evaluating page layouts, component changes, or user flows. |
| **team-builder** | Orchestrator agent — analyzes project state, plans a minimum set of teammates, spawns them with clear file ownership, monitors progress. |

## Install

Global (available in every project):

```bash
mkdir -p ~/.claude/agents
git clone https://github.com/Gluthoric/claude-agents-kit /tmp/cak
cp /tmp/cak/agents/*.md ~/.claude/agents/
```

Per-project (committed alongside the project):

```bash
mkdir -p .claude/agents
cp /tmp/cak/agents/*.md .claude/agents/
```

Restart Claude Code. The agents appear in the `Agent` tool's `subagent_type` picker.

## Design choices

- **Tight tool allowlists.** Each agent declares only the tools it needs. The reviewers are read-only — they can't accidentally edit code while investigating. The orchestrator (`team-builder`) has the broader toolset because that's its job.
- **Model selection per role.** Reviewers and reasoning-heavy roles (`team-builder`, `tech-lead`) default to higher-tier models. Lighter agents default to `sonnet`.
- **No fluff in the system prompt.** Each agent leads with what it does and how it works. No "you are a helpful assistant" preamble.
- **Returns punch lists, not essays.** Most reviewer agents end with a structured format (Must fix / Should fix / Nits) so the parent agent can act on the result without re-reading the whole review.

## License

MIT — fork, edit, mix into your own kit.
