# Secret loading: shared rules

Checked: 2026-12-03 against Bun 1.3.11 and SvelteKit 3.4.

These rules apply when a command loads secrets at start.
The loader can be [Infisical](environment-variables-with-infisical.md) or [Varlock with 1Password](environment-variables-with-varlock-and-1password.md).
Each loader doc owns its own setup. This doc owns the rules that both share.

## Only wrapped commands get values

- A package script, a framework integration, or a CLI launcher must do the loading step.
- A direct `vite dev` or another plain shell command does not get the values.
- Keep the normal command, for example `bun run dev`. Put the loader inside the script.
- Keep production deploy scripts separate from development secret loading.

## Stop competing env files

Other tools can load their own env files before or after the loader. Turn them off.

| Tool         | Setting                                                                                              |
| ------------ | ---------------------------------------------------------------------------------------------------- |
| Bun          | `env = false` at the top level of `bunfig.toml`. Under `[run]`, Bun 1.3 still loads `.env`.          |
| Bun child    | `bun --no-env-file` when a child Bun command must not read files. `--env-file` still loads its file. |
| Vite         | `envDir: false` in `vite.config.ts`.                                                                 |
| SvelteKit 2  | `kit.env.dir` points to an empty folder, for example `./.no-dotenv`. Vite's setting does not cover it. |
| Wrangler     | A `.dev.vars` file changes which values load. Remove it or keep it on purpose.                       |
| Shell        | Old `export` lines override fetched values. Remove them after the new path passes its checks.        |

To check Bun, put `CHECK_ENV=loaded` in `.env`. Run `bun -e 'console.log(process.env.CHECK_ENV)'`.
Expected result: `undefined`.

Keep a private recovery copy of old secret files until the migration is complete.

## Browser exposure

- Never give a secret a browser name: `PUBLIC_`, `VITE_`, or `public: true` in a SvelteKit 3 `src/env.ts`.
- Loading a value from a secret store does not make a browser variable private.
- Do not change public prefixes to expose all variables.

## CLI launchers

An installed CLI has no package script. Use a user-owned launcher when its normal command must fetch credentials.

1. Keep the real executable at a different, stable path. Keep its original file name.
2. Put the launcher earlier in `PATH`. Use the same `PATH` for interactive shells and the agent runner.
3. In the launcher, load the values, remove bootstrap credentials, then `exec` the real executable with `"$@"`.
4. Do not call the launcher from itself.
5. Let `--help`, `--version`, and similar commands skip the loader only after you check the tool.
6. Check self-update. An installer can overwrite the launcher. Install it again after such an update.

Use a real executable file, not a shell alias. Agents run non-interactive shells that do not read aliases.

## Cloudflare Workers

- Local loading does not change deployed Worker secrets or Workers Builds variables.
- For local Worker development, list the names in `secrets.required` in the Wrangler config. Wrangler then reads them from the process environment.
- Without `secrets.required`, `CLOUDFLARE_INCLUDE_PROCESS_ENV=true` includes the whole process environment when there is no `.dev.vars`. Prefer the explicit list.
- Do not upload development values automatically.

See [Cloudflare local environment variables](https://developers.cloudflare.com/workers/local-development/environment-variables/).

## Checks without output of values

Run the check as the same user, through the same script or launcher as the application.

```bash
<loader command> -- python3 -c '
import os
assert os.environ.get("EXAMPLE_API_KEY"), "required key missing"
assert "EXAMPLE_BOOTSTRAP_TOKEN" not in os.environ, "bootstrap token was injected"
print("required values present; bootstrap values absent")
'
```

- Assert that bootstrap names are absent from the final process.
- Run one read-only application command. Run one non-interactive agent command too.
- Make sure that the command stops when a required value is missing.

Do not print `env`, `printenv`, secret lists, raw exports, or plain secret reads in logs or agent transcripts.
Do not turn on shell tracing (`set -x`) near credentials.
A quiet flag removes loader messages. It does not stop the application from printing a secret.

## Agents and Unix users

An agent that runs as the same Unix user can read token files and injected values.
File modes and output redaction do not isolate it.
When an agent must not get a value, keep the value under a different Unix user or in a separate credential broker.

## Changes and restarts

- A changed value applies to the next fetch. Restart running processes to load it.
- A file that holds a token is read when the process starts. A running process keeps the old value.
- Keep the old loader until the new one passes its checks on each machine.
