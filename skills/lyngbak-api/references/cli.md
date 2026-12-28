# The Lyngbak CLI

`lyngbak` is one self-contained command for macOS, Linux and Windows. It runs against the same API as the rest of this skill, under the same permissions and spend limits, and needs no API token: the user signs in through the browser. `lyngbak <command> --help` describes every command and flag, so read it instead of guessing a flag.

- [Install and sign in](#install-and-sign-in)
- [Run it without a terminal](#run-it-without-a-terminal)
- [Deploy a project](#deploy-a-project)
- [Commands](#commands)
- [What has no command](#what-has-no-command)
- [Exit codes](#exit-codes)

## Install and sign in

Check first: `lyngbak whoami` exits `0` when the CLI is installed and signed in, and names the account and the workspace it acts in. Exit code `3` means it is installed but not signed in.

Installing software is the user's decision, so ask before you run one of these:

```bash
# macOS and Linux, with Homebrew
brew install lyngbak-cloud/tap/lyngbak

# macOS and Linux, with the install script
curl -fsSL https://raw.githubusercontent.com/lyngbak-cloud/lyngbak-cli/main/install.sh | sh
```

```powershell
# Windows, with Scoop
scoop bucket add lyngbak https://github.com/lyngbak-cloud/scoop-bucket
scoop install lyngbak
```

Archives for every platform are at https://github.com/lyngbak-cloud/lyngbak-cli/releases.

**The user signs in, in their own terminal:** ask them to run `lyngbak login`. Without a terminal the command reads an API token from its input instead of opening the browser, so it does not work from an agent's shell. It shows a code and opens a Lyngbak page; they check that the page shows the same code, choose the workspaces and what the CLI may do there, and approve. Over SSH, `lyngbak login --no-browser` prints the address to open on any device.

The sign-in lasts 90 days, and `lyngbak logout` revokes it. Never read the stored credential to call the REST API with it: where you need the REST API too, have the user create an API token.

Where `LYNGBAK_API_TOKEN` is set, in CI for example, every command uses it and no login is needed.

## Run it without a terminal

An agent's shell usually has no terminal, so nothing can be asked there:

- **`--yes` is required** for anything that costs money, deletes data, restarts a workload or affects live traffic. Without it the command refuses with exit code `2` and changes nothing. Passing `--yes` is your statement that the user agreed, so get their yes first. A purchase prints its price before it refuses, so run it once without `--yes` to learn the price, show the user, then run it again with `--yes`.
- **Name the target:** pass the app, and `--workspace` when the user has several. Without a terminal there is no picker. `lyngbak link APP` writes `.lyngbak.yaml` in the repository, after which commands inside it use that app and workspace on their own.
- **`-o json`** on any list or get command prints the API's objects. Commands that change something print text only and refuse it.
- **Secrets are masked** unless you pass `--reveal`. A secret you set goes in through the input, not the command line: `lyngbak vars set TLS_KEY --app my-app < key.pem`.

A purchase over a spend limit is refused like on the REST API: the command prints the reason and exits `6`. Do not run it again; a workspace billing holder has to approve it or raise the limit. See "Budgets and purchase approvals" in `references/workspace.md`.

## Deploy a project

From the project's git repository, with the changes committed:

```bash
lyngbak sizes                                              # sizes and compute plans, with prices
lyngbak apps create my-app --compute NAME                  # on a resource the user has
lyngbak apps create my-app --size free --region eu         # or on Usage Billing, here on free compute
lyngbak vars set KEY=VALUE --app NAME
lyngbak addons create postgres NAME
lyngbak link NAME
lyngbak deploy
```

Run one of the two `apps create` lines, not both. The name comes back with a suffix (see "`name` is server-assigned" in `SKILL.md`), so read it from the output and use that one afterwards.

`lyngbak deploy` pushes the current branch over SSH and streams the build log; it registers an SSH key and adds the `lyngbak` git remote if they are missing. With `--yes` it also generates a key when the user has none. It deploys what is committed, not the working tree.

Then verify as "Verifying a Deployment" in `SKILL.md` says: `lyngbak apps get NAME` shows the app's URL, `lyngbak deployments NAME` its deployments, `lyngbak deployments logs ID NAME` a build log, and `lyngbak logs NAME` the runtime log.

## Commands

The CLI calls a resource a **compute**.

| Area | Commands |
|---|---|
| Account and context | `login`, `logout`, `whoami`, `workspace`, `project` |
| Apps | `apps` (`create`, `list`, `get`, `start`, `stop`, `restart`, `delete`), `sizes` |
| Deploying | `link`, `deploy`, `deployments` (`list`, `get`, `logs`, `redeploy`, `rollback`, `cancel`), `logs` |
| App configuration | `vars`, `secret-files`, `domains`, `ports`, `scale`, `health-checks`, `previews` |
| App resources | `addons`, `cronjobs` |
| Logs | `log-receivers` (`create`, `list`, `get`, `update`, `delete`, `on`, `off`, `inherit`, `routing`, `test`, `retry`), `log-storage` (`on`, `off`, `inherit`) |
| Workspace resources | `computes`, `services`, `buckets`, `static`, `stacks` |
| Networking | `vpcs` |
| Administration | `webhooks`, `credentials`, `billing` |

A new compute is bought together with its first app: `lyngbak apps create NAME --plan CODE --region REGION`.

## What has no command

Use the MCP server or the REST API for these:

- an app's CPU and memory (`GET /api/v1/apps/{uuid}/metrics`) and its activity,
- issues, which say why something stopped (`GET /api/v1/issues`),
- deploying source without git (`POST /api/v1/apps/{uuid}/deploy/source`),
- cloning an app,
- deleting stored logs (`POST /api/v1/log_storage/purge`, with a personal token),
- orders, purchase approvals and the budget that is left.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Other failure |
| `2` | Wrong usage, or a confirmation is missing |
| `3` | Not signed in |
| `4` | Not found |
| `5` | Permission denied |
| `6` | The network failed or the API refused the request |
| `7` | Cancelled |
