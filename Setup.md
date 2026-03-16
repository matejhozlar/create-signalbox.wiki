# Setup

## Installation

1. Download the latest `createsignalbox-x.x.x.jar` from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/create-signalbox).
2. Place the `.jar` file in your `.minecraft/mods/` folder (alongside NeoForge and optionally the Create mod).
3. Launch Minecraft.

## Creating a Discord Webhook

To receive crash notifications in Discord, you need to create a webhook in the channel where you want reports to appear.

1. Open your Discord server and right-click the channel you want to use.
2. Go to **Edit Channel** → **Integrations**. Click **Create Webhook**.

![Integrations tab in channel settings](images/discord-settings.png)

3. Give your webhook a name (e.g. "Server") and select the target channel. Then click **Copy Webhook URL** — you'll need this for the mod config.

![Creating a webhook and copying the URL](images/discord-webhook-create.png)

## Configuration

On first launch, the mod generates a config file at:

```
/serverconfig/createsignalbox-common.toml
```

You can also access all settings in-game via **Mods** → **Create: Signalbox** → **Config**.

### Webhook Settings (`[webhook]`)

| Option             | Default | Description                                                          |
| ------------------ | ------- | -------------------------------------------------------------------- |
| `webhookUrl`       | `""`    | Global webhook URL — used by all events unless overridden per-event  |
| `useDiscordFormat` | `true`  | `true` = Discord embed, `false` = raw JSON                           |
| `timeoutMs`        | `5000`  | HTTP request timeout (1000–30000 ms)                                 |
| `serverName`       | `""`    | Optional server name shown in the embed footer                       |

### Event Settings (`[events]`)

| Option                              | Default | Description                                                                              |
| ----------------------------------- | ------- | ---------------------------------------------------------------------------------------- |
| `events.trainCrash.enabled`         | `true`  | Toggle train crash notifications on/off                                                  |
| `events.trainCrash.cooldownSeconds` | `60`    | Cooldown in seconds before the same train can trigger another notification (0 to disable) |
| `events.trainCrash.webhookUrl`      | `""`    | Override webhook URL for train crashes (leave empty to use the global webhook)            |

### Minimal Setup

At minimum, you only need to set the `webhookUrl` to the URL you copied from Discord:

```toml
[webhook]
    webhookUrl = "https://discord.com/api/webhooks/your-webhook-url-here"
```

The rest of the defaults will work out of the box.

## Testing Your Webhook

You can verify your webhook is working with the in-game command:

```
/signalbox test
```

This sends a test notification to your configured webhook and reports success or failure in chat. Requires OP level 2.

## Result

Once configured, any train crash in-game will automatically send a report to your Discord channel:

![Train Crash Report embed in Discord](images/discord-notification.png)

The embed includes the train name, speed, carriage count, dimension, position, owner, driver, and your server name in the footer.
