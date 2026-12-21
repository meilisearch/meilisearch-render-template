<div align="center">

# Meilisearch on Render

Deploy **[Meilisearch](https://www.meilisearch.com/)**, the fast open-source search engine, on Render in one click. It runs the official Docker image with a persistent disk and a generated master key.

<p>
  <a href="https://render.com/deploy?repo=https://github.com/meilisearch/meilisearch-render-template">
    <img src="https://render.com/images/deploy-to-render-button.svg" alt="Deploy to Render" />
  </a>
</p>

</div>

> [!TIP]
> **Running search in production?** [Meilisearch Cloud](https://www.meilisearch.com/cloud?utm_source=github&utm_medium=referral&utm_campaign=render-template&utm_content=top-tip) is the fully managed way to run Meilisearch. It includes a dashboard with chat and merchandising rules, built-in infrastructure and performance monitoring with alerts, one-click or automatic upgrades, and an enterprise SLA. [See how it compares](#ready-for-more-try-meilisearch-cloud).

## What you get

| Resource | Type | Plan | Notes |
| --- | --- | --- | --- |
| `meilisearch` | Web service (`runtime: image`) | **starter** | `getmeili/meilisearch:v1.60.2`, public HTTPS URL, health check on `/health` |
| `meilisearch-data` | [Render Disk](https://render.com/docs/disks) | 1 GB | Mounted at `/meili_data` (database and snapshots) |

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

## Ready for more? Try Meilisearch Cloud

This template is a great way to try open-source Meilisearch on infrastructure you control. But it makes you the operator: you size the instance, plan upgrades, take backups, manage keys, and find out about problems when your users do.

**[Meilisearch Cloud](https://www.meilisearch.com/cloud?utm_source=github&utm_medium=referral&utm_campaign=render-template&utm_content=comparison)** removes that work. It's built and run by the team that makes Meilisearch, and it gives you tools you can't get from a self-hosted instance. When search becomes part of your product, it's the strongest way to run it.

| | This template on Render | Meilisearch Cloud |
| --- | --- | --- |
| **Setup** | One-click Blueprint | Create a project in the Cloud dashboard |
| **Upgrades** | Manual: snapshot, change the image tag, redeploy, watch the upgrade task | One click from the dashboard, or turn on **automatic upgrades** to stay on the latest version |
| **Backups** | Render disk snapshots and manual Meilisearch snapshots | Managed for you |
| **Dashboard** | API and `curl` only (production mode disables the built-in preview) | Full web UI for your project:<br>• Preview search and compare settings across all indexes<br>• Update any index setting without writing API calls<br>• Configure **embedders** for AI-powered search<br>• Create and manage **API keys**<br>• Restrict access with **IP allowlisting**<br>• Create **webhooks**<br>• **Chat** with your data<br>• Set **search rules** to pin and promote results for merchandising |
| **Infrastructure monitoring** | Render's basic service metrics | Charts for **memory, storage, CPU, IOPS and throughput**, plus **alerts** |
| **Performance insights** | None built in | **Search latency** charts, **indexing performance**, **bandwidth**, and **API usage reporting** |
| **Scaling** | Resize the plan and disk yourself; limited to one instance | Change resources from the dashboard |
| **Team access** | One shared master key | Invite teammates to your organization |
| **Support** | Community | Support from the Meilisearch team. Enterprise plans include a [**99.9% uptime SLA**](https://www.meilisearch.com/service-level-agreement?utm_source=github&utm_medium=referral&utm_campaign=render-template&utm_content=sla) and a **1-hour response** to urgent issues, 24/7 |

### Why teams move to Cloud

- **Better results for your business.** Search rules let merchandising and product teams pin, promote and curate results without code changes. Chat gives users answers, not just links.
- **Find problems before your users do.** Infrastructure charts and alerts show trouble early. Latency and indexing charts show exactly how search is performing.
- **Know how search is used.** Bandwidth and API reporting show traffic and usage across your project.
- **No more maintenance.** Upgrade in one click, or turn on automatic upgrades so every new Meilisearch release reaches you without any work. Backups are handled for you, so there's no snapshot, redeploy and task-watching routine.
- **Configure everything from one place.** Index settings, embedders, API keys, IP allowlists and webhooks are all in the dashboard, so teammates can make changes without writing API calls.
- **Guarantees you can rely on.** On Enterprise plans, the [service level agreement](https://www.meilisearch.com/service-level-agreement?utm_source=github&utm_medium=referral&utm_campaign=render-template&utm_content=sla) guarantees 99.9% monthly uptime, with service credits if it's missed.

<p>
  <a href="https://www.meilisearch.com/cloud?utm_source=github&utm_medium=referral&utm_campaign=render-template&utm_content=cta-button"><strong>Start with Meilisearch Cloud →</strong></a>
</p>

### Moving from Render to Meilisearch Cloud

Already running this template? You can move your data straight to Meilisearch Cloud over the network. Both options need Meilisearch v1.16 or later, which this template already uses. You also need your Render service URL and your master key, or an API key with the `export` action.

**Option 1: Meilisearch CLI `teleport` (easiest).** One interactive command signs you in to Meilisearch Cloud (or creates an account), creates a project, and sends your indexes there:

```bash
npm install -g @meilisearch/cli   # or: brew install meilisearch/tap/meili
meili teleport
```

When it asks for the instance to move, give it your Render URL and key. See the [Meilisearch CLI quick start](https://www.meilisearch.com/docs/getting_started/cli) for other ways to install it.

**Option 2: the export API.** If you already have a Cloud project, tell your Render instance to push its data straight to it:

```bash
curl -X POST "$MEILI_URL/export" \
  -H "Authorization: Bearer $MEILI_MASTER_KEY" \
  -H "Content-Type: application/json" \
  --data '{
    "url": "<your Cloud project URL>",
    "apiKey": "<your Cloud project API key>"
  }'
```

The call returns a task. Check `GET /tasks/<taskUid>` until its status is `succeeded`. See [Export data to another instance](https://www.meilisearch.com/docs/capabilities/indexing/how_to/export_data).

Pause writes to your Render instance during the move so no changes are missed. After that, your application code keeps working because the API is the same. You only swap in the Cloud URL and API keys. For the full walkthrough, see [Migrating to Meilisearch Cloud](https://www.meilisearch.com/docs/resources/migration/migrating_cloud).

## Configuration

Set all configuration through environment variables in [`render.yaml`](./render.yaml) or the Dashboard. See the [Meilisearch configuration reference](https://www.meilisearch.com/docs/learn/self_hosted/configure_meilisearch_at_launch) for the full list.

| Variable | Value | Why |
| --- | --- | --- |
| `MEILI_MASTER_KEY` | generated | Required in production mode |
| `MEILI_ENV` | `production` | Enforces authentication and disables the built-in search preview |
| `MEILI_HTTP_ADDR` / `PORT` | `0.0.0.0:7700` / `7700` | Meilisearch listens on 7700, and Render routes public traffic there |
| `MEILI_DB_PATH` | `/meili_data/data.ms` | Keeps the database on the persistent disk |
| `MEILI_SNAPSHOT_DIR` | `/meili_data/snapshots` | Keeps snapshots on the disk |
| `MEILI_NO_ANALYTICS` | `true` | Opts out of telemetry |

### Sizing

Meilisearch keeps indexes memory-mapped and uses a lot of RAM while indexing. Starter (512 MB) works for demos and small datasets. For production workloads, move to **Standard** or higher and enlarge the disk. You can increase a disk's size later, but you can't shrink it.

### Private-only deployment

If only other Render services in the same region call Meilisearch, change `type: web` to `type: pserv` and remove `healthCheckPath`. Those services can then reach it at `http://meilisearch:7700`, and it has no public URL.

## Upgrading Meilisearch

The image tag is pinned so Meilisearch is never upgraded by accident. A newer version has to upgrade the database on disk before it can open it. If you're skipping several versions, read the [release notes](https://github.com/meilisearch/meilisearch/releases) first, because your code may need changes.

1. **Take a snapshot.** Database upgrades aren't atomic, so back up first:

   ```bash
   curl -X POST "$MEILI_URL/snapshots" -H "Authorization: Bearer $MEILI_MASTER_KEY"
   ```

   Wait until the returned task's status is `succeeded`.

2. **Change the version and turn on the upgrade together.** In the Render Dashboard, set the image to the new tag under **Settings → Image**, and add the environment variable `MEILI_UPGRADE_DB=true`. Save both changes before deploying, so Render restarts the service only once. (If you deployed from your own fork, you can make the same changes in `render.yaml` instead.)

3. **Wait for the upgrade task.** When the new version starts, it creates an `UpgradeDatabase` task. The service shows as live while the task runs. Searches keep working during the upgrade, but new writes wait in the queue until it finishes. Check progress with:

   ```bash
   curl "$MEILI_URL/tasks?types=UpgradeDatabase" -H "Authorization: Bearer $MEILI_MASTER_KEY"
   ```

   The upgrade is done when the task's status is `succeeded`.

You can leave `MEILI_UPGRADE_DB` set. Removing it triggers another redeploy, and therefore a little more downtime.

### If the upgrade fails

- **Roll back:** cancel the `UpgradeDatabase` task with `POST /tasks/cancel?uids=<taskUid>`, which restores the database to its state before the upgrade. Then set the image back to the previous tag.
- **Restore from the snapshot:** if the rollback doesn't work, or the database is damaged, restore the snapshot you took in step 1. In the Dashboard **Shell**, move `/meili_data/data.ms` aside. Then set `MEILI_IMPORT_SNAPSHOT=/meili_data/snapshots/data.ms.snapshot` and redeploy on the previous tag. Remove the variable once the service is back.

See [Update to the latest Meilisearch version](https://www.meilisearch.com/docs/resources/migration/updating) and [Snapshots](https://www.meilisearch.com/docs/learn/data_backup/snapshots) for full details.

## Notes

- **Brief downtime on deploys**: Render can't run zero-downtime deploys for services with a disk, so each redeploy restarts Meilisearch.
- **Backups**: Render takes daily disk snapshots. You can also create Meilisearch [snapshots](https://www.meilisearch.com/docs/learn/data_backup/snapshots).
- **Single instance**: a service with an attached disk can't scale beyond one instance.

## License

[MIT](./LICENSE). Meilisearch itself is licensed separately; see the [upstream repository](https://github.com/meilisearch/meilisearch).
