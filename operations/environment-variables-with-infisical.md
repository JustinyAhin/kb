# Environment variables with Infisical

Checked: 2026-12-03 against `infisical` CLI 0.43.110 (`--help` only).

Use this optional workflow to store project and CLI credentials in Infisical.
Each command fetches its values when it starts.
Package scripts and CLI launchers keep normal commands such as `bun run dev` and `example-cli`.
The rules that all loaders share are in [Secret loading: shared rules](secret-loading-rules.md).
Keep exact variable names and commands in the project's own configuration and runbook.

## Structure and access

| Term                 | Purpose                                                                               |
| -------------------- | ------------------------------------------------------------------------------------- |
| Organization         | Contains projects, users, and organization machine identities.                        |
| Project              | Groups credentials with related access requirements.                                  |
| Environment          | Selects a named set, such as `dev`, `staging`, or `prod`.                             |
| Folder               | Groups related values within an environment, such as `/web`, `/build`, or `/release`. |
| Machine identity     | Authenticates a server or workload without a person's account.                        |
| Universal Auth       | Exchanges a client ID and client secret for an access token.                          |
| Bootstrap credential | Lets the loader authenticate before it can fetch application secrets.                 |

```text
Infisical organization
  application project
    dev:/web        -> local application commands
    prod:/web       -> selected production workflow
  maintainer project
    prod:/build     -> build inputs
    prod:/release   -> signing and publishing inputs
  shared-tools project
    dev:/cli        -> installed CLI credentials

Mac user login or server machine identity
  -> infisical run
  -> selected application and child processes

Cloudflare deployed Worker secrets
  -> deployed Worker
```

