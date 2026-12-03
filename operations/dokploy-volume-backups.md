# Dokploy volume backups

Use this runbook when a service keeps its state in Docker named volumes, not in a managed database.
Examples: SQLite, a flat-file CMS, uploaded assets.
The **Backups** tab makes SQL dumps of managed databases only. **Volume Backups** is a different tab and a different API.

Dokploy backs up named volumes only. It cannot back up bind mounts. A service that needs backups must use named volumes.

## Prerequisites

- An S3-compatible destination under **Settings → Destinations**. Select **Test** until it passes.
- For Cloudflare R2: region `auto`, endpoint `https://<account-id>.r2.cloudflarestorage.com`, and an **Object Read & Write** token for the one bucket.
- The token needs object access only, not admin access. Backups write and restores read. Neither creates or deletes buckets.
- A token with a TTL stops the backups with no error when it expires. Use a token with no expiry, and revoke it when you no longer need it.
- The API key and the `dokploy_api` function from [Dokploy API access](dokploy-deploy.md#dokploy-api-access).

## API or CLI

The API returns no schema. The CLI help shows the field names:

```bash
dokploy volume-backups create --help
```

`dokploy volume-backups list` returned HTTP 400 on an older CLI, when the same API call worked.
The CLI 0.30 has `create`, `delete`, `list`, `one`, `run-manually`, and `update`.
Not tested: the CLI 0.30 calls. Use the API until a test passes.

## Find the IDs

A backup belongs to a service and a destination. Find the 3 IDs first.

```bash
dokploy_api "$DOKPLOY_URL/api/project.all" \
  | jq -r '.[] | "\(.projectId)  \(.name)"'

dokploy_api "$DOKPLOY_URL/api/project.one?projectId=<project-id>" \
  | jq -r '.environments[] | (.compose[]? | "compose \(.composeId) \(.appName)"),
                             (.applications[]? | "app \(.applicationId) \(.appName)")'

dokploy_api "$DOKPLOY_URL/api/destination.all" \
  | jq -r '.[] | "\(.destinationId)  \(.name)  \(.bucket)"'
```

The services are under `environments`, not directly under the project.

## Create a backup

Make one record for each volume:

```bash
dokploy_api -X POST -H 'content-type: application/json' -d '{
  "name": "content",
  "volumeName": "<appName>_<volume>",
  "prefix": "<service>/<volume>/",
  "serviceType": "compose",
  "appName": "<appName>",
  "serviceName": "<compose-service>",
  "composeId": "<compose-id>",
  "destinationId": "<destination-id>",
  "cronExpression": "0 3 * * *",
  "keepLatestCount": 30,
  "turnOff": true,
  "enabled": true
}' "$DOKPLOY_URL/api/volumeBackups.create" | jq '{volumeBackupId, name}'
```

| Field             | Notes                                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `volumeName`      | The full Docker volume name: `{appName}_{volumeName}`. A Compose volume `content` is `myapp-ab12cd_content`. The short name fails at run time. |
| `serviceType`     | `application`, `compose`, `postgres`, `mysql`, `mariadb`, `mongo`, `redis`, or `libsql`. Set the matching ID field, for example `composeId`.  |
| `serviceName`     | For Compose: the service that stops when `turnOff` is on. Use the container that writes the volume.                                           |
| `keepLatestCount` | Dokploy keeps this number of archives and deletes older ones. A bucket lifecycle rule is optional.                                            |
| `turnOff`         | Stops the container during the run.                                                                                                           |

## Verify the backup

Start a run now:

```bash
dokploy_api -X POST -H 'content-type: application/json' \
  -d '{"volumeBackupId":"<id>"}' "$DOKPLOY_URL/api/volumeBackups.runManually"
```

HTTP 200 means that Dokploy accepted the run. It does not mean that the run passed. The API keeps no run status.
Look in the bucket. The objects are at:

```text
{appName}_{serviceName}/{prefix}/{volumeName}-{timestamp}.tar
```

Download one archive and list its files. A good file size is not proof: a wrong volume name can make an archive of the wrong folder.

For a service with many volumes, make and verify one backup first. Then a wrong `volumeName` costs one delete only.

## Schedule around restarts

With `turnOff` on, each run stops and starts the service. Give each volume a different time:

```text
0 3 * * *    first volume
15 3 * * *   second volume
30 3 * * *   third volume
```

With `turnOff` off, there is no downtime, but a write during the archive can damage the copy. For small archives, accept a short stop at a quiet hour.

## Restore

A restore deletes data. It fails when the target volume exists or is in use.

1. Stop the service.
2. Remove the volume.
3. Restore into `{appName}_{volumeName}`. The service uses it when it starts again.

Do one test restore into a temporary volume name before you need it.
A wrong volume name, a wrong folder, and a bad archive show only during a restore.

## Limits

- The Dokploy system backup holds only its configuration: projects, domains, environment variables, and Traefik settings. It does not hold application volumes.
- Volume backups are snapshots. They do not give a version history with diffs and authors.
