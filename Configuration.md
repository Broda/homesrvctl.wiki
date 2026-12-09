# Configuration

The default config file is:

```text
~/.config/homesrvctl/config.yml
```

## Initialize And Inspect

```bash
homesrvctl config init
homesrvctl config init --json
homesrvctl config show
homesrvctl config show --stack example.com --json
```

## Default Shape

```yaml
tunnel_name: homesrvctl-tunnel
sites_root: /srv/homesrvctl/sites
apps_root: /srv/homesrvctl/apps
volumes_root: /srv/homesrvctl/volumes
docker_network: web
traefik_url: http://localhost:80
cloudflared_config: /srv/homesrvctl/cloudflared/config.yml
cloudflare_api_token: ""
profiles: {}
```

Existing installs remain non-breaking. If your config already points at `/etc/cloudflared/config.yml` or another explicit path, `homesrvctl` continues to honor that configured value exactly.

The first-class shared setup model uses:

- config: `/srv/homesrvctl/cloudflared/config.yml`
- tunnel credentials JSON: `/srv/homesrvctl/cloudflared/<tunnel-id>.json`
- ownership: `root:homesrvctl`
- permissions:
  - directory `750`
  - files `640`

The tunnel credentials JSON is secret material. It should not be world-readable. If you want unprivileged `homesrvctl` tunnel inspection, grant access through the `homesrvctl` group instead of broad file permissions.

The intended daily-operations model is non-root after one-time bootstrap:

- `sudo homesrvctl bootstrap runtime` creates the shared `homesrvctl` group, adds the operator to `homesrvctl` and `docker`, creates group-writable shared directories (`sites`, `apps`, `volumes`, `cloudflared`, `traefik`), and binds bootstrap Traefik ports to `127.0.0.1` only
- `homesrvctl bootstrap wiring` converges `/srv/homesrvctl/cloudflared/compose.yml` for Docker Compose `cloudflared` by default (or use `sudo homesrvctl bootstrap wiring --runtime systemd` for systemd wiring plus a narrow sudoers rule)
- after logging out and back in, the operator can run stack scaffolding, domain mutation, Docker Compose stack lifecycle, and TUI operations without running `homesrvctl` as root

Membership in the Docker group is powerful and should be granted only to trusted operators.

For the shipped bootstrap Traefik runtime, `traefik_url` should target the web entrypoint on `http://localhost:80` (bound to `127.0.0.1:80:80`). Loopback port `127.0.0.1:8081` is reserved for the Traefik dashboard/API and should not be used as the Cloudflare Tunnel ingress target.

## Optional Routing Profiles

You can define named routing profiles in the main config:

```yaml
profiles:
  edge:
    docker_network: edge
    traefik_url: http://localhost:9000
  internal:
    docker_network: internal-web
    traefik_url: http://localhost:8082
```

## Stack-Local Overrides

Per-stack overrides may also be stored in:

```text
<sites_root|apps_root>/<stack>/homesrvctl.yml
```

Supported stack-local keys:

```yaml
scaffold:
  kind: app
  template: node
profile: edge
docker_network: edge
traefik_url: http://localhost:9001
exposure: internal # optional: internal | private | local | tailscale | public (or `public: false`)
```

New scaffold and wrapper commands write the `scaffold` block as informational metadata. `config show --stack` and the TUI use it to show the stack type, such as `site/static`, `app/node`, or `app-wrapper/static`. Existing stacks without the block continue to work and show the type as unavailable.

Stacks under `sites_root` and `apps_root` are both discovered across core commands (`list`, `refresh`, `observe run`, `ports list`, `config show --stack`, `doctor`, `up`/`down`/`restart`/`cleanup`, and the TUI). Private / internal stacks (`*.internal`, `*.ts.net`, non-hostname `apps_root` apps, or stacks with `exposure: internal` / `public: false`) skip public Cloudflare ingress, DNS, and external HTTPS checks cleanly.

Resolution order is:

1. global config defaults
2. selected profile values, if any
3. direct stack-local overrides

So a stack can select `profile: edge` and still override just `traefik_url` locally.

