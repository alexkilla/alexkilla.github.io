# Deploying to the VPS (Docker Compose + Traefik)

```
Internet ──► :80/:443 Traefik (wildcard *.alexkilla.dev, Let's Encrypt DNS-01)
                 │  docker network "proxy"
                 ├── curriculum   → curriculum.alexkilla.dev
                 ├── rifapp       → rifapp.alexkilla.dev   (same label pattern)
                 └── api@internal → traefik.alexkilla.dev  (dashboard, basic auth)
```

| Path in repo | Goes to on VPS | What it is |
|---|---|---|
| `deploy/traefik/` | `/opt/traefik/` | Edge proxy, wildcard cert, shared middlewares |
| `deploy/curriculum/docker-compose.yml` | `/opt/apps/curriculum/` | App service (copied by CI on every deploy) |
| `deploy/curriculum/Dockerfile` | — | Jekyll build → nginx image, pushed to GHCR |
| `.github/workflows/deploy-curriculum.yml` | — | build → GHCR → SSH `compose pull && up -d` |

## 1. DNS

Pick where `alexkilla.dev` DNS lives. It must be a provider Traefik/lego can drive
for DNS-01 ([list](https://doc.traefik.io/traefik/https/acme/#providers)).
Hostinger DNS is **not** supported, so the easy path is Cloudflare (free): add the
zone there and change the nameservers at your registrar.

Records (Cloudflare: set to **DNS only / grey cloud** at first):

| Type | Name | Value |
|---|---|---|
| A | `alexkilla.dev` | `<VPS IPv4>` |
| A | `*.alexkilla.dev` | `<VPS IPv4>` |
| AAAA | `*` and `@` | `<VPS IPv6>` (optional) |

The wildcard record means new apps need **no DNS change**, only labels.

Keep Netlify serving the current site until step 5 is verified, then cut over.

## 2. VPS prep (once)

```bash
# firewall: only SSH + web
ufw allow OpenSSH && ufw allow 80,443/tcp && ufw enable
# (also open 80/443 in the Hostinger hPanel firewall if it's enabled)

docker network create proxy

# deploy user for CI
adduser --disabled-password deploy && usermod -aG docker deploy
mkdir -p /opt/traefik /opt/apps && chown -R deploy: /opt/apps
```

> Being in the `docker` group is root-equivalent. Fine for a personal box; use a
> dedicated key for CI and nothing else.

## 3. Traefik

```bash
# copy deploy/traefik/* to /opt/traefik, then:
cd /opt/traefik
cp .env.example .env && chmod 600 .env     # set ACME_EMAIL, DNS_PROVIDER + token
htpasswd -nB admin > secrets/dashboard.htpasswd   # apt install apache2-utils
docker compose up -d
docker logs -f traefik    # wait for the wildcard cert
```

`.env.example` starts on the **Let's Encrypt staging** CA. Once the log shows the
cert was obtained, comment out `ACME_CA_SERVER`, `rm letsencrypt/acme.json`,
and `docker compose up -d` again for a real cert.

Cloudflare token: *My Profile → API Tokens → Create → "Edit zone DNS"*, scoped to
the `alexkilla.dev` zone.

Swapping provider later = change `DNS_PROVIDER` + its env vars in `.env`, nothing else.

## 4. GitHub Actions (curriculum)

Repo → Settings → Secrets and variables → Actions (or an environment named `production`):

| Secret | Value |
|---|---|
| `VPS_HOST` | VPS IP or hostname |
| `VPS_USER` | `deploy` |
| `VPS_SSH_KEY` | private key (ed25519) whose public half is in `~deploy/.ssh/authorized_keys` |
| `VPS_KNOWN_HOSTS` | output of `ssh-keyscan -t ed25519 <VPS_HOST>` |

The image goes to `ghcr.io/alexkilla/curriculum`. GHCR packages start **private**:
either make the package public (Package settings → Change visibility), or on the
VPS run once as `deploy`:
`echo <PAT with read:packages> | docker login ghcr.io -u alexkilla --password-stdin`.

Push to `master` (or run the workflow manually) to deploy.

## 5. Verify & cut over

```bash
curl -I http://curriculum.alexkilla.dev     # 301 → https
curl -I https://curriculum.alexkilla.dev    # 200, Let's Encrypt cert for *.alexkilla.dev
```

Then point the apex/`www` where you want them and remove the site from Netlify.

## Adding another app (e.g. rifapp)

Any compose file on the VPS, joined to `proxy`:

```yaml
services:
  rifapp:
    image: ghcr.io/alexkilla/rifapp:latest
    restart: unless-stopped
    networks: [proxy]
    labels:
      - traefik.enable=true
      - traefik.http.routers.rifapp.rule=Host(`rifapp.alexkilla.dev`)
      - traefik.http.routers.rifapp.entrypoints=websecure
      - traefik.http.routers.rifapp.middlewares=secure-headers@file
      - traefik.http.services.rifapp.loadbalancer.server.port=3000   # app's port
networks:
  proxy:
    external: true
```

If the app has a database, put the DB on a second, internal network so only the
app (not Traefik) can reach it.

## alexkilla.com later

Add a second cert domain in `deploy/traefik/docker-compose.yml`:

```
- --entrypoints.websecure.http.tls.domains[1].main=alexkilla.com
- --entrypoints.websecure.http.tls.domains[1].sans=*.alexkilla.com
```

Its DNS must also be on a DNS-01-capable provider (same token if both zones are in Cloudflare).

## Notes

- Traefik is pinned to `v3.6`; older 3.x can't talk to Docker Engine 29+.
- The Docker socket is mounted read-only, but read access is still powerful. For
  extra hardening, put a socket proxy (e.g. `tecnativa/docker-socket-proxy`) in front.
- Turn on `sniStrict` in `dynamic/middlewares.yml` once the cert exists, so unknown
  hostnames get no TLS answer.
- `.circleci/config.yml` and the root `Dockerfile`/`docker-compose.yml` are the old
  dev setup and are untouched.
