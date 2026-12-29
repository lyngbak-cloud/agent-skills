---
name: lyngbak-api
description: Deploy and manage apps, databases, buckets, private networks and services on Lyngbak (formerly Miget), the agentic infrastructure cloud. Covers authentication, resource provisioning, deployments, add-ons, domains, environment variables, VPCs and VPN, and every API endpoint, through the Lyngbak MCP server, the lyngbak CLI or the REST API. Use this skill whenever the user mentions Lyngbak or Miget, deploying an app to Lyngbak, a miget/resource, or asks to ship, host, scale or debug an application on Lyngbak — including when they only describe the goal ("get this Rails app online", "give my database a private address") without naming Lyngbak.
version: 1.6.2
---

# Lyngbak API - Guide for AI Agents

## Overview

Lyngbak (formerly Miget) is the agentic infrastructure cloud, built on Kubernetes. Developers and their coding agents deploy and manage applications, databases, and services in the cloud with minimal infrastructure management, billed the way they run: a flat resource, Usage Billing by the second, or both.

**Base URL:** `https://app.lyngbak.com/api/v1`

**API Documentation:** `https://app.lyngbak.com/api/v1/docs` (Swagger/OpenAPI)

---

## Platform Constraints

These are the platform's fixed rules. Most failed first deployments trace back to one of them, and none is discoverable from a repository — read them before you plan anything.

| Constraint | What it means for you |
|---|---|
| **HTTP is always port 5000** | The app's public URL is served from port `5000`. It is created automatically, cannot be deleted, and no API parameter changes it. An app listening on 3000/8000/8080 will build and start, then never answer. Most frameworks read a `PORT` variable, so setting `PORT=5000` on the app is usually the whole fix; otherwise change the start command. |
| **No implicit release phase** | Nothing runs between the build finishing and the new replicas starting. Database migrations belong in `pre_deploy_command` (`public_git` and `github` only), or they run on every replica boot. |
| **Extra ports are private, and TCP/UDP only** | Additional ports default to private — pass `public: true` at creation or `PATCH .../expose_publicly` afterwards. They carry TCP/UDP, not HTTP. Port management is unavailable on the free plan (403). |
| **App-to-app traffic is off by default** | `allow_connections` is `false` until set on the **destination** app (`PUT /api/v1/apps/{uuid}/security`). Until then it is not reachable at its `internal_url` from other apps on the same resource. |
| **Logs and CPU/memory are on the REST API** | `GET /api/v1/apps/{uuid}/logs`, `GET /api/v1/apps/{uuid}/addons/{id}/logs` and `GET /api/v1/services/{id}/logs` return runtime log lines — the 24 hours ending at `before` (default now), oldest first, up to `limit` (max 500). An empty array with the response header `X-Log-Storage: off` means Lyngbak does not store the logs of that workload: do not read it as "no errors", look in the log receivers the workspace sends to. The MCP server, whose results carry no headers, answers `{"log_storage": "off", "logs": []}` instead. `GET /api/v1/apps/{uuid}/metrics` returns the CPU and memory of the web and each worker over a `range`, with the limits the cluster enforces: read it before scaling. Anything else (request rates, latency, restarts, database series, live tail) comes from the Loki/Prometheus APIs at `metrics.lyngbak.com`, with the *same* API token (`lyngbak_live_`, or `miget_live_` for one created before the rename) and an `X-Workspace-Id` header. See `references/observability.md`. |
| **A workload runs on a resource or on Usage Billing** | Every app, service, bucket and stack is created either on a resource (`resource_id`) or on Usage Billing, with `billing: "pay_per_use"` and a `region_code` (plus a `size` code from `GET /api/v1/workspace/pay_per_use/sizes`, e.g. `hobby-1c-2g`, where there is CPU — never `cpu_size`/`ram_size`, which are refused there). The choice is permanent. The first workload on Usage Billing starts a $5 monthly minimum unless the subscription already pays for something else, and a workspace without a subscription gets a `422` carrying a `checkout_url` a person has to complete before it can be created. Not offered on an enterprise contract. See `references/workspace.md`. |
| **Basic Auth credentials are never returned** | The app response tells you whether Basic Auth is on, never what the credentials are. Do not try to read them back. |
| **`quota` is in bytes** | `quota.ram_size` is bytes (`134217728` = 128 MiB), `quota.cpu_size` is a fractional core count. There are no top-level `ram_size`/`cpu_size` fields on the response. |
| **CPU is never the capacity constraint** | Placement and capacity are checked against **RAM and disk only** — CPU is not a quota and is never the reason an app or addon on a resource cannot be created (a workload on Usage Billing takes a listed `size` instead of `cpu_size` and `ram_size`, see `references/workspace.md`). On dev plans (the free plan included) `cpu_size` is a *ceiling*, not a reservation: the **Fair Scheduler** distributes the resource's CPU dynamically across every app and addon on it, so an idle process holds nothing back from a busy one. Guaranteed, dedicated CPU is a Pro-plan feature. Never tell a user that a database "will eat the CPU" of a small resource, and never refuse to co-locate an app and its database on that ground — decide on RAM. |
| **A database addon injects two variables, not one** | A `postgres` or `mysql` addon sets **both** `<ADDON_NAME>_URL` (e.g. `POSTGRES_YZQUW_URL`) and `DATABASE_URL` to the same connection string; `valkey` sets `<ADDON_NAME>_URL` and `REDIS_URL`. The generic alias is skipped only if the app already has a variable of that name, which is never overwritten. Read `GET /api/v1/apps/{uuid}/vars` instead of guessing, and do not add a duplicate `DATABASE_URL` "because the framework needs one". |
| **`name` is server-assigned and always suffixed** | The server appends a random suffix to whatever `name` you send — `wall` comes back as `wall-pfhqv`, and a resource is `migetmxq`. Apps and stacks work this way. Addons, services, cron jobs and buckets take no `name`: one you send is ignored and the server generates it (`postgres-mwvzq`). **Secret files go further** — you cannot send a name at all, only `filename` and `text`, and the whole name is generated server-side (`secret-file-gfeey`). **The suffixed `name` is the identifier everywhere**: public URLs, Git remote paths, connection variable keys. `service_name` (the unsuffixed form) appears in exactly one place, `internal_url`, and `label` is display text with no addressing role. Never reconstruct any of these from the name you sent, and never strip a suffix that looks like noise — read the field back and use it verbatim. |
| **`state` mixes two vocabularies** | On apps, addons and services `state` reports the platform lifecycle while the object is provisioning and the raw **Kubernetes** status once it is up. There is no `active`, and a healthy database reports **`healthy`** (storage reports **`bound`**) — only an *app* reports `running`. Never poll for one hard-coded string; see "Reading `state`". |
| **Addon vs standalone service** | An addon's lifecycle is tied to its app and is the right default — deleting the app deletes it. A standalone service outlives any single app. Note that explicit mounting works only for `shared_storage`; a shared database is shared by pointing several apps at its connection variables, not by mounting it. |
| **Billing is not on the API — and deleting is not cancelling** | There is no endpoint that cancels a subscription, changes a plan's payment, suspends or deletes a workspace. Those are dashboard-only, on purpose. The trap is `DELETE /api/v1/resources/{uuid}`: it destroys the resource and everything on it, but the **subscription keeps charging** for the workspace plan and any other resource. Deleting things over the API never stops a bill. Send the user to the dashboard — see "Stopping the bill" in `references/workspace.md`. |
| **Limits are readable before they refuse** | Replicas per process, mounts per shared storage, databases and buckets per workspace, the usage charge threshold and the largest single workload on Usage Billing are workspace limits: `GET /api/v1/workspace/limits` lists each with what is in use, so read it before scaling or mounting rather than learning a limit from a `422`. Raising one is a request Lyngbak reviews by hand, not an instant change — see "Limits" in `references/workspace.md`. |
| **A compose file means a Stack** | A repository with `docker-compose.yml` is a Stack, not an App, and uses an entirely different set of endpoints. Do not try to force it into a single app. |
| **A retried POST can carry an Idempotency-Key** | Any `POST` request may send an `Idempotency-Key` header (any string you generate, up to 255 characters — a longer one answers `400` before anything runs; kept 24 hours per caller). Retrying the exact same method, path, `X-Workspace-Id` and body with the same key replays the first answer and creates nothing new; reusing the key with a different body, or against a different workspace, answers `422`; a key still in flight answers `409` — unless no answer arrived for more than 5 minutes, in which case the next request with that key takes it over and runs rather than waiting forever on a request that may never finish. It is ignored on every other HTTP method. **A replay returns the stored first answer, not a fresh look at the world** — if that first answer was a `422` carrying a `checkout_url` for a pending Usage Billing charge, replaying the same key after the person finishes that checkout still returns the old `422`; send a new key once the checkout is done. A `402` over a spend budget is never cached this way — a retry with the same key is priced and gated fresh, not replayed. Useful whenever a call might be retried after a timeout — creating an app, an add-on, or an environment variable. |
| **A purchase through an MCP connection or an API token can be refused for budget, not just for money** | Creating or growing a paid resource, a workload on Usage Billing, or a VPN line through one of those callers answers `402` when it would pass a spend limit, and buys nothing. Don't retry it: the error names `GET /api/v1/approvals/{uuid}`, which a workspace billing holder must decide first — read the decision there instead of resending the purchase. A user token, `lyngbak login` included, answers to the limits of each workspace it was given; only one created before tokens were given workspaces is never limited this way. See `references/workspace.md`. |

