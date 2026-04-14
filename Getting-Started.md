# Getting Started

## Assumptions

`homesrvctl` assumes:

- Linux on the server
- `cloudflared` is already installed and configured
- `docker` and `docker compose` are already installed
- Traefik is already working
- a shared external Docker network such as `web` already exists
- the Cloudflare Tunnel is locally managed and already functional

That is the current shipped model. On a fresh Raspberry Pi today, installing `homesrvctl` gives you management and inspection for an already-built platform. It does not yet provision Docker, Traefik, `cloudflared`, or the first tunnel for you.

The first shipped bootstrap slice is now:

```bash
homesrvctl bootstrap assess
homesrvctl bootstrap assess --json
sudo homesrvctl bootstrap runtime
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
sudo homesrvctl bootstrap wiring
homesrvctl bootstrap validate
```

`bootstrap assess` is non-mutating. It reports whether the host looks `fresh`, `partial`, `ready`, or `unsupported` relative to the first Debian-family Raspberry Pi bootstrap target.

`bootstrap runtime` is the host-baseline bootstrap slice. It installs Docker Engine, Docker Compose, and `cloudflared`, creates the shared `homesrvctl` group and `/srv/homesrvctl` directory layout, creates the external Docker network, and writes plus starts the baseline Traefik runtime.

`bootstrap tunnel` is the first mutating bootstrap slice. It creates the shared Cloudflare tunnel when needed, writes local bootstrap tunnel material, and updates the main config to the resolved tunnel UUID. It does not install packages or wire the `cloudflared` service yet.

`bootstrap wiring` is the shared-group cloudflared convergence slice. It normalizes the config path to `/srv/homesrvctl/cloudflared/config.yml`, migrates tunnel credentials into the shared directory, installs the required systemd unit or override, and enables the `cloudflared` service.

`bootstrap validate` is the final shipped bootstrap check. It composes bootstrap assessment, host validation, tunnel resolution, and shared-group `cloudflared` setup readiness into one explicit `ready`, `not_ready`, or `unsupported` result for the current host.

## Install

From PyPI:

```bash
pip install homesrvctl
```

From a local checkout:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## First Run

Initialize the default config:

```bash
homesrvctl config init
homesrvctl config show
```

New starter configs default `cloudflared_config` to `/srv/homesrvctl/cloudflared/config.yml`.
If your host already runs `cloudflared` from another path such as `/etc/cloudflared/config.yml`, that is fine, but you should check alignment before your first domain mutation:

```bash
homesrvctl cloudflared status
homesrvctl cloudflared setup
```

`cloudflared setup` prints exact migration or systemd override commands when the configured path and active runtime do not match.
The first-class setup model uses `/srv/homesrvctl/cloudflared`, a dedicated `homesrvctl` Unix group, and secret tunnel credentials that stay non-public while remaining group-readable for operators.
In that shared-group model, `/srv/homesrvctl/cloudflared/config.yml` is intended to be group-writable for trusted operators so ingress mutations can succeed without root, while the credentials JSON should remain non-public.

Then validate the local environment:

```bash
homesrvctl
homesrvctl validate
homesrvctl tunnel status
sudo homesrvctl bootstrap runtime --dry-run
```

A bare `homesrvctl` invocation now launches the same Textual dashboard as `homesrvctl tui`.

`tunnel status` is the fastest way to confirm which tunnel UUID `homesrvctl` is actually using and whether account-scoped Cloudflare API tunnel inspection is available from the local `cloudflared` credentials. If those credentials are intentionally root-only, the command now reports that as a local account-inspection limitation rather than a tunnel failure.

## First Domain

```bash
homesrvctl domain add example.com
homesrvctl domain status example.com
homesrvctl site init example.com
homesrvctl up example.com
homesrvctl doctor example.com
```

In the TUI, press `b` for the guided `Create` flow. If you enter a bare hostname such as `example.com`, the current shipped flow auto-runs `domain add --restart-cloudflared` before scaffold creation.

## Non-Default Routing Example

```bash
homesrvctl site init example.com --profile edge
homesrvctl config show --stack example.com --json
homesrvctl domain status example.com --json
```

## Static Website App Scaffold

```bash
homesrvctl app init www.example.com --template static
homesrvctl up www.example.com
```

This generates a simple nginx-backed static site with `html/index.html`, a placeholder `html/favicon.svg`, starter CSS and JS files under `html/assets/`, an `images` folder placeholder, and a generated `README.md`.

## Static Website + API Scaffold

```bash
homesrvctl app init portal.example.com --template static-api
homesrvctl up portal.example.com
```

This generates a static frontend plus a small Python API behind the same hostname, with the API routed on `/api`.

## Rust + React + Postgres Scaffold

```bash
homesrvctl app init app.example.com --template rust-react-postgres
homesrvctl up app.example.com
```

This generates a three-service stack for the current Raspberry Pi-oriented hosting model:

- a React + Vite frontend served by nginx
- an internal Rust API that exposes `/healthz`
- a stack-private Postgres database

Traefik only routes to the frontend service, and nginx proxies `/api` to the Rust backend so browser requests stay on one origin.

## Cloudflared Runtime Controls

```bash
homesrvctl tunnel status
homesrvctl cloudflared status
homesrvctl cloudflared setup
homesrvctl bootstrap assess
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
homesrvctl cloudflared config-test
homesrvctl cloudflared reload --dry-run
```

`reload` is only available when the detected runtime exposes a safe reload command.
See [[Tunnel-Inspection]] for tunnel resolution details and API-backed tunnel status behavior.

## Long-Term Direction

The long-term product direction is to add a first-class bootstrap workflow for fresh Raspberry Pi hosts.

Planned target:

- Raspberry Pi OS / Debian-family Linux
- one shared host tunnel
- Traefik retained as the local ingress router
- Cloudflare API token as the primary setup credential

Desired end state:

- install `homesrvctl`
- run a bootstrap workflow
- end with Docker, Compose, Traefik, `cloudflared`, service/group wiring, a Cloudflare tunnel, and a ready `homesrvctl` config

See [[Bootstrap-Plan]] for the roadmap-level target state.

## Terminal Dashboard

```bash
homesrvctl tui
```

This opens the current Textual terminal dashboard for stack, tool, and validation inspection plus guided operations.

The current Textual dashboard is operational rather than read-only. It includes:

- stack and tool summary cards
- a unified `Tools` / `Stacks` control pane
- focused detail plus cached last-action results
- guided stack and tool actions
- a first-class `Bootstrap` tool that runs `bootstrap assess`
- keyboard and mouse support

See [[Terminal-Dashboard]] for details.
