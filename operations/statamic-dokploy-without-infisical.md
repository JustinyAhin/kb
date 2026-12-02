# Statamic on Dokploy without Infisical

Use this runbook when a containerized Statamic CMS runs on Dokploy and its secrets are only in the Dokploy service Environment.
No secret manager is in the path: not Infisical, and no password manager item for the app secrets.
For the same CMS with Infisical, use [Statamic with Infisical on Dokploy](statamic-infisical-dokploy.md).
For Dokploy itself, use [Deploy an app to Dokploy](dokploy-deploy.md). For the CMS, use [Statamic as a headless CMS](../stacks/statamic/headless-cms.md).

## When to use it

| Use this model when                                         | Use Infisical when                                   |
| ----------------------------------------------------------- | ---------------------------------------------------- |
| The CMS has 2 or 3 secrets and one server                   | Many services or servers read the same secrets       |
| No person must read the secrets (an agent makes them blind) | People must read or change the values frequently     |
| You accept that Dokploy and its backups hold the values     | The values must not be in Dokploy or in its backups  |

Dokploy writes the service Environment to a `.env` file beside the Compose file on the server.
The secrets are as safe as the Dokploy installation and its backups.

## 1. Container files

Keep these files in the CMS folder, for example `example-cms/`:

| File                  | Job                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------- |
| `Dockerfile`          | Three stages: `frontend`, `app` (PHP-FPM), `web` (Caddy). See the headless CMS runbook |
| `compose.yaml`        | Services `cms-app`, `cms-web` and `web-deploy-hook`                                   |
| `Caddyfile`           | Serves `public/`, sends PHP to `cms-app:9000`, sets the headers                       |
| `docker/start.sh`     | Entrypoint of `cms-app`. Stops when a secret is missing                               |
| `docker/php-fpm.conf` | `clear_env = no`, so that PHP sees the container environment                          |
| `.dockerignore`       | Excludes `.env*`, `vendor`, `node_modules`, `storage` caches and `public/build`       |

### `docker/start.sh`

The script stops when `APP_KEY` is empty. It also stops when GraphQL is on and the token is empty.
Without this, a deploy with a missed Environment save starts a CMS with a public GraphQL API.

```sh
#!/bin/sh
set -eu

: "${APP_KEY:?APP_KEY must be set}"
if [ "${STATAMIC_GRAPHQL_ENABLED:-false}" = "true" ] && [ -z "${STATAMIC_GRAPHQL_AUTH_TOKEN:-}" ]; then
    echo "STATAMIC_GRAPHQL_AUTH_TOKEN must be set when GraphQL is on." >&2
    exit 1
fi

mkdir -p storage/framework/cache/data storage/framework/sessions storage/framework/views storage/logs

php artisan optimize:clear
php artisan storage:link --force
php please stache:refresh

exec "$@"
```

### `compose.yaml`

Dokploy writes the service Environment to `.env` beside this file. Compose reads that file for the `${...}` values.
Each name that the app reads must be in `cms-app.environment`. A value that is only in the Dokploy Environment does not reach the app.

