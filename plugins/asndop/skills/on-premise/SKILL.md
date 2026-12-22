---
name: on-premise
description: Install and keep an Asndop on-premises installation healthy — Docker Compose with the public asndop-onprem image, cosign signature check, first start and first ADMIN, licence activation online or offline, licence domains proven by DNS TXT, monthly signed usage statement, backups and updates. Finishes when "Installation activated", "Domains proven" and "Version current" read DONE.
---

Description (fr) : installer et tenir à jour une installation Asndop sur site — Docker Compose avec l'image publique asndop-onprem, vérification de la signature cosign, premier démarrage et premier ADMIN, activation de la licence en ligne ou hors ligne, domaines de la licence prouvés par DNS TXT, relevé mensuel signé, sauvegardes et mises à jour. Terminé quand les étapes « Installation activée », « Domaines prouvés » et « Version à jour » sont à Fait.

# Install and run Asndop on-premises

## When to use this skill

Use this skill when the company runs Asndop on its own servers — "install Asndop on our server", "activate our licence", "the widget says the licence is inactive", "update Asndop to the latest version" — or when `onboarding` reports `INSTALLATION_ACTIVATED`, `DOMAINS_PROVEN`, or `VERSION_CURRENT` as missing.

The on-premises offer is a single public, signed image, `registry.asndop.com/asndop/asndop-onprem:<version>`, started with one `docker-compose.yml` next to a PostgreSQL 16 or 17 database. The installation serves its own console, widget, API, and MCP server at its public URL. There's no Asndop administrator inside it.

Pair it with `onboarding` for the full checklist, then `widget`, `identity`, `tools`, `testing`, and `go-live`, which work the same way against the installation.

## Before you start

- **Two places, two views.** The **installation** (its own console and MCP server, at `ASNDOP_PUBLIC_URL`) sees the licence activation, the version, and everything about the widgets and the assistants. The **company account in the Cloud** (`https://console.asndop.com`) holds licences, domains, quotes, and the activation of offline requests. A signal one side can't see reads `UNKNOWN`: check it on the other side.
- **Connect to the right MCP server.** Set the plugin's `api_base` to the installation's public URL (`ASNDOP_PUBLIC_URL`), then configure the plugin with an integration key created in the installation's **Connectors** screen (Claude Code asks for it; never paste it into the chat). For licence and domain questions held in the Cloud, a second Claude Code session with `api_base` = `https://api.asndop.com` reads the Cloud company: `list_company_licenses`, `list_company_domains`.
- **No Internet on the server?** Claude Code can't reach the marketplace or `asndop.com` from there. Install the plugin from a local folder with `claude --plugin-dir <folder>`, and use the documentation embedded in the installation (`docs_search` falls back to it, or says it can't reach the index).
- **You don't run commands on the user's servers without their yes.** Prepare the commands, show them, and let the user run them or approve each one.

## Choose your method

1. **Installation's MCP server + shell commands approved by the user** — read state through the MCP server, prepare each command. **Always prefer this.**
2. **Console + shell commands** — before the installation is up, or without a connected server, follow the installation guide with the user.

