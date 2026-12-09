# Getting Started

## Assumptions

`homesrvctl` assumes:

- Linux on the server
- `cloudflared` is already installed and configured
- `docker` and `docker compose` are already installed
- Traefik is already working
- a shared external Docker network such as `web` already exists
- the Cloudflare Tunnel is locally managed and already functional

That remains the core operating model. For an already-built platform, `homesrvctl` provides management and inspection. For Debian/Ubuntu Linux servers (VPS or home server), the shipped bootstrap commands can converge the baseline runtime, shared tunnel, Docker Compose (or systemd) `cloudflared` wiring, and final readiness checks as explicit operator-run slices.

The shipped bootstrap sequence is:

```bash
homesrvctl bootstrap assess
homesrvctl bootstrap assess --json
sudo homesrvctl bootstrap runtime
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
homesrvctl bootstrap wiring
homesrvctl bootstrap validate
```

`bootstrap assess` is non-mutating. It reports whether the host looks `fresh`, `partial`, `ready`, or `unsupported` relative to the supported Debian/Ubuntu Linux server target.

`bootstrap runtime` is the host-baseline bootstrap slice. It installs Docker Engine, Docker Compose, and `cloudflared`, creates the shared `homesrvctl` group and `/srv/homesrvctl` directory layout (`sites`, `apps`, `volumes`, `cloudflared`, `traefik`), creates the external Docker network, and writes plus starts the baseline Traefik runtime bound to loopback only (`127.0.0.1:80:80` and `127.0.0.1:8081:8080`).

`bootstrap tunnel` creates the shared Cloudflare tunnel when needed, writes local bootstrap tunnel material, and updates the main config to the resolved tunnel UUID.

`bootstrap wiring` converges `/srv/homesrvctl/cloudflared/config.yml`, migrates tunnel credentials into the shared directory, and writes/starts `/srv/homesrvctl/cloudflared/compose.yml` via Docker Compose by default (`--runtime docker`). Pass `sudo homesrvctl bootstrap wiring --runtime systemd` if you prefer a systemd unit.

`bootstrap validate` is the final shipped bootstrap check. It composes bootstrap assessment, host validation, tunnel resolution, and shared-group `cloudflared` setup readiness into one explicit `ready`, `not_ready`, or `unsupported` result for the current host.

What is not shipped is a single fully automated first-run wizard. The supported path is the explicit command sequence above.

## Install

From PyPI:

```bash
pipx install homesrvctl
```

Upgrade an existing PyPI install:

```bash
pipx upgrade homesrvctl
```

If an older script already exists at `~/.local/bin/homesrvctl`, use the built-in install diagnostics to see what command is active and what repair commands are recommended:

```bash
homesrvctl version --json
homesrvctl install status
```

From a local checkout:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv sync --extra dev
uv run homesrvctl version
```

If a locally installed checkout exits immediately with `ImportError: cannot import name 'render_template' from 'homesrvctl.templates'`, refresh from a checkout that includes the template-package import fix and rerun `uv run homesrvctl install status` to confirm which command path is active.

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

A bare `homesrvctl` invocation now launches the same Textual dashboard as `homesrvctl tui` in an interactive terminal. In non-interactive shells, it prints normal command help.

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

To remove a local test stack without touching the apex-domain tunnel routes:

```bash
homesrvctl cleanup test.example.com --dry-run
homesrvctl cleanup test.example.com --force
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

## Existing Source Detection

```bash
homesrvctl app detect ./existing-app
homesrvctl app detect ./existing-app --json
```

`app detect` is read-only. It inspects an existing source directory and reports the likely family, confidence, evidence, issues, and next steps before any wrapper or adoption command changes the host.

Current advisory families include:

- `static`
- `node`
- `python`
- `jekyll`
- `dockerfile`
- `compose`
- `unknown`

## Existing Source Wrappers

```bash
homesrvctl app wrap static.example.com --source ./existing-static
homesrvctl app wrap api.example.com --source ./existing-dockerfile-app --service-port 3000
homesrvctl up api.example.com
homesrvctl doctor api.example.com
```

`app wrap` generates homesrvctl-owned hosting files under the configured sites root while leaving the source directory unchanged.

Current wrapper families:

- `static`: serves an existing static directory through nginx using a read-only bind mount.
- `dockerfile`: builds an existing source directory that already contains a `Dockerfile` and routes Traefik to the configured internal service port.

