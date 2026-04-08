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
docker_network: web
traefik_url: http://localhost:8081
cloudflared_config: /etc/cloudflared/config.yml
cloudflare_api_token: ""
profiles: {}
```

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
/srv/homesrvctl/sites/<hostname>/homesrvctl.yml
```

Supported stack-local keys:

```yaml
profile: edge
docker_network: edge
traefik_url: http://localhost:9001
```

Resolution order is:

1. global config defaults
2. selected profile values, if any
3. direct stack-local overrides

So a stack can select `profile: edge` and still override just `traefik_url` locally.

## Cloudflare Token

`cloudflare_api_token` may also be supplied via `CLOUDFLARE_API_TOKEN`.

The token should have at least:

- `Zone:Read`
- `DNS:Edit`

for the zones you want `homesrvctl` to manage.

## Config Safety

`homesrvctl cloudflared status` and `homesrvctl cloudflared config-test` now surface non-fatal warnings for risky ingress ordering, such as a broad wildcard rule that may shadow a later hostname rule or capture traffic intended for a narrower wildcard. The warning text includes concrete remediation hints so you know whether to reorder, narrow, or remove the earlier rule.

For `homesrvctl cloudflared status`, those warnings are advisory. If the runtime is active and the ingress file is still structurally valid, the command remains healthy while surfacing the warnings in both text and JSON output.

## Operator Model

`homesrvctl` preserves this model:

- Cloudflare Tunnel handles domain-level ingress
- Traefik handles local hostname routing
- Docker Compose runs each site or app
- once `example.com` and `*.example.com` are routed to the tunnel, additional subdomains only need local server changes