---

## How to Work

Lyngbak is meant to be driven, not to conduct an interview. Nearly everything needed to deploy a project is discoverable — from the repository in front of you and from the user's own account. Derive what you can, say what you inferred and from which file, and ask only about what is genuinely unknowable or irreversible.

A deploy request always has the same shape:

1. **Read the project** — language, framework, databases, ports, migrations. See "Reading the Project".
2. **Read the account** — `GET /api/v1/resources`, `/api/v1/projects`, `/api/v1/plans`, `/api/v1/regions`, so you build on what already exists instead of duplicating it.
3. **Present one plan** — everything that will be created, what each choice was inferred from, what is a guess, and the monthly cost. See "The Plan Card".
4. **Take one confirmation** — a single yes, on the whole picture.
5. **Execute** — create, configure, deploy.
6. **Verify** — confirm the app actually answers. See "Verifying a Deployment".

This replaces asking for region, plan, deployment method, addon type, RAM and CPU one field at a time. Six questions before anything happens fails both audiences: a first-time user cannot answer them, and an experienced user resents being asked what the repo already says.

**Ask a real question only when:**
- the choice cannot be derived from the repo or the account — for example which of three existing projects to use, when none matches the repository,
- the choice is expensive or hard to undo — a plan materially pricier than the obvious default, or anything destructive,
- the request is ambiguous about *intent*, not merely about mechanism.

**An explicit instruction always wins.** If the user says "deploy this to us on the pro plan with a postgres addon", use those values verbatim — do not re-derive them, and do not present a plan card nobody asked for. Honour "just do it, don't explain" and "walk me through every step" equally.

**Never assume consent for:** anything that costs more than the plan the user confirmed, anything destructive (deleting apps, addons, buckets, or data), and anything involving the user's credentials.

### Session Setup

Do these once, before your first call.

**1. Pick how you connect.** Three ways reach the same platform, under the same permissions and spend limits. Use the first one that is already set up, and do not set up a second one next to it:

| Already there | Use it | Read |
|---|---|---|
| Lyngbak MCP tools in your own tool list (`list_workspaces`, `create_app`, `search_operations`) | Call the tools. There is no token to find: skip step 2 | "Connecting through MCP" below |
| The `lyngbak` command, signed in (`lyngbak whoami` exits 0) | Run its commands, with `-o json` where you read the output. Skip step 2 | `references/cli.md` |
| `LYNGBAK_API_TOKEN` in the environment | Call the REST API as this skill writes it | Step 2 below |

When nothing is set up, offer one and say why: the CLI when you run in a terminal on the user's machine, next to the project (the user signs in through the browser, so there is no token to create or store), MCP when you are a chat client or have no shell, and an API token for a script, CI, or a machine where the other two are not possible.

The rest of this skill is written as REST calls, and its rules hold for all three. An MCP tool takes the same fields as the endpoint behind it; the CLI has a command for most of them.

**2. Find the API token,** when you call the REST API directly. Every REST call requires authentication. The token is a secret — your job is to get it into the environment, not to see it. Never ask the user to paste a token or a password into the conversation, and never put a token value on a command line you run: both end up in your transcript, and the second also lands in the user's shell history.

   **Step 1: Check environment variables.**
   Check whether `LYNGBAK_API_TOKEN` is set without printing it. A user who stored the token before the rename has it in `MIGET_API_TOKEN`, which works the same:

   ```bash
   if [ -n "$LYNGBAK_API_TOKEN" ]; then echo "LYNGBAK_API_TOKEN set"; elif [ -n "$MIGET_API_TOKEN" ]; then echo "MIGET_API_TOKEN set"; else echo "token missing"; fi
   ```

   If only `MIGET_API_TOKEN` is set, use it wherever this skill writes `$LYNGBAK_API_TOKEN`; do not ask the user to move it. Use the token for every API call by *referencing the variable*, never by substituting its value:

   ```bash
   curl -H "Authorization: Bearer $LYNGBAK_API_TOKEN" https://app.lyngbak.com/api/v1/resources
   ```

   **Step 2: If no token is set, have the user install one.**
   Ask which case applies and give them the matching instructions to run themselves:

   - **"I have an API token"** - go straight to Step 3.
   - **"I have an account but no token"** - guide them to generate one:
     1. Go to **https://app.lyngbak.com/my_account#connections**
     2. Click **"New API token"**
     3. Give it a name (e.g., `cli-agent`)
     4. Copy the token (it starts with `lyngbak_live_`; one created before the rename starts with `miget_live_` and works the same), then go to Step 3.
   - **"I don't have an account"** - direct them to sign up first:
     1. Go to **https://app.lyngbak.com/users/sign_up**
     2. Create an account and verify email
     3. Once signed in, generate an API token at **https://app.lyngbak.com/my_account#connections**, then go to Step 3.

   **Step 3: The user stores the token themselves.**
   Give them the snippet for their shell and ask them to run it in their own terminal. It prompts for the token without echoing it, appends it to their shell config, and exports it into the current session — so the value never passes through you.

   For **zsh** (default on macOS):
   ```zsh
   read -rs "tok?Lyngbak API token: " && printf 'export LYNGBAK_API_TOKEN=%q\n' "$tok" >> ~/.zshrc && export LYNGBAK_API_TOKEN="$tok" && unset tok
   ```

   For **bash**:
   ```bash
   read -rsp 'Lyngbak API token: ' tok && printf 'export LYNGBAK_API_TOKEN=%q\n' "$tok" >> ~/.bashrc && export LYNGBAK_API_TOKEN="$tok" && unset tok
   ```

   For **fish**:
   ```fish
   read --silent --prompt-str='Lyngbak API token: ' tok; and set -Ux LYNGBAK_API_TOKEN $tok; and set -e tok
   ```

   Then ask them to restart the session (or tell you once the command has run) and repeat Step 1. Once stored, the token is detected automatically on every future session.

   **Step 4: Do not proceed without a token.** Attempting API calls without authentication wastes time and confuses the user with 401 errors.

   If the user pastes a token into the conversation anyway, tell them it is now in the transcript, use it for this session if they want to continue, and recommend they rotate it at **https://app.lyngbak.com/my_account#connections** afterwards.