Always take versions, commands, and variables from the documentation of the version being installed: `docs_search("on-premises installation")` and the [downloads](https://asndop.com/en/on-premises/downloads) and [release notes](https://asndop.com/en/on-premises/release-notes) pages.

## Step 1: Install

Prerequisites: Docker with Compose v2, PostgreSQL 16 or 17 (the Compose service or an existing server), an HTTPS reverse proxy routing the public domain to local port `8098`, and outbound access to `https://api.asndop.com` for online activation (otherwise, offline activation).

1. **Get the files** for the chosen version from the downloads page: `docker-compose.yml` and `env.example`. Don't write the Compose file from memory.
2. **Create `.env`** next to it, from `env.example`. Four variables are required: `ASNDOP_VERSION`, `ASNDOP_PUBLIC_URL` (for example `https://assistant.example.com`), `ASNDOP_WIDGET_ALLOWED_ORIGINS` (the host app's origins), and `ASNDOP_DB_PASSWORD`. The user generates and types the password; `.env` stays out of version control. `ASNDOP_LICENSE_KEY` can stay empty: the key can be pasted into the console instead.
3. **Verify the image signature** before trusting it. Check the release key's fingerprint against the one in the documentation and the contract, then:

   ```bash
   openssl pkey -pubin -in asndop-release.pub -outform DER | sha256sum
   cosign verify --key asndop-release.pub --insecure-ignore-tlog=true \
     registry.asndop.com/asndop/asndop-onprem:<version>
   ```

   The command prints the signed digest (`sha256:…`). Pin it if the image is copied into an internal registry.
4. **Start**: `docker compose pull`, `docker compose up -d`, `docker compose ps` (wait for `healthy`).
5. **Read the installation code**: `docker compose logs asndop | grep "Code d'installation"`.
6. **Create the first `ADMIN`**: open the public URL; the first-start wizard asks for the installation code, then the administrator's name, email, and password. The user does this in the browser.

Without Internet on the server, prepare the images on a connected machine (signature check, `docker pull`, `docker save`, `sha256sum`), copy the archive, then `sha256sum -c` and `docker load` on the server. The downloads page has the exact commands and the `preparer-hors-ligne.sh` script.

## Step 2: Activate the licence (`INSTALLATION_ACTIVATED`)

The licence key is a secret. Never ask for it in the chat. The user pastes it into the installation console's **License** screen, or sets `ASNDOP_LICENSE_KEY` in `.env`.

- **Online**: the console contacts `https://api.asndop.com` and records a signed activation certificate bound to this installation.
- **Offline**: download the request file from **License**, upload it from another computer to the **Licences** tab of the Cloud company account, then paste the certificate back into the installation.

A licence works on one installation. It must be activated before its activation deadline (30 days after issue by default). Moving it uses the transfer in the Cloud company account. A 14-day self-service trial exists; see `docs_search("licence trial")`. `integration_status` on the installation turns `INSTALLATION_ACTIVATED` to `DONE`; without activation, the widget refuses sessions with `license.inactive`.

The licence also sets how many widgets the installation can run. A licence issued before multi-widget support covers 1 widget. Creating a widget beyond the limit fails with `license.widget_limit`. If the licence is reduced, the oldest active widgets keep serving and the others refuse sessions with the same code. More widgets need a new licence from the Cloud company account; each widget is priced as one licence.

## Step 3: Prove the licence's domains (`DOMAINS_PROVEN`)

The licence's domains are proven in the **Cloud company account** (**Company > Domains**, `/compagnie/domaines`). For each domain not yet `DNS_VERIFIED`:

1. Read the expected TXT record exactly as the Cloud console shows it, on `_asndop-verification.<domain>`. Don't invent the value.
2. Give the user the DNS record to create in their DNS provider. Don't touch their DNS yourself.
3. Check it's published: `dig +short TXT _asndop-verification.<domain>`.
4. The verification is started from the Cloud company account. Don't start it without the user's yes.

The widget's origins must belong to the licence's domains.

## Step 4: Keep the version current (`VERSION_CURRENT`)

1. Compare the installation's version (`integration_status`, or `ASNDOP_VERSION`) with the release notes: `docs_search("release notes")`. A withdrawn version turns `VERSION_CURRENT` to `MISSING`.
2. Prepare the update and show it, step by step:
   - read the release notes between the two versions;
   - back up the database and the keys volume:

     ```bash
     docker compose exec postgres pg_dump -U asndop asndop > sauvegarde-asndop.sql
     docker run --rm -v <project>_asndop_keys:/k:ro -v "$PWD":/b alpine tar czf /b/cles-asndop.tgz -C /k .
     ```

   - verify the new image's signature with `cosign`;
   - change `ASNDOP_VERSION` in `.env`, then `docker compose pull` and `docker compose up -d`.
3. The container applies migrations on start-up and keeps configurations, tools, curations, and conversations. A version published after the licence's end of maintenance won't start: check the licence first.

Run nothing on the server without the user's explicit yes for each command.

## Step 5: Send the monthly usage statement

On the 1st of each month, the installation closes the previous month's statement and signs it with the instance key. The user opens **Usage > Statements**, previews it, downloads `releve-AAAA-MM.json` and `releve-AAAA-MM.json.sig`, and sends both files to `equipe@asndop.com`. It contains counters only: no text, no user identifier, no URL.

## Done when

On the installation, `integration_status` shows `INSTALLATION_ACTIVATED`, `DOMAINS_PROVEN`, and `VERSION_CURRENT` as `DONE`. If a signal reads `UNKNOWN` because it lives in the Cloud company account, confirm it there and say so. Then continue with `widget`.

## Guardrails

- **Never run a command on the user's server, change DNS, or start a verification without their explicit yes**, one command at a time.
- **Never ask for, print, or commit a secret**: licence key, database password, `ASNDOP_KEYRING_SECRET`, `ASNDOP_SESSION_SIGNING_SECRET`, SMTP password. `.env` stays out of git.
- **Never delete volumes** (`asndop_pgdata`, `asndop_keys`) or run `docker compose down -v`. Losing `asndop_keys` loses the instance identity and the stored secrets.
- **Always verify the image signature** before installing or updating.
- **Back up before every update.**
- **Use the documentation of the installed version** (`docs_search`) instead of commands from memory.

## Common pitfalls

- **`api_base` pointing at the Cloud** while auditing an installation. The Cloud doesn't see the installation's widget or sessions.
- **The reverse proxy doesn't forward the public URL.** `ASNDOP_PUBLIC_URL` must be the exact HTTPS URL users reach; the console, the widget, and the MCP server are all served there.
- **Origins outside the licence's domains.** The widget refuses them even if they're declared.
- **Losing the keys volume** during a migration. Back it up with the database.
- **Updating past the end of maintenance.** The new container refuses to start; renew the licence first.
- **Resetting the first `ADMIN` without SMTP**: `docker compose exec asndop asndop-admin reset-password --email <address>`, run by the user.

## Related docs

- [On-premises installation](https://asndop.com/en/docs/on-premises-installation) — `docs_search("on-premises installation")`
- [Licence and updates](https://asndop.com/en/docs/licence-and-updates)
- [Downloads](https://asndop.com/en/on-premises/downloads) and [release notes](https://asndop.com/en/on-premises/release-notes)
- [AI models](https://asndop.com/en/docs/ai-models), for models on the internal network
