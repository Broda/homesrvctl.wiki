# Getting Started

## Assumptions

`homesrvctl` assumes:

- Linux on the server
- `cloudflared` is already installed and configured
- `docker` and `docker compose` are already installed
- Traefik is already working
- a shared external Docker network such as `web` already exists
- the Cloudflare Tunnel is locally managed and already functional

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

Then validate the local environment:

```bash
homesrvctl validate
```

## First Domain

```bash
homesrvctl domain add example.com
homesrvctl domain status example.com
homesrvctl site init example.com
homesrvctl up example.com
homesrvctl doctor example.com
```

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

## Cloudflared Runtime Controls

```bash
homesrvctl cloudflared status
homesrvctl cloudflared config-test
homesrvctl cloudflared reload --dry-run
```

`reload` is only available when the detected runtime exposes a safe reload command.

## Terminal Dashboard

```bash
homesrvctl tui
```

This opens a read-only terminal dashboard with stack summary, `cloudflared` status, and validation summary. Press `r` to refresh or `q` to quit.

The generated `node` and `python` app templates also include a basic container healthcheck that probes a dedicated `/healthz` endpoint on the app’s internal port.

Their generated `README.md` files now include explicit first-run guidance for `docker compose up --build`, checking container health, and when you actually need to create a `.env` override file.

The repo test suite also now checks that those generated files stay coherent across ports, healthchecks, and rendered template manifests as the scaffolds evolve.

The generated Dockerfiles now also use more realistic defaults: the Node scaffold installs runtime dependencies during build, and the Python scaffold sets standard runtime environment flags before installing requirements.

The generated `node` and `python` apps now also share a clearer runtime baseline: `GET /`, `GET /healthz`, documented environment-variable inputs, and explicit `405` responses for unsupported methods.

Their `.env.example` files now only include real runtime overrides that the scaffolded apps actually read.