Use `--family static` or `--family dockerfile` to override detection when needed. Use `--service-port` for Dockerfile-based apps when the container listens on a non-default internal port.

## Static Website + API Scaffold

```bash
homesrvctl app init portal.example.com --template static-api
homesrvctl app init portal.example.com --template static-api --port api=8100
homesrvctl up portal.example.com
```

This generates a static frontend plus a small Python API behind the same hostname, with the API routed on `/api`.

## Rust + React + Postgres Scaffold

```bash
homesrvctl app init app.example.com --template rust-react-postgres
homesrvctl app init app.example.com --template rust-react-postgres --port api=8181
homesrvctl ports list --stack app.example.com
homesrvctl up app.example.com
```

This generates a three-service stack for the current Raspberry Pi-oriented hosting model:

- a React + Vite frontend served by nginx
- an internal Rust API that exposes `/healthz`
- a stack-private Postgres database

Traefik only routes to the frontend service, and nginx proxies `/api` to the Rust backend so browser requests stay on one origin.
The Rust API image builds with a Rust 1.88 toolchain and its healthcheck verifies Postgres before Docker marks the API healthy.

## Inspect Stack Ports

```bash
homesrvctl ports list
homesrvctl ports list --stack app.example.com
homesrvctl ports list --json
```

`ports list` reports the internal service ports discovered from each rendered stack's compose, healthcheck, environment, and Dockerfile wiring. Use `app init --port NAME=PORT` when a shipped template supports a configurable port and you want a non-default baseline.

## Local State Index

```bash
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
homesrvctl observe run --ses
homesrvctl observe status
homesrvctl infra status
homesrvctl infra render mail example.com --region us-east-1
homesrvctl infra plan mail example.com --region us-east-1
homesrvctl infra plan mail example.com --region us-east-1 --out tfplan
homesrvctl infra apply mail example.com --plan-file tfplan
homesrvctl operations list
homesrvctl operations show 12
homesrvctl daemon run --once
homesrvctl daemon status
```

The local state database defaults to `~/.local/share/homesrvctl/homesrvctl.db`. It is a SQLite cache/index for observed local stack metadata, local runtime observations, and future dashboard/control-plane workflows. It can be rebuilt from the filesystem and live systems, is not the source of truth, and does not store secrets.

`homesrvctl list` still scans the configured sites root live by default. Use `list --cached` for fast cached reads, `list --refresh` to refresh local stack metadata before listing from the cache, and `list --live` to force the filesystem view. The TUI prefers cached stack-list data when available and falls back to the live list when the cache is missing or empty.

`homesrvctl sites` is the read-only site catalog surface. Use `sites list` for compact automation-friendly rows, `sites inventory` for full discovered Compose/service/source/database hints, `sites info <site>` for one hostname, `sites validate <site>` for structural catalog checks, and `sites plan <operation> <site>` for policy-aware planning before guarded `restart`, `compose-up`, or `compose-pull` workflows. Planning does not run Docker Compose mutations. `compose-pull` is allowed only for image-only service stacks; local builds, mixed build/image stacks, and services without pullable images are denied conservatively. The catalog reads Compose files under the configured sites root, but it does not read `.env` files, include Compose `environment` values, or expose secret values.

Optional site annotations live in `~/.config/homesrvctl/sites.yaml`:

```yaml
sites:
  app.example.com:
    owner: ops
    repo: git@example.invalid:ops/app.git
    health_url: https://app.example.com/healthz
    expected_statuses: [200, 204]
    source_project_paths:
      - /opt/src/app
```

`observe run` snapshots read-only local runtime state into SQLite: Docker Compose stack status, local `cloudflared` runtime/config status, and configured Traefik URL reachability. Add `--cloudflare` to include read-only Cloudflare provider observation for token, zone, DNS, and tunnel readiness. Add `--ses` to include read-only AWS SES outbound mail readiness for account sending status, domain identity, DKIM, custom MAIL FROM, and related DNS requirements. `observe status` reads the latest cached observer results without running live checks.

SES observation uses optional AWS SDK support. Install it with `pipx inject homesrvctl boto3` for an existing pipx install, or `pipx install "homesrvctl[aws]"` for a fresh install. It uses `AWS_REGION` or `AWS_DEFAULT_REGION`, the normal AWS credential provider chain, and optional `HOMESRVCTL_SES_DOMAINS=example.com,example.net` to set exact mail domains.