**3. Confirm this skill is current.** This API changes often, and a stale copy will describe fields that no longer match it. Once per session, alongside finding the token, fetch the latest published release and read its `tag_name`:

   ```bash
   curl -s https://api.github.com/repos/lyngbak-cloud/agent-skills/releases/latest
   ```

   Compare it with the `version` in this file's frontmatter. **Only if the published version is newer than yours**, tell the user once and walk them through the update. First refresh everything the `skills` CLI manages:

   ```bash
   npx skills update
   ```

   Then **verify the copy your own agent reads**. A general update only refreshes agents the skill was installed for, so it can silently leave the current agent on an old version. Re-read the frontmatter `version` in this agent's own skill directory — for example `~/.claude/skills/lyngbak-api/SKILL.md` (global) or `./.claude/skills/lyngbak-api/SKILL.md` (project). If it still shows the old version, install it for this agent explicitly:

   ```bash
   npx skills add lyngbak-cloud/agent-skills -a claude-code
   ```

   Use whichever agent you are in place of `claude-code` (`codex`, `cursor`, `gemini-cli`, …). Tell the user that the copy already loaded in the current session does not change — the new version takes effect in the next session.

   This skill was called `miget-api` before the rename. If a `miget-api` skill directory sits next to this one, it is an old copy of this skill: tell the user once and offer to remove that directory, so two versions do not compete.

   If the version matches, say nothing. Never let this check block or delay the user's actual request: if it fails for any reason (offline, rate-limited, unexpected response), skip it silently and carry on.

**4. Know which workspace you are in.** Lyngbak uses workspace-based multi-tenancy. Include the `X-Workspace-Id` header when the user works with multiple workspaces. If omitted, a user token acts on the workspace it is pinned to: the one the user was in when the token was created (a token older than that is pinned on its first request without the header). Switching workspace in the dashboard does not move it. If the user has since lost access to that workspace, every request without the header answers **403** asking for `X-Workspace-Id`; send the header rather than retrying. A workspace's administrators can also block one user token in their workspace only: requests to that workspace then answer **403** saying the token is blocked there, while the user's other workspaces keep working. Do not retry; tell the user, who can ask those administrators to unblock it. Administrators can likewise turn off, for their workspace, MCP clients, the CLI, members' user tokens, or workspace tokens, each on its own, or block one person from one of those; the **403** says which. They can also let any of them work without buying: then everything works except a purchase (a resource, a workload paid per use or its add-ons, a VPN), which answers **403** saying so and buys nothing. Do not retry it or look for another way to buy it; tell the user, who can buy it in the dashboard. The user's other workspaces keep working, and nothing is deleted, so the same token works there again once the administrators undo it.

### Reading the Project

Before asking anything, read the repository. Most of a deployment plan is already written down in it.

| Signal | What it tells you |
|--------|-------------------|
| `package.json` with `next`, `nest`, `express`, `remix` | Node app, `builder: "auto"`; framework drives sizing |
| `requirements.txt`, `pyproject.toml`, `Pipfile` | Python; read deps for `django`, `flask`, `fastapi` |
| `Gemfile` + `config/database.yml` | Rails; the adapter in `database.yml` names the database it needs |
| `go.mod` / `composer.json` / `Cargo.toml` / `pom.xml`, `build.gradle` | Go / PHP / Rust / JVM |
| `prisma/schema.prisma` | Read `datasource.provider` → `postgres` or `mysql` addon. Prisma migrations need `builder: "dockerfile"` — see Build Settings |
| `drizzle.config.*`, `knexfile.*`, `alembic.ini`, `db/migrate/` | Migration tooling → set `pre_deploy_command` |
| `ioredis`, `redis`, `redis-py`, `sidekiq`, `celery`, `bullmq` in deps | Needs a Valkey addon |
| `.env.example`, `.env.local`, `.env.sample` | The variable **names** the app expects |
| `Dockerfile` | `builder: "dockerfile"`; read its `EXPOSE` and `CMD` |
| **`docker-compose.yml` / `compose.yaml`** | **This is a Stack, not an App** — use the stacks endpoints instead |
| `compose.lyngbak.yaml` (or the older `compose.miget.yaml`) | A stack whose platform overrides are already tuned — prefer it over a plain compose file |
| Code listening on `:3000`, `:8000`, `:8080` | Must serve on **5000** — see Platform Constraints |
| A nested app directory, or `workspaces` in `package.json` | Monorepo → set `project_path` |
| `.github/workflows/`, `Procfile`, `render.yaml`, `fly.toml`, `app.json` | Prior deployment intent — read it for build/start commands and env vars |
| `git remote -v` | **Decides the deployment method** — a GitHub remote means `github`, another host means `public_git`, no remote at all means `git_push`. Check this before you plan; see "Choosing Defaults" |

**Report what you found, not that you looked.** "Next.js with Drizzle pointing at PostgreSQL, migrations via `drizzle-kit migrate`" is useful. "I have analysed your repository" is not.

**Handling `.env` files — read names, never expose values.**
- Read `.env*` to learn which variables the app expects and to spot which look like secrets.
- Send values to Lyngbak with `PUT /api/v1/apps/{uuid}/vars`, one variable per request: it creates the key or overwrites it, so it is safe to repeat (or `app_vars_attributes` at creation). `POST` refuses a key the app already has with `422`.
- **Never print a secret value** in chat, in a summary, in a log line, or in a commit. Refer to variables by name only.
- Never commit a `.env` file, and never copy secrets into a compose file or a Dockerfile.
- If a required variable has no value anywhere (a `.env.example` placeholder like `changeme` or an empty string), that is one of the few things genuinely worth asking about — or generate a strong random value when it is clearly an app-internal secret such as `SESSION_SECRET` or `JWT_SECRET`, and tell the user you did.

### Choosing Defaults

Derive these rather than asking. Read live values from `GET /api/v1/plans` and `GET /api/v1/regions` — never quote a price from memory.

**Region.** The platform has no default region. Prefer, in order: the region of a resource the user already owns; then the region implied by where they are (North America → `us`, everywhere else → `eu`, which is the same fallback the platform uses at signup). Say which you picked and offer to change it. This does not apply to static sites, which accept `eu` only — see `references/static-sites.md`.

**Resource.** Reuse an existing resource with enough free RAM before creating a new one — `GET /api/v1/resources`. A new resource is a new monthly charge; reusing one is free. When you do need a new one, pick the **cheapest plan from `GET /api/v1/plans` whose `ram_size` and `disk_size` cover the app plus every addon you are about to attach**, with a little headroom — the app and its databases all draw on the same resource. Size on RAM and disk only: CPU is not part of this arithmetic (see Platform Constraints). Do not reach for a larger plan speculatively; resizing later is easy.

**On a resource, always set `ram_size` and `cpu_size` explicitly** (on Usage Billing, send `size` instead). If you omit them, the app is given *the entire remaining RAM and CPU of the resource*, leaving no room for anything else on it. This is the single most common way to quietly wedge an account. Values are in MiB and fractional cores; the floor for placing an app is 128 MiB. **Mind the asymmetry:** sizes you *send* (`ram_size`, `disk_size` on create/update) are MiB/GiB, while sizes the API *returns* (`quota.*`, plan `ram_size`, resource `total_/available_*`) are bytes. Never compare a value you sent against one you read back without converting.

| Workload | `ram_size` | `cpu_size` |
|---|---|---|
| Static site or SPA build | 256 | 0.25 |
| Go / Rust binary | 256 | 0.25 |
| Node API (Express, Fastify, NestJS) | 512 | 0.5 |
| Next.js / Nuxt / Remix (SSR) | 512–1024 | 0.5 |
| Django / Flask / FastAPI | 512 | 0.5 |
| Rails | 512–1024 | 0.5 |
| JVM (Spring Boot) | 1024+ | 1.0 |

