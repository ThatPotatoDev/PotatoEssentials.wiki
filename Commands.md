# Commands

This page contains a comprehensive list of all commands provided by PotatoEssentials and PotatoDiscordLink.
Most commands support [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.

## Back
- **Syntax:** `/back`
- **Description:** Returns the player to their last recorded location (usually from a teleport or death).
- **Permission:** `potatoessentials.back`

## Broadcast
- **Syntax:** `/broadcast <message>`
- **Aliases:** `/bc`
- **Description:** Broadcasts the message specified to the entire server. Formatting with MiniMessage is supported.
- **Permission:** `potatoessentials.broadcast`

## Chat
- **Syntax:** `/chat <chatName>`
- **Aliases:** `/channel`
- **Description:** Changes which chat channel you are currently sending messages in. Use 'global' to return to main chat.
- **Permission:** `potatoessentials.channel`

## ClearChat
- **Syntax:** `/clearchat`
- **Description:** Clears the chat for all online players by sending empty lines.
- **Permission:** `potatoessentials.clearchat`

## ClearInventory
- **Syntax:** `/clearinventory [target]`
- **Aliases:** `/ci`
- **Description:** Clears all items from the specified player's inventory. Defaults to yourself.
- **Permission:** `potatoessentials.clearinventory`

## Feed
- **Syntax:** `/feed [target] [amount]`
- **Description:** Restores hunger for the specified players. Default amount is 20 (full bar).
- **Permission:** `potatoessentials.feed`

## FlySpeed
- **Syntax:** `/flyspeed [speed]`
- **Description:** Sets your flying speed (1-10). Default is 2.
- **Permission:** `potatoessentials.flyspeed`

## Gamemode
- **Syntax:** `/gamemode <mode> [target]`
- **Aliases:** `/gm`, `/gmc`, `/gms`, `/gma`, `/gmsp`
- **Description:** Changes the gamemode for the target player(s).
- **Permission:** `potatoessentials.gamemode`

## Heal
- **Syntax:** `/heal [target] [amount]`
- **Description:** Restores health for the specified players. Default amount is 20.0.
- **Permission:** `potatoessentials.heal`

## Hunger
- **Syntax:** `/hunger`
- **Description:** Toggles whether hunger depletion is enabled globally on the server.
- **Permission:** `potatoessentials.hunger`

## InvSee
- **Syntax:** `/invsee <target>`
- **Description:** Opens and allows interaction with another player's inventory.
- **Permission:** `potatoessentials.invsee`

## Kit
- **Syntax:** `/kit <create|give|delete> <name> [target]`
- **Description:** Manage and distribute item kits created from player inventories.
- **Permission:** `potatoessentials.kit`

## Message
- **Syntax:** `/message <player> <message>`
- **Aliases:** `/msg`, `/pm`, `/tell`, `/whisper`, `/w`
- **Description:** Sends a private message to another player.
- **Permission:** `potatoessentials.message`

## MuteChat
- **Syntax:** `/mutechat`
- **Description:** Toggles whether global chat is muted for everyone except staff.
- **Permission:** `potatoessentials.mutechat`

## Ping
- **Syntax:** `/ping [player]`
- **Description:** Shows the connection latency (ms) for you or another player.
- **Permission:** `potatoessentials.ping`

## Reply
- **Syntax:** `/reply <message>`
- **Aliases:** `/r`
- **Description:** Quickly reply to the last person who messaged you.
- **Permission:** `potatoessentials.message`

## Skin
- **Syntax:** `/skin <skinName|reset> [target]`
- **Description:** Changes the player's skin to a specified Mojang profile or resets it.
- **Permission:** `potatoessentials.skin`

## Skull
- **Syntax:** `/skull <owner>`
- **Aliases:** `/head`
- **Description:** Gives the player a player head item belonging to the specified owner.
- **Permission:** `potatoessentials.skull`

## Smite
- **Syntax:** `/smite <targets> [damage]`
- **Description:** Strikes the target(s) with lightning and deals optional damage.
- **Permission:** `potatoessentials.smite`

## SocialSpy
- **Syntax:** `/socialspy`
- **Description:** Toggles the ability to see all private messages sent between players.
- **Permission:** `potatoessentials.socialspy`

## Sudo
- **Syntax:** `/sudo <target> <input>`
- **Description:** Forces the target player(s) to run a command or send a chat message.
- **Permission:** `potatoessentials.sudo`

## TeleportAll
- **Syntax:** `/tpall`
- **Aliases:** `/teleportall`
- **Description:** Teleports every online player to your current location.
- **Permission:** `potatoessentials.tpall`

## TeleportCenter
- **Syntax:** `/teleportcenter [rotation]`
- **Aliases:** `/tpcenter`
- **Description:** Teleports you to the exact horizontal center of the block you are standing on.
- **Permission:** `potatoessentials.teleportcenter`

## TeleportHere
- **Syntax:** `/tphere <target>`
- **Aliases:** `/teleporthere`
- **Description:** Teleports the specified entity or player to your location.
- **Permission:** `potatoessentials.tphere`

## Troll
- **Syntax:** `/troll <crash|demo> <target>`
- **Description:** Fun or administrative actions like showing the demo screen or packet-crashing a client.
- **Permission:** `potatoessentials.troll`

## Vanish
- **Syntax:** `/vanish [target]`
- **Aliases:** `/v`
- **Description:** Hides the player from others. Staff with bypass permission can still see vanished players.
- **Permission:** `potatoessentials.vanish`

## Warp
- **Syntax:** `/warp <name>`
- **Description:** Teleports you to a predefined warp location.
- **Permission:** `potatoessentials.warp`

## Discord Link
- **Syntax:** `/link`
- **Description:** Generates a unique 4-digit code to link your Minecraft account to Discord.
- **Permission:** `potatoessentials.discord.link`