# n8n Self-Hosted (Docker + Caddy)

A self-hosted [n8n](https://n8n.io) workflow automation setup using Docker Compose with Caddy as a reverse proxy for automatic HTTPS.

## Features

- **n8n** — open-source workflow automation platform
- **Caddy** — automatic TLS via Let's Encrypt / local HTTPS
- **Persistent data** — all volumes mounted to a local `.data/` folder

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)
- A domain name pointed at your server (for public HTTPS deployments)

## Quick Start

**1. Clone the repository**

```bash
git clone <repo-url>
cd n8n
```

**2. Configure environment**

```bash
cp .env.example .env
```

Edit `.env` with your values:

```env
DATA_FOLDER=.data
DOMAIN_NAME=yourdomain.com
SUBDOMAIN=n8n
GENERIC_TIMEZONE=Asia/Yangon
SSL_EMAIL=you@example.com
```

**3. Configure Caddy**

Create the Caddyfile at `.data/caddy_config/Caddyfile`:

```
n8n.yourdomain.com {
    reverse_proxy n8n:5678
}
```

For local development without a domain:

```
:80 {
    reverse_proxy n8n:5678
}
```

**4. Start the stack**

```bash
docker compose up -d
```

n8n will be available at `http(s)://<SUBDOMAIN>.<DOMAIN_NAME>` (port 5678 is also exposed directly).

## Data Persistence

All persistent data is stored under `DATA_FOLDER` (`.data/` by default):

| Path                  | Contents                      |
| --------------------- | ----------------------------- |
| `.data/n8n_data/`     | n8n workflows and credentials |
| `.data/caddy_data/`   | Caddy TLS certificates        |
| `.data/caddy_config/` | Caddy config and Caddyfile    |
| `.data/local_files/`  | Files accessible inside n8n   |
