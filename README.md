# GemLifeSMP Discord Bot

A modular Discord bot for the GemLifeSMP community, built on discord.js v14. Features a ticket system, announcement command, and a robust giveaway system. Ready for production deployment.

## Features
- Ticket system with categories (Support, Reports, Applications)
- Staff commands: `/ticket close`, `/ticket delete`, `/ticket transcript`, `/ticket setup`
- Announcement command `/announce` with title, description, optional role ping, optional image
- Giveaway commands `/giveaway start`, `/giveaway end`, `/giveaway reroll` with timers and JSON persistence
- Command and event handlers, environment variables, config.json for IDs

## Folder Structure
```
GemLifeSMP-Bot/
  package.json
  .env.example
  README.md
  config/
    config.json
  src/
    index.js
  handlers/
    commandHandler.js
    eventHandler.js
  events/
    ready.js
    interactionCreate.js
  utils/
    logger.js
    embed.js
    storage.js
  commands/
    announce.js
    ticket.js
    giveaway.js
  giveaways/
    giveawayManager.js
    data.json
  tickets/
    ticketManager.js
    data.json
  scripts/
    deploy-commands.js
```

## Setup
1. Install Node.js 18 or newer.
2. Clone or place this folder locally.
3. Create a copy of `.env.example` named `.env` and fill in values:
```
DISCORD_TOKEN=your_bot_token_here
DISCORD_CLIENT_ID=your_application_client_id_here
GUILD_ID=your_guild_id_here # optional
```
4. Fill `config/config.json` with your guild/channel/role IDs.
5. Install dependencies:
```powershell
cd "C:\Users\lelew\Documents\Schulserver MC\GemLifeSMP-Bot"
npm install
```
6. Deploy slash commands:
```powershell
npm run deploy
```
7. Run the bot:
```powershell
npm start
```

## Configuration
Edit `config/config.json`:
- `guildId`: Your server ID.
- `staffRoleIds`: Array of role IDs allowed to use staff commands.
- `announcementChannelId`: Channel ID for announcements.
- `staffLogChannelId`: Channel ID to log ticket actions.
- `transcriptLogChannelId`: Channel ID to receive ticket transcripts (optional, falls back to `staffLogChannelId`).
- `giveawayLogChannelId`: Channel ID to log giveaway winners (optional).
- `tickets.categories`: Array of categories with keys, labels, and Discord category channel IDs.

## Usage
- Post a ticket panel: `/ticket setup` (staff only). Users can click a button to create a private ticket. Or use `/ticket create` selecting a category.
- Close/delete/transcript tickets from within the ticket channel using `/ticket close`, `/ticket delete`, `/ticket transcript`.
- Make announcements via `/announce`. Optionally include a role ping and an image.
- Start giveaways via `/giveaway start` with duration (e.g., `30m`, `1h`, `2d`), number of winners, and prize. End via `/giveaway end message_id`, reroll via `/giveaway reroll message_id`.

## Notes
- After changing `config.json` (especially ticket categories), re-run `npm run deploy` to update slash command choices.
- Giveaways persist to `giveaways/data.json`. Ticket metadata is stored in `tickets/data.json`.
- Transcript exports include text content only; attachments are not included.

## Production Tips
- Run the bot as a service (e.g., NSSM on Windows) or a process manager like PM2.
- Keep your bot token secret and never commit `.env`.
- Limit `/deploy` to a test guild via `GUILD_ID` during development for faster command updates.