```yaml
services:
  cms-app:
    build:
      context: .
      target: app
    restart: unless-stopped
    environment:
      APP_NAME: ${APP_NAME:-Example CMS}
      APP_ENV: ${APP_ENV:-production}
      APP_KEY: ${APP_KEY}
      APP_DEBUG: ${APP_DEBUG:-false}
      APP_URL: ${APP_URL}
      LOG_CHANNEL: ${LOG_CHANNEL:-stderr}
      LOG_LEVEL: ${LOG_LEVEL:-warning}
      DB_CONNECTION: ${DB_CONNECTION:-sqlite}
      SESSION_DRIVER: ${SESSION_DRIVER:-file}
      CACHE_STORE: ${CACHE_STORE:-file}
      QUEUE_CONNECTION: ${QUEUE_CONNECTION:-sync}
      FILESYSTEM_DISK: ${FILESYSTEM_DISK:-local}
      STATAMIC_PRO_ENABLED: ${STATAMIC_PRO_ENABLED:-false}
      STATAMIC_LICENSE_KEY: ${STATAMIC_LICENSE_KEY:-}
      STATAMIC_STACHE_WATCHER: ${STATAMIC_STACHE_WATCHER:-false}
      STATAMIC_GRAPHQL_ENABLED: ${STATAMIC_GRAPHQL_ENABLED:-false}
      STATAMIC_GRAPHQL_AUTH_TOKEN: ${STATAMIC_GRAPHQL_AUTH_TOKEN:-}
      STATAMIC_API_ENABLED: ${STATAMIC_API_ENABLED:-false}
      STATAMIC_GIT_ENABLED: ${STATAMIC_GIT_ENABLED:-false}
      DEBUGBAR_ENABLED: ${DEBUGBAR_ENABLED:-false}
    # Git owns content/ and public/assets/, so they have no volume: a volume would hide the content of a new image.
    volumes:
      - storage:/var/www/html/storage
      - users:/var/www/html/users
    networks:
      - internal

  cms-web:
    build:
      context: .
      target: web
    restart: unless-stopped
    depends_on:
      - cms-app
    volumes:
      - storage:/var/www/html/storage:ro
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/up"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 20s
    networks:
      - internal
      - dokploy-network

volumes:
  storage:
  users:

networks:
  internal:
  dokploy-network:
    external: true
```

The `web-deploy-hook` service is in step 7.

### `Caddyfile`

Only the web app must appear in search. The pictures in `/assets/` show on the web app, so they have no `noindex` header.

```caddyfile
:80 {
	root * /var/www/html/public
	encode zstd gzip

	@notAssets not path /assets/*
	header @notAssets X-Robots-Tag "noindex, nofollow"

	@static path /build/* /vendor/* /assets/*
	header @static Cache-Control "public, max-age=31536000, immutable"

	php_fastcgi cms-app:9000 {
		root /var/www/html/public
		trusted_proxies private_ranges
	}

	file_server
}
```

### Build test

Build the image locally with Docker and start it one time with test values, if the machine has Docker.
If the machine cannot run Docker, the first Dokploy deploy is the build test. Read its log through `grep` or `jq`, not raw.

## 2. Read the API key without printing it

Store the Dokploy API key in a password manager. Send it to `curl` as a header from stdin. Do not put it on the command line or in a shell variable that a tool can print.

```sh
op read "op://<vault>/<item-id>/credential" | sed 's/^/x-api-key: /' \
  | curl -fsS -H @- "https://dokploy.example.com/api/compose.one?composeId=<compose-id>" \
  | jq '{name, composeStatus}'
```

- Look at the field labels of the item first, not at the values. The field name can be different from `credential`.
- Use the item ID in the reference, not the title.
- Dokploy API responses hold the whole service Environment, some values also in base64. Never print a raw response. Filter each response with `jq` to named fields.

## 3. Make the project and the Compose service

Read the OpenAPI document at `/api/settings.getOpenApiDocument` for the exact calls and bodies of your Dokploy version.
When a second service on the same server is the reference, read its setup first, filtered with `jq` to named fields (provider, GitHub connection ID). Do not read its Environment.

1. Create one project.
2. Create one Compose service in it, from the GitHub provider:

   | Setting      | Value                       |
   | ------------ | --------------------------- |
   | Repository   | The site repository         |
   | Branch       | `main`                      |
   | Compose path | `./example-cms/compose.yaml` |
   | Watch path   | `example-cms/**` (no leading slash) |
   | Autodeploy   | On                          |

3. If the GitHub provider of Dokploy has no access to a new private repository, stop. The repository owner must give the Dokploy GitHub app access to it.
4. Write down the project ID, the environment ID and the Compose service ID. IDs are not secrets.

Rules for an agent that does this:

- Touch only the new project and its one service. Do not read the Environment of another service.
- Delete nothing. If a wrong resource was created, stop and report it.

## 4. Set the Environment

Names to set on the service:

