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
- Reports stack-internal service ports and supports template-aware scaffold port overrides where a shipped app template exposes them
- Starts and stops per-hostname Docker Compose stacks
- Validates the local hosting environment and diagnoses stack routing
- Supports stack-local routing overrides and named routing profiles
- Exposes an operational Textual TUI with keyboard and mouse support plus the common local creation flows: stack scaffolding, apex-domain onboarding, and first-run verification
- Documents a planned future bootstrap direction for fresh Raspberry Pi hosts

## Install

```bash
pip install homesrvctl
```

Running `homesrvctl` with no arguments launches the same Textual dashboard as `homesrvctl tui`.

## Core Commands

```bash
homesrvctl config init
homesrvctl config show --stack example.com --json
homesrvctl bootstrap assess
sudo homesrvctl bootstrap runtime
homesrvctl bootstrap tunnel --account-id <cloudflare-account-id>
sudo homesrvctl bootstrap wiring
homesrvctl bootstrap validate
homesrvctl tunnel status
homesrvctl domain add example.com
homesrvctl domain status example.com
homesrvctl site init example.com
homesrvctl app init app.example.com --template node --port app=3100
homesrvctl ports list --stack app.example.com
homesrvctl up example.com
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
- The first-class `cloudflared` setup model now uses a dedicated `homesrvctl` group so secret tunnel credentials can stay non-public while remaining readable to trusted operators.
- `homesrvctl bootstrap assess` is now shipped as the non-mutating first bootstrap slice for Debian-family Raspberry Pi hosts.
- `homesrvctl bootstrap runtime` is now shipped as the host-baseline bootstrap slice for Docker, `cloudflared`, the shared directories/groups, the external Docker network, and baseline Traefik.
- `homesrvctl bootstrap tunnel` is now shipped as the first mutating bootstrap slice for Cloudflare tunnel provisioning and local bootstrap material writing.
- `homesrvctl bootstrap wiring` is now shipped as the shared-group cloudflared config and service convergence slice.
- `homesrvctl bootstrap validate` is now shipped as the final bootstrap-readiness check for the completed baseline.
- Tagged releases publish to TestPyPI first, then PyPI, then GitHub Releases.
