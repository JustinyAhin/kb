# Code conventions

## Comments

Prefer code that explains itself. A comment review must address the code that made the comment necessary.

- Remove narration, section banners, repeated names, and commented-out code.
- For unclear code that we control, rename symbols, extract functions, improve types, or change the structure.
- Fix the cause of a workaround. Do not replace its explanation with another workaround.
- Keep changes within the requested files or diff. Report causes outside that scope.

Keep a comment only for one of these reasons:

- A legal notice or license header.
- A verified constraint from an external dependency, platform, vendor, or protocol that we cannot change.
- A `prettier-ignore` directive.
- A lint suppression for a faulty rule or a rule that controls style only.
- Documentation that defines a public API contract.
- An issue or RFC link for a constraint that code cannot express.

Check each exception against the current code. A surprising detail in code that we control requires a code change.
Do not keep its explanation only because the current design needs it.

Check the rule behind each lint or TypeScript suppression.
If it protects correctness or safety, fix the code before removing the suppression.
Do not remove a suppression only to leave a failing check.

Trace claims such as `IMPORTANT`, `do not remove`, or `talk to X before changing` before accepting them.
For constraints that we control, propose the smallest type, runtime check, existing test extension, or CI rule.
Obtain approval for additional enforcement work. If approval is absent, report the constraint as unenforced.
Remove comments without a verified exception. Do not replace them with shorter explanations.

For a review, use a separate agent to inspect comments within the agreed scope.
Review its findings before changing application code. Report deletions, code fixes, verified exceptions, and unresolved constraints.

Source: Cursor's [no-comments skill](https://github.com/cursor/plugins/blob/ee0b0d82edfc0b352f78943a4703b7866d0f98e6/pstack/skills/no-comments/SKILL.md)
and [Comment Sicko reviewer](https://github.com/cursor/plugins/blob/ee0b0d82edfc0b352f78943a4703b7866d0f98e6/pstack/agents/comment-sicko.md).
The local `no-comments` skill implements this review for Claude Code and Codex.

## TypeScript

The most repeated convention across the projects is:

- Prefer `type` over `interface`.
- Use arrow functions rather than function declarations.
- When a function has multiple parameters, accept one named object argument.
- Keep reusable types in `types.ts`; keep a type local when it has one consumer.
- Define implementation symbols first and export them at the end of the file.
- Separate logical blocks with blank lines.
- Expand dense statements and object definitions when this makes the code easier to read.

SvelteKit route exports are the exception. See
[SvelteKit conventions](../stacks/sveltekit/conventions.md#routing-and-server-boundaries).

```ts
type SendEmailOptions = {
  to: string;
  subject: string;
  body: string;
};

const sendEmail = ({ to, subject, body }: SendEmailOptions) => {
  // ...
};

export { sendEmail, type SendEmailOptions };
```

## Files and components

- Use kebab-case for component and utility filenames.
- Put reusable UI in the project’s shared component directory, commonly
  `src/lib/components/`. Import it through the project alias: `$lib/components/...`
  on SvelteKit 2, `#lib/components/...` with a file extension on SvelteKit 3.
- If the project uses shadcn-svelte, follow its composition API and existing
  local component style. Do not introduce a second component system casually.
- If the project uses Lucide, import icons from `@lucide/svelte`.
- Add `cursor-pointer` to clickable elements when that is the project’s
  established UI convention.

## Keep project-specific

Do not promote these into global rules without an explicit project decision:

- product strategy, design language, SEO/content requirements, and domain rules;
- exact database choice, binding names, migration directories, and deployment
  commands;
- package-specific workarounds or generated-code locations;
- whether a project uses Node, Cloudflare Workers, Docker, or another runtime;
- issue prefixes, commit tag vocabularies, and backup scripts.
