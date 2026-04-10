# Domain Workflow

## Core Lifecycle

```bash
homesrvctl domain add example.com
homesrvctl domain status example.com
homesrvctl domain repair example.com --dry-run
homesrvctl domain remove example.com --dry-run
```

## What `domain add` Does

- Upserts apex and wildcard DNS records through the Cloudflare API
- Reconciles matching apex and wildcard `cloudflared` ingress entries
- Can optionally restart `cloudflared` with `--restart-cloudflared`

## What `domain status` Reports

- expected tunnel target
- the resolved tunnel target used to compute that expected CNAME
- apex and wildcard DNS state
- apex and wildcard ingress state
- whether earlier ingress rules shadow the requested hostname
- whether the current ingress file has non-fatal wildcard shadowing or wildcard-precedence warnings that should be cleaned up, including direct hints about which rule should move or be narrowed
- the same ingress warnings are also surfaced by `homesrvctl doctor <hostname>`
- whether the current state looks repairable by `homesrvctl`
- routing context for the apex stack:
  - default ingress target
  - effective ingress target
  - selected profile
  - source attribution for the effective target

That routing context is useful when a stack is using:

- the global default routing
- a named routing profile
- a routing profile plus direct stack-local override

## What `domain repair` Does

`domain repair` converges stale or partial domain state to the expected DNS and ingress configuration.

## What `domain remove` Does

- removes apex and wildcard DNS records
- removes matching ingress entries
- supports `--dry-run`

## Useful Adjacent Commands

```bash
homesrvctl tunnel status
homesrvctl config show --stack example.com --json
homesrvctl cloudflared status
homesrvctl cloudflared config-test
homesrvctl cloudflared logs
homesrvctl doctor example.com
```

`homesrvctl tunnel status` is useful when `domain status` shows the right DNS shape but you need to confirm which Cloudflare Tunnel UUID the CLI is currently resolving and whether API-backed tunnel inspection is available.