OpenTofu support is explicit and saved-plan based. `infra render mail` writes a generated SES/Cloudflare DNS workspace under `~/.local/share/homesrvctl/infra/workspaces/mail/<domain>` by default, using environment/provider authentication rather than written credentials. `infra plan mail` runs `tofu init` and `tofu plan -detailed-exitcode`; add `--out tfplan` to save a plan file. `infra apply mail` applies only an existing saved plan file and requires an interactive typed confirmation or `--yes`. Saved plan files may contain sensitive values. homesrvctl records sanitized operation/event metadata in SQLite and does not store plan contents or full plan/apply output.

Use `homesrvctl operations list` and `homesrvctl operations show OPERATION_ID` to inspect durable operation history. Operations are visibility records for foreground workflows today; there is no background worker, daemon apply, queued mutation execution, retry, or cancel behavior yet.

The daemon can run in the foreground for debugging, or as a systemd service on Debian-family hosts:

```bash
homesrvctl daemon run --interval-seconds 60
homesrvctl daemon run --observe-runtime --interval-seconds 60
homesrvctl daemon run --observe-cloudflare --interval-seconds 300
homesrvctl daemon run --observe-ses --interval-seconds 300
sudo homesrvctl daemon install
sudo homesrvctl daemon install --now
sudo homesrvctl daemon install --observe-runtime --now
sudo homesrvctl daemon install --observe-cloudflare --now
sudo homesrvctl daemon install --observe-ses --now
homesrvctl daemon status
sudo homesrvctl daemon restart
sudo homesrvctl daemon uninstall
```

`daemon install` writes `/etc/systemd/system/homesrvctl-daemon.service` by default and reloads systemd. Add `--observe-runtime` to include local runtime observers, `--observe-cloudflare` to include read-only Cloudflare provider observation, and `--observe-ses` to include read-only SES provider observation. `daemon uninstall` removes the unit but leaves the SQLite state database, config, stack files, and logs intact.

The daemon and observers are read-only. They do not expose an API/web server, run Docker mutation commands, or mutate stacks. Cloudflare provider observation reads token, zone, DNS, and tunnel readiness only; it does not create, repair, or delete DNS records. SES observation checks AWS/SES account, identity, DKIM, MAIL FROM, and DNS readiness only; it does not create identities, mutate DNS, generate SMTP credentials, request production access, or send email. OpenTofu apply is foreground-only and saved-plan-only; destroy/import/state surgery, backups, Cloudflare Email Routing, inbound SES, provider mutations, queued/background mutations, daemon apply, and API/web remain future work.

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

## Bootstrap Direction

The product direction is to keep improving the first-class bootstrap workflow for fresh Debian/Ubuntu Linux servers (VPS or home server) while preserving explicit operator control over host-changing steps.

Supported target:

- Debian / Ubuntu Linux (x86_64 VPS or ARM64 server)
- one shared host tunnel (Docker Compose `cloudflared` by default; systemd optional)
- Traefik retained as the loopback-only local ingress router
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

## Node container security updates

New Node application and React frontend build templates use Node.js 22.23.4. Existing generated Dockerfiles and running services require separate inspection and updates on every host. Inventory actual stacks with homesrvctl sites inventory --json and Docker Compose. After reviewing application compatibility, update the Node base image, rebuild with docker compose build --pull --no-cache, recreate with docker compose up -d, and check health and logs. React uses Node at build time and nginx at runtime; rebuild its frontend image too. Host OS updates do not update container runtimes. Preserve persistent volumes. No repository change establishes the versions running on the VPS or Raspberry Pis.


The React frontend scaffold now uses Vite ^6.4.4 and @vitejs/plugin-react ^4.7.0 to resolve the Vite/esbuild npm audit findings. For existing projects, update package.json, refresh the lockfile with npm install, run npm audit including development dependencies, and verify npm run build before rebuilding the frontend image. Customized projects should review the Vite 6 migration guide: https://v6.vite.dev/guide/migration . Container CI builds both generated images, audits the frontend build dependencies, and checks Node health responses and nginx static serving. These smoke checks do not establish full Rust/Postgres integration or Raspberry Pi runtime compatibility.

