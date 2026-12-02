# Statamic as a headless CMS for SvelteKit

Use this runbook to add a Statamic CMS that a SvelteKit app reads through GraphQL.
It was written for Statamic 6, Laravel 13, and PHP 8.5.
To deploy the CMS, use [Dokploy deploy](../../operations/dokploy-deploy.md), then one of these:

- [Statamic on Dokploy without Infisical](../../operations/statamic-dokploy-without-infisical.md): the secrets are only in the Dokploy service Environment.
- [Statamic with Infisical on Dokploy](../../operations/statamic-infisical-dokploy.md): the secrets are in Infisical.

## Repository layout

```text
example-project/
  web/          SvelteKit app on Cloudflare Workers
  example-cms/  Statamic CMS on Dokploy
  kb/           project notes
```

## 1. Create the CMS

1. Create the project with the Statamic CLI or Herd in `example-cms/`.
2. Link it in Herd with SSL. Herd then serves `https://example-cms.test`.
3. Add the typed GraphQL addon with `composer require segbedji/graphql-typed`.
4. Make the first user with `php please make:user`.

Use `php please` for Statamic commands. Use `php artisan` for Laravel commands.

## 2. Turn on GraphQL

1. In `.env`, set `STATAMIC_PRO_ENABLED=true` and `STATAMIC_GRAPHQL_ENABLED=true`.
2. Set `STATAMIC_GRAPHQL_AUTH_TOKEN` to a long random value.
3. In `config/statamic/graphql.php`, list each collection, nav, taxonomy, and global that the app reads.
4. Give each collection its `allowed_filters`, for example `['id', 'published', 'slug', 'status', 'title', 'uri']`.

Without `allowed_filters`, Statamic refuses the filter, even when the typed addon shows the field.
Without a token, the GraphQL API is public. The container start script must stop when GraphQL is on and the token is empty.

## 3. Read the CMS from SvelteKit with gqty

1. Add `CMS_GRAPHQL_ENDPOINT` and `CMS_GRAPHQL_AUTH_TOKEN` to `web/.env.example` and `web/src/env.ts`. Make both `v.optional`.
2. Add `@gqty/cli`, `graphql`, and `gqty`.
3. Write `web/scripts/cms-generate.ts`. It sends a GraphQL introspection query with the token, passes the result to `generate` from `@gqty/cli`, and writes `src/lib/server/cms/schema.generated.ts`.
4. Add the script `"cms:generate": "bun --env-file=.env scripts/cms-generate.ts"`.
5. Run `bun run cms:generate` after each blueprint change. Never edit the generated file.
6. Keep CMS code in `src/lib/server/cms/`. Map gqty results to plain objects there.

Prerender all CMS pages. The deployed Worker then does not need the CMS values.
A catch-all `[...path]` route lists the page URLs in its `entries` export.
The dev server shows drafts. Builds publish only published entries.

## 4. Container layout

The image has three stages in one `Dockerfile`:

| Stage      | Base image           | Job                                                     |
| ---------- | -------------------- | ------------------------------------------------------- |
| `frontend` | `node:24-alpine`     | Build the control panel Vite assets into `public/build` |
| `app`      | `php:8.5-fpm-alpine` | Install Composer packages and run PHP-FPM on port 9000  |
| `web`      | `caddy:2-alpine`     | Serve `public/` and send PHP requests to `cms-app:9000` |

`compose.yaml` runs `cms-app` and `cms-web`. Keep `storage` and `users` in named volumes.
Mount `storage` read-only into `cms-web`.

Required details:

- PHP 8.5 includes OPcache. Do not install it as an extension.
- Copy the complete `public` tree into the Caddy image, after `vendor:publish --tag=statamic-cp`.
- Use `docker/start.sh` as the entrypoint. It stops when `APP_KEY` is empty, then clears caches, links storage, and runs `php please stache:refresh`. The command `php please statamic:stache:refresh` fails, and the first deploy fails with it.
- Set `clear_env = no` in the PHP-FPM pool. PHP then sees the container environment.
- In `bootstrap/app.php`, call `$middleware->trustProxies(at: '*')`. Statamic then builds `https://` URLs behind Dokploy.
- In the Caddyfile, send `X-Robots-Tag: noindex` on every path except `/assets/*`. Only the web app must appear in search.
- Exclude `.env*`, `vendor`, `node_modules`, `storage`, and `public/build` in `.dockerignore`.

