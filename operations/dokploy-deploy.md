# Deploy an app to Dokploy

Use this runbook to deploy a Compose app or a ready-made image to Dokploy.
For a Statamic CMS, also use [Statamic on Dokploy](statamic-dokploy.md).
For volumes and private services, see [Dokploy volume backups](dokploy-volume-backups.md) and [Dokploy private services](dokploy-private-services.md).

## Choose a deploy model

| Model            | Use it when                                                                |
| ---------------- | -------------------------------------------------------------------------- |
| Compose from Git | Dokploy builds the image from the repository on each push                  |
| CI image         | GitHub Actions builds and tests the image, then tells Dokploy to deploy it |
| Ready-made image | You run a public image, such as a tool, without your own code              |

## Compose from Git

1. In the project, select **Create Service → Compose**.
2. Select the GitHub provider, the repository, and the branch.
3. Set the Compose path, for example `example-cms/compose.yaml`.
4. Set **Watch paths** without a leading slash, for example `example-cms/**`.
5. Open the service **Environment** tab. Add the values. Select **Save**.
6. Open **Domains**. Attach the host to the web service, for example `cms-web`, on container port `80`.
7. Turn on HTTPS and select the `letsencrypt` certificate resolver.
8. On **General**, select **Deploy**.
9. Keep **Autodeploy** on.

Expected result: the host answers over HTTPS with a valid certificate, and each push to a watched path deploys.

