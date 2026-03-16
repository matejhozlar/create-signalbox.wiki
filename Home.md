# Create: Signalbox

**Create: Signalbox** is a NeoForge mod that sends configurable webhook notifications for in-game events from the [Create](https://github.com/Creators-of-Create/Create) mod.

When a train crashes, the mod automatically sends a detailed report to a Discord webhook or any custom API endpoint — no backend server required.

![Discord crash notification](images/discord-notification.png)

## Features

- **Train Crash Notifications** — Automatically detects train derailments and fires off a report asynchronously with rich crash data: train name, speed, carriage count, position, dimension, owner, driver, passengers, and more.
- **Discord Webhook Support** — Crash reports are formatted as colour-coded Discord embeds with inline fields and ISO timestamps. Optionally include a server name in the footer.
- **Custom API Support** — Disable Discord formatting to send a flat JSON payload to any HTTP endpoint via plain `POST`.
- **Conditional Loading** — The mod loads cleanly without Create installed. The mixin is only applied when Create is detected.
- **Test Command** — Run `/signalbox test` in-game to verify your webhook is configured correctly.

## Requirements

|           | Version             |
| --------- | ------------------- |
| Minecraft | 1.21.1              |
| NeoForge  | 21.1.219+           |
| Create    | 6.0.0+ _(optional)_ |

> Without Create installed, the mod will load but no crash notifications will be sent.

## Pages

- [[Setup]] — How to install the mod and configure Discord webhooks
- [[Commands]] — In-game commands reference
