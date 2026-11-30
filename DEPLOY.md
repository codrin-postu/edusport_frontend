# Deploy

## Overview

Production runs on a single VM with Docker Compose. The frontend, backend
(Strapi 5), PostgreSQL, and an nginx reverse proxy all run as containers on a
shared external Docker network (`edusport_net`). Only nginx publishes ports
on the host. This document covers the frontend; the reverse proxy and TLS
setup live in the backend repo's `DEPLOY.md` because the proxy fronts both
services.

## Prerequisites

- Ubuntu 24.04 LTS VM with Docker Engine and the compose plugin installed
- A non-root user in the `docker` group (used to run deploys)
- SSH access to the VM
- A read-only deploy key added to the GitHub repo (Settings -> Deploy keys)
- DNS A-records for `scoaladepatinaj.com` and `cms.scoaladepatinaj.com`
  pointing at the VM
- The shared Docker network exists: `docker network create edusport_net`
- The backend stack is already deployed (the proxy and Strapi must be
  reachable when the frontend first builds, since some pages fetch at build
  time)

## Step-by-step: first deploy

1. SSH into the VM and clone the repo:

   ```bash
   sudo mkdir -p /opt/edusport
   sudo chown $USER:$USER /opt/edusport
   cd /opt/edusport
   git clone git@github.com:<org>/edusport_frontend.git
   cd edusport_frontend
   ```

2. Create the production env file:

   ```bash
   cp .env.example .env.production
   ${EDITOR:-nano} .env.production
   ```

   Required values:

   - `NEXT_PUBLIC_SITE_URL` -> `https://scoaladepatinaj.com`
   - `NEXT_PUBLIC_STRAPI_URL` -> `https://cms.scoaladepatinaj.com`
   - `STRAPI_API_TOKEN` -> read-only token created in the Strapi admin
   - `REVALIDATE_SECRET` -> shared secret with the Strapi webhook

   `NEXT_PUBLIC_COMMIT_SHA` is overwritten by `scripts/deploy.sh` on every
   deploy and can be left blank.

3. Run the deploy script:

   ```bash
   ./scripts/deploy.sh
   ```

   The script fetches `origin/main`, builds the image, brings the container
   up, waits 10 seconds, then hits `/api/health` to verify. On failure it
   prints the last 80 log lines and exits non-zero.

4. Confirm the container is on the shared network:

   ```bash
   docker network inspect edusport_net | grep edusport-frontend
   ```

   The reverse proxy (in the backend stack) forwards `scoaladepatinaj.com`
   to `http://frontend:3000`.

## Updating

```bash
ssh deploy@<vm-host>
cd /opt/edusport/edusport_frontend
./scripts/deploy.sh
```

`deploy.sh` is idempotent. Re-running it is the supported update path.

## Rollback

```bash
cd /opt/edusport/edusport_frontend
git fetch --prune
git reset --hard <previous-sha>
./scripts/deploy.sh
```

`scripts/deploy.sh` itself runs `git reset --hard origin/main`, so after a
rollback push your fix to `main` rather than relying on a detached checkout.

## Reverse proxy and TLS

See `edusport_backend/DEPLOY.md` for the nginx + Let's Encrypt steps that
front both services. The frontend container exposes port 3000 only on the
internal `edusport_net` network; nginx proxies `scoaladepatinaj.com` to it.

## CMS webhook

After the first deploy, configure Strapi to call the on-demand revalidation
endpoint:

- URL: `https://scoaladepatinaj.com/api/revalidate`
- Method: `POST`
- Header: `x-revalidate-secret: <value of REVALIDATE_SECRET>`

See `ARCHITECTURE.md` for the cache strategy.

## GitHub Actions (optional, disabled by default)

`.github/workflows/deploy.yml` ships disabled (`if: false`). To enable:

1. Create an SSH keypair dedicated to deploys. Add the public key to the
   VM user's `~/.ssh/authorized_keys`.
2. In the GitHub repo, add four secrets:
   - `VM_HOST`
   - `VM_USER`
   - `VM_SSH_KEY` (the private key)
   - `VM_FRONTEND_PATH` (e.g. `/opt/edusport/edusport_frontend`)
3. Flip the guard from `if: false` to
   `if: github.ref == 'refs/heads/main'`.

## Troubleshooting

- **`.env.production missing`** — copy `.env.example` and fill it in.
- **Healthcheck fails after deploy** — `docker compose -f
  docker-compose.production.yml logs --tail=200 frontend`. The script
  already prints the tail on failure.
- **`next/image` 400s on CMS uploads** — the image host is derived from
  `NEXT_PUBLIC_STRAPI_URL`; it must be the public CMS origin, with its scheme.
- **Build fails with "NEXT_PUBLIC_SITE_URL is required"** — set it in
  `.env.production` (no fallback domain exists).
- **Network not found** — `docker network create edusport_net` must run
  once on the VM before any compose `up`.
- **Old revalidations not firing** — confirm the Strapi webhook secret
  matches `REVALIDATE_SECRET` exactly.

## Portal notices and tracking (deploy order and env)

**Deploy order.** The backend (`feat/admin-sat`) and this frontend deploy together. The frontend reads `reason`,
`movedFrom` and the notices routes from the backend; neither side works alone. Deploy the backend first or in
the same window.

**New env vars for the portals** (build args, set in `.env.production`, see `.env.example`):