```text
APP_NAME
APP_ENV=production
APP_KEY
APP_DEBUG=false
APP_URL=https://cms.example.com
LOG_CHANNEL
LOG_LEVEL
DB_CONNECTION
SESSION_DRIVER
CACHE_STORE
QUEUE_CONNECTION
FILESYSTEM_DISK
STATAMIC_PRO_ENABLED=true
STATAMIC_STACHE_WATCHER=false
STATAMIC_GRAPHQL_ENABLED=true
STATAMIC_GRAPHQL_AUTH_TOKEN
STATAMIC_API_ENABLED
STATAMIC_GIT_ENABLED
DEBUGBAR_ENABLED=false
CF_DEPLOY_HOOK_URL
```

`APP_KEY` and `STATAMIC_GRAPHQL_AUTH_TOKEN` are the secrets. Leave `CF_DEPLOY_HOOK_URL` empty until step 7.

Make each secret inside the command that sends it. Then no value is printed, written to a file, or kept in a session transcript.
In the run of 2026-12-01, the first save used `compose.saveEnvironment`, and a later change used `compose.update` with `composeId` and `env`. Check both calls in the OpenAPI document.

Not tested as written on 2026-12-02: the Dokploy API bodies in this runbook. They were not sent. They come from worker reports.

Pattern. The shell form is tested (the header comes from stdin, the body from `jq`, the values from the environment). It was not run against Dokploy, so check the call and its body in the OpenAPI document first:

```sh
op read "op://<vault>/<item-id>/credential" | sed 's/^/x-api-key: /' \
  | APP_KEY="base64:$(openssl rand -base64 32)" GQL_TOKEN="$(openssl rand -hex 48)" \
    bash -c 'curl -sS --fail-with-body -H @- -H "Content-Type: application/json" \
      -d @<(jq -n --arg id "<compose-id>" "{composeId: \$id, env: ([
        \"APP_NAME=Example CMS\", \"APP_ENV=production\", \"APP_DEBUG=false\",
        \"APP_URL=https://cms.example.com\",
        \"STATAMIC_PRO_ENABLED=true\", \"STATAMIC_GRAPHQL_ENABLED=true\", \"STATAMIC_STACHE_WATCHER=false\",
        \"APP_KEY=\(env.APP_KEY)\", \"STATAMIC_GRAPHQL_AUTH_TOKEN=\(env.GQL_TOKEN)\"
      ] | join(\"\n\"))}") \
      "https://dokploy.example.com/api/compose.update"' \
  | jq '{composeId, name}'
```

- `openssl rand -base64 32` with the prefix `base64:` is the Laravel key format (32 random bytes). `openssl rand -hex 48` is a 48-byte token.
- The values go to `jq` through the environment of one command, not through its arguments.
- After the call, check only that the two names are there. Do not print their values. This form is correct when the response holds the Environment as text in `.env`:

  ```sh
  op read "op://<vault>/<item-id>/credential" | sed 's/^/x-api-key: /' \
    | curl -fsS -H @- "https://dokploy.example.com/api/compose.one?composeId=<compose-id>" \
    | jq -r '.env' | cut -d= -f1 | sort
  ```

- `compose.update` with `env` replaces the whole Environment. To add one line later, read the current value and send it back with the new line, inside one command.
- Saving the Environment does not restart the containers. Deploy again after each change.
- To change the GraphQL token, make a new one the same way, then deploy. If a frontend build keeps a copy of the token, change it there too.
- Do not change `APP_KEY` after the first deploy.

## 5. DNS and the domain

1. Make an A record for the CMS host to the server IP, proxied by Cloudflare: `cms.example.com A <server-ip>`. Do not make a CNAME to the server hostname.
   When a second CMS on the same server is the reference, read its record first. If its type, target or proxy setting is different from what you expect, stop.
