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
- **`kind`:** `out_of_capacity` (its resource had no room left for it), `crash_loop` (it kept crashing and the platform stopped it), `out_of_memory` (it ran out of memory after every restart and the platform stopped it), `awaiting_checkout` (a worker of a free-compute app: free compute covers the web alone, so its workers are held at no replicas until the workspace starts Usage Billing — `POST /api/v1/workspace/pay_per_use/start`; each then starts at one replica, and the next deploy brings back app.json's quantity), `cronjob_failed` (a cron job's last run failed; it keeps its schedule, and its next run that succeeds resolves it — `GET /api/v1/apps/{uuid}/cronjobs/{id}/runs` has its runs of the last 30 days), `deploy_failed` (the app's last deployment failed; a version deployed before keeps running, and the next deployment that completes resolves it), `platform_action` (the platform stopped it on its own, for example because it no longer answered on port 5000; `reason` carries the sentence its owner was sent, and starting it again resolves it). `reason` says the same in the panel's words.
- **`open`** is true until it runs again (for a cron job, until a run succeeds; for a failed deployment, until the next one completes); `opened_at` and `resolved_at` say when.
- **`subject`:** `type` (`app`, `worker`, `addon`, `service`, `cronjob`), `uuid` (the application's for a worker), `name` (the worker's for a worker), `label`; a cron job's also `app_uuid`.
- **`details`:** `requested` and `allowed` replicas when there was no room; `restarts` after a crash, and for an add-on also `exit_code` and the last lines of its log; for a cron job the failed run's `job_name`, `reason` (`DeadlineExceeded` when it ran past its `max_run_seconds`, `BackoffLimitExceeded`, or the container's `OOMKilled` or `Error`), `exit_code`, `message` and `finished_at`; for a failed deployment its `deployment_uuid` and the deployment's `diagnosis` fields (`rule`, `stage`, `platform`, `cause`, `fix` and where it failed, as in `apps.md`, "When a deployment fails"); for `platform_action` the platform's `reason` (such as `unresponsive`) and `message`.

A stopped worker or database is not started by a retry: a worker comes back with the next deploy, an application or a service is started again once the cause is fixed (more memory, room on its resource).

## An app's own runtime logs (`GET /api/v1/apps/{uuid}/logs`)

`apps:view`. The 24 hours of logs ending at `before` (an ISO 8601 timestamp, default now), oldest first, up to `limit` lines (1-500, default 100). Each entry is `{ at, level, message }` — `level` is always a guess, matching the line's text against a fixed pattern (`error`/`fatal`/`panic` → `error`, `warn(ing)` → `warn`, `debug` → `debug`, anything else → `info`); this never reads a level the app's own logging reported. When the log store cannot be reached, this returns `[]` rather than an error. When log storage is off for the app, it returns `[]` with the response header `X-Log-Storage: off`, whatever was stored before: check the header before you read `[]` as "no logs". Over the MCP server, whose results carry no headers, the answer is `{"log_storage": "off", "logs": []}`.

## An add-on's or a service's logs

- `GET /api/v1/apps/{uuid}/addons/{id}/logs` — `apps:view`.
- `GET /api/v1/services/{id}/logs` — `services:view`.

The same window, parameters and entries as an app's logs: the 24 hours ending at `before`, oldest first, up to `limit` lines (1-500, default 100), each `{ at, level, message }` with `level` guessed from the text, `[]` when the log store cannot be reached, and `[]` with the response header `X-Log-Storage: off` when log storage is off for it (`{"log_storage": "off", "logs": []}` over the MCP server). PostgreSQL, MySQL and Valkey only: a storage volume or shared storage service answers `422`, and a cron job's runs are read through the cron job (`GET /api/v1/apps/{uuid}/cronjobs/{id}/runs`). The lines come from every instance of the database or cache (each PostgreSQL instance of a cluster, for example). A read replica is an add-on, or a service, of its own: its lines are not in the primary's, so read them through the replica's id (`replicas` on the primary names them). A database that stopped also has an issue saying why (`GET /api/v1/issues`, above), with the last lines of its log.

## Where logs are stored and sent (`/api/v1/log_receivers`, `/api/v1/log_routing`, `/api/v1/log_storage`)

A workspace can send its logs to its own OpenSearch or Elasticsearch (a log receiver), and can turn Lyngbak log storage off, for everything or per project, application, service and application database.

**Who can use it.** `workspace:integrations` (admins). A workspace API token and an MCP connection can never hold it, so use a personal token, the CLI signed in as a person (`lyngbak log-receivers`, `lyngbak log-storage`), or send the user to the panel. A role or token limited to some projects sees receivers by `uuid` and `name` only, and changes only the cells of its projects and what runs in them; creating, changing, deleting, testing and retrying a receiver, and the workspace row, answer `403`. Anyone who can view an application or service reads `log_storage` (`on` or `off`) on `GET /api/v1/apps/{uuid}`, `GET /api/v1/apps` and `GET /api/v1/services/{id}`.

