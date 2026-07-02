# CLAUDE.md

Guidance for Claude Code (claude.ai/code) working in this repository. Shared, tool-agnostic guidance (Stack, Project Structure, Verification, Key Domain Rules, Reference) lives in AGENTS.md and is imported below.

@AGENTS.md

## Sub-Agents
zsh:1: command not found: wq
Custom agents live in `.claude/agents/`. Use them via the Agent tool with the matching `subagent_type`.

| Agent | Model | Purpose |
|-------|-------|---------|
| `backend-project-manager` | inherit | Orchestrates multi-step tasks by delegating to `symfony-ddd-developer` and `php-test-writer`. Never writes code itself. Use for tasks spanning implementation + tests or multiple bounded contexts. |
| `symfony-ddd-developer` | sonnet | Implements DDD components: entities, value objects, events, repositories, handlers, sagas, infrastructure adapters, API Platform processors/providers. |
| `php-test-writer` | haiku | Writes unit and integration tests. Use for TDD (tests before implementation) or adding coverage to existing code. |
| `ddd-mentor` | haiku | Read-only teacher agent. Explains DDD/CQRS/Event Sourcing patterns using concrete examples from `src/`. Use for "how does X work" and "show me an example of Y" questions. |

## Task Management

- Plans and task specs: `docs/plans/` and `docs/tasks/`
- Use `/lt` to list tasks, `/ct` to create, `/dt` to complete, `/cl` to clear completed

> TODO: `/lt` `/ct` `/dt` `/cl` are **not** defined in this project's `.claude/commands/` (that directory does not exist). They resolve to Anton's **global** user commands at `~/.claude/commands/{lt,ct,dt,cl}.md`, so they work locally but are not portable to other contributors. Either vendor them into `.claude/commands/` or note the global dependency here.