2. Attach the host to the Caddy service with `POST /api/domain.create` (see [Dokploy API](dokploy-deploy.md#dokploy-api)): service `cms-web`, port `80`, HTTPS, `letsencrypt`.
3. Deploy.

On a zone with the SSL mode "Full (strict)", the new host returns Cloudflare error 526 until Traefik has its Let's Encrypt certificate.
In the run of 2026-12-01 this took about 2 minutes. Wait, then check again. Do not change settings to fix it.

## 6. Check the deploy

| Check                                                   | Expected result                          |
| ------------------------------------------------------- | ---------------------------------------- |
| `curl -sI https://cms.example.com/up`                   | 200, with a valid certificate            |
| `curl -sI https://cms.example.com/assets/<file>.webp`   | 200, `image/webp`, no `X-Robots-Tag`     |
| `curl -sI https://cms.example.com/`                     | `X-Robots-Tag: noindex, nofollow`        |
| `curl -s -o /dev/null -w '%{http_code}' -X POST https://cms.example.com/graphql` | 401 (no token)  |

Then:

- Make the first control panel user: [headless CMS runbook, part 6](../stacks/statamic/headless-cms.md#6-make-the-first-production-user).
- With `STATAMIC_PRO_ENABLED=true` and no licence key, the container log and the login page say nothing about the licence. The control panel shows a licence alert only after login. Decide on the licence before the first login.
- Git owns `content/` and `public/assets/`. Control panel edits on the server are lost on the next deploy.
- When the frontend shows pictures from the CMS host, a new picture needs the CMS deploy before the frontend deploy. Else the page shows a broken picture until the CMS deploy is done.

## 7. Start a web build after each CMS deploy

A frontend that prerenders from the CMS must rebuild after each CMS deploy.
Add the one-shot `web-deploy-hook` service from [Start a prerendered frontend build after each CMS deploy](statamic-infisical-dokploy.md#start-a-prerendered-frontend-build-after-each-cms-deploy) to `compose.yaml`.
This variant takes the CMS address from `APP_URL`, so the file has no host name in it:

```yaml
  web-deploy-hook:
    image: curlimages/curl:8.17.0
    restart: "no"
    depends_on:
      cms-web:
        condition: service_healthy
    env_file:
      - .env
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        if [ -z "$$CF_DEPLOY_HOOK_URL" ]; then echo "CF_DEPLOY_HOOK_URL is empty. No web build."; exit 0; fi
        cms_url="$${CMS_PUBLIC_URL:-$$APP_URL}"
        if [ -z "$$cms_url" ]; then echo "CMS_PUBLIC_URL and APP_URL are empty. No web build."; exit 1; fi
        for attempt in $$(seq 1 30); do
          if curl -fsS -o /dev/null "$$cms_url/up"; then
            curl -fsS -X POST "$$CF_DEPLOY_HOOK_URL" -o /dev/null && echo "Web build started." && exit 0
          fi
          sleep 5
        done
        echo "The public CMS did not answer. No web build."
        exit 1
    networks:
      - internal
```

The hook URL starts a build with no other authentication. Treat it as a secret:

1. Make the deploy hook in the Cloudflare dashboard (**Settings → Builds → Deploy Hooks**). Copy its URL to the clipboard in the dashboard.
2. Send it to Dokploy from the clipboard, inside the pipe of the API call (`pbpaste` on macOS). Read the current Environment and send it back with the line `CF_DEPLOY_HOOK_URL=<value>` added, all inside one command.
3. Clear the clipboard: `pbcopy < /dev/null`.
4. Check only that the name `CF_DEPLOY_HOOK_URL` is in the Environment.
5. Deploy the CMS. Confirm in Cloudflare that a web build started.

An empty `CF_DEPLOY_HOOK_URL` skips the build, so the service is safe before the hook exists.
The Builds settings page shows the hook URL in clear text. An agent must not read the text of that section.

## Troubleshooting

| Symptom                                              | Cause and fix                                                                                         |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `cms-app` exits at start with "APP_KEY must be set"  | The Environment was not saved before the deploy, or the name is not in `compose.yaml`. Save, deploy.  |
| Cloudflare 526 right after the first deploy          | Strict SSL, and the certificate is not ready. Wait about 2 minutes.                                   |
| A value is in the Environment but the app has no value | The name is not under `cms-app.environment` in `compose.yaml`.                                      |
| A new picture returns 404 on the CMS host            | The CMS deploy that has it is not done. Wait for it before you deploy the frontend.                   |
| The first deploy fails at the image build            | No local Docker build was possible before. Read the deploy log through `grep`, fix, push.             |
| The CMS deploys but no web build starts              | `CF_DEPLOY_HOOK_URL` is empty, or the public CMS did not answer on `/up`. Read the hook container log. |
