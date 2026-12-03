# Deploy a SvelteKit app to Cloudflare Workers

Use Workers Builds to deploy each push. Use Wrangler from a laptop only for the first deploy or a fix.
To start the app, use [New SvelteKit project](../sveltekit/new-project.md).
For secrets from Infisical, use [Worker sync and build setup](../../operations/environment-variables-with-infisical.md#cloudflare-workers-and-hosted-builds).

## First deploy from a laptop

1. Log in with `bunx wrangler login`.
2. Apply D1 migrations with `bunx wrangler d1 migrations apply <database> --remote`.
3. Build with `bun run build`.
4. Deploy with `bunx wrangler deploy`.
5. Add each runtime secret with `bunx wrangler secret put <NAME>`.

Expected result: the Worker answers on its `workers.dev` URL.

## Connect Workers Builds

1. Make sure that no person or agent pushes to the production branch until step 5 is done. A push that arrives before the build variables are saved starts a build that fails.
2. Open **Workers & Pages**, select the Worker, and open **Settings → Builds**.
3. Connect the GitHub repository and select the production branch. If the Cloudflare GitHub app has no access to the repository, the repository owner must give it.
4. After the connect, set the values of the table in **Settings → Builds**, not in the connect dialog. Reload the page and check each value.
5. Add each build variable and each build secret. Reload the page and check that each name is there.
6. Push a commit and confirm that a build runs and deploys.
7. Tell each person or agent that deploys by hand: a push now deploys. Stop hand deploys.

| Setting               | Value                                                |
| --------------------- | ---------------------------------------------------- |
| Root directory        | The app folder, for example `web`                    |
| Build command         | `bun run build`                                      |
| Deploy command        | `bunx wrangler deploy`                               |
| Build watch paths     | `web/*`                                              |
| Non-production deploy | `bunx wrangler versions upload`                      |
| Build variables       | Each `PUBLIC_*` value and each value the build reads |

- Set a build command. Without it, the deploy fails because `.svelte-kit/cloudflare/_worker.js` is missing.
- On 2026-12-01 the connect dialog dropped a variable that was typed in it, and it set the watch path to `*`. This is the reason for step 4.
- On the same day, two builds failed because pushes arrived before the variables were saved. This is the reason for step 1.
- A `package.json` script such as `bun run deploy` is a correct deploy command when it runs `wrangler deploy`.
- `PUBLIC_*` values go into the bundle at build time. Runtime secrets do not supply them.
- `wrangler versions upload` does not change production. Use `wrangler deploy`, or promote the version under **Deployments**.
- For a staging preview, use `bunx wrangler versions upload --env staging --name <worker> --keep-vars`. A preview uses the D1 database that its version's binding names.
- When one repository deploys more than one Worker, use `bun --no-env-file run build` and a deploy script that deploys the dependent Worker first.

### Connect with the cf CLI

You can also connect a Worker with the `cf` CLI. Checked on 2026-12-03, on three Workers of one monorepo. An agent in auto mode cannot make this change: a person runs the commands.

1. Get the Worker tag: `cf workers list`. Use the `tag` (or `id`) field, not the name.
2. Read the config of a Worker that is already connected: `cf builds workers get <tag>`. Copy `git_repository` (`repo_id`, `provider_account_id`, `provider_account_name`) and `build_token_uuid`.
3. Get the repository ID: `gh api repos/<owner>/<repo> --jq .id`.
4. Write the body to a file and create the config: `cf builds workers create <tag> --body @<file>.json`.
5. Check the result: `cf builds workers get <tag>`.

- The body must have `script_tag` and `previews_base_config`, also when previews are off. Without them, the API returns `[12002] Invalid request body`.
- Monorepo: set the root directory to `/`, give each app its own build and deploy commands, and set watch paths such as `apps/api/*`, `packages/*` and `bun.lock`. A `*` matches any characters, also `/`.
- The build image already has Bun (1.4.4 on 2026-12-03, see [Build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/)), so a plain `bun install && bun run build` reads a Bun 1.4 lockfile. Never install Bun in the build command. To pin an exact version, set `"packageManager": "bun@<exact version>"` in `package.json` (also in the top-level `package.json` when the root directory is not the top level), or the build variable `BUN_VERSION`.
- Keep D1 migrations out of the deploy command. Apply them as a separate step.

### A build that prerenders from a CMS

The build reads the production CMS. It needs the endpoint as a variable and the token as a build secret, for example `CMS_GRAPHQL_ENDPOINT` and `CMS_GRAPHQL_AUTH_TOKEN`.

- The token then has two homes: the CMS environment and the build secret. When you change it in one, change it in the other.
- Before the first build, check that the endpoint answers: a request with no token must return 401. Do not test with the token in a command.
- A CMS deploy must also start a web build. See [Rebuild when CMS content changes](#rebuild-when-cms-content-changes).

### Move a secret into the dashboard

Use the clipboard. The value must not show in the terminal, in a file, or in the input of a browser tool.

1. Read the value from its source straight into the clipboard, in one pipe. On macOS:

   ```sh
   <command that prints only the value> | pbcopy
   ```

2. In the dashboard, add the secret, put the cursor in its value field, and paste with the keyboard shortcut. An agent that cannot paste stops here and asks a person to paste.
3. Save. Then clear the clipboard: `pbcopy < /dev/null`.
4. Check only that the name of the secret is in the list.

For a secret that the dashboard makes (a deploy hook URL), go the other way: copy it in the dashboard, then use `pbpaste` inside the pipe that sends it to its destination.

### The Builds settings page shows secrets

**Settings → Builds** shows each deploy hook URL in clear text. A hook URL starts a build with no other authentication.

- An agent must not read the text of that section. It reads input values by name.
- Do not open the settings page of a second project as a reference in an agent session. Write the reference values in the task.
- If a hook URL showed in an agent session, the owner decides if the hook must be made again.

## Custom domain

Add the route to `wrangler.toml`:

```toml
routes = [{ pattern = "example.com", custom_domain = true }]
```

1. Rebuild before you deploy. Old build output does not include the new route.
2. Deploy.
3. Confirm that the domain answers over HTTPS.

The zone must be in the same Cloudflare account.
To attach a domain without a deploy, open the Worker and select **Settings → Domains & Routes → Add**.

## Expired domain as a redirect

Before you build a Worker with a path map, check where the backlinks of the old domain point.
When all point at the home page, you do not need a Worker:

1. Add proxied placeholder DNS records for the apex and `www`: `AAAA 100::`.
2. Add one Cloudflare Single Redirect rule: all incoming requests, static target `https://example.com/`, status 301.

The Free plan has 10 such rules for each zone.
Use a Worker only when old paths must go to different new paths.

## D1 migrations

Apply additive migrations before the deploy:

```sh
bunx wrangler d1 migrations apply <database> --remote
bun run build
bunx wrangler deploy
```

For a breaking migration, deploy the new code and apply the migration with no time between them.
Old code that runs against a new schema fails.

## Rebuild when CMS content changes

A prerendered site reads the CMS at build time. To rebuild after each CMS deploy, use a deploy hook.
See [Start a web build after each CMS deploy](../../operations/statamic-dokploy.md#7-start-a-web-build-after-each-cms-deploy).
Cloudflare merges hook calls that arrive before the last build starts.

To find a missed build, read `GET /accounts/<account-id>/builds/workers/<worker-tag>/builds`.

## Troubleshooting

| Symptom                                                      | Cause and fix                                                                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `wrangler secret put` fails with error 10215                 | The latest uploaded version is not deployed. Run `wrangler versions secret put <NAME>`, then deploy.          |
| A secret is empty after `op read ... \| wrangler secret put` | The `op read` call failed and Wrangler stored an empty value. Check the reference. Run `op read` alone first. |
| An old preview URL returns 500 after you add secrets         | The alias keeps its old bindings. Upload a new version with the same alias.                                   |
| The deploy is "successful" but production did not change     | The deploy command was `wrangler versions upload`. Use `wrangler deploy`.                                     |
| The custom domain is gone after a deploy                     | The deploy used old build output. Rebuild, then deploy.                                                       |

For runtime logs, see [Cloudflare Workers logs](../../operations/cloudflare-workers-logs.md).
