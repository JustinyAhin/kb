# Statamic on Dokploy: Infisical variant

Checked: 2026-12-03 against `infisical` CLI 0.43.110 (`--help` only). The entrypoint below is not tested.

Use this variant when the Statamic CMS must load its runtime values from Infisical.
Dokploy then holds only the credentials that start Infisical. The application secrets stay in Infisical.
[Statamic on Dokploy](statamic-dokploy.md) owns the rest: the project, the domain, the deploy checks, and the deploy hook.
[Statamic as a headless CMS](../stacks/statamic/headless-cms.md#4-container-image) owns the image.
This doc has only the parts that are different.

```text
Dokploy Compose environment
  -> Universal Auth client ID and client secret
  -> the PHP container logs in to Infisical
  -> infisical run injects the selected environment and path
  -> Statamic start script and PHP-FPM
```

Do not give the Caddy container the bootstrap values. It needs only the built `public` tree.

## 1. Configure Infisical

1. Check the existing organization machine identities and their project grants.
2. Use an identity whose grants match the CMS. If the access needs are different, create a new identity with **No Access** at organization level.
3. Add the identity to the project with a read-only role. Limit it to production and the CMS folder when the plan permits it.
4. Turn on Universal Auth. Get the client ID and client secret from their protected store, or create a client secret. The client ID is not the machine identity ID.
5. Optional, paid: limit the client secret and the access tokens to the server IP as a `/32`.
6. Store the client ID and secret in the password manager, apart from the Dokploy API key.

Make a folder such as `prod:/cms`. Put the same names in it as in [Set the Environment](statamic-dokploy.md#4-set-the-environment), except `CF_DEPLOY_HOOK_URL`.
Add mail, database, storage, licence, and provider values when the app uses them.
Keep `APP_KEY` the same across deploys. Do not make a new key in a running or new production container.

## 2. Install the CLI in the PHP image

The old Cloudsmith package repository stopped serving the CLI on 2026-09-16.
Use the [installation guide](https://infisical.com/docs/cli/install) or an official release archive.
For Alpine, get the version and the checksum for each architecture from the [CLI releases](https://github.com/Infisical/cli/releases). Pin them in the build configuration.

```dockerfile
ARG TARGETARCH
ARG INFISICAL_CLI_VERSION
ARG INFISICAL_CLI_SHA256

RUN apk add --no-cache curl \
    && test -n "$INFISICAL_CLI_VERSION" \
    && test -n "$INFISICAL_CLI_SHA256" \
    && curl -fsSL "https://github.com/Infisical/cli/releases/download/v${INFISICAL_CLI_VERSION}/cli_${INFISICAL_CLI_VERSION}_linux_${TARGETARCH}.tar.gz" \
        -o /tmp/infisical.tar.gz \
    && printf '%s  /tmp/infisical.tar.gz\n' "$INFISICAL_CLI_SHA256" | sha256sum -c - \
    && tar -xzf /tmp/infisical.tar.gz -C /usr/local/bin infisical \
    && chmod 755 /usr/local/bin/infisical \
    && rm /tmp/infisical.tar.gz

ENV INFISICAL_DISABLE_UPDATE_CHECK=true
```

## 3. Log in at container start

The entrypoint stops when a bootstrap value is missing.
It logs in with the native `INFISICAL_UNIVERSAL_AUTH_CLIENT_ID` and `INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET` variables.
Then the secret is not in the process arguments, where `ps` can show it.
It removes the credentials, fetches the values, and starts the Statamic start script.

```sh
#!/bin/sh
set -eu

: "${INFISICAL_UNIVERSAL_AUTH_CLIENT_ID:?INFISICAL_UNIVERSAL_AUTH_CLIENT_ID must be set}"
: "${INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET:?INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET must be set}"
: "${INFISICAL_PROJECT_ID:?INFISICAL_PROJECT_ID must be set}"

INFISICAL_ENVIRONMENT="${INFISICAL_ENVIRONMENT:-prod}"
INFISICAL_SECRET_PATH="${INFISICAL_SECRET_PATH:-/cms}"
INFISICAL_DOMAIN="${INFISICAL_DOMAIN:-https://app.infisical.com/api}"
export INFISICAL_DOMAIN

INFISICAL_TOKEN="$(infisical login --method=universal-auth --plain --silent)"
: "${INFISICAL_TOKEN:?Infisical authentication returned no token}"
export INFISICAL_TOKEN

unset INFISICAL_UNIVERSAL_AUTH_CLIENT_ID INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET

exec infisical run \
    --projectId="$INFISICAL_PROJECT_ID" \
    --env="$INFISICAL_ENVIRONMENT" \
    --path="$INFISICAL_SECRET_PATH" \
    --silent \
    -- \
    env -u INFISICAL_TOKEN \
    /var/www/html/docker-start.sh "$@"
```

- Replace `/var/www/html/docker-start.sh` with the project's Statamic start script ([`docker/start.sh`](../stacks/statamic/headless-cms.md#dockerstartsh)).
- Do not use `--client-id=` or `--client-secret=`. They put the credentials in the process arguments.
- `https://app.infisical.com/api` is the CLI default for US Cloud. Change it for another region or a self-hosted instance.
- Keep shell tracing off.

## 4. Map only the bootstrap values in Compose

Name each Dokploy variable. Do not load the whole `.env` into `cms-app`:

```yaml
services:
  cms-app:
    environment:
      INFISICAL_UNIVERSAL_AUTH_CLIENT_ID: ${INFISICAL_UNIVERSAL_AUTH_CLIENT_ID}
      INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET: ${INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET}
      INFISICAL_PROJECT_ID: ${INFISICAL_PROJECT_ID}
      INFISICAL_ENVIRONMENT: ${INFISICAL_ENVIRONMENT:-prod}
      INFISICAL_SECRET_PATH: ${INFISICAL_SECRET_PATH:-/cms}
      INFISICAL_DOMAIN: ${INFISICAL_DOMAIN:-https://app.infisical.com/api}
```

Set these in the Dokploy service Environment:

```text
INFISICAL_UNIVERSAL_AUTH_CLIENT_ID=<universal-auth-client-id>
INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET=<universal-auth-client-secret>
INFISICAL_PROJECT_ID=<infisical-project-id>
INFISICAL_ENVIRONMENT=prod
INFISICAL_SECRET_PATH=/cms
INFISICAL_DOMAIN=https://app.infisical.com/api
CMS_PUBLIC_URL=https://cms.example.com
CF_DEPLOY_HOOK_URL=
```

- Do not put `APP_KEY`, GraphQL tokens, or provider credentials in Dokploy.
- Dokploy writes this Environment to a file beside the Compose file. The bootstrap credentials are as safe as Dokploy and its backups.
- The deploy hook container does not log in to Infisical. Keep `CF_DEPLOY_HOOK_URL` and `CMS_PUBLIC_URL` in Dokploy. See [the deploy hook](statamic-dokploy.md#7-start-a-web-build-after-each-cms-deploy).
- An older deployment can use the names `INFISICAL_CLIENT_ID` and `INFISICAL_CLIENT_SECRET`. Rename them in Dokploy when you deploy this entrypoint.
- The token service of an agent runner does not give these values to the CMS container. Set them on the CMS service.

## 5. Move an existing deployment to Infisical

1. Copy the production values into the Infisical folder. Keep the same `APP_KEY` and GraphQL token.
2. Check that the identity can read the folder. Print names only.
3. Add the bootstrap values in **CMS → Environment**. Save.
4. Deploy the new image and Compose file.
5. Do the [deploy checks](statamic-dokploy.md#6-check-the-deploy) and the checks below.
6. Remove the old application values from Dokploy. Deploy again. Do the checks again.

A save of the Environment does not replace running containers. Keep the named volumes.
If the start fails, restore the previous image and its Environment.
For a Cloudflare frontend, see [Worker sync and build setup](environment-variables-with-infisical.md#cloudflare-workers-and-hosted-builds).

## 6. Checks for this variant

Do these checks in addition to the [deploy checks](statamic-dokploy.md#6-check-the-deploy). Print no secret value.

1. Log in with the machine identity. List the secret names in the project, environment, and path.
2. Deploy with a missing bootstrap value. The PHP service must stop, not start with an empty configuration.
3. Open the control panel. Test login, redirects, and passkey endpoints for errors with the forwarded scheme.

A change in Infisical does not change a running PHP process. Restart or redeploy the PHP service.

## 7. Rotate the Universal Auth credentials

1. Make a new client secret. Do not revoke the active one.
2. Update `INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET` in Dokploy.
3. Redeploy. Do the login and application checks.
4. Revoke the old client secret.

This order keeps the CMS available during the rotation.

## References

- [Infisical Universal Auth](https://infisical.com/docs/documentation/platform/identities/universal-auth)
- [Infisical CLI reference](https://infisical.com/docs/cli/reference)
- [Dokploy Docker Compose environment](https://docs.dokploy.com/docs/core/docker-compose#environment)
