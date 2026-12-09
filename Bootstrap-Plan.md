# Bootstrap Plan

This page describes the shipped bootstrap slices plus the remaining direction for turning `homesrvctl` into a smoother fresh-host bootstrap tool.

## Current Shipped Slice

The currently shipped bootstrap slices are:

```bash
homesrvctl bootstrap assess
homesrvctl bootstrap assess --json
sudo homesrvctl bootstrap runtime
homesrvctl bootstrap runtime --dry-run --json
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id> --json
homesrvctl bootstrap wiring
homesrvctl bootstrap wiring --dry-run --json
sudo homesrvctl bootstrap wiring --runtime systemd
homesrvctl bootstrap validate
homesrvctl bootstrap validate --json
```

`bootstrap assess` is non-mutating. It reports whether the current host looks:

- `fresh`
- `partial`
- `ready`
- `unsupported`

relative to the supported Debian/Ubuntu Linux server bootstrap target.

`bootstrap tunnel` is the first mutating bootstrap slice. It can:

- create a locally managed Cloudflare tunnel through the API
- safely reuse an existing tunnel when matching local credentials are already available
- write bootstrap tunnel credentials and a minimal local `cloudflared` config
- normalize the main `homesrvctl` config tunnel reference to the resolved UUID

It is intentionally scoped to tunnel provisioning and local tunnel material. Use `bootstrap runtime` and `bootstrap wiring` for the host runtime and service convergence steps.

`bootstrap runtime` is the host-baseline bootstrap slice. It can:

- install Docker Engine, Docker Compose, and `cloudflared`
- create the shared `homesrvctl` Unix group and `/srv/homesrvctl` directory layout (`sites`, `apps`, `volumes`, `cloudflared`, and `traefik`)
- add the selected operator user to the `homesrvctl` and `docker` groups
- make stack and shared `cloudflared` directories writable by the trusted operator group
- create the shared external Docker network
- write and start the baseline Traefik runtime with loopback-only port bindings (`127.0.0.1:80:80` and `127.0.0.1:8081:8080`) so neither the web entrypoint nor dashboard/API is exposed directly on a public VPS interface

It is intentionally scoped to the host runtime baseline. Use `bootstrap wiring` for the final `cloudflared` config and service convergence step.

`bootstrap wiring` is the `cloudflared` convergence slice. It defaults to `--runtime docker` (Docker Compose) and also supports `--runtime systemd`. It can:

- create the main config when it is still missing
- normalize `cloudflared_config` to `/srv/homesrvctl/cloudflared/config.yml`
- migrate local tunnel credentials into the shared config directory
- write the shared cloudflared config
- in `--runtime docker` mode (default): write `/srv/homesrvctl/cloudflared/compose.yml` and start `cloudflared` via `docker compose up -d`
- in `--runtime systemd` mode (requires `sudo`): install the required systemd unit or override, install a scoped sudoers policy for `cloudflared` restart/reload, and enable the `cloudflared` service

It expects the tunnel credentials to already exist locally, typically from `bootstrap tunnel` or an earlier local `cloudflared` setup.
In the supported shared-group model, the shared config directory and config file are writable for trusted operators while the tunnel credentials JSON remains non-public and group-readable.
Operators should log out and back in after group membership changes so the current shell sees `homesrvctl` and `docker` access.

`bootstrap validate` is the final shipped bootstrap-readiness slice. It can:

- reuse the existing bootstrap assessment as the host-support baseline
- run the existing `validate` host checks
- confirm tunnel resolution through the configured tunnel reference
- require a fully `ready` shared-group `cloudflared` setup, not just `partial`
- report one explicit result for the current host: `ready`, `not_ready`, or `unsupported`

## Current Reality

For existing hosts, `homesrvctl` still works as an operator CLI over the established Cloudflare Tunnel, Traefik, and Docker Compose model.

For Debian/Ubuntu Linux servers (VPS or home server), `homesrvctl` now ships explicit bootstrap slices for assessment, host runtime bootstrap, Cloudflare tunnel provisioning, Docker Compose (or systemd) `cloudflared` wiring, and final baseline validation. What is not shipped is a single fully automated first-run wizard; the supported path is the explicit command sequence above.

## Supported Target

The bootstrap target is:

- Debian / Ubuntu Linux (x86_64 VPS or ARM64 server)
- `apt` + `systemd`
- one shared host tunnel (Docker Compose `cloudflared` by default; systemd optional)
- Traefik retained as the loopback-only local ingress router
- Cloudflare API token as the primary setup credential

Browser-login-based setup may come later, but it is not the first target.

## Desired First-Run Outcome

The goal of the shipped slices and future polish is:

1. install `homesrvctl`
2. run a bootstrap workflow
3. end with:
   - Docker
   - Docker Compose
   - Traefik
   - `cloudflared`
   - shared directories and Unix group wiring
   - a Cloudflare tunnel
   - a ready `homesrvctl` config
4. use `domain add`, `site init`, `app init`, and `up` without a separate one-time Cloudflare dashboard setup step

## Major Responsibilities

The bootstrap workflow covers these responsibilities through explicit commands:

- fresh-host assessment
- Debian-family package and service installation
- baseline Traefik runtime setup
- Cloudflare tunnel creation or reuse through the API
- `cloudflared` config and service wiring
- `homesrvctl` config creation
- first-run validation

## Planned Milestone Shape

The roadmap currently splits this into:

- `12.1 Bootstrap Assessment`
- `12.2 Cloudflare Tunnel Provisioning`
- `12.3 Host Runtime Bootstrap`
- `12.4 Config And Service Wiring`
- `12.5 First-Run Validation`

## Out Of Scope For The First Bootstrap Target

The first bootstrap target is not planned to include:

- non-Debian Linux families
- cross-platform host provisioning
- one tunnel per domain or per app
- browser-login-first setup as the primary path
