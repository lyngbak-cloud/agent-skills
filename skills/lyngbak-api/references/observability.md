# Metrics and logs

Where to look when an application is up but wrong. Metrics are
Prometheus-compatible and logs are Loki-compatible, so the query languages are the
ones you already know.

Read this before telling a customer you cannot see why something is failing.

Every app on Lyngbak automatically gets metrics, logs, and pre-built Grafana dashboards — no setup. For **any** observability question (resource usage, request rates, restarts, errors, why a pod or cron run misbehaved), look here and in the Lyngbak monitoring docs first. The REST API answers the common questions: an app's, an add-on's and a service's log lines, and an app's CPU and memory per process (below). Everything else is in the Prometheus- and Loki-compatible APIs further down, which take an API token only.

**Docs:** https://docs.lyngbak.com/monitoring/overview · `/metrics` · `/metrics-api` · `/logs`

## Why something stopped (`GET /api/v1/issues`)

When the platform stops an application, a worker, a database or another add-on, or a cron job's run fails, it records why, and the record stays after it runs again. `GET /api/v1/issues` lists them newest first, open and resolved, a page at a time: `limit` issues per page (at most 100, 100 by default) and `page` from 1; a page shorter than `limit` is the last. It is the history behind the panel's Issues page.

- **Filters:** `app_id` (an application's UUID: the app, its workers, its add-ons and its cron jobs), `service_id` (a service), `resource_id` (a resource and what runs on it that the caller can see). They are mutually exclusive; combining two answers `400`. Each needs that kind's view permission (`apps:view`, `services:view`, `resources:view`) — filtering by a kind the caller may not view answers `403`. Without a filter the list is narrowed instead of refused: it covers only the kinds the caller may view, and a role missing a kind's view permission simply gets none of that kind's issues.
- **`kind`:** `out_of_capacity` (its resource had no room left for it), `crash_loop` (it kept crashing and the platform stopped it), `out_of_memory` (it ran out of memory after every restart and the platform stopped it), `awaiting_checkout` (a worker of a free-compute app: free compute covers the web alone, so its workers are held at no replicas until the workspace starts Usage Billing — `POST /api/v1/workspace/pay_per_use/start`; each then starts at one replica, and the next deploy brings back app.json's quantity), `cronjob_failed` (a cron job's last run failed; it keeps its schedule, and its next run that succeeds resolves it — `GET /api/v1/apps/{uuid}/cronjobs/{id}/runs` has its runs of the last 30 days), `deploy_failed` (the app's last deployment failed; a version deployed before keeps running, and the next deployment that completes resolves it). `reason` says the same in the panel's words.
- **`open`** is true until it runs again (for a cron job, until a run succeeds; for a failed deployment, until the next one completes); `opened_at` and `resolved_at` say when.
- **`subject`:** `type` (`app`, `worker`, `addon`, `service`, `cronjob`), `uuid` (the application's for a worker), `name` (the worker's for a worker), `label`; a cron job's also `app_uuid`.
- **`details`:** `requested` and `allowed` replicas when there was no room; `restarts` after a crash, and for an add-on also `exit_code` and the last lines of its log; for a cron job the failed run's `job_name`, `reason` (`DeadlineExceeded` when it ran past its `max_run_seconds`, `BackoffLimitExceeded`, or the container's `OOMKilled` or `Error`), `exit_code`, `message` and `finished_at`; for a failed deployment its `deployment_uuid` and the deployment's `diagnosis` fields (`rule`, `stage`, `platform`, `cause`, `fix` and where it failed, as in `apps.md`, "When a deployment fails").

A stopped worker or database is not started by a retry: a worker comes back with the next deploy, an application or a service is started again once the cause is fixed (more memory, room on its resource).

## An app's own runtime logs (`GET /api/v1/apps/{uuid}/logs`)

`apps:view`. The 24 hours of logs ending at `before` (an ISO 8601 timestamp, default now), oldest first, up to `limit` lines (1-500, default 100). Each entry is `{ at, level, message }` — `level` is always a guess, matching the line's text against a fixed pattern (`error`/`fatal`/`panic` → `error`, `warn(ing)` → `warn`, `debug` → `debug`, anything else → `info`); this never reads a level the app's own logging reported. When the log store cannot be reached, this returns `[]` rather than an error.

## An add-on's or a service's logs

- `GET /api/v1/apps/{uuid}/addons/{id}/logs` — `apps:view`.
- `GET /api/v1/services/{id}/logs` — `services:view`.

The same window, parameters and entries as an app's logs: the 24 hours ending at `before`, oldest first, up to `limit` lines (1-500, default 100), each `{ at, level, message }` with `level` guessed from the text, and `[]` when the log store cannot be reached. PostgreSQL, MySQL and Valkey only: a storage volume or shared storage service answers `422`, and a cron job's runs are read through the cron job (`GET /api/v1/apps/{uuid}/cronjobs/{id}/runs`). The lines come from every instance of the database or cache (each PostgreSQL instance of a cluster, for example). A read replica is an add-on, or a service, of its own: its lines are not in the primary's, so read them through the replica's id (`replicas` on the primary names them). A database that stopped also has an issue saying why (`GET /api/v1/issues`, above), with the last lines of its log.

## An app's CPU and memory (`GET /api/v1/apps/{uuid}/metrics`)

`apps:view`. The CPU and memory of the web and of each worker over `range`, to tell whether a process is short of either before changing its scaling (`PUT /api/v1/apps/{uuid}/scaling_profile`, or `PUT /api/v1/apps/{uuid}/workers/{name}` for one worker).

- **`range`:** `15m`, `1h` (default), `6h`, `24h`, `7d` or `30d`, ending now. Anything else is `400`.
- **Answer:** `{ range, step_seconds, processes: [...], deployments: [...] }`. `step_seconds` is the distance between points, chosen so a range has at most 121 of them and never under 30 seconds, the interval the platform measures at.
- **Each process:** `name` (`web`, or the worker's name as `workers` on the app names it), `instances` running now (measured in the last minute, so a pod a rollout just ended is not counted), `cpu_limit_cores` and `memory_limit_mib` (the limits the cluster enforces now, summed across those instances; an instance using more memory than its share is stopped), and `points`, oldest first, each `{ at, cpu_cores, memory_mib }`: the highest value each instance reached in the step before `at` (a minute at least), summed across the process's instances, so a spike between two points still shows. A value is `null` where nothing was measured at that point; `instances` and the limits are `null` when no instance runs now.
- Only processes measured in the range are listed, web first. Cron job runs are not included.
- **`deployments`:** the app's deployments started in the range, oldest first, at most 20, each `{ uuid, state, started_at }`, so a change in usage can be laid against a deploy. A completed one starts serving some minutes after `started_at`, once its build and rollout finish.
- **`503`** means the metrics store could not be reached. It never answers an empty list for that, so an empty `processes` means nothing ran in the range.

Request rates, latency, restarts and a database's own series are not on this endpoint; query them through the Metrics API below.

## In Grafana (UI)

Click **Monitoring** on an app's dashboard to open Grafana (automatic login — no credentials). Three pre-built dashboards ship with every app: **App Overview**, **Pod Details**, and **Logs**; custom dashboards can be built in Grafana.

## Metrics API (Prometheus-compatible)

Base URL `https://metrics.lyngbak.com`. Auth: `Authorization: Bearer $LYNGBAK_API_TOKEN` — the **same Lyngbak API token** you already use for the REST API (see Authentication); there is no separate Grafana credential. It accepts API tokens only: a connection through the Lyngbak MCP server reads logs and CPU and memory through the REST endpoints above. Scope with the `X-Workspace-Id: <workspace-uuid>` header. A workspace-scoped token reaches only its own workspace (another workspace's id is `403`) and needs `apps:view`, `resources:view` or `services:view`; a personal token needs one of those through your role, and gets `403` in a workspace whose administrators blocked it. Query language: **PromQL**. Subject to fair-use rate limits (`429` on throttle).

- Instant query: `GET /prometheus/api/v1/query?query=<PromQL>[&time=<ts>]`
- Range query: `GET /prometheus/api/v1/query_range?query=<PromQL>&start=<ts>&end=<ts>&step=<e.g. 60s>`
- Label discovery: `GET /prometheus/api/v1/labels` · `GET /prometheus/api/v1/label/{name}/values`

Metrics are prefixed `miget_` and carry common labels `namespace`, `app`, `addon`, `addon_type`, `instance` (HTTP metrics add `status`/`method`; disk adds `device`). Common series:
- **App:** `miget_app_replicas_desired`, `miget_app_replicas_available`, `miget_app_http_responses_total`, `miget_app_http_response_time_seconds_bucket`
- **Instance (pod):** `miget_instance_cpu_usage`, `miget_instance_memory_used_bytes`, `miget_instance_net_recv_bytes_total`, `miget_instance_disk_read_bytes_total`, `miget_instance_status_phase`, `miget_instance_restarts_total`
- **Volume:** `miget_volume_used_bytes`, `miget_volume_size_bytes`, `miget_volume_iops_limit`
- **Addon (PostgreSQL):** connections, database size, replication lag

Example — last hour of CPU for an app:
`GET https://metrics.lyngbak.com/prometheus/api/v1/query_range?query=miget_instance_cpu_usage{app="my-app"}&start=<ts>&end=<ts>&step=60s`

## Logs API (Loki-compatible)

Same host and auth as the Metrics API. Query language: **LogQL**.
- `GET https://metrics.lyngbak.com/loki/api/v1/query_range?query={app="my-app"}&limit=100`
- Narrow to a specific cron run by pod: `{app="my-app", pod="<last_job_name>"}`.

See https://docs.lyngbak.com/monitoring/logs#logs-via-api.

## Log receivers: the user's own OpenSearch

A log receiver is an OpenSearch or Elasticsearch of the user's own that Lyngbak sends logs to, next to Lyngbak's log storage or instead of it. At most 10 per workspace, no charge per GB.

**Who can do it.** Everything here needs `workspace:integrations` and a **personal** token (or the CLI signed in as a person). Workspace tokens and MCP connections cannot use these endpoints: send the user to **Manage → Logs** in the dashboard, or to the CLI. Creating, changing, testing and deleting a receiver also needs access to every project.

- `GET` / `POST /api/v1/log_receivers`, `GET` / `PATCH` / `DELETE /api/v1/log_receivers/{uuid}`
- `POST /api/v1/log_receivers/{uuid}/test` and `POST /api/v1/log_receivers/{uuid}/retry`
- `GET` / `PUT /api/v1/log_routing`

**Create it switched off, then turn it on where it belongs.** `default_on` is `true` when left out, and the receiver then gets the logs of the whole workspace at once:

```json
{
  "name": "opensearch-main",
  "endpoint": "https://logs.example.com:9200",
  "settings": {"index": "logs-{app}-{date}"},
  "credentials": {"type": "basic", "username": "lyngbak-writer", "password": "..."},
  "default_on": false
}
```

- **Destination:** a public `https` address in `endpoint`, or an app of the same workspace with `target_app_uuid`, `target_port` and `target_scheme` instead. An app needs no public address, gets logs only from its own region, must not be attached to a VPC, and never gets its own logs.
- **Credentials** are never returned, and a new destination needs them again. Never ask for them in chat: let the user type them in the dashboard or at the CLI's prompt, or read them from a file or an environment variable. Recommend a user that can only write to the log indices.
- **`sources`:** `app`, `worker`, `cron` and `database`; all except `database` when left out.

**Routing.** `PUT /api/v1/log_routing` takes `cells`, each `{level, uuid, column, value}`: `level` is `workspace`, `project`, `app`, `service` or `addon`, `column` is a receiver's UUID or `log_storage`, `value` is `on`, `off` or `inherit`. The closest setting wins: app or service, then project, then workspace. At most 500 cells, all or nothing.

**Check that it works.** `test` answers `202` with a `sent_at`, which only means the test is on its way. Read `GET /api/v1/log_receivers/{uuid}` until `test` has that `sent_at` and its `state` is not `pending`, 20 seconds at most. `delivered` is success; `failed` has the reason per region in `error`. The receiver has to be on for something first (`422`). Wait 10 seconds between two tests (`429` with `Retry-After`).

**When it does not answer,** lines wait and are tried again for up to 24 hours, also on `401` and `403`. `status` on the receiver says how it is doing, with the last error. After fixing the cause, `retry` tries at once. A line can arrive twice, and lines written while the receiver is paused are not sent later.

## Turning log storage off

`column: "log_storage"` with `value: "off"` stops Lyngbak from keeping new lines. **They cannot be recovered later**, so set up a receiver and see a test arrive first, and confirm with the user. Stored lines stay until their retention ends; build logs are always stored.

With storage off, the `/logs` endpoints answer `[]` with the header `X-Log-Storage: off`, and `log_storage` is `off` on the app or service. Do not read that empty list as an app that logs nothing: ask the user to look in their own system.

`POST /api/v1/log_storage/purge` deletes lines that are already stored, for a workspace, project, app or service. It cannot be undone: only on the user's explicit request.

**Free tier:** the logs of a free app, database or service are always stored and never sent, and its cells cannot be changed. After an upgrade, receivers stay off for it until someone turns them on.

**Docs:** https://docs.lyngbak.com/monitoring/log-receivers

## Retention (by plan)

| Plan | Metrics | Logs |
|---|---|---|
| Free | 30 days | 3 days |
| Pay as you grow | 13 months | 7 days |

Short-lived cron pods may fall between metric scrapes, so their `miget_instance_*` series can be sparse or absent; their **logs** are still queryable via the Logs API (and the cron `stream_logs` endpoint) while retained.

---
