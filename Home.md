# Hyborian Relay Setup Guide

Hyborian Relay is a Linux service that connects one Discord community to one Conan Exiles Enhanced server. It relays approved chat in both directions, tracks players and sessions, records supported death events, publishes server activity, and exposes health diagnostics.

> **Beta:** Run the diagnostics and verify your live Enhanced Pippi chat and death-event formats before relying on event publication.

## What you need

- Linux with a Conan Exiles Enhanced dedicated server
- Node.js 22 and npm
- A Discord application and bot
- Private TCP access to Conan RCON, normally port `25575`
- Read access to `ConanSandbox/Saved/Logs/ConanSandbox.log` when game chat or death tracking is enabled
- Enhanced Pippi when using Pippi server chat or `PippiChat` and `PippiEvent` log events

The recommended deployment is systemd. Docker Compose is also supported. Windows service deployment is not supported.

## 1. Create the Discord bot

1. In the Discord Developer Portal, create an application named **Hyborian Relay**.
2. Open **Bot**, create the bot user, and copy the token to a password manager.
3. Enable **Message Content Intent** under Privileged Gateway Intents.
4. Copy the application ID from **General Information**.
5. In **OAuth2 > URL Generator**, select the `bot` and `applications.commands` scopes.
6. Grant only **View Channels**, **Send Messages**, **Read Message History**, **Embed Links**, and **Use Application Commands**.
7. Invite the bot to the intended Discord server. Do not grant Administrator.
8. Enable Discord Developer Mode and copy the guild, chat-channel, and event-channel IDs.

A practical channel layout is:

```text
#conan-chat
#conan-events
#conan-deaths  (optional)
```

## 2. Prepare Conan RCON and the server log

Enable RCON with a strong password. Keep it on a private network and never publish the RCON port to the Internet. When the relay runs on the Conan host, use `127.0.0.1:25575`.

Locate the active Conan log. A common path is:

```text
/srv/conan/ConanSandbox/Saved/Logs/ConanSandbox.log
```

The relay service account needs directory traversal and read permission. Grant access through the Conan service's actual Unix group; do not make the log world-readable or use `chmod 777`.

With `GAME_CHAT_TRANSPORT=automatic`, Hyborian Relay reads RCON help output and uses Pippi server chat only when the capability is clearly advertised. It does not send a visible probe or silently fall back to broadcast.

## 3. Install the beta

```bash
git clone https://github.com/lastnahaj/hyborian-relay.git
cd hyborian-relay
git checkout v1.0.0
node --version
npm ci
npm run build
cp .env.example .env
chmod 600 .env
```

`node --version` must report major version 22.

## 4. Configure `.env`

Open `.env` and set at least:

```env
DISCORD_BOT_TOKEN=replace-with-the-private-bot-token
DISCORD_APPLICATION_ID=replace-with-the-application-id
DISCORD_GUILD_ID=replace-with-the-discord-server-id
DISCORD_CHAT_CHANNEL_ID=replace-with-the-chat-channel-id
DISCORD_EVENT_CHANNEL_ID=replace-with-the-event-channel-id
DISCORD_DEATH_CHANNEL_ID=

CONAN_RCON_HOST=127.0.0.1
CONAN_RCON_PORT=25575
CONAN_RCON_PASSWORD=replace-with-the-private-rcon-password
CONAN_LOG_PATH=/srv/conan/ConanSandbox/Saved/Logs/ConanSandbox.log

GAME_CHAT_TRANSPORT=automatic
GAME_CHAT_ALLOWED_CHANNELS=global
CONAN_LOG_START_POSITION=end
```

Leave `DISCORD_DEATH_CHANNEL_ID` empty to use the event channel. Keep `GAME_CHAT_ALLOWED_CHANNELS=global` unless you deliberately intend to relay another channel; Local, Clan, Whisper, Private, and unknown chat are blocked by default.