## Site Catalog Annotations

The read-only `homesrvctl sites` catalog can merge optional user annotations from:

```text
~/.config/homesrvctl/sites.yaml
```

Supported annotation keys are intentionally narrow:

```yaml
sites:
  app.example.com:
    display_name: App
    owner: ops
    repo: git@example.invalid:ops/app.git
    tags: [production]
    notes: primary app
    health_url: https://app.example.com/healthz
    expected_statuses: [200, 204]
    source_project_paths:
      - /opt/src/app
    deployment_kind: app
    app: myapp
    component: web
    stack_dir: /opt/services/apps/myapp-web
    hostnames: [app.example.com]
    volume_paths:
      - /opt/services/volumes/myapp-web/data
```

Compose file discovery across `homesrvctl` recognizes all four standard filenames (`docker-compose.yml`, `docker-compose.yaml`, `compose.yml`, and `compose.yaml`).

Unsupported annotation fields are ignored and reported as catalog issues, which avoids accidentally treating secret-like ad hoc keys as public metadata.

## Cloudflare Token

`cloudflare_api_token` may also be supplied via `CLOUDFLARE_API_TOKEN`.

The token should have at least:

- `Zone:Read`
- `DNS:Edit`

for the zones you want `homesrvctl` to manage.

If you want API-backed tunnel inspection via `homesrvctl tunnel status`, and the newer API-backed tunnel-resolution fallbacks used by `domain` and `validate`, the token also needs permission to read the relevant Cloudflare Tunnel in the owning account.

## Tunnel Resolution Context

`homesrvctl` now resolves the configured tunnel in this order:

1. direct UUID in `tunnel_name`
2. UUID stored in the local `cloudflared` config `tunnel:` field
3. account-scoped Cloudflare API lookup when the local `cloudflared` config points at a credentials file whose JSON contains `AccountTag`

That means `cloudflared` credentials matter for more than runtime startup now. If the local config contains:

```yaml
credentials-file: /etc/cloudflared/<tunnel-id>.json
```

and that JSON includes `AccountTag`, `homesrvctl` can inspect tunnel metadata through the Cloudflare API without relying on `cloudflared tunnel info`.

## Config Safety

`homesrvctl cloudflared status` and `homesrvctl cloudflared config-test` now surface non-fatal warnings for risky ingress ordering, such as a broad wildcard rule that may shadow a later hostname rule or capture traffic intended for a narrower wildcard. The warning text includes concrete remediation hints so you know whether to reorder, narrow, or remove the earlier rule.

For `homesrvctl cloudflared status`, those warnings are advisory. If the runtime is active and the ingress file is still structurally valid, the command remains healthy while surfacing the warnings in both text and JSON output.

`homesrvctl` now also treats config ownership and runtime alignment as first-class setup concerns:

- `homesrvctl cloudflared status` reports whether the configured `cloudflared_config` path exists, is writable by the current user, whether the tunnel credentials JSON is readable, and whether the active runtime is aligned with the configured path
- `homesrvctl cloudflared status` also reports whether the current user is in the expected groups and whether scoped `cloudflared` service control is available
- `homesrvctl cloudflared setup` prints exact shared-group migration commands when a systemd override or config / credentials migration is needed
- `homesrvctl` does not prompt for `sudo` inside the CLI or TUI; it prints the exact privileged commands for you to run manually

For both Docker Compose and systemd setups, the critical rule is simple: `homesrvctl` must be updating the same ingress file the active `cloudflared` runtime is actually using (`docker compose` bind-mount or systemd `--config`). If those paths diverge, domain mutation commands now fail early instead of making partial DNS-only changes. `homesrvctl` prefers a running Docker Compose `cloudflared` container when present and falls back to systemd or unmanaged processes otherwise.

## Operator Model

`homesrvctl` preserves this model:

- Cloudflare Tunnel handles domain-level ingress
- Traefik handles local hostname routing
- Docker Compose runs each site or app
- once `example.com` and `*.example.com` are routed to the tunnel, additional subdomains only need local server changes
