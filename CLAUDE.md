# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a home lab Docker Compose stack (`shellshocked.dev`) — a self-hosted infrastructure for media management, downloading, streaming, and admin tools. The stack is organized into modular category-based compose files included from a root `docker-compose.yml`.

## Setup

Copy and populate the required files before starting:

```bash
cp .env.example .env                    # Fill in all values
cp -r secrets.example/ secrets/         # Populate each secret file
cp -r appdata.example/ appdata/         # Customize app configs
```

The `.env` file must define `DOCKERDIR` (the absolute path to this repo), `PUID`/`PGID`, `TZ`, `DOMAINNAME`, and VPN/service-specific variables.

## Common Commands

```bash
# Start the full stack
docker compose up -d

# Start a specific service
docker compose up -d traefik

# Restart a service after config change
docker compose restart <service>

# View logs
docker compose logs -f <service>

# Pull latest images and redeploy
docker compose pull && docker compose up -d
```

## Architecture

### Networks

Three isolated Docker networks:
- `default` — standard bridge for internal inter-container communication
- `socket_proxy` (`192.168.91.0/24`) — restricted Docker socket access (only socket-proxy container connects directly to the Docker daemon)
- `reverse_proxy` (`192.168.90.0/24`) — public-facing network; Traefik is statically assigned `192.168.90.254`

### Secrets

All credentials are stored as Docker secrets (files in `$DOCKERDIR/secrets/`), declared in the root `docker-compose.yml`. Services consume them via `/run/secrets/<name>`. For services that require env vars (like Gluetun), `scripts/secrets_loader.sh` is used as an entrypoint wrapper to export secret file contents as environment variables.

### Service Structure

The root `docker-compose.yml` defines networks and secrets, then uses `include:` to pull in all service files from `compose/`:

| Category | Path | Services |
|---|---|---|
| Core | `compose/core/` | Traefik, socket-proxy, OAuth (forward auth), Gluetun (WireGuard VPN) |
| Admin | `compose/admin/` | Homepage, Portainer, Dockge, Dozzle |
| Media | `compose/media/` | Jellyfin, Immich, Nextcloud, Dispatcharr, Navidrome, Soulbeet |
| Arr | `compose/arr/` | Sonarr, Radarr, Prowlarr, Bazarr |
| Downloaders | `compose/downloaders/` | qBittorrent and slskd (both routed through Gluetun VPN) |
| Tools | `compose/tools/` | Jellyseerr, Notifiarr, Unpackerr, Neko, Wizarr |
| Maintenance | `compose/maintenance/` | Watchtower, Deunhealth, docker-gc, Ofelia |
| Security | `compose/security/` | CrowdSec (currently disabled/commented out) |

### Traefik & Routing

- All services expose themselves via Traefik labels — no direct port exposure except for Traefik itself (80/443) and a few special cases
- SSL via Cloudflare DNS challenge (`cloudflare_traefik_key` secret); wildcard cert for `*.${DOMAINNAME}`
- OAuth forward auth middleware protects most services
- Services that need VPN (qBittorrent) use `network_mode: service:gluetun` and are accessed through Gluetun's port mappings

### Adding a New Service

1. Create `compose/<category>/<service>.yml`
2. Add it to the `include:` list in `docker-compose.yml`
3. Add any secrets to `docker-compose.yml` secrets section and to `secrets.example/`
4. Use standard Traefik labels for routing and the `no-new-privileges:true` security option
5. Connect to `reverse_proxy` network if public-facing, `default` for internal-only
