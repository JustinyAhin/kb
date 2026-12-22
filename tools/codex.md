# Codex subagents and model routing

Choose a role for each task. Keep model IDs in the agent configuration.
Use the model picker to check which IDs are available for your account.

## Recommended layout

Keep the main thread responsible for requirements, decisions and the final result.
Give each agent a specific task and an expected result.

| Agent | Task | Reasoning |
| --- | --- | --- |
| `<project>_architect` | Plan migrations and resolve design tradeoffs | High |
| `scout` | Find files, symbols and direct references | Low or medium |
| `explorer` | Trace execution paths across files | Medium |
| `implementer` | Make a bounded change and run checks | Medium |
| `<project>_reviewer` | Check correctness, security and regression risks | High |

Use a fast model for simple searches. Move to an explorer when a search
requires tracing behavior. Reserve more reasoning time for difficult decisions.

## Example custom agents

These examples were checked on 2026-12-03 with Codex CLI 0.173.0.
Replace the example model IDs with available IDs before use.

Project-scoped agents belong in `.codex/agents/` and can be committed to Git.

`.codex/agents/<project>_architect.toml`:

```toml
name = "<project>_architect"
description = "Architecture and planning specialist for ambiguous, high-impact work."
model = "gpt-5.6-sol"
model_reasoning_effort = "high"
sandbox_mode = "read-only"
developer_instructions = """
Focus on system boundaries, data flow, interfaces, tradeoffs, risks, and a
concrete implementation plan. Do not modify application code.
"""
```

`.codex/agents/explorer.toml`:

```toml
name = "explorer"
description = "Fast, read-only codebase explorer."
model = "gpt-5.6-terra"
model_reasoning_effort = "medium"
sandbox_mode = "read-only"
developer_instructions = """
Trace the relevant execution paths, identify files and symbols, and return
concise evidence for the parent agent. Do not modify files.
"""
```

`.codex/agents/scout.toml`:

```toml
name = "scout"
description = "Cheap first-pass agent for locating files, symbols, and obvious usages."
model = "gpt-5.6-luna"
model_reasoning_effort = "low"
sandbox_mode = "read-only"
developer_instructions = """
Perform focused searches and return file paths, symbols, and concise findings.
Do not infer architecture or modify files. Escalate complex code-flow questions
to the explorer agent.
"""
```

`.codex/agents/implementer.toml`:

```toml
name = "implementer"
description = "Implementation agent for bounded changes after the work is understood."
model = "gpt-5.6-terra"
model_reasoning_effort = "medium"
sandbox_mode = "workspace-write"
developer_instructions = """
Make the smallest defensible change, follow repository conventions, run the
most relevant checks, and report the files changed and validation performed.
"""
```

## Delegation rules

Put project routing rules in `AGENTS.md` or a project skill.
Use the [role table](#recommended-layout) to decide when to delegate.
Ask for short findings with file paths and evidence.

Codex can delegate when asked directly or when applicable `AGENTS.md` or skill
instructions request it. If a subagent's `model` and
`model_reasoning_effort` are omitted, Codex may choose a setup balancing
intelligence, speed, and price for that task.

This is context-based delegation, not a silent model change inside the current
main thread. The main thread keeps its selected model; the delegated agent uses
its own configuration.

## Sharing instructions with Claude Code

If `AGENTS.md` is a symlink to `CLAUDE.md`, keep that file limited to rules
that both tools should follow. Put Codex-specific model and delegation behavior
in Codex-native files instead:

```text
AGENTS.md -> CLAUDE.md       # shared project conventions
.codex/agents/*.toml         # project-specific agent models and roles
.codex/skills/               # Codex-specific workflows
~/.codex/AGENTS.md            # personal Codex preferences
```

Use separate real `AGENTS.md` and `CLAUDE.md` files when the top-level prose
itself must differ. A shared source file can be used to generate their common
sections. Do not rely on `AGENTS.override.md` or fallback filenames as a
per-tool overlay: Codex checks the override first and includes at most one
instruction file per directory.

Codex discovers global and project instructions in order, then merges them from
the repository root toward the current directory. Use nested `AGENTS.md` files
for directory-specific rules, and `AGENTS.override.md` when a subtree should
replace its normal instructions.

## Git and security policy

Commit project behavior that the team should share:

- `.codex/agents/*.toml`
- project-safe `.codex/config.toml`
- project-specific `.codex/skills/`
- `AGENTS.md`

Do not commit personal or sensitive state:

- `~/.codex/` credentials, sessions, caches, and personal configuration
- API keys, MCP tokens, or provider credentials
- machine-specific absolute paths
- local logs and temporary files

Review project Codex files like development tooling. They affect how an agent
reads the repository, runs commands, edits files, and delegates work.

## References

- [Codex subagents and model selection](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- [OpenAI model guidance](https://developers.openai.com/api/docs/models)
