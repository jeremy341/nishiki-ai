# Nishiki

Nishiki is a self-hosted assistant for up to five invited people. It opens in German, can switch to English, and can be installed from the browser on a phone or computer. Chat and speech use [Hack Club AI](https://ai.hackclub.com); the server you run stores the accounts, chats and files.

<p align="center">
  <img src="docs/screenshots/start-desktop.png" alt="Nishiki sign-in page with a koi pond" width="62%">
  <img src="docs/screenshots/home-phone.png" alt="Nishiki chat on a phone using sample data" width="22%">
</p>

## Run locally

Use Node.js 22.13 or newer for built-in SQLite.

```sh
npm ci
cp .env.example .env
npm run user:add -- AB --admin
npm run dev
```

Open **http://localhost:5173**. The API listens at **http://localhost:8787** with the sample configuration. The user command creates the admin login `ab` and prompts for a password. Put a Hack Club API key in `HACKCLUB_API_KEY` in your local `.env` to send chat messages. It is safe to open the local app without a provider key, but chat will be unavailable. Never commit `.env`.

The admin can create a single-use invite link under **Settings → Admin → Users**. It expires after seven days. To reset an account password from the server, use `npm run user:passwd -- AB`. A reset signs that account out on other devices.

## What it can do

- Keep chats in projects with their own instructions. Search or export earlier chats, manage saved memories, and browse uploads in the library.
- Read images and PDFs in chat; the file viewer also handles formats including CSV, Markdown, Word and PowerPoint. The assistant can make charts, PDFs and presentation files.
- Read from connected apps such as Google Calendar, Gmail and Drive. Actions such as sending mail, creating calendar events and running write-capable connector tools need confirmation. Saving a note and remembering a fact are examples of built-in actions that do not require the same confirmation.
- Run scheduled prompts once, daily or weekly. A write action proposed by a scheduled prompt still needs confirmation in the resulting chat. Optional ntfy notifications report completion.
- Voice conversations are **off by default** in the checked-in configuration. Set `VOICE_ENABLED=1` to enable them. Microphone access requires HTTPS or localhost. `VOICE_DAILY_TURNS` defaults to 80.

Use **Settings → Admin → AI models** to pick the configured chat and speech models. See [model notes](docs/hackclub-models.md), the [environment template](.env.example), and [the interface design](DESIGN.md).

## Connect Google or MCP tools

**Google:** Enable Calendar, Gmail and Drive APIs in Google Cloud and create an OAuth web client. Register `<PUBLIC_URL>/api/google/callback`, using the same origin in `.env`; for local tests that is `http://localhost:8787/api/google/callback` with the default API origin. Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `ENCRYPTION_KEY`. The latter is a base64-encoded random 32-byte key:

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

Each user connects their own Google account under **Settings → Apps** and must be allowed by the OAuth consent configuration. This checkout uses the Google REST APIs for both the Calendar screen and assistant tools; it does not yet use Google's Workspace MCP servers for those reads. Check Google's consent requirements before sharing the service.

**MCP:** Admins can register trusted Streamable HTTP servers in **Settings → Admin → Connectors**. Users enable them separately. Use HTTPS (HTTP is limited to localhost). The app runs tools marked read-only directly and asks for confirmation on other connector calls, so only connect servers you trust to label tools correctly.

## Host and back up

Run `npm run build` and `npm start` for the production build. The [systemd unit](deploy/friend-ai.service) and [Caddy example](deploy/Caddyfile) assume an app at `/opt/friend-ai`, a `friendai` service user, and an API on loopback port 8787. Set `PUBLIC_URL` to the HTTPS origin, adapt the Node path and domain, and give the service user write access to `data/`. Caddy terminates HTTPS in that setup. Check `/api/health` before inviting anyone.

[The backup script](deploy/backup.sh) snapshots the default SQLite database. Back up `DATA_DIR/files` and keep the environment file in separate secure storage too. Without the same `ENCRYPTION_KEY`, encrypted connection credentials cannot be restored. This is one server with SQLite, designed for a small group. Chats, selected attachments and audio used by a model leave that server for Hack Club AI; connected apps have their own data boundaries.

On iPhone or iPad, open the HTTPS site in Safari and choose **Share → Add to Home Screen**. See the [Apple checklist](docs/apple-design-checklist.md) for more.

## Credits

The start-screen pond uses [pursurer's ASCII Koi](https://github.com/pursurer/ascii-koi), with its [MIT license](client/src/vendor/ascii-koi/LICENSE). The original project credits stackedlol/ascii-sharks and daoho.dev as inspirations.
