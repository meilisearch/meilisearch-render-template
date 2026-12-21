<div align="center">

# Meilisearch on Render

Deploy **[Meilisearch](https://www.meilisearch.com/)**, the fast open-source search engine, on Render in one click. It runs the official Docker image with a persistent disk and a generated master key.

<p>
  <a href="https://render.com/deploy?repo=https://github.com/meilisearch/meilisearch-render-template">
    <img src="https://render.com/images/deploy-to-render-button.svg" alt="Deploy to Render" />
  </a>
</p>

</div>

## What you get

| Resource | Type | Plan | Notes |
| --- | --- | --- | --- |
| `meilisearch` | Web service (`runtime: image`) | **starter** | `getmeili/meilisearch:v1.60.2`, public HTTPS URL, health check on `/health` |
| `meilisearch-data` | [Render Disk](https://render.com/docs/disks) | 1 GB | Mounted at `/meili_data` (database, dumps, snapshots) |

The default region is **oregon** and preview environments are off. Meilisearch runs with `MEILI_ENV=production`, so every request except `/health` needs an API key.

```mermaid
flowchart LR
  client["Your app / frontend"] -->|HTTPS + API key| meili["meilisearch<br/>web service"]
  meili --> disk[("/meili_data")]
```

## Deploy

1. Click **Deploy to Render** above. Render reads [`render.yaml`](./render.yaml).
2. Click **Apply**. Render pulls the image, attaches the disk, and generates `MEILI_MASTER_KEY`.
3. When the service is **Live** (usually 1–2 minutes), copy its URL, for example `https://meilisearch-xxxx.onrender.com`.

### Get your API keys

Find the master key in the Render Dashboard under **meilisearch → Environment → `MEILI_MASTER_KEY`**. Use it only to manage keys, and never ship it to a browser. Exchange it for the default scoped keys:

```bash
export MEILI_URL="https://meilisearch-xxxx.onrender.com"
export MEILI_MASTER_KEY="<value from the dashboard>"

curl -s "$MEILI_URL/keys" -H "Authorization: Bearer $MEILI_MASTER_KEY"
```

- **Default Search API Key**: safe to use in frontend code (search only).
- **Default Admin API Key**: use it on your backend for indexing and settings.

### Try it

```bash
curl -s -X POST "$MEILI_URL/indexes/movies/documents" \
  -H "Authorization: Bearer $MEILI_MASTER_KEY" \
  -H "Content-Type: application/json" \
  --data '[{"id":1,"title":"Carol"},{"id":2,"title":"Wonder Woman"}]'

curl -s -X POST "$MEILI_URL/indexes/movies/search" \
  -H "Authorization: Bearer $MEILI_MASTER_KEY" \
  -H "Content-Type: application/json" \
  --data '{"q":"wondre"}'
```

## Configuration

Set all configuration through environment variables in [`render.yaml`](./render.yaml) or the Dashboard. See the [Meilisearch configuration reference](https://www.meilisearch.com/docs/learn/self_hosted/configure_meilisearch_at_launch) for the full list.

| Variable | Value | Why |
| --- | --- | --- |
| `MEILI_MASTER_KEY` | generated | Required in production mode |
| `MEILI_ENV` | `production` | Enforces authentication and disables the built-in search preview |
| `MEILI_HTTP_ADDR` / `PORT` | `0.0.0.0:7700` / `7700` | Meilisearch listens on 7700, and Render routes public traffic there |
| `MEILI_DB_PATH` | `/meili_data/data.ms` | Keeps the database on the persistent disk |
| `MEILI_DUMP_DIR` / `MEILI_SNAPSHOT_DIR` | `/meili_data/dumps` / `/meili_data/snapshots` | Keeps backups on the disk |
| `MEILI_NO_ANALYTICS` | `true` | Opts out of telemetry |

### Sizing

Meilisearch keeps indexes memory-mapped and uses a lot of RAM while indexing. Starter (512 MB) works for demos and small datasets. For production workloads, move to **Standard** or higher and enlarge the disk. You can increase a disk's size later, but you can't shrink it.

### Private-only deployment

If only other Render services in the same region call Meilisearch, change `type: web` to `type: pserv` and remove `healthCheckPath`. Those services can then reach it at `http://meilisearch:7700`, and it has no public URL.

## Upgrading Meilisearch

The image tag is pinned. A Meilisearch database only opens with the version that created it, so changing the tag without migrating can stop the service from starting. To upgrade:

1. Create a dump: `curl -X POST "$MEILI_URL/dumps" -H "Authorization: Bearer $MEILI_MASTER_KEY"`, then wait for the task to succeed.
2. Change the image tag in `render.yaml` (or the Dashboard) to the new version.
3. Start the new version from the dump. Use the Dashboard **Shell** or a one-off deploy to set `MEILI_IMPORT_DUMP=/meili_data/dumps/<file>.dump` after moving the old `data.ms` aside. Remove that variable once the import succeeds.

Recent versions also support [dumpless upgrades](https://www.meilisearch.com/docs/learn/update_and_migration/updating) with `MEILI_EXPERIMENTAL_DUMPLESS_UPGRADE=true`. Take a dump first anyway.

## Notes

- **Brief downtime on deploys**: Render can't run zero-downtime deploys for services with a disk, so each redeploy restarts Meilisearch.
- **Backups**: Render takes daily disk snapshots. For portable backups, create Meilisearch [dumps](https://www.meilisearch.com/docs/learn/data_backup/dumps) or [snapshots](https://www.meilisearch.com/docs/learn/data_backup/snapshots).
- **Single instance**: a service with an attached disk can't scale beyond one instance.

## License

[MIT](./LICENSE). Meilisearch itself is licensed separately; see the [upstream repository](https://github.com/meilisearch/meilisearch).