Optional settings for the persistent status message, webhook rendering, rate limits, tracking intervals, health endpoint, and database path are documented in the [README configuration reference](https://github.com/lastnahaj/hyborian-relay#configuration-reference).

## 5. Run diagnostics

```bash
npm run doctor
```

The doctor checks configuration, runtime, data-directory access, Discord authentication and permissions, RCON, `listplayers`, Pippi chat capability, Conan-log access, SQLite, webhook configuration, and the health bind. It does not send visible test chat.

Do not start the service until required checks pass. Exit code `0` means success; nonzero codes identify configuration, Discord, RCON, filesystem, database, or game-event problems.

## 6. Install the systemd service

After `npm ci`, `npm run check`, and `npm run build`:

```bash
sudo ./scripts/install-systemd.sh
sudoedit /opt/hyborian-relay/.env
sudo chmod 600 /opt/hyborian-relay/.env
sudo systemctl enable --now hyborian-relay
```

The installer creates a dedicated non-login account when needed, preserves an existing `.env` and `data` directory, and installs a hardened service.

Operate and validate it with:

```bash
sudo systemctl status hyborian-relay
sudo journalctl -u hyborian-relay -f
sudo ./scripts/validate-installation.sh
```

If the Conan log is outside `/opt/hyborian-relay`, add the `hyborianrelay` account to the Conan service's read group, confirm every parent directory is traversable, and restart the service so supplementary groups refresh.

## 7. Verify the live relay

1. Confirm `systemctl status` reports the service as active.
2. Run `/status` in Discord and verify Discord, RCON, player tracking, chat transport, and game-event states.
3. Run `/players` and compare the response with the live Conan player list.
4. In the configured Discord chat channel, send `Vaelric: Anyone running the Wine Cellar?` and confirm Conan displays `[Discord] Vaelric: Anyone running the Wine Cellar?`.
5. Send a normal Global message from `Nyssara` in Conan and confirm it appears once in Discord without unwanted mentions.
6. Observe a supported live event such as `Serapha was killed by player Kaedren.` and confirm it is classified and published once.

## Docker Compose alternative

```bash
docker build -t hyborian-relay:1.0.0 .
docker compose config
docker compose up -d
```

Compose persists `./data`, mounts the Conan log directory read-only, publishes only the loopback health endpoint, and does not publish RCON. Adjust the log mount to the real server path. For Conan on another machine, use its private address and restrict RCON access to the Docker host.

## Common problems

- **Discord does not connect:** rerun `npm run doctor`; verify the token, application ID, guild ID, channel IDs, Message Content Intent, and channel permissions.
- **Discord messages do not reach Conan:** verify RCON access and inspect the doctor's detected `GAME_CHAT_TRANSPORT`. Select `pippi-server` only after confirming support; `broadcast` must be chosen explicitly.
- **Conan messages do not reach Discord:** verify `CONAN_LOG_PATH`, Unix permissions, the exact `PippiChat` layout, and `GAME_CHAT_ALLOWED_CHANNELS`.
- **Deaths do not appear:** inspect `/status` for the parser state and compare the sanitized debug excerpt with the supported `PippiEvent` formats.
- **Duplicate messages:** run only one relay instance and disable either Pippi's existing Discord bridge or the overlapping Hyborian Relay direction.
- **Database is locked:** confirm only one process uses the configured data directory and instance lock.

## Security checklist

- Keep RCON private and bind the health endpoint to loopback unless protected by trusted infrastructure.
- Store the Discord token, RCON password, and webhook URL only in a mode-600 `.env`.
- Do not commit `.env`, the SQLite database, Conan logs, or backups.
- Use a dedicated service account and least-privilege Discord permissions.
- Back up the SQLite database with `npm run database:backup -- /private/backup/path` while the service is running.

For complete operational, update, backup, removal, and troubleshooting instructions, see the [project README](https://github.com/lastnahaj/hyborian-relay#readme) and [security policy](https://github.com/lastnahaj/hyborian-relay/security/policy).