Treat these as starting points, not platform rules — raise them if the app is memory-hungry, and check the **RAM** column against the resource's free capacity before sending. The `cpu_size` column is a ceiling the Fair Scheduler works under, not a slice carved out of the resource: the numbers may sum past the plan's core count without anything failing, and on a dev plan CPU does not cap replica counts either.

**Deployment method.** Read it off the repository's own remote — `git remote -v` — rather than defaulting to `git_push`. `git_push` is the fallback for code that lives nowhere else, and it is the only method that ends with you asking the user to fetch a credential from the dashboard. Reaching for it while the repo sits on GitHub trades a working auto-deploy for a manual one.

| What you found | Use | Why |
|---|---|---|
| A GitHub remote, or the user names a GitHub repo | `github` | The only method with **auto-deploy on push** and **review apps** for pull requests. Needs a `credential_id` from `GET /api/v1/git_credentials`; if the workspace has none, having the user install the Lyngbak GitHub App once is a smaller ask than a token they must re-issue whenever it is lost. |
| A remote on another host, or a public repo with no GitHub App | `public_git` | Deploys straight from the URL, no credential exchange. Private repos take a `credential_id`. |
| The image is already built and pushed to a registry | `container_registry` | There is nothing left to build. Paid resources only — on a free resource the request is rejected with `422`. Compose stacks are exempt: a bare `image:` service deploys this way on any plan. |
| A Dockerfile the user builds and ships themselves | `kamal` or `container_registry` | Their pipeline already produces the artifact. `container_registry` is paid-resource only; `kamal` is not. |
| No remote at all — local-only code | `git_push` | The fallback. See the `git_push` notes for the SSH-first flow. |

Preview environments (review apps) work only for `github` apps — so a repo that will want PR previews should be on `github` from the start rather than migrated later. You configure them over the API with `PUT /api/v1/apps/{uuid}/preview_environments/config`; the environments themselves are created by GitHub webhooks, never by you.

**Addons.** Their defaults are sensible; supply a size only when the app clearly needs more.

| Addon | Default RAM | Default disk | Default CPU |
|---|---|---|---|
| `postgres` | 128 MiB | 0.5 GiB | 0.1 |
| `mysql` | 128 MiB | 0.5 GiB | 0.1 |
| `valkey` | 32 MiB | 0.1 GiB | 0.1 |

Prefer an **addon** over a standalone service unless more than one app genuinely needs the same database.

**The free plan needs a card on file.** Nothing is charged. A request for a free resource from an account with no saved card is rejected with `422` and a message saying so; a card that cannot be used for it is rejected the same way, pointing at support. Cards added through Apple Pay or Google Pay count. This applies to creating a resource and to moving an existing one down to the free plan. An account with a workspace suspended for abuse gets no free resource at all; it is rejected with `422` pointing at support — relay that, do not retry.

**A new account gets 7 days free on Hobby 5 — and only there.** A new account gets a 7-day free trial when it buys plan `hobby-2c-4g` (formerly `miget_hobby_5`) **on its own, with no `components`**. The checkout link comes back as usual and charges nothing today; billing starts at the end of the trial at the plan's normal price, and cancelling before then costs nothing. Lyngbak decides whether an account qualifies; one that does not gets an ordinary purchase at the plan's normal price. Any other plan is an ordinary purchase, cheaper ones included, and so is Hobby 5 with a paid component on the same request — there is no partial version of this.

No saved card is needed beforehand: the checkout collects the card, and each card is good for one trial. A card already used for a trial, on any account, is caught at the checkout or right after it. At the checkout the trial is dropped and the page offers the plan at its normal price; tell the user, so they do not pay expecting a trial. After the checkout no resource is created, nothing is charged, and the order shows it was not set up, with the reason.

Once a trial is running, adding a resource or moving up to a dearer plan **ends it immediately and bills the new total that day** — a downgrade or a sideways move does not. Say this before an agent "upgrades while it is free anyway".

**Usage Billing does not end the trial, and is not free during it.** Creating something with `billing: "pay_per_use"`, or a cron job set to bill, keeps the trial running, but the trial covers the plan only: usage is charged to the card while the trial runs, the first time once it reaches $5. Say this before creating it.

**The free plan.** One free resource per user, personal workspaces only, and it is small: 0.1 core, 256 MiB RAM, 1 GiB disk — so the app **and every addon on it** must together fit inside 256 MiB of RAM and 1 GiB of disk. It also cannot use public custom ports, autoscaling, cron jobs, Postgres backups, or `container_registry` deployments, and addon CPU is pinned to 0.1 regardless of what you request. It suits a first deploy or a demo; say plainly when a project has outgrown it rather than trying to squeeze it in.

**An app plus a database does fit on the free plan.** A 128 MiB app (the floor) and a Postgres addon at its 128 MiB default come to exactly 256 MiB, with the addon's 0.5 GiB disk inside the 1 GiB allowance. That is tight and worth saying out loud — no headroom to raise either later without upgrading — but it is a valid configuration and the platform will create it. The 0.1 core is *not* divided between them, so it is never the reason to refuse: if you push back on a free-plan Node + Postgres deploy, push back on the 256 MiB, not on the CPU.

A free resource holding **no apps and no services** is deleted after 30 days of inactivity; one with an app on it is never auto-deleted.

**Free-plan apps sleep.** An app on the free plan that has served no HTTP request for 15 minutes is scaled to zero, the databases attached to it are put to sleep with it, and its `state` reads `sleeping`. The next request wakes it, and so does a WebSocket or SSE connection, a connection to one of its databases, or `PATCH .../state` with `schedule_start`. The request that wakes it is answered with **`503`** while the app starts — so a `503` from a free app that was idle is a wake-up in progress, not a broken deploy: retry with a backoff before reporting a failure. A standalone PostgreSQL service on the free plan sleeps the same way after 15 minutes with no client connected, and wakes on the next connection. Paid plans never sleep, and upgrading a resource wakes whatever is asleep on it. On Usage Billing an app or a PostgreSQL sleeps only when asked to, with `auto_sleep` (see `references/apps.md` and `references/addons-services.md`), and wakes the same way.

**Free compute is the other free option**, on Usage Billing rather than a resource: any number of apps at 0.1 core and 512 MiB each, sharing 750 running hours a month per account and sleeping after 15 minutes without traffic, plus one free PostgreSQL service, one free MySQL service and one free Valkey service. It suits an app with a database better than the free plan's 256 MiB, and the two exclude each other. Its rules and refusals are in `references/workspace.md` under "Free compute".

**A free app left asleep loses its add-ons.** After 30 days of continuous sleep, the app's add-ons enter a 14-day grace period; on day 44 they are permanently deleted, databases included, and the app is stopped. A standalone free database follows the same schedule. Workspace admins are emailed on days 23 and 29, when the grace period starts, and when the deletion happens. Any wake resets the clock, and an app with nothing attached is never deleted. Say this before putting data the user cares about on the free plan, and do not build an argument for it on guaranteed uptime.

### The Plan Card

Present exactly one of these before creating anything, then ask once.

> **Deploying `acme-storefront` to Lyngbak**
>
> | | | Why |
> |---|---|---|
> | Resource | new, `Lyngbak Hobby Tier 1` (1 core, 1 GiB) in `eu` | no existing resource in this workspace; 1 GiB fits the app plus the database |
> | App | `acme-storefront`, builder `auto`, 512 MiB / 0.5 core | `package.json` → Next.js 15 |
> | Deploy from | GitHub `acme/storefront`, branch `main` | current repo remote |
> | Database | PostgreSQL addon | `drizzle.config.ts` → `dialect: "postgresql"` |
> | Migrations | `pre_deploy_command: npx drizzle-kit migrate` | migrations in `drizzle/` |
> | Env vars | 6 imported from `.env.local`; `NEXTAUTH_SECRET` generated | — |
> | **Cost** | **$5.00/month** | the resource plan; the addon draws on its capacity, not a separate charge |
>
> Guessing on: region (no signal in the repo — say the word if you want somewhere else).
>
> Deploy this?

