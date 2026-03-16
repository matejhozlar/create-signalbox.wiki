# Create: Signalbox

**Create: Signalbox** is a NeoForge mod that sends configurable webhook notifications for in-game events from the [Create](https://github.com/Creators-of-Create/Create) mod.

Automatically sends detailed reports to a Discord webhook or any custom API endpoint when trains crash, derail, or are assembled/disassembled — no backend server required.

![Discord crash notification](images/discord-notification.png)

## Features

- **Train Crash Notifications** — Detects train crashes and fires off a report with rich data: train name, speed, carriage count, position, dimension, owner, driver, passengers, and more.
- **Train Derailment Notifications** — Detects non-crash derailments (e.g. stress or migration failures) as a separate event from crashes.
- **Train Lifecycle Notifications** — Get notified when trains are assembled (created) or disassembled (removed). Useful for auditing and anti-grief.
- **Discord Webhook Support** — Events are formatted as colour-coded Discord embeds with inline fields and ISO timestamps. Optionally include a server name in the footer.
- **Custom API Support** — Disable Discord formatting to send a flat JSON payload to any HTTP endpoint via plain `POST`.
- **Per-Event Webhook URLs** — Send different event types to different webhooks, or use a single global one for everything.
- **Conditional Loading** — The mod loads cleanly without Create installed. Mixins are only applied when Create is detected.
- **Test Command** — Run `/signalbox test` in-game to verify your webhook is configured correctly.

## Requirements

|           | Version             |
| --------- | ------------------- |
| Minecraft | 1.21.1              |
| NeoForge  | 21.1.219+           |
| Create    | 6.0.0+ _(optional)_ |

> Without Create installed, the mod will load but no event notifications will be sent.

## Pages

- [[Setup]] — How to install the mod and configure Discord webhooks
- [[Commands]] — In-game commands reference
