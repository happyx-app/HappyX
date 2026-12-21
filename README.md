<div align="center">

<img src="docs/images/logo.svg" alt="HappyX logo" width="112" height="112">

# HappyX

**How is your Discord server really doing?**

A Discord bot that asks your team how they feel every working day, anonymously,
and turns the answers into reports and charts the admin can actually read.

[![Self-hosted](https://img.shields.io/badge/self--hosted-Docker-8b5cf6?style=flat-square)](#self-host)
[![Discord bot](https://img.shields.io/badge/Discord-bot-5865F2?style=flat-square&logo=discord&logoColor=white)](https://github.com/happyx-app/HappyX.Bot)
[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&logo=go&logoColor=white)](https://github.com/happyx-app/HappyX.Api)
[![TypeScript](https://img.shields.io/badge/TypeScript-Vite-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://github.com/happyx-app/HappyX.Web)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&logo=postgresql&logoColor=white)](deploy/stack.yml)
[![Docker](https://img.shields.io/badge/images-GHCR-fbbf24?style=flat-square&logo=docker&logoColor=white)](#self-host)

[Features](#features) ·
[Screenshots](#screenshots) ·
[Architecture](#architecture) ·
[Self-host](#self-host) ·
[Development](#run-it-locally)

<br>

<img src="docs/images/landing.png" alt="HappyX landing page: 'How is your Discord server really doing?' next to the daily survey as it looks in Discord" width="880">

</div>

<br>

## How it works

| 1. Add the bot | 2. Everyone gets a daily question | 3. The admin gets the report |
| --- | --- | --- |
| Invite HappyX to your server. It registers the server and its members, and keeps every server's data apart, so one bot serves as many servers as you like. | On working days each member (bots aside) gets a DM: pick a face from 😞 to 🤩, add a comment if they want. Anonymous by default. | Every week or month the admin gets an image with the average mood, the daily trend and how answers spread, plus a web dashboard with charts. |

<div align="center">
<img src="docs/images/discord-survey.png" alt="The daily survey in Discord: five mood buttons and 'Don't ask me again'" width="620">
</div>

## Features

<table>
<tr>
<td width="33%" valign="top">

### 🕶️ Anonymous by default
Admins see results, not names, unless the server chooses otherwise. Answers given while
anonymous **stay anonymous** even if the server goes public later.

</td>
<td width="33%" valign="top">

### 🖼️ Image reports
A weekly or monthly summary by DM, readable at a glance, in the server's language. The DM can be
turned off, and `/happyx report` shows it on demand.

</td>
<td width="33%" valign="top">

### 📈 Web dashboard
Log in with Discord to see each server's charts and messages for any period, and **My
evolution**: your own mood across all your servers. Light and dark theme.

</td>
</tr>
<tr>
<td valign="top">

### 🙌 Kudos
`/happyx kudos @someone` thanks a teammate in public. They get a DM, and the reports count and
quote them.

</td>
<td valign="top">

### 🎲 «Who's who?»
A weekly icebreaker: everyone answers a question, then guesses on the web who wrote what. The
team proposes next week's question.

</td>
<td valign="top">

### ⚙️ Your rules
Working days, survey time and timezone, report frequency, language, and your own survey message
with variables like `{{user.name}}` or `{{user.streak}}`.

</td>
</tr>
<tr>
<td valign="top">

### 🎯 Role filters
Choose who gets the survey and who plays the game: everyone, everyone except some roles, or only
some roles.

</td>
<td valign="top">

### 🔑 Admins and permissions
One main admin receives the reports. Give other members or Discord roles **view** (reports) or
**manage** (also settings) access.

</td>
<td valign="top">

### 🔒 Privacy built in
One-click opt-out for members, GDPR export and erase of your own data, server export, and a
danger zone that deletes a server and all its data.

</td>
</tr>
<tr>
<td valign="top">

### 🏢 Many servers, no mixing
The Discord server is the tenant key in every query. The same person in two servers is two
separate histories.

</td>
<td valign="top">

### 🌍 Multilingual
The bot speaks English, Spanish, Catalan, German, French, Italian and Brazilian Portuguese; the
dashboard English and Spanish. Adding a language is one JSON file.

</td>
<td valign="top">

### 💾 Easy to run
Three small Docker images on GHCR (amd64 and arm64), one Compose file, and nightly Postgres
backups with rotation.

</td>
</tr>
</table>

## Screenshots

**Server dashboard.** Average mood, daily trend, answers by mood and the (anonymous) messages, for
any period.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/report-dark.png">
  <img src="docs/images/report.png" alt="Server dashboard: average mood, answers, daily mood chart, answers by mood and anonymous messages">
</picture>

**My evolution.** Every member sees their own answers, one line per server. Nobody else does.

<img src="docs/images/evolution.png" alt="My evolution: your own mood over the month, one line per server">

<table>
<tr>
<th width="50%">The report image the admin receives</th>
<th width="50%">«Who's who?» on the web</th>
</tr>
<tr>
<td valign="top"><img src="docs/images/report-image.png" alt="Weekly report image: average mood, answers, people, kudos, daily trend and distribution"></td>
<td valign="top"><img src="docs/images/game.png" alt="The Who's who game: guess who wrote each answer"></td>
</tr>
</table>

**Kudos in Discord.**

<img src="docs/images/discord-kudos.png" alt="A kudos card posted by HappyX in Discord" width="620">

<sub>Screenshots use sample data.</sub>

## Architecture

```mermaid
flowchart LR
    members(["👥 Members"]) <-- "DM survey,<br>slash commands" --> discord["Discord"]
    people(["🧑‍💼 Admins and members"]) -- "HTTPS" --> web
    discord <--> bot
    subgraph stack["Docker stack"]
        bot["🤖 HappyX.Bot<br>Go"] -- "/v1 · API key" --> api["⚙️ HappyX.Api<br>Go · clean architecture"]
        web["🌐 HappyX.Web<br>TypeScript · nginx"] -- "/api/web · session" --> api
        api --> db[("🐘 PostgreSQL")]
        backup["💾 Nightly backups"] --> db
        admin["📊 HappyX.Admin<br>TypeScript · nginx"] -- "/admin · admin key" --> api
    end
    owner(["🔐 Owner, local network"]) --> admin
```

Only the dashboard is public. The bot talks to Discord outbound, and the API stays on the stack's
internal network: nginx in HappyX.Web forwards `/api/web/*` to it, so the browser only ever talks
to one origin. HappyX.Admin is an owner-only dashboard for the local network: it shows counts
across all servers (never moods, messages or names) through a separate admin port of the API.

| Repository | What it is |
| --- | --- |
| **[HappyX](https://github.com/happyx-app/HappyX)** | This repo: docs, screenshots and the Compose files to run HappyX. No application code: Api, Bot, Web and Admin are git submodules |
| [HappyX.Api](https://github.com/happyx-app/HappyX.Api) | Go REST API on PostgreSQL. Multi-server isolation, anonymity rules, reports, game, GDPR |
| [HappyX.Bot](https://github.com/happyx-app/HappyX.Bot) | Go Discord bot: daily survey by DM, slash commands, report images, kudos, game DMs |
| [HappyX.Web](https://github.com/happyx-app/HappyX.Web) | TypeScript dashboard without a framework, built with Vite and served by nginx. Charts are plain SVG |
| [HappyX.Admin](https://github.com/happyx-app/HappyX.Admin) | Owner-only dashboard for the local network: servers, usage, deliveries, health and backups. Counts only |
| [HappyX.Bruno](https://github.com/happyx-app/HappyX.Bruno) | [Bruno](https://www.usebruno.com/) collection with every API call. A separate tool, not a submodule |

Each component's README goes into the details: the API's routes, anonymity rules and credentials,
the bot's commands and how to add a language, the dashboard's screens and who sees what.

## Self-host

### What you need

- A server with Docker Engine and Docker Compose v2 (amd64 or arm64). Portainer works too.
- A domain for the dashboard, with HTTPS from a reverse proxy (Caddy, nginx, Traefik…).
- A Discord application for the bot and the login (free).

The API, the bot and the dashboard come as images on GHCR, published on every merge to `main`
(`latest`, `sha-<commit>`) and on `v*` tags (`1.2.3`): `ghcr.io/happyx-app/happyx-api`,
`ghcr.io/happyx-app/happyx-bot` and `ghcr.io/happyx-app/happyx-web`. They are public, so no
registry login is needed. Postgres 18 and the backups come in the same stack, and the API creates
and migrates its tables by itself when it starts.

### Steps

1. **Create the Discord application** (see [Setting up the Discord application](https://github.com/happyx-app/HappyX.Bot#setting-up-the-discord-application)
   in HappyX.Bot). It needs the **Server Members** intent. Add
   `<WEB_URL>/api/web/auth/callback` to its OAuth2 redirects.
2. **Start the stack** with the [environment variables](#environment-variables) below.

   With Docker Compose:

   ```sh
   mkdir happyx && cd happyx
   curl -fsSLO https://raw.githubusercontent.com/happyx-app/HappyX/main/deploy/stack.yml
   # create .env with the variables below, one VAR=value per line
   docker compose -f stack.yml --env-file .env up -d
   ```

   With Portainer: **Stacks > Add stack > Repository**, this repo and the compose path
   `deploy/stack.yml`, and the variables under **Environment variables**.
3. **Put your HTTPS reverse proxy in front of the dashboard** (`WEB_PORT`, default 8084). Only the
   dashboard needs to be public; the API's port stays on `127.0.0.1`. With Caddy on the same
   server, for example:

   ```
   happyx.example.com {
       reverse_proxy 127.0.0.1:8084
   }
   ```

   The dashboard's nginx limits requests per visitor and trusts the proxy's `X-Forwarded-For`
   only when the proxy connects from a private or loopback address (10/8, 172.16/12, 192.168/16,
   127/8). A proxy on the same server or the same private network is fine; one reaching it from a
   public IP would make every visitor count as one.
4. **Optional: the admin dashboard** (`ADMIN_PORT`, default 8090) is for whoever runs the
   stack. Make a key just for it (as below, not one of `API_KEY_HASHES`), set `ADMIN_API_KEY` to
   the key and `ADMIN_KEY_HASH` to its hash, and open `http://<server>:8090` from your local
   network. Do not put it behind the public proxy: its nginx refuses non-private addresses anyway.
   Without the key it only shows how to set it up, and the API keeps its admin port closed.
5. **Add the bot to your server** with the **Add to Discord** button on the dashboard's landing
   page (or the URL Generator, as in the bot's README). The server's owner becomes its HappyX
   admin, who gets the reports; that can be changed later.
6. **Adjust the defaults** with `/happyx config` or the dashboard's settings. A new server starts
   anonymous, in English, with the survey Monday to Friday at 13:00 Europe/Madrid and a weekly
   report.

To update, run `docker compose -f stack.yml pull && docker compose -f stack.yml up -d`, or
**Pull and redeploy** in Portainer (with "Re-pull image" on). Set `HAPPYX_TAG` to pin a version.
Upgrading from an older stack? See [UPGRADING.md](UPGRADING.md).

### Environment variables

| Variable | Required | What it is |
| --- | :---: | --- |
| `POSTGRES_PASSWORD` | ✅ | Database password |
| `API_KEY_HASHES` | ✅ | SHA-256 hash(es) of the API keys, comma separated |
| `DISCORD_TOKEN` | ✅ | Discord bot token |
| `BOT_API_KEY` | ✅ | The bot's API key (its hash must be in `API_KEY_HASHES`) |
| `WEB_URL` | for login | Public URL of the dashboard, e.g. `https://happyx.example.com`. The bot also links to it for the «Who's who?» game |
| `DISCORD_CLIENT_ID` | for login | Discord application > OAuth2 > Client ID. Also enables the **Add to Discord** button |
| `DISCORD_CLIENT_SECRET` | for login | Discord application > OAuth2 > Client Secret |
| `SESSION_SECRET` | for login | Signs login sessions: `openssl rand -hex 32` |
| `ADMIN_API_KEY` | for admin | The admin dashboard's key, given to the admin container |
| `ADMIN_KEY_HASH` | for admin | SHA-256 hash of `ADMIN_API_KEY`. Opens the API's admin port; must differ from `API_KEY_HASHES` |
| `HAPPYX_TAG` | | Image tag to deploy (default `latest`; e.g. `1.0.0` or `sha-abc1234`) |
| `WEB_PORT` | | Host port for the dashboard (default 8084) |
| `ADMIN_PORT` | | Host port for the admin dashboard, local network only (default 8090) |
| `API_PORT` | | Host port for the API, bound to 127.0.0.1 only (default 8083) |
| `BACKUP_DIR` | | Host folder for backups (default: the `db_backups` volume; `chown -R 999:999` it). The API reads it, read only, to show the latest backups in the admin dashboard |
| `TZ` | | Timezone of the nightly backup schedule and file names (default `UTC`) |
| `ADMIN_HOSTNAMES` | | Names, besides `localhost` and IP addresses, the admin dashboard answers to, separated by spaces (e.g. `nas.local`). Any other name is refused |
| `HEARTBEAT_URL` | | Called every minute while HappyX is up: see [Monitoring](#monitoring) |
| `OFFSITE_REPOSITORY` | for off-site copies | Where the encrypted copies of the backups go, as a [restic repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html), e.g. `s3:https://<account>.r2.cloudflarestorage.com/happyx-backups`. Off when empty |
| `OFFSITE_PASSWORD` | for off-site copies | Encrypts the copies: `openssl rand -hex 32`. **Keep it outside the NAS too**: without it the copies can't be read |
| `OFFSITE_ACCESS_KEY_ID`, `OFFSITE_SECRET_ACCESS_KEY` | for S3 | The bucket's access key |
| `OFFSITE_HEARTBEAT_URL` | | Called after each off-site copy that checked out |
| `RESTORE_TEST_HEARTBEAT_URL` | | Called after each weekly restore test that passed |

To make an API key and its hash:

```sh
KEY=$(openssl rand -hex 32); echo "key:  $KEY"; echo -n "$KEY" | sha256sum
```

Give the key to the client (`BOT_API_KEY`) and put only the hash in `API_KEY_HASHES`. See
[HappyX.Api's README](https://github.com/happyx-app/HappyX.Api#credentials) for how API keys work.

### Backups

Every night the `backup` service dumps the database, keeping 7 daily, 4 weekly and 6 monthly
copies. Those stay on the NAS, so two more services look after them:

- **`offsite`** copies the backups folder off the NAS every 6 hours with
  [restic](https://restic.net), encrypted with `OFFSITE_PASSWORD`, keeping 7 daily, 8 weekly and
  12 monthly snapshots. After each copy it reads back 5% of what is stored and unpacks the newest
  dump from the copy. It's off until `OFFSITE_REPOSITORY` is set. Any S3 bucket works; a
  Cloudflare R2 bucket costs nothing at this size: create the bucket and an R2 API token with
  write access to it, then set `OFFSITE_REPOSITORY=s3:https://<account id>.r2.cloudflarestorage.com/<bucket>`
  and the token's key in `OFFSITE_ACCESS_KEY_ID` and `OFFSITE_SECRET_ACCESS_KEY`.
- **`restore-test`** restores the newest dump once a week into a throwaway database inside its
  own container and checks it has the schema and the servers. Its log says
  `restore-test: … restores: migration N, M servers`, or why it failed.

To get a copy back from off the NAS (on any machine with Docker):

```sh
docker run --rm -e RESTIC_REPOSITORY=… -e RESTIC_PASSWORD=… -e AWS_ACCESS_KEY_ID=… -e AWS_SECRET_ACCESS_KEY=… \
  -v "$PWD/restored:/restored" restic/restic:0.20.0 restore latest --target /restored
```

The dumps are then in `restored/backups/daily/`. To restore one (this replaces the current data):

```sh
docker exec -i <db container> psql -U happyx -d happyx -c 'DROP SCHEMA public CASCADE; CREATE SCHEMA public;'
gunzip -c <backup>.sql.gz | docker exec -i <db container> psql -U happyx -d happyx
```

### Monitoring

Nothing on the NAS can tell you the NAS is down, so HappyX tells a service outside it that it is
up instead, and that service alerts you when it stops hearing from it. Make a free check on
[healthchecks.io](https://healthchecks.io) (or a push monitor in Uptime Kuma, Better Stack…) with
a period of 1 minute and a grace time of 10, and set its ping URL as `HEARTBEAT_URL`. The API
calls it every minute while it reaches the database and the bot called in the last 5 minutes, so
you hear when the bot, the API, the database, the NAS or its connection stops. Give
`OFFSITE_HEARTBEAT_URL` (period 6 hours) and `RESTORE_TEST_HEARTBEAT_URL` (period 1 week) checks
of their own to hear when the copies or the restore tests stop passing.

## Run it locally

```sh
git clone --recurse-submodules https://github.com/happyx-app/HappyX
cd HappyX
git submodule update --remote   # move Api, Bot, Web and Admin to the latest main
cp .env.example .env   # fill in a password, the Discord token and the bot's API key + its hash
docker compose up -d --build
curl localhost:8083/health
```

The dashboard is at http://localhost:8084. To log in, fill the `DISCORD_CLIENT_*` and
`SESSION_SECRET` variables in `.env` (see the comments there) and add
`http://localhost:8084/api/web/auth/callback` to the Discord application's OAuth2 redirects.
The admin dashboard is at http://localhost:8090 once `ADMIN_API_KEY` and `ADMIN_KEY_HASH` are set.

Secrets live only in `.env`, which is git-ignored.

`docker-compose.yml` builds the images from the submodules, for development. To run HappyX
for real, use `deploy/stack.yml` as in [Self-host](#self-host).

Working on one piece? Each repo has its own development notes: `go test ./...` in the API and
the bot, `npm test` and `npm run dev` in the web and the admin dashboard, and `go run ./cmd/preview` in the bot renders
every message it sends as a Discord-styled page, no Discord server needed.

## Contributing

Ideas, bugs and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for which repo
each change goes in.

## How it's built

HappyX is developed with AI assistance. Every change is reviewed and approved by the maintainer before it's merged.

## License

[AGPL-3.0](LICENSE), like the API, the bot, the web and the admin dashboard. The [Bruno collection](https://github.com/happyx-app/HappyX.Bruno) stays under MIT. Versions published before 30 October 2026 (up to commit [`0ddc34e`](https://github.com/happyx-app/HappyX/tree/0ddc34e6d73d1037b4dee41da873661cd041e5b3)) remain available under the MIT License.

<br>

<div align="center">
<img src="docs/images/logo.svg" alt="" width="40" height="40">
<br>
<sub>Made with 💜 · <a href="#self-host">Host your own</a></sub>
</div>
