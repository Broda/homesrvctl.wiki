# Tunnel Inspection

`homesrvctl tunnel status` reports which Cloudflare Tunnel reference the CLI is configured to use, which UUID it resolved, and whether account-scoped API tunnel inspection is available.

## Command

```bash
homesrvctl tunnel status
homesrvctl tunnel status --json
```

## What It Reports

- configured tunnel reference from `tunnel_name`
- resolved tunnel UUID
- resolution source
- account ID when it can be derived from local `cloudflared` credentials
- Cloudflare API tunnel status when account-scoped lookup is available
- actionable API or resolution detail when lookup is partial or unavailable

## Resolution Order

`homesrvctl` resolves the configured tunnel in this order:

1. UUID in `tunnel_name`
2. UUID in the local `cloudflared` config `tunnel:` field
3. Cloudflare API lookup using account context derived from the local `cloudflared` credentials file

Typical `resolution_source` values:

- `config:tunnel_name`
- `cloudflared-config:tunnel`
- `credentials+api`

## API Context

For account-scoped API inspection, the local `cloudflared` config must point at a credentials file, for example:

```yaml
credentials-file: /etc/cloudflared/<tunnel-id>.json
```

and that credentials JSON must include `AccountTag`.

That JSON is secret material. The supported unprivileged operator model is to keep it non-public and grant read access through the dedicated `homesrvctl` group rather than making it world-readable.

The Cloudflare API token also needs permission to read the relevant Cloudflare Tunnel in the owning account.

Tunnel resolution is explicit now: local UUID in `tunnel_name` or the local `cloudflared` config first, then account-scoped API lookup when credentials context exists. There is no `cloudflared tunnel info` fallback.

## When To Use It

Use `tunnel status` when:

- `domain status` or `validate` is resolving a tunnel differently than you expect
- you want to confirm the UUID behind a named tunnel
- DNS looks right but you want to verify the control-plane tunnel reference
- you need to separate local `cloudflared` config issues from Cloudflare API visibility issues

## Adjacent Commands

```bash
homesrvctl validate
homesrvctl domain status example.com
homesrvctl cloudflared status
homesrvctl cloudflared config-test
```

Those commands now reuse the same broader tunnel-resolution model where local credentials and API context are available.

If the current user cannot read the tunnel credentials JSON, `tunnel status` now keeps the resolved tunnel healthy and reports account inspection as unavailable from the current user, with a pointer to `homesrvctl cloudflared setup` for shared-group guidance.