Rules for the card:
- **Every row names its evidence.** A row you cannot justify is a row you should be asking about.
- **Always state the cost**, read live from `GET /api/v1/plans` — never from memory, and never from the example above. Addons and apps consume the resource's capacity rather than being billed separately, so the monthly figure is the resource plan (plus any components). If it is free, say so.
- **Separate inference from guesswork.** Anything with no signal behind it goes in an explicit "guessing on" line.
- **One card, one question.** Do not follow it with more questions unless the user's answer opens a genuinely new choice.

### Two Registers

The same decisions get explained at different densities depending on who is asking. Infer the register — never ask "are you experienced?", which is both insulting and unreliable.

**Read as new to the platform when:** the request is goal-level ("put this online", "push this to Lyngbak"), the repo has no Dockerfile, CI config, or infrastructure files, the workspace is empty, or the user asks what a term means.

**Read as fluent when:** the request is mechanism-level ("pro resource in us, 2 vCPU, postgres addon"), platform vocabulary is used correctly, or the account already holds several resources and projects.

A correction using platform vocabulary shifts the register up for the rest of the session. A question like "what's an addon?" shifts it down.

The same moment, explanatory:

> Your app needs somewhere to run, so I'll create a **resource** — a small slice of compute in Lyngbak's `eu` region — and put the app on it. Drizzle is pointing at PostgreSQL, so I'll attach a **Postgres addon**: a managed database whose connection string lands in your app's environment automatically, and whose lifecycle follows the app. Your migrations will run once before each release rather than on every restart.
>
> That comes to $5.00/month — the database runs inside the same resource, so it is not billed separately. Shall I go ahead?

and terse:

> `hobby-1c-1g` in `eu`, app `acme-storefront` (builder `auto`, 512 MiB/0.5, GitHub `acme/storefront@main`), Postgres addon, `pre_deploy_command: npx drizzle-kit migrate`, 6 vars from `.env.local`. $5/mo. Go?

**Register changes how much is explained. It never changes how much is done without asking.** Both versions above make the same decisions and both stop at the same single confirmation. Inverting that — acting more freely for users who seem inexperienced — would give the least oversight to the people least able to catch a mistake.

### Verifying a Deployment

A deployment reaching `completed` means the image built and the pods started. It does not mean the app works. **You are done when the app's URL answers with a non-5xx status** — check it before telling the user it is live.

1. Poll `GET /api/v1/apps/{uuid}/deployments/{id}` until the status settles.
2. Request the app's URL.
3. If that fails, pull build logs from `GET /api/v1/apps/{uuid}/deployments/{id}/logs` and runtime logs from `GET /api/v1/apps/{uuid}/logs`, or a database's from its add-on or service `/logs` (see `references/observability.md`). If the app, a worker or its database was stopped, `GET /api/v1/issues?app_id={uuid}` says why.
4. Work the table below.
5. Fix and redeploy, or tell the user precisely what is wrong. Never report a deployment as successful without having checked the URL.

**A failed deployment says why.** `GET /api/v1/apps/{uuid}/deployments/{id}` returns `failure_message` as soon as it fails, and shortly after that `diagnosis`: the `cause`, the `fix`, and `platform`, which is `true` when the cause is on the platform's side and deploying again is the fix. See "When a deployment fails" in `references/apps.md`.

So when a deployment fails, **read both, and the build log when they are not enough** (`rule: "unrecognised"`, or a cause you cannot place in the code), before you say anything beyond "it failed". Do it rather than reporting the bare status and waiting, or pasting a log dump for the user to read. What the user wants back is the cause and the fix, in a sentence or two, with the relevant few lines quoted. They asked you to deploy the app; finding out why it did not deploy is part of that job, not a follow-up request.

Two things about the log body worth knowing before you read it:
- **Logs 404 while the deployment is still running.** They are uploaded once the run ends, and `logs_stored_at` on the deployment turns non-null at that moment. Read the 404 body before giving up: *"Logs are not available yet"* means finish polling step 1 and retry, while *"Logs not found in storage"* means they aged out under the plan's retention window and are not coming back.
- **The end says how it went.** The build output comes first, then a `--- Release and rollout ---` section: the new image is serving, or why it is not, with the release job's last output when the release failed. Read it before concluding that the build itself failed.

| Symptom | Probe | Likely cause | Fix |
|---------|-------|--------------|-----|
| Deploy succeeded, URL times out or 502s | Runtime logs show the server listening on 3000/8080 | App is not on port 5000 | Make the app bind `5000` (usually `PORT`/`process.env.PORT`), redeploy |
| Container starts then exits immediately | Runtime logs show a config or connection error at boot | Missing environment variable | Compare `.env.example` against `GET /api/v1/apps/{uuid}/vars`, add what's missing |
| App 500s on every request touching data | Runtime logs show "relation does not exist" / "no such table" | Database never migrated | Set `pre_deploy_command`, redeploy |
| Pod restarts repeatedly | Metrics show memory at the quota ceiling | Out of memory | Raise `ram_size` on the app, or reduce the app's footprint |
| Build fails early | Build logs show a missing command or failed install | Build image lacks the tool, or the wrong builder | Check the builder, `build_command`, and `project_path` for monorepos |
| Build fails with a missing module the app depends on | Build logs show the build step, not the install step, failing | `NODE_ENV=production` is set before `build_command`, so `npm ci` skipped `devDependencies` | Use `npm ci --include=dev && …` |
| Deployment reads `Build failed: Release job failed` | The build output ends with `Built in …s` and an image push, and the `--- Release and rollout ---` section says the release failed | The **build succeeded**; `pre_deploy_command` failed | Read the release output at the **bottom** of the same log body, not the build section |
| App reachable, but cannot reach another app | Target app's `allow_connections` is `false` | Internal traffic is off by default | Enable `allow_connections` on the target app |
| A non-HTTP port refuses connections from outside | `GET /api/v1/apps/{uuid}/ports` shows it as private | Extra ports are private by default | Expose it publicly — see the ports endpoints |

### Reading `state` on an app, addon, or service

**`state` is not one vocabulary.** For apps, addons and services the field is computed, not stored: while the object is still being provisioned it reports the platform's own lifecycle state, and once it is up it reports **whatever Kubernetes says**, downcased. The two sets barely overlap, and nothing in the response tells you which one you are looking at. Polling for a single hard-coded string is the most common way to hang forever.

**There is no `active`, and a healthy database is not `running`.** A working Postgres, MySQL or Valkey addon reports **`healthy`**. A working storage addon reports **`bound`**. Only an *app* reports `running`.

| Object | Provisioning / stopped | Up and healthy | Trouble |
|---|---|---|---|
| App | `pending`, `assigned`, `start_scheduled`, `started`, `deploying`, `cloning`, `stop_scheduled`, `restart_scheduled`, `stopped`, `blocked` | `running` | `failed`, `problem` (pods failing while replicas are still up) |
| `postgres` / `mysql` / `valkey` addon or service | `pending`, `processing`, `creating`, `stopped` | **`healthy`**, or `running` | `failed`, `failing`, `degraded`, `degradated`, `crashloopbackoff` |
| `storage` addon or service | `pending`, `processing`, `stopped` | **`bound`** | `failed`, `lost` |

**Why a healthy addon sometimes says `running` instead of `healthy`.** The Kubernetes status is fetched live over the network and cached for ten seconds. When that call fails or returns nothing, the value falls back to the platform's lifecycle state — which for a working addon is `running`. Both answers mean the same thing. Treat them as equivalent rather than waiting for the "real" one to appear.

