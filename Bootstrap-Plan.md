# Bootstrap Plan

This page describes the shipped bootstrap slices plus the planned long-term direction for turning `homesrvctl` into a fresh-host bootstrap tool.

## Current Shipped Slice

The currently shipped bootstrap slices are:

```bash
homesrvctl bootstrap assess
homesrvctl bootstrap assess --json
sudo homesrvctl bootstrap runtime
homesrvctl bootstrap runtime --dry-run --json
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id> --json
sudo homesrvctl bootstrap wiring
homesrvctl bootstrap wiring --dry-run --json
homesrvctl bootstrap validate
homesrvctl bootstrap validate --json
```

`bootstrap assess` is non-mutating. It reports whether the current host looks:

- `fresh`
- `partial`
- `ready`
- `unsupported`

relative to the first bootstrap target for Debian-family Raspberry Pi hosts.

`bootstrap tunnel` is the first mutating bootstrap slice. It can:

- create a locally managed Cloudflare tunnel through the API
- safely reuse an existing tunnel when matching local credentials are already available
- write bootstrap tunnel credentials and a minimal local `cloudflared` config
- normalize the main `homesrvctl` config tunnel reference to the resolved UUID

It does not yet install packages, create the shared host layout, or wire the `cloudflared` service.

`bootstrap runtime` is the host-baseline bootstrap slice. It can:

- install Docker Engine, Docker Compose, and `cloudflared`
- create the shared `homesrvctl` Unix group and `/srv/homesrvctl` directory layout
- add the selected operator user to the `homesrvctl` and `docker` groups
- create the shared external Docker network
- write and start the baseline Traefik runtime

It does not yet wire the `cloudflared` service or finish the final config/service convergence story.

`bootstrap wiring` is the shared-group cloudflared convergence slice. It can:

- create the main config when it is still missing
- normalize `cloudflared_config` to `/srv/homesrvctl/cloudflared/config.yml`
- migrate local tunnel credentials into the shared config directory
- write the shared cloudflared config
- install the required systemd unit or override
- enable the `cloudflared` service

It expects the tunnel credentials to already exist locally, typically from `bootstrap tunnel` or an earlier local `cloudflared` setup.
In the supported shared-group model, the shared config file is group-writable for trusted operators while the tunnel credentials JSON remains non-public.

`bootstrap validate` is the final shipped bootstrap-readiness slice. It can:

- reuse the existing bootstrap assessment as the host-support baseline
- run the existing `validate` host checks
- confirm tunnel resolution through the configured tunnel reference
- require a fully `ready` shared-group `cloudflared` setup, not just `partial`
- report one explicit result for the current host: `ready`, `not_ready`, or `unsupported`

## Current Reality

Today, `homesrvctl` assumes the hosting platform already exists:

- Docker and Docker Compose are installed
- Traefik is already working
- `cloudflared` is already installed and configured
- a Cloudflare Tunnel already exists and is locally usable

On a fresh Raspberry Pi, `homesrvctl` currently provides assessment, host runtime bootstrap, Cloudflare tunnel provisioning, shared-group cloudflared wiring, final baseline validation, setup guidance, domain lifecycle management, stack scaffolding, and operational controls for a partially converged platform. It does not provision the full platform from scratch yet.

## Planned First Target

The first bootstrap target is:

- Raspberry Pi OS / Debian-family Linux
- `apt` + `systemd`
- one shared host tunnel
- Traefik retained as the local ingress router
- Cloudflare API token as the primary setup credential

Browser-login-based setup may come later, but it is not the first target.

## Desired First-Run Outcome

Long term, the goal is:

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

The planned bootstrap workflow needs to cover:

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
