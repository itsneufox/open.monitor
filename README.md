# open.monitor

English | [Português (Brasil)](README.pt-BR.md)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![SA-MP](https://img.shields.io/badge/SA--MP-✔-green.svg)](https://www.sa-mp.mp/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Discord bot for monitoring SA-MP and open.mp servers.

## Features

- Monitors your SA-MP/open.mp server
- Updates Discord channels with live player counts
- Shows server status with player info and banners
- Generates daily player activity charts

## Requirements

- A Discord bot (create one at the [Discord Developer Portal](https://discord.com/developers/applications))
- Docker and Docker Compose

## Installation

1. Clone and set up:

   ```bash
   git clone https://github.com/itsneufox/open.monitor.git
   cd open.monitor
   cp .env.example .env
   ```

2. Edit `.env` with your Discord bot token and database info. With Docker Compose you also need to add `MYSQL_ROOT_PASSWORD` and `MYSQL_PASSWORD`: the compose file uses them for the MySQL container and builds the bot's `DATABASE_URL` from them.

3. Run with Docker:

   ```bash
   docker compose up -d
   ```

### Environment variables

| Variable | Required | What it's for |
|----------|----------|---------------|
| `TOKEN` | Yes | Discord bot token |
| `CLIENT_ID` | Yes | Discord application (bot) ID |
| `DATABASE_URL` | Yes | MySQL connection string (set for you by Docker Compose) |
| `OWNER_ID` | Yes | Your Discord user ID, for owner-only commands |
| `OWNER_GUILD_ID` | No | Guild where owner-only commands get registered. Without it they aren't registered |
| `WEBHOOK_LOG_URL` | No | Discord webhook that receives bot logs. Leave empty to disable |
| `SECURITY_LOG_GUILD_ID`, `SECURITY_LOG_CHANNEL_ID` | No | Where server query errors get logged. Both are needed to enable it |

### Bot permissions

The bot needs:

- Send Messages
- Embed Links
- Attach Files
- Manage Channels (for voice channel names)

## Usage

### Commands

- `/manage`: management panel with the Setup Server wizard, channel selectors and monitoring controls
- `/status`: public server status embed, with an optional fresh query (`fresh:true`)
- `/players`: who is online right now
- `/chart`: 30-day player activity chart, built from the 2-minute polling data
- `/help`: ephemeral help center with per-command details
- `/reportbug`: sends users to [GitHub issues](https://github.com/itsneufox/open.monitor/issues)

Owner-only:

- `/update`: force a status or voice channel refresh, for one guild or all of them
- `/maintenance`: clean old data or fix DB entries
- `/panel`: post a persistent admin control panel message
- `/ban`, `/reboot`, `/debug`: restricted bot-owner tooling

### Update intervals

- Status embeds: every 2 minutes
- Voice channels: every 2 minutes
- Charts: daily at midnight (UTC)

### Backups

An optional Docker Compose profile makes daily compressed MySQL backups and uploads them to a private Cloudflare R2 bucket. Fill in the `R2_*` and `BACKUP_*` variables in `.env`, then start it with:

```bash
docker compose --profile backup up -d
```

Or uncomment `COMPOSE_PROFILES=backup` in `.env` so a plain `docker compose up -d` includes it.

### Terms and privacy

See [ToS.md](ToS.md) and [privacy-policy.md](privacy-policy.md).

### Support

Open an issue on GitHub if something breaks.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
