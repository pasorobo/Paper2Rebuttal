# Paper2Rebuttal Skills

AI coding assistant skill definitions for Claude Code and Codex CLI.

## Available Skills

| Skill | Description | Claude Code Command |
|-------|-------------|-------------------|
| [overview](overview.md) | Project architecture and codebase overview | `/project:overview` |
| [add-agent](add-agent.md) | Add a new agent to the pipeline | `/project:add-agent` |
| [modify-prompt](modify-prompt.md) | Modify an agent's system prompt | `/project:modify-prompt` |
| [add-provider](add-provider.md) | Add a new LLM provider | `/project:add-provider` |
| [debug](debug.md) | Diagnose and fix issues | `/project:debug` |
| [setup](setup.md) | Set up development environment | `/project:setup` |
| [test-agent](test-agent.md) | Test an agent in isolation | `/project:test-agent` |
| [refactor-agent](refactor-agent.md) | Refactor an existing agent | `/project:refactor-agent` |

## Usage

### Claude Code

Skills are available as project commands via `.claude/commands/`:

```
/project:overview
/project:add-agent <description of the new agent>
/project:modify-prompt <which agent and what changes>
/project:debug <error description>
```

### Codex CLI

The `AGENTS.md` file in the project root provides project context. Skill files in this directory can be referenced for task-specific guidance.
