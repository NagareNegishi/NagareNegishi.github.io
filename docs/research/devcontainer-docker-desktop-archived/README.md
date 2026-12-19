# Dev container on Docker Desktop (archived)

A snapshot of the `.devcontainer/` setup as it ran on Docker Desktop, with the repo on the Windows `C:\` drive, taken on 2026-12-19 before the repo moved to the WSL filesystem. Kept so this setup can be restored. Reference only: the live config is `.devcontainer/`.

Each file in `config/` opens with an `ARCHIVED SNAPSHOT` banner so it can't be mistaken for live config. Below that banner the content matches `.devcontainer/` at commit `01a8144` (2026-06-22), the last commit to touch it. `devcontainer-lock.json` is strict JSON and carries no banner. For a byte-exact copy, use git: `git show 01a8144:.devcontainer/<file>`. Apart from the banner, the copies differ only in line endings, in blank lines that held spaces, and in a final newline added at end of file.

## Topology

- Repo on `C:\`, opened in VS Code on Windows, container run by Docker Desktop with its WSL 2 backend.
- Workspace bind mount `../..:/workspaces:cached` in `docker-compose.yml`. Inside the container `/workspaces` is a `9p` mount of `C:\`, which is slow for many small files.
- One service: `app`, the dev container, built from `Dockerfile`. There is no database service.
- `app` gets `NET_ADMIN` and `NET_RAW` so `project-firewall.sh` can run on every start.

## What is there only because of the `C:\` mount

- `:cached` on the workspace mount in `docker-compose.yml`.

That is the only one. Unlike some of the other repos, this setup has no named volume over `node_modules`: `npm install` wrote into `/workspaces/NagareNegishi.github.io/node_modules`, which sat on the slow 9p mount with nothing protecting it. So the WSL move has nothing to remove here beyond `:cached`, and it speeds up `npm install` and vitest for free by putting `node_modules` on ext4.

## Named volumes

All live in Docker Desktop. Uninstalling Docker Desktop deletes them.

| Volume | Holds | Can it be rebuilt? |
|---|---|---|
| `claude-credentials` | Claude Code sign-in and config (`/home/vscode/.claude`) | Yes, by signing in again |

## Install commands the setup ran

From `postCreateCommand`:

1. `npm install`, to install the frontend dependencies
2. the Claude onboarding flag written to `/home/vscode/.claude/.claude.json`

On every start, `postStartCommand` also runs `sudo /usr/local/bin/project-firewall.sh` and adds the workspace folder as a git safe directory.

There is no `.env` file. `docker-compose.yml` reads `../.env` with `required: false`, but the repo has none, so there is nothing secret to preserve.

## Restore

1. Copy every file in `config/` into `.devcontainer/`, overwriting what is there, and strip the `ARCHIVED SNAPSHOT` banner from the top of each.
2. Open the repo from its `C:\` path in VS Code on Windows, with Docker Desktop running.
3. F1, **Dev Containers: Rebuild Container**.
4. Inside the container, `df -T /workspaces` shows `9p`.

## Files

```
wsl-move.md                 step-by-step move of the repo from C:\ to ~/REPOS/NagareNegishi.github.io in WSL
config/
├── devcontainer.json       dev container definition: app service, Node and Claude Code features, claude-credentials mount
├── devcontainer-lock.json  feature pins (Claude Code 1.0.5, Node 1.7.1)
├── docker-compose.yml      app service, :cached workspace mount, claude-credentials named volume
├── Dockerfile              Ubuntu 22.04 base plus firewall tools (iptables, ipset, dnsutils, jq, aggregate)
└── project-firewall.sh     default-deny outbound firewall run on each start
```