Choose scopes by access requirements.
Folders organize data. A folder does not restrict access by itself.
The built-in **Viewer** project role reads all resources in that project, including every environment and folder.
Use separate projects when one identity must not read another set of credentials.
Use scoped roles or privileges when the selected plan supports them.
See [Infisical access controls](https://infisical.com/docs/documentation/platform/access-controls/role-based-access-controls).

Use an organization machine identity when one server needs several projects.
Check existing identities before creating another one.
If its project grants match the workload's requirements, reuse the existing identity.
Give it **No Access** at organization level.
Add it to each required project with read access.
You can add another project later without creating another identity or client secret.
See [machine identity scope](https://infisical.com/docs/documentation/platform/identities/machine-identities).

Read access in Infisical does not reduce the powers of a credential that it returns.
For agents under the same Unix user, see [Agents and Unix users](secret-loading-rules.md#agents-and-unix-users).

## 1. Install and select the project

Install the CLI from the [official installation guide](https://infisical.com/docs/cli/install).
Use compatible CLI versions on the Mac, server, and CI.

On the Mac:

```bash
brew install infisical/get-cli/infisical
infisical --version
infisical login
```

Select the Cloud region or self-hosted instance with `--domain` or `INFISICAL_DOMAIN`.
The CLI default is `https://app.infisical.com/api` (from `infisical --help`).
The Infisical Agent `address` below uses the host without `/api`. Not tested.
Check a repository's configured domain before you send credentials to it.

In Infisical:

1. Create the project.
2. Select the environment.
3. Create folders for distinct command inputs.
4. Add the application's existing variable names.
5. Enter values through a private workflow.

In the repository root:

```bash
infisical init
```

The project configuration contains selection metadata, not application secret values.
Current CLI releases use `.infisical.yaml`.
Older repositories can use `.infisical.json`.
Keep the existing format until every consuming CLI supports its replacement.
See [project configuration](https://infisical.com/docs/cli/project-config) and [configuration migration](https://infisical.com/docs/cli/project-config-migration).

Machine identity commands need `--projectId` or `INFISICAL_PROJECT_ID`.
Do not depend on the project configuration alone for machine authentication.
Keep actual IDs in private machine configuration when they reveal private infrastructure.

## 2. Put loading in project scripts

Wrap commands that need secrets in the repository's normal package scripts.
For example:

```json
{
  "scripts": {
    "dev": "infisical run --projectId=replace-with-project-id --env=dev --path=/web --silent -- env -u INFISICAL_TOKEN -u INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN vite dev",
    "build": "infisical run --projectId=replace-with-project-id --env=prod --path=/build --secret-overriding=false --silent -- env -u INFISICAL_TOKEN -u INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN bun --no-env-file scripts/build.ts"
  }
}
```

Replace the example ID during private project setup.
Use the project's package manager and existing arguments.
The fixed `env -u` arguments remove ambient access tokens before application startup.
Remove other bootstrap names if the runner exports them.
Application variable names do not need a separate list in these commands.
The normal command stays:

```bash
bun run dev
```

Scripts that already read `process.env` can keep that access.
Code that reads an env file directly needs a separate migration decision.
Only wrapped commands fetch values, and other tools can load their own env files.
See [Only wrapped commands get values](secret-loading-rules.md#only-wrapped-commands-get-values) and [Stop competing env files](secret-loading-rules.md#stop-competing-env-files).

### References and overrides

Use [secret references](https://infisical.com/docs/documentation/platform/secret-reference) to reuse a value within a project.
For example, `${prod.build.EXAMPLE_CLIENT_SECRET}` references a value in `prod:/build`.
The fetching identity needs read access to every referenced scope.
Check reference resolution without printing the value.

Keep expansion enabled when references must resolve.
The current CLI reference describes `--expand=false` as injecting values exactly as stored.
Expansion behavior can differ between CLI versions and authentication paths.
Test both user and machine authentication after upgrades.
For literal multiline signing input, verify exact bytes through a private consumer.
Do not print keys or their content.

`--secret-overriding=false` selects shared values instead of a person's same-name personal overrides.
Use this setting for maintained builds and releases when every machine must use the shared inputs.
Cross-project sharing is a separate feature with plan and grant requirements.
Do not assume a shared-tools project automatically supplies other projects.
See [CLI `run`](https://infisical.com/docs/cli/reference#run) and [cross-project sharing](https://infisical.com/docs/documentation/platform/secret-reference#cross-project-secret-sharing).

### Optional Varlock validation

Infisical can supply values while Varlock validates and filters them.
For example:

```json
{
  "scripts": {
    "build": "infisical run --projectId=replace-with-project-id --env=prod --path=/build --secret-overriding=false --silent -- varlock run --path env/build --inject vars -- bun --no-env-file scripts/build.ts"
  }
}
```

Use a schema with ambient values, required names, types, and sensitivity settings.
Remove provider imports from that schema when Infisical replaces the provider.
Declare bootstrap credentials and unused loaded names as `@internal`.
Include `INFISICAL_TOKEN` and any client credential names used by the authentication setup.
Include the native `INFISICAL_UNIVERSAL_AUTH_CLIENT_ID`, `INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET`, and `INFISICAL_UNIVERSAL_AUTH_ACCESS_TOKEN` names when applicable.
Include legacy provider bootstrap names during migration.
Verify that they are absent from the final application environment.

Varlock filters declared names. It is not a general process sandbox.
Use the [Varlock version pins](environment-variables-with-varlock-and-1password.md#version-pins).
See [Varlock internal values](https://varlock.dev/reference/item-decorators/) and [load and run](https://varlock.dev/reference/cli/load-and-run/).

## 3. Authenticate the server user

Install system tools as root when necessary.
Run authentication and application commands as the normal development user.
The server does not need a root personal login.

1. Open **Access Control → Machine Identities** in the Infisical organization.
2. Create or select the server's organization identity.
3. Confirm its project grants and organization role.
4. Enable Universal Auth.
5. Create a client secret.
6. Save the client ID and client secret through a protected private workflow.

The Universal Auth client ID is not the machine identity ID.
Keep credential folders at mode `700` and credential files at mode `600`.
The file owner, root, and backups can read these unencrypted files.

For an initial interactive **Bash** session, use hidden input:

```bash
set +x
read -r -p 'Universal Auth client ID: ' INFISICAL_UNIVERSAL_AUTH_CLIENT_ID
read -r -s -p 'Universal Auth client secret: ' INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET
printf '\n'
export INFISICAL_UNIVERSAL_AUTH_CLIENT_ID INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET
if identity_token="$(
  infisical login --method=universal-auth --silent --plain
)" && [ -n "$identity_token" ]; then
  export INFISICAL_TOKEN="$identity_token"
else
  unset INFISICAL_TOKEN
  printf '%s\n' 'Infisical authentication failed.' >&2
fi
unset INFISICAL_UNIVERSAL_AUTH_CLIENT_ID INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET identity_token
```

Paste the secret only at the hidden prompt. Then it is not in the shell history.
The native `INFISICAL_UNIVERSAL_AUTH_CLIENT_ID` and `_SECRET` variables let `infisical login` work without the secret in the process arguments.
Do not use `--client-secret=` on the command line: `ps` shows it.
The generic `INFISICAL_CLIENT_ID` and `INFISICAL_CLIENT_SECRET` names do not log in automatically.

Machine login outputs an access token. It does not create a persistent user login.
The exported token applies only to that shell and its child processes.
Run project commands in that session, with an explicit project selection.
Remove bootstrap variables before the final application starts, through the launcher or Varlock schema.

Access tokens expire.
Universal Auth renewal cannot exceed the configured maximum lifetime unless periodic tokens are configured.
Periodic tokens also need renewal before expiry.
Client secret expiry and use limits are separate from access token lifetime.
Do not save a token and assume it remains valid indefinitely.
See [Universal Auth](https://infisical.com/docs/documentation/platform/identities/universal-auth) and [CLI login](https://infisical.com/docs/cli/reference#login).

### Unattended authentication

The [Infisical Agent](https://infisical.com/docs/integrations/platforms/infisical-agent) can authenticate and renew tokens automatically.
It can write each renewed token to a protected file, called a token sink.
Application secret templates are optional.
Use token management alone when `infisical run` will fetch application values at command startup.

For example, configure a user-level agent with private paths:

```yaml
infisical:
  address: https://app.infisical.com
auth:
  type: universal-auth
  config:
    client-id: /home/developer/.config/infisical/client-id
    client-secret: /home/developer/.config/infisical/client-secret
sinks:
  - type: file
    config:
      path: /home/developer/.config/infisical/access-token
```

The two client fields are file paths, not credential values.
Create their contents through hidden input or a protected credential transfer.
Restrict all credential files and the token sink to the development user.
Use absolute paths that match that user.

Start the agent with its configuration:

```bash
infisical agent --config /home/developer/.config/infisical/agent.yaml
```

Manage this process through the server's service supervisor for persistent operation.
Set its Unix user and restrictive file creation permissions explicitly.
Check token file permissions after initial creation and renewal.
Define failure handling, restart behavior, and credential rotation in the runner's private runbook.

Each job or CLI launcher must read the latest token sink immediately before calling Infisical.
For example, inside the launcher's process:

```bash
set +x
if ! INFISICAL_TOKEN="$(cat "$HOME/.config/infisical/access-token")"; then
  exit 1
fi
[ -n "$INFISICAL_TOKEN" ] || exit 1
export INFISICAL_TOKEN
```

Check that the file exists and contains a token before launching the application.
Use the project's normal script after this step.
Strip the token before the final application starts.
Reading the file once at shell startup keeps an old token after the agent replaces the file.
Replacing a token file does not update an existing process environment.

Do not assume an interactive shell file configures an agent service.
Check the service's Unix user, `PATH`, working directory, and bootstrap access.
The runner's authentication does not automatically configure Docker containers or hosted builds.
Configure each consuming service's bootstrap access explicitly.

For a Statamic container on Dokploy, use the [Infisical variant](statamic-infisical-dokploy.md).

## 4. Load shared CLI credentials automatically

Follow the [launcher rules](secret-loading-rules.md#cli-launchers).
In the launcher, read the token sink, select the shared-tools project, environment, and folder, then remove `INFISICAL_TOKEN` before `exec`.

A launcher selects runtime CLI credentials.
A maintainer build or release script selects its separate maintainer scope.
Installing a CLI does not give it the signing or publishing credentials needed to maintain that CLI.

## Cloudflare Workers and hosted builds

Worker runtime bindings and Workers Builds use separate environments.
Secret sync supplies runtime bindings. It does not supply build variables.
With Infisical as the editing location, configure runtime sync and build-time fetching separately.
Cloudflare retains the synced runtime copies.
Local injection does not configure either Cloudflare environment.

### Worker runtime sync

Fill the production source folder before creating the sync.
Use HTTPS for API endpoints. Keep application tokens consistent with their receiving services.
Keep machine bootstrap credentials outside the synced application folder.

1. Configure a [Cloudflare app connection](https://infisical.com/docs/integrations/app-connections/cloudflare) for the target project.
2. Open **Integrations → Secret Syncs → Add Sync → Cloudflare Workers**.
3. Select the production environment and application folder, such as `prod:/web`.
4. Select the connection and destination Worker.
5. Apply the initial options below.
6. Create the sync.
7. Run a manual sync.
8. Verify its status and the application's authenticated runtime requests.
9. After manual verification passes, enable automatic sync.

| Option                            | Initial setting                           |
| --------------------------------- | ----------------------------------------- |
| Prevent secret deletion           | On                                        |
| Auto-sync on changes              | Off until manual verification passes      |
| Customize key names               | Off when application names already match  |
| Sync plaintext and JSON variables | Off when only secret bindings are managed |

Preventing deletion does not prevent empty source values from replacing working destination values.
A project-scoped connection cannot be reused by another project.
Use a connection available to the target project.
See [Infisical Worker sync](https://infisical.com/docs/integrations/secret-syncs/cloudflare-workers) for provider requirements and sync options.

For local Workers, see [Cloudflare Workers](secret-loading-rules.md#cloudflare-workers) in the shared rules.

### Workers Builds

Use a production build script that authenticates before fetching the selected Infisical environment and folder.
Install a pinned CLI release in the build environment or through that script.
Remove authentication credentials before starting the application build.
Private build credentials do not come from the Worker's synced runtime secrets.

For a wrapper that maps generic Universal Auth variables, configure:

| Build setting             | Value                                        |
| ------------------------- | -------------------------------------------- |
| `INFISICAL_CLIENT_ID`     | Existing identity's Universal Auth client ID |
| `INFISICAL_CLIENT_SECRET` | Its client secret, stored as a build Secret  |
| `INFISICAL_PROJECT_ID`    | Target Infisical project ID                  |

The wrapper must perform the login. These generic names do not authenticate the native CLI automatically.
Use the repository's declared variable names when its authentication method differs.

1. Open **Worker → Settings → Builds → Variables and secrets**.
2. Add the selected machine identity's bootstrap settings.
3. Set the build command to the repository's Infisical production build script.
4. Confirm the build root matches that script's project selection.
5. Run the build and deployment.
6. Verify the deployed application.
7. After verification passes, remove duplicated application values from build settings.

Retain the bootstrap settings and synced Worker runtime secrets.
After application values change, rebuild pages that embed those values.
Runtime sync alone does not change a prerendered browser bundle.
See [Workers Builds configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/).

A build using platform-provided application values can keep its existing command during migration.
If Infisical authentication or fetching fails, stop the migrated build.
For recovery, restore the previous build command and its verified application values.
Do not upload development values automatically.

## Verification, changes, and recovery

Follow [Checks without output of values](secret-loading-rules.md#checks-without-output-of-values). For example:

```bash
infisical run --projectId=replace-with-project-id --env=dev --path=/web --silent -- \
  python3 -c 'import os; assert os.environ.get("EXAMPLE_API_KEY"); print("required value present")'
```

Check unresolved references without output of values.
`--silent` removes information messages only.

Changed values apply to the next fetch. Restart running applications to load them.
CLI `--watch` restarts development commands when values change.

To rotate Universal Auth credentials:

1. Create a replacement client secret.
2. Update the protected bootstrap source.
3. Obtain a new access token.
4. Check every consuming script and runner.
5. Restart long-running consumers.
6. Revoke the old client secret after verification.

| Failure                         | Action                                                                   |
| ------------------------------- | ------------------------------------------------------------------------ |
| Expired access token            | Authenticate again or repair the configured renewal process.             |
| Access denied                   | Check the identity's project role and every referenced scope.            |
| Project not found               | Check explicit project selection, instance, and region.                  |
| Unresolved reference            | Check expansion settings and reference permissions.                      |
| Old values                      | Check personal overrides, competing files, and process restart.          |
| Plain CLI bypasses loading      | Check command resolution and whether an installer replaced the launcher. |
| Runner works only in a terminal | Check service bootstrap configuration and `PATH`.                        |
| Infisical unavailable           | Keep required commands stopped. Restore service access and retry.        |

To undo the migration, restore the previous scripts or launcher and their verified private configuration.
Keep the previous provider available until both Mac and server checks pass.
Remove unused credential files and revoke unused accounts after all consumers migrate.
The [Varlock and 1Password workflow](environment-variables-with-varlock-and-1password.md) remains another optional method.