- `GET /api/v1/log_receivers` - List log receivers, each with its delivery `state`
- `POST /api/v1/log_receivers` - Create one (at most 10 per workspace)
- `GET /api/v1/log_receivers/{uuid}` - Get one, with its delivery `status` and the result of its latest `test`
- `PATCH /api/v1/log_receivers/{uuid}` - Change the fields you send and keep the rest
- `DELETE /api/v1/log_receivers/{uuid}` - Delete it with its credentials and the lines waiting for it
- `POST /api/v1/log_receivers/{uuid}/test` - Send a test event from each region the receiver is on in (at most 10 a minute per workspace, and one at a time per receiver)
- `POST /api/v1/log_receivers/{uuid}/retry` - Try the lines waiting for it again now
- `GET /api/v1/log_routing` - What is stored and sent where, one row per workspace, project, application and service
- `PUT /api/v1/log_routing` - Change cells of that table, at most 500 in one request
- `POST /api/v1/log_storage/purge` - Delete stored logs for good
- `GET /api/v1/log_storage/purges` - The last 50 deletions, newest first
- `GET /api/v1/log_storage/purges/{uuid}` - How one deletion goes

**Create fields:** `name`, `settings.index` (may hold `{app}`, `{project}` and `{date}`), and either `endpoint` (public `https` URL) or `target_app_uuid` with `target_port` and `target_scheme`. The target app runs on a resource, on Usage Billing or in the workspace pool, not as a static site and not attached to a private network. It receives the credentials too, wherever it is moved later, so whoever can deploy it can read them: say so before you set one. Optional: `credentials`, `sources` (`app`, `worker`, `cron`, `http`, `lifecycle`, `platform`, `database`; all but `database` by default; `http`, `lifecycle` and `platform` are accepted, but nothing is sent for them yet), `default_on` (default `true`: it starts on for the whole workspace), `enabled`, `settings.mode` (`index` or `data_stream`), `settings.pipeline`, `settings.parse_json`, `settings.json_field`, `ca_certificate`, `tls_server_name`.

```json
{
  "name": "search",
  "endpoint": "https://search.example.com:9200",
  "settings": {"index": "logs-{app}-{date}"},
  "credentials": {"type": "basic", "username": "writer", "password": "..."},
  "default_on": false
}
```

**Create it switched off.** Without `"default_on": false` (`--off` in the CLI) the logs of the whole workspace leave for the new address at once. Turn it on for one application first, send a test, and turn it on for the rest once the test is `delivered`.

**Never ask for the credentials in chat.** Let the user type them in the panel or at the CLI's prompt, or read them from a file or an environment variable. Recommend a user that can only write to the log indices, not an administrator.

**Credentials are write-only.** `type` is `none`, `basic` (`username`, `password`), `api_key` (`api_key`) or `aws` (`access_key_id`, `secret_access_key`, `region`, `service`). Answers carry `{"type": "basic", "set": ["username", "password"]}`, never a value. `PATCH` replaces them as a whole, so send every field of the type.

**A new destination needs them again.** When a `PATCH` changes the scheme, host or port of `endpoint`, `target_app_uuid`, `target_port`, `target_scheme`, `ca_certificate` or `tls_server_name`, send all the credentials in the same request. Without them it answers `422`, `details.credentials` names the missing fields and nothing changes. Ask the user for them; they cannot be read back. A new path, name, index or other setting keeps them. When you change only the credentials, send the endpoint or target too, so that they cannot end up with an address another request has just set.

**Is it working.** `state` is `delivering`, `never_delivered` (nothing sent yet), `backlog` (lines wait), `refused` (some lines were refused in the last 24 hours), `failing`, `expired` (lines have waited for 24 hours and are being deleted: nothing is accepted, or lines are taken too slowly, and then `failing_since` can be `null`), `paused`, `not_sending` (no region sends to it: it is on for nothing that runs, or the change is on its way) or `unknown` (no status yet, or none for more than 135 minutes, so do not call it working). `status` has the same `state` with `failing_since`, `last_delivery_at`, `last_error` (`class`, `status`, `message`, `at`; kept after a recovery), `backlog_bytes`, `backlog_oldest_at`, `first_lines_expire_at`, `reported_at` and `last_24_hours` (`delivered`, `refused`, `expired`, `over_limit` lines), and the same for each of its `regions`; the worst region gives the state. A time or `last_error` is `null` when there is none. Lines wait 24 hours, then they are deleted.