- A watch path with a leading slash never matches. GitHub sends paths without it. After you fix the path, redeliver the webhook in GitHub to test.
- Dokploy before v0.30.0 compares the watch paths only with the modified files of a push. A push that only adds, deletes, or renames files starts no deploy. A new CMS entry is such a push. Fix: [upgrade Dokploy](#upgrade-dokploy) to v0.30.0 or later. Workaround: empty the watch paths, or start the deploy through the API.
- Put values on the service **Environment** tab, not the project shared environment. Save before you deploy. A missed save gives "dependency failed to start".
- Saving the environment does not restart containers. Deploy again.
- Traefik can show its default certificate for a short time after you add a domain. Wait, then check again.

## CI image

GitHub Actions builds the image and pushes it to GHCR with the tags `:main` and `:<short-sha>`.
Then the workflow calls the Dokploy API to deploy that tag.

1. In Dokploy, turn **Autodeploy** off. Otherwise Dokploy can pull the old image before CI pushes the new one.
2. In `compose.yaml`, read the image from a variable, for example `image: ghcr.io/example/app:${APP_IMAGE_TAG}`.
3. In the workflow, set the image variable with `POST /api/compose.update`.
4. Then call `POST /api/compose.redeploy` with the `composeId`.
5. Send the key in the `x-api-key` header. Use `curl --fail-with-body`.

Rollback: set the image variable to a known good SHA tag, then redeploy.

When Autodeploy is off, the old `/api/deploy/compose/<token>` webhook fails with "Automatic deployments are disabled for this compose".
If you deploy a moving tag such as `:main`, add `pull_policy: always` to the service. Otherwise Dokploy can show "Done" and run the old local image.

## Ready-made image

1. Select **Create Service → Application**.
2. Set **Provider** to **Docker** and enter the image name.
3. Add the domain with the container port.
4. Add named volumes under **Advanced → Volumes**. Without them, each redeploy deletes the data.
5. Deploy.

## Dokploy API access

This is the one procedure for the Dokploy API key. Other kb docs link here.

1. Create a key at **Settings → Profile → API/CLI**.
2. Store it in 1Password as an API Credential item. See [1Password conventions](1password-conventions.md).
3. Look at the field labels of the item, not at the values. The field name can be different from `credential`.
4. Use the item ID in the `op://` reference, not the title.

Send the key to `curl` as a header from stdin.
Do not `export` it, put it in a shell variable, or put it on the command line. Then it is not in the shell history or in `ps`.

```sh
dokploy_api() {
  op read "op://<vault>/<item-id>/credential" | sed 's/^/x-api-key: /' \
    | curl -fsS -H @- "$@"
}

DOKPLOY_URL="https://dokploy.example.com"
dokploy_api "$DOKPLOY_URL/api/compose.one?composeId=<compose-id>" | jq '{name, composeStatus}'
```

- The function holds the reference, not the key. Each call reads the key again.
- `-f` makes `curl` fail on an HTTP error. Do not use `curl -s` alone: it hides the error.
- For a POST with a body that is not secret, add `-X POST -H 'content-type: application/json' -d '<json>'`.
- For a body that holds a secret, build it with `jq` from the environment of one command. See [Set the Environment](statamic-dokploy.md#4-set-the-environment).
- Filter each response with `jq`. See [Read logs and API output safely](#read-logs-and-api-output-safely).
- Read the OpenAPI document at `/api/settings.getOpenApiDocument` for the calls and bodies of your Dokploy version.

The Dokploy CLI 0.30 has commands for most of these calls, for example `dokploy compose save-environment`, `dokploy compose redeploy`, `dokploy postgres save-external-port`, and `dokploy volume-backups list`.
Not tested: the CLI as a replacement for the `curl` calls.
`dokploy auth --token <token>` and `--env <value>` take secrets as arguments. Then `ps` and the shell history can show them.

### Add a Compose domain

Use `POST /api/domain.create`:

```json
{
  "host": "cms.example.com",
  "path": "/",
  "port": 80,
  "https": true,
  "certificateType": "letsencrypt",
  "composeId": "<compose-id>",
  "serviceName": "cms-web",
  "domainType": "compose"
}
```

## Read logs and API output safely

Dokploy logs (`docker service logs dokploy`) and API responses contain the service environment. Some values are also in base64 text.
Never print raw logs or raw API responses in an agent session.
Filter to named fields with `jq`, or to matching words with `grep -o`:

```sh
dokploy_api "$DOKPLOY_URL/api/compose.one?composeId=<compose-id>" | jq '{name, composeStatus}'
docker service logs dokploy --since 10m 2>&1 | grep -o 'Deployment [a-z]*'
```

## Upgrade Dokploy

This method worked for an upgrade across two minor versions.
The dashboard was down for about 1 minute. No app container restarted.
In update mode, the script only pulls the image and runs `docker service update --image`. The new container runs the database migrations at start.

1. Check each domain on the server. Record the HTTP status of each.
2. Back up the Dokploy database:

   ```sh
   docker exec <dokploy-postgres-container> pg_dump -Fc -U dokploy dokploy > dokploy-db.dump
   ```

3. Copy the Traefik config: `tar -czf etc-dokploy-traefik.tar.gz /etc/dokploy/traefik`.
4. Record the current image digest for a rollback:

   ```sh
   docker service inspect dokploy --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}' > dokploy-image-before.txt
   ```

5. Download the `install.sh` of the target release. Check its checksum. Run it in update mode with the version pinned:

   ```sh
   DOKPLOY_VERSION=<version> sh install.sh update
   ```

6. Check each domain again. Compare the statuses with step 1.

The migrations have no down step. A rollback must also restore the database:

1. `docker service scale dokploy=0`
2. `docker exec -i <dokploy-postgres-container> pg_restore -U dokploy -d dokploy --clean --if-exists < dokploy-db.dump`
3. `docker service update --image <recorded image@digest> dokploy`, then `docker service scale dokploy=1`.

The backup holds secrets, for example the database and `acme.json`. Delete it when you no longer need a rollback.

## Troubleshooting

| Symptom                                   | Cause and fix                                                                                                                               |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Push does not deploy                      | The watch path has a leading slash, or Autodeploy is off. Fix it, then redeliver the webhook.                                               |
| Push that adds a file does not deploy     | Dokploy before v0.30.0 checks only modified files against watch paths. Upgrade Dokploy.                                                     |
| "Done" but the old version runs           | A moving tag used the local image. Add `pull_policy: always` or deploy SHA tags.                                                            |
| "dependency failed to start"              | A value is missing on the service Environment tab, or it was not saved before the deploy.                                                   |
| Build fails with `denied: denied` on GHCR | The saved registry token expired. Make a classic PAT with `write:packages`. Update **Settings → Registry**, select **Test**, then redeploy. |
| Nixpacks build fails on Node              | Nixpacks defaults to an old Node version. Set `engines.node` in `package.json`, for example `22`.                                           |
| New content in the image does not show    | A volume is mounted over that folder. Remove the mount when Git owns the content.                                                           |