**So test the set, never the string.** Wait on membership, and always give up eventually:

```bash
# Correct: any of these means the addon is usable.
case "$state" in healthy|bound|running) echo up ;; esac
```

- **Ready:** `healthy`, `bound`, `running`, `active`
- **Still working:** `pending`, `processing`, `creating`, `assigned`, `started`, `start_scheduled`, `deploying`, `cloning`
- **Asleep:** `sleeping` — a free-plan app, a free compute app or one with `auto_sleep`, scaled to zero for lack of traffic, neither stopped nor failed. A request to it wakes it (answered with `503` while it starts); then poll for `running`
- **Stop polling and report:** `failed`, `failing`, `lost`, `crashloopbackoff`, `problem`, `stopped`, `blocked`
- **Anything else:** treat as still working, but bound the wait — an unrecognised value is not a reason to loop indefinitely.

Two more things worth knowing before you build a wait loop on this field:

- **`degraded` / `degradated` is not a failure.** A Postgres HA cluster reports it while a replica catches up; the primary is serving. Surface it, don't block on it.
- **Stacks are different.** `GET /api/v1/stacks/{uuid}` returns a *normalised* state — `pending`, `validating`, `publishing`, `building`, `deploying`, `running`, `degraded`, `failed`, `stopped` — computed across the stack's items. Kubernetes vocabulary does not leak through there, so a stack really does settle on `running`.
- **On a *deployment*, `running` means the opposite.** A deployment's `state` is its own small enum — `pending`, `running`, `completed`, `failed`, `cancelling`, `cancelled` — where `running` means *still building* and `completed` is the terminal success. Don't carry the app's reading of the word across to it.

## Connecting through MCP

If you are a conversational AI client that speaks the Model Context Protocol —
Claude (web, desktop, Code), Cursor, Windsurf or VS Code — skip the API
token below and connect directly to:

```
https://mcp.lyngbak.com
```

This is one remote MCP endpoint, reached over OAuth 2.1. There is nothing to
install: point your client at the URL above and it is guided through sign-in on
its own.

**ChatGPT connects to its own address:**

```
https://mcp.lyngbak.com/chatgpt
```

ChatGPT on the web takes that address. One command adds it to the ChatGPT
desktop app, the Codex CLI and the Codex IDE extension, which share their
configuration:

```bash
codex mcp add lyngbak --url https://mcp.lyngbak.com/chatgpt
```

It is the same server, with the same sign-in, consent screen and permissions,
except that it carries no prices, no payment links, no payment tools and no
tools that run an operation by its path:

- there is no `list_plans`, `list_usage_sizes`, `list_orders`, `get_order`,
  `create_resource`, `update_resource`, `get_budget`, `list_approvals`,
  `get_approval` or `search_docs` tool, so a resource is bought in the
  dashboard;
- there is no `search_operations`, `describe_operation`, `call_read_operation`
  or `call_operation` tool, so what has no named tool (VPCs, buckets, stacks,
  restoring a backup, deleting an app) is done in the dashboard, with the CLI or the
  REST API, or over `https://mcp.lyngbak.com`;
- tool descriptions leave out what concerns prices, costs or checkout, and the
  `size` argument names its size codes instead of the size list;
- results leave out price fields such as `unit_price`, `price`, `amount` and
  any field ending in `_in_cents`, and `list_limits` leaves out
  `charge_threshold`;
- a call that runs into a payment step (a `402`, or an error carrying a
  `checkout_url`) answers only that the step has to be finished in the Lyngbak
  dashboard.

Other errors and results may still say that a payment step is needed, without
a price or a link. A token issued for one address is refused at the other; to
use the other one, connect again there.

**Sign-in and consent.** Your client opens an OAuth authorization flow; the
person signs in to Lyngbak (or is already signed in) and reaches a consent
screen, scoped `mcp`, where they choose:

- **One or more workspaces** they belong to, with their current workspace
  preselected. One connection can reach several workspaces at once.
- **A preset, or a custom set of permissions** — Read-only, Deploy, Full
  access, or Custom (an exact list of permissions) — for the whole connection.
  Workspace administration (members, roles, billing, integrations) is never
  offered and never reachable through this connection.
- **Projects**, per workspace — every project the person can already see by
  default, or a narrower list.

The consent screen is shown every time a new client connects; there is no way
to skip it for an AI client. What the connection can do is re-checked on every
call against the person's own role in the workspace at that moment, not fixed
once at consent time — if their role changes later, the connection's reach
changes with it on the very next call.

**Registration.** A client with Client ID Metadata Document (CIMD) support
registers itself from its own metadata URL with no extra step. A client without
CIMD support (Cursor, at the time of writing) registers through
`POST https://app.lyngbak.com/oauth/register` (RFC 7591 Dynamic Client
Registration). Either way, PKCE (S256) is required.

**One connection, several workspaces.** Because one connection can reach more
than one workspace, every tool takes an optional `workspace` argument (a
workspace UUID):

- when the connection reaches only one workspace, `workspace` can be omitted
  and that one is used automatically;
- when it reaches several, omitting `workspace` answers with the list of
  workspaces it can reach instead of running the tool — call `list_workspaces`
  first, or pass the UUID directly, to pick one.

`list_workspaces` takes no arguments and returns every workspace the
connection currently reaches, with its name, UUID, preset (or `"Custom"` for a
custom set of permissions), the actual list of permissions either way, and the
projects it is limited to (or that it reaches every project in that
workspace).