## 5. Choose who owns content

Git owns `content/` and `public/assets/` by default. Do not mount a volume on them.
A volume hides the content and assets in the new image. Use `php please stache:refresh`, not `stache:warm`.
Edit content in Git only. The next deploy deletes control panel edits on the server.
For the other model, see [Choose a Statamic persistence model](../../operations/statamic-infisical-dokploy.md#choose-a-statamic-persistence-model).

## 6. Make the first production user

Use one address for each site, for example `me+<site>@example.com`. Do not use a personal address.
A new production CMS has no user. One script makes the user and sets the password, so that no person or agent sees the password.
The same script sets a new password for a user that exists.

1. After the first deploy, check that 1Password has no item with this title. Then make the password. Print only the item ID:

   ```sh
   op item create --category login --vault <vault> --title "<site> CMS" \
     --generate-password=letters,digits,symbols,32 username=me+<site>@example.com \
     --format json | jq -r .id
   ```

2. Find the PHP container of this CMS on the server:

   ```sh
   ssh root@<server-ip> docker ps --format '{{.Names}}' | grep -i '<site>'
   ```

   If there is no `cms-app` container for the site, or more than one, stop.

3. Copy a small PHP script into the PHP container (`docker cp`). It boots Laravel and reads the password from stdin. It makes the user when the user does not exist. Then it saves the password:

   ```php
   <?php
   require __DIR__.'/vendor/autoload.php';
   $app = require __DIR__.'/bootstrap/app.php';
   $app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();
   $p = rtrim(stream_get_contents(STDIN), "\n");
   if ($p === '') {
       fwrite(STDERR, "empty password\n");
       exit(1);
   }
   $email = 'me+<site>@example.com';
   $user = Statamic\Facades\User::findByEmail($email)
       ?? Statamic\Facades\User::make()->email($email)->data(['name' => '<name>'])->makeSuper();
   $user->password($p)->save();
   echo "ok\n";
   ```

   The script stops on an empty password: when `op read` fails, the pipe is empty.
   The script prints only `ok` or an error. It never prints the password.
   `makeSuper()` gives the user all rights. Remove it for a user with a role.
   Not tested as written on 2026-12-02: this script. A script of the same shape worked on 2026-12-01. Test it on a local CMS first.

4. Send the password over SSH into the container. Use the item ID in the reference, not the title:

   ```sh
   op read "op://<vault>/<item-id>/password" \
     | ssh root@<server-ip> docker exec -i <cms-app-container> php /var/www/html/set-password.php
   ```

5. Check it the same way. Use a second script that reads the password from stdin and prints only two values: `Hash::check($p, $user->password())` and `$user->isSuper()`. Expected result: `true` and `true`.
6. Delete both scripts from the container. Check that they are gone.
7. List the file names in `users/` in the container (names only). Expected result: one file for the new user.
8. From outside, check that `https://cms.example.com/cp/auth/login` returns 200. Do not log in from an agent session.

Rules:

- Never put the password in a script, in a command argument, or in a file. Send it only through stdin.
- Do not print the container environment (`docker inspect`, `env`). It holds the secrets of the service.
- With `STATAMIC_PRO_ENABLED=true` and no licence key, the control panel shows a licence alert only after login. Decide on the licence before the first login.

A named volume holds `users/`, so a redeploy keeps the user.

## Verify

1. Open `https://example-cms.test/cp` and log in.
2. Run `bun run cms:generate` in `web/`. Expected result: the script writes the schema file.
3. Run `bun run build` in `web/`. Expected result: the build prerenders the CMS pages.
