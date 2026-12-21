# Setup — felicia

> For collaborators. The repository contains the working Go workspace, SQLite-first workflow,
> optional PostgreSQL provider, and frontend checks. North star: [`direction.md`](direction.md).

## Prerequisites

- **mise** — the complete repository toolchain declared in [`mise.toml`](../mise.toml).
  It provides Go 1.27, Bun, Python, uv, golangci-lint, goose, and sqlc. You usually don't
  need to activate it manually: `make` runs each tool through `mise exec`.

## Common commands

```bash
mise install        # install the pinned repository tools
make help           # list targets
make admin          # start the local admin GUI (authoring surface)
make docs           # live-preview the docs (see below)
make check          # formatting + vet + lint + tests — before commit
make validate       # check + build             — before PR
```

## Authoring locally

`make admin` is the entry point for the authoring surface. It builds and starts
the API on SQLite, then runs the `felicia-admin` dev server against it through
Vite's `/api` proxy, and prints the URLs:

- **admin GUI** — `http://localhost:5174/` (bind: `0.0.0.0`)
- **site preview** — `http://localhost:8081/` (bind: `0.0.0.0`), serving whatever the Site &
  Deploy page's Build action last compiled

From another device on the same tailnet, replace `localhost` with the host's
Tailscale IP or MagicDNS name. The admin API is unauthenticated, so keep the
host firewall and Tailscale ACLs as the access boundary. For a host-only
session, run `FELICIA_HOST=127.0.0.1 make admin`. Private local state conventionally
lives below `.felicia/`: the authored database defaults to `.felicia/felicia.sqlite`,
and generated journey workspaces live under `.felicia/workspaces/<slug>`. New local
paths must not add a `local-*` child prefix. Only the compiled `dist/` is publishable.
Override
with `--host`, `--api-port`, `--gui-port`, or `--db` (or `FELICIA_HOST`, `PORT`,
`ADMIN_GUI_PORT`, or `DATABASE_PATH`).

`make check` covers every Go workspace module, UV feature-contract tests, and repository
formatting. `make web-check` adds frontend type, lint, and formatting checks.

To take an authored journal all the way to a deployed public site, see
[Publish your own site](publish.md).

## Preview the docs

```bash
make docs           # serves on 0.0.0.0:8000 (MkDocs Material, live-reload)
```

Working over SSH? Forward the port from your machine, then open `http://localhost:8000`:

```bash
ssh -L 8000:localhost:8000 <host>
```

`make docs-build` writes the static site to `./site` (gitignored).

## Database providers

SQLite is the default for local development. See [Database development](development/database.md)
for configuration precedence and the PostgreSQL test-database safety rules.

## PostgreSQL Container

- **Linux Dev Runtime (Podman Compose):**
  The database (PostgreSQL 18 + PostGIS) runs inside a container using **Podman** and `podman-compose`. The Go application itself runs **locally** on the host.

    ```bash
    # Spin up the database container
    podman-compose -f ops/compose.yaml up -d
    ```

- **macOS Dev Runtime:**
  Leverage the native, lightweight **Bianpai** app ([github.com/bianpai/bianpai](https://github.com/bianpai/bianpai)) to run PostgreSQL 18 + PostGIS natively on the host.

- **Migrations:**
  `make migrate` applies `apps/felicia-server/migrations/` with goose (needs `DATABASE_DSN`).

## Container images

`ops/Containerfile` builds the API image on the workstation's shared runtime base
`azusachino.com/media-base:py3.14-trixie-r2` (Debian trixie).

That tag is **local-only**: it is not published to any registry, it exists only in the
workstation's local podman store. On a clean machine or a CI runner, build or import the
base first (recipe: `containers/media-base` in harus-workstation; floating, refreshed with
`REFRESH=1`), otherwise `podman build` fails with *image not known*. Never pull the tag.

```bash
podman build -f ops/Containerfile -t azusachino.com/felicia:local .
```

## Configuration

- Copy `.env.example` → `.env` (gitignored). **Secrets via env only**: `DATABASE_DSN`,
  `WAYPOINTS_IMMICH_API_KEY`, `WAYPOINTS_DAWARICH_API_KEY`, `ANTHROPIC_API_KEY`, storage
  credentials.
- Non-secret settings live in optional `felicia.toml`; environment variables override file values.

## Conventions

Conventional commits (`feat:`/`fix:`/`chore:`/`deploy:`, no emojis); 2-space indent for
config files. `make check` before commits, `make validate` before PRs — both hook-enforced,
no `--no-verify`. Full rules: [`AGENTS.md`](https://github.com/) and `.claude/rules/`.