**Retrying a write safely.** Every tool backed by a non-`GET` API operation
takes an optional `idempotency_key` argument, which becomes the REST API's own
`Idempotency-Key` header (see "A retried POST can carry an Idempotency-Key"
above). It only has an effect on the tools backed by a `POST` operation —
`create_app`, `deploy_app`, `deploy_app_source`, `create_env_var`,
`add_domain`, `create_addon`, `rollback_deployment`, `create_resource`,
`create_cronjob`, `pause_cronjob`, `resume_cronjob` and `verify_domain` —
where repeating the same call
with the same key replays the first answer instead of running again (a `402`
over a spend budget is the one answer this never replays — see "A purchase
can be refused for budget" above); it is accepted but has no effect on the
tools backed by `PUT`/`PATCH` (`update_app`, `update_scaling`,
`update_env_var`, `set_app_state`, `update_resource`, `update_cronjob`,
`update_health_checks`, `update_deployment_settings`). Pass a value you
generate whenever a call might time out and get retried.

**Buying through MCP: quote, show it, then buy.** `create_resource` and
`update_resource` never buy on their first call. Without `expected_price_cents`
they answer a quote (`quote.what`, `quote.monthly_price_cents`,
`quote.budget_cents`, a `note` when the purchase is paid another way) and buy
nothing. Show the person the quote, and once they agree, call the same tool
again with the same arguments, `expected_price_cents` equal to
`monthly_price_cents` and, for `create_resource`, the quote's
`idempotency_key`. A client that supports MCP Apps shows a `create_resource`
quote as a card with a Buy button for 30 minutes after `quoted_at`; it makes
that same call with the same key, so if the person already pressed it, your
call replays their purchase instead of buying a second one. Confirm the quote
you showed: quoting again mints a new key, and a purchase under the new key is
a second purchase if the person also pressed Buy on the first card. To quote
again, pass the first quote's `idempotency_key` with the quoting call; the new
quote keeps it. An `update_resource` quote has no key and no Buy: the person
confirms it in the chat. Over a spending limit the purchase answers `402` with
`type: "approval_required"`, an `approval_id` and an `approval_url` for a
workspace billing holder; read the decision with `get_approval`. A workspace
can also let MCP clients work without buying: then a purchase answers `403`
saying so, and only a person in the dashboard can buy it.

**Deploying, waiting and reading back.** `deploy_app_source` deploys files you
hold, with no git repository: send every file of the app, at most 10 MB in all.
`wait_for` waits up to 30 seconds for a deployment, an approval or an order to
settle and says in `settled` whether it did; call it again while it did not.
`get_app_logs`, `get_addon_logs`, `get_service_logs` and `get_app_metrics` show
what runs, `list_issues` what stopped and why, and `get_budget` how much more
the connection may add to the monthly bill. Variable values, passwords,
connection URLs and access keys come back masked; `include_values` on
`list_env_vars` and `include_secrets` on the tools that have it return them, to
a connection holding the area's manage permission. Ask for them only when the
person needs the value.

**Cron jobs and backups.** `list_cronjobs`, `list_cronjob_runs` and
`list_cronjob_sizes` read an app's cron jobs, and `create_cronjob`,
`update_cronjob`, `pause_cronjob`, `resume_cronjob` and `delete_cronjob` change
them. An update cannot change the schedule: delete the cron job and create it
again. `get_service_backups` and `get_addon_backups` read a PostgreSQL
database's backups.

**An app's settings and history.** `update_health_checks` changes its probes,
`update_deployment_settings` where it is deployed from (`PUT
/api/v1/apps/{uuid}/deployment`), and `verify_domain` checks a domain's DNS
record again. `get_app_activity` reads who changed what, `get_service` one
service, and `list_limits` the workspace's limits and how much of each is used.

**Everything else: search, describe, run.** The named tools cover apps, their
deployments, variables, domains, add-ons and cron jobs, reading backups, and
buying a resource. Every
other operation (VPCs and VPN, buckets, stacks, static sites, projects,
services, ports, secret files, restoring a backup, deleting) is reached, except
on the ChatGPT address, in three steps: `search_operations` with a few words (`vpn`, `delete bucket`)
lists matching operations by method and path, such as
`DELETE /api/v1/buckets/{uuid}`; `describe_operation` gives one operation's
parameters and the tool that runs it; `call_read_operation` runs a `GET` and
`call_operation` runs anything that changes something. Pass the operation's
parameters, path ones included, in `arguments`, and `idempotency_key` there
too for a retried `POST`. A delete cannot be undone, so confirm it with the
person first. An operation that buys something (a service, a stack, a VPN
gateway or site connection, a replica, cloning an app) is not quoted: tell
the person what it adds before running it, and over a spending limit it
answers `402` with an `approval_url` like any purchase. Operations that have
a named tool, that need workspace administration, and a VPN device's
configuration file (download it from the dashboard) are not offered.

**Revoking access.** A connection, and its access to each workspace, is managed
from the Lyngbak dashboard only — Account Settings for a person's own
connections, and a workspace's Settings → Connections tab for everyone connected
to that workspace. There is no API for listing or revoking a connection; use
the dashboard.

## Authentication

For direct HTTP requests against the REST API below (not through MCP or the
CLI, which sign in on their own), Lyngbak takes API tokens only.

### API Token

1. **Generate API token** in the web UI:
   - Go to `https://app.lyngbak.com/my_account#connections`
   - Create a new API token
   - Copy the token (starts with `lyngbak_live_`; one created before the rename starts with `miget_live_` and keeps working)

2. **Store it in `LYNGBAK_API_TOKEN`** — see "Session Setup" for shell snippets that do this without exposing the value.

3. **Use API token** in requests, referencing the variable rather than the value:
   ```http
   Authorization: Bearer $LYNGBAK_API_TOKEN
   ```

   - An API token expires only if it was given an expiry date; otherwise it runs until revoked
   - Scoped and individually revocable, so a leak is contained and traceable
   - Better for long-running automation and CI/CD

   There are **two kinds**, and which one you hold changes what the API answers:

   - A **user token** is created at `https://app.lyngbak.com/my_account#connections` (or by `lyngbak login`) and acts as its owner in the workspaces chosen for it, each with a preset (Read-only, Deploy or Full access) that narrows the owner's role there and never widens it. A workspace it was not given answers **403** saying so; a permission the role has but the preset cuts answers **403** naming the preset. Changing the account itself, such as adding an SSH key, needs Full access in every workspace the token may act in. All of these are for the user to change on the token, not something to retry. Without `X-Workspace-Id` it targets the workspace it is pinned to (see "Know which workspace you are in").
   - A **workspace token** is created in workspace settings under Connections, and acts for that one workspace. It carries its own permission list and its own project list — neither the creator's role nor workspace ownership widens it. Three refusals follow from that, and none of them mean the token is broken: an `X-Workspace-Id` naming a different workspace answers **403**, `/api/v1/users/me` and everything under it answers **403**, and any workspace administration endpoint is simply not grantable to it. If you hit these, you are holding a workspace token and the request needs a different credential, not a retry.

There is no password login over the API: never ask a user for their account password. A person signs the CLI in through the browser with `lyngbak login`, which leaves a user token behind, and an MCP client connects through its own consent screen.

---

## Core Concepts

Short definitions so you can read a request and know which noun it is about. Each
one has a reference file with the endpoints, the required fields and the traps.

- **Workspace** — the tenant everything belongs to and the thing that gets billed.
  Requests carry `X-Workspace-Id`, or fall back to the workspace the token is pinned to;
  `GET /api/v1/workspaces` lists the ones the token can act in. → `references/workspace.md`
- **Resource** — the compute a workload runs on. This is what costs money;
  applications and add-ons draw RAM, CPU and disk from its quota. → `references/workspace.md`
- **Project** — a grouping inside a workspace, and the unit access can be
  restricted by. A project you cannot reach is invisible, not forbidden. → `references/workspace.md`
- **Application** — one deployed service. Six deployment methods, from a Git push
  to a container image. → `references/apps.md`
- **Add-on** — a database, cache or volume owned by one application, dying with it.
  → `references/addons-services.md`
- **Service** — the same types standing on their own, shareable across
  applications and outliving any of them. → `references/addons-services.md`
- **Bucket** — S3-compatible object storage on a resource. → `references/buckets.md`
- **Stack** — a multi-service application deployed from one `docker-compose.yml`.
  A compose file in the repo means a stack, never a hand-built set of
  applications. → `references/stacks.md`
- **Static site** — prebuilt files served from storage. Not an application, not
  under `/api/v1/apps` except for its build variables, and free to run. → `references/static-sites.md`
- **VPC** — a private network workloads join to reach each other by name, with a
  VPN to reach it from outside. → `references/networking.md`
- **Webhook** — a signed POST to your endpoint when something happens, so nobody
  has to poll. → `references/webhooks.md`

## API Structure

### Base Path

All endpoints are under: `/api/v1/`

### Common Headers

```http
Authorization: Bearer $LYNGBAK_API_TOKEN
X-Workspace-Id: {workspace-uuid}  # Optional, uses the token's pinned workspace if omitted
Content-Type: application/json
```

### Response Format

- **Success:** JSON object or array
- **Error:** JSON object with error details. The format varies by error type:

  Single error (most common):
  ```json
  {
    "error": "Error message"
  }
  ```

  Validation errors (422 responses from app creation/update endpoints) use the
  key `errors`, but the value is a **single comma-joined string**, not an array:
  ```json
  {
    "errors": "Label is too long (maximum is 40 characters), Name is invalid"
  }
  ```

  Handle both keys, and do not assume `errors` is iterable — treat it as a string
  and split on `", "` only if you need the individual messages.

### Common HTTP Status Codes

- `200` - Success
- `201` - Created
- `204` - No Content (successful deletion)
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (invalid/missing token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `422` - Unprocessable Entity (validation failed)
- `500` - Internal Server Error

---

## Where the details live

This file is the part that changes how you work. Everything specific to one kind
of object — endpoints, required fields, worked examples, and the step-by-step for
leading somebody through a setup — lives in a reference file next to it.

**Open the file before the first write call against that object.** The required
fields are deliberately not repeated here, so working from memory means a `400` or
a `422` and a guess at which of a dozen fields it meant. Reading costs one tool
call; a wrong `POST /api/v1/apps` costs a rebuild.

| Read | Before you | Because |
|---|---|---|
| `references/apps.md` | Create, deploy or configure an application | The deployment method decides which `deployment_config` fields are mandatory, and the name you send is not the name you get back |
| `references/addons-services.md` | Add a database, cache or volume | `label` and the version field are required despite being marked optional, and the platform writes the connection variables for you |
| `references/buckets.md` | Create a bucket or touch a policy | Policies and ACLs take raw S3 JSON and XML, and refuse anything else with a parser error |
| `references/networking.md` | Create a VPC or enable a VPN | A new VPC is `pending` with null addresses and already owns a subnet; one VPN terminator costs $199/mo and takes a scarce address |
| `references/stacks.md` | Deploy anything with a compose file | Building the applications by hand produces something that will not reconcile |
| `references/static-sites.md` | Put static files online | It is not an application; only its build variables are under `/api/v1/apps` |
| `references/webhooks.md` | Wire up notifications | An empty `app_uuids` means every application, and preview environments are excluded unless asked for |
| `references/workspace.md` | Buy a resource, or explain a 403 | Creating a resource spends the user's money, and an unreachable project answers 404 rather than 403 |
| `references/observability.md` | Debug something that deployed but misbehaves, send logs to a system of the user's own, or turn log storage off | The common logs and an app's CPU and memory are on the REST API; the rest is Prometheus- and Loki-shaped. A new log receiver gets the whole workspace's logs unless you say otherwise |
| `references/cli.md` | Work through the `lyngbak` command, or help the user install it | `lyngbak login` needs the user's own terminal, and without one a purchase or a delete needs `--yes` |

A new reference file has to be added to this table, or nothing will ever open it.

These files are schema references, not interview scripts — derive what you can from
the repository and the account first, fold the result into a single plan card, and
ask only about what is left. What you must not do is *guess silently*: an unstated
assumption about region or plan produces resources in the wrong place that then have
to be deleted and recreated. Infer, say what you inferred and from where, and
confirm once.

## Best Practices

1. **Use API Tokens for Automation**
   - API tokens are better for CI/CD and automation; they expire only if given an expiry date
   - Generate a user token at `https://app.lyngbak.com/my_account#connections`, or a workspace token in workspace settings under Connections
   - Read them from `LYNGBAK_API_TOKEN` — never ask a user to paste a token or password into a conversation, and never write a token value into a command or config file on their behalf

2. **Deployment Workflow**
   - Create resource -> Create project -> Create app -> Deploy
   - Monitor deployments using `/deployments` endpoints
   - Use `stream_logs` for real-time build monitoring

3. **Environment Variables**
   - Use app-level vars for app-specific configuration
   - Use project-level vars for shared configuration across apps

4. **Deployment Methods**
   - `git_push` - Push to Lyngbak-hosted Git remote
   - `github` - Best for GitHub repositories (supports auto-deploy on push)
   - `public_git` - For public Git repositories
   - `container_registry` - For pre-built container images from a registry (Docker Hub, GHCR, etc.). Not available on a free-plan resource
   - `parent_image` - For inheriting images from parent apps
   - `kamal` - For deploying from local machine using Kamal (`kamal deploy`). The app must be created with Kamal from the start - you cannot switch an existing app to Kamal. Registry password is auto-generated.

5. **Resource Management**
   - Resources are region-specific
   - Choose appropriate plan type (`dev` for development, `pro` for production)
   - Add components (extra RAM/CPU) as needed

6. **Troubleshooting a "URL not reachable" complaint**
   - **Check the ports first.**
     - If the user is hitting the app's `public_url` (`*.migetapp.com`, or `*.<region-label>.lyngbak.app` for newer apps): the app must listen on port `5000` (HTTP is always served from `5000` and cannot be changed). If it's listening on a different port, tell the user to change the app to listen on `5000`.
     - If the user is hitting a custom TCP/UDP port directly: list ports via `GET /api/v1/apps/{uuid}/ports` and confirm the port exists and is public. Extra ports are **private by default** — expose them with `expose_publicly`.
   - Only after ports look right, check deployment status, domains, and logs.

7. **Observability — metrics, logs, dashboards**
   - For resource usage, request rates, restarts, errors, or any runtime "what's happening" question, use the **Monitoring & Observability** section above (Grafana dashboards + Prometheus/Loki query APIs at `metrics.lyngbak.com`) and https://docs.lyngbak.com/monitoring/overview.
   - The REST API serves **build/deploy** logs (`GET /api/v1/apps/{uuid}/deployments/{id}/logs`, `/stream_logs`), **cron run** logs (`GET /api/v1/apps/{uuid}/cronjobs/{id}/stream_logs`), the **runtime** logs of an app, an add-on or a service (their `/logs`), and an app's CPU and memory (`GET /api/v1/apps/{uuid}/metrics`). Every other metric, and a live tail, is only in the monitoring APIs.

8. **In-container HTTP tooling**
   - The default build image is minimal and may not include `curl`/`wget`. For outbound HTTP from your app or a cron command, prefer your language's native HTTP client, or install the tool in your Dockerfile.

---

**1. Use the OpenAPI spec as a fallback.** If you encounter an endpoint or parameter not covered in this guide, consult the OpenAPI spec at `https://app.lyngbak.com/docs/openapi.json` for the exact schema. You don't need to load it proactively - this guide covers the common cases.

**2. Handle async operations.** Deployments and resource provisioning are asynchronous. Poll the relevant status endpoint to track progress rather than assuming immediate completion.

**3. Handle errors gracefully.** Parse error responses and provide helpful feedback to the user:
   - `400` - Validation error, check required fields
   - `401` - Authentication failed, check token
   - `403` - Permission denied, check user permissions
   - `404` - Resource not found, verify IDs/UUIDs
   - `422` - Validation failed, check field values

**4. Validate before creating.** Before creating resources, verify that dependencies exist:
   - Verify project exists (if creating app)
   - Verify resource exists (if assigning to app)
   - Verify region exists (if creating resource)
   - Check if names are available (an app's codename must be unique on its resource, its label within its project)
   - **Validate user-supplied links.** When the user gives a source URL — a `public_git` repository, a `container_registry` image reference, or a stack `repository_url` — check its format before sending the request. The platform rejects malformed or unreachable sources at creation, so catching it first lets you correct the user instead of surfacing a 422. See the per-method format rules under "Deployment Configuration by Method" (public Git URLs and container image references).

**5. Provide helpful follow-up.** After creating resources, confirm what was created, provide the UUID/ID, and suggest logical next steps.

**6. Run database migrations in `pre_deploy_command`.** Lyngbak has no implicit release phase. For `public_git` and `github` apps, set `deployment_config.pre_deploy_command` so migrations run once before the new release starts — putting them in the start command runs them on every replica boot. See "Build Settings for `public_git` and `github`".

**7. Never handle secrets in the clear.** Reference `$LYNGBAK_API_TOKEN` (or `$MIGET_API_TOKEN`) instead of its value, and don't echo tokens into logs, error messages, commands, or anything shown to the user. The same applies to every other secret the platform hands you — Git tokens, registry credentials, addon connection strings and environment-variable values. If a response body contains one, summarise it rather than printing it.

---

## Additional Resources

- **API Documentation:** `https://app.lyngbak.com/api/v1/docs`
- **OpenAPI Spec:** `https://app.lyngbak.com/docs/openapi.json` (use as fallback when this guide doesn't cover a specific endpoint or parameter)
- **Documentation:** `https://docs.lyngbak.com`
- **Website:** `https://lyngbak.com`
- **Support:** `support@lyngbak.com` or `https://lyngbak.com/join-discord`
