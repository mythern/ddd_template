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
