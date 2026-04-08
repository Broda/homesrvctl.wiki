# Configuration

The default config file is:

```text
~/.config/homesrvctl/config.yml
```

## Initialize

```bash
homesrvctl config init
homesrvctl config init --json
```

## Default Shape

```yaml
tunnel_name: homesrvctl-tunnel
sites_root: /srv/homesrvctl/sites
docker_network: web
traefik_url: http://localhost:8081
cloudflared_config: /etc/cloudflared/config.yml
cloudflare_api_token: ""
```

## Cloudflare Token

`cloudflare_api_token` may also be supplied via `CLOUDFLARE_API_TOKEN`.

The token should have at least:

- `Zone:Read`
- `DNS:Edit`

for the zones you want `homesrvctl` to manage.

## Operator Model

`homesrvctl` preserves this model:

- Cloudflare Tunnel handles domain-level ingress
- Traefik handles local hostname routing
- Docker Compose runs each site or app
- once `example.com` and `*.example.com` are routed to the tunnel, additional subdomains only need local server changes
