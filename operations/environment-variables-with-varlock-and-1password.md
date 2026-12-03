# Environment variables with Varlock and 1Password

Checked: 2026-12-03 against `op` 2.42.0-beta.01. The version pins are the latest npm releases on that date.

Use this optional workflow on a Mac with the 1Password desktop app.
1Password stores the values. Varlock loads and checks them when a command starts.
The rules that all loaders share are in [Secret loading: shared rules](secret-loading-rules.md).
For servers, use [Infisical](environment-variables-with-infisical.md) or a user-only env file written from 1Password (see [New machine bootstrap](new-machine-bootstrap.md)).
For SvelteKit project scripts, see the [stack guide](../stacks/sveltekit/environment-variables-with-varlock-and-1password.md).
For item names and tags, see [1Password conventions](1password-conventions.md).

The server path with a 1Password service account is retired. No server uses it. The git history keeps the old procedure.

## Terms

| Term                  | Purpose                                                                                 |
| --------------------- | --------------------------------------------------------------------------------------- |
| 1Password Environment | A named set of environment variables under **Developer → Environments**. It is not a vault. |
| Varlock schema        | The `.env.schema` file. It sets the names, types, sources, and sensitivity of variables. |
| Desktop auth          | `op` uses the signed-in desktop app. It has the access of the person, not of the schema.  |

## Prerequisites

- The 1Password desktop app with the [CLI integration](https://www.1password.dev/cli/app-integration) turned on.
- `op` with Environment support (`op environment --help` shows the command).
- Varlock: `brew install dmno-dev/tap/varlock`, or a pinned project dependency.

## Version pins

These are the pins for all kb examples. Change them here only.

```bash
bun add --exact varlock@1.25.0 @varlock/1password-plugin@2.0.7
```

A standalone schema loads the plugin with `@plugin(@varlock/1password-plugin@2.0.7)`.
A project that installs the plugin as a dependency uses `@plugin(@varlock/1password-plugin)`.

## 1. Create the Environment

1. In the desktop app, open **Developer → Environments**.
2. Create one Environment for each access need, for example `shared-creds` for CLI tools or `example-project-dev` for one project.
3. Add the variable names. Enter the values in 1Password.
4. Use **Manage environment → Copy environment ID**.
5. Keep the ID in machine configuration, not in a public repository.

## 2. Write the schema

Create the folder with `install -d -m 700 "$HOME/.config/varlock/shared-creds"`.
Then write `$HOME/.config/varlock/shared-creds/.env.schema`:

```dotenv
# @plugin(@varlock/1password-plugin@2.0.7)
# @import(~/.config/varlock/shared-creds/.env.local, pick=[OP_TOKEN, OP_ENVIRONMENT_ID], allowMissing=true)
# @initOp(token=$OP_TOKEN, allowAppAuth=true, useCliWithServiceAccount=true)
# @setValuesBulk(opLoadEnvironment($OP_ENVIRONMENT_ID))
# @defaultSensitive=true
# ---

# @type=opServiceAccountToken @internal @optional
OP_TOKEN=

# @internal @optional
OP_SERVICE_ACCOUNT_TOKEN=

# @internal @required
OP_ENVIRONMENT_ID=

# @required
EXAMPLE_API_KEY=

# @public @optional
EXAMPLE_REGION=
```

Write `$HOME/.config/varlock/shared-creds/.env.local` with mode `600`:

```dotenv
OP_ENVIRONMENT_ID=replace-with-environment-id
```

- On the Mac, `OP_TOKEN` stays empty. Varlock then uses desktop auth.
- `OP_SERVICE_ACCOUNT_TOKEN` is `@internal`, so an old shell export does not reach the application.
- Declare each variable. Keep `createMissing` off.
- Use `@optional` only when the application has a fallback.
- For a project schema, add `pick=[EXAMPLE_API_KEY, ...]` to `opLoadEnvironment` when the Environment has more keys.
- Shell exports and higher-priority files override fetched values. See [bulk-value precedence](https://varlock.dev/reference/root-decorators/#setvaluesbulk).

## 3. Load values for an installed CLI

Follow the [launcher rules](secret-loading-rules.md#cli-launchers). Then publish the launcher with an atomic rename:

```bash
install -d -m 755 "$HOME/.local/bin" "$HOME/.local/lib/example-cli"
launcher_tmp=$(mktemp "$HOME/.local/bin/.example-cli.XXXXXX")
cat > "$launcher_tmp" <<'SH'
#!/bin/sh
set -eu
exec varlock run \
  --path "$HOME/.config/varlock/shared-creds/.env.schema" \
  --inject vars -- \
  "$HOME/.local/lib/example-cli/example-cli" "$@"
SH
chmod 755 "$launcher_tmp"
mv -f "$launcher_tmp" "$HOME/.local/bin/example-cli"
unset launcher_tmp
```

- The real binary is at `$HOME/.local/lib/example-cli/example-cli`. Move it there before you install the launcher.
- `--inject vars` does not pass the serialized configuration blob to the child.
- Give each tool its own schema when the tools need different credentials.

## Verification

```bash
command -v example-cli
varlock load --path "$HOME/.config/varlock/shared-creds/.env.schema" --agent
```

- `command -v` must show the launcher.
- `--agent` output shows public values. Do not mark private data `@public`.
- Then run the [check without output of values](secret-loading-rules.md#checks-without-output-of-values) with `varlock run --path <schema> --inject vars`. Also assert that `OP_TOKEN`, `OP_SERVICE_ACCOUNT_TOKEN`, `OP_ENVIRONMENT_ID`, and `__VARLOCK_ENV` are absent.
- Do not use `varlock load --format env`, `shell`, `json`, or `json-full` without a private consumer.

## Recovery

| Failure                              | Recovery                                                                    |
| ------------------------------------ | --------------------------------------------------------------------------- |
| Access denied                        | Check the Environment ID and the desktop app sign-in.                       |
| Old values                           | Check shell exports, imported overrides, caches, and process restart.       |
| Plain command skips loading          | Check `PATH`. Check if an installer replaced the launcher.                  |
| Updater damaged the launcher         | Restore the real binary and install the launcher again.                     |
| Required value missing               | Add it to the Environment, or correct the name in the schema.               |
| 1Password unavailable or rate limited | Keep the command stopped. Restore access, then try again. Do not put values in source. |

To undo the launcher, move the real binary back to `$HOME/.local/bin/example-cli` with an atomic rename.

## Official documentation

- [1Password Environments](https://www.1password.dev/environments)
- [1Password Environment reading and authentication](https://www.1password.dev/environments/read-environment-variables)
- [Varlock installation](https://varlock.dev/getting-started/installation/)
- [Varlock 1Password plugin](https://varlock.dev/plugins/1password/)
- [Varlock load and run](https://varlock.dev/reference/cli/load-and-run/)
- [Varlock item decorators](https://varlock.dev/reference/item-decorators/)
