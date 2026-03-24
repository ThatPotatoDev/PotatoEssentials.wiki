# Configuration

PotatoEssentials uses a central `config.yml`. Below is a breakdown of the key sections.

## Chat Configuration

- `chat.enabled`: (Boolean) Enable/Disable the custom chat engine. Default: `true`.
- `chat.format`: The MiniMessage template for global chat.
  - *Placeholders:* `<prefix>`, `<name>`, `<suffix>`, `<message>`.
- `chat.cooldown`: (Integer) Seconds players must wait between messages.

## Discord Link (`PotatoDiscordLink/config.yml`)

- `botToken`: Your Discord Bot Token.
- `linkRequiredToJoin`: (Boolean) If true, players cannot join the server unless their account is linked.
- `linkedRole`: The ID of the Discord role to give to linked members.

> **Important:** When changing command-related settings (like enabling/disabling a specific command), a full server restart is required to update the command map.