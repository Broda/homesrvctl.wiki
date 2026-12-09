# Home Server Controller Wiki

Home Server Controller (`homesrvctl`) is a CLI for managing a home-server hosting platform built around Cloudflare Tunnel, Traefik, and Docker Compose.

## Start Here

- [[Getting-Started]]
- [[Terminal-Dashboard]]
- [[Tunnel-Inspection]]
- [[Configuration]]
- [[Domain-Workflow]]
- [[Bootstrap-Plan]]
- [[Release-Process]]

## What It Does

- Manages apex and wildcard Cloudflare DNS records for hosted domains
- Reconciles local `cloudflared` ingress entries
- Inspects the configured Cloudflare Tunnel reference and resolved tunnel UUID
- Scaffolds static sites plus static-api, Jekyll, Node, Python, and Rust + React + Postgres app directories
- Detects existing app/site source families before wrapper or adoption work
- Generates homesrvctl-owned hosting wrappers for existing static directories and Dockerfile-based apps
- Maintains a rebuildable local SQLite state index for stack observations
- Provides a read-only site catalog for operations metadata discovered from Compose files plus optional safe annotations
- Reports stack-internal service ports and supports template-aware scaffold port overrides where a shipped app template exposes them
- Starts and stops per-hostname Docker Compose stacks
- Validates the local hosting environment and diagnoses stack routing
- Supports stack-local routing overrides and named routing profiles
- Exposes an operational Textual TUI with keyboard and mouse support plus the common local creation flows: stack scaffolding, apex-domain onboarding, and first-run verification
- Ships explicit bootstrap slices for Debian/Ubuntu Linux servers (VPS or home server) with loopback-locked Traefik and Docker Compose `cloudflared` by default

## Install

```bash
pipx install homesrvctl
```

Running `homesrvctl` with no arguments launches the same Textual dashboard as `homesrvctl tui` in an interactive terminal. In non-interactive shells, it prints normal command help.

## Core Commands

```bash
homesrvctl config init
homesrvctl version
homesrvctl install status
homesrvctl config show --stack example.com --json
homesrvctl bootstrap assess
sudo homesrvctl bootstrap runtime
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
homesrvctl bootstrap wiring
homesrvctl bootstrap validate
homesrvctl tunnel status
homesrvctl domain add example.com --restart-cloudflared
homesrvctl domain status example.com
homesrvctl site init example.com
homesrvctl app detect ./existing-app
homesrvctl app wrap wrapped.example.com --source ./existing-app --service-port 3000
homesrvctl app init app.example.com --template node --port app=3100
homesrvctl ports list --stack app.example.com
homesrvctl db init
homesrvctl refresh
homesrvctl db status
homesrvctl db rebuild
homesrvctl list --cached
homesrvctl list --refresh
homesrvctl list --live
homesrvctl sites list --json
homesrvctl sites inventory --json
homesrvctl sites info app.example.com --json
homesrvctl sites validate app.example.com --json
homesrvctl sites plan restart app.example.com --json
homesrvctl sites plan compose-up app.example.com --json
homesrvctl sites plan compose-pull app.example.com --json
homesrvctl observe run
homesrvctl observe run --cloudflare
homesrvctl observe status
homesrvctl operations list
homesrvctl operations show 12
homesrvctl daemon run --once
homesrvctl daemon run --observe-runtime --interval-seconds 60
homesrvctl daemon run --observe-cloudflare --interval-seconds 300
sudo homesrvctl daemon install --now
sudo homesrvctl daemon install --observe-runtime --now
sudo homesrvctl daemon install --observe-cloudflare --now
homesrvctl daemon status
sudo homesrvctl daemon restart
homesrvctl up example.com
homesrvctl cleanup test.example.com --dry-run
homesrvctl cleanup test.example.com --force
homesrvctl validate
homesrvctl doctor example.com
homesrvctl cloudflared setup
homesrvctl cloudflared reload --dry-run
```

## Notes

- The human-readable product name is `Home Server Controller`.
- The published Python distribution name is `homesrvctl`.
- The CLI command is also `homesrvctl`.
- New starter configs default `cloudflared_config` to `/srv/homesrvctl/cloudflared/config.yml`, while existing installs keep honoring their configured path.
- The local SQLite state database defaults to `~/.local/share/homesrvctl/homesrvctl.db`; it is a rebuildable cache/index, not the source of truth. `homesrvctl list` scans `sites_root` and `apps_root` live by default, while `list --cached`, `observe run`, `daemon run`, the systemd-managed daemon, and the TUI can use or refresh cached stack metadata, runtime observations, and opt-in Cloudflare provider observations when available.
- `homesrvctl sites` is read-only. It catalogs Compose/service/source/database hints from `sites_root` and `apps_root` (recognizing `docker-compose.yml`, `docker-compose.yaml`, `compose.yml`, and `compose.yaml`), supports optional safe annotations from `~/.config/homesrvctl/sites.yaml`, and emits policy-aware plans for `restart`, `compose-up`, and `compose-pull` without executing mutations. `compose-pull` plans are conservatively denied for local builds, mixed build/image stacks, and services without pullable images. The catalog does not read `.env` files, emit Compose `environment` values, or expose secret values.
- `homesrvctl daemon install --now` installs `/etc/systemd/system/homesrvctl-daemon.service`, enables it, and starts the same read-only cache refresh daemon. Add `--observe-runtime` to include Docker Compose status, local `cloudflared` status/config, and Traefik reachability observers. Add `--observe-cloudflare` to include read-only Cloudflare token, zone, DNS, and tunnel readiness observation. `daemon uninstall` removes the unit but preserves the SQLite database and config.
- Cloudflare provider observation is read-only and does not create, repair, or delete DNS records. Private/internal stacks (`*.internal`, `*.ts.net`, non-hostname `apps_root` deployments, or `exposure: internal` / `public: false`) skip public Cloudflare ingress, DNS, and external HTTPS checks cleanly.
- The first-class `cloudflared` setup model uses a dedicated `homesrvctl` group and Docker Compose `cloudflared` by default (with metrics bound to `127.0.0.1:20241`) so secret tunnel credentials stay non-public while remaining readable to trusted operators.
- Bootstrap is explicit rather than a one-command installer: `assess`, `runtime`, `tunnel`, `wiring`, and `validate` can be run and inspected as separate operator-controlled steps.
- Tagged releases publish to TestPyPI first, then PyPI, then GitHub Releases.
