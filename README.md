# Recogito Studio for Mare Nostrum LAB

This is a fork of [recogito-studio](https://github.com/recogito/recogito-studio) modified for deployment as the Mare Nostrum LAB Recogito instance.

Recogito Studio is ready for self-hosting. Upstream documentation: https://recogitostudio.org/guides/self-hosting/

This repo is the Docker stack (Supabase, Cantaloupe, client container, and related services). The modified web app lives in the sibling [recogito-client](https://github.com/recogito/recogito-client) fork.

> [!IMPORTANT]
> **This fork adds the following to the original Recogito Studio stack:**
> * Environment template retargeted to the Mare Nostrum hosts (`recogito.mn.cenagis.edu.pl` and `srvrecogito.mn.cenagis.edu.pl`), tenant id `recogito_mare_nostrum`, and `INSTALLED_PLUGINS` set to Recogito geotagging and `mn-thesaurus-plugin`.
> * Client compose overlay mounts the GEANT TLS CA used by the MN hosts.

## Quick Start

Deploying the platform requires two steps: generating your configuration and spinning up the containers.

### 1. Configure the environment

An `.env` file is required. Copy the template:

    cp docker/.env.example docker/.env

Then edit `docker/.env`. There is no create-envfile generator in this repo.

**Variables you must edit or provide:**

* Hostname and public URLs: `SITE_URL`, `API_EXTERNAL_URL`, `URI_ALLOW_LIST`, `SUPABASE_HOST`.
* Secrets: `POSTGRES_PASSWORD`, `JWT_SECRET`, `ANON_KEY`, `SERVICE_ROLE_KEY`, `VAULT_ENC_KEY`, `DASHBOARD_PASSWORD`, `MINIO_ROOT_PASSWORD`, `ORG_ADMIN_PW`, `ROOM_SECRET`, `INVITE_CRYPTO_KEY`.
* Mail: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM_ADDRESS`, `GOTRUE_SMTP_SENDER_NAME`.
* Plugins: `INSTALLED_PLUGINS` (example lists geotagging and `mn-thesaurus-plugin`).
* Optional Trigger.dev: `TRIGGER_PROJECT_ID`, `TRIGGER_SECRET_KEY`.

Build the client image from the sibling `recogito-client` repo first (it reads this `.env`). The client Dockerfile also requires `vendor/mn-thesaurus-plugin`.

### 2. Build the client image and recreate the container

In folder containing `recogito-client` and `recogito-studio`:

```bash
cp recogito-studio/docker/.env recogito-client/.env
cd recogito-client
set -a && source .env && set +a
docker build --no-cache -t recogito-studio-client:latest .
rm .env
cd ../recogito-studio/docker
docker compose -f docker-compose.yml -f docker-compose.client.yml up -d --force-recreate client
```
