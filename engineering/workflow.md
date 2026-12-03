# Engineering workflow

## Working principles

- Understand the repository before editing. Read the nearest `AGENTS.md` or
  `CLAUDE.md`, the relevant project `kb/` notes, and any structure script the
  project provides.
- State important assumptions and success criteria before making a non-trivial
  change. Prefer the smallest change that solves the requested problem.
- Keep changes surgical: preserve established patterns and avoid unrelated
  refactors or formatting churn.
- Follow [documentation ownership](documentation.md): update the canonical
  decision or runbook and link to it instead of creating another copy.

## Environment and secrets

- Never read `.env`, `.env.keys`, or other secret files.
- Describe required variables and let the user set them.
- Keep an `.env.example` up to date when the project uses one.
- Never commit secrets or machine-specific credentials.

## Editing and verification

After all edits, and once per task rather than after every file:

1. Format the changed files.
2. Run the project’s lint command, fixing only issues caused by the change.
3. Run the project’s type check and relevant tests/build checks.
4. Report unrelated pre-existing failures instead of modifying unrelated files.
5. Stop temporary development servers before handing work back.

For pull-request review, integrated-branch verification, flaky-test triage, and
safe worktree use, follow [Change and pull-request review](reviewing.md).

Use the repository’s package scripts as the source of truth. Most current
projects use Bun, but do not replace a repository’s declared package manager
with Bun automatically.

## Code comments

- Add an inline comment only when the code cannot be understood without it.
  Examples: a non-obvious reason, a trap, or an external constraint.
- Do not comment what the code already says. Do not repeat names or narrate
  steps.

## Tests

- Add a unit test only when it is absolutely necessary: critical logic that a
  higher-level test cannot reach or check well.
- When the project has end-to-end or integration tests, they usually cover the
  behavior already. Find them first, and extend them if necessary.
- Do not add unit tests only to have tests.

## Git and issue tracking

- Follow [Git workflow](git.md) for commit authorization and messages.
- If the repository uses Beads (`bd`), follow [Beads workflow](beads.md).
  Create or update issues only when the task calls for it. Do not close an
  issue only because the implementation is finished.

## Agent runs

For long agent runs with no person present, see
[Unattended agent runs](../operations/unattended-agent-runs.md).
