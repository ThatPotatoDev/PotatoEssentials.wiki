# Events API

PotatoEssentials provides several custom events for developers to extend functionality.

## Available Events

### `PlayerMessagePlayerEvent`
Triggered when a player sends a private message using `/msg` or `/reply`.

- **Methods:**
  - `getSender() Player`: Returns the player sending the message.
  - `getReceiver() Player`: Returns the player receiving the message.
  - `getMessageContent() String`: Returns the raw message.
  - `getSenderMessage() Component`: Returns message shown to the sender.
  - `getReceiverMessage() Component`: Returns message shown to the receiver.
  - `isReply() boolean`: indicating if the message was a reply (e.g. `/reply`).

### `VanishToggleEvent`
Triggered when a player's vanish state changes.

- **Methods:**
  - `isVanished() boolean`: Returns true if the player is now hidden.

### `ChatCooldownEvent`
Triggered when a player is blocked from chatting by the cooldown system.

- **Methods:**
  - `getRemainingSeconds() double`: Value of the remaining wait time.
  - `getChannel() String`: The key of the chat channel (e.g., "global").

## Example Implementation

```java
@EventHandler
public void onPrivateMessage(PlayerMessagePlayerEvent event) {
    if (event.getMessageContent().contains("badword")) {
        event.setCancelled(true);
    }
}
```