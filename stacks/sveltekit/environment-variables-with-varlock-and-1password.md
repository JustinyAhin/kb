# SvelteKit environment variables with Varlock and 1Password

Checked: 2026-12-03 against SvelteKit 3.4 and Bun 1.3.11.

Use this optional setup when a SvelteKit project loads its secrets with Varlock and 1Password.
This guide owns the project scripts and the variable access in the app.

- The [Varlock and 1Password runbook](../../operations/environment-variables-with-varlock-and-1password.md) owns the Environment, the schema, the version pins, and recovery.
- [Secret loading: shared rules](../../operations/secret-loading-rules.md) owns competing env files, browser exposure, Workers, and checks.

## 1. Add the dependencies and the schema

1. Install the [pinned versions](../../operations/environment-variables-with-varlock-and-1password.md#version-pins) with the project's package manager. Commit the lockfile.
2. Start `.env.schema` from the runbook's [schema](../../operations/environment-variables-with-varlock-and-1password.md#2-write-the-schema). Use `@plugin(@varlock/1password-plugin)`.
3. Point the import to the project's machine configuration, for example `~/.config/varlock/example-project/.env.local`. Import only `OP_TOKEN` and `OP_ENVIRONMENT_ID`.
4. Declare each variable of the app:

   ```dotenv
   # @required @sensitive @type=string
   EXAMPLE_API_KEY=

   # @required @public @type=url
   PUBLIC_SITE_URL=
   ```

5. Ignore secret env files. Keep the schema tracked:

   ```gitignore
   .env*
   !.env.schema
   ```

## 2. Wrap the scripts

```json
{
  "scripts": {
    "dev": "varlock run --path .env.schema --inject vars -- vite dev",
    "env:check": "varlock load --path .env.schema --agent",
    "assets:generate": "varlock run --path .env.schema --inject vars -- bun --no-env-file scripts/create-assets.ts"
  }
}
```

- `--path .env.schema` stops Varlock from finding other env files in the project.
- Keep the existing script names and arguments after `--`.
- Wrap a standalone script only when it needs the values. It can keep `process.env` lookups.
- Turn off the [competing env files](../../operations/secret-loading-rules.md#stop-competing-env-files): Bun `env = false` at the top level of `bunfig.toml`, and Vite `envDir: false`.

Do not change each import to `varlock/env` only to load secrets.
The [Varlock SvelteKit integration](https://varlock.dev/integrations/sveltekit/) is necessary only for its type and code checks.
Do not run it together with a second loader that has a different schema.

## 3. Read the values (SvelteKit 3)

Declare each value in `src/env.ts` with `defineEnvVars`. See [New SvelteKit project](new-project.md#5-declare-environment-variables-in-srcenvts-sveltekit-3).

- Server code imports from `$app/env/private`.
- Browser code imports from `$app/env/public`. Only values with `public: true` are there.
- A value with `static: true` goes into the build. A change needs a rebuild.
- Other values are read when the app starts. A change needs a restart.
- SvelteKit 3.4 removed the `$env/*` modules.

## 4. Read the values (SvelteKit 2, legacy)

SvelteKit 2 loads env files through `kit.env.dir`. Vite's `envDir: false` does not stop it.
Point it to an empty folder in `svelte.config.js`, and ignore that folder:

```js
const config = {
  kit: {
    env: { dir: "./.no-dotenv" },
  },
};
```

| Module                 | When the value is read                                                    |
| ---------------------- | ------------------------------------------------------------------------- |
| `$env/static/private`  | At build. Server-only. The value can go into the server bundle.           |
| `$env/static/public`   | At build. Names have the public prefix, normally `PUBLIC_`.               |
| `$env/dynamic/private` | At run time. It depends on the adapter. Server-only.                      |
| `$env/dynamic/public`  | At run time. The values go to the browser.                                |

Do not inject development credentials into a production build that inlines static values.
Do not upgrade SvelteKit only to change secret loading.

## 5. Cloudflare Workers

Local loading does not configure production. See [Cloudflare Workers](../../operations/secret-loading-rules.md#cloudflare-workers) in the shared rules.
The deployed Worker must not need a local `op` or a token file.

## Verification

1. Run the project's format, lint, and type checks.
2. Put fake stale values in `.env` and `.env.local`. Run `bun run dev`. The app must not use them.
3. Run `bun run env:check`. It must pass and show no secret value.
4. Do the [check without output of values](../../operations/secret-loading-rules.md#checks-without-output-of-values).
5. Check that private values are not in the browser bundle.
6. Write the normal commands and the owner of production values in the project README.
