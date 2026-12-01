# meshctl

Self-hosted [Headscale](https://github.com/juanfont/headscale) control server (an open-source, Tailscale-compatible coordination server) running behind Caddy with automatic TLS, plus `meshctl`, a small bash control panel for everyday node management.

> **Status: MVP, intentionally feature-complete for my use.** It runs the mesh network of my homelab (VPS + two personal machines). Known limitations are listed [below](#known-limitations).

## Why this exists

Tailscale's hosted coordination server works well, but it means trusting a third party with your device graph and DNS. Headscale reimplements the same control plane (same clients, same protocol) on your own infrastructure. This repo packages it the way I wanted for my homelab: reproducible, configured from one `.env` file, and easy to copy onto any VPS.

## Architecture

```
Internet
   │
   │ HTTPS (443)
   ▼
┌─────────────┐
│    Caddy    │  ← automatic TLS via Let's Encrypt
└──────┬──────┘
       │ reverse_proxy (internal docker network)
       ▼
┌─────────────┐
│  headscale  │  ← control plane
└─────────────┘
       │
       ▼
   sqlite volume (node registry, keys)
```

Headscale never publishes a port on the host. All traffic terminates TLS at Caddy and is proxied over the internal docker network.

## Stack

| Component | Role |
|---|---|
| `headscale/headscale:0.29.1` | Coordination server (Tailscale-compatible control plane) |
| `caddy:2.11.4` | Reverse proxy + automatic TLS |
| sqlite (volume) | Node registry and keys |
| `meshctl` | Bash control panel: stack lifecycle and node onboarding |

Image versions are pinned on purpose, so a redeploy never silently pulls a new major version.

## Getting started

### 1. Prerequisites

- A domain (or subdomain) pointing at your server, **DNS-only, no CDN proxying** (Cloudflare's orange cloud breaks the long-lived connections headscale needs)
- Docker + Docker Compose
- Ports 80 and 443 open on the host (80 is used for the ACME challenge and the HTTP→HTTPS redirect)

### 2. Configure

```bash
git clone https://github.com/spilbros/meshctl.git
cd meshctl
cp .env.example .env
```

Edit `.env`:

```env
MESH_DOMAIN=mesh.example.com   # control-plane domain
MESH_HTTP_PORT=80              # host ports Caddy publishes
MESH_HTTPS_PORT=443
MESH_BASE_DOMAIN=home.arpa     # MagicDNS suffix for node hostnames
```

`MESH_BASE_DOMAIN` must differ from `MESH_DOMAIN` and must not be its parent, otherwise headscale refuses to start. Everything else lives in `headscale/config.yaml`.

### 3. Run the control panel

```bash
./meshctl
```

```
meshctl — headscale control panel
==================================
1) Start stack (up)
2) Stop stack (down)
3) Add node (preauth key)
4) List nodes
5) Remove node
6) Status
7) Exit
```

**Add node** creates the headscale user if it doesn't exist yet, generates a preauth key with the expiration you choose (default `1h`) and prints a ready-to-paste command for the new device:

```bash
tailscale up --login-server=https://mesh.example.com --authkey=<key>
```

`meshctl` works from any directory and needs nothing beyond bash and docker compose (no `jq`).

You can still use the stack without `meshctl`: `docker compose up -d` and `docker compose exec headscale headscale ...`.

## Project structure

```
meshctl/
├── compose.yaml          # headscale + caddy
├── .env.example          # deployment settings (copy to .env)
├── meshctl               # bash control panel
├── caddy/
│   └── Caddyfile
└── headscale/
    ├── config.yaml
    └── acl.yml
```

A host-specific `compose.override.yaml` (gitignored) is picked up automatically, e.g. to run headscale behind an existing reverse proxy instead of the bundled Caddy.

## Security notes

- Caddy is the only public surface; headscale publishes no host ports.
- `.env` is gitignored.
- The sqlite volume (`headscale_data`) holds node keys and registry state. Back it up before any reinstall.

## Known limitations

- **ACL is allow-all.** `headscale/acl.yml` lets every node reach every other node. That's acceptable for a mesh of my own devices, but before adding devices you don't fully trust, replace it with a deny-by-default, tag-based policy.
- No built-in backup/restore. Back up the `headscale_data` volume manually.
- Uses the public Tailscale DERP relays. The embedded DERP server is disabled.
- `meshctl` is interactive only (numbered menu, no subcommands), so it isn't meant for scripting.

## License

[MIT](LICENSE)