**The test is answered later.** `202` with `regions` and `sent_at` means it is on its way. Read `test` on `GET /api/v1/log_receivers/{uuid}` until its `sent_at` is that one and its `state` is no longer `pending`, at most 20 seconds: `delivered`, or `failed` with an `error` per region (`error.class` is `no_answer` when the region said nothing, and `not_sent` when it could not be asked; such a region is missing from `regions` in the `202`), or `not_tried`, which says nothing about the receiver: another test had just run, so send one again. A change saved just before is used, the region waits for it. A second test of a receiver answers `429` while the last one is not answered and for 10 seconds after its answer: wait the seconds in `Retry-After`; nothing was sent and `test` keeps the last result. `test` is `null` when none was sent, and `outdated: true` when the receiver changed since. `422` says why there is nothing to test: paused, on for nothing that can be sent, or the target application runs nowhere.

**Cells.** `log_storage` is a column and so is the UUID of each receiver. `PUT /api/v1/log_routing` takes `level` (`workspace`, `project`, `app`, `service`, or `addon` for an application's database), `uuid`, `column` and `value` (`on`, `off`, or `inherit` to follow the level above; the workspace takes no `inherit`):

```json
{"cells": [
  {"level": "project", "uuid": "...", "column": "log_storage", "value": "off"},
  {"level": "app", "uuid": "...", "column": "<receiver uuid>", "value": "on"}
]}
```

It is all or nothing: on `422` nothing was written, and `cells` lists each refused cell with its `error`. `GET /api/v1/log_routing` takes `project_uuid`, `receiver_uuid`, `page` and `limit`, and gives for each cell `set` (what the row holds), `result` (`on` or `off`, what it comes down to), `from` (`level`, `uuid` and `name` of the level that decided), `automatic` and `reason`. The `log_storage` cell also has `state` and `since`: `turning_off` until every machine has confirmed that it stopped storing, `not_confirmed` after 15 minutes without that, `off` with `since` once confirmed, and `null` while logs are stored. Only `off` means nothing is stored any more. A project or the workspace shows the worst state below it, and `off` with `since: null` when nothing paid runs there. Both fields are left out for a role or token limited to some projects. To write back what you read, send `set` as `value`, never `result`. Static sites and shared storage have no row and are refused.

`automatic: true` marks an off that Lyngbak set because the workload was on the free tier. It stays after an upgrade (`reason: "automatic"`), so an upgraded app that is not sent anywhere needs `on` or `inherit` for that receiver. Writing `off` over it makes it the user's own setting (`automatic: false`), which a paid database of the app then follows too.

**Deleting stored logs cannot be undone.** Name the scope to the user and get a clear yes before you send it. `POST /api/v1/log_storage/purge` takes `level` (`workspace`, `project`, `app` or `service`) and `uuid`, and deletes the lines stored until now there, an application's workers, databases and cron jobs included, with the log lines saved in issues and in failed release output. New lines are still stored: to stop that, turn `log_storage` off first. Build logs, the activity feed and logs in the receivers stay. It works on the free tier too.

`202` means it started. The lines disappear from logs within minutes; `state` is `running` for about a day, then `done`. `failed` means no stored logs were deleted, `partial` that some may be left or may still be deleted; `problems` says why for each `resource`, and you can ask again.

**`done` does not cover `left_out`.** The answer names there what stays, with the reason in `message`: Kamal roles other than web, deleted workloads whose logs cannot be found by name, deleted resources. Tell the user before you say that the logs are deleted. Most of it goes when you delete the logs of the workspace; the logs of a deleted resource stay until their retention ends. Preview environments are applications of their own. Older logs of another deleted workload with the same name on the same resource go too, because the two cannot be told apart.

`409` means the same logs are already being deleted. `422` means nothing was deleted, because nothing is stored there, its resource is deleted or it is too much at once: read `error`, then go project by project or application by application.

**Before turning something off, tell the user what is lost:**

- With storage off, new lines are not kept and cannot be read back later. If the user wants to keep them, set up a receiver and see a test arrive first. Lines stored before stay until their retention ends, and build logs are always stored.
- Pausing a receiver (`enabled: false`) keeps where it is turned on, but lines written during the pause are not sent later.
- Turning off the last `on` of a receiver in a region deletes the lines still waiting for it there.

A workload on the free tier is always stored and never sent, whatever is set.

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

## Retention (by plan)

| Plan | Metrics | Logs |
|---|---|---|
| Free | 30 days | 3 days |
| Pay as you grow | 13 months | 7 days |

Short-lived cron pods may fall between metric scrapes, so their `miget_instance_*` series can be sparse or absent; their **logs** are still queryable via the Logs API (and the cron `stream_logs` endpoint) while retained.

---
