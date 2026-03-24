# Discord Link Tutorial

Connecting your Minecraft server to Discord allows for role synchronization and identity verification.

## Bot Setup

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and create a New Application.

2. Navigate to the **Bot** tab and click **Reset Token** to get your bot token. Enable the **Server Members Intent** under Privileged Gateway Intents.

3. Generate an OAuth2 URL with the `bot` and `applications.commands` scopes and invite it to your server.

4. Paste the token into `PotatoDiscordLink/config.yml` under `botToken`.

## Linking Your Account

1. Join the Minecraft server and type `/link`.
2. Copy the 4-digit code provided.
3. In your Discord server, use the slash command `/link code:####`.
4. Your accounts are now linked!