| Variable                                  | Purpose                                              |
| ----------------------------------------- | ---------------------------------------------------- |
| `NEXT_PUBLIC_UMAMI_WEBSITE_ID_SPORTIV`    | Umami website id for `sportiv.` (unset: no script)   |
| `NEXT_PUBLIC_UMAMI_WEBSITE_ID_ANTRENOR`   | Umami website id for `antrenor.` (unset: no script)  |
| `NEXT_PUBLIC_UMAMI_URL`                   | Umami script URL, shared with the site (required with an id: unset means analytics off, no Umami Cloud fallback) |
| `NEXT_PUBLIC_SENTRY_DSN`                  | GlitchTip DSN, same project as the site (server and browser) |
| `NEXT_PUBLIC_SENTRY_RELEASE`              | release tag (build arg)                              |
| `NEXT_PUBLIC_SENTRY_ENVIRONMENT`          | environment name (build arg)                         |

**Umami websites to create** (two, in the shared Umami instance, owned by the right team): one for the
`sportiv.` host and one for the `antrenor.` host. Copy each Website ID into the matching variable above.

## Errors (GlitchTip)

One GlitchTip project covers the site and both portals (`NEXT_PUBLIC_SENTRY_DSN`). Errors only on
the portals: `sendDefaultPii` is off, there is no session replay, no traces leave portal paths (the site keeps
its 0.1 sampling), and `beforeSend` removes the user, cookies, request body and extras, masks e-mails and ids,
and turns portal URLs into route patterns. Tag the deploy with `NEXT_PUBLIC_SENTRY_RELEASE` /
`NEXT_PUBLIC_SENTRY_ENVIRONMENT` (build args; the server and edge use the same values, so a change needs a rebuild).

## Analytics (Umami)

Privacy-friendly, cookieless analytics (no consent banner needed). The loader is
already wired in `src/app/layout.tsx` and only activates when the env var is set.

**Enable:**
1. Run a Umami instance (self-hosted; needs its own Postgres). Minimal compose service:
   ```yaml
   umami:
     image: ghcr.io/umami-software/umami:postgresql-latest
     environment:
       DATABASE_URL: postgresql://umami:umami@umami-db:5432/umami
       DATABASE_TYPE: postgresql
       APP_SECRET: <random-string>
     depends_on: [umami-db]
     restart: unless-stopped
   umami-db:
     image: postgres:16-alpine
     environment:
       POSTGRES_DB: umami
       POSTGRES_USER: umami
       POSTGRES_PASSWORD: umami
     volumes: [umami-db-data:/var/lib/postgresql/data]
   ```
   Expose it behind nginx (e.g. `analytics.scoaladepatinaj.com`), create a website in
   the Umami dashboard, and copy its Website ID.
2. Set on the frontend:
   - `NEXT_PUBLIC_UMAMI_URL=https://analytics.scoaladepatinaj.com/script.js`
   - `NEXT_PUBLIC_UMAMI_WEBSITE_ID=<website-id>`
3. Redeploy. Pageviews (incl. SPA route changes) track automatically → covers pages
   visited and user flows (Umami "Journeys").

**Portals (sportiv. and antrenor.):** one Umami website per portal host. Create two websites and set
`NEXT_PUBLIC_UMAMI_WEBSITE_ID_SPORTIV` and `NEXT_PUBLIC_UMAMI_WEBSITE_ID_ANTRENOR` (build args, like the
others; same `NEXT_PUBLIC_UMAMI_URL`). Unset id: no script on that portal. Only page views are sent, with the
route pattern as the URL (for example `/[athlete]/concursuri/[result]`; invite links are `/invite`) and an empty
title and referrer: no names, e-mails, ids or query strings reach Umami. No custom events there.

**Custom events** (via `src/lib/analytics.ts` `track()`): `inscriere.step_next`,
`inscriere.submit_success` (enrollment funnel), `contact.submit`, `voluntariat.submit`,
`parteneri.submit`. Add more with `track("section.action", { ...data })`.

## Reference

| Variable                         | Required | Example                                |
| -------------------------------- | -------- | -------------------------------------- |
| `NEXT_PUBLIC_SITE_URL`           | yes      | `https://scoaladepatinaj.com`          |
| `NEXT_PUBLIC_STRAPI_URL`         | yes      | `https://cms.scoaladepatinaj.com`      |
| `STRAPI_API_TOKEN`               | yes      | (Strapi-issued, server-side only)      |
| `REVALIDATE_SECRET`              | yes      | random 32-byte base64 string           |
| `NEXT_PUBLIC_COMMIT_SHA`         | auto     | injected by `scripts/deploy.sh`        |

Ports inside `edusport_net`: frontend 3000, backend 1337, postgres 5432.
None are published on the host. nginx (in the backend stack) publishes 80
and 443.

## Production env file from a GitHub secret

`.env.production` on the VM is written by the deploy workflow from the
repository secret `ENV_PRODUCTION` (the whole dotenv file). Edit the secret,
then run the deploy; do not edit the file on the VM, the next deploy
overwrites it. An empty or missing secret fails the deploy before anything
changes on the server. When the content differs, the previous file is kept as
`.env.production.bak-<UTC timestamp>` (newest 5 kept) and the new file is
installed with mode 600. The log shows only the line count and
changed/unchanged, never values